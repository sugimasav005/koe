# koe

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Built%20with-Rust-orange.svg)](https://www.rust-lang.org/)
[![Linux](https://img.shields.io/badge/Platform-Linux-green.svg)](https://www.linux.org/)

[日本語](README.md) | **English** | [Koe homepage (Japanese)](https://shuhei0866.github.io/koe/)

**Open-source voice typing for Linux with LLM cleanup. Hold a key, speak, and clean text is typed into the app you are using. Built for Ubuntu with GNOME on Wayland.**

> 🎤 Hold the hotkey → speak → Whisper transcribes → an LLM cleans up the text → it is typed into your app

![Demo: speaking Japanese with katakana tech terms ("rasuto", "weirando") types "Rust" and "Wayland" correctly into Claude Code](assets/demo.gif)

Koe (声, "voice") is a voice dictation app for Linux in the style of Wispr Flow, Superwhisper and Aqua Voice. It transcribes speech with Whisper (whisper.cpp), then an LLM fixes recognition errors, adds punctuation and corrects technical terms before the text is typed. Both steps can run on your machine (whisper.cpp + Ollama), or the cleanup can use the Claude API or a ChatGPT plan. Koe is written in Rust, MIT-licensed, and used every day by its author.

- **Works on GNOME Wayland** — the global shortcut and text input use the standard desktop portals, with no ydotool, wtype or uinput setup. X11 is supported too.
- **LLM cleanup** — fixes misrecognized words, punctuation and technical terms using Claude, Ollama or ChatGPT.
- **Fully local option** — with whisper.cpp and Ollama running on the same machine (the default), neither audio nor text leaves it.
- **Japanese-first, other languages supported** — Japanese is the default, and Japanese or multi-line text is entered intact. Set the recognition language to any language Whisper supports.
- **Dictionary and memory** — a term dictionary corrects technical vocabulary. When Claude does the cleanup, Koe also learns from its corrections. The learned terms guide later recognition and are reused in cleanup with Claude or Ollama.

![Settings UI](assets/screenshots/settings.png)

## Your first sentence

This guide is for a fresh install on Ubuntu 26.04 with GNOME on Wayland (x86_64).

1. **Install Koe.** Download `koe_…_amd64.deb` from the [latest release](https://github.com/shuhei0866/koe/releases/latest) and follow the [.deb instructions](#deb-package-ubuntu-recommended).
2. **Set up recognition and text cleanup.** [Download the Whisper model](#download-whisper-model), then choose how to clean up the transcribed text.
   - **Claude API.** Set your Anthropic API key using the [API key instructions](#api-keys). Koe transcribes locally with Whisper, then sends the resulting text to Claude for cleanup.
   - **ChatGPT.** In `koe settings`, choose `Whisper Local` on the `Recognition` page and `ChatGPT` on the `AI` page. Select `Continue with ChatGPT` and authorize ChatGPT plan usage in your browser. Choose an available model and close Settings.
   - **Ollama.** [Install and start Ollama](https://docs.ollama.com/linux) and download a model (for example, `ollama pull qwen2.5:3b`). Open `koe settings`, select `Ollama` as the `AI Post-Processing Engine`, choose that model, and close the window. Both recognition and cleanup run locally.
3. **Start Koe.** Run `koe` in a terminal while the desktop is unlocked. Allow keyboard and clipboard access and register the dictation shortcut in the dialogs.
4. **Try dictating into a text editor.** Focus a blank document, hold the registered key (right Super by default), say 「ラストで音声入力を試しています」 (Japanese is the default recognition language), and release the key. If text appears in the document, the first test worked. The text editor test works with the GNOME Shell extension turned off.

### Share your trial result

[Share what worked or where you got stuck on GitHub](https://github.com/shuhei0866/koe/issues/new?title=Koe+trial+feedback&body=Ubuntu+version+%2F+target+app+%2F+what+worked+or+where+you+got+stuck). One line with your Ubuntu version and the app you tried, if applicable, is enough.

- `Ubuntu 26.04 / Text Editor / My first sentence appeared`
- `Ubuntu 26.04 / Text Editor / I heard the recording cue, but no text appeared`

You can report a result without logs or audio.

## Why koe?

Koe started when voice input tools with AI cleanup existed for macOS and Windows but not for Linux, where dictation meant raw speech-to-text. Some of those tools have since released Linux versions. Koe is the open-source one: it works on GNOME Wayland through the standard portals, can run entirely on your machine, and treats Japanese as a first-class language.

The story behind koe and how it works on GNOME Wayland are written up (in Japanese) on [Zenn](https://zenn.dev/sal9000/articles/koe-ubuntu-voice-input).

- **Built in Rust** — single binary, low latency, minimal resource usage
- **Window context on X11** — on X11, with Claude or Ollama, the active window title and app name are passed to the LLM so the output fits where you are typing. This is unavailable on Wayland.

## Feature Comparison

| Feature | **koe** | nerd-dictation | Google Docs Voice | No voice input |
|---|---|---|---|---|
| AI post-processing | Yes (Claude / Ollama / ChatGPT) | No | No | — |
| Context-aware formatting | X11 only (active window) | No | No | — |
| Fully local operation | Yes (whisper.cpp + Ollama) | Yes | No | — |
| Custom dictionary | Yes (declarative TOML + AI-aware) | Yes (Python scripting) | No | — |
| Hotkey modes | Push-to-talk + Toggle | Push-to-talk | Button | — |
| Direct typing to any app | Yes | Yes | Google Docs only | — |
| Language | Any (Whisper) | Any (Vosk) | Many | — |

## Features

- **Speech Recognition**: Switch between whisper.cpp (local) and OpenAI transcription API (cloud, `gpt-transcribe` by default)
- **AI Post-Processing**: Choose Claude API, Ollama (local LLM), or ChatGPT plan usage
- **Context Awareness (X11 only)**: With Claude or Ollama, active window info is sent to the AI for context-appropriate formatting. Unavailable on Wayland
- **Dictionary Management**: Domain-specific term dictionaries improve recognition accuracy
- **Silence Removal (VAD)**: Silero VAD drops silence before recognition, so silent recordings type nothing instead of hallucinated sentences
- **Live Transcript**: While recording, the overlay shows what has been recognized so far (local whisper.cpp only). Only the final text is typed
- **Hotkeys**: Push-to-talk and toggle modes with configurable key bindings
- **Direct Input**: Types directly into the active window, with clipboard fallback
- **Meeting Transcription (PipeWire)**: Detects active meeting streams, prompts via desktop notification, captures mic (`自分`) and system audio (`相手`) separately, and saves agent-ready Markdown (`koe meeting latest --path`) without keeping raw WAV files

## Meeting Transcription (Agent-Ready Markdown)

![Demo: Koe detects a meeting via PipeWire, prompts with a desktop notification, shows a clickable top-bar recording pill, and saves a Markdown transcript that Claude Code summarizes immediately](assets/meeting-demo.gif)

1. **Auto-detect with explicit opt-in**: When Chrome, Firefox, Zoom, Slack, Teams, or Discord uses the microphone continuously (8s default), Koe shows a desktop notification (`Start` / `Dismiss`) instead of recording silently.
2. **Dual-channel local transcription without WAV storage**: Captures microphone (`自分`) and PipeWire sink monitor (`相手`) separately via `pw-record`, slices utterances with Silero VAD, applies your dictionary, and discards raw audio immediately.
3. **Top-bar indicator & one-click stop**: The GNOME Shell extension shows a non-focusable red pill (`● 会議録音中 MM:SS`) in the top bar; click it (or run `koe meeting stop`) to finalize.
4. **Handoff to coding agents**: Saves YAML-frontmatter Markdown (`schema: koe.meeting.v1`) to `~/.local/share/koe/meetings/` (configurable to an Obsidian vault).

```bash
koe meeting start --title "Weekly Sync"
koe meeting status
koe meeting stop
koe meeting list
koe meeting latest --path   # Pass directly to Claude Code / Codex
```

## Processing Flow

```mermaid
flowchart TD
    A["User presses hotkey\n(rdev)"] --> B{Mode}
    B -->|Push-to-Talk: key down| C["Start recording\n(cpal)"]
    B -->|Toggle: first press| C

    C --> D["Accumulate mic input\nas f32 PCM buffer"]
    D --> E["Release / re-press hotkey"]
    E --> F["Stop recording\nget AudioData"]

    F --> G["Resample to 16kHz mono"]

    G --> VD{"VAD (Silero)\nany speech?"}
    VD -->|no| VD0["Stop: nothing is typed"]
    VD -->|yes| H{Speech Recognition Engine}
    H -->|whisper_local| I["whisper-rs\n(local whisper.cpp)"]
    H -->|openai_api| J["OpenAI transcription API\n(reqwest multipart)"]

    I --> K["Raw text"]
    J --> K

    K --> L["Dictionary term replacement\n(dictionary.rs)"]
    L --> M["Corrected text"]

    M --> N["Apply dictionary term corrections locally"]
    N --> Q{AI Engine}
    Q -->|claude or ollama| P["Build the prompt with context and the dictionary"]
    Q -->|chatgpt| A1["ChatGPT Responses API: corrected text + fixed formatting instructions"]
    P --> T["Choose formatted text or dictionary-corrected fallback"]
    A1 --> T
    T --> U["Paste into active window (xdotool / desktop portal)"]
    U --> W["Done → back to Idle"]
```

## State Machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Recording : Hotkey pressed
    Recording --> Processing : Hotkey released / re-pressed
    Processing --> Typing : Recognition + AI processing complete
    Typing --> Idle : Input complete
    Processing --> Idle : Error / empty result
    Recording --> Idle : Recording error
```

## Architecture

```
[Hotkey (rdev)] → [Audio Capture (cpal)] → [Speech Recognition] → [AI Post-Processing] → [Text Input (xdotool / portal)]
                                                    ↑                      ↑
                                            whisper-rs / OpenAI     Claude / Ollama / ChatGPT
                                                                          ↑
                                                              [Context Capture (x11rb)]
                                                              [Dictionary Manager]
```

## Modules

| File | Role |
|------|------|
| `src/main.rs` | Event loop, state management (Idle → Recording → Processing → Typing) |
| `src/config.rs` | TOML config file loading |
| `src/audio.rs` | Mic recording via cpal, 16kHz resampling, WAV encoding |
| `src/recognition/whisper_local.rs` | Local speech recognition via whisper-rs |
| `src/recognition/openai_api.rs` | Speech recognition via OpenAI transcription API (`gpt-transcribe`, `whisper-1`, ...) |
| `src/ai/claude.rs` | Text post-processing via Claude API |
| `src/ai/ollama.rs` | Text post-processing via Ollama |
| `src/context.rs` | Active window title/class capture via x11rb |
| `src/input.rs` | Text input via xdotool (X11) or the desktop portal (Wayland), with clipboard paste |
| `src/hotkey.rs` | Global hotkey via rdev (Push-to-Talk / Toggle) |
| `src/dictionary.rs` | TOML dictionary loading and term replacement |

## Setup

### .deb Package (Ubuntu, recommended)

Download the latest `koe_X.Y.Z-1_amd64.deb` from the [Releases page](https://github.com/shuhei0866/koe/releases) and install it with its dependencies:

```bash
sudo apt install ./koe_*_amd64.deb
```

The package installs the desktop identity, a systemd user unit, the dictionaries and the GNOME Shell extension. The config file is created at `~/.config/koe/config.toml` on the first start. After downloading the models, you can start Koe at login with `systemctl --user enable --now koe`. Then skip to [Download Whisper Model](#download-whisper-model).

### Pre-built Binary

Download the latest pre-built binary from the [Releases page](https://github.com/shuhei0866/koe/releases).
Extract and place the `koe` binary in your `$PATH` (e.g. `~/.local/bin/`). On Wayland, also install the included desktop identity before starting Koe. Run this in the directory where you extracted the archive:

```bash
desktop-file-install --dir="$HOME/.local/share/applications" \
  --set-key=Exec --set-value="$(command -v koe)" io.github.shuhei0866.koe.desktop
```

Then skip to [Download Whisper Model](#download-whisper-model).

### Build from Source

#### Dependencies

```bash
sudo apt install -y libasound2-dev libclang-dev libxkbcommon-dev \
  libx11-dev libxi-dev libxext-dev libxtst-dev libxfixes-dev cmake \
  libgtk-4-dev libadwaita-1-dev libvulkan-dev glslc
```

### GNOME Wayland (Ubuntu 26.04)

Koe uses the standard GlobalShortcuts and RemoteDesktop/Clipboard portals. Unlock the desktop before the first authorization. At startup, approve keyboard control and clipboard access, then the dictation shortcut, in the desktop dialogs. Koe requests no screen or pointer access and never reads existing clipboard contents. Permission is session-only; restarting Koe asks again. X11 continues to use its existing input backend.

When building from source, install the desktop identity first:

```bash
desktop-file-install --dir="$HOME/.local/share/applications" \
  --set-key=Exec --set-value="$(pwd)/target/release/koe" data/io.github.shuhei0866.koe.desktop
```

Keep the intended text field focused while dictating. Japanese and multiline text are pasted through the clipboard; the transcript replaces the clipboard contents. The paste shortcut follows the target app: Ctrl+Shift+V for terminals (Ptyxis, GNOME Terminal, Ghostty, kitty, and others) and Ctrl+V for everything else. Automatic switching needs the GNOME Shell extension below; without it, Koe uses Ctrl+V. A terminal Koe does not recognize also gets Ctrl+V and may not paste; pin `ctrl_shift_v` for it, or open an issue so it can be added. To always use one shortcut, set it in `config.toml`:

```toml
[input]
wayland_paste_shortcut = "auto"   # or "ctrl_v" / "ctrl_shift_v" to pin one
```

On Wayland, Koe itself cannot inspect the target window, so the extension detects terminals and reports only the focused app's WM_CLASS to Koe, never the window title. Active-window context for AI processing is unavailable on Wayland. Koe's own floating indicator window is disabled to preserve the target's focus; sound feedback and history remain available. Declining or revoking a portal permission stops voice input until an explicit Koe restart, without repeated prompts or an X11 fallback.

#### Recording overlay (GNOME Shell extension)

To see the recording state on screen under Wayland, install the bundled GNOME Shell extension (GNOME Shell 50). It listens to Koe's D-Bus state signals and draws the overlay inside the Shell, so it never takes focus from the window you are dictating into. The extension also detects whether the focused app is a terminal, so Koe can pick the right paste shortcut.

```bash
./gnome-extension/install.sh
```

Then log out and back in (GNOME on Wayland only loads new extensions at login). To remove it, run `gnome-extensions uninstall koe-overlay@shuhei0866.github.io`.

#### Troubleshooting (GNOME Wayland)

The desktop portal is two cooperating services: `xdg-desktop-portal` (the front end apps talk to) and `xdg-desktop-portal-gnome` (the GNOME back end that shows dialogs and delivers shortcut presses). Most problems come from the two getting out of sync.

| Symptom (`journalctl --user -u koe`) | What to do |
|---|---|
| `Wayland voice input disconnected: ... reconnecting` and a permission dialog appears unexpectedly | GNOME closed Koe's input session. Koe reconnects on its own; approve the dialog. |
| Log says `Wayland voice shortcut ready`, but pressing the key does nothing | Restart both portal services together, then Koe (see below). |
| `Invalid state` or `Portal request didn't succeed with no information` | The GNOME back end crashed or is stale. Restart both portal services, then Koe. |
| `Portal request was cancelled` / `gave up after ... reconnection attempts` | Koe stopped retrying to avoid repeated dialogs. Restart Koe. |

Restart both portal services together, then Koe, and approve the dialogs:

```bash
systemctl --user restart xdg-desktop-portal-gnome xdg-desktop-portal
systemctl --user restart koe   # if you run Koe as a systemd user unit
```

If you don't use a user unit, quit Koe and start it again with `koe`.

Never restart `xdg-desktop-portal` alone: the GNOME back end keeps sending shortcut presses to the old front end, so registration still succeeds but key presses never reach Koe.

To find where a key press stops, watch both ends while pressing the dictation key:

```bash
keyd monitor   # only if you remap keys with keyd: is the remapped key emitted?
dbus-monitor --session "type='signal',interface='org.freedesktop.portal.GlobalShortcuts'"   # does GNOME send Activated?
```

The binding GNOME stores for Koe is visible with `dconf dump /org/gnome/settings-daemon/global-shortcuts/`.

### Download Whisper Model

```bash
mkdir -p ~/.local/share/koe/models
wget -O ~/.local/share/koe/models/ggml-large-v3.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3.bin
```

### Download VAD Model (recommended)

Koe drops silence with Silero VAD before recognition. Without this, Whisper may type sentences that were never said (e.g. 「ご視聴ありがとうございました」) for silent recordings. If the model is missing, Koe logs a warning and transcribes whole recordings as before.

```bash
wget -O ~/.local/share/koe/models/ggml-silero-v5.1.2.bin \
  https://huggingface.co/ggml-org/whisper-vad/resolve/main/ggml-silero-v5.1.2.bin
```

### API Keys

The recommended way is the GNOME keyring, which works both from a terminal and from the systemd user unit. Each command prompts for the key:

```bash
secret-tool store --label "koe anthropic-api-key" service koe key anthropic-api-key
secret-tool store --label "koe openai-api-key" service koe key openai-api-key
```

Environment variables also work, but variables exported in a shell do not reach Koe started by the user unit. For the user unit, write them to `~/.config/koe/env` as `ANTHROPIC_API_KEY=...` lines (`chmod 600` recommended).

```bash
# If using Claude for AI post-processing
export ANTHROPIC_API_KEY="your-key-here"

# If using OpenAI transcription API for recognition
export OPENAI_API_KEY="your-key-here"
```

#### Build & Run

```bash
cargo build --release
./target/release/koe
```

## Configuration (config.toml)

```toml
[recognition]
engine = "whisper_local"  # "whisper_local" | "openai_api"

[recognition.whisper_local]
model_path = "~/.local/share/koe/models/ggml-large-v3.bin"
language = "ja"
# When the GPU is short on memory (e.g. a local LLM is loaded), Koe runs on the CPU.
# Lighter model to use then. Unset: model_path runs on the CPU (slow).
# cpu_model_path = "~/.local/share/koe/models/ggml-large-v3-turbo-q5_0.bin"

[recognition.openai_api]
api_key_env = "OPENAI_API_KEY"
language = "ja"
model = "gpt-transcribe"  # whisper-1 stops working on 2027-02-26

[ai]
engine = "claude"  # "claude" | "ollama" | "chatgpt" | "acp"

[ai.claude]
api_key_env = "ANTHROPIC_API_KEY"
model = "claude-sonnet-5-5"

[ai.ollama]
host = "http://localhost:11434"
model = "qwen2.5:14b"

[hotkey]
mode = "push_to_talk"  # "push_to_talk" | "toggle"
key = "Super_R"

[dictionaries]
paths = ["dictionaries/default.toml"]

# Optional. These are the defaults.
[vad]
enabled = true
model_path = "~/.local/share/koe/models/ggml-silero-v5.1.2.bin"
threshold = 0.5       # speech probability (0.0-1.0); raise it if noise is kept
min_speech_ms = 250   # shorter sounds are treated as noise
speech_pad_ms = 200   # kept around each speech segment

# Optional. These are the defaults.
[live]
enabled = true     # live transcript in the overlay (local recognition only)
interval_ms = 700  # pause between live transcriptions
```

The start cue sound can be picked up by the microphone. While `[feedback] sound_enabled` is on and the VAD model is loaded, sounds that end within 0.6 s of the start of a recording are ignored (without VAD, the cue is not filtered). The `VAD: kept` log line shows how much of each recording was kept as speech.

The live transcript re-transcribes the recording so far (the last 25 s at most) after each pause, and sends it as the `LiveTranscript` D-Bus signal. It is not used with `openai_api`, which bills every request. When the recording stops, Koe waits for a live pass in progress to finish, then transcribes the whole recording once more for the text that is typed.

### Custom Claude API base URL

To route requests through an internal API gateway or similar, set `base_url` under `[ai.claude]`. Koe appends `/v1/messages` and sends the key in the `x-api-key` header.

```toml
[ai.claude]
base_url = "https://llm-gateway.example.com"  # → https://llm-gateway.example.com/v1/messages
```

Only `https` is accepted, so the key is never sent in plain text (`http` is allowed for localhost only).

### Claude Code / Codex through ACP

With `engine = "acp"`, Koe formats text with Claude Code or Codex over the [Agent Client Protocol](https://agentclientprotocol.com/) (ACP). The agent uses its own sign-in, so no API key is needed. Install an ACP adapter and sign in to the agent once:

```bash
npm install -g @agentclientprotocol/claude-agent-acp  # Claude Code (sign in with `claude`)
npm install -g @agentclientprotocol/codex-acp         # Codex (sign in with `codex login`)
```

```toml
[ai]
engine = "acp"

[ai.acp]
command = "claude-agent-acp"  # or "codex-acp"
# args = []                   # arguments for the agent
# model = "claude-haiku-4-5"  # model for Claude Code (Codex takes it from args or its own settings)
# timeout_secs = 60           # limit for one request
# inherit_api_keys = false    # true passes ANTHROPIC_API_KEY and similar to the agent
```

In the settings window, choose `Claude Code / Codex (ACP)` under `AI` and enter the command under `Agent command`.

- Koe starts the agent at launch, keeps it running and opens the next session ahead of time. Every request uses a new session, so nothing carries over between dictations.
- The agent gets no tools: Koe offers no file or terminal methods, asks Claude Code for no built-in tools and none of its settings (hooks, plugins, CLAUDE.md), and refuses every permission request.
- Each request takes longer than a direct API call. If the agent is not running, not signed in or too slow, Koe types the dictionary-corrected transcript instead.
- Claude Code ranks `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` above the subscription and bills them instead, so Koe does not pass these two to the agent (`CLAUDE_CODE_OAUTH_TOKEN` is passed). To run on an API key, set `inherit_api_keys = true` under `[ai.acp]`. If `claude` is signed in through `/login` with a Console account key, that key is billed.
- Used through Koe, Codex reads neither `OPENAI_API_KEY` nor `CODEX_API_KEY` and runs on the login saved by `codex login`. Check it with `codex login status`.
- Learning tools are not available, so ACP does not learn new terms automatically. Memory consolidation still runs.

## Dictionary File

`dictionaries/default.toml`:

```toml
[terms]
"ラスト" = "Rust"
"クロード" = "Claude"
"ウブンツ" = "Ubuntu"

[context_hints]
domain = "software development"
notes = "Prefer English for programming language and tool names"
```

## FAQ

- **Does it work on Wayland with GNOME?** — Yes. Koe runs on Ubuntu 26.04 with GNOME on Wayland through the standard desktop portals.
- **Do I need ydotool or wtype?** — No, not on Wayland. You do not need to join the input group either.
- **Can it run fully offline?** — Yes. With whisper.cpp and Ollama running on the same machine (the default), neither audio nor text leaves it.
- **Can I dictate into a terminal or Claude Code?** — Yes. Koe picks the paste shortcut that fits the target app.
- **Does it work for languages other than Japanese?** — Yes. Set the recognition language to any language Whisper supports.

More answers are on the [FAQ page](https://shuhei0866.github.io/koe/en/faq/).

## Tech Stack

| Function | Crate |
|----------|-------|
| Audio recording | `cpal` |
| Local speech recognition | `whisper-rs` (whisper.cpp bindings) |
| Global hotkey | `rdev` |
| X11 window info | `x11rb` |
| HTTP client | `reqwest` (rustls) |
| Async runtime | `tokio` |
| Config file | `serde` + `toml` |
| Logging | `tracing` |

## Privacy

koe's behavior depends on your configuration. Here's what data goes where:

| Configuration | Data sent externally | Data stays local |
|---|---|---|
| **whisper-rs + ChatGPT** | Dictionary-corrected text and fixed formatting instructions (to OpenAI) | Audio, window context, dictionary files, and learned notes |
| **whisper-rs + Ollama** (fully local) | Nothing (when Ollama runs on the same machine, the default) | Audio, transcription, window context, all processing |
| **OpenAI transcription API + Ollama** | Audio and the list of learned terms (to OpenAI for STT) | Window context, post-processing |
| **whisper-rs + Claude API** | Transcribed text, your term dictionary and the learned memory (to Anthropic). On X11, the active window title and app name are sent too | Audio |
| **OpenAI API + Claude API** | Audio and the list of learned terms (to OpenAI). Transcribed text, your term dictionary, the learned memory and, on X11, window context (to Anthropic) | — |

ChatGPT credentials are stored per account and workspace in GNOME Keyring. Use `Disconnect` on the `AI` page to sign out. If you reach a usage limit, review your usage and select `Resume formatting` when ready. If formatting fails, Koe pastes the dictionary-corrected transcript. [ChatGPT usage settings](https://chatgpt.com/settings/usage)

**Note on the Ollama host:** The Ollama host is configurable. If you point it at another machine, the transcribed text, your term dictionary, the learned memory and, on X11, window context are sent to that machine.

**Note on context awareness:** When using cloud AI (Claude API) on X11, koe sends the active window title and application name along with the transcribed text. Window titles may contain sensitive information (file paths, URLs, email subjects). To stop sending window information, start Koe with `koe --no-context`. For maximum privacy, use the fully local setup (whisper-rs + Ollama).
