# Maestra: Stage 0 + languages.json Implementation

# Maestra: Stage 0 + languages.json Implementation

# Maestra Voiceover: Stage 0 + External Language Config
This doc specifies a new **Stage 0** step and an external **`languages.json`** config for `maestra.py`. Goal: stop hardcoding the spoken language, target language, and speaker. Instead, read them from a file you edit, let the user pick from cascading dropdowns after chunking, then inject the chosen strings through Stage 1.

**New flow:** chunk → **Stage 0 popup** (pick source → target → speaker, sourced from `languages.json`) → Stage 1 (uses the picked strings) → Stage 2 → download.
* * *

## 1\. The config file: `languages.json`
Lives next to `maestra.py`. You edit this, never the code, to add languages or speakers. Structure is: **source language → target language → list of speakers**. Names must match [maestra.ai](http://maestra.ai) exactly.

```json
{
  "_comment": "source language -> target language -> list of speakers. Names must match maestra.ai exactly.",
  "Hindi (india)": {
    "english": ["Arjun", "Zephyr", "Maya"],
    "urdu": ["Uzma", "Zephyr"]
  },
  "English (US)": {
    "hindi": ["Arjun", "Maya"],
    "urdu": ["Uzma", "Zephyr"]
  }
}
```

The cascade _is_ the rule "each target has its own speakers": a speaker only appears once you've chosen its source and target, so an invalid combo can't be selected.
* * *

## 2\. The catalog loader
Reads and validates the file. Fails loudly if it's missing or malformed, never silently falls back to a wrong language.

```python
LANGUAGES_CONFIG_PATH = Path("languages.json")

def load_catalog():
    """Reads languages.json -> {source: {target: [speakers]}}. Fails clearly if bad."""
    if not LANGUAGES_CONFIG_PATH.exists():
        print(f"ERROR: {LANGUAGES_CONFIG_PATH} not found. Create it (source->target->[speakers]).")
        sys.exit(1)
    try:
        raw = json.loads(LANGUAGES_CONFIG_PATH.read_text(encoding="utf-8"))
    except Exception as e:
        print(f"ERROR: could not parse {LANGUAGES_CONFIG_PATH}: {e}")
        sys.exit(1)
    catalog = {k: v for k, v in raw.items() if isinstance(v, dict)}  # drop _comment
    if not catalog:
        print(f"ERROR: {LANGUAGES_CONFIG_PATH} has no usable language entries.")
        sys.exit(1)
    return catalog
```

* * *

## 3\. The job object
The three chosen strings, resolved once and passed by reference through the pipeline. Replaces the old `SOURCE_LANGUAGE_OPTION_TEXT` / `TARGET_LANGUAGE_OPTION_TEXT` / `VOICE_ACTOR_NAME` constants as the runtime source of truth.

```python
@dataclass
class JobConfig:
    source: str
    target: str
    speaker: str
```

* * *

## 4\. Stage 0: the popup (GUI)
Fires after chunking, when Run is clicked. Three cascading comboboxes built live from the catalog. Returns a `JobConfig` or `None` (cancel aborts the run).

```python
def ask_job_config(parent=None):
    """Stage 0: cascading source -> target -> speaker from languages.json. Returns JobConfig or None."""
    catalog = load_catalog()
    if tk is None:
        s = next(iter(catalog)); t = next(iter(catalog[s]))
        return JobConfig(s, t, catalog[s][t][0])  # headless fallback
    owns = False
    if parent is None:
        parent = tk.Tk(); parent.withdraw(); owns = True
    win = tk.Toplevel(parent)
    win.title("Stage 0 - Languages and speaker")
    win.geometry("460x230"); win.grab_set()
    result = {"job": None}
    src_var = tk.StringVar(); tgt_var = tk.StringVar(); spk_var = tk.StringVar()

    tk.Label(win, text="Spoken language").grid(row=0, column=0, sticky="w", padx=10, pady=8)
    src_box = ttk.Combobox(win, textvariable=src_var, state="readonly",
                           values=list(catalog.keys()), width=30)
    src_box.grid(row=0, column=1, padx=10, pady=8)

    tk.Label(win, text="Target language").grid(row=1, column=0, sticky="w", padx=10, pady=8)
    tgt_box = ttk.Combobox(win, textvariable=tgt_var, state="readonly", values=[], width=30)
    tgt_box.grid(row=1, column=1, padx=10, pady=8)

    tk.Label(win, text="Speaker").grid(row=2, column=0, sticky="w", padx=10, pady=8)
    spk_box = ttk.Combobox(win, textvariable=spk_var, state="readonly", values=[], width=30)
    spk_box.grid(row=2, column=1, padx=10, pady=8)

    def on_src(_=None):
        tgt_box["values"] = list(catalog.get(src_var.get(), {}).keys())
        tgt_var.set(""); spk_box["values"] = []; spk_var.set("")
    def on_tgt(_=None):
        spk_box["values"] = catalog.get(src_var.get(), {}).get(tgt_var.get(), [])
        spk_var.set("")
    src_box.bind("<<ComboboxSelected>>", on_src)
    tgt_box.bind("<<ComboboxSelected>>", on_tgt)

    def confirm():
        if not (src_var.get() and tgt_var.get() and spk_var.get()):
            messagebox.showwarning("Incomplete", "Pick source, target and speaker.")
            return
        result["job"] = JobConfig(src_var.get(), tgt_var.get(), spk_var.get())
        win.destroy()
    def cancel():
        result["job"] = None; win.destroy()

    ttk.Button(win, text="Cancel", command=cancel).grid(row=3, column=0, sticky="w", padx=10, pady=14)
    ttk.Button(win, text="Confirm", command=confirm).grid(row=3, column=1, sticky="e", padx=10, pady=14)
    win.wait_window()
    if owns:
        parent.destroy()
    return result["job"]
```

* * *

## 5\. Stage 0: CLI resolver
Same `JobConfig`, built from flags instead of the popup, with fail-fast validation against the catalog.

```python
def resolve_cli_job(args):
    catalog = load_catalog()
    src = getattr(args, "source", None) or next(iter(catalog))
    if src not in catalog:
        print(f"ERROR: source '{src}' not in config. Options: {list(catalog.keys())}"); sys.exit(1)
    tgt = getattr(args, "target", None) or next(iter(catalog[src]))
    if tgt not in catalog[src]:
        print(f"ERROR: target '{tgt}' invalid for {src}. Options: {list(catalog[src].keys())}"); sys.exit(1)
    spk = getattr(args, "speaker", None) or catalog[src][tgt][0]
    if spk not in catalog[src][tgt]:
        print(f"ERROR: speaker '{spk}' invalid for {src}->{tgt}. Options: {catalog[src][tgt]}"); sys.exit(1)
    return JobConfig(src, tgt, spk)
```

* * *

## 6\. Threading the job through every stage
The chosen strings replace the hardcoded constants everywhere they were read.

```python
# select_languages_fast: add job param, use job.source / job.target
def select_languages_fast(page, tag, job=None):
    ...
    page.locator("#react-select-4-input").fill(job.source if job else SOURCE_LANGUAGE_OPTION_TEXT)
    page.locator("#react-select-4-input").press("Enter")
    ...
    page.locator("#react-select-5-input").fill(job.target if job else TARGET_LANGUAGE_OPTION_TEXT)
    page.locator("#react-select-5-input").press("Enter")

# stage1_profile: add job param, pass to languages, use job.speaker (+ .first)
def stage1_profile(profile, file_path, job=None):
    ...
    with_retry(tag, "languages", lambda: select_languages_fast(page, tag, job))
    ...
    with_retry(tag, "voice",
        lambda: page.get_by_text(job.speaker if job else VOICE_ACTOR_NAME).first.click(
            timeout=VOICE_TIMEOUT_MS))

# orchestration: carry job down the call chain
def run_all_batches(pairs, batch_size, resume, ledger, job=None):
    ...
    futs = {ex.submit(stage1_profile, p, fp, job): (p, fp) for p, fp in s1_items}

def run_pipeline(pairs, stage2_only=False, resume=False, batch_size=BATCH_SIZE,
                 do_verify=True, do_cleanup=True, job=None):
    ...
    run_all_batches(pairs, batch_size, resume, ledger, job)
```

Stage 2 and download are untouched, they don't care about the language.
### GUI wiring (in `MaestraApp._run`, after `INTERRUPT.clear()`):

```python
job = ask_job_config(self.root)
if job is None:
    print("Stage 0 cancelled - no languages selected.")
    self.run_btn.config(state="normal")
    return
# ...later, in the worker thread:
run_pipeline(pairs, stage2_only=stage2_only, resume=resume,
             batch_size=BATCH_SIZE, do_verify=True, do_cleanup=do_cleanup, job=job)
```

### CLI wiring (in `main`):

```python
ap.add_argument("--source", default=None, help="spoken language (must be in languages.json)")
ap.add_argument("--target", default=None, help="target language for chosen source")
ap.add_argument("--speaker", default=None, help="speaker for chosen target")
# ...before run_pipeline:
job = resolve_cli_job(args)
run_pipeline(pairs, stage2_only=(args.stage == "stage2"), resume=args.resume,
             batch_size=max(1, args.batch_size),
             do_verify=not args.no_verify, do_cleanup=not args.no_cleanup, job=job)
```

* * *

## 7\. Rollout order (as .bat patches)
1. **Drop** **`languages.json`** template + add `load_catalog`, `JobConfig`, `ask_job_config`, `resolve_cli_job`.
2. **Thread** **`job`** through `select_languages_fast` / `stage1_profile` / `run_all_batches` / `run_pipeline`.
3. **Wire Stage 0** into GUI `_run` and add CLI `--source/--target/--speaker`.
* * *

## Known risk
`select_languages_fast` types into hardcoded react-select IDs (`#react-select-4-input`, `#react-select-5-input`) and css-hash classes. Once languages are arbitrary user picks, these brittle selectors matter more and break on any maestra frontend redeploy. **Recommend centralizing all selectors into one dict before relying on this feature.**
* * *

# Ready-to-run .bat patches
Two patches below. Run them in order. Both live in the **same folder as** **`maestra.py`**. Each one writes a small Python helper, runs it, then deletes it (Python is already on your machine). Both **back up** **`maestra.py`** **to** **`maestra.py.bak`** first and are **idempotent** (safe to re-run). Read the printed report after each run: any line saying `anchor NOT found` means that spot didn't match and we patch it by hand.
> Note: these call `python`. If that's not on your PATH, change `python` to `py` in both files.
## Patch 1 of 2 - config file + Stage 0 + threading
Save as **`patch1_stage0.bat`**. This creates `languages.json` (only if missing, so your edits survive), adds the loader / `JobConfig` / popup / CLI resolver, and threads the `job` through every stage.

```plain
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch1.py' -Value $p -Encoding UTF8"

python "_patch1.py"
del "_patch1.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import json, re, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
CFG = Path("languages.json")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)

report = []
if CFG.exists():
    report.append(("languages.json", "already exists (left untouched)"))
else:
    template = {
        "_comment": "source -> target -> [speakers]. Names must match maestra.ai exactly.",
        "Hindi (india)": {"english": ["Arjun", "Zephyr", "Maya"], "urdu": ["Uzma", "Zephyr"]},
        "English (US)": {"hindi": ["Arjun", "Maya"], "urdu": ["Uzma", "Zephyr"]}
    }
    CFG.write_text(json.dumps(template, indent=2, ensure_ascii=False), encoding="utf-8")
    report.append(("languages.json", "created (fill in your real data)"))

src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")

if "class JobConfig" in src:
    report.append(("loader/JobConfig/popup", "already present (skipped)"))
else:
    block = '''

# ==========================================================================
# STAGE 0 - languages/speakers loaded from languages.json
# ==========================================================================
LANGUAGES_CONFIG_PATH = Path("languages.json")

def load_catalog():
    if not LANGUAGES_CONFIG_PATH.exists():
        print(f"ERROR: {LANGUAGES_CONFIG_PATH} not found."); sys.exit(1)
    try:
        raw = json.loads(LANGUAGES_CONFIG_PATH.read_text(encoding="utf-8"))
    except Exception as e:
        print(f"ERROR: could not parse {LANGUAGES_CONFIG_PATH}: {e}"); sys.exit(1)
    catalog = {k: v for k, v in raw.items() if isinstance(v, dict)}
    if not catalog:
        print(f"ERROR: {LANGUAGES_CONFIG_PATH} has no usable entries."); sys.exit(1)
    return catalog

@dataclass
class JobConfig:
    source: str
    target: str
    speaker: str

def ask_job_config(parent=None):
    catalog = load_catalog()
    if tk is None:
        s = next(iter(catalog)); t = next(iter(catalog[s])); return JobConfig(s, t, catalog[s][t][0])
    owns = False
    if parent is None:
        parent = tk.Tk(); parent.withdraw(); owns = True
    win = tk.Toplevel(parent); win.title("Stage 0 - Languages and speaker")
    win.geometry("460x230"); win.grab_set()
    result = {"job": None}
    src_var = tk.StringVar(); tgt_var = tk.StringVar(); spk_var = tk.StringVar()
    tk.Label(win, text="Spoken language").grid(row=0, column=0, sticky="w", padx=10, pady=8)
    src_box = ttk.Combobox(win, textvariable=src_var, state="readonly", values=list(catalog.keys()), width=30)
    src_box.grid(row=0, column=1, padx=10, pady=8)
    tk.Label(win, text="Target language").grid(row=1, column=0, sticky="w", padx=10, pady=8)
    tgt_box = ttk.Combobox(win, textvariable=tgt_var, state="readonly", values=[], width=30)
    tgt_box.grid(row=1, column=1, padx=10, pady=8)
    tk.Label(win, text="Speaker").grid(row=2, column=0, sticky="w", padx=10, pady=8)
    spk_box = ttk.Combobox(win, textvariable=spk_var, state="readonly", values=[], width=30)
    spk_box.grid(row=2, column=1, padx=10, pady=8)
    def on_src(_=None):
        tgt_box["values"] = list(catalog.get(src_var.get(), {}).keys())
        tgt_var.set(""); spk_box["values"] = []; spk_var.set("")
    def on_tgt(_=None):
        spk_box["values"] = catalog.get(src_var.get(), {}).get(tgt_var.get(), []); spk_var.set("")
    src_box.bind("<<ComboboxSelected>>", on_src)
    tgt_box.bind("<<ComboboxSelected>>", on_tgt)
    def confirm():
        if not (src_var.get() and tgt_var.get() and spk_var.get()):
            messagebox.showwarning("Incomplete", "Pick source, target and speaker."); return
        result["job"] = JobConfig(src_var.get(), tgt_var.get(), spk_var.get()); win.destroy()
    def cancel():
        result["job"] = None; win.destroy()
    ttk.Button(win, text="Cancel", command=cancel).grid(row=3, column=0, sticky="w", padx=10, pady=14)
    ttk.Button(win, text="Confirm", command=confirm).grid(row=3, column=1, sticky="e", padx=10, pady=14)
    win.wait_window()
    if owns: parent.destroy()
    return result["job"]

def resolve_cli_job(args):
    catalog = load_catalog()
    src = getattr(args, "source", None) or next(iter(catalog))
    if src not in catalog:
        print(f"ERROR: source '{src}' not in config. Options: {list(catalog.keys())}"); sys.exit(1)
    tgt = getattr(args, "target", None) or next(iter(catalog[src]))
    if tgt not in catalog[src]:
        print(f"ERROR: target '{tgt}' invalid for {src}. Options: {list(catalog[src].keys())}"); sys.exit(1)
    spk = getattr(args, "speaker", None) or catalog[src][tgt][0]
    if spk not in catalog[src][tgt]:
        print(f"ERROR: speaker '{spk}' invalid for {src}->{tgt}. Options: {catalog[src][tgt]}"); sys.exit(1)
    return JobConfig(src, tgt, spk)
'''
    new, n = re.subn(r'(VOICE_ACTOR_NAME\s*=\s*".*?".*\n)', lambda m: m.group(1) + block, src, count=1)
    src = new if n else src
    report.append(("loader/JobConfig/popup/resolver", "inserted" if n else "ANCHOR NOT FOUND"))

edits = [
    ("select_languages_fast sig", r'def select_languages_fast\(page, tag\):', 'def select_languages_fast(page, tag, job=None):'),
    ("source fill", r'\.fill\(SOURCE_LANGUAGE_OPTION_TEXT\)', '.fill(job.source if job else SOURCE_LANGUAGE_OPTION_TEXT)'),
    ("target fill", r'\.fill\(TARGET_LANGUAGE_OPTION_TEXT\)', '.fill(job.target if job else TARGET_LANGUAGE_OPTION_TEXT)'),
    ("stage1_profile sig", r'def stage1_profile\(profile, file_path\):', 'def stage1_profile(profile, file_path, job=None):'),
    ("pass job to languages", r'select_languages_fast\(page, tag\)\)', 'select_languages_fast(page, tag, job))'),
    ("speaker click +.first", r'page\.get_by_text\(VOICE_ACTOR_NAME\)\.click\(', 'page.get_by_text(job.speaker if job else VOICE_ACTOR_NAME).first.click('),
    ("run_all_batches sig", r'def run_all_batches\(pairs, batch_size, resume, ledger\):', 'def run_all_batches(pairs, batch_size, resume, ledger, job=None):'),
    ("stage1 submit", r'ex\.submit\(stage1_profile, p, fp\)', 'ex.submit(stage1_profile, p, fp, job)'),
    ("run_pipeline sig", r'do_verify=True, do_cleanup=True\):', 'do_verify=True, do_cleanup=True, job=None):'),
    ("run_pipeline->batches", r'run_all_batches\(pairs, batch_size, resume, ledger\)', 'run_all_batches(pairs, batch_size, resume, ledger, job)'),
    ("GUI passes job", r'do_cleanup=do_cleanup\)', 'do_cleanup=do_cleanup, job=job)'),
    ("CLI passes job", r'do_cleanup=not args\.no_cleanup\)', 'do_cleanup=not args.no_cleanup, job=job)'),
]
for label, pat, repl in edits:
    src, n = re.subn(pat, repl, src, count=1)
    report.append((label, "ok" if n else "not found (maybe already patched)"))

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 1 report ===")
for name, status in report:
    print(f"  - {name}: {status}")
print("Backup: maestra.py.bak | Config: languages.json")
print("Done. Now run patch2_wire.bat")
```

## Patch 2 of 2 - wire Stage 0 into GUI + CLI
Save as **`patch2_wire.bat`**. This pops the Stage 0 dialog in the GUI Run handler and adds the `--source/--target/--speaker` CLI flags with validation. Run it **after** Patch 1.

```plain
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch2.py' -Value $p -Encoding UTF8"

python "_patch2.py"
del "_patch2.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import re, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)
src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

def insert_after(anchor, lines, guard):
    global src
    if guard in src:
        report.append((anchor, "skipped (already present)")); return
    m = re.search(r'(?m)^([ \t]*)' + anchor + r'[ \t]*$', src)
    if not m:
        report.append((anchor, "anchor NOT found")); return
    indent = m.group(1)
    add = "".join(indent + ln + "\n" for ln in lines)
    end = src.index("\n", m.end()) + 1
    src = src[:end] + add + src[end:]
    report.append((anchor, "inserted"))

def insert_before(anchor, lines, guard):
    global src
    if guard in src:
        report.append((anchor, "skipped (already present)")); return
    m = re.search(r'(?m)^([ \t]*)' + anchor, src)
    if not m:
        report.append((anchor, "anchor NOT found")); return
    indent = m.group(1)
    add = "".join(indent + ln + "\n" for ln in lines)
    src = src[:m.start()] + add + src[m.start():]
    report.append((anchor, "inserted"))

# GUI: pop Stage 0 after INTERRUPT.clear()
insert_after(r'INTERRUPT\.clear\(\)',
    ['job = ask_job_config(self.root)',
     'if job is None:',
     '    print("Stage 0 cancelled - no languages selected.")',
     '    self.run_btn.config(state="normal")',
     '    return'],
    guard='ask_job_config(self.root)')

# CLI: add flags before parse_args
insert_before(r'args = ap\.parse_args\(\)',
    ['ap.add_argument("--source", default=None, help="spoken language (in languages.json)")',
     'ap.add_argument("--target", default=None, help="target language for chosen source")',
     'ap.add_argument("--speaker", default=None, help="speaker for chosen target")'],
    guard='"--source"')

# CLI: build validated job before run_pipeline
insert_before(r'run_pipeline\(pairs, stage2_only=\(args\.stage == "stage2"\),',
    ['job = resolve_cli_job(args)'],
    guard='resolve_cli_job(args)')

# GUI: pass job in the worker's run_pipeline call (only if not already passing job)
if 'do_cleanup=do_cleanup, job=job)' not in src:
    src, n = re.subn(r'do_cleanup=do_cleanup\)', 'do_cleanup=do_cleanup, job=job)', src, count=1)
    report.append(("GUI run_pipeline job arg", "ok" if n else "not found"))
else:
    report.append(("GUI run_pipeline job arg", "already present"))

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 2 report ===")
for name, status in report:
    print(f"  - {name}: {status}")
print("Backup: maestra.py.bak")
print("Done. Edit languages.json, then run maestra.py.")
```

* * *

## Patch 3 (fix) - correct the job wiring
If Patch 1/2 left `job=job` on `verify_and_retry` (causing `TypeError: verify_and_retry() got an unexpected keyword argument 'job'`) and the popup selection is being ignored, run this. It reverts the bad edit and attaches `job` to the **GUI's** **`run_pipeline`** **call** instead. Save as **`patch3_fix.bat`** and run once.

```plain
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch3.py' -Value $p -Encoding UTF8"

python "_patch3.py"
del "_patch3.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import re, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)
src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

# Fix A: verify_and_retry must NOT receive job (revert the bad edit)
src, n = re.subn(r'(verify_and_retry\([^)]*do_cleanup=do_cleanup), job=job\)', r'\1)', src, count=1)
report.append(("remove job from verify_and_retry", "ok" if n else "not found (already clean?)"))

# Fix B: the GUI run_pipeline call must pass job (target the do_verify=True,...do_cleanup line)
if re.search(r'do_verify=True,\s*do_cleanup=do_cleanup, job=job\)', src):
    report.append(("GUI run_pipeline job arg", "already present"))
else:
    src, n = re.subn(r'(do_verify=True,\s*do_cleanup=do_cleanup)\)', r'\1, job=job)', src, count=1)
    report.append(("GUI run_pipeline job arg", "ok" if n else "not found"))

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 3 (fix) report ===")
for name, status in report:
    print(f"  - {name}: {status}")
print("Backup: maestra.py.bak")
print("Done. Re-run maestra.py.")
```

* * *

## Known remaining issue: voice not selectable / Voiceover button disabled
Even with `job` wired correctly, the run log shows two site-interaction failures that are **separate from the wiring**:
*   `get_by_text("Zephyr").first` resolves but **"element is not visible"** - the voice item sits in a scrollable list/panel that isn't on screen, so the click never lands.
*   The **Voiceover** confirm button stays `disabled` (`<button name="pickVoiceModal" ... class="...disabled">`) because no voice was actually selected, and an overlay (`authContainer invokedFromEditor`) intercepts clicks.

Fix direction (next patch): scroll the voice item into view before clicking, e.g. `loc = page.get_by_text(job.speaker).first; loc.scroll_into_view_if_needed(); loc.click()`, and wait for the Voiceover button to become enabled before clicking. Ties back to the **Known Risk** above; the voice panel likely needs a sturdier locator than `get_by_text`.
* * *

## Patch 4 (fix) - thread job through retries + fix invisible voice click
Two fixes in one. **(A)** Threads `job` through the retry/verify chain so retried chunks use your popup selection instead of the hardcoded fallback. **(B)** Replaces the voice click with one that scrolls the voice into view and force-clicks if needed (fixes `element is not visible`). Save as **`patch4_fix.bat`** and run once.

```plain
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch4.py' -Value $p -Encoding UTF8"

python "_patch4.py"
del "_patch4.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import re, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)
src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

# --- A. Thread job through the retry/verify chain ---

# verify_and_retry signature: add job param
src, n = re.subn(r'def verify_and_retry\(pairs, auto_retry=True, do_cleanup=True\):',
                 'def verify_and_retry(pairs, auto_retry=True, do_cleanup=True, job=None):',
                 src, count=1)
report.append(("verify_and_retry sig +job", "ok" if n else "not found"))

# retry_chunk_until_success signature: add job param
src, n = re.subn(r'def retry_chunk_until_success\(chunk_fp, out_filename, max_attempts=None\):',
                 'def retry_chunk_until_success(chunk_fp, out_filename, max_attempts=None, job=None):',
                 src, count=1)
report.append(("retry_chunk_until_success sig +job", "ok" if n else "not found"))

# inside retry: stage1_profile must receive job
src, n = re.subn(r'stage1_profile\(new_profile, str\(chunk_fp\)\)',
                 'stage1_profile(new_profile, str(chunk_fp), job)', src, count=1)
report.append(("retry stage1_profile +job", "ok" if n else "not found (maybe already patched)"))

# inside verify: retry_chunk_until_success must receive job
src, n = re.subn(r'retry_chunk_until_success\(chunk_fp, expected_name\)',
                 'retry_chunk_until_success(chunk_fp, expected_name, job=job)', src, count=1)
report.append(("verify retry call +job", "ok" if n else "not found"))

# run_pipeline must pass job to verify_and_retry (now that it accepts it)
if 'do_cleanup=do_cleanup, job=job)' in src and 'verify_and_retry(pairs, auto_retry=True, do_cleanup=do_cleanup, job=job)' not in src:
    src, n = re.subn(r'verify_and_retry\(pairs, auto_retry=True, do_cleanup=do_cleanup\)',
                     'verify_and_retry(pairs, auto_retry=True, do_cleanup=do_cleanup, job=job)',
                     src, count=1)
    report.append(("run_pipeline->verify +job", "ok" if n else "not found"))
else:
    src2, n = re.subn(r'verify_and_retry\(pairs, auto_retry=True, do_cleanup=do_cleanup\)(?!, job=job)',
                      'verify_and_retry(pairs, auto_retry=True, do_cleanup=do_cleanup, job=job)',
                      src, count=1)
    src = src2
    report.append(("run_pipeline->verify +job", "ok" if n else "already present / not found"))

# --- B. Fix the invisible voice click ---

# Inject a robust voice-selection helper (idempotent)
if "_select_voice" not in src:
    helper = '''
def _select_voice(page, name, timeout=VOICE_TIMEOUT_MS):
    """Scroll the voice item into view, then click. Force-click if still not visible."""
    loc = page.get_by_text(name).first
    try:
        loc.scroll_into_view_if_needed(timeout=8000)
    except Exception:
        pass
    try:
        loc.wait_for(state="visible", timeout=8000)
        loc.click(timeout=timeout)
    except Exception:
        loc.click(force=True, timeout=timeout)

'''
    # place it right before stage1_profile's dataclass/def region: anchor on "class Step1"
    m = re.search(r'(?m)^@dataclass\nclass Step1:', src)
    if m:
        src = src[:m.start()] + helper + src[m.start():]
        report.append(("_select_voice helper", "inserted"))
    else:
        # fallback: prepend before stage1_profile def
        m2 = re.search(r'(?m)^def stage1_profile\(', src)
        if m2:
            src = src[:m2.start()] + helper + src[m2.start():]
            report.append(("_select_voice helper", "inserted (fallback anchor)"))
        else:
            report.append(("_select_voice helper", "ANCHOR NOT FOUND"))
else:
    report.append(("_select_voice helper", "already present"))

# Rewrite the voice click lambda to use the helper (handles patched and unpatched forms)
patterns = [
    r'lambda: page\.get_by_text\(job\.speaker if job else VOICE_ACTOR_NAME\)\.first\.click\(\s*timeout=VOICE_TIMEOUT_MS\)',
    r'lambda: page\.get_by_text\(job\.speaker if job else VOICE_ACTOR_NAME\)\.click\(\s*timeout=VOICE_TIMEOUT_MS\)',
    r'lambda: page\.get_by_text\(VOICE_ACTOR_NAME\)\.click\(\s*timeout=VOICE_TIMEOUT_MS\)',
]
done = False
for pat in patterns:
    src, n = re.subn(pat, 'lambda: _select_voice(page, job.speaker if job else VOICE_ACTOR_NAME)', src, count=1)
    if n:
        report.append(("voice click -> _select_voice", "ok")); done = True; break
if not done:
    report.append(("voice click -> _select_voice", "not found (check manually)"))

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 4 (fix) report ===")
for name, status in report:
    print(f"  - {name}: {status}")
print("Backup: maestra.py.bak")
print("Done. Re-run maestra.py.")
```

After this, retried chunks use your selected voice (no more hardcoded fallback), and the voice click scrolls into view before clicking. If the voice panel still misbehaves, the underlying cause is the brittle `get_by_text` locator (see Known Risk) and we move to a structural selector for the voice list.
* * *

## Patch 5 (cosmetic) - make the log show the real voice
Not a bug in behavior: the `selecting voice actor (...)` log line still prints the hardcoded `VOICE_ACTOR_NAME` constant while the actual click correctly uses `job.speaker`. So the log says "Zephyr" even when "Asad" is really being selected. This patch makes the log print the real value. Save as **`patch5_log.bat`** and run once.

```plain
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch5.py' -Value $p -Encoding UTF8"

python "_patch5.py"
del "_patch5.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import re, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)
src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

src, n = re.subn(r'log\(tag, f"selecting voice actor \(\{VOICE_ACTOR_NAME\}\)\.\.\."\)',
                 'log(tag, f"selecting voice actor ({job.speaker if job else VOICE_ACTOR_NAME})...")',
                 src, count=1)
report.append(("voice log line uses job.speaker", "ok" if n else "not found (maybe already patched)"))

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 5 report ===")
for name, status in report:
    print(f"  - {name}: {status}")
print("Backup: maestra.py.bak")
print("Done. Re-run maestra.py.")
```

* * *

## Patch 6 (recommended) - search-box voice selection
The voice picker has a **"Search for a speaker..."** box. Typing the speaker name filters the grid down to that one voice, eliminating the scroll/visibility problem entirely. This is far more robust than `get_by_text(...).first` against a long scrollable list. Confirmed voice labels are exact (e.g. `get_by_text("Gul")`, `"Salman"`, `"Asad"`, `"Uzma"`), so an exact-text click after filtering is reliable. Save as **`patch6_search.bat`** and run once.

```plain
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch6.py' -Value $p -Encoding UTF8"

python "_patch6.py"
del "_patch6.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import re, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)
src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

# Replace the body of _select_voice with a search-box-driven version.
new_fn = '''def _select_voice(page, name, timeout=VOICE_TIMEOUT_MS):
    """Filter the speaker grid via the search box, then click the exact match."""
    try:
        box = page.get_by_placeholder("Search for a speaker...")
        box.wait_for(state="visible", timeout=8000)
        box.click()
        box.fill("")
        box.fill(name)
        page.wait_for_timeout(600)  # let the grid filter
    except Exception:
        pass  # fall back to direct click if the search box isn't found
    loc = page.get_by_text(name, exact=True).first
    try:
        loc.scroll_into_view_if_needed(timeout=6000)
    except Exception:
        pass
    try:
        loc.wait_for(state="visible", timeout=6000)
        loc.click(timeout=timeout)
    except Exception:
        loc.click(force=True, timeout=timeout)
'''

m = re.search(r'(?ms)^def _select_voice\(page, name, timeout=VOICE_TIMEOUT_MS\):.*?(?=^\S)', src)
if m:
    src = src[:m.start()] + new_fn + "\n" + src[m.end():]
    report.append(("_select_voice search-box body", "replaced"))
else:
    # Helper not present (Patch 4 not applied or different shape): insert before stage1 region.
    anchor = re.search(r'(?m)^@dataclass\nclass Step1:', src)
    if anchor:
        src = src[:anchor.start()] + new_fn + "\n\n" + src[anchor.start():]
        report.append(("_select_voice search-box body", "inserted (helper was missing)"))
    else:
        report.append(("_select_voice search-box body", "ANCHOR NOT FOUND"))

# Make sure the voice step actually calls the helper (in case Patch 4's rewrite didn't land).
if "_select_voice(page, job.speaker if job else VOICE_ACTOR_NAME)" not in src:
    for pat in [
        r'lambda: page\.get_by_text\(job\.speaker if job else VOICE_ACTOR_NAME\)\.first\.click\([^)]*\)',
        r'lambda: page\.get_by_text\(job\.speaker if job else VOICE_ACTOR_NAME\)\.click\([^)]*\)',
        r'lambda: page\.get_by_text\(VOICE_ACTOR_NAME\)\.click\([^)]*\)',
    ]:
        src, n = re.subn(pat, 'lambda: _select_voice(page, job.speaker if job else VOICE_ACTOR_NAME)', src, count=1)
        if n:
            report.append(("voice step -> _select_voice", "ok")); break
    else:
        report.append(("voice step -> _select_voice", "not found (check manually)"))
else:
    report.append(("voice step -> _select_voice", "already wired"))

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 6 report ===")
for name, status in report:
    print(f"  - {name}: {status}")
print("Backup: maestra.py.bak")
print("Done. Re-run maestra.py.")
```

If your Playwright is older and lacks `get_by_placeholder`, tell me and I'll switch it to a CSS/role locator for the search input.
* * *

## Patch 7 - reduce batch size to 2
First-attempt failures (`Page.goto` / voice-click timeouts) were caused by running 3 headless browsers at once starving CPU/bandwidth; the serial retry path always succeeded. This lowers `BATCH_SIZE` from 3 to 2 to cut contention. Save as **`patch7_batch.bat`** and run once.

```plain
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch7.py' -Value $p -Encoding UTF8"

python "_patch7.py"
del "_patch7.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import re, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)
src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

src, n = re.subn(r'(?m)^BATCH_SIZE\s*=\s*\d+', 'BATCH_SIZE = 2', src, count=1)
report.append(("BATCH_SIZE = 2", "ok" if n else "not found"))

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 7 report ===")
for name, status in report:
    print(f"  - {name}: {status}")
print("Backup: maestra.py.bak")
print("Done. Re-run maestra.py.")
```

* * *

## Patch 8 - auto headful for CJK targets (Chinese, Korean, Japanese)
For targets like Chinese/Korean/Japanese, maestra throws **"This language is not supported on your browser"**, an overlay that covers the AI Dubbing button so Stage 2 can never click it. Headless Chromium is what trips that guard. Rather than force headful for every run (slower, pops windows), this patch **detects the target language**: if it contains `chinese`, `korean`, or `japanese` (any case), the run switches to **headful**; otherwise it stays **headless** as before. It also adds a broad locale/`--lang` and dismisses the overlay before the AI Dubbing click. Save as **`patch8_nonlatin.bat`** and run once.
> The headful decision is stored in a module-level flag set once the job is chosen, so it applies to both Stage 1 and Stage 2 (Stage 2 doesn't carry the job object). CJK rendering also needs OS CJK fonts; on Windows install the relevant language pack if you still see tofu boxes.

```plain
@echo off
setlocal
pushd "%~dp0"

if not exist "maestra.py" (
  echo [ERROR] maestra.py not found next to this bat.
  popd & pause & exit /b 1
)

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_patch8.py' -Value $p -Encoding UTF8"

python "_patch8.py"
del "_patch8.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import re, shutil, sys
from pathlib import Path

TARGET = Path("maestra.py")
if not TARGET.exists():
    print("[ERROR] maestra.py not found."); sys.exit(1)
src = TARGET.read_text(encoding="utf-8")
shutil.copyfile(str(TARGET), str(TARGET) + ".bak")
report = []

# 1. Global headful flag + keyword detector (inserted after BATCH_SIZE)
if "HEADFUL_LANG_KEYWORDS" not in src:
    block = '''
# Targets containing any of these keywords (case-insensitive) force headful mode,
# because maestra blocks them on headless browsers ("not supported on your browser").
HEADFUL_LANG_KEYWORDS = ("chinese", "korean", "japanese")
HEADFUL_MODE = False  # set at runtime by run_pipeline based on the chosen target

def needs_headful(target):
    t = (target or "").lower()
    return any(k in t for k in HEADFUL_LANG_KEYWORDS)
'''
    src, n = re.subn(r'(?m)^(BATCH_SIZE\s*=\s*\d+.*\n)', r'\1' + block, src, count=1)
    report.append(("headful flag + detector", "ok" if n else "anchor NOT found"))
else:
    report.append(("headful flag + detector", "already present"))

# 2. new_context: headless follows the global flag (instead of always True)
src, n = re.subn(r'headless=True,', 'headless=not HEADFUL_MODE,', src, count=1)
report.append(("headless follows HEADFUL_MODE", "ok" if n else "not found"))

# 3. run_pipeline sets HEADFUL_MODE from the job target at the very start
if "HEADFUL_MODE = needs_headful" not in src:
    src, n = re.subn(r'(?m)^(\s*)_retry_counter\[0\] = 0',
                     r'\1global HEADFUL_MODE\n'
                     r'\1HEADFUL_MODE = needs_headful(job.target if job else None)\n'
                     r'\1if HEADFUL_MODE:\n\1    print("[mode] CJK target -> running headful (visible browser).")\n'
                     r'\1_retry_counter[0] = 0',
                     src, count=1)
    report.append(("run_pipeline sets HEADFUL_MODE", "ok" if n else "not found"))
else:
    report.append(("run_pipeline sets HEADFUL_MODE", "already present"))

# 4. Add locale + Accept-Language to the context, and a --lang arg
if 'locale="en-US"' not in src:
    src, n = re.subn(r'(user_data_dir=str\(user_data_dir\),\s*\n\s*headless=not HEADFUL_MODE,\s*\n\s*accept_downloads=True,)',
                     r'\1\n        locale="en-US",\n        extra_http_headers={"Accept-Language": "en-US,en;q=0.9"},',
                     src, count=1)
    report.append(("add locale + Accept-Language", "ok" if n else "not found"))
else:
    report.append(("add locale + Accept-Language", "already present"))

# add --lang to the chromium args list (after --no-first-run)
if '"--lang=en-US"' not in src:
    src, n = re.subn(r'("--no-first-run",)', r'\1\n            "--lang=en-US",', src, count=1)
    report.append(("--lang arg", "ok" if n else "not found"))
else:
    report.append(("--lang arg", "already present"))

# 5. Dismiss the "not supported" overlay before clicking AI Dubbing
if "_dismiss_unsupported_overlay" not in src:
    helper = '''def _dismiss_unsupported_overlay(page):
    """If maestra shows a 'language not supported on your browser' overlay, try to clear it."""
    try:
        ov = page.get_by_text("not supported on your browser")
        if ov.count() > 0:
            # try an explicit dismiss/close button, else press Escape
            for label in ("Proceed", "Continue", "OK", "Got it", "Close"):
                btn = page.get_by_role("button", name=label)
                if btn.count() > 0:
                    try:
                        btn.first.click(timeout=4000); break
                    except Exception:
                        pass
            try:
                page.keyboard.press("Escape")
            except Exception:
                pass
            page.wait_for_timeout(800)
    except Exception:
        pass

'''
    m = re.search(r'(?m)^def download_audio\(', src)
    if m:
        src = src[:m.start()] + helper + src[m.start():]
        report.append(("_dismiss_unsupported_overlay helper", "inserted"))
    else:
        report.append(("_dismiss_unsupported_overlay helper", "anchor NOT found"))
else:
    report.append(("_dismiss_unsupported_overlay helper", "already present"))

# call the dismiss helper right before the AI Dubbing click
if "_dismiss_unsupported_overlay(page)" not in src.split("#==")[0] or src.count("_dismiss_unsupported_overlay(page)") < 2:
    src, n = re.subn(r'(\n(\s*)log\(tag, "clicking AI Dubbing\.\.\."\))',
                     r'\n\2_dismiss_unsupported_overlay(page)\1', src, count=1)
    report.append(("call dismiss before AI Dubbing", "ok" if n else "not found"))
else:
    report.append(("call dismiss before AI Dubbing", "already present"))

TARGET.write_text(src, encoding="utf-8")
print("=== Patch 8 report ===")
for name, status in report:
    print(f"  - {name}: {status}")
print("Backup: maestra.py.bak")
print("Done. Re-run maestra.py. CJK targets run visible; others stay headless.")
```

If after this Chinese still shows the overlay, the blocker is OS-level fonts/speech support, not the script; install the Windows CJK language pack and re-run. Paste me the report + next log either way.
* * *

# From-scratch guide (zero to working)
For a brand-new machine with nothing installed. Skip steps you've already done.
## 1\. Install Python
*   Get Python 3.10+ from [python.org](http://python.org).
*   During install, **tick "Add Python to PATH"** (this is what lets the `.bat` files call `python`).
*   Verify in a terminal: `python --version`.
## 2\. Install ffmpeg
*   Download a Windows build (e.g. [gyan.dev](http://gyan.dev)), unzip, and add its `bin` folder to your PATH.
*   Verify: `ffmpeg -version`. The script refuses to cut chunks without it.
## 3\. Install Python packages
In the project folder, run:

```plain
pip install playwright requests
python -m playwright install chromium
```

(`tkinter` ships with standard Python on Windows, no install needed.)
## 4\. Put files in one folder
Drop all of these in the **same directory**:
*   `maestra.py`
*   `patch1_stage0.bat`
*   `patch2_wire.bat`
## 5\. Apply the patches (in order)
1. Double-click **`patch1_stage0.bat`** → read the report → confirm no `ANCHOR NOT FOUND`.
2. Double-click **`patch2_wire.bat`** → read the report → confirm no `anchor NOT found`.

Each patch backs up to `maestra.py.bak`. If anything looks wrong, copy `maestra.py.bak` back over `maestra.py` and tell me what the report said.
## 6\. Fill in `languages.json`
Patch 1 created it with placeholders. Open it and enter your **real** maestra language names and speaker names (they must match the site exactly). Format: source → target → list of speakers.
## 7\. Run it
*   **GUI:** `python maestra.py` → Browse a file → Cut chunks → tick chunks → **Run**. The Stage 0 popup appears: pick source, target, speaker, Confirm.
*   **CLI:** `python maestra.py --cli \"video.mp4\" --source \"Hindi (india)\" --target urdu --speaker Uzma`
## 8\. Get your output
Dubbed files land in `downloads/voiceovers/`, named by chunk number. That folder is never auto-deleted.
## Troubleshooting
*   **`'python' is not recognized`** → Python isn't on PATH. Reinstall with the PATH box ticked, or change `python` to `py` in both `.bat` files.
*   **Report shows** **`ANCHOR NOT found`** → that edit didn't land (maybe the source changed). Paste me the report and I'll fix that spot.
*   **Wrong language/voice on the site** → a name in `languages.json` doesn't match maestra exactly. Fix the spelling.
*   **Dubbing randomly stops working after a maestra update** → the brittle react-select selectors broke (see Known Risk above). Ping me to re-point them.