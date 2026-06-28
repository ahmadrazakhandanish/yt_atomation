# Scraper Patches

# Scraper Patches
Dedicated page for `.bat` patches that target the **scrapers** (`scrap.py` Step 1, `scrap2.py` Step 2). Same hard rules as the maestra patches: `pushd "%~dp0"`, payload after `#==PYPAYLOAD==` extracted via PowerShell `LastIndexOf`, straight quotes only, no multi-line f-strings, backup to `<file>.bak`, per-step report, idempotent. Run from `D:\youtube automation`. After each run, paste the printed report + log before moving on.

* * *
## Patch S1 - [scrap2.py](http://scrap2.py): real retry for timed-out targets
**Problem.** In the last full run, 11 targets hit `TIMEOUT - skipped` (Galician, Icelandic, Kannada, Macedonian, Malay, Marathi, Persian, Russian, Spanish, Swahili, Uzbek). The old resume logic skips a target only when `result.get(target)` is truthy, and a timeout writes `[]` (falsy) - so a re-run _would_ retry them, but only **once per run**, and on the slow link one attempt often times out again. Worse, a **genuine** "0 non-pro speakers" (Basque, Belarusian, Haitian Creole, Latin, Luxembourgish, Scottish Gaelic, Ukranian) is _also_ saved as `[]`, so the file alone can't tell a real zero from a timeout - meaning naive retry-empties would re-scrape the real zeros forever.

**Fix.** Introduce a sidecar status file `_scrape_status.json` (`target -> "ok" | "timeout"`) and an in-run retry loop:
*   A target is **skipped** only when its status is `ok` (not merely because it has a non-empty list).
*   Each pending/timeout target gets up to `MAX_RETRIES` (default 3) fresh-browser attempts.
*   If an attempt **loads the modal and scrapes cleanly** (even with 0 speakers) -> status `ok`, never retried again. This is how real zeros stop looping.
*   If all attempts **timeout/error** -> status `timeout`, left for the next run.
*   Migration on first patched run: any target that already has speakers becomes `ok`; empty lists stay pending and get retried once (real zeros self-confirm to `ok`, the 11 timeouts get up to 3 tries).

`speakers_scraped.json` keeps its existing `{target: [speakers]}` shape, so the downstream `languages.json` build is unaffected.

