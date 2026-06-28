# Backups & Rollback

# Backups & Rollback
Utility `.bat` scripts to snapshot and roll back the project files. Same hard rules as patches (`pushd "%~dp0"`, `#==PYPAYLOAD==` via `LastIndexOf`, straight quotes, triple-quoted blocks, per-step report, idempotent). Run from `D:\youtube automation`.
## Why these exist
Every patch does `shutil.copyfile(maestra.py, maestra.py.bak)` **before** writing, so `maestra.py.bak` only ever holds the state right before the **most recent** patch. That undoes exactly ONE patch. For real multi-level rollback ("go back to a known-good build before a batch of updates"), use the snapshot system below: it copies `maestra.py` + `proxy_map.json` + `languages.json` into a timestamped folder under `_backups/`, and rollback restores from any snapshot.

**Recommended habit:** run `snapshot_maestra.bat` right after a patch reports clean and the app actually works (a known-good point). Then if a later batch of updates breaks something, `rollback_maestra.bat` returns you to that exact build.
> Current known-good baseline: **Patch 13 applied + verified.** Snapshot now so you can always return here.
* * *
## snapshot\_maestra.bat
Copies the live project files into `_backups/<timestamp>/` and prints what it saved. Never overwrites an existing snapshot (folder name is timestamped).

```python
@echo off
setlocal
pushd "%~dp0"

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_snapshot.py' -Value $p -Encoding UTF8"

python "_snapshot.py"
del "_snapshot.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys, time
from pathlib import Path

FILES = ["maestra.py", "proxy_map.json", "languages.json", "scrap.py", "scrap2.py"]
stamp = time.strftime("%Y%m%d_%H%M%S")
root = Path("_backups") / stamp
root.mkdir(parents=True, exist_ok=True)

report = []
for name in FILES:
    p = Path(name)
    if p.exists():
        shutil.copyfile(str(p), str(root / name))
        report.append((name, "saved"))
    else:
        report.append((name, "absent (skipped)"))

# Write a small marker so you can label the snapshot later.
(root / "_label.txt").write_text("snapshot " + stamp + " - edit this line to name it
", encoding="utf-8")

print("=== Snapshot " + stamp + " ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Saved to: " + str(root.resolve()))
print("Tip: edit " + str(root / "_label.txt") + " to name this known-good point.")
```

* * *
## rollback\_maestra.bat
Restores the project files from a snapshot under `_backups/`. By default it restores the **most recent** snapshot. Before restoring, it backs up the CURRENT files to `_backups/_pre_rollback_<timestamp>/` so a rollback is itself reversible. To restore a specific older snapshot instead of the latest, set `PICK` to that folder name.

```python
@echo off
setlocal
pushd "%~dp0"

rem To restore a specific snapshot, put its folder name here (else latest is used):
set "PICK="

powershell -NoProfile -Command "$f='%~f0'; $t=Get-Content -LiteralPath $f -Raw; $k='#==PYPAYLOAD=='; $i=$t.LastIndexOf($k); $p=$t.Substring($i + $k.Length); Set-Content -LiteralPath '_rollback.py' -Value $p -Encoding UTF8"

python "_rollback.py" "%PICK%"
del "_rollback.py"
popd
pause
goto :eof
#==PYPAYLOAD==
import shutil, sys, time
from pathlib import Path

backups = Path("_backups")
if not backups.exists():
    print("[ERROR] no _backups/ folder. Run snapshot_maestra.bat first."); sys.exit(1)

pick = sys.argv[1].strip() if len(sys.argv) > 1 and sys.argv[1].strip() else ""
snaps = sorted([d for d in backups.iterdir() if d.is_dir() and not d.name.startswith("_pre_rollback")])
if not snaps:
    print("[ERROR] no snapshots found under _backups/."); sys.exit(1)

if pick:
    chosen = backups / pick
    if not chosen.is_dir():
        print("[ERROR] snapshot '" + pick + "' not found. Available:")
        for d in snaps:
            print("  - " + d.name)
        sys.exit(1)
else:
    chosen = snaps[-1]

# Safety net: back up CURRENT files before overwriting.
stamp = time.strftime("%Y%m%d_%H%M%S")
safety = backups / ("_pre_rollback_" + stamp)
safety.mkdir(parents=True, exist_ok=True)

report = []
for item in chosen.iterdir():
    if item.name == "_label.txt":
        continue
    live = Path(item.name)
    if live.exists():
        shutil.copyfile(str(live), str(safety / item.name))
    shutil.copyfile(str(item), str(live))
    report.append((item.name, "restored"))

print("=== Rollback from " + chosen.name + " ===")
for name, st in report:
    print("  - " + name + ": " + st)
print("Current files backed up to: " + str(safety.resolve()))
print("Done. If this rollback was a mistake, restore from that _pre_rollback folder.")
```

* * *
## How to use
1. After a clean patch + working app, run **`snapshot_maestra.bat`** -> creates `_backups/<timestamp>/`.
2. Do your next batch of patches/updates.
3. If something breaks, run **`rollback_maestra.bat`** -> restores the latest snapshot (and stashes the current broken files in `_pre_rollback_<timestamp>/` just in case).
4. To jump to an older snapshot, open `rollback_maestra.bat`, set `PICK=<folder name>` near the top, run it.
### Notes
*   `_backups/` is never touched by `cleanup_workspace()` (that only wipes chunks/\_profiles/\_debug/\_state and keeps downloads/). Safe to keep snapshots around.
*   The single-file `maestra.py.bak` is still there for a quick one-patch undo, but snapshots are the durable multi-level safety net.
*   To get back to the very original pre-patch code, the **maestra code before patches applied** doc page holds it verbatim.