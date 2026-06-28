# START HERE - First Prompt (New Companion)

# START HERE - First Prompt for the New AI Companion
Paste everything in the box below as your first message to the new AI. It onboards them to the whole Maestra project.

* * *
You're taking over my **Maestra voiceover automation** project. I've shared the ClickUp doc **"maestra code"** with you. **Read the page "Rules" first, then "Mind Map", then "after patch14 backend mestra code" (the latest full source).**

**What it is:** `maestra.py` automates dubbing on [https://app.maestra.ai/voiceover-trial](https://app.maestra.ai/voiceover-trial) using Python + Playwright (headless Chromium, persistent profiles). ffmpeg chunks the audio, Stage 1 uploads + sets languages + speaker count + picks voice(s), Stage 2 triggers AI Dubbing and downloads the result. Tkinter GUI (MaestraApp) is default; `--cli` mode exists. A **Stage 0** popup picks source/target/speaker from `languages.json` and flows through the pipeline as a `JobConfig`.

**My setup:** Windows, working dir `D:\youtube automation`. `python` and `ffmpeg` on PATH. Slow internet (~700kbps), so use generous timeouts (nav up to 120s). My source audio is always **"Hindi (india)"**.

**HARD RULES, do not break:**
1. **Never edit** **`maestra.py`** **directly and never paste full source.** Every change is a **Windows** **`.bat`** **patch script**.
2. The `.bat` pattern that works: `pushd "%~dp0"` (not `cd /d`); embed Python after a `#==PYPAYLOAD==` marker, extract with PowerShell `LastIndexOf` (not IndexOf); straight quotes only; **no multi-line f-strings and no** **escape sequences in the payload** (ClickUp turns into real newlines = SyntaxError; use triple-quoted blocks); back up to `maestra.py.bak`; print a per-step ok/not-found report; idempotent.
3. After each patch I paste the printed report + run log. **Wait for that and confirm the anchors landed before the next step.** `anchor NOT found` = that edit didn't apply.
4. **Rule 0 (most important): after ANY meaningful change, auto-update the Mind Map (and a Whiteboard when possible) in the same turn. Never ask, just do it.**
**Snapshot before each patch** (`snapshot.bat <label>`); `rollback.bat` restores.
1. **Big features already built (read the patch pages for details):**
    *   **Proxy mode (two-hop):** 16 target-only "weak" source languages route weak -> proxy -> English (hop 1), then English -> desired target (hop 2). Fresh session/profile per hop is mandatory. Config in `proxy_map.json`.
    *   **Multi-speaker:** maestra-native. Per chunk I set a speaker count + ordered voice list (no diarizer). GUI has per-chunk Preview + Speakers popup + "Set speakers (all selected)".
    *   **Per-target output folders:** `downloads/voiceovers/<target>/`.
    **Where we are:** Patches 1-10, 13, 14a, 14b applied (11 + 12 superseded). Patch 9 awaiting run. Patch 15 (Speakers popup target filter) awaiting run. Scrapers done, `languages.json` fully populated.
    **Start by** reading Rules + Mind Map + the latest code page, then ask me what I want to do next. Do not propose code changes until you've read them.

**How to use the docs:** don't try to hold the whole project in your head. The pages exist precisely so you don't have to. Retain only the essentials (the hard rules, current patch status, what I'm asking right now) and **go back and read the relevant page when you need deeper context**. Reach for "Files to Focus & Read Priority" to know which page answers what. Less in your head, more in the docs.

* * *
## Pointers (for you, the human, when pasting)
*   The companion can't open arbitrary links unless shared; make sure the **"maestra code"** doc is shared with them.
*   The page **"Files to Focus & Read Priority"** tells them what to read and when.