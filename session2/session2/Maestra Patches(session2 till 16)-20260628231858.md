# Maestra Patches(session2)

# Maestra Patches
Dedicated page for `.bat` patches that target [**maestra.py**](http://maestra.py) (patches 1-8 history lives in the Stage 0 implementation page; new patches 9+ land here). Same hard rules: `pushd "%~dp0"`, payload after `#==PYPAYLOAD==` extracted via PowerShell `LastIndexOf`, straight quotes only, no escapes / no multi-line f-strings (use triple-quoted blocks), backup to `maestra.py.bak`, per-step report, idempotent. Run from `D:\youtube automation`. Paste the printed report + run log before moving on.

* * *
## Patch 9 - type + fuzzy language selection (source + target)
**Why.** Now that `languages.json` carries the full scraped catalog, source/target strings vary in casing and spelling (e.g. `Hindi (india)` vs `hindi`, `Chinese (Simplified)` vs `chinese`). The old `select_languages_fast` did `fill(text)` then blind `press("Enter")`, which commits whatever react-select happens to highlight, so a near-miss string picks the wrong language or nothing.

**Fix.** Add `_type_and_pick(page, control, input_id, query, tag, what)`: it opens the control, types the query, reads the rendered `[role="option"]` items, and clicks the **best fuzzy match** (exact > startswith > contains > `difflib` ratio). Falls back to the old `Enter` behavior if nothing scores >= 0.5. Both the **source** and **target** dropdowns now route through it. The speaker pick already uses the search-box exact match (Patch 6) and is untouched here.

Save as **`patch9_fuzzy_langs.bat`** in `D:\youtube automation`, run it, paste the report.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch9.py' -Value $p -Encoding UTF8"

python "_patch9.py"
del "_patch9.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

HELPER = '''def _type_and_pick(page, control_locator, input_id, query, tag, what):
    """Type into a react-select control and fuzzy-pick the closest rendered option."""
    import difflib
    q = (query or "").strip()
    try:
        page.locator(control_locator).first.click()
    except Exception:
        try:
            page.locator(input_id).click()
        except Exception:
            pass
    box = page.locator(input_id)
    try:
        box.fill("")
        box.fill(q)
    except Exception:
        pass
    page.wait_for_timeout(500)  # let the menu filter (slow link)
    try:
        page.wait_for_selector('[role="option"]', timeout=DEFAULT_TIMEOUT_MS)
    except Exception:
        pass
    opts = page.locator('[role="option"]')
    try:
        count = opts.count()
    except Exception:
        count = 0
    ql = q.lower()
    best_i, best_text, best_score = -1, None, -1.0
    for i in range(count):
        try:
            t = (opts.nth(i).inner_text() or "").strip()
        except Exception:
            continue
        tl = t.lower()
        if not tl:
            continue
        if tl == ql:
            score = 1.0
        elif tl.startswith(ql):
            score = 0.95
        elif ql and ql in tl:
            score = 0.85
        else:
            score = difflib.SequenceMatcher(None, ql, tl).ratio()
        if score > best_score:
            best_i, best_text, best_score = i, t, score
    if best_i >= 0 and best_score >= 0.5:
        log(tag, what + " match -> '" + str(best_text) + "' (" + str(round(best_score, 2)) + ")")
        try:
            opts.nth(best_i).click()
            return True
        except Exception:
            pass
    log(tag, what + " -> no confident match, pressing Enter on typed text")
    try:
        box.press("Enter")
    except Exception:
        pass
    return False


'''

do_replace("insert _type_and_pick helper",
           "def select_languages_fast(page, tag, job=None):",
           HELPER + "def select_languages_fast(page, tag, job=None):",
           "def _type_and_pick(")

old_src = '''    page.locator(".css-8jlh21").first.click()
    page.locator("#react-select-4-input").fill(job.source if job else SOURCE_LANGUAGE_OPTION_TEXT)
    page.locator("#react-select-4-input").press("Enter")'''
new_src = '''    _type_and_pick(page, ".css-8jlh21", "#react-select-4-input",
                   job.source if job else SOURCE_LANGUAGE_OPTION_TEXT, tag, "source")'''
do_replace("source: type+fuzzy", old_src, new_src, '_type_and_pick(page, ".css-8jlh21"')

old_tgt = '''    page.locator(".css-gg3tq8-control > .css-14ef2ah > .css-8jlh21").click()
    page.locator("#react-select-5-input").fill(job.target if job else TARGET_LANGUAGE_OPTION_TEXT)
    page.locator("#react-select-5-input").press("Enter")'''
new_tgt = '''    _type_and_pick(page, ".css-gg3tq8-control > .css-14ef2ah > .css-8jlh21", "#react-select-5-input",
                   job.target if job else TARGET_LANGUAGE_OPTION_TEXT, tag, "target")'''
do_replace("target: type+fuzzy", old_tgt, new_tgt, 'job.target if job else TARGET_LANGUAGE_OPTION_TEXT, tag, "target")')

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 9 report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done.")
```

### Expected report (clean run)

```plain
=== Patch 9 report ===
  - insert _type_and_pick helper: ok
  - source: type+fuzzy: ok
  - target: type+fuzzy: ok
Backup: maestra.py.bak
```

Any `anchor NOT found` means your local `select_languages_fast` differs from the doc copy at that spot, paste the report and I'll re-point. The helper uses `difflib` (stdlib, imported locally) and the existing `log` / `DEFAULT_TIMEOUT_MS`, so no import-block edits.
### Notes / next ideas
*   Threshold is `0.5`; raise it if a wrong language ever sneaks through, lower it if a valid one gets rejected.
*   Same `_type_and_pick` pattern can back a fuzzy speaker fallback in `_select_voice` later if exact-text ever misses.
*   Still open: centralize the brittle css-hash selectors into one dict (fuzzy fixes text matching, not selector drift).
* * *
## Patch 10 - Stage 0 GUI popup: type-ahead search in the dropdowns
**Why.** Patch 9 fixed fuzzy matching on the **website** (Stage 1 automation). It does NOT touch the Tkinter **Stage 0 popup** (`ask_job_config`), whose three combos are `state="readonly"`, scroll-only, no typing. With the full scraped catalog (English alone ~184 speakers) that popup is unusable: you can't jump to a voice by name. This is the "no fuzzy search is here" gap in the popup itself.

**Fix.** Make all three combos editable and attach a `_typeahead` helper that filters the list live as you type (case-insensitive substring), recomputing from the catalog each keystroke so the cascade still holds (source resets target, target resets speaker). `confirm()` is hardened to validate the typed text against the catalog so an editable box can't pass an invalid pick. Complements Patch 9 (website matching); they live at different layers and don't overlap.

Save as **`patch10_stage0_search.bat`** in `D:\youtube automation`, run it, then launch the GUI and test Stage 0: type in any box and the list narrows.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch10.py' -Value $p -Encoding UTF8"

python "_patch10.py"
del "_patch10.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

# --- A: source combobox editable ---
do_replace(
    "src_box editable",
    '    src_box = ttk.Combobox(win, textvariable=src_var, state="readonly", values=list(catalog.keys()), width=30)',
    '    src_box = ttk.Combobox(win, textvariable=src_var, values=list(catalog.keys()), width=30)',
    'textvariable=src_var, values=list(catalog.keys()), width=30)')

# --- B: target combobox editable ---
do_replace(
    "tgt_box editable",
    '    tgt_box = ttk.Combobox(win, textvariable=tgt_var, state="readonly", values=[], width=30)',
    '    tgt_box = ttk.Combobox(win, textvariable=tgt_var, values=[], width=30)',
    'textvariable=tgt_var, values=[], width=30)')

# --- C: speaker combobox editable ---
do_replace(
    "spk_box editable",
    '    spk_box = ttk.Combobox(win, textvariable=spk_var, state="readonly", values=[], width=30)',
    '    spk_box = ttk.Combobox(win, textvariable=spk_var, values=[], width=30)',
    'textvariable=spk_var, values=[], width=30)')

# --- D: attach type-ahead fuzzy filtering ---
old_d = '''    src_box.bind("<<ComboboxSelected>>", on_src)
    tgt_box.bind("<<ComboboxSelected>>", on_tgt)'''
new_d = '''    src_box.bind("<<ComboboxSelected>>", on_src)
    tgt_box.bind("<<ComboboxSelected>>", on_tgt)
    def _typeahead(combo, getter):
        def _f(event=None):
            if event is not None and event.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                return
            txt = combo.get().lower()
            vals = getter()
            combo["values"] = [v for v in vals if txt in v.lower()] if txt else list(vals)
            if txt:
                try:
                    combo.tk.call("ttk::combobox::Post", combo)
                    combo.focus_set()
                    combo.icursor("end")
                except Exception:
                    pass
        combo.bind("<KeyRelease>", _f)
    _typeahead(src_box, lambda: list(catalog.keys()))
    _typeahead(tgt_box, lambda: list(catalog.get(src_var.get(), {}).keys()))
    _typeahead(spk_box, lambda: catalog.get(src_var.get(), {}).get(tgt_var.get(), []))'''
do_replace("type-ahead filtering", old_d, new_d, "def _typeahead(combo, getter):")

# --- E: harden confirm() to validate typed values ---
old_e = '''    def confirm():
        if not (src_var.get() and tgt_var.get() and spk_var.get()):
            messagebox.showwarning("Incomplete", "Pick source, target and speaker."); return
        result["job"] = JobConfig(src_var.get(), tgt_var.get(), spk_var.get()); win.destroy()'''
new_e = '''    def confirm():
        s = src_var.get(); t = tgt_var.get(); k = spk_var.get()
        if s not in catalog or t not in catalog.get(s, {}) or k not in catalog.get(s, {}).get(t, []):
            messagebox.showwarning("Invalid", "Pick valid source, target and speaker from the lists."); return
        result["job"] = JobConfig(s, t, k); win.destroy()'''
do_replace("harden confirm()", old_e, new_e, "Pick valid source, target and speaker from the lists.")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 10 report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done. Launch the GUI and test Stage 0: type to filter each dropdown.")
```

### Expected report (clean run)

```plain
=== Patch 10 report ===
  - src_box editable: ok
  - tgt_box editable: ok
  - spk_box editable: ok
  - type-ahead filtering: ok
  - harden confirm(): ok
Backup: maestra.py.bak
```

Any `anchor NOT found` means your local `ask_job_config` differs from the doc copy, paste the report and I'll re-point. After a green run, open the GUI: typing in Spoken / Target / Speaker filters each list live, and Confirm rejects anything not in the catalog.
### Notes
*   If the live re-post of the dropdown misbehaves on your Tk build, the try/except degrades it to filter-only (type, then open the dropdown). Functionality preserved either way.
*   Patch 9 (website `_type_and_pick`) and Patch 10 (GUI popup `_typeahead`) are independent: one hardens the automation, the other fixes the human-facing picker.
* * *
## Patch 11 - Stage 0 popup: fix focus loss while typing (depends on Patch 10)
**Symptom.** After Patch 10, every keystroke in a Stage 0 box forces you to click again before typing the next character.

**Root cause.** Patch 10's `_typeahead` calls `combo.tk.call("ttk::combobox::Post", combo)` on every `KeyRelease`. `Post` opens the dropdown and moves keyboard focus onto the popdown listbox, so the entry loses focus after each character. The `focus_set()` right after doesn't reliably win the race, hence the click-per-character behavior.

**Fix.** Stop re-posting the dropdown on every keystroke. Filter the values silently so focus never leaves the entry, and let the list refresh in place: if the dropdown is already open it updates live, and pressing **Down** opens the filtered list on demand. Typing is now continuous. This replaces only the inner focus-stealing block from Patch 10, so Patch 10 must be applied first.

Save as **`patch11_stage0_focus.bat`** in `D:\youtube automation`, run it, then launch the GUI and type a full word into a Stage 0 box without clicking between characters.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch11.py' -Value $p -Encoding UTF8"

python "_patch11.py"
del "_patch11.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

# Replace Patch 10's focus-stealing Post block with a focus-safe refresh.
old_block = '''            txt = combo.get().lower()
            vals = getter()
            combo["values"] = [v for v in vals if txt in v.lower()] if txt else list(vals)
            if txt:
                try:
                    combo.tk.call("ttk::combobox::Post", combo)
                    combo.focus_set()
                    combo.icursor("end")
                except Exception:
                    pass'''
new_block = '''            txt = combo.get().lower()
            vals = getter()
            combo["values"] = [v for v in vals if txt in v.lower()] if txt else list(vals)
            # Do NOT re-post the dropdown here: Post steals focus to the listbox
            # and forces a click per character. Keep focus on the entry; the user
            # presses Down to open the filtered list, or it refreshes in place if open.
            try:
                combo.icursor("end")
            except Exception:
                pass'''
do_replace("focus-safe typeahead", old_block, new_block,
           "Do NOT re-post the dropdown here")

# Open the filtered list on Down without fighting focus while typing.
old_bind = '''        combo.bind("<KeyRelease>", _f)
    _typeahead(src_box, lambda: list(catalog.keys()))'''
new_bind = '''        combo.bind("<KeyRelease>", _f)
        def _open(event=None):
            try:
                combo.event_generate("<Down>")
            except Exception:
                pass
        combo.bind("<Control-space>", _open)
    _typeahead(src_box, lambda: list(catalog.keys()))'''
do_replace("ctrl-space opens list", old_bind, new_bind, "_open(event=None):")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 11 report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done. Type a full word into a Stage 0 box without clicking; press Down to see matches.")
```

### Expected report (clean run)

```plain
=== Patch 11 report ===
  - focus-safe typeahead: ok
  - ctrl-space opens list: ok
Backup: maestra.py.bak
```

If `focus-safe typeahead` says `anchor NOT found`, Patch 10 isn't applied (or your local copy differs), apply Patch 10 first, then paste the report. After a green run: type continuously to filter, press **Down** to drop the filtered list, Enter/click to pick.
### Notes
*   Tradeoff: the list no longer auto-pops on every keystroke (that was the bug). Filtering is still live; you just open it with Down when you want to see/scroll matches. This is the standard Tk autocomplete-combobox behavior.
*   If you'd rather it auto-open, the only reliable way is a custom Toplevel+Listbox widget instead of ttk.Combobox; bigger rewrite, say the word and I'll spec it.
* * *
## Patch 12 - Proxy source languages (Normal / Proxy categories in Stage 0)
**Why.** Some languages exist only as **targets** in maestra and recognize poorly (or not at all) as a **source**. For those, the audio's true language is substituted with a linguistically close **proxy source** that maestra handles well. The user supplied a 16-row proxy table (weak source -> proxy source, intermediate = English, + reason).

**Design decision (important).** This implements proxy as a **one-hop source substitution**: when proxy mode is chosen, `JobConfig.source` becomes the **proxy** (e.g. Persian) that gets typed into maestra, and the original weak language is kept in `JobConfig.desired_source` for the record. The `intermediate` (English) and `reason` are stored as metadata only; maestra still does a single source->target dub. This is NOT a two-hop pivot (weak -> English -> target as two separate dubs). If true pivoting is wanted later, that's a separate, bigger pipeline patch.

**What it does.**\\n- Writes `proxy_map.json` (the 16 rows) next to `maestra.py`, only if missing so edits survive.\\n- Adds `load_proxy_map()` (non-fatal if the file is absent: returns `{}`).\\n- Extends `JobConfig` with `desired_source`, `intermediate`, `proxy_reason` (all defaulted, so existing callers/CLI keep working).\\n- Rewrites `ask_job_config` with a **Source mode** toggle: **Normal** (real catalog sources) vs **Proxy** (weak languages). In Proxy mode the source list = the weak languages, the cascade (target + speaker) resolves off the **proxy's** catalog entry, and a line shows `weak -> via proxy -> English | reason`.\\n- The popup keeps the focus-safe type-ahead (bakes in Patch 11's fix) and a hardened `confirm()` that validates against the catalog / proxy map.\\n\\n**Dependency to verify.** Each proxy name (Persian, Turkish, Arabic, Vietnamese, Thai, Hindi, Chinese (Simplified), Swahili, Indonesian, Bengali, French, Irish, Russian, Spanish) must exist as a **source key** in your `languages.json`, otherwise the proxy's target/speaker cascade comes back empty. If a proxy shows no targets, fix the spelling in `proxy_map.json` to match your catalog's source key (no code change).\\n\\n> This patch replaces the whole `JobConfig` block and the whole `ask_job_config` function by slicing between stable `def`/`class` boundaries, so it is immune to whatever Patch 10/11 changed inside `ask_job_config`. It also makes Patch 11 redundant (the fixed type-ahead is baked in).\\n\\nSave as **`patch12_proxy_sources.bat`** in `D:\\youtube automation`, run it, paste the report, then launch the GUI and toggle Proxy mode in Stage 0.\\n\\n`python\n@echo off\nsetlocal\npushd \"%~dp0\"\n\nif not exist \"maestra.py\" (\n echo [ERROR] maestra.py not found next to this bat.\n popd & pause & exit /b 1\n)\n\npowershell -NoProfile -Command \"$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch12.py' -Value $p -Encoding UTF8\"\n\npython \"_patch12.py\"\ndel \"_patch12.py\"\npopd\npause\ngoto :eof\n#==PYPAYLOAD==\nimport json, shutil, sys\nfrom pathlib import Path\n\nTARGET = Path(\"maestra.py\")\nif not TARGET.exists():\n print(\"[ERROR] maestra.py not found.\"); sys.exit(1)\n\nsrc = TARGET.read_text(encoding=\"utf-8\")\nshutil.copyfile(str(TARGET), str(TARGET) + \".bak\")\nreport = []\n\ndef replace_region(label, start_marker, end_marker, new_text, guard):\n global src\n if guard in src:\n report.append((label, \"skipped (already present)\")); return\n i = src.find(start_marker)\n if i == -1:\n report.append((label, \"start anchor NOT found\")); return\n j = src.find(end_marker, i + len(start_marker))\n if j == -1:\n report.append((label, \"end anchor NOT found\")); return\n src = src[:i] + new_text + src[j:]\n report.append((label, \"ok\"))\n\n# --- write proxy_map.json (only if missing) ---\nPROXY = Path(\"proxy_map.json\")\nif PROXY.exists():\n report.append((\"proxy_map.json\", \"exists (left untouched)\"))\nelse:\n data = {\n \"_comment\": \"Weak source languages that cannot be used directly as source. Route through proxy. weak -> {proxy, intermediate, reason}\",\n \"Pashto\": {\"proxy\": \"Persian\", \"intermediate\": \"English\", \"reason\": \"Best real-world results for Pashto recognition\"},\n \"Uzbek\": {\"proxy\": \"Turkish\", \"intermediate\": \"English\", \"reason\": \"Same Turkic language family\"},\n \"Amharic\": {\"proxy\": \"Arabic\", \"intermediate\": \"English\", \"reason\": \"Closest supported speech model\"},\n \"Khmer\": {\"proxy\": \"Vietnamese\", \"intermediate\": \"English\", \"reason\": \"Regional linguistic similarity\"},\n \"Lao\": {\"proxy\": \"Thai\", \"intermediate\": \"English\", \"reason\": \"Closely related languages\"},\n \"Nepali\": {\"proxy\": \"Hindi\", \"intermediate\": \"English\", \"reason\": \"Very high lexical similarity\"},\n \"Mongolian\": {\"proxy\": \"Chinese (Simplified)\", \"intermediate\": \"English\", \"reason\": \"Best supported regional model\"},\n \"Somali\": {\"proxy\": \"Swahili\", \"intermediate\": \"English\", \"reason\": \"Closest widely supported African language\"},\n \"Javanese\": {\"proxy\": \"Indonesian\", \"intermediate\": \"English\", \"reason\": \"Very high mutual intelligibility\"},\n \"Sundanese\": {\"proxy\": \"Indonesian\", \"intermediate\": \"English\", \"reason\": \"Closely related language\"},\n \"Assamese\": {\"proxy\": \"Bengali\", \"intermediate\": \"English\", \"reason\": \"Same Indo-Aryan branch\"},\n \"Haitian Creole\": {\"proxy\": \"French\", \"intermediate\": \"English\", \"reason\": \"French-based creole\"},\n \"Scottish Gaelic\": {\"proxy\": \"Irish\", \"intermediate\": \"English\", \"reason\": \"Closest Celtic language\"},\n \"Belarusian\": {\"proxy\": \"Russian\", \"intermediate\": \"English\", \"reason\": \"Highest recognition compatibility\"},\n \"Basque\": {\"proxy\": \"Spanish\", \"intermediate\": \"English\", \"reason\": \"Best available regional proxy\"},\n \"Galician\": {\"proxy\": \"Spanish\", \"intermediate\": \"English\", \"reason\": \"Very close linguistic relationship\"}\n }\n PROXY.write_text(json.dumps(data, indent=2, ensure_ascii=False), encoding=\"utf-8\")\n report.append((\"proxy_map.json\", \"created (16 rows)\"))\n\n# --- replace JobConfig block + insert load_proxy_map ---\nLOADER_AND_JOB = '''PROXY_CONFIG_PATH = Path(\"proxy_map.json\")\n\ndef load_proxy_map():\n # weak source -> {proxy, intermediate, reason}. Non-fatal if missing.\n if not PROXY_CONFIG_PATH.exists():\n return {}\n try:\n raw = json.loads(PROXY_CONFIG_PATH.read_text(encoding=\"utf-8\"))\n except Exception as e:\n print(\"WARNING: could not parse \" + str(PROXY_CONFIG_PATH) + \": \" + str(e))\n return {}\n return {k: v for k, v in raw.items() if isinstance(v, dict)}\n\n@dataclass\nclass JobConfig:\n source: str\n target: str\n speaker: str\n desired_source: str = \"\"\n intermediate: str = \"\"\n proxy_reason: str = \"\"\n\n'''\nreplace_region(\"loader + JobConfig\",\n \"@dataclass\\nclass JobConfig:\",\n \"def ask_job_config(parent=None):\",\n LOADER_AND_JOB,\n \"def load_proxy_map(\")\n\n# --- replace ask_job_config entirely (Normal/Proxy categories) ---\nNEW_ASK = '''def ask_job_config(parent=None):\n catalog = load_catalog()\n proxy_map = load_proxy_map()\n if tk is None:\n s = next(iter(catalog)); t = next(iter(catalog[s])); return JobConfig(s, t, catalog[s][t][0], s, \"\", \"\")\n owns = False\n if parent is None:\n parent = tk.Tk(); parent.withdraw(); owns = True\n win = tk.Toplevel(parent); win.title(\"Stage 0 - Languages and speaker\")\n win.geometry(\"540x370\"); win.grab_set()\n result = {\"job\": None}\n mode_var = tk.StringVar(value=\"normal\")\n src_var = tk.StringVar(); tgt_var = tk.StringVar(); spk_var = tk.StringVar()\n\n mode_frame = tk.Frame(win)\n mode_frame.grid(row=0, column=0, columnspan=2, sticky=\"w\", padx=10, pady=(10, 2))\n tk.Label(mode_frame, text=\"Source mode:\").pack(side=\"left\")\n tk.Radiobutton(mode_frame, text=\"Normal\", variable=mode_var, value=\"normal\").pack(side=\"left\", padx=4)\n tk.Radiobutton(mode_frame, text=\"Proxy (weak source)\", variable=mode_var, value=\"proxy\").pack(side=\"left\", padx=4)\n\n tk.Label(win, text=\"Spoken language\").grid(row=1, column=0, sticky=\"w\", padx=10, pady=8)\n src_box = ttk.Combobox(win, textvariable=src_var, values=list(catalog.keys()), width=34)\n src_box.grid(row=1, column=1, padx=10, pady=8)\n\n tk.Label(win, text=\"Target language\").grid(row=2, column=0, sticky=\"w\", padx=10, pady=8)\n tgt_box = ttk.Combobox(win, textvariable=tgt_var, values=[], width=34)\n tgt_box.grid(row=2, column=1, padx=10, pady=8)\n\n tk.Label(win, text=\"Speaker\").grid(row=3, column=0, sticky=\"w\", padx=10, pady=8)\n spk_box = ttk.Combobox(win, textvariable=spk_var, values=[], width=34)\n spk_box.grid(row=3, column=1, padx=10, pady=8)\n\n info_var = tk.StringVar(value=\"\")\n info_lbl = tk.Label(win, textvariable=info_var, fg=\"#555555\", wraplength=500, justify=\"left\")\n info_lbl.grid(row=4, column=0, columnspan=2, sticky=\"w\", padx=10, pady=(0, 6))\n\n def effective_source():\n if mode_var.get() == \"proxy\":\n info = proxy_map.get(src_var.get())\n if info:\n return info.get(\"proxy\", \"\")\n return src_var.get()\n\n def source_values():\n if mode_var.get() == \"proxy\":\n return list(proxy_map.keys())\n return list(catalog.keys())\n\n def refresh_info():\n if mode_var.get() == \"proxy\":\n info = proxy_map.get(src_var.get())\n if info:\n via = info.get(\"proxy\", \"?\"); inter = info.get(\"intermediate\", \"English\"); reason = info.get(\"reason\", \"\")\n info_var.set(src_var.get() + \" -> via \" + via + \" -> \" + inter + \" | \" + reason)\n else:\n info_var.set(\"Pick a weak source language to route through a proxy.\")\n else:\n info_var.set(\"\")\n\n def on_mode(*_):\n src_box[\"values\"] = source_values()\n src_var.set(\"\"); tgt_var.set(\"\"); spk_var.set(\"\")\n tgt_box[\"values\"] = []; spk_box[\"values\"] = []\n refresh_info()\n mode_var.trace_add(\"write\", on_mode)\n\n def on_src(_=None):\n es = effective_source()\n tgt_box[\"values\"] = list(catalog.get(es, {}).keys())\n tgt_var.set(\"\"); spk_box[\"values\"] = []; spk_var.set(\"\")\n refresh_info()\n def on_tgt(_=None):\n es = effective_source()\n spk_box[\"values\"] = catalog.get(es, {}).get(tgt_var.get(), []); spk_var.set(\"\")\n src_box.bind(\"<<ComboboxSelected>>\", on_src)\n tgt_box.bind(\"<<ComboboxSelected>>\", on_tgt)\n\n def _typeahead(combo, getter):\n def _f(event=None):\n if event is not None and event.keysym in (\"Up\", \"Down\", \"Return\", \"Escape\", \"Tab\", \"Left\", \"Right\"):\n return\n txt = combo.get().lower()\n vals = getter()\n combo[\"values\"] = [v for v in vals if txt in v.lower()] if txt else list(vals)\n try:\n combo.icursor(\"end\")\n except Exception:\n pass\n combo.bind(\"<KeyRelease>\", _f)\n _typeahead(src_box, source_values)\n _typeahead(tgt_box, lambda: list(catalog.get(effective_source(), {}).keys()))\n _typeahead(spk_box, lambda: catalog.get(effective_source(), {}).get(tgt_var.get(), []))\n\n def confirm():\n es = effective_source()\n t = tgt_var.get(); k = spk_var.get()\n if mode_var.get() == \"proxy\" and src_var.get() not in proxy_map:\n messagebox.showwarning(\"Invalid\", \"Pick a valid weak source from the Proxy list.\"); return\n if es not in catalog or t not in catalog.get(es, {}) or k not in catalog.get(es, {}).get(t, []):\n messagebox.showwarning(\"Invalid\", \"Pick valid source, target and speaker from the lists.\"); return\n if mode_var.get() == \"proxy\":\n info = proxy_map.get(src_var.get(), {})\n result[\"job\"] = JobConfig(es, t, k, src_var.get(), info.get(\"intermediate\", \"English\"), info.get(\"reason\", \"\"))\n else:\n result[\"job\"] = JobConfig(es, t, k, es, \"\", \"\")\n win.destroy()\n def cancel():\n result[\"job\"] = None; win.destroy()\n ttk.Button(win, text=\"Cancel\", command=cancel).grid(row=5, column=0, sticky=\"w\", padx=10, pady=14)\n ttk.Button(win, text=\"Confirm\", command=confirm).grid(row=5, column=1, sticky=\"e\", padx=10, pady=14)\n win.wait_window()\n if owns:\n parent.destroy()\n return result[\"job\"]\n\n\n'''\nreplace_region(\"ask_job_config rewrite\",\n \"def ask_job_config(parent=None):\",\n \"def resolve_cli_job(args):\",\n NEW_ASK,\n 'mode_var = tk.StringVar(value=\"normal\")')\n\nTARGET.write_text(src, encoding=\"utf-8\")\nprint(\"=== Patch 12 report ===\")\nfor name, st in report:\n print(\" - \" + name + \": \" + st)\nprint(\"Backup: maestra.py.bak | Config: proxy_map.json\")\nprint(\"Done. Launch the GUI, toggle Proxy in Stage 0, pick a weak source.\")\n`\\n\\n### Expected report (clean run)\\n\\n`plain\n=== Patch 12 report ===\n - proxy_map.json: created (16 rows)\n - loader + JobConfig: ok\n - ask_job_config rewrite: ok\nBackup: maestra.py.bak | Config: proxy_map.json\n`\\n\\nAny `start anchor NOT found` / `end anchor NOT found` means your local `JobConfig` / `ask_job_config` boundaries differ, paste the report and I'll re-point. After a green run: in Stage 0, **Normal** behaves as before; **Proxy** lists the 16 weak languages, resolves the cascade off the proxy, and shows the `weak -> via proxy -> English | reason` line.\\n\\n### Notes / open\\n- CLI (`resolve_cli_job`) is unchanged and does not yet support proxy selection; popup only for now. Say the word to add `--proxy-source`.\\n- This is one-hop substitution. True two-hop pivoting (weak -> English -> target) would be a separate pipeline patch.\\n- Verify each proxy exists as a source key in `languages.json`, or fix the name in `proxy_map.json`.
* * *
## Patch 13 - Two-hop proxy pivot + per-target output folders (THE big one)
**Supersedes Patch 12's runtime behavior.** Patch 12 did a one-hop source swap (tell maestra the Pashto audio is Persian, dub straight to target). Patch 13 implements the real flow the user wants: a **two-hop pivot** with a fresh session per hop, plus a folder restructure that applies to **every** run.

**Locked design (Pashto -> Marathi example):**
1. Stage 0 popup, Proxy mode: weak source = Pashto, target = Marathi, pick a **Marathi** speaker.
2. **Hop 1:** each chunk runs the full pipeline with source = **Persian** (the proxy from `proxy_map.json`), target = **English**, fresh profile per chunk. Outputs land in `downloads/voiceovers/english/`. NO cleanup.
3. **Hop 2:** each English clip is fed back as input, **fresh profile + fresh session**, source = **English**, target = **Marathi**. Outputs land in `downloads/voiceovers/marathi/`. 1:1, in sequence, no re-chunking.

**Why fresh session per hop:** reusing a profile that already ran a job drops maestra back into the old project (the "click AI Dubbing" screen) instead of clean onboarding. Hop 2 uses `next_retry_profile()` so every clip gets a brand-new profile dir.

**Folder restructure (all runs, normal + proxy):** outputs go to `downloads/voiceovers/<target>/*.mp3` instead of the old flat `downloads/voiceovers/*.mp3`. A module global `ACTIVE_OUTPUT_DIR` (set per run/hop, same pattern as `HEADFUL_MODE`) drives `download_audio` and `find_missing`/verify. `cleanup_workspace` still keeps everything under `downloads/`, so the `english/` intermediate survives between hops.

**Baked-in decisions:** hop-1 English speaker is auto-picked (first English voice in the catalog), so you only choose the final target voice; cleanup runs only after hop 2; the popup's target/speaker cascade resolves off the populated catalog source (Hindi), since target->speakers is source-independent and `languages.json` only has Hindi as a real source key. This also folds in Patch 11's focus-safe type-ahead, so Patches 11 and 12 are both skipped.

Save as **`patch13_two_hop_proxy.bat`** in `D:\youtube automation`, run it, paste the report, then GUI-test a proxy run.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch13.py' -Value $p -Encoding UTF8"

python "_patch13.py"
del "_patch13.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import json, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

def replace_region(label, start_marker, end_marker, new_text, guard):
    global src
    if guard in src:
        report.append((label, "skipped (already present)")); return
    i = src.find(start_marker)
    if i == -1:
        report.append((label, "start anchor NOT found")); return
    j = src.find(end_marker, i + len(start_marker))
    if j == -1:
        report.append((label, "end anchor NOT found")); return
    src = src[:i] + new_text + src[j:]
    report.append((label, "ok"))

# --- proxy_map.json (only if missing) ---
PROXY = Path("proxy_map.json")
if PROXY.exists():
    report.append(("proxy_map.json", "exists (left untouched)"))
else:
    data = {
        "_comment": "Weak source languages (target-only). Route via proxy. weak -> {proxy, intermediate, reason}",
        "Pashto": {"proxy": "Persian", "intermediate": "English", "reason": "Best real-world results for Pashto recognition"},
        "Uzbek": {"proxy": "Turkish", "intermediate": "English", "reason": "Same Turkic language family"},
        "Amharic": {"proxy": "Arabic", "intermediate": "English", "reason": "Closest supported speech model"},
        "Khmer": {"proxy": "Vietnamese", "intermediate": "English", "reason": "Regional linguistic similarity"},
        "Lao": {"proxy": "Thai", "intermediate": "English", "reason": "Closely related languages"},
        "Nepali": {"proxy": "Hindi", "intermediate": "English", "reason": "Very high lexical similarity"},
        "Mongolian": {"proxy": "Chinese (Simplified)", "intermediate": "English", "reason": "Best supported regional model"},
        "Somali": {"proxy": "Swahili", "intermediate": "English", "reason": "Closest widely supported African language"},
        "Javanese": {"proxy": "Indonesian", "intermediate": "English", "reason": "Very high mutual intelligibility"},
        "Sundanese": {"proxy": "Indonesian", "intermediate": "English", "reason": "Closely related language"},
        "Assamese": {"proxy": "Bengali", "intermediate": "English", "reason": "Same Indo-Aryan branch"},
        "Haitian Creole": {"proxy": "French", "intermediate": "English", "reason": "French-based creole"},
        "Scottish Gaelic": {"proxy": "Irish", "intermediate": "English", "reason": "Closest Celtic language"},
        "Belarusian": {"proxy": "Russian", "intermediate": "English", "reason": "Highest recognition compatibility"},
        "Basque": {"proxy": "Spanish", "intermediate": "English", "reason": "Best available regional proxy"},
        "Galician": {"proxy": "Spanish", "intermediate": "English", "reason": "Very close linguistic relationship"}
    }
    PROXY.write_text(json.dumps(data, indent=2, ensure_ascii=False), encoding="utf-8")
    report.append(("proxy_map.json", "created (16 rows)"))

# --- E1: ACTIVE_OUTPUT_DIR global ---
do_replace("ACTIVE_OUTPUT_DIR global",
           'DOWNLOAD_DIR = Path("downloads") / "voiceovers"',
           'DOWNLOAD_DIR = Path("downloads") / "voiceovers"\nACTIVE_OUTPUT_DIR = DOWNLOAD_DIR  # set per run/hop -> downloads/voiceovers/<target>',
           "ACTIVE_OUTPUT_DIR = DOWNLOAD_DIR")

# --- E2: loader + extended JobConfig ---
LOADER_AND_JOB = '''PROXY_CONFIG_PATH = Path("proxy_map.json")

def load_proxy_map():
    if not PROXY_CONFIG_PATH.exists():
        return {}
    try:
        raw = json.loads(PROXY_CONFIG_PATH.read_text(encoding="utf-8"))
    except Exception as e:
        print("WARNING: could not parse " + str(PROXY_CONFIG_PATH) + ": " + str(e))
        return {}
    return {k: v for k, v in raw.items() if isinstance(v, dict)}

@dataclass
class JobConfig:
    source: str
    target: str
    speaker: str
    desired_source: str = ""
    intermediate: str = ""
    proxy_reason: str = ""

'''
replace_region("loader + JobConfig",
               "@dataclass\nclass JobConfig:",
               "def ask_job_config(parent=None):",
               LOADER_AND_JOB,
               "def load_proxy_map(")

# --- E3: popup with Normal/Proxy categories ---
NEW_ASK = '''def ask_job_config(parent=None):
    catalog = load_catalog()
    proxy_map = load_proxy_map()
    if tk is None:
        s = next(iter(catalog)); t = next(iter(catalog[s])); return JobConfig(s, t, catalog[s][t][0], s, "", "")
    owns = False
    if parent is None:
        parent = tk.Tk(); parent.withdraw(); owns = True
    win = tk.Toplevel(parent); win.title("Stage 0 - Languages and speaker")
    win.geometry("560x380"); win.grab_set()
    result = {"job": None}
    mode_var = tk.StringVar(value="normal")
    src_var = tk.StringVar(); tgt_var = tk.StringVar(); spk_var = tk.StringVar()

    mode_frame = tk.Frame(win)
    mode_frame.grid(row=0, column=0, columnspan=2, sticky="w", padx=10, pady=(10, 2))
    tk.Label(mode_frame, text="Source mode:").pack(side="left")
    tk.Radiobutton(mode_frame, text="Normal", variable=mode_var, value="normal").pack(side="left", padx=4)
    tk.Radiobutton(mode_frame, text="Proxy (weak source)", variable=mode_var, value="proxy").pack(side="left", padx=4)

    tk.Label(win, text="Spoken language").grid(row=1, column=0, sticky="w", padx=10, pady=8)
    src_box = ttk.Combobox(win, textvariable=src_var, values=list(catalog.keys()), width=34)
    src_box.grid(row=1, column=1, padx=10, pady=8)
    tk.Label(win, text="Target language").grid(row=2, column=0, sticky="w", padx=10, pady=8)
    tgt_box = ttk.Combobox(win, textvariable=tgt_var, values=[], width=34)
    tgt_box.grid(row=2, column=1, padx=10, pady=8)
    tk.Label(win, text="Speaker").grid(row=3, column=0, sticky="w", padx=10, pady=8)
    spk_box = ttk.Combobox(win, textvariable=spk_var, values=[], width=34)
    spk_box.grid(row=3, column=1, padx=10, pady=8)

    info_var = tk.StringVar(value="")
    tk.Label(win, textvariable=info_var, fg="#555555", wraplength=520, justify="left").grid(
        row=4, column=0, columnspan=2, sticky="w", padx=10, pady=(0, 6))

    def cascade_source():
        # target->speakers are source-independent; resolve off the populated catalog source.
        if mode_var.get() == "proxy":
            return next(iter(catalog))
        return src_var.get()

    def source_values():
        if mode_var.get() == "proxy":
            return list(proxy_map.keys())
        return list(catalog.keys())

    def refresh_info():
        if mode_var.get() == "proxy":
            info = proxy_map.get(src_var.get())
            if info:
                info_var.set(src_var.get() + " -> via " + info.get("proxy", "?") + " -> "
                             + info.get("intermediate", "English") + "  |  " + info.get("reason", ""))
            else:
                info_var.set("Pick a weak source language; it routes through a proxy then English.")
        else:
            info_var.set("")

    def on_mode(*_):
        src_box["values"] = source_values()
        src_var.set(""); tgt_var.set(""); spk_var.set("")
        tgt_box["values"] = []; spk_box["values"] = []
        refresh_info()
    mode_var.trace_add("write", on_mode)

    def on_src(_=None):
        cs = cascade_source()
        tgt_box["values"] = list(catalog.get(cs, {}).keys())
        tgt_var.set(""); spk_box["values"] = []; spk_var.set("")
        refresh_info()
    def on_tgt(_=None):
        cs = cascade_source()
        spk_box["values"] = catalog.get(cs, {}).get(tgt_var.get(), []); spk_var.set("")
    src_box.bind("<<ComboboxSelected>>", on_src)
    tgt_box.bind("<<ComboboxSelected>>", on_tgt)

    def _typeahead(combo, getter):
        def _f(event=None):
            if event is not None and event.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                return
            txt = combo.get().lower()
            vals = getter()
            combo["values"] = [v for v in vals if txt in v.lower()] if txt else list(vals)
            try:
                combo.icursor("end")
            except Exception:
                pass
        combo.bind("<KeyRelease>", _f)
    _typeahead(src_box, source_values)
    _typeahead(tgt_box, lambda: list(catalog.get(cascade_source(), {}).keys()))
    _typeahead(spk_box, lambda: catalog.get(cascade_source(), {}).get(tgt_var.get(), []))

    def confirm():
        cs = cascade_source()
        t = tgt_var.get(); k = spk_var.get()
        if mode_var.get() == "proxy":
            weak = src_var.get()
            if weak not in proxy_map:
                messagebox.showwarning("Invalid", "Pick a valid weak source from the Proxy list."); return
            if t not in catalog.get(cs, {}) or k not in catalog.get(cs, {}).get(t, []):
                messagebox.showwarning("Invalid", "Pick valid target and speaker from the lists."); return
            info = proxy_map.get(weak, {})
            result["job"] = JobConfig(info.get("proxy", ""), t, k, weak,
                                      info.get("intermediate", "English"), info.get("reason", ""))
        else:
            if cs not in catalog or t not in catalog.get(cs, {}) or k not in catalog.get(cs, {}).get(t, []):
                messagebox.showwarning("Invalid", "Pick valid source, target and speaker from the lists."); return
            result["job"] = JobConfig(cs, t, k, cs, "", "")
        win.destroy()
    def cancel():
        result["job"] = None; win.destroy()
    ttk.Button(win, text="Cancel", command=cancel).grid(row=5, column=0, sticky="w", padx=10, pady=14)
    ttk.Button(win, text="Confirm", command=confirm).grid(row=5, column=1, sticky="e", padx=10, pady=14)
    win.wait_window()
    if owns:
        parent.destroy()
    return result["job"]


'''
replace_region("ask_job_config rewrite",
               "def ask_job_config(parent=None):",
               "def resolve_cli_job(args):",
               NEW_ASK,
               'mode_var = tk.StringVar(value="normal")')

# --- E4: download_audio -> ACTIVE_OUTPUT_DIR ---
do_replace("download_audio output dir",
           '    DOWNLOAD_DIR.mkdir(parents=True, exist_ok=True)\n    out = DOWNLOAD_DIR / out_filename',
           '    ACTIVE_OUTPUT_DIR.mkdir(parents=True, exist_ok=True)\n    out = ACTIVE_OUTPUT_DIR / out_filename',
           "out = ACTIVE_OUTPUT_DIR / out_filename")

# --- E5: find_missing -> ACTIVE_OUTPUT_DIR (mkdir + expected_path) ---
do_replace("find_missing mkdir",
           '    DOWNLOAD_DIR.mkdir(parents=True, exist_ok=True)\n    missing = []',
           '    ACTIVE_OUTPUT_DIR.mkdir(parents=True, exist_ok=True)\n    missing = []',
           "ACTIVE_OUTPUT_DIR.mkdir(parents=True, exist_ok=True)\n    missing = []")
do_replace("find_missing expected_path",
           "        expected_path = DOWNLOAD_DIR / expected_name",
           "        expected_path = ACTIVE_OUTPUT_DIR / expected_name",
           "expected_path = ACTIVE_OUTPUT_DIR / expected_name")

# --- E6: verify_and_retry -> ACTIVE_OUTPUT_DIR ---
do_replace("verify expected_path",
           '        expected_path = DOWNLOAD_DIR / f"{idx}.mp3"',
           '        expected_path = ACTIVE_OUTPUT_DIR / f"{idx}.mp3"',
           'expected_path = ACTIVE_OUTPUT_DIR / f"{idx}.mp3"')

# --- E7: inject proxy branch + output dir into run_pipeline ---
OLD_RP = '''def run_pipeline(pairs, stage2_only=False, resume=False, batch_size=BATCH_SIZE,
                 do_verify=True, do_cleanup=True, job=None):'''
NEW_RP = '''def run_pipeline(pairs, stage2_only=False, resume=False, batch_size=BATCH_SIZE,
                 do_verify=True, do_cleanup=True, job=None):
    if job is not None and getattr(job, "desired_source", "") and job.desired_source != job.source:
        return run_proxy_pipeline(pairs, job, stage2_only=stage2_only, resume=resume,
                                  batch_size=batch_size, do_verify=do_verify, do_cleanup=do_cleanup)
    if job is not None:
        set_output_dir(getattr(job, "target", "") or "output")'''
do_replace("run_pipeline proxy branch", OLD_RP, NEW_RP, "return run_proxy_pipeline(")

# --- E8: append helpers + two-hop orchestrator after cleanup_workspace ---
HELPERS = '''    print(f"Kept: {DOWNLOAD_DIR}")


def _safe_dir(name):
    import re as _re
    s = _re.sub(r"[^A-Za-z0-9._-]+", "_", (name or "output").strip()).strip("_").lower()
    return s or "output"


def set_output_dir(target):
    global ACTIVE_OUTPUT_DIR
    ACTIVE_OUTPUT_DIR = DOWNLOAD_DIR / _safe_dir(target)
    ACTIVE_OUTPUT_DIR.mkdir(parents=True, exist_ok=True)
    return ACTIVE_OUTPUT_DIR


def _first_english_speaker(catalog):
    for _s, tmap in catalog.items():
        for t, spks in tmap.items():
            if t.strip().lower() == "english" and spks:
                return spks[0]
    return None


def _run_hop2(clips, target, speaker, batch_size):
    global HEADFUL_MODE
    HEADFUL_MODE = needs_headful(target)
    out_dir = set_output_dir(target)
    hop2_job = JobConfig("English", target, speaker, "English", "", "")
    pending = []
    for clip in clips:
        dst = out_dir / clip.name
        if dst.exists() and dst.stat().st_size > 0:
            print("[hop2] " + clip.name + " already done, skipping")
            continue
        pending.append(clip)
    for batch in chunked(pending, batch_size):
        if INTERRUPT.is_set():
            break
        items = [(next_retry_profile(), c) for c in batch]
        with ThreadPoolExecutor(max_workers=len(items)) as ex:
            futs = {ex.submit(stage1_profile, p, str(c), hop2_job): (p, c) for p, c in items}
            for fut in as_completed(futs):
                print(fut.result(), flush=True)
        if INTERRUPT.is_set():
            break
        ledger = read_ledger()
        s2 = [(p, c) for p, c in items if ledger.get((p, "stage1"), {}).get("status") == "completed"]
        if s2:
            with ThreadPoolExecutor(max_workers=len(s2)) as ex:
                futs = {ex.submit(stage2_profile, p, c.name): (p, c) for p, c in s2}
                for fut in as_completed(futs):
                    print(fut.result(), flush=True)


def run_proxy_pipeline(pairs, job, stage2_only=False, resume=False, batch_size=BATCH_SIZE,
                       do_verify=True, do_cleanup=True):
    catalog = load_catalog()
    eng_spk = _first_english_speaker(catalog) or job.speaker
    print("")
    print("=== PROXY HOP 1: " + str(job.source) + " -> English (speaker " + str(eng_spk) + ") ===")
    hop1 = JobConfig(job.source, "English", eng_spk, job.source, "", "")
    run_pipeline(pairs, stage2_only=False, resume=resume, batch_size=batch_size,
                 do_verify=True, do_cleanup=False, job=hop1)
    eng_dir = DOWNLOAD_DIR / _safe_dir("English")
    eng_clips = sorted([p for p in eng_dir.glob("*.mp3") if p.stem.isdigit()],
                       key=lambda p: int(p.stem))
    if not eng_clips:
        print("PROXY: hop 1 produced no English clips; aborting before hop 2.")
        return
    print("")
    print("=== PROXY HOP 2: English -> " + str(job.target) + " (" + str(len(eng_clips)) + " clip(s)) ===")
    _run_hop2(eng_clips, job.target, job.speaker, batch_size)
    if do_cleanup and not INTERRUPT.is_set():
        cleanup_workspace()
'''
do_replace("two-hop orchestrator",
           '    print(f"Kept: {DOWNLOAD_DIR}")',
           HELPERS,
           "def run_proxy_pipeline(")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 13 report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak | Config: proxy_map.json")
print("Done. GUI -> Stage 0 -> Proxy mode -> pick a weak source, target, speaker.")
```

### Expected report (clean run)

```plain
=== Patch 13 report ===
  - proxy_map.json: created (16 rows)
  - ACTIVE_OUTPUT_DIR global: ok
  - loader + JobConfig: ok
  - ask_job_config rewrite: ok
  - download_audio output dir: ok
  - find_missing mkdir: ok
  - find_missing expected_path: ok
  - verify expected_path: ok
  - run_pipeline proxy branch: ok
  - two-hop orchestrator: ok
Backup: maestra.py.bak | Config: proxy_map.json
```

Any `anchor NOT found` / `start anchor NOT found` means your local file differs at that spot (most likely if Patch 9/10 changed those lines), paste the report and I'll re-point. After a green run:
*   **Normal** mode: outputs now land in `downloads/voiceovers/<target>/`.
*   **Proxy** mode: hop 1 fills `downloads/voiceovers/english/`, hop 2 reads it and fills `downloads/voiceovers/<target>/`, fresh profile per clip, cleanup only after hop 2.
### Notes / open
*   CLI still has no proxy flag (popup only). 3-arg `JobConfig` from `resolve_cli_job` keeps working (proxy fields default to empty).
*   Verify each proxy (Persian, Turkish, Arabic, ...) is a string maestra accepts as a source. The popup cascade reads off the Hindi catalog entry, so an empty `languages.json[proxy]` is no longer a blocker.
*   If a hop-1 English dub exceeds the 58s cap, it's still fed to hop 2 as-is (no re-chunking, per design).
* * *
## Snapshot tool - freeze a known-good build
Captures the full working set into a timestamped, labeled folder so you can roll back to an exact point. Pure batch (no Python payload, it only copies, never edits `maestra.py`), so the `#==PYPAYLOAD==` rules don't apply here. Run from `D:\youtube automation`.

**What it saves** into `_snapshots\<timestamp>_<label>\`: `maestra.py`, `scrap.py`, `scrap2.py`, `languages.json`, `proxy_map.json` (whichever exist), plus a `MANIFEST.txt` with the timestamp, label, and file sizes. It does NOT copy `downloads/` (your outputs) or the bulky working dirs (`_profiles`, `chunks`, `_debug`, `_state`).

**Take the snapshot now (post-Patch-13 known-good):** save as **`snapshot.bat`**, then run `snapshot.bat patch13_known_good`. If you pass no label it defaults to `snapshot`.

```plain
@echo off
setlocal enabledelayedexpansion
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

set "LABEL=%~1"
if "%LABEL%"=="" set "LABEL=snapshot"

rem timestamp YYYY-MM-DD_HH-MM-SS via PowerShell (locale-proof)
for /f %%t in ('powershell -NoProfile -Command "Get-Date -Format yyyy-MM-dd_HH-mm-ss"') do set "TS=%%t"

set "DEST=_snapshots\%TS%_%LABEL%"
mkdir "%DEST%" 2>nul

set "FILES=maestra.py scrap.py scrap2.py languages.json proxy_map.json"
echo Snapshot %TS%  label=%LABEL%> "%DEST%\MANIFEST.txt"
echo ---------------------------------------->> "%DEST%\MANIFEST.txt"
for %%F in (%FILES%) do (
  if exist "%%F" (
    copy /Y "%%F" "%DEST%\" >nul
    for %%S in ("%%F") do echo   saved: %%F  (%%~zS bytes)>> "%DEST%\MANIFEST.txt"
    echo   saved: %%F
  ) else (
    echo   (absent): %%F>> "%DEST%\MANIFEST.txt"
    echo   (absent): %%F
  )
)

echo.
echo === Snapshot complete ===
echo   -^> %DEST%
type "%DEST%\MANIFEST.txt"
popd
pause
```

### Restore from a snapshot
Save as **`rollback.bat`**, run `rollback.bat` to list snapshots, or `rollback.bat 2026-06-28_20-39-00_patch13_known_good` to restore that one. It backs up the current files to `maestra.py.bak` (etc.) before overwriting, so a rollback is itself reversible.

```plain
@echo off
setlocal enabledelayedexpansion
pushd "%~dp0"

if not exist "_snapshots" (
  echo [ERROR] no _snapshots folder yet. Run snapshot.bat first.
  popd & pause & exit /b 1
)

set "NAME=%~1"
if "%NAME%"=="" (
  echo Available snapshots:
  for /d %%D in ("_snapshots\*") do echo   %%~nxD
  echo.
  echo Usage: rollback.bat ^<snapshot-folder-name^>
  popd & pause & exit /b 0
)

set "SRC=_snapshots\%NAME%"
if not exist "%SRC%" (
  echo [ERROR] snapshot not found: %SRC%
  popd & pause & exit /b 1
)

echo Restoring from %SRC% ...
for %%F in (maestra.py scrap.py scrap2.py languages.json proxy_map.json) do (
  if exist "%SRC%\%%F" (
    if exist "%%F" copy /Y "%%F" "%%F.bak" >nul
    copy /Y "%SRC%\%%F" "%%F" >nul
    echo   restored: %%F  (previous -^> %%F.bak)
  )
)
echo.
echo === Rollback complete ===
popd
pause
```

### Notes
*   Snapshots are cheap (a handful of text files); keep one before every patch. The label is how you'll find it later, so name it for the state, e.g. `patch13_known_good`, `pre_patch14`.
*   `rollback.bat` with no argument just lists what you've got.
*   To free space, delete old `_snapshots\<folder>` by hand; nothing else references them.
* * *
## Patch 14a - Backend multi-speaker (count + ordered voices per chunk)
**Scope.** This is the **backend half** of multi-speaker. It teaches the automation to set Maestra's speaker count and assign one voice per Speaker tab. The **GUI half** (Preview button + per-chunk count/voice slots + "same for all") is **Patch 14b**, written separately once the current chunk-selection GUI code is shared (its exact lines weren't visible when this was authored, so anchoring it now would be guesswork).

**Backward-compatible.** `JobConfig.speaker` (single string) stays. We add `speakers` (list). When `speakers` is empty/one, behavior is identical to today. Multi only kicks in when a list of 2+ is supplied (by Patch 14b's GUI, or a manual caller).

**What it does:**
1. Extends `JobConfig` with `speakers: list` (default empty). `effective_speakers()` returns `speakers` if set, else `[speaker]`.
2. Adds `set_speaker_count(page, n)` -> sets the onboarding `<select>` to `n` (via `select_option`), non-fatal if absent (count=1 default).
3. Adds `_assign_speakers(page, names)` -> for each name, click its `Speaker {i}` tab then reuse `_select_voice(page, name)`; single-speaker skips the tab click entirely (current path).
4. Rewrites the voice step in `stage1_profile` to: set count, then assign all speakers, then confirm Voiceover.
5. Maps Maestra's tab order to the list order (Speaker 1 = names\[0\], ...). Cross-chunk consistency is the user's responsibility (per design), this only guarantees correct-within-chunk.

Save as **`patch14a_multispeaker_backend.bat`**, snapshot first (`snapshot.bat pre_patch14a`), run, paste the report.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch14a.py' -Value $p -Encoding UTF8"

python "_patch14a.py"
del "_patch14a.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

# --- A: extend JobConfig with speakers list + helper ---
old_a = '''@dataclass
class JobConfig:
    source: str
    target: str
    speaker: str
    desired_source: str = ""
    intermediate: str = ""
    proxy_reason: str = ""'''
new_a = '''@dataclass
class JobConfig:
    source: str
    target: str
    speaker: str
    desired_source: str = ""
    intermediate: str = ""
    proxy_reason: str = ""
    speakers: list = None

    def effective_speakers(self):
        if self.speakers:
            return list(self.speakers)
        return [self.speaker] if self.speaker else []'''
do_replace("JobConfig.speakers", old_a, new_a, "def effective_speakers(self):")

# --- B: set_speaker_count + _assign_speakers helpers, before stage1_profile ---
HELPERS = '''def set_speaker_count(page, n):
    """Set the onboarding Speaker Count <select>. Non-fatal if absent (defaults to 1)."""
    try:
        if n and int(n) > 1:
            sel = page.get_by_role("dialog", name="Onboarding").locator("select")
            sel.select_option(str(int(n)))
            page.wait_for_timeout(400)
    except Exception:
        pass


def _assign_speakers(page, names, tag):
    """Assign one voice per Speaker tab, in list order. Single speaker = current path."""
    names = [n for n in (names or []) if n]
    if len(names) <= 1:
        if names:
            _select_voice(page, names[0])
        return
    for i, name in enumerate(names, 1):
        log(tag, "speaker " + str(i) + "/" + str(len(names)) + " -> " + str(name))
        try:
            page.get_by_text("Speaker " + str(i)).first.click(timeout=VOICE_TIMEOUT_MS)
            page.wait_for_timeout(300)
        except Exception:
            log(tag, "  (Speaker " + str(i) + " tab not found, continuing)")
        _select_voice(page, name)
        page.wait_for_timeout(300)


'''
do_replace("multispeaker helpers", "def stage1_profile(profile, file_path, job=None):",
           HELPERS + "def stage1_profile(profile, file_path, job=None):",
           "def _assign_speakers(page, names, tag):")

# --- C: set count right after the languages step ---
do_replace("set count after languages",
           '                with_retry(tag, "languages", lambda: select_languages_fast(page, tag, job))',
           '                with_retry(tag, "languages", lambda: select_languages_fast(page, tag, job))\n                if job is not None:\n                    set_speaker_count(page, len(job.effective_speakers()))',
           "set_speaker_count(page, len(job.effective_speakers()))")

# --- D: route the voice step through _assign_speakers ---
old_d = '''                log(tag, f"selecting voice actor ({VOICE_ACTOR_NAME})...")
                with_retry(
                    tag, "voice",
                    lambda: _select_voice(page, job.speaker if job else VOICE_ACTOR_NAME))'''
new_d = '''                _names = job.effective_speakers() if job else [VOICE_ACTOR_NAME]
                log(tag, f"selecting voice(s): {_names}")
                with_retry(
                    tag, "voice",
                    lambda: _assign_speakers(page, _names, tag))'''
do_replace("voice step -> assign_speakers", old_d, new_d, "_assign_speakers(page, _names, tag)")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 14a report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done. Backend multi-speaker ready; GUI wiring comes in Patch 14b.")
```

### Expected report (clean run)

```plain
=== Patch 14a report ===
  - JobConfig.speakers: ok
  - multispeaker helpers: ok
  - set count after languages: ok
  - voice step -> assign_speakers: ok
  - voice step -> assign_speakers: ok
Backup: maestra.py.bak
```

Any `anchor NOT found` means a prior patch changed those lines locally, paste the report and I'll re-point. Until Patch 14b wires the GUI, every run still passes a single speaker, so behavior is unchanged; this just makes the engine multi-speaker-capable.
### Notes
*   Non-Pro voices only (Pro -> Auth dialog per speaker). Patch 14b will keep the picker non-Pro.
*   Proxy: hop 1 stays single throwaway voice; multi-speaker list will apply on hop 2 (wired in 14b when the GUI feeds per-chunk lists).
*   Tab order = list order. Cross-chunk consistency is the user's job via Preview (14b).
* * *
## Patch 14b - GUI: per-chunk speaker count + ordered voices + Preview
**Depends on Patch 14a** (backend multi-speaker must be applied first).

**What it adds:**
*   Module globals `CHUNK_SPEAKERS = {}` (chunk idx -> ordered voice list) and `SUPPRESS_CHUNK_SPEAKERS` (True only during proxy hop 1 so multi-speaker applies on hop 2 / normal runs, never the throwaway English hop).
*   `resolve_chunk_speakers(fp, job)` -> per-chunk voice list from `CHUNK_SPEAKERS` (falls back to the Stage 0 single speaker; honors the suppress flag). `stage1_profile` now uses it for BOTH the Speaker Count select and the per-tab voice assignment.
*   `run_proxy_pipeline` wraps hop 1 in `SUPPRESS_CHUNK_SPEAKERS = True` (try/finally), so hop 1 stays single-voice English and hop 2 picks up the per-chunk multi-speaker config.
*   **GUI:** the chunk list becomes one row per chunk: tick + **Preview** (plays the chunk via the OS default player) + **Speakers** button + a summary label. A top-bar **"Set speakers (all selected)"** applies one count+voice template to every ticked chunk ("same for all"). The Speakers popup has a count spinbox and that many voice comboboxes (type-ahead over the union of catalog speaker names, free-text allowed). Empty = revert to single-speaker default. count=1 behaves exactly like today.

**Why a global map, not a JobConfig field:** the pipeline shares one `job` across all chunks; keying speakers by chunk index lets `stage1_profile` resolve the right list from the file it's handed, with no signature changes through `run_pipeline`/`run_all_batches`/`_run_hop2`.

Save as **`patch14b_gui_multispeaker.bat`**, snapshot first (`snapshot.bat pre_patch14b`), run, paste the report.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch14b.py' -Value $p -Encoding UTF8"

python "_patch14b.py"
del "_patch14b.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

def replace_region(label, start_marker, end_marker, new_text, guard):
    global src
    if guard in src:
        report.append((label, "skipped (already present)")); return
    i = src.find(start_marker)
    if i == -1:
        report.append((label, "start anchor NOT found")); return
    j = src.find(end_marker, i + len(start_marker))
    if j == -1:
        report.append((label, "end anchor NOT found")); return
    src = src[:i] + new_text + src[j:]
    report.append((label, "ok"))

# --- A: globals ---
old_a = "BATCH_SIZE = 2"
new_a = '''BATCH_SIZE = 2

# Per-chunk multi-speaker (Patch 14b). idx -> [speaker names]; empty = single-speaker default.
CHUNK_SPEAKERS = {}
SUPPRESS_CHUNK_SPEAKERS = False  # True during proxy hop 1 (English) so multi-speaker hits hop 2 only'''
do_replace("globals CHUNK_SPEAKERS", old_a, new_a, "CHUNK_SPEAKERS = {}")

# --- B: resolve_chunk_speakers helper ---
RESOLVE = '''def resolve_chunk_speakers(fp, job):
    """Per-chunk voice list. Falls back to the Stage 0 single speaker. Honors the suppress flag."""
    base = job.effective_speakers() if job else [VOICE_ACTOR_NAME]
    if SUPPRESS_CHUNK_SPEAKERS:
        return base
    try:
        idx = int(Path(fp).stem)
    except Exception:
        return base
    names = CHUNK_SPEAKERS.get(idx)
    return list(names) if names else base


'''
do_replace("resolve_chunk_speakers", "def set_speaker_count(page, n):",
           RESOLVE + "def set_speaker_count(page, n):",
           "def resolve_chunk_speakers(fp, job):")

# --- C: stage1 count uses resolved per-chunk list ---
old_c = '''                with_retry(tag, "languages", lambda: select_languages_fast(page, tag, job))
                if job is not None:
                    set_speaker_count(page, len(job.effective_speakers()))'''
new_c = '''                with_retry(tag, "languages", lambda: select_languages_fast(page, tag, job))
                _names = resolve_chunk_speakers(fp, job)
                set_speaker_count(page, len(_names))'''
do_replace("stage1 count per-chunk", old_c, new_c, "set_speaker_count(page, len(_names))")

# --- D: drop the recompute, reuse _names from above ---
old_d = '''                _names = job.effective_speakers() if job else [VOICE_ACTOR_NAME]
                log(tag, f"selecting voice(s): {_names}")'''
new_d = '''                # _names resolved above (Patch 14b)
                log(tag, f"selecting voice(s): {_names}")'''
do_replace("stage1 voice reuse _names", old_d, new_d, "# _names resolved above (Patch 14b)")

# --- E: suppress per-chunk speakers during proxy hop 1 ---
old_e = '''    hop1 = JobConfig(job.source, "English", eng_spk, job.source, "", "")
    run_pipeline(pairs, stage2_only=False, resume=resume, batch_size=batch_size,
                 do_verify=True, do_cleanup=False, job=hop1)'''
new_e = '''    global SUPPRESS_CHUNK_SPEAKERS
    hop1 = JobConfig(job.source, "English", eng_spk, job.source, "", "")
    SUPPRESS_CHUNK_SPEAKERS = True
    try:
        run_pipeline(pairs, stage2_only=False, resume=resume, batch_size=batch_size,
                     do_verify=True, do_cleanup=False, job=hop1)
    finally:
        SUPPRESS_CHUNK_SPEAKERS = False'''
do_replace("proxy hop1 suppress", old_e, new_e, "SUPPRESS_CHUNK_SPEAKERS = True")

# --- F: top-bar "set speakers for all selected" button ---
old_f = '''        ttk.Button(bar, text="Clear all",
                   command=lambda: self._set_all(False)).pack(side="left", padx=4)'''
new_f = '''        ttk.Button(bar, text="Clear all",
                   command=lambda: self._set_all(False)).pack(side="left", padx=4)
        ttk.Button(bar, text="Set speakers (all selected)",
                   command=self._edit_all_selected_speakers).pack(side="left", padx=4)'''
do_replace("all-selected speakers button", old_f, new_f, "Set speakers (all selected)")

# --- G: rewrite _refresh_chunk_list as per-chunk rows ---
NEW_REFRESH = '''    def _refresh_chunk_list(self, chunks):
        for w in self.check_frame.winfo_children():
            w.destroy()
        self.chunk_vars.clear()
        self.chunk_paths.clear()
        self.spk_labels = {}
        CHUNK_SPEAKERS.clear()

        for row, p in enumerate(chunks):
            idx = int(p.stem)
            var = tk.BooleanVar(value=True)
            self.chunk_vars[idx] = var
            self.chunk_paths[idx] = p
            ttk.Checkbutton(self.check_frame, text="Chunk " + str(idx), variable=var,
                            command=self._update_count).grid(row=row, column=0, sticky="w", padx=6, pady=2)
            ttk.Button(self.check_frame, text="\▶ Preview",
                       command=lambda q=idx: self._preview_chunk(q)).grid(row=row, column=1, padx=4, pady=2)
            ttk.Button(self.check_frame, text="Speakers",
                       command=lambda q=idx: self._edit_chunk_speakers([q])).grid(row=row, column=2, padx=4, pady=2)
            lbl = ttk.Label(self.check_frame, text="1 speaker (default)")
            lbl.grid(row=row, column=3, sticky="w", padx=6)
            self.spk_labels[idx] = lbl
        self._update_count()

'''
replace_region("rewrite _refresh_chunk_list",
               "    def _refresh_chunk_list(self, chunks):",
               "    def _set_all(self, value):",
               NEW_REFRESH,
               "self.spk_labels = {}")

# --- H: GUI methods (preview + per-chunk speaker editor) ---
METHODS = '''    def _preview_chunk(self, idx):
        p = self.chunk_paths.get(idx)
        if not p or not Path(p).exists():
            messagebox.showwarning("Missing", "Chunk file not found.")
            return
        try:
            os.startfile(str(p))   # Windows default player
        except Exception as e:
            print("Preview failed: " + str(e))

    def _edit_all_selected_speakers(self):
        idxs = [i for i in sorted(self.chunk_vars) if self.chunk_vars[i].get()]
        if not idxs:
            messagebox.showwarning("No chunks", "Tick at least one chunk first.")
            return
        self._edit_chunk_speakers(idxs)

    def _edit_chunk_speakers(self, idxs):
        try:
            catalog = load_catalog()
        except SystemExit:
            messagebox.showerror("No catalog", "languages.json not found or invalid.")
            return
        allspk = set()
        for _s, tmap in catalog.items():
            for _t, spks in tmap.items():
                for s in spks:
                    allspk.add(s)
        allspk = sorted(allspk)

        win = tk.Toplevel(self.root)
        win.title("Speakers for chunk " + str(idxs[0]) if len(idxs) == 1 else "Speakers for ALL selected")
        win.geometry("440x440"); win.grab_set()

        tk.Label(win, text="Speaker count:").grid(row=0, column=0, sticky="w", padx=10, pady=8)
        count_var = tk.IntVar(value=len(CHUNK_SPEAKERS.get(idxs[0], [])) or 1)
        rows_frame = tk.Frame(win)
        rows_frame.grid(row=1, column=0, columnspan=2, sticky="nw", padx=10, pady=4)
        voice_vars = []

        def build_rows(*_):
            for w in rows_frame.winfo_children():
                w.destroy()
            voice_vars.clear()
            try:
                n = max(1, int(count_var.get()))
            except Exception:
                n = 1
            existing = CHUNK_SPEAKERS.get(idxs[0], [])
            for i in range(n):
                tk.Label(rows_frame, text="Speaker " + str(i + 1)).grid(row=i, column=0, sticky="w", pady=3)
                v = tk.StringVar(value=existing[i] if i < len(existing) else "")
                cb = ttk.Combobox(rows_frame, textvariable=v, values=allspk, width=30)
                cb.grid(row=i, column=1, padx=6, pady=3)
                def _mk(combo):
                    def _f(e=None):
                        if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                            return
                        t = combo.get().lower()
                        combo["values"] = [x for x in allspk if t in x.lower()] if t else allspk
                        try:
                            combo.icursor("end")
                        except Exception:
                            pass
                    return _f
                cb.bind("<KeyRelease>", _mk(cb))
                voice_vars.append(v)

        ttk.Spinbox(win, from_=1, to=12, width=6, textvariable=count_var,
                    command=build_rows).grid(row=0, column=1, sticky="w", padx=6)
        count_var.trace_add("write", build_rows)
        build_rows()

        def save():
            names = [v.get().strip() for v in voice_vars if v.get().strip()]
            for q in idxs:
                if names:
                    CHUNK_SPEAKERS[q] = list(names)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text=str(len(names)) + " speaker(s): " + ", ".join(names))
                else:
                    CHUNK_SPEAKERS.pop(q, None)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text="1 speaker (default)")
            win.destroy()

        ttk.Button(win, text="Cancel", command=win.destroy).grid(row=9, column=0, sticky="w", padx=10, pady=14)
        ttk.Button(win, text="Save", command=save).grid(row=9, column=1, sticky="e", padx=10, pady=14)
        win.wait_window()

'''
do_replace("GUI speaker methods", "    def _drain_log(self):",
           METHODS + "    def _drain_log(self):",
           "def _edit_chunk_speakers(self, idxs):")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 14b report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done. GUI: per-chunk Preview + Speakers, 'Set speakers (all selected)' for same-for-all.")
```

### Expected report (clean run)

```plain
=== Patch 14b report ===
  - globals CHUNK_SPEAKERS: ok
  - resolve_chunk_speakers: ok
  - stage1 count per-chunk: ok
  - stage1 voice reuse _names: ok
  - proxy hop1 suppress: ok
  - all-selected speakers button: ok
  - rewrite _refresh_chunk_list: ok
  - GUI speaker methods: ok
Backup: maestra.py.bak
```

### How to use it
*   Cut/reuse chunks as before. Each chunk row now has **Preview** (play) and **Speakers**.
*   Per chunk: click **Speakers**, set count, type/pick a voice per Speaker slot (order = maestra's Speaker 1..N tab order), Save. Summary shows on the row.
*   For a uniform setup: tick the chunks, click **"Set speakers (all selected)"**, configure once, Save -> copied to all.
*   Leave a chunk untouched = single-speaker default (the voice you pick in the Stage 0 popup at Run).
*   Proxy runs: per-chunk speakers apply on the final hop only; hop 1 (English) stays single-voice automatically.
### Notes
*   Preview uses `os.startfile` (Windows default player), matching the environment.
*   Voice fields suggest the union of all catalog speaker names but accept free text (the site matches by name).
*   Cross-chunk voice consistency is yours to manage via Preview (maestra numbers speakers per-upload).
*   Non-Pro voices only (Pro triggers the Auth dialog per speaker).
* * *
## Patch 15 - Speakers popup: pick target first, show only that target's voices
**Depends on Patch 14b.**

**Bug.** The chunk **Speakers** popup is opened from the chunk-selection screen, but the **target language** isn't chosen until the Stage 0 popup at Run time. So the voice comboboxes had no target to filter by and listed the union of ALL catalog speakers. Screenshot showed "Speaker 1" with an empty/everything dropdown before any target was picked.

**Fix.** Add a **Target language** combobox at the top of the Speakers popup. Voice slots filter to `catalog[cascade_source][target]` only (cascade\_source = the one real catalog source, Hindi; target->speakers is source-independent). The chosen target persists in a module global `GUI_TARGET` so every chunk popup + "Set speakers (all selected)" share it. Save validates each voice against that target's list (names must match the site exactly anyway).

**Consistency note (open):** the authoritative dub target is still chosen in the Stage 0 popup at Run. Pick the SAME target there as in the Speakers popup, or maestra won't find the voices. Wiring Stage 0 to default from `GUI_TARGET` is a follow-up (left for the new companion; see notes).

Save as **`patch15_speakers_target.bat`**, snapshot first, run, paste the report.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch15.py' -Value $p -Encoding UTF8"

python "_patch15.py"
del "_patch15.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

def replace_region(label, start_marker, end_marker, new_text, guard):
    global src
    if guard in src:
        report.append((label, "skipped (already present)")); return
    i = src.find(start_marker)
    if i == -1:
        report.append((label, "start anchor NOT found")); return
    j = src.find(end_marker, i + len(start_marker))
    if j == -1:
        report.append((label, "end anchor NOT found")); return
    src = src[:i] + new_text + src[j:]
    report.append((label, "ok"))

# --- A: add GUI_TARGET global next to CHUNK_SPEAKERS ---
do_replace("GUI_TARGET global",
           "SUPPRESS_CHUNK_SPEAKERS = False  # True during proxy hop 1 (English) so multi-speaker hits hop 2 only",
           "SUPPRESS_CHUNK_SPEAKERS = False  # True during proxy hop 1 (English) so multi-speaker hits hop 2 only\nGUI_TARGET = \"\"  # target chosen in the Speakers popup; filters voice lists (Patch 15)",
           'GUI_TARGET = ""')

# --- B: replace _edit_chunk_speakers with a target-aware version ---
NEW_METHOD = '''    def _edit_chunk_speakers(self, idxs):
        try:
            catalog = load_catalog()
        except SystemExit:
            messagebox.showerror("No catalog", "languages.json not found or invalid.")
            return
        cascade_src = next(iter(catalog))   # target->speakers is source-independent
        targets = list(catalog.get(cascade_src, {}).keys())

        win = tk.Toplevel(self.root)
        win.title("Speakers for chunk " + str(idxs[0]) if len(idxs) == 1 else "Speakers for ALL selected")
        win.geometry("470x520"); win.grab_set()

        global GUI_TARGET
        tk.Label(win, text="Target language:").grid(row=0, column=0, sticky="w", padx=10, pady=8)
        tgt_var = tk.StringVar(value=GUI_TARGET)
        tgt_box = ttk.Combobox(win, textvariable=tgt_var, values=targets, width=30)
        tgt_box.grid(row=0, column=1, padx=6, pady=8)

        tk.Label(win, text="Speaker count:").grid(row=1, column=0, sticky="w", padx=10, pady=8)
        count_var = tk.IntVar(value=len(CHUNK_SPEAKERS.get(idxs[0], [])) or 1)
        rows_frame = tk.Frame(win)
        rows_frame.grid(row=2, column=0, columnspan=2, sticky="nw", padx=10, pady=4)
        voice_vars = []

        def speakers_for_target():
            return catalog.get(cascade_src, {}).get(tgt_var.get(), [])

        def build_rows(*_):
            for w in rows_frame.winfo_children():
                w.destroy()
            voice_vars.clear()
            opts = speakers_for_target()
            try:
                n = max(1, int(count_var.get()))
            except Exception:
                n = 1
            existing = CHUNK_SPEAKERS.get(idxs[0], [])
            for i in range(n):
                tk.Label(rows_frame, text="Speaker " + str(i + 1)).grid(row=i, column=0, sticky="w", pady=3)
                v = tk.StringVar(value=existing[i] if i < len(existing) else "")
                cb = ttk.Combobox(rows_frame, textvariable=v, values=opts, width=30)
                cb.grid(row=i, column=1, padx=6, pady=3)
                def _mk(combo):
                    def _f(e=None):
                        if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                            return
                        t = combo.get().lower()
                        base = speakers_for_target()
                        combo["values"] = [x for x in base if t in x.lower()] if t else base
                        try:
                            combo.icursor("end")
                        except Exception:
                            pass
                    return _f
                cb.bind("<KeyRelease>", _mk(cb))
                voice_vars.append(v)

        def on_target(_=None):
            build_rows()
        tgt_box.bind("<<ComboboxSelected>>", on_target)
        def _tgt_type(e=None):
            if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                return
            t = tgt_box.get().lower()
            tgt_box["values"] = [x for x in targets if t in x.lower()] if t else targets
            try:
                tgt_box.icursor("end")
            except Exception:
                pass
        tgt_box.bind("<KeyRelease>", _tgt_type)

        ttk.Spinbox(win, from_=1, to=12, width=6, textvariable=count_var,
                    command=build_rows).grid(row=1, column=1, sticky="w", padx=6)
        count_var.trace_add("write", build_rows)
        build_rows()

        def save():
            global GUI_TARGET
            tgt = tgt_var.get().strip()
            if not tgt or tgt not in catalog.get(cascade_src, {}):
                messagebox.showwarning("Target needed", "Pick a valid target language first.")
                return
            GUI_TARGET = tgt
            valid = set(speakers_for_target())
            names = [v.get().strip() for v in voice_vars if v.get().strip()]
            bad = [n for n in names if n not in valid]
            if bad:
                messagebox.showwarning("Invalid speaker", "Not in " + tgt + ": " + ", ".join(bad))
                return
            for q in idxs:
                if names:
                    CHUNK_SPEAKERS[q] = list(names)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text=str(len(names)) + " speaker(s): " + ", ".join(names))
                else:
                    CHUNK_SPEAKERS.pop(q, None)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text="1 speaker (default)")
            win.destroy()

        ttk.Button(win, text="Cancel", command=win.destroy).grid(row=9, column=0, sticky="w", padx=10, pady=14)
        ttk.Button(win, text="Save", command=save).grid(row=9, column=1, sticky="e", padx=10, pady=14)
        win.wait_window()

'''
replace_region("target-aware _edit_chunk_speakers",
               "    def _edit_chunk_speakers(self, idxs):",
               "    def _drain_log(self):",
               NEW_METHOD,
               'tk.Label(win, text="Target language:")')

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 15 report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done. Speakers popup now picks target first and shows only that target's voices.")
```

### Expected report (clean run)

```plain
=== Patch 15 report ===
  - GUI_TARGET global: ok
  - target-aware _edit_chunk_speakers: ok
Backup: maestra.py.bak
```

### Notes / open for next companion
*   Authoritative dub target is still the Stage 0 popup at Run. Pick the same target there. Follow-up: default Stage 0 `tgt_var` from `GUI_TARGET` so it's chosen once. Not done here to avoid touching the cascade logic blind.
*   Voices are validated against the target's catalog list on Save (names must match the site exactly).
* * *
## Patch 16 - Fix empty speaker dropdown + stop re-asking target at Run
**Depends on Patch 15.**

**Two bugs reported:**
1. **Speaker dropdown empty even after choosing a target.** Cause: Patch 15 rebuilt the voice rows only on `<<ComboboxSelected>>` (clicking the target). If you **typed** the target, the rows never refreshed, so the slots stayed empty. Also the target lookup was exact-case only.
2. **Run re-asks source + target.** The Stage 0 popup fired unconditionally at Run, even after you'd already chosen the target in the Speakers popup.

**Fixes:**
*   `_edit_chunk_speakers`: rebuild voice rows on ANY target change (typed or selected) via a `trace_add` on the target var, and resolve the target's speaker list **case-insensitively** so the dropdown always fills.
*   `_run`: if a target was set in the Speakers popup (`GUI_TARGET`) AND per-chunk speakers exist (`CHUNK_SPEAKERS`), **skip the Stage 0 popup** and build the job directly (source = the catalog source = Hindi, target = `GUI_TARGET`, default single-speaker = first configured voice). No more re-asking source/target. Single-speaker / proxy runs (no per-chunk speakers) still use the Stage 0 popup as before.

Result: pick target + speakers once in the popup, hit Run, and it dubs straight through to `downloads/voiceovers/<target>/` with your per-chunk voices applied.

Save as **`patch16_speaker_fixes.bat`**, snapshot first, run, paste the report.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch16.py' -Value $p -Encoding UTF8"

python "_patch16.py"
del "_patch16.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

def replace_region(label, start_marker, end_marker, new_text, guard):
    global src
    if guard in src:
        report.append((label, "skipped (already present)")); return
    i = src.find(start_marker)
    if i == -1:
        report.append((label, "start anchor NOT found")); return
    j = src.find(end_marker, i + len(start_marker))
    if j == -1:
        report.append((label, "end anchor NOT found")); return
    src = src[:i] + new_text + src[j:]
    report.append((label, "ok"))

# --- A: robust, target-reactive _edit_chunk_speakers ---
NEW_METHOD = '''    def _edit_chunk_speakers(self, idxs):
        try:
            catalog = load_catalog()
        except SystemExit:
            messagebox.showerror("No catalog", "languages.json not found or invalid.")
            return
        cascade_src = next(iter(catalog))
        tmap = catalog.get(cascade_src, {})
        targets = list(tmap.keys())

        def speakers_for(tname):
            if tname in tmap:
                return tmap[tname]
            for k, v in tmap.items():
                if k.lower() == (tname or "").lower():
                    return v
            return []

        win = tk.Toplevel(self.root)
        win.title("Speakers for chunk " + str(idxs[0]) if len(idxs) == 1 else "Speakers for ALL selected")
        win.geometry("470x520"); win.grab_set()

        global GUI_TARGET
        tk.Label(win, text="Target language:").grid(row=0, column=0, sticky="w", padx=10, pady=8)
        tgt_var = tk.StringVar(value=GUI_TARGET)
        tgt_box = ttk.Combobox(win, textvariable=tgt_var, values=targets, width=30)
        tgt_box.grid(row=0, column=1, padx=6, pady=8)

        tk.Label(win, text="Speaker count:").grid(row=1, column=0, sticky="w", padx=10, pady=8)
        count_var = tk.IntVar(value=len(CHUNK_SPEAKERS.get(idxs[0], [])) or 1)
        rows_frame = tk.Frame(win)
        rows_frame.grid(row=2, column=0, columnspan=2, sticky="nw", padx=10, pady=4)
        voice_vars = []

        def build_rows(*_):
            for w in rows_frame.winfo_children():
                w.destroy()
            voice_vars.clear()
            opts = speakers_for(tgt_var.get())
            try:
                n = max(1, int(count_var.get()))
            except Exception:
                n = 1
            existing = CHUNK_SPEAKERS.get(idxs[0], [])
            for i in range(n):
                tk.Label(rows_frame, text="Speaker " + str(i + 1)).grid(row=i, column=0, sticky="w", pady=3)
                v = tk.StringVar(value=existing[i] if i < len(existing) else "")
                cb = ttk.Combobox(rows_frame, textvariable=v, values=opts, width=30)
                cb.grid(row=i, column=1, padx=6, pady=3)
                def _mk(combo):
                    def _f(e=None):
                        if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                            return
                        t = combo.get().lower()
                        base = speakers_for(tgt_var.get())
                        combo["values"] = [x for x in base if t in x.lower()] if t else base
                        try:
                            combo.icursor("end")
                        except Exception:
                            pass
                    return _f
                cb.bind("<KeyRelease>", _mk(cb))
                voice_vars.append(v)

        def _tgt_type(e=None):
            if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                return
            t = tgt_box.get().lower()
            tgt_box["values"] = [x for x in targets if t in x.lower()] if t else targets
            try:
                tgt_box.icursor("end")
            except Exception:
                pass
        tgt_box.bind("<KeyRelease>", _tgt_type)
        tgt_var.trace_add("write", build_rows)   # rebuild voices whenever target changes (typed OR selected)

        ttk.Spinbox(win, from_=1, to=12, width=6, textvariable=count_var,
                    command=build_rows).grid(row=1, column=1, sticky="w", padx=6)
        count_var.trace_add("write", build_rows)
        build_rows()

        def save():
            global GUI_TARGET
            tgt = tgt_var.get().strip()
            if not speakers_for(tgt) and tgt not in tmap:
                messagebox.showwarning("Target needed", "Pick a valid target language first.")
                return
            GUI_TARGET = tgt
            valid = set(speakers_for(tgt))
            names = [v.get().strip() for v in voice_vars if v.get().strip()]
            bad = [n for n in names if n not in valid]
            if bad:
                messagebox.showwarning("Invalid speaker", "Not in " + tgt + ": " + ", ".join(bad))
                return
            for q in idxs:
                if names:
                    CHUNK_SPEAKERS[q] = list(names)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text=str(len(names)) + " speaker(s): " + ", ".join(names))
                else:
                    CHUNK_SPEAKERS.pop(q, None)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text="1 speaker (default)")
            win.destroy()

        ttk.Button(win, text="Cancel", command=win.destroy).grid(row=9, column=0, sticky="w", padx=10, pady=14)
        ttk.Button(win, text="Save", command=save).grid(row=9, column=1, sticky="e", padx=10, pady=14)
        win.wait_window()

'''
replace_region("reactive _edit_chunk_speakers",
               "    def _edit_chunk_speakers(self, idxs):",
               "    def _drain_log(self):",
               NEW_METHOD,
               'tgt_var.trace_add("write", build_rows)   # rebuild voices whenever target changes')

# --- B: skip Stage 0 popup when target+speakers already set in the GUI ---
old_b = '''        INTERRUPT.clear()
        job = ask_job_config(self.root)
        if job is None:
            print("Stage 0 cancelled - no languages selected.")
            self.run_btn.config(state="normal")
            return'''
new_b = '''        INTERRUPT.clear()
        if GUI_TARGET and CHUNK_SPEAKERS:
            _cat = load_catalog()
            _csrc = next(iter(_cat))
            _spks = _cat.get(_csrc, {}).get(GUI_TARGET, [])
            _default = ""
            for _q in sorted(CHUNK_SPEAKERS):
                if CHUNK_SPEAKERS[_q]:
                    _default = CHUNK_SPEAKERS[_q][0]; break
            if not _default and _spks:
                _default = _spks[0]
            job = JobConfig(_csrc, GUI_TARGET, _default, _csrc, "", "")
            print("Using target '" + GUI_TARGET + "' + per-chunk speakers from the GUI; skipping Stage 0 prompt.")
        else:
            job = ask_job_config(self.root)
            if job is None:
                print("Stage 0 cancelled - no languages selected.")
                self.run_btn.config(state="normal")
                return'''
do_replace("skip Stage 0 when GUI target set", old_b, new_b, "skipping Stage 0 prompt")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 16 report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done. Dropdown fills on target change; Run no longer re-asks target when GUI speakers are set.")
```

### Expected report (clean run)

```plain
=== Patch 16 report ===
  - reactive _edit_chunk_speakers: ok
  - skip Stage 0 when GUI target set: ok
Backup: maestra.py.bak
```

### How to use after this patch
1. Cut/reuse chunks.
2. Click **Speakers** (or "Set speakers (all selected)"), pick the **target**, set count, pick a voice per slot (dropdown now fills as soon as the target is set, typed or clicked), Save.
3. Click **Run**. It does NOT re-ask source/target; it uses the GUI target + per-chunk voices and dubs straight to `downloads/voiceovers/<target>/`.
### Notes / open
*   Proxy mode and single-speaker runs (no per-chunk speakers configured) still use the Stage 0 popup. Proxy + per-chunk multi-speaker via the skip-path is a future tie-in.
*   If the dropdown is still empty for a given target, that target genuinely has no non-Pro speakers in `languages.json` (a real zero), not a bug.
* * *
## Patch 16 - Fix empty speaker dropdown + stop re-asking target at Run
**Depends on Patch 15.** Two bugs from the screenshots/report:

1. **Empty speaker dropdown** in the Speakers popup even after picking a target. Cause: voices were resolved as `catalog[first_source][target]`, which comes back empty if the populated catalog nests the target under a different/cased source key. Fix: resolve speakers by scanning the WHOLE catalog for a case-insensitive target match and unioning the names, so the dropdown is populated regardless of source key.
2. **Run re-asks target (and source).** The Stage 0 popup asked target again, conflicting with the target set in the Speakers popup. Fix: rewrite `ask_job_config` so when `GUI_TARGET` is set (from the Speakers popup) the **target is pre-filled and locked** (shown, not asked). You only confirm source mode + source + the fallback speaker (used for chunks left at single-speaker default). The fallback speaker list also uses the robust union resolver, so it's never empty.

Both `ask_job_config` and `_edit_chunk_speakers` are replaced wholesale by slicing between stable `def` boundaries (immune to prior edits, idempotent via guards).

Save as **`patch16_speaker_fix.bat`**, snapshot first (`snapshot.bat pre_patch16`), run, paste the report.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch16.py' -Value $p -Encoding UTF8"

python "_patch16.py"
del "_patch16.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

def replace_region(label, start_marker, end_marker, new_text, guard):
    global src
    if guard in src:
        report.append((label, "skipped (already present)")); return
    i = src.find(start_marker)
    if i == -1:
        report.append((label, "start anchor NOT found")); return
    j = src.find(end_marker, i + len(start_marker))
    if j == -1:
        report.append((label, "end anchor NOT found")); return
    src = src[:i] + new_text + src[j:]
    report.append((label, "ok"))

# --- A: rewrite ask_job_config (lock target from GUI_TARGET, robust speaker list) ---
NEW_ASK = '''def _speakers_for_target(catalog, target):
    """Union of speaker names for a target across ALL sources, case-insensitive."""
    t = (target or "").strip().lower()
    out = []
    if not t:
        return out
    for _s, tmap in catalog.items():
        for tt, spks in tmap.items():
            if tt.strip().lower() == t:
                for sp in spks:
                    if sp not in out:
                        out.append(sp)
    return out


def _all_targets(catalog):
    out = []
    for _s, tmap in catalog.items():
        for tt in tmap.keys():
            if tt not in out:
                out.append(tt)
    return sorted(out)


def ask_job_config(parent=None):
    catalog = load_catalog()
    proxy_map = load_proxy_map()
    targets = _all_targets(catalog)
    if tk is None:
        s = next(iter(catalog))
        t = GUI_TARGET or (targets[0] if targets else "")
        spks = _speakers_for_target(catalog, t)
        return JobConfig(s, t, spks[0] if spks else "", s, "", "")
    owns = False
    if parent is None:
        parent = tk.Tk(); parent.withdraw(); owns = True
    win = tk.Toplevel(parent); win.title("Stage 0 - Source and speaker")
    win.geometry("560x320"); win.grab_set()
    result = {"job": None}
    mode_var = tk.StringVar(value="normal")
    src_var = tk.StringVar(); spk_var = tk.StringVar()
    target_var = tk.StringVar(value=GUI_TARGET)

    mode_frame = tk.Frame(win)
    mode_frame.grid(row=0, column=0, columnspan=2, sticky="w", padx=10, pady=(10, 2))
    tk.Label(mode_frame, text="Source mode:").pack(side="left")
    tk.Radiobutton(mode_frame, text="Normal", variable=mode_var, value="normal").pack(side="left", padx=4)
    tk.Radiobutton(mode_frame, text="Proxy (weak source)", variable=mode_var, value="proxy").pack(side="left", padx=4)

    tk.Label(win, text="Spoken language").grid(row=1, column=0, sticky="w", padx=10, pady=8)
    src_box = ttk.Combobox(win, textvariable=src_var, values=list(catalog.keys()), width=34)
    src_box.grid(row=1, column=1, padx=10, pady=8)

    tk.Label(win, text="Target language").grid(row=2, column=0, sticky="w", padx=10, pady=8)
    if GUI_TARGET:
        tk.Label(win, text=GUI_TARGET + "  (set in Speakers popup)", fg="#1a7f37").grid(
            row=2, column=1, sticky="w", padx=10, pady=8)
    else:
        tgt_box = ttk.Combobox(win, textvariable=target_var, values=targets, width=34)
        tgt_box.grid(row=2, column=1, padx=10, pady=8)
        def _on_tgt(_=None):
            spk_box["values"] = _speakers_for_target(catalog, target_var.get()); spk_var.set("")
        tgt_box.bind("<<ComboboxSelected>>", _on_tgt)

    tk.Label(win, text="Default speaker").grid(row=3, column=0, sticky="w", padx=10, pady=8)
    spk_box = ttk.Combobox(win, textvariable=spk_var,
                           values=_speakers_for_target(catalog, target_var.get()), width=34)
    spk_box.grid(row=3, column=1, padx=10, pady=8)

    info = tk.StringVar(value="Target is fixed from the Speakers popup." if GUI_TARGET
                        else "Tip: set target + per-chunk voices via the Speakers buttons first.")
    tk.Label(win, textvariable=info, fg="#555555", wraplength=520, justify="left").grid(
        row=4, column=0, columnspan=2, sticky="w", padx=10, pady=(0, 6))

    def on_mode(*_):
        src_box["values"] = (list(proxy_map.keys()) if mode_var.get() == "proxy"
                             else list(catalog.keys()))
        src_var.set("")
    mode_var.trace_add("write", on_mode)

    def _spk_type(e=None):
        if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
            return
        base = _speakers_for_target(catalog, target_var.get())
        t = spk_box.get().lower()
        spk_box["values"] = [x for x in base if t in x.lower()] if t else base
        try:
            spk_box.icursor("end")
        except Exception:
            pass
    spk_box.bind("<KeyRelease>", _spk_type)

    def confirm():
        t = target_var.get().strip()
        if t not in targets:
            messagebox.showwarning("Target needed", "No target set. Use the Speakers popup, or pick one here."); return
        spk = spk_var.get().strip()
        if spk and spk not in _speakers_for_target(catalog, t):
            messagebox.showwarning("Invalid speaker", "Default speaker is not in " + t + "."); return
        if mode_var.get() == "proxy":
            weak = src_var.get().strip()
            if weak not in proxy_map:
                messagebox.showwarning("Invalid", "Pick a valid weak source from the Proxy list."); return
            pinfo = proxy_map.get(weak, {})
            result["job"] = JobConfig(pinfo.get("proxy", ""), t, spk, weak,
                                      pinfo.get("intermediate", "English"), pinfo.get("reason", ""))
        else:
            s = src_var.get().strip()
            if s not in catalog:
                messagebox.showwarning("Invalid", "Pick a valid spoken language."); return
            result["job"] = JobConfig(s, t, spk, s, "", "")
        win.destroy()
    def cancel():
        result["job"] = None; win.destroy()
    ttk.Button(win, text="Cancel", command=cancel).grid(row=5, column=0, sticky="w", padx=10, pady=14)
    ttk.Button(win, text="Confirm", command=confirm).grid(row=5, column=1, sticky="e", padx=10, pady=14)
    win.wait_window()
    if owns:
        parent.destroy()
    return result["job"]


'''
replace_region("rewrite ask_job_config",
               "def ask_job_config(parent=None):",
               "def resolve_cli_job(args):",
               NEW_ASK,
               "def _speakers_for_target(catalog, target):")

# --- B: rewrite _edit_chunk_speakers (robust union speaker list) ---
NEW_METHOD = '''    def _edit_chunk_speakers(self, idxs):
        try:
            catalog = load_catalog()
        except SystemExit:
            messagebox.showerror("No catalog", "languages.json not found or invalid.")
            return
        targets = _all_targets(catalog)

        def speakers_for(tname):
            return _speakers_for_target(catalog, tname)

        win = tk.Toplevel(self.root)
        win.title("Speakers for chunk " + str(idxs[0]) if len(idxs) == 1 else "Speakers for ALL selected")
        win.geometry("470x520"); win.grab_set()

        global GUI_TARGET
        tk.Label(win, text="Target language:").grid(row=0, column=0, sticky="w", padx=10, pady=8)
        tgt_var = tk.StringVar(value=GUI_TARGET)
        tgt_box = ttk.Combobox(win, textvariable=tgt_var, values=targets, width=30)
        tgt_box.grid(row=0, column=1, padx=6, pady=8)

        tk.Label(win, text="Speaker count:").grid(row=1, column=0, sticky="w", padx=10, pady=8)
        count_var = tk.IntVar(value=len(CHUNK_SPEAKERS.get(idxs[0], [])) or 1)
        rows_frame = tk.Frame(win)
        rows_frame.grid(row=2, column=0, columnspan=2, sticky="nw", padx=10, pady=4)
        voice_vars = []

        def build_rows(*_):
            for w in rows_frame.winfo_children():
                w.destroy()
            voice_vars.clear()
            opts = speakers_for(tgt_var.get())
            try:
                n = max(1, int(count_var.get()))
            except Exception:
                n = 1
            existing = CHUNK_SPEAKERS.get(idxs[0], [])
            for i in range(n):
                tk.Label(rows_frame, text="Speaker " + str(i + 1)).grid(row=i, column=0, sticky="w", pady=3)
                v = tk.StringVar(value=existing[i] if i < len(existing) else "")
                cb = ttk.Combobox(rows_frame, textvariable=v, values=opts, width=30)
                cb.grid(row=i, column=1, padx=6, pady=3)
                def _mk(combo):
                    def _f(e=None):
                        if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                            return
                        base = speakers_for(tgt_var.get())
                        t = combo.get().lower()
                        combo["values"] = [x for x in base if t in x.lower()] if t else base
                        try:
                            combo.icursor("end")
                        except Exception:
                            pass
                    return _f
                cb.bind("<KeyRelease>", _mk(cb))
                voice_vars.append(v)

        def on_target(_=None):
            build_rows()
        tgt_box.bind("<<ComboboxSelected>>", on_target)
        def _tgt_type(e=None):
            if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                return
            t = tgt_box.get().lower()
            tgt_box["values"] = [x for x in targets if t in x.lower()] if t else targets
            try:
                tgt_box.icursor("end")
            except Exception:
                pass
        tgt_box.bind("<KeyRelease>", _tgt_type)

        ttk.Spinbox(win, from_=1, to=12, width=6, textvariable=count_var,
                    command=build_rows).grid(row=1, column=1, sticky="w", padx=6)
        count_var.trace_add("write", build_rows)
        build_rows()

        def save():
            global GUI_TARGET
            tgt = tgt_var.get().strip()
            if tgt not in targets:
                messagebox.showwarning("Target needed", "Pick a valid target language first.")
                return
            GUI_TARGET = tgt
            valid = set(speakers_for(tgt))
            names = [v.get().strip() for v in voice_vars if v.get().strip()]
            bad = [n for n in names if n not in valid]
            if bad:
                messagebox.showwarning("Invalid speaker", "Not in " + tgt + ": " + ", ".join(bad))
                return
            for q in idxs:
                if names:
                    CHUNK_SPEAKERS[q] = list(names)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text=str(len(names)) + " speaker(s): " + ", ".join(names))
                else:
                    CHUNK_SPEAKERS.pop(q, None)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text="1 speaker (default)")
            win.destroy()

        ttk.Button(win, text="Cancel", command=win.destroy).grid(row=9, column=0, sticky="w", padx=10, pady=14)
        ttk.Button(win, text="Save", command=save).grid(row=9, column=1, sticky="e", padx=10, pady=14)
        win.wait_window()

'''
replace_region("rewrite _edit_chunk_speakers",
               "    def _edit_chunk_speakers(self, idxs):",
               "    def _drain_log(self):",
               NEW_METHOD,
               "def speakers_for(tname):")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 16 report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done. Speaker lists populate by target (union); Run no longer re-asks target when set in Speakers popup.")
```

### Expected report (clean run)

```plain
=== Patch 16 report ===
  - rewrite ask_job_config: ok
  - rewrite _edit_chunk_speakers: ok
Backup: maestra.py.bak
```

### How the flow works now
1. Pick chunks. For each (or all-selected), open **Speakers**: choose **Target**, set count, pick voices (now populated from that target's full speaker list). Save sets `GUI_TARGET`.
2. Click **Run**. Stage 0 shows the target **locked** to what you chose (no re-asking). You confirm source mode + source + a default speaker (for any chunk left at count=1).
3. Pipeline runs per chunk with its own count + voices; proxy hop 1 stays single-voice; output lands in `downloads/voiceovers/<target>/`.
### Notes
*   If you never open a Speakers popup, Stage 0 falls back to letting you pick the target there (combobox), so single-speaker runs still work.
*   Speaker resolution is now source-key-agnostic (union across the catalog), which is what fixed the empty dropdown.
* * *
## Patch 14c - Fix: Speakers popup must filter to the target language
**Bug.** The Patch 14b Speakers popup listed the **union of every speaker in the catalog**, shown before any target language was chosen (target is only picked later in the Stage 0 Run popup). User wants the voice list filtered to the **chosen target's** speakers only.

**Fix.** Give the Speakers popup its own **Target language** dropdown at the top. Voice slots then filter to `catalog[source][target]` (source = the catalog's populated key, Hindi, since target->speakers is source-independent). The chosen target is remembered in a new global `SELECTED_TARGET`, so: (a) the next chunk's popup defaults to the same target, and (b) the Stage 0 Run popup prefills it, so you don't pick target twice. If no target is chosen yet, the voice slots stay empty with a prompt.

Depends on Patch 14b. Save as **`patch14c_target_filter.bat`**, snapshot first, run, paste report.

```python
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch14c.py' -Value $p -Encoding UTF8"

python "_patch14c.py"
del "_patch14c.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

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

def replace_region(label, start_marker, end_marker, new_text, guard):
    global src
    if guard in src:
        report.append((label, "skipped (already present)")); return
    i = src.find(start_marker)
    if i == -1:
        report.append((label, "start anchor NOT found")); return
    j = src.find(end_marker, i + len(start_marker))
    if j == -1:
        report.append((label, "end anchor NOT found")); return
    src = src[:i] + new_text + src[j:]
    report.append((label, "ok"))

# --- A: SELECTED_TARGET global ---
old_a = '''CHUNK_SPEAKERS = {}
SUPPRESS_CHUNK_SPEAKERS = False  # True during proxy hop 1 (English) so multi-speaker hits hop 2 only'''
new_a = '''CHUNK_SPEAKERS = {}
SUPPRESS_CHUNK_SPEAKERS = False  # True during proxy hop 1 (English) so multi-speaker hits hop 2 only
SELECTED_TARGET = None  # remembered target so the Speakers popup filters voices + Stage 0 prefills'''
do_replace("SELECTED_TARGET global", old_a, new_a, "SELECTED_TARGET = None")

# --- B: target-aware _edit_chunk_speakers ---
NEW_FN = '''    def _edit_chunk_speakers(self, idxs):
        global SELECTED_TARGET
        try:
            catalog = load_catalog()
        except SystemExit:
            messagebox.showerror("No catalog", "languages.json not found or invalid.")
            return
        src_key = next(iter(catalog))  # target->speakers is source-independent
        targets = sorted(catalog.get(src_key, {}).keys())

        win = tk.Toplevel(self.root)
        win.title("Speakers for chunk " + str(idxs[0]) if len(idxs) == 1 else "Speakers for ALL selected")
        win.geometry("460x480"); win.grab_set()

        tk.Label(win, text="Target language").grid(row=0, column=0, sticky="w", padx=10, pady=8)
        tgt_var = tk.StringVar(value=SELECTED_TARGET or "")
        tgt_box = ttk.Combobox(win, textvariable=tgt_var, values=targets, width=30)
        tgt_box.grid(row=0, column=1, padx=10, pady=8)

        tk.Label(win, text="Speaker count:").grid(row=1, column=0, sticky="w", padx=10, pady=8)
        count_var = tk.IntVar(value=len(CHUNK_SPEAKERS.get(idxs[0], [])) or 1)
        ttk.Spinbox(win, from_=1, to=12, width=6, textvariable=count_var).grid(row=1, column=1, sticky="w", padx=6)

        rows_frame = tk.Frame(win)
        rows_frame.grid(row=2, column=0, columnspan=2, sticky="nw", padx=10, pady=4)
        voice_vars = []

        def target_speakers():
            return catalog.get(src_key, {}).get(tgt_var.get(), [])

        def build_rows(*_):
            for w in rows_frame.winfo_children():
                w.destroy()
            voice_vars.clear()
            opts = target_speakers()
            try:
                n = max(1, int(count_var.get()))
            except Exception:
                n = 1
            existing = CHUNK_SPEAKERS.get(idxs[0], [])
            if not tgt_var.get():
                tk.Label(rows_frame, text="Pick a target language to list its speakers.",
                         fg="#888888").grid(row=0, column=0, columnspan=2, sticky="w", pady=6)
                return
            for i in range(n):
                tk.Label(rows_frame, text="Speaker " + str(i + 1)).grid(row=i, column=0, sticky="w", pady=3)
                v = tk.StringVar(value=existing[i] if i < len(existing) else "")
                cb = ttk.Combobox(rows_frame, textvariable=v, values=opts, width=30)
                cb.grid(row=i, column=1, padx=6, pady=3)
                def _mk(combo):
                    def _f(e=None):
                        if e is not None and e.keysym in ("Up", "Down", "Return", "Escape", "Tab", "Left", "Right"):
                            return
                        t = combo.get().lower()
                        cur = target_speakers()
                        combo["values"] = [x for x in cur if t in x.lower()] if t else cur
                        try:
                            combo.icursor("end")
                        except Exception:
                            pass
                    return _f
                cb.bind("<KeyRelease>", _mk(cb))
                voice_vars.append(v)

        count_var.trace_add("write", build_rows)
        tgt_box.bind("<<ComboboxSelected>>", build_rows)
        tgt_box.bind("<KeyRelease>", build_rows)
        build_rows()

        def save():
            if not tgt_var.get():
                messagebox.showwarning("No target", "Pick a target language first."); return
            SELECTED_TARGET = tgt_var.get()
            names = [v.get().strip() for v in voice_vars if v.get().strip()]
            for q in idxs:
                if names:
                    CHUNK_SPEAKERS[q] = list(names)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text=str(len(names)) + " speaker(s): " + ", ".join(names))
                else:
                    CHUNK_SPEAKERS.pop(q, None)
                    if q in self.spk_labels:
                        self.spk_labels[q].config(text="1 speaker (default)")
            win.destroy()

        ttk.Button(win, text="Cancel", command=win.destroy).grid(row=9, column=0, sticky="w", padx=10, pady=14)
        ttk.Button(win, text="Save", command=save).grid(row=9, column=1, sticky="e", padx=10, pady=14)
        win.wait_window()

'''
replace_region("target-aware speakers popup",
               "    def _edit_chunk_speakers(self, idxs):",
               "    def _drain_log(self):",
               NEW_FN,
               "def target_speakers():")

# --- C: Stage 0 prefills target from SELECTED_TARGET ---
old_c = '''    src_box.bind("<<ComboboxSelected>>", on_src)
    tgt_box.bind("<<ComboboxSelected>>", on_tgt)

    def _typeahead(combo, getter):'''
new_c = '''    src_box.bind("<<ComboboxSelected>>", on_src)
    tgt_box.bind("<<ComboboxSelected>>", on_tgt)

    if SELECTED_TARGET:
        cs = cascade_source()
        if cs:
            tgt_box["values"] = list(catalog.get(cs, {}).keys())
            tgt_var.set(SELECTED_TARGET)
            spk_box["values"] = catalog.get(cs, {}).get(SELECTED_TARGET, [])

    def _typeahead(combo, getter):'''
do_replace("Stage 0 target prefill", old_c, new_c, "if SELECTED_TARGET:")

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 14c report ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Backup: maestra.py.bak")
print("Done. Speakers popup now has a Target dropdown and lists only that target's voices.")
```

### Expected report (clean run)

```plain
=== Patch 14c report ===
  - SELECTED_TARGET global: ok
  - target-aware speakers popup: ok
  - Stage 0 target prefill: ok
Backup: maestra.py.bak
```

After a green run: open **Speakers** on any chunk, pick the **Target language** at top, and the voice slots list only that language's speakers. The choice is remembered for the next chunk and prefilled into the Stage 0 Run popup. Proxy mode benefits most (its cascade source is fixed); in normal mode you still pick source in Stage 0, then target is prefilled.
### Notes
*   Free text still allowed in voice fields (site matches by name), but the dropdown now suggests only target voices.
*   If `SELECTED_TARGET` and the Stage 0 target ever diverge, the Stage 0 choice wins for the actual run; keep them the same.