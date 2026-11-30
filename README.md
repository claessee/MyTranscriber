<p align="center">
  <img src="assets/icon.png" alt="MyTranscriber App Icon" width="112" height="112" />
</p>

<h1 align="center">MyTranscriber</h1>

<p align="center">
  <strong>Private, instant voice dictation &amp; automatic audio transcription for your Mac.</strong><br />
  100% on-device on Apple Silicon. No subscriptions. No cloud uploads. Free to download.
</p>

<p align="center">
  <a href="https://github.com/claessee/MyTranscriber/releases/latest/download/MyTranscriber-1.0.0-arm64.dmg"><strong>⬇ Download MyTranscriber 1.0.0 for macOS (Apple Silicon)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/claessee/MyTranscriber/releases">All Releases</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/claessee/MyTranscriber/issues">Report an Issue</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-26%2B%20(Apple%20Silicon)-111827?style=flat-square&logo=apple&logoColor=white" alt="macOS 26+ Apple Silicon" />
  <img src="https://img.shields.io/badge/Signed%20%26%20Notarized-Apple%20Developer%20ID-0f766e?style=flat-square" alt="Signed and Notarized by Apple" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20On--Device-0369a1?style=flat-square" alt="100% On-Device" />
  <img src="https://img.shields.io/badge/Price-Free-15803d?style=flat-square" alt="Free" />
</p>

---

## Speak anywhere. Drop any recording. Stay completely private.

**MyTranscriber** lives quietly in your macOS menu bar and gives you two effortless ways to turn speech into text—powered by Apple Silicon's Neural Engine and GPU:

### 1. Instant Global-Hotkey Dictation
- **Hold to talk:** Hold **Right Option (`⌥`)** in any app, speak, and release—your words are transcribed locally and pasted right where your cursor is.
- **Double-tap for hands-free:** Double-tap the hotkey to lock recording for longer thoughts; press again to finish, or `Esc` to cancel.
- **Custom shortcuts:** Pick from built-in presets (`Right ⌥`, `Left ⌥`, `Right ⌘`, `Fn`, `⌥Space`, `⌃⇧Space`) or record your own shortcut.
- **Clean floating HUD:** Subtle pill overlay with live waveform, timer, and one-click stop/cancel.
- **Smart clipboard restore:** Auto-pastes into your active app and restores whatever was previously on your clipboard.
- **Microphone picker & history:** Choose any connected mic and copy any of your last 30 dictations anytime.

### 2. Automatic Watched-Folder Transcription
- **Drop audio, get `.txt`:** Point MyTranscriber at a folder once. Drop in recordings and a plain-text `.txt` transcript appears right beside each file.
- **Never touches your originals:** Existing transcripts are never overwritten (`Meeting.txt` → `Meeting (2).txt`).
- **Handles real-world formats:** MP3, M4A, WAV, AAC, AIFF/AIF, FLAC, and the audio track of MP4/MOV.
- **Reliable & quiet:** Waits for files to finish copying, handles iCloud Drive downloads, tracks history across restarts, and optionally launches at login.

---

## Choose Your On-Device Speech Model

Download and switch between **6 local speech models** directly in **Settings → Models**—with configurable memory retention so your model stays warm for instant dictation or unloads automatically when idle:

| Model | Engine | Languages | Download Size | License |
| --- | --- | --- | --- | --- |
| **Parakeet Ultra** *(default)* | Neural Engine (Fast) | 25 European languages (auto) | ~632 MB | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **Parakeet TDT v3** | Neural Engine (Fast) | 25 European languages (auto) | ~632 MB | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **Parakeet Unified EN** | Neural Engine (Fast) | English only | ~614 MB | [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/) |
| **Qwen3-ASR 0.6B** | GPU (Balanced) | 30 languages + 22 Chinese dialects | ~944 MB | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Qwen3-ASR 1.7B** | GPU (Accurate) | 30 languages + 22 Chinese dialects | ~2.36 GB | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Apple Speech** | macOS System | Selected system locale | OS-managed | Apple macOS |

