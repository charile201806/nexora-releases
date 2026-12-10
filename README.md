# Nexora Desktop

[English](README.md) | [繁體中文](README.zh-TW.md)

**Nexora Desktop** (`v1.0.1`) is a lightweight, native **Windows 11 x64** productivity hub crafted with pure WPF (zero bloated third-party runtimes). Combining native Windows 11 Acrylic glass, 1px specular borders, 9 curated themes, and instant 5-language switching, Nexora unifies a **Dynamic Island Hub**, **Offline Real-Time Speech Translation**, **Local Ollama AI & Macro Pipelines**, an **Enhanced Clipboard & File Stash**, and **System Self-Healing Tools** into one ultra-low-memory desktop companion.

---

## Installation

> **Platform**: Windows 11 x64 (Build 22000 or later). Uses Windows 11's built-in `.NET Framework 4.8` — no extra runtime installation required.

Download from the [Latest GitHub Release](https://github.com/charile201806/nexora-releases/releases/latest) and choose either installation method:

### Option 1: Windows Installer (Recommended)
1. Download [**Nexora-Setup.exe**](https://github.com/charile201806/nexora-releases/releases/latest/download/Nexora-Setup.exe).
2. Double-click `Nexora-Setup.exe` to start the setup wizard (no administrator privileges required — installs cleanly into `%LOCALAPPDATA%\Programs\Nexora Desktop`).
   - *If Windows SmartScreen appears*: click **More info** → **Run anyway** (see [Windows SmartScreen Notice](#windows-smartscreen-notice) below).
3. Follow the prompts to create Start Menu / Desktop shortcuts and finish installation.
4. Launch **Nexora Desktop** — the 3-step Dynamic Island onboarding tour will guide you through hotkeys, AI engine selection, and privacy settings.

### Option 2: Portable Version (No Installation)
1. Go to [GitHub Releases](https://github.com/charile201806/nexora-releases/releases/latest) and download **`NexoraDesktop-v1.0.1.zip`**.
2. **Extract the entire ZIP** to a non-system folder (e.g., `D:\Tools\Nexora\` — avoid running directly inside the ZIP preview or under `C:\Program Files\`).
3. Keep `Nexora.exe` and `Nexora.exe.config` together in the same folder.
4. Double-click **`Nexora.exe`** to run immediately.

### Optional: Local AI (Ollama), Offline Speech & Browser Extension
To keep downloads lightweight (~830 KB), large AI and speech models are not bundled inside the app package and are stored separately in `%LOCALAPPDATA%\Nexora\Models\`:
- **Local Ollama AI**: Install [Ollama](https://ollama.com/) (`http://127.0.0.1:11434`), then open **Preferences → Environment Check & Models** (or **AI Studio**) in Nexora to check status or download a local model. Alternatively, enter your own Gemini or OpenAI API key in **AI Studio** (encrypted locally via Windows DPAPI).
- **Offline Real-Time Captions**: Open **Live Captions** (or **Environment Check Wizard**) and click **Install Fast ASR Engine** to automatically download SenseVoiceSmall / Sherpa-ONNX or Whisper components.
- **YouTube / Spotify Bilingual Sync (Chrome & Edge)**: Open **Live Captions → Open Extension Folder**, open `chrome://extensions` or `edge://extensions`, enable **Developer mode**, and click **Load unpacked** on that folder.

### Updating & Uninstalling
- **One-Click Auto-Update**: When a new version is released, the Dynamic Island shows an update badge. Click **Upgrade & Restart** to apply a lightweight (~830 KB) SHA-256 verified in-place update — all settings and downloaded models stay intact.
- **Manual Upgrade**: Quit Nexora from the system tray, then run the new `Nexora-Setup.exe` (or overwrite `Nexora.exe` & `Nexora.exe.config` for portable mode).
- **Uninstall**:
  - *Installer version*: Go to **Windows Settings → Apps → Installed apps → Nexora Desktop → Uninstall**.
  - *Portable version*: Quit Nexora from the system tray and delete the extracted folder. (Optionally delete `%LOCALAPPDATA%\Nexora\` to remove saved preferences and downloaded models.)

---

## Core Highlights

### 1. Windows 11 Dynamic Island Hub
- **Fluid Hover & Custom Collapse Timing**: Hover over the top pill to expand smoothly (auto-disabled during fullscreen games and Do-Not-Disturb mode), and customize collapse animation duration from `0–600 ms` (including `0 ms` instant collapse).
- **Quick Gestures & Media Controls**: Scroll on the collapsed Island to adjust master volume, middle-click to play/pause media, and enjoy live WASAPI audio waveforms with per-app volume mixing.
- **Top-Edge File Dropzone**: Drag images, documents, or files to the top edge for one-click Offline OCR & translation, lossless WebP conversion, multi-image PDF merging, or local AI summarization.
- **Built-in Productivity Suite**: Includes Always-on-Top Screen Pin (`Alt + Shift + P`), Magnifier Color Picker & Pixel Ruler, Quick Region Screen Recorder (GIF / MP4), Focus Pomodoro pill (auto-mutes distracting apps), Window Layout Snapshots, and cross-restart Session Persistence.

### 2. Offline Real-Time Speech Translation (`whisper.cpp` / SenseVoice)
- **Privacy-First Local Recognition**: Captures system playback audio or microphone input locally using `whisper.cpp` or Sherpa-ONNX (SenseVoiceSmall) — keeping your audio completely on-device.
- **Bilingual Live Captions & Export**: Displays real-time original + translated captions, exports full transcripts to `.md` / `.txt`, and summarizes sessions locally with Ollama.
- **Browser Streaming Sync**: Includes an unpacked Chrome/Edge extension to sync bilingual subtitles and timed lyrics from YouTube, YouTube Music, and Spotify directly to the Dynamic Island.

### 3. Local Ollama AI & Macro Pipelines
- **Local-First AI Workspace**: Integrates natively with [Ollama](https://ollama.com/) (plus optional OpenAI & Gemini API keys encrypted locally via Windows DPAPI), featuring streaming chat, multi-turn memory, Local RAG document Q&A, and automatic idle VRAM unloading (`VramGuard`).
- **One-Click AI Macro Pipelines**: Chain multi-step prompts (e.g., *Summarize & Save to Notes*, *Translate + Extract Key Terms*, *Debug Code + Output Fixed Version*, or custom pipelines) that automatically deliver results to Island Notes or your clipboard.

### 4. Enhanced Clipboard & File Stash
- **Searchable 30-Item Clipboard History**: Instant keyword filtering, category tabs (All / Text / Images / Colors / Files), plain-text paste, and ★ Pin to Top protection.
- **Automatic Secret Masking**: Detects sensitive API keys and credentials (`sk-`, `AIza`, `ghp_`, `AKIA`, etc.), masks them in history, and optionally auto-clears your clipboard after 60 seconds.
- **Island File Shelf & LAN Drop**: Stash text, screenshots, or files across app switches and restarts, or transfer files and AES-256 encrypted clipboard content across local Wi-Fi devices.

### 5. System Self-Healing Tools
- **Force Quit Unresponsive Apps**: Safely terminates hung foreground windows with a built-in core Windows process whitelist.
- **Unlock File Handles**: Uses Windows Restart Manager (`rstrtmgr.dll`) to identify and release processes locking files or folders.
- **Scheduled Shutdown / Sleep**: Displays a live countdown pill on the Dynamic Island that can be cancelled with a single click.
- **Environment Check & Anonymized Diagnostics**: Inspects local AI/ASR models and exports diagnostic reports with all API keys, usernames, and local paths automatically redacted.

---

## Default Keyboard Shortcuts & Language Switching

- **Switch Interface Language (No Restart)**: Go to **Preferences → Appearance & Language** to switch instantly between **Auto (System)**, **English**, **Traditional Chinese**, **Simplified Chinese**, **Japanese**, and **Korean**.
- **`Ctrl + Alt + N`**: Expand / collapse Dynamic Island.
- **`Ctrl + Alt + K`**: Open Global Command Palette (apps, files, workspaces, smart clipboard actions, self-healing commands).
- **`Ctrl + Alt + Space`**: Open Control Center.
- **`Alt + Shift + P`**: Pin any screen region always on top.
- **`Alt + S`**: Offline Region Screen OCR.
- **`Ctrl + Alt + Shift + F10`**: Pause / resume desktop overlays.

---

## System Requirements

| Requirement | Minimum / Recommended |
| :--- | :--- |
| **Operating System** | Windows 11 x64 (64-bit, Build 22000 or later) |
| **Runtime** | .NET Framework 4.8 (pre-installed on Windows 11 — no extra download required) |
| **Memory (RAM)** | 8 GB minimum (16 GB+ recommended if running local Ollama LLMs) |
| **Storage** | ~2 MB for the app binary; 2–10 GB recommended if downloading offline speech & AI models |
| **Optional Components** | [Ollama](https://ollama.com/) for local AI chat/translation; offline ASR models via built-in Environment Check Wizard |

---

## Windows SmartScreen Notice

Because Nexora Desktop is an independent free release without a commercial EV code-signing certificate, Windows Defender SmartScreen may display **"Windows protected your PC"** on first launch:

1. Verify the file's `SHA-256` hash against the checksum published on the GitHub Release page (in PowerShell: `Get-FileHash .\NexoraDesktop-v1.0.1.zip -Algorithm SHA256`).
2. Click **"More info"** in the SmartScreen prompt, then click **"Run anyway"** to launch Nexora Desktop.

---

## Issues & Feedback

Found a bug, translation issue, or have a feature request? Please open an issue on [GitHub Issues](https://github.com/charile201806/nexora-releases/issues) and include:

1. **Steps to reproduce** (and screenshots if UI-related).
2. **System details**: Windows 11 build number, multi-monitor setup, and DPI scaling.
3. **Anonymized Diagnostic Report**: Go to **Control Center → Preferences → Environment Check & Models → Export Diagnostics**. All API keys, usernames, and local paths are automatically masked before saving.
