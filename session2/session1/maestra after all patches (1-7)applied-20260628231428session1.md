# maestra after all patches applied

```python
"""
Maestra Voiceover — UNIFIED, Chrome-free, GUI automation (OPTIMIZED v3).

Changes vs v2:
* GUI app (Tkinter): file picker, chunk-length field, tick/checkbox chunk
  selection (no comma typing), stage choice, and a live log pane.
* Stage 2 NO LONGER reloads when the audio link is not detected. It simply
  keeps polling until the capture deadline and then moves on. The end-of-run
  verification still compares dubbed outputs vs. selected chunks and retries.
* cleanup_workspace(): when every selected chunk has been successfully dubbed,
  deletes all working folders (chunks, _profiles, _debug, _state) and keeps
  ONLY the downloads folder.
* All existing Stage 1 / Stage 2 / ledger / retry logic preserved.
"""

import argparse
import json
import os
import queue
import re
import shutil
import subprocess
import sys
import threading
import time
import traceback
from concurrent.futures import ThreadPoolExecutor, as_completed
from dataclasses import dataclass
from pathlib import Path

import requests
from playwright.sync_api import sync_playwright, TimeoutError as PWTimeout

try:
    import tkinter as tk
    from tkinter import filedialog, messagebox, ttk, scrolledtext
except Exception:
    tk = None

# ==========================================================================
# CONFIG
# ==========================================================================
URL = "https://app.maestra.ai/voiceover-trial"

CHUNKS_DIR = Path("chunks")
PROFILES_ROOT = Path("_profiles")
DOWNLOAD_DIR = Path("downloads") / "voiceovers"
DEBUG_DIR = Path("_debug")
LEDGER_PATH = Path("_state") / "state.jsonl"

# Folders that may be wiped by cleanup_workspace(). downloads/ is NEVER touched.
WORKING_DIRS = [CHUNKS_DIR, PROFILES_ROOT, DEBUG_DIR, LEDGER_PATH.parent]

PROFILE_PREFIX = "HENG_"
PROFILE_NUMBER_BASE = 10000
RETRY_PROFILE_BASE = 20000

MAX_SEGMENT_SECONDS = 58          # hard cap
DEFAULT_SEGMENT_SECONDS = 55

AUDIO_EXTS = {".mp3", ".wav", ".m4a", ".aac", ".flac", ".ogg"}
VIDEO_EXTS = {".mp4", ".mov", ".avi", ".mkv", ".webm"}

SOURCE_LANGUAGE_OPTION_TEXT = "Hindi (india)"
TARGET_LANGUAGE_OPTION_TEXT = "urdu"
VOICE_ACTOR_NAME = "Zephyr"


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

AUDIO_URL_PATTERN = re.compile(r"voiceoverOutput/.+\.mp3", re.IGNORECASE)

# --- Timeouts ---
DEFAULT_TIMEOUT_MS = 30000
NAV_TIMEOUT_MS = 45000
UPLOAD_TIMEOUT_MS = 15000
VOICE_TIMEOUT_MS = 35000
CONFIRM_TIMEOUT_MS = 15000
STEP_RETRIES = 2

# --- Stage 2 tuning ---
DUB_FIRST_WAIT_S = 20
CAPTURE_TIMEOUT_S = 120
POLL_MS = 500

BATCH_SIZE = 2

# Targets containing any of these keywords (case-insensitive) force headful mode,
# because maestra blocks them on headless browsers ("not supported on your browser").
HEADFUL_LANG_KEYWORDS = ("chinese", "korean", "japanese")
HEADFUL_MODE = False  # set at runtime by run_pipeline based on the chosen target

def needs_headful(target):
    t = (target or "").lower()
    return any(k in t for k in HEADFUL_LANG_KEYWORDS)
BLOCK_RESOURCE_TYPES = {"image", "font", "media"}
BLOCK_RESOURCE_TYPES_S2 = {"image", "font"}
LEDGER_LOCK = threading.Lock()

_retry_counter_lock = threading.Lock()
_retry_counter = [0]

# ==========================================================================
# Interrupt handler
# ==========================================================================
INTERRUPT = threading.Event()


class Interrupted(Exception):
    pass


def _trigger_interrupt():
    if not INTERRUPT.is_set():
        INTERRUPT.set()
        print("\n>>> Stop requested - finishing safely. Re-run with --resume. <<<\n",
              flush=True)


def check_interrupt():
    if INTERRUPT.is_set():
        raise Interrupted()


def log(tag, msg):
    print(f"[{tag}] {msg}", flush=True)


# ==========================================================================
# Ledger
# ==========================================================================
def read_ledger():
    status = {}
    if not LEDGER_PATH.exists():
        return status
    with LEDGER_PATH.open("r", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if not line:
                continue
            try:
                rec = json.loads(line)
                status[(rec["profile"], rec["phase"])] = rec
            except Exception:
                continue
    return status


def append_ledger(record_data):
    LEDGER_PATH.parent.mkdir(parents=True, exist_ok=True)
    with LEDGER_LOCK:
        with LEDGER_PATH.open("a", encoding="utf-8") as f:
            f.write(json.dumps(record_data) + "\n")


def record(profile, phase, status, **extra):
    rec = {"profile": profile, "phase": phase, "status": status, "ts": time.time()}
    rec.update(extra)
    append_ledger(rec)


# ==========================================================================
# detect_media_type — video vs audio
# ==========================================================================
def detect_media_type(file_path):
    """Returns 'video', 'audio', or raises ValueError for unsupported types."""
    suffix = Path(file_path).suffix.lower()
    if suffix in VIDEO_EXTS:
        return "video"
    if suffix in AUDIO_EXTS:
        return "audio"
    raise ValueError(f"Unsupported file type: {suffix}")


def extract_audio_from_video(video_path):
    """Uses ffmpeg to strip the audio track from a video file. Returns .mp3 path."""
    out = Path(video_path).with_suffix(".extracted_audio.mp3")
    print(f"Detected video file. Extracting audio -> {out} ...")
    cmd = [
        "ffmpeg", "-y", "-i", str(video_path),
        "-vn",
        "-acodec", "libmp3lame", "-q:a", "2",
        str(out),
    ]
    subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, check=True)
    print(f"Audio extracted: {out}")
    return out


# ==========================================================================
# ffmpeg helpers
# ==========================================================================
def ffmpeg_available():
    try:
        subprocess.run(["ffmpeg", "-version"], stdout=subprocess.DEVNULL,
                       stderr=subprocess.DEVNULL, check=True)
        return True
    except Exception:
        return False


def cut_into_chunks(input_file, segment_seconds=DEFAULT_SEGMENT_SECONDS):
    """
    Slices audio into numbered chunks of up to segment_seconds each.
    Automatically extracts audio first if a video file is given.
    """
    media_type = detect_media_type(input_file)
    audio_file = input_file
    if media_type == "video":
        audio_file = extract_audio_from_video(input_file)

    CHUNKS_DIR.mkdir(parents=True, exist_ok=True)
    for old in CHUNKS_DIR.glob("*.mp3"):
        try:
            old.unlink()
        except Exception:
            pass

    pattern = str(CHUNKS_DIR / "%d.mp3")
    cmd = [
        "ffmpeg", "-y", "-i", str(audio_file),
        "-vn",
        "-acodec", "libmp3lame", "-q:a", "2",
        "-f", "segment",
        "-segment_time", str(segment_seconds),
        "-segment_start_number", "1",
        "-reset_timestamps", "1",
        pattern,
    ]
    print(f"Cutting audio into <= {segment_seconds}s chunks...")
    subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, check=True)

    chunks = sorted(
        [p for p in CHUNKS_DIR.glob("*.mp3") if p.stem.isdigit()],
        key=lambda p: int(p.stem),
    )
    print(f"Created {len(chunks)} chunk(s): {CHUNKS_DIR}/1.mp3 .. "
          f"{CHUNKS_DIR}/{len(chunks)}.mp3")
    return chunks


def list_existing_chunks():
    if not CHUNKS_DIR.exists():
        return []
    return sorted(
        [p for p in CHUNKS_DIR.glob("*.mp3") if p.stem.isdigit()],
        key=lambda p: int(p.stem),
    )


# ==========================================================================
# Profile helpers
# ==========================================================================
def profile_for_index(i):
    return f"{PROFILE_PREFIX}{PROFILE_NUMBER_BASE + i}"


def next_retry_profile():
    with _retry_counter_lock:
        _retry_counter[0] += 1
        return f"{PROFILE_PREFIX}{RETRY_PROFILE_BASE + _retry_counter[0]}"


def output_name(profile):
    try:
        num = int(profile.split("_")[1])
        if PROFILE_NUMBER_BASE < num <= PROFILE_NUMBER_BASE + 9999:
            return f"{num - PROFILE_NUMBER_BASE}.mp3"
    except Exception:
        pass
    return f"{profile}.mp3"


def build_pairs(chunks):
    """Map each chunk path to its canonical profile (1-based)."""
    pairs = []
    for fp in chunks:
        idx = int(fp.stem)          # chunk files are named 1.mp3, 3.mp3, etc.
        pairs.append((profile_for_index(idx), fp))
    return pairs


def chunk_index_from_profile(profile):
    try:
        return int(profile.split("_")[1]) - PROFILE_NUMBER_BASE
    except Exception:
        return None


# ==========================================================================
# Playwright helpers
# ==========================================================================
def _make_blocker(resource_types):
    def _route(route):
        try:
            if route.request.resource_type in resource_types:
                return route.abort()
        except Exception:
            pass
        return route.continue_()
    return _route


def wait_loaded(page, timeout=DEFAULT_TIMEOUT_MS):
    try:
        page.wait_for_load_state("domcontentloaded", timeout=timeout)
    except PWTimeout:
        pass


def with_retry(tag, label, fn, retries=STEP_RETRIES):
    delay = 0.4
    for attempt in range(1, retries + 1):
        check_interrupt()
        try:
            return fn()
        except Interrupted:
            raise
        except Exception as e:
            if attempt == retries:
                raise
            log(tag, f"step '{label}' retry {attempt}/{retries}: {e}")
            time.sleep(delay)
            delay = min(delay * 1.8, 5)


def dump_debug(page, profile, name, text):
    out = DEBUG_DIR / profile
    out.mkdir(parents=True, exist_ok=True)
    try:
        page.screenshot(path=str(out / f"{name}.png"), full_page=True)
    except Exception:
        pass
    try:
        (out / f"{name}.html").write_text(page.content(), encoding="utf-8")
    except Exception:
        pass
    (out / f"{name}.txt").write_text(text, encoding="utf-8")


def new_context(pw, profile, block_types):
    user_data_dir = PROFILES_ROOT / profile
    user_data_dir.mkdir(parents=True, exist_ok=True)
    ctx = pw.chromium.launch_persistent_context(
        user_data_dir=str(user_data_dir),
        headless=not HEADFUL_MODE,
        accept_downloads=True,
        locale="en-US",
        extra_http_headers={"Accept-Language": "en-US,en;q=0.9"},
        args=[
            "--no-first-run",
            "--lang=en-US",
            "--no-default-browser-check",
            "--disable-session-crashed-bubble",
            "--hide-crash-restore-bubble",
            "--blink-settings=imagesEnabled=false",
        ],
    )
    ctx.route("**/*", _make_blocker(block_types))
    return ctx


# ==========================================================================
# Fast language selection
# ==========================================================================
def select_languages_fast(page, tag, job=None):
    log(tag, "waiting for Onboarding dialog...")
    page.get_by_role("dialog", name="Onboarding").wait_for(
        state="visible", timeout=DEFAULT_TIMEOUT_MS
    )
    log(tag, "source language (Hindi)...")
    page.locator(".css-8jlh21").first.click()
    page.locator("#react-select-4-input").fill(job.source if job else SOURCE_LANGUAGE_OPTION_TEXT)
    page.locator("#react-select-4-input").press("Enter")
    log(tag, "target language (Urdu)...")
    page.locator(".css-gg3tq8-control > .css-14ef2ah > .css-8jlh21").click()
    page.locator("#react-select-5-input").fill(job.target if job else TARGET_LANGUAGE_OPTION_TEXT)
    page.locator("#react-select-5-input").press("Enter")


# ==========================================================================
# STAGE 1
# ==========================================================================

def _select_voice(page, name, timeout=VOICE_TIMEOUT_MS):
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

@dataclass
class Step1:
    attached: bool = False
    uploaded: bool = False
    voice: bool = False
    confirmed: bool = False


def stage1_profile(profile, file_path, job=None):
    tag = profile
    fp = Path(file_path)
    if not fp.exists():
        record(profile, "stage1", "failed", error="chunk not found", file=str(fp))
        return f"[{tag}] STAGE1 ERROR: chunk missing {fp}"

    st = Step1()
    try:
        check_interrupt()
        with sync_playwright() as pw:
            ctx = new_context(pw, profile, BLOCK_RESOURCE_TYPES)
            try:
                page = ctx.pages[0] if ctx.pages else ctx.new_page()
                page.set_default_timeout(DEFAULT_TIMEOUT_MS)
                page.set_default_navigation_timeout(NAV_TIMEOUT_MS)

                with_retry(tag, "navigate",
                           lambda: page.goto(URL, wait_until="domcontentloaded"))
                wait_loaded(page)

                with_retry(tag, "languages", lambda: select_languages_fast(page, tag, job))

                def attach():
                    fi = page.locator("input[type='file']").first
                    fi.wait_for(state="attached", timeout=UPLOAD_TIMEOUT_MS)
                    fi.set_input_files(str(fp))
                log(tag, f"attaching {fp.name}...")
                with_retry(tag, "attach", attach)
                st.attached = True

                log(tag, "clicking Upload File...")
                with_retry(
                    tag, "upload",
                    lambda: page.get_by_role("button", name="Upload File").click(
                        timeout=UPLOAD_TIMEOUT_MS))
                st.uploaded = True

                log(tag, f"selecting voice actor ({VOICE_ACTOR_NAME})...")
                with_retry(
                    tag, "voice",
                    lambda: _select_voice(page, job.speaker if job else VOICE_ACTOR_NAME))
                st.voice = True

                log(tag, "clicking Voiceover (confirm)...")
                with_retry(
                    tag, "confirm",
                    lambda: page.get_by_role("button", name="Voiceover").click(
                        timeout=CONFIRM_TIMEOUT_MS))
                st.confirmed = True

                status = ("completed" if st.confirmed else
                          "voice_selected" if st.voice else
                          "uploaded" if st.uploaded else
                          "attached" if st.attached else "started")
                record(profile, "stage1", status, file=str(fp))
                if status != "completed":
                    dump_debug(page, profile, "stage1_incomplete",
                               f"stage1 status={status}")
                log(tag, f"STAGE1 done - {status}")
                return f"[{tag}] STAGE1 {status.upper()}"
            except Exception as e:
                if not isinstance(e, Interrupted):
                    try:
                        dump_debug(ctx.pages[0], profile, "stage1_error",
                                   str(e) + "\n\n" + traceback.format_exc())
                    except Exception:
                        pass
                status = ("voice_selected" if st.voice else
                          "uploaded" if st.uploaded else
                          "attached" if st.attached else "started")
                if not isinstance(e, Interrupted):
                    record(profile, "stage1", status, error=str(e), file=str(fp))
                raise
            finally:
                ctx.close()
    except Interrupted:
        record(profile, "stage1", "interrupted")
        return f"[{tag}] STAGE1 INTERRUPTED - re-run with --resume"
    except Exception as e:
        return f"[{tag}] STAGE1 FAILED: {e}"


# ==========================================================================
# STAGE 2  (NO RELOAD — just keep polling, then move on)
# ==========================================================================
def _dismiss_unsupported_overlay(page):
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

def download_audio(url, profile, out_filename):
    DOWNLOAD_DIR.mkdir(parents=True, exist_ok=True)
    out = DOWNLOAD_DIR / out_filename
    resp = requests.get(url, timeout=180)
    resp.raise_for_status()
    out.write_bytes(resp.content)
    log(profile, f"saved {out} ({len(resp.content):,} bytes)")
    return str(out)


def stage2_profile(profile, out_filename=None):
    tag = profile
    if out_filename is None:
        out_filename = output_name(profile)
    captured = {"url": None}
    try:
        check_interrupt()
        with sync_playwright() as pw:
            ctx = new_context(pw, profile, BLOCK_RESOURCE_TYPES_S2)
            try:
                page = ctx.pages[0] if ctx.pages else ctx.new_page()
                page.set_default_timeout(DEFAULT_TIMEOUT_MS)
                page.set_default_navigation_timeout(NAV_TIMEOUT_MS)

                def on_response(r):
                    if captured["url"]:
                        return
                    try:
                        if r.status == 200 and AUDIO_URL_PATTERN.search(r.url):
                            captured["url"] = r.url
                    except Exception:
                        pass
                ctx.on("response", on_response)

                log(tag, f"opening {URL}")
                page.goto(URL, wait_until="domcontentloaded")

                _dismiss_unsupported_overlay(page)

                log(tag, "clicking AI Dubbing...")
                with_retry(
                    tag, "ai-dubbing",
                    lambda: page.get_by_text("AI Dubbing").first.click(
                        timeout=DEFAULT_TIMEOUT_MS))

                log(tag, f"waiting {DUB_FIRST_WAIT_S}s after AI Dubbing...")
                time.sleep(DUB_FIRST_WAIT_S)

                # ---- NO RELOAD: just keep polling until the deadline. ----
                deadline = time.time() + CAPTURE_TIMEOUT_S
                while captured["url"] is None and time.time() < deadline:
                    check_interrupt()
                    page.wait_for_timeout(POLL_MS)

                if captured["url"]:
                    log(tag, f"captured: {captured['url'][:90]}...")
                    out = download_audio(captured["url"], profile, out_filename)
                    record(profile, "stage2", "completed",
                           audio_url=captured["url"], out=out)
                    return f"[{tag}] STAGE2 COMPLETED -> {out_filename}"

                # Link never appeared. Do NOT reload — just move on.
                dump_debug(page, profile, "stage2_no_audio",
                           "no voiceoverOutput request captured (no reload)")
                record(profile, "stage2", "no_audio")
                log(tag, "STAGE2 NO_AUDIO - skipping (no reload), moving on.")
                return f"[{tag}] STAGE2 NO_AUDIO"
            finally:
                ctx.close()
    except Interrupted:
        record(profile, "stage2", "interrupted")
        return f"[{tag}] STAGE2 INTERRUPTED - re-run with --resume"
    except Exception as e:
        record(profile, "stage2", "error", error=str(e))
        return f"[{tag}] STAGE2 ERROR: {e}"


# ==========================================================================
# Retry a single chunk until Stage 2 succeeds
# ==========================================================================
def retry_chunk_until_success(chunk_fp, out_filename, max_attempts=None, job=None):
    """
    Creates brand-new profiles for chunk_fp and runs Stage 1 + Stage 2
    until Stage 2 succeeds (or interrupted / max_attempts reached).
    """
    attempt = 0
    while True:
        check_interrupt()
        attempt += 1
        if max_attempts is not None and attempt > max_attempts:
            print(f"[RETRY] giving up on {chunk_fp} after {max_attempts} attempt(s).",
                  flush=True)
            return None
        new_profile = next_retry_profile()
        chunk_idx = Path(chunk_fp).stem
        print(f"\n[RETRY] chunk {chunk_idx} -> new profile {new_profile} "
              f"(attempt #{attempt})", flush=True)

        s1_result = stage1_profile(new_profile, str(chunk_fp), job)
        print(s1_result, flush=True)

        ledger = read_ledger()
        if ledger.get((new_profile, "stage1"), {}).get("status") != "completed":
            print(f"[RETRY] Stage 1 failed for {new_profile}, fresh profile next...",
                  flush=True)
            continue

        check_interrupt()

        s2_result = stage2_profile(new_profile, out_filename)
        print(s2_result, flush=True)

        ledger = read_ledger()
        if ledger.get((new_profile, "stage2"), {}).get("status") == "completed":
            print(f"[RETRY] chunk {chunk_idx} SUCCESS on attempt #{attempt} "
                  f"with {new_profile}", flush=True)
            return new_profile

        print(f"[RETRY] Stage 2 no audio for {new_profile}, fresh profile next...",
              flush=True)


# ==========================================================================
# Output verification + auto cleanup
# ==========================================================================
def find_missing(pairs):
    """Returns list of (idx, chunk_path, expected_filename) that are not dubbed."""
    DOWNLOAD_DIR.mkdir(parents=True, exist_ok=True)
    missing = []
    for profile, chunk_fp in pairs:
        idx = chunk_index_from_profile(profile)
        if idx is None:
            idx = int(Path(chunk_fp).stem)
        expected_name = f"{idx}.mp3"
        expected_path = DOWNLOAD_DIR / expected_name
        if not expected_path.exists() or expected_path.stat().st_size == 0:
            missing.append((idx, chunk_fp, expected_name))
    return missing


def verify_and_retry(pairs, auto_retry=True, do_cleanup=True, job=None):
    """
    Compares dubbed outputs vs. selected chunks. Retries missing chunks with
    fresh profiles. If EVERYTHING is dubbed at the end and do_cleanup is True,
    wipes all working folders except downloads/.
    """
    print("\n=== OUTPUT VERIFICATION ===")
    missing = find_missing(pairs)

    for profile, chunk_fp in pairs:
        idx = chunk_index_from_profile(profile)
        if idx is None:
            idx = int(Path(chunk_fp).stem)
        expected_path = DOWNLOAD_DIR / f"{idx}.mp3"
        if expected_path.exists() and expected_path.stat().st_size > 0:
            print(f"  OK:      chunk {idx} -> {expected_path} "
                  f"({expected_path.stat().st_size:,} bytes)")
        else:
            print(f"  MISSING: chunk {idx} -> {expected_path}")

    if not missing:
        print("All outputs verified. Nothing to retry.")
        if do_cleanup and not INTERRUPT.is_set():
            cleanup_workspace()
        return True

    print(f"\n{len(missing)} chunk(s) missing: {[m[0] for m in missing]}")

    if auto_retry and not INTERRUPT.is_set():
        print(f"\nRetrying {len(missing)} missing chunk(s) with fresh profiles...")
        for idx, chunk_fp, expected_name in missing:
            if INTERRUPT.is_set():
                print("Interrupted during verify-retry.")
                break
            print(f"\n--- Retrying chunk {idx} ({chunk_fp}) ---")
            retry_chunk_until_success(chunk_fp, expected_name, job=job)

    still_missing = find_missing(pairs)
    if still_missing:
        print(f"\nWARNING: {len(still_missing)} chunk(s) still missing after retry: "
              f"{[m[0] for m in still_missing]}")
        print("Skipping cleanup because not all chunks are dubbed.")
        return False

    print("\nAll chunks successfully dubbed after retry!")
    if do_cleanup and not INTERRUPT.is_set():
        cleanup_workspace()
    return True


def cleanup_workspace():
    """
    Deletes every working folder (chunks, _profiles, _debug, _state) and keeps
    ONLY the downloads folder. Called when all selected chunks are dubbed.
    """
    print("\n=== CLEANUP (keeping only downloads/) ===")
    download_root = Path("downloads").resolve()
    for d in WORKING_DIRS:
        try:
            resolved = d.resolve()
            # Safety: never delete the downloads tree.
            if resolved == download_root or download_root in resolved.parents:
                print(f"  SKIP (protected): {d}")
                continue
            if d.exists():
                shutil.rmtree(d, ignore_errors=True)
                print(f"  deleted: {d}")
            else:
                print(f"  (absent): {d}")
        except Exception as e:
            print(f"  could not delete {d}: {e}")
    print(f"Kept: {DOWNLOAD_DIR}")


# ==========================================================================
# Orchestration
# ==========================================================================
def chunked(seq, size):
    for i in range(0, len(seq), size):
        yield seq[i:i + size]


def run_all_batches(pairs, batch_size, resume, ledger, job=None):
    batches = list(chunked(pairs, batch_size))
    print(f"\n=== Pipeline: {len(pairs)} profile(s) in "
          f"{len(batches)} batch(es) of up to {batch_size} ===")

    all_results = []
    for bnum, batch in enumerate(batches, 1):
        if INTERRUPT.is_set():
            print(f"Interrupted - not starting batch {bnum}/{len(batches)}.")
            break

        print(f"\n{'='*60}")
        print(f"  BATCH {bnum}/{len(batches)}  ({len(batch)} chunk(s))")
        print(f"{'='*60}")

        # Stage 1
        s1_items = [
            (p, str(fp)) for p, fp in batch
            if not (resume and ledger.get((p, "stage1"), {}).get("status") == "completed")
        ]
        if resume and len(s1_items) < len(batch):
            print(f"--resume: skipping {len(batch) - len(s1_items)} "
                  f"already-completed Stage 1(s).")

        if s1_items:
            print(f"\n--- Batch {bnum}: Stage 1 ({len(s1_items)} profile(s)) ---")
            with ThreadPoolExecutor(max_workers=len(s1_items)) as ex:
                futs = {ex.submit(stage1_profile, p, fp, job): (p, fp) for p, fp in s1_items}
                for fut in as_completed(futs):
                    res = fut.result()
                    print(res, flush=True)
                    all_results.append(res)
        else:
            print(f"--- Batch {bnum}: Stage 1 - all already done ---")

        if INTERRUPT.is_set():
            break

        # Stage 2
        ledger = read_ledger()
        s2_items = []
        for p, fp in batch:
            if ledger.get((p, "stage1"), {}).get("status") != "completed":
                print(f"[{p}] skipping Stage 2 - Stage 1 not completed.")
                continue
            if resume and ledger.get((p, "stage2"), {}).get("status") == "completed":
                continue
            s2_items.append((p, fp))

        if s2_items:
            print(f"\n--- Batch {bnum}: Stage 2 ({len(s2_items)} profile(s)) ---")
            with ThreadPoolExecutor(max_workers=len(s2_items)) as ex:
                futs = {ex.submit(stage2_profile, p): (p, fp) for p, fp in s2_items}
                for fut in as_completed(futs):
                    res = fut.result()
                    print(res, flush=True)
                    all_results.append(res)
        else:
            print(f"--- Batch {bnum}: Stage 2 - nothing to run ---")

    return all_results


def run_stage2_only(pairs, batch_size, resume, ledger):
    batches = list(chunked(pairs, batch_size))
    print(f"\n=== Stage 2 only: {len(pairs)} profile(s) in {len(batches)} batch(es) ===")
    all_results = []
    for bnum, batch in enumerate(batches, 1):
        if INTERRUPT.is_set():
            break
        print(f"\n--- Stage 2 batch {bnum}/{len(batches)} ({len(batch)}) ---")
        s2_items = [
            (p, fp) for p, fp in batch
            if not (resume and ledger.get((p, "stage2"), {}).get("status") == "completed")
        ]
        if s2_items:
            with ThreadPoolExecutor(max_workers=len(s2_items)) as ex:
                futs = {ex.submit(stage2_profile, p): (p, fp) for p, fp in s2_items}
                for fut in as_completed(futs):
                    res = fut.result()
                    print(res, flush=True)
                    all_results.append(res)
    return all_results


def print_summary(pairs):
    ledger = read_ledger()
    print("\n=== SUMMARY ===")
    done = 0
    for p, _ in pairs:
        st1 = ledger.get((p, "stage1"), {}).get("status", "-")
        st2 = ledger.get((p, "stage2"), {}).get("status", "-")
        if st2 == "completed":
            done += 1
        print(f"  {p} -> {output_name(p)} | stage1={st1} stage2={st2}")
    print(f"\n{done}/{len(pairs)} fully dubbed. Output: {DOWNLOAD_DIR}/")
    if INTERRUPT.is_set():
        print("Run was interrupted - re-run with --resume to finish.")


def run_pipeline(pairs, stage2_only=False, resume=False, batch_size=BATCH_SIZE,
                 do_verify=True, do_cleanup=True, job=None):
    """Headless-friendly pipeline entry used by both CLI and GUI."""
    global HEADFUL_MODE
    HEADFUL_MODE = needs_headful(job.target if job else None)
    if HEADFUL_MODE:
        print("[mode] CJK target -> running headful (visible browser).")
    _retry_counter[0] = 0
    ledger = read_ledger() if resume else {}
    if stage2_only:
        print("\nStage 2 only mode - skipping Stage 1.")
        run_stage2_only(pairs, batch_size, resume, ledger)
    else:
        run_all_batches(pairs, batch_size, resume, ledger, job)

    if do_verify and not INTERRUPT.is_set():
        verify_and_retry(pairs, auto_retry=True, do_cleanup=do_cleanup, job=job)

    print_summary(pairs)
    print(f"State ledger: {LEDGER_PATH}")


# ==========================================================================
# GUI APP — tick/checkbox chunk selection (Tkinter)
# ==========================================================================
class _StdoutRedirector:
    """Routes print() output into a thread-safe queue for the GUI log pane."""
    def __init__(self, q):
        self.q = q

    def write(self, s):
        if s:
            self.q.put(s)

    def flush(self):
        pass


class MaestraApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Maestra Voiceover Automation v3")
        self.root.geometry("760x680")

        self.input_file = tk.StringVar()
        self.chunk_length = tk.IntVar(value=DEFAULT_SEGMENT_SECONDS)
        self.stage_var = tk.StringVar(value="both")
        self.resume_var = tk.BooleanVar(value=False)
        self.cleanup_var = tk.BooleanVar(value=True)

        self.chunk_vars = {}        # idx -> tk.BooleanVar
        self.chunk_paths = {}       # idx -> Path
        self.log_queue = queue.Queue()
        self.worker = None

        self._build_ui()
        self._refresh_chunk_list(list_existing_chunks())
        self.root.after(120, self._drain_log)

    # ---------- UI construction ----------
    def _build_ui(self):
        pad = {"padx": 8, "pady": 4}

        top = ttk.LabelFrame(self.root, text="1. Source media")
        top.pack(fill="x", **pad)
        ttk.Entry(top, textvariable=self.input_file, width=70).pack(
            side="left", fill="x", expand=True, padx=6, pady=6)
        ttk.Button(top, text="Browse...", command=self._browse).pack(
            side="left", padx=6)

        mid = ttk.LabelFrame(self.root, text="2. Cut into chunks")
        mid.pack(fill="x", **pad)
        ttk.Label(mid, text=f"Chunk length (1-{MAX_SEGMENT_SECONDS}s):").pack(
            side="left", padx=6, pady=6)
        ttk.Spinbox(mid, from_=1, to=MAX_SEGMENT_SECONDS, width=6,
                    textvariable=self.chunk_length).pack(side="left", padx=6)
        ttk.Button(mid, text="Cut chunks", command=self._cut_chunks).pack(
            side="left", padx=6)
        ttk.Button(mid, text="Reuse existing",
                   command=lambda: self._refresh_chunk_list(list_existing_chunks())
                   ).pack(side="left", padx=6)

        sel = ttk.LabelFrame(self.root, text="3. Select chunks (tick to dub)")
        sel.pack(fill="both", expand=True, **pad)

        bar = ttk.Frame(sel)
        bar.pack(fill="x")
        ttk.Button(bar, text="Select all",
                   command=lambda: self._set_all(True)).pack(side="left", padx=4, pady=4)
        ttk.Button(bar, text="Clear all",
                   command=lambda: self._set_all(False)).pack(side="left", padx=4)
        self.count_label = ttk.Label(bar, text="0 chunks")
        self.count_label.pack(side="right", padx=8)

        # Scrollable checkbox area
        canvas_frame = ttk.Frame(sel)
        canvas_frame.pack(fill="both", expand=True)
        self.canvas = tk.Canvas(canvas_frame, height=160)
        scroll = ttk.Scrollbar(canvas_frame, orient="vertical",
                               command=self.canvas.yview)
        self.check_frame = ttk.Frame(self.canvas)
        self.check_frame.bind(
            "<Configure>",
            lambda e: self.canvas.configure(scrollregion=self.canvas.bbox("all")))
        self.canvas.create_window((0, 0), window=self.check_frame, anchor="nw")
        self.canvas.configure(yscrollcommand=scroll.set)
        self.canvas.pack(side="left", fill="both", expand=True)
        scroll.pack(side="right", fill="y")

        opt = ttk.LabelFrame(self.root, text="4. Options")
        opt.pack(fill="x", **pad)
        ttk.Radiobutton(opt, text="Start from scratch (Stage 1 + 2)",
                        variable=self.stage_var, value="both").pack(
            side="left", padx=6, pady=6)
        ttk.Radiobutton(opt, text="Skip to Stage 2",
                        variable=self.stage_var, value="stage2").pack(
            side="left", padx=6)
        ttk.Checkbutton(opt, text="Resume", variable=self.resume_var).pack(
            side="left", padx=12)
        ttk.Checkbutton(opt, text="Cleanup folders when all dubbed",
                        variable=self.cleanup_var).pack(side="left", padx=6)

        run = ttk.Frame(self.root)
        run.pack(fill="x", **pad)
        self.run_btn = ttk.Button(run, text="\u25b6 Run", command=self._run)
        self.run_btn.pack(side="left", padx=6)
        ttk.Button(run, text="Stop safely", command=_trigger_interrupt).pack(
            side="left", padx=6)

        logf = ttk.LabelFrame(self.root, text="Log")
        logf.pack(fill="both", expand=True, **pad)
        self.log = scrolledtext.ScrolledText(logf, height=12, state="disabled",
                                             wrap="word")
        self.log.pack(fill="both", expand=True, padx=4, pady=4)

    # ---------- actions ----------
    def _browse(self):
        path = filedialog.askopenfilename(
            title="Select the video/audio file to dub",
            filetypes=[
                ("Media files",
                 "*.mp4 *.mov *.avi *.mkv *.webm *.mp3 *.wav *.m4a *.aac *.flac *.ogg"),
                ("All files", "*.*"),
            ],
        )
        if path:
            self.input_file.set(path)

    def _cut_chunks(self):
        f = self.input_file.get().strip()
        if not f:
            messagebox.showwarning("No file", "Pick a media file first.")
            return
        if not ffmpeg_available():
            messagebox.showerror("ffmpeg missing",
                                 "ffmpeg was not found on PATH.")
            return
        seg = max(1, min(MAX_SEGMENT_SECONDS, int(self.chunk_length.get())))

        def work():
            try:
                chunks = cut_into_chunks(f, segment_seconds=seg)
                self.root.after(0, lambda: self._refresh_chunk_list(chunks))
            except Exception as e:
                print(f"Cut failed: {e}")

        threading.Thread(target=work, daemon=True).start()

    def _refresh_chunk_list(self, chunks):
        for w in self.check_frame.winfo_children():
            w.destroy()
        self.chunk_vars.clear()
        self.chunk_paths.clear()

        cols = 6
        for i, p in enumerate(chunks):
            idx = int(p.stem)
            var = tk.BooleanVar(value=True)
            self.chunk_vars[idx] = var
            self.chunk_paths[idx] = p
            cb = ttk.Checkbutton(self.check_frame, text=str(idx), variable=var,
                                 command=self._update_count)
            cb.grid(row=i // cols, column=i % cols, sticky="w", padx=6, pady=2)
        self._update_count()

    def _set_all(self, value):
        for var in self.chunk_vars.values():
            var.set(value)
        self._update_count()

    def _update_count(self):
        total = len(self.chunk_vars)
        sel = sum(1 for v in self.chunk_vars.values() if v.get())
        self.count_label.config(text=f"{sel}/{total} selected")

    def _selected_chunks(self):
        return [self.chunk_paths[idx]
                for idx in sorted(self.chunk_vars)
                if self.chunk_vars[idx].get()]

    def _run(self):
        if self.worker and self.worker.is_alive():
            messagebox.showinfo("Busy", "A run is already in progress.")
            return
        selected = self._selected_chunks()
        if not selected:
            messagebox.showwarning("No chunks", "Tick at least one chunk to dub.")
            return
        pairs = build_pairs(selected)
        stage2_only = self.stage_var.get() == "stage2"
        resume = self.resume_var.get()
        do_cleanup = self.cleanup_var.get()

        INTERRUPT.clear()
        job = ask_job_config(self.root)
        if job is None:
            print("Stage 0 cancelled - no languages selected.")
            self.run_btn.config(state="normal")
            return
        self.run_btn.config(state="disabled")
        print(f"\nMapped {len(pairs)} chunk(s) -> profiles "
              f"{pairs[0][0]} .. {pairs[-1][0]}")

        def work():
            old_stdout = sys.stdout
            sys.stdout = _StdoutRedirector(self.log_queue)
            try:
                run_pipeline(pairs, stage2_only=stage2_only, resume=resume,
                             batch_size=BATCH_SIZE, do_verify=True,
                             do_cleanup=do_cleanup, job=job)
            except Exception as e:
                print(f"Pipeline error: {e}\n{traceback.format_exc()}")
            finally:
                sys.stdout = old_stdout
                self.root.after(0, lambda: self.run_btn.config(state="normal"))

        self.worker = threading.Thread(target=work, daemon=True)
        self.worker.start()

    def _drain_log(self):
        try:
            while True:
                s = self.log_queue.get_nowait()
                self.log.config(state="normal")
                self.log.insert("end", s)
                self.log.see("end")
                self.log.config(state="disabled")
        except queue.Empty:
            pass
        self.root.after(120, self._drain_log)


def launch_gui():
    if tk is None:
        print("tkinter is unavailable; use CLI mode instead (see --help).")
        return
    root = tk.Tk()
    MaestraApp(root)
    root.mainloop()


# ==========================================================================
# CLI entry (optional; GUI is the default)
# ==========================================================================
def main():
    ap = argparse.ArgumentParser(
        description="Maestra unified Chrome-free voiceover automation (v3, GUI)"
    )
    ap.add_argument("--cli", action="store_true",
                    help="run headless from the command line instead of the GUI")
    ap.add_argument("input", nargs="?", help="media file path (CLI mode)")
    ap.add_argument("--resume", action="store_true")
    ap.add_argument("--batch-size", type=int, default=BATCH_SIZE)
    ap.add_argument("--skip-cut", action="store_true",
                    help="reuse existing chunks/ instead of cutting again")
    ap.add_argument("--select-chunks", type=str, default=None,
                    help="comma-separated chunk numbers, e.g. 1,3,5,7 (CLI mode)")
    ap.add_argument("--chunk-length", type=int, default=DEFAULT_SEGMENT_SECONDS)
    ap.add_argument("--stage", choices=["both", "stage2"], default="both")
    ap.add_argument("--no-verify", action="store_true")
    ap.add_argument("--no-cleanup", action="store_true",
                    help="do not delete working folders even if all dubbed")
    ap.add_argument("--source", default=None, help="spoken language (in languages.json)")
    ap.add_argument("--target", default=None, help="target language for chosen source")
    ap.add_argument("--speaker", default=None, help="speaker for chosen target")
    args = ap.parse_args()

    if not args.cli:
        launch_gui()
        return

    if not ffmpeg_available():
        print("ERROR: ffmpeg not found on PATH. Install it and try again.")
        sys.exit(1)

    seg = max(1, min(MAX_SEGMENT_SECONDS, args.chunk_length))
    if args.skip_cut or args.stage == "stage2":
        all_chunks = list_existing_chunks()
        if not all_chunks:
            print("No existing chunks to reuse. Run without --skip-cut first.")
            sys.exit(1)
        print(f"Reusing {len(all_chunks)} existing chunk(s).")
    else:
        if not args.input:
            print("CLI mode needs an input file path.")
            sys.exit(1)
        all_chunks = cut_into_chunks(args.input, segment_seconds=seg)

    if args.select_chunks:
        wanted = {int(x) for x in args.select_chunks.split(",") if x.strip().isdigit()}
        selected = [p for p in all_chunks if int(p.stem) in wanted]
    else:
        selected = all_chunks

    if not selected:
        print("No chunks selected.")
        sys.exit(1)

    pairs = build_pairs(selected)
    print(f"Mapped {len(pairs)} chunk(s) -> profiles "
          f"{pairs[0][0]} .. {pairs[-1][0]}")
    run_pipeline(pairs, stage2_only=(args.stage == "stage2"), resume=args.resume,
                 batch_size=max(1, args.batch_size),
                 do_verify=not args.no_verify, do_cleanup=not args.no_cleanup, job=job)


if __name__ == "__main__":
    main()


```