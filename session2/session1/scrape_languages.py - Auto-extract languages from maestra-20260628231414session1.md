# scrape_languages.py - Auto-extract languages from maestra

# scrape\_languages.py - Auto-extract languages from maestra

# `scrape_languages.py` - Auto-extract all languages from maestra
Tired of typing speaker/language lists by hand. This standalone script opens the maestra voiceover-trial page in **headless** Chromium, opens the Onboarding dialog, reads the **spoken (source) language** dropdown and the **target language** dropdown, and extracts every option's **exact text value**. It writes the result to `languages_scraped.json` in this shape:

```json
{
  "spokenLanguages": ["Hindi (india)", "English (US)", "..."],
  "targetLanguages": ["urdu", "english", "chinese", "..."]
}
```

> Run it standalone: `python scrape_languages.py`. It does NOT touch `maestra.py`. It reuses the same react-select widgets the main script drives, so the values come out in the exact casing/spelling maestra uses, which is what `languages.json` needs.
## How it works
The Onboarding dialog has two react-select inputs (`#react-select-4-input` for source, `#react-select-5-input` for target, the same IDs `select_languages_fast` uses). Opening each control renders its option list as `[id^="react-select"][id$="-option"]` nodes; we read their text. For the target list we first pick a source (react-select often won't populate targets until a source is chosen), then read targets. Everything runs in one headless browser, sequentially.

```python
"""
scrape_languages.py - extract spoken + target languages from maestra.ai.
Standalone helper. Headless. Writes languages_scraped.json.
"""
import json
import sys
import time
from pathlib import Path
from playwright.sync_api import sync_playwright, TimeoutError as PWTimeout

URL = "https://app.maestra.ai/voiceover-trial"
OUT = Path("languages_scraped.json")
TIMEOUT = 30000


def _open_and_read_options(page, control_locator, input_id):
    """Click a react-select control open, return the list of option texts."""
    page.locator(control_locator).first.click()
    # react-select options carry role="option"
    page.wait_for_selector('[role="option"]', timeout=TIMEOUT)
    # small settle so the full virtualized list paints
    page.wait_for_timeout(400)
    opts = page.locator('[role="option"]')
    values = []
    for i in range(opts.count()):
        txt = (opts.nth(i).inner_text() or "").strip()
        if txt:
            values.append(txt)
    # close the menu so the next control is clickable
    try:
        page.keyboard.press("Escape")
    except Exception:
        pass
    page.wait_for_timeout(200)
    return values


def _scroll_collect(page):
    """For virtualized lists, scroll the open menu and collect everything."""
    seen = []
    seen_set = set()
    menu = page.locator('[class*="menu"]').last
    stale = 0
    for _ in range(80):
        opts = page.locator('[role="option"]')
        before = len(seen)
        for i in range(opts.count()):
            t = (opts.nth(i).inner_text() or "").strip()
            if t and t not in seen_set:
                seen_set.add(t); seen.append(t)
        # stop if scrolling stops adding anything
        stale = stale + 1 if len(seen) == before else 0
        if stale >= 4:
            break
        try:
            menu.evaluate("el => el.scrollTop = el.scrollTop + el.clientHeight")
        except Exception:
            break
        page.wait_for_timeout(150)
    return seen


def main():
    result = {"spokenLanguages": [], "targetLanguages": []}
    with sync_playwright() as pw:
        browser = pw.chromium.launch(headless=True, args=["--no-first-run", "--lang=en-US"])
        ctx = browser.new_context(locale="en-US")
        page = ctx.new_page()
        page.set_default_timeout(TIMEOUT)
        print(f"opening {URL} ...")
        page.goto(URL, wait_until="domcontentloaded")

        print("waiting for Onboarding dialog ...")
        try:
            page.get_by_role("dialog", name="Onboarding").wait_for(state="visible", timeout=8000)
        except Exception:
            print("  (no Onboarding dialog by name - continuing)")

        # --- Spoken (source) languages ---
        print("reading spoken languages ...")
        page.locator(".css-8jlh21").first.click()
        page.wait_for_selector('[role="option"]', timeout=TIMEOUT)
        page.wait_for_timeout(400)
        result["spokenLanguages"] = _scroll_collect(page)
        try:
            page.keyboard.press("Escape")
        except Exception:
            pass
        page.wait_for_timeout(300)

        # pick the first source so target list populates
        if result["spokenLanguages"]:
            first_src = result["spokenLanguages"][0]
            print(f"selecting source '{first_src}' to unlock targets ...")
            page.locator(".css-8jlh21").first.click()
            page.locator("#react-select-4-input").fill(first_src)
            page.locator("#react-select-4-input").press("Enter")
            page.wait_for_timeout(500)

        # --- Target languages ---
        print("reading target languages ...")
        try:
            page.locator(".css-gg3tq8-control > .css-14ef2ah > .css-8jlh21").click()
        except Exception:
            # fallback: focus the target input directly
            page.locator("#react-select-5-input").click()
        page.wait_for_selector('[role="option"]', timeout=TIMEOUT)
        page.wait_for_timeout(400)
        result["targetLanguages"] = _scroll_collect(page)

        ctx.close(); browser.close()

    OUT.write_text(json.dumps(result, indent=2, ensure_ascii=False), encoding="utf-8")
    n_spoken = len(result["spokenLanguages"])
    n_target = len(result["targetLanguages"])
    print("")
    print("spoken: " + str(n_spoken) + " | target: " + str(n_target))
    print("written -> " + str(OUT.resolve()))


if __name__ == "__main__":
    try:
        main()
    except PWTimeout as e:
        print("TIMEOUT: " + str(e))
        print("The dialog/dropdown selectors may have changed. Send me a screenshot.")
        sys.exit(1)
    except Exception as e:
        print("ERROR: " + str(e))
        sys.exit(1)
```

## Run it

```plain
python scrape_languages.py
```

Output lands in `languages_scraped.json` next to the script.
## Honest caveats
*   **Brittle selectors again.** It leans on the same react-select internals (`#react-select-4-input`, `.css-8jlh21`, `.css-gg3tq8-control`) that the main script uses. If maestra redeploys and those change, the scraper breaks the same way Stage 1 would. If it times out, send a screenshot of the open dropdown and I'll re-point the selectors.
*   **Targets depend on source.** Many sites only show targets valid for the chosen source. This script reads targets for the **first** source. If maestra's target list varies per source, tell me and I'll loop over every source and emit a full `source -> [targets]` map instead.
*   **Speakers are a separate step.** This grabs languages only. Speakers live in a different modal (the voice picker). Step 2 below scrapes those.
* * *

# Step 2 - `scrape_speakers.py`: scrape non-Pro speakers per target
This is the companion script. Source is fixed to **Hindi (india)**; it rolls through **every target language** in headless mode and, for each, opens the speaker picker, **disables Pro speakers**, and scrapes the remaining (non-Pro) speaker names. Output:

```json
{
  "urdu": ["Gul", "Salman", "Asad", "Uzma"],
  "english": ["Amelia", "Annette", "..."],
  "...": ["..."]
}
```

written to `speakers_scraped.json` (target language → \[speakers\]).
## What the screenshots told me
*   Speaker names render in `.voiceArrayItemLabel` (clean names, no avatar-letter prefix). That's what we read.
*   The voice grid container is `.modalContent.pickVoiceModal`.
*   The **Pro disable** toggle is `.voiceContainerPremiumLabel.show > .termsCheckboxContainer > .termsCheckbox` (your locator). Clicking it filters Pro voices out so only free speakers remain.
*   The speaker modal ("Speaker 1") only appears **after** onboarding (source+target) **and a file upload**, it's the same pickVoiceModal Stage 1 uses. So the scraper redoes onboarding per target and uploads a small dummy file (an existing `chunks/1.mp3`) to reach the grid.
## Prereq
A small audio file at **`chunks/1.mp3`** (you already have one from a normal run). If it's missing, point `DUMMY_AUDIO` at any short `.mp3`.

```python
"""
scrape_speakers.py - for source=Hindi (india), iterate every target language,
disable Pro speakers, and scrape the free speaker names per target.
Headless. Writes speakers_scraped.json as { target: [speakers] }.
"""
import json
import sys
import time
from pathlib import Path
from playwright.sync_api import sync_playwright, TimeoutError as PWTimeout

URL = "https://app.maestra.ai/voiceover-trial"
OUT = Path("speakers_scraped.json")
DUMMY_AUDIO = Path("chunks/1.mp3")   # any short mp3 works
SOURCE_LANGUAGE = "Hindi (india)"
TIMEOUT = 90000   # raised for slow connections (~700kbps); was 30000
NAV_TIMEOUT = 120000  # page loads can be very slow on slow links

PRO_TOGGLE = ".voiceContainerPremiumLabel.show > .termsCheckboxContainer > .termsCheckbox"
VOICE_MODAL = ".modalContent.pickVoiceModal"
VOICE_LABEL = ".voiceArrayItemLabel"


def read_target_list(page):
    """Open the target dropdown once and return all target language texts."""
    try:
        page.locator(".css-gg3tq8-control > .css-14ef2ah > .css-8jlh21").click()
    except Exception:
        page.locator("#react-select-5-input").click()
    page.wait_for_selector('[role="option"]', timeout=TIMEOUT)
    page.wait_for_timeout(400)
    seen, seen_set = [], set()
    menu = page.locator('[class*="menu"]').last
    stale = 0
    for _ in range(80):
        opts = page.locator('[role="option"]')
        before = len(seen)
        for i in range(opts.count()):
            t = (opts.nth(i).inner_text() or "").strip()
            if t and t not in seen_set:
                seen_set.add(t); seen.append(t)
        stale = stale + 1 if len(seen) == before else 0
        if stale >= 4:
            break
        try:
            menu.evaluate("el => el.scrollTop = el.scrollTop + el.clientHeight")
        except Exception:
            break
        page.wait_for_timeout(150)
    try:
        page.keyboard.press("Escape")
    except Exception:
        pass
    page.wait_for_timeout(200)
    return seen


def set_languages(page, source, target):
    """Select source then target in the onboarding dialog."""
    page.locator(".css-8jlh21").first.click()
    page.locator("#react-select-4-input").fill(source)
    page.locator("#react-select-4-input").press("Enter")
    page.wait_for_timeout(300)
    try:
        page.locator(".css-gg3tq8-control > .css-14ef2ah > .css-8jlh21").click()
    except Exception:
        page.locator("#react-select-5-input").click()
    page.locator("#react-select-5-input").fill(target)
    page.locator("#react-select-5-input").press("Enter")
    page.wait_for_timeout(300)


def open_voice_modal(page):
    """Upload the dummy file and click through to the speaker (Speaker 1) modal."""
    fi = page.locator("input[type='file']").first
    fi.wait_for(state="attached", timeout=TIMEOUT)
    fi.set_input_files(str(DUMMY_AUDIO))
    page.get_by_role("button", name="Upload File").click(timeout=TIMEOUT)
    # the pickVoiceModal appears once upload is accepted (slow on slow links)
    page.wait_for_selector(VOICE_MODAL, timeout=TIMEOUT)
    page.wait_for_timeout(1500)


def disable_pro(page):
    """Click the Pro toggle so Pro voices are filtered out."""
    try:
        tog = page.locator(PRO_TOGGLE)
        if tog.count() > 0:
            tog.first.click(timeout=6000)
            page.wait_for_timeout(500)
    except Exception:
        pass


def scrape_speakers(page):
    """Scroll the voice grid and collect every non-Pro speaker name."""
    seen, seen_set = [], set()
    grid = page.locator(VOICE_MODAL)
    stale = 0
    for _ in range(120):
        labels = page.locator(VOICE_LABEL)
        before = len(seen)
        for i in range(labels.count()):
            t = (labels.nth(i).inner_text() or "").strip()
            if t and t not in seen_set:
                seen_set.add(t); seen.append(t)
        stale = stale + 1 if len(seen) == before else 0
        if stale >= 5:
            break
        try:
            grid.evaluate("el => el.scrollTop = el.scrollTop + el.clientHeight")
        except Exception:
            break
        page.wait_for_timeout(150)
    return seen


def _new_session(pw):
    """Launch a fresh headless browser + context + page (closed by caller)."""
    browser = pw.chromium.launch(headless=True, args=["--no-first-run", "--lang=en-US"])
    ctx = browser.new_context(locale="en-US", accept_downloads=True)
    page = ctx.new_page()
    page.set_default_timeout(TIMEOUT)
    page.set_default_navigation_timeout(NAV_TIMEOUT)
    return browser, ctx, page


def main():
    if not DUMMY_AUDIO.exists():
        print("ERROR: need a dummy audio at " + str(DUMMY_AUDIO) + " (any short mp3).")
        sys.exit(1)

    # Resume: keep targets already scraped (non-empty) from a previous run.
    result = {}
    if OUT.exists():
        try:
            result = json.loads(OUT.read_text(encoding="utf-8"))
        except Exception:
            result = {}

    with sync_playwright() as pw:
        # First pass: a throwaway session just to read the full target list.
        print("opening " + URL + " (reading target list) ...")
        browser, ctx, page = _new_session(pw)
        page.goto(URL, wait_until="domcontentloaded")
        try:
            page.get_by_role("dialog", name="Onboarding").wait_for(state="visible", timeout=20000)
        except Exception:
            print("  (no Onboarding dialog by name - continuing)")
        targets = read_target_list(page)
        ctx.close(); browser.close()
        print("found " + str(len(targets)) + " target languages.")

        # Each target gets its OWN fresh browser; previous is closed first.
        for idx, target in enumerate(targets, 1):
            if result.get(target):
                print("[" + str(idx) + "/" + str(len(targets)) + "] " + target + " - already done, skipping")
                continue
            print("[" + str(idx) + "/" + str(len(targets)) + "] target: " + target)
            browser, ctx, page = _new_session(pw)
            try:
                page.goto(URL, wait_until="domcontentloaded")
                try:
                    page.get_by_role("dialog", name="Onboarding").wait_for(state="visible", timeout=20000)
                except Exception:
                    pass
                set_languages(page, SOURCE_LANGUAGE, target)
                open_voice_modal(page)
                disable_pro(page)
                names = scrape_speakers(page)
                result[target] = names
                print("    " + str(len(names)) + " non-pro speakers")
            except PWTimeout:
                print("    TIMEOUT - skipped")
                result.setdefault(target, [])
            except Exception as e:
                print("    ERROR: " + str(e))
                result.setdefault(target, [])
            finally:
                # close THIS browser before starting the next pair
                try:
                    ctx.close()
                except Exception:
                    pass
                try:
                    browser.close()
                except Exception:
                    pass
            # save progress after each target so a crash mid-run keeps what we have
            OUT.write_text(json.dumps(result, indent=2, ensure_ascii=False), encoding="utf-8")

    print("\nwritten -> " + str(OUT.resolve()))
    print("targets scraped: " + str(len(result)))


if __name__ == "__main__":
    try:
        main()
    except Exception as e:
        print("FATAL: " + str(e))
        sys.exit(1)
```

## Run it

```plain
python scrape_speakers.py
```

It writes `speakers_scraped.json` as `target -> [speakers]`, **saving after every target** so a mid-run crash keeps progress. To turn it into your final `languages.json`, nest it under the source:

```json
{ "Hindi (india)": { /* contents of speakers_scraped.json */ } }
```

## Where I might need you
I inferred a few things from the screenshots; if any step times out, send a screenshot of that moment and I'll re-point:
*   **Modal-open path:** I assumed the speaker modal opens after `Upload File` (same as Stage 1). If it actually opens via a different click (e.g. a "Speaker 1" chip), tell me and I'll swap `open_voice_modal`.
*   **Pro toggle direction:** clicking `.termsCheckbox` might _show_ Pro instead of hiding it, depending on its default state. If the output includes Pro voices, I'll invert the logic (read state first, only toggle to the "free-only" position).
*   **Scroll container:** if names stop partway, the scrollable element may be a child of `.pickVoiceModal` rather than the modal itself; a screenshot of the scrollbar area tells me which to scroll.