Save as **`patchS1_scraper_retry.bat`** in `D:\youtube automation`, then run it. After it reports `ok`, just re-run `python scrap2.py` - it will only hammer the timeout targets.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "scrap2.py" (
  echo [ERROR] scrap2.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patchS1.py' -Value $p -Encoding UTF8"

python "_patchS1.py"
del "_patchS1.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("scrap2.py")
if not TARGET.exists():
    print("[ERROR] scrap2.py not found."); sys.exit(1)

src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

def do_replace(label, old, new, guard):
    global src
    if guard in src:
        report.append((label, "skipped (already present)")); return
    if old not in src:
        report.append((label, "anchor NOT found")); return
    src = src.replace(old, new, 1)
    report.append((label, "ok"))

# --- Edit 1: constants ---
old1 = 'OUT = Path("speakers_scraped.json")'
new1 = '''OUT = Path("speakers_scraped.json")
STATUS_OUT = Path("_scrape_status.json")   # sidecar: target -> ok | timeout
MAX_RETRIES = 3                            # attempts per pending/timeout target'''
do_replace("constants STATUS_OUT/MAX_RETRIES", old1, new1, "STATUS_OUT = Path(")

# --- Edit 2: attempt_scrape helper inserted before main() ---
func = '''def attempt_scrape(pw, target):
    # One fresh-session attempt for a target. Returns the speaker list.
    # Raises on timeout/error so the caller can retry.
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
        return names
    finally:
        try:
            ctx.close()
        except Exception:
            pass
        try:
            browser.close()
        except Exception:
            pass


'''
old2 = "def main():"
new2 = func + "def main():"
do_replace("attempt_scrape helper", old2, new2, "def attempt_scrape(")

# --- Edit 3: load status + migration ---
old3 = '''    result = {}
    if OUT.exists():
        try:
            result = json.loads(OUT.read_text(encoding="utf-8"))
        except Exception:
            result = {}'''
new3 = '''    result = {}
    if OUT.exists():
        try:
            result = json.loads(OUT.read_text(encoding="utf-8"))
        except Exception:
            result = {}
    status = {}
    if STATUS_OUT.exists():
        try:
            status = json.loads(STATUS_OUT.read_text(encoding="utf-8"))
        except Exception:
            status = {}
    # Migration: targets that already have speakers count as ok.
    # Empty lists stay pending (retried) until a clean run confirms them.
    for _t, _v in result.items():
        if _v and _t not in status:
            status[_t] = "ok"'''
do_replace("status load + migration", old3, new3, "if STATUS_OUT.exists():")

# --- Edit 4: resume skip uses status ---
old4 = '''            if result.get(target):
                print("[" + str(idx) + "/" + str(len(targets)) + "] " + target + " - already done, skipping")
                continue'''
new4 = '''            if status.get(target) == "ok":
                print("[" + str(idx) + "/" + str(len(targets)) + "] " + target + " - already ok, skipping")
                continue'''
do_replace("resume skip uses status", old4, new4, 'status.get(target) == "ok"')

# --- Edit 5: per-target retry loop ---
old5 = '''            print("[" + str(idx) + "/" + str(len(targets)) + "] target: " + target)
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
                try:
                    ctx.close()
                except Exception:
                    pass
                try:
                    browser.close()
                except Exception:
                    pass
            OUT.write_text(json.dumps(result, indent=2, ensure_ascii=False), encoding="utf-8")'''
new5 = '''            print("[" + str(idx) + "/" + str(len(targets)) + "] target: " + target)
            ok = False
            for attempt in range(1, MAX_RETRIES + 1):
                try:
                    names = attempt_scrape(pw, target)
                    result[target] = names
                    status[target] = "ok"
                    ok = True
                    print("    " + str(len(names)) + " non-pro speakers (attempt " + str(attempt) + ")")
                    break
                except PWTimeout:
                    print("    TIMEOUT - attempt " + str(attempt) + "/" + str(MAX_RETRIES))
                except Exception as e:
                    print("    ERROR (attempt " + str(attempt) + "/" + str(MAX_RETRIES) + "): " + str(e))
            if not ok:
                result.setdefault(target, [])
                status[target] = "timeout"
                print("    still failing after " + str(MAX_RETRIES) + " attempts - left for next run")
            OUT.write_text(json.dumps(result, indent=2, ensure_ascii=False), encoding="utf-8")
            STATUS_OUT.write_text(json.dumps(status, indent=2, ensure_ascii=False), encoding="utf-8")'''
do_replace("per-target retry loop", old5, new5, "for attempt in range(1, MAX_RETRIES + 1):")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch S1 report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: scrap2.py.bak")
print("Done. Re-run: python scrap2.py  (retries only timeout targets; ok ones skipped)")
```

### Expected report (all `ok` on a clean first run)

```plain
=== Patch S1 report ===
  - constants STATUS_OUT/MAX_RETRIES: ok
  - attempt_scrape helper: ok
  - status load + migration: ok
  - resume skip uses status: ok
  - per-target retry loop: ok
Backup: scrap2.py.bak
```

If any line says `anchor NOT found`, your local `scrap2.py` differs from the doc copy at that spot - paste the report and I'll re-point the anchor. After a green report, run `python scrap2.py`: it skips everything already `ok` and only retries the 11 timeout targets (up to 3 attempts each, saving after every one).
### Notes / next ideas
*   `MAX_RETRIES` is a constant near the top of `scrap2.py` if you want more than 3 on a really bad link.
*   If a target keeps timing out across runs, raise `TIMEOUT`/`NAV_TIMEOUT` or check whether it's a CJK-style block (Patch 8 territory in the main file).
*   Same retry pattern can be ported to `scrap.py` (Step 1) later if the language scrape ever flakes.