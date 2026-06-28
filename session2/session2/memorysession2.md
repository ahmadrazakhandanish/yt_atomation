Maestra Project
Workflow Rules
All maestra.py edits delivered as Windows .bat patch scripts ONLY, never hand-edit/paste source
.bat pattern: pushd "%~dp0" (not cd /d); embed Python after #==PYPAYLOAD==; extract via PowerShell LastIndexOf; straight quotes only; NO multi-line f-strings AND no \n escapes in payload (ClickUp turns \n into real newlines = SyntaxError; use triple-quoted blocks); backup to maestra.py.bak; print ok/not-found report; idempotent
After each patch user pastes report+log; confirm anchors landed before next patch. Never blind-anchor code I haven't read; if a section was truncated, ask for it
Big single-function change: replace whole region by slicing between stable def/class boundaries, not many line anchors
ALWAYS auto-update Mind Map (+ Whiteboard when possible) after any meaningful change, same turn, never ask (rule 0, most important)
Snapshot known-good build before each patch (snapshot.bat ); rollback.bat restores
Environment
Windows, dir D:\youtube automation. python + ffmpeg on PATH
Internet ~700kbps SLOW: raise timeouts (nav up to 120s)
Source audio ALWAYS "Hindi (india)" (only real source key in languages.json)
Agent "Sync Sage" auto-syncs handoff docs after a SUCCESSFUL patch (assignee/mention): https://app.clickup.com/90182818360/ai/agents/2kzn16hr-598
Handoff docs all under "maestra code" doc: Rules, Mind Map, Progress, Maestra Patches(session2), Scraper Patches, Backups & Rollback, Speaker Detection and Diarization, "after patch14 backend mestra code" (latest full source)
Page read priority: Rules + Mind Map = every session; current code + patch pages = before patching; rest = when relevant
Project: maestra.py v3
Playwright headless Chromium, persistent profiles. Automates https://app.maestra.ai/voiceover-trial
Tkinter GUI (MaestraApp) default; CLI via --cli
Pipeline: ffmpeg chunks (55s default, 58s cap) -> Stage1 (upload, set langs, set speaker count, pick voice(s), confirm) -> Stage2 (AI Dubbing, capture+download .mp3)
Stage 0: popup/CLI picks source+target+speaker from languages.json; flows as JobConfig. Popup has Normal/Proxy mode toggle + type-ahead
JSONL ledger _state/state.jsonl for resume; per-step retries; parallel batches
Profiles HENG_, base 10000, retry base 20000. Output downloads/voiceovers// (per-target since Patch 13). BATCH_SIZE=2
Files: maestra.py (main), scrap.py (Step1 lang scraper), scrap2.py (Step2 speaker scraper)
Proxy mode (Patch 13, TWO-HOP): 16 weak source langs route weak->proxy->English (hop1) then English->target (hop2). Fresh session/profile per hop MANDATORY (reused profile drops into old project / "click AI Dubbing"). No re-chunking hop2. Hop1 English speaker auto-picked throwaway. Config proxy_map.json
Multi-speaker (Patch 14a+14b): maestra native. Onboarding Speaker Count select; voice modal shows N "Speaker i" tabs. NO diarizer (user rejected). User sets count + ordered voices PER CHUNK manually. GUI: per-chunk Preview (os.startfile) + Speakers popup + "Set speakers (all selected)". CHUNK_SPEAKERS global idx->voices; SUPPRESS_CHUNK_SPEAKERS keeps proxy hop1 single-voice. Speaker order per-upload (first-to-speak) so cross-chunk consistency is user's job via Preview. Non-Pro only (Pro -> Auth dialog)
Site Selectors (brittle; full list in Rules page): source .css-8jlh21/#react-select-4-input; target .css-gg3tq8-control.../#react-select-5-input; options [role="option"]; Upload "Upload File"+input[type=file]; Confirm "Voiceover"; voice grid .modalContent.pickVoiceModal, names .voiceArrayItemLabel, search "Search for a speaker..."; disable Pro .voiceContainerPremiumLabel.show...termsCheckbox; speaker count dialog Onboarding > select.select_option(N), tabs text "Speaker i"
Scrapers
Step1 scrape_languages.py -> languages_scraped.json (78 spoken/88 target)
Step2 scrape_speakers.py -> speakers_scraped.json. Fresh browser per target, resume-skip, save-per-target. Patch S1 added status sidecar (ok|timeout) + retry; cleared all 11 timeouts
Learnings
CJK blocked headless ("not supported" overlay) -> Patch 8 headful (needs_headful + HEADFUL_MODE + _dismiss_unsupported_overlay); OS CJK fonts maybe needed
First-attempt timeouts = contention (3 parallel) -> BATCH_SIZE=2
Voice "not visible" = scrollable panel -> use search box (Patch 6); language pick fuzzy-matches [role=option] (Patch 9)
Two "fuzzy" layers: website option-pick (Patch 9) vs GUI popup type-ahead (Patch 10). Don't conflate
Don't re-post ttk.Combobox per keystroke (steals focus); filter silently. Rebuild dependent dropdowns via trace_add on the controlling var (not just <>) or typed input won't refresh (P16). Speakers popup: target FIRST, voices filter case-insensitive; GUI target+per-chunk speakers => Run skips Stage 0 (P15/16)
Confirmed Urdu non-pro: Gul, Salman, Asad, Uzma. Names must match site EXACTLY
Status
DONE: Stage0+config, full languages.json, Urdu dubbing e2e, both scrapers, Patches 1-10 + 13 + 14a + 14b + 15 APPLIED (11/12 superseded). Snapshot/rollback. Sync Sage agent. Handoff pages for new companion (START HERE, Files to Focus, Handoff Index)
OPEN: run P16 (dropdown+Run fixes); P9 awaiting run; verify multi-speaker + Pashto->Marathi proxy e2e; CLI no proxy/multi-speaker flags; centralize selectors; multi-source scraping