---

## Install in 30 Seconds

### Requirements
- **Apple Silicon Mac** (M1 / M2 / M3 / M4+)
- **macOS 26 or later** (including macOS 27)
- ~614 MB – 2.36 GB of free space for the speech model(s) you download

### Steps
1. **[Download `MyTranscriber-1.0.0-arm64.dmg`](https://github.com/claessee/MyTranscriber/releases/latest/download/MyTranscriber-1.0.0-arm64.dmg)** (signed with Apple Developer ID and notarized by Apple).
2. Open the `.dmg` and drag **MyTranscriber** into **Applications**.
3. Launch **MyTranscriber**—look for the microphone icon in your **menu bar** (top right, not the Dock).
4. Open **Settings…** to download your preferred model and grant:
   - **Microphone** access (for live dictation)
   - **Accessibility** access (for standalone modifier hotkeys like `Right ⌥` and auto-pasting into other apps)

---

## Privacy

- **Zero cloud transcription:** After you download a model, speech recognition runs **100% locally** on your Mac—even completely offline.
- **No accounts, no analytics, no telemetry:** Your voice and transcripts never leave your computer.
- **Network usage:** Used only when you choose to download a speech model from Hugging Face (`huggingface.co`). If your watched folder is in iCloud Drive, Apple's normal iCloud sync applies.
- **Local storage:** Processing history and up to 30 recent dictations are saved locally on your Mac at `~/Library/Application Support/MyTranscriber/`.

---

## Built on Open Technology

MyTranscriber is built on the work of these open-source projects and speech models:

- **[AnySpeechRecognizer](https://github.com/mattt/AnySpeechRecognizer)** by Matt (`mattt`) — Swift speech-recognition library and Core ML runtime (**Apache 2.0**).
- **[Parakeet Ultra](https://huggingface.co/moondream/parakeet-ultra)** by Moondream & **[Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3)** by NVIDIA — **CC BY 4.0**, Core ML conversions by Mattt ([parakeet-ultra-coreml](https://huggingface.co/mattt/parakeet-ultra-coreml), [parakeet-tdt-0.6b-v3-coreml](https://huggingface.co/mattt/parakeet-tdt-0.6b-v3-coreml)).
- **[Parakeet Unified EN 0.6B](https://huggingface.co/nvidia/parakeet-unified-en-0.6b)** by NVIDIA — Licensed by NVIDIA Corporation under the [NVIDIA Open Model License](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/), Core ML conversion by Mattt ([parakeet-unified-en-0.6b-coreml](https://huggingface.co/mattt/parakeet-unified-en-0.6b-coreml)).
- **[Qwen3-ASR 0.6B](https://huggingface.co/Qwen/Qwen3-ASR-0.6B) & [1.7B](https://huggingface.co/Qwen/Qwen3-ASR-1.7B)** by Alibaba / Qwen — **Apache 2.0**, Core ML conversions by Mattt ([qwen3-asr-0.6b-coreml](https://huggingface.co/mattt/qwen3-asr-0.6b-coreml), [qwen3-asr-1.7b-coreml](https://huggingface.co/mattt/qwen3-asr-1.7b-coreml)).
- **Transitive Swift packages:** [swift-huggingface](https://github.com/huggingface/swift-huggingface) (Apache 2.0), [EventSource](https://github.com/mattt/EventSource) (MIT), [swift-crypto](https://github.com/apple/swift-crypto) (Apache 2.0).

Full license texts and upstream notices are included in [NOTICE](NOTICE), [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), and [third-party-licenses/](third-party-licenses/), and are also bundled inside the app (**Settings → About**).

---

## License

MyTranscriber is free to download and use for personal or commercial use. Copyright © 2026 Claes (`claessee`). All rights reserved. See [LICENSE](LICENSE).

This repository hosts the public releases, documentation, and issue tracker for MyTranscriber; the application source code is maintained privately.
