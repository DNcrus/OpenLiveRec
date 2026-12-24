<div align="center">

# OpenLiveRec-rs

**Ultra-lightweight Rust + Tauri v2 live stream monitor & recorder for Windows.**

[![Latest Release](https://img.shields.io/github/v/release/DNcrus/OpenLiveRec?style=flat-square&color=6366f1&label=Release)](https://github.com/DNcrus/OpenLiveRec/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/DNcrus/OpenLiveRec/total?style=flat-square&color=10b981&label=Downloads)](https://github.com/DNcrus/OpenLiveRec/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078d4?style=flat-square)](https://github.com/DNcrus/OpenLiveRec/releases/latest)
[![Stack](https://img.shields.io/badge/Core-Rust%20%2B%20Tauri%20v2-f97316?style=flat-square)](#architecture)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-ef4444?style=flat-square)](LICENSE)

[**Download Latest `.exe`**](https://github.com/DNcrus/OpenLiveRec/releases/latest/download/OpenLiveRec-rs.exe) ·
[**Features**](#key-features) ·
[**Supported Platforms**](#supported-platforms) ·
[**Quick Start**](#quick-start) ·
[**Diagnostics & Error Codes**](#diagnostics--silent-miss-protection)

</div>

---

## Overview

**OpenLiveRec-rs** is a native Windows desktop application built with **Rust** and **Tauri v2** for unattended 24/7 monitoring and recording of live streams across 13+ platforms. It replaces heavy Electron wrappers with a ~30 MB RAM native kernel, Windows Job Object process isolation, hardware-accelerated encoding, and sticky failure alerts so you never silently miss a live broadcast.

---

## Key Features

| Capability | Description |
| :--- | :--- |
| **Native Rust Async Kernel** | Built on `tokio` + `reqwest` (`rustls`) with ~28-35 MB RAM footprint and zero Electron overhead. |
| **Zero-Orphan Process Guard** | Assigns every FFmpeg, yt-dlp, Streamlink, and Chromium worker to a Windows Job Object (`KILL_ON_JOB_CLOSE`). |
| **Game-Safe Background Pinning** | Pins background recording and polling processes to upper logical cores (E-cores / CCD1) with optional `BELOW_NORMAL` priority and Eco Mode. |
| **Persistent Tango Browser Pool** | Keeps a single headless Chromium daemon warm with 3-tab concurrency, automatic memory recycling, and a lock-free circuit breaker (`OLR-E202`). |
| **Silent-Miss Protection** | Sticky EWMA blindness detection (`OLR-M401`..`OLR-M405`) that latches alerts on cards until manually dismissed if cookies expire, APIs drift, or pulls stall. |
| **Lossless Fast-Copy Merging** | Automatically stitches short/reconnected same-day segments via FFmpeg `-c copy` with atomic file swap and zero re-encoding. |
| **Hardware Compute Profiles** | Switch instantly between **GPU** (`NVENC` / `QSV` / `AMF` / `MF`), **Laptop** (cool `Intel QSV` / `x264-Lite`), and **CPU** (`x264`). |
| **1-Click Bootstrap & Auto-Update** | Single portable `.exe` that auto-downloads FFmpeg, yt-dlp, Node.js LTS, and `playwright-core` on fresh PCs and updates itself in one click. |
| **10 Dark UI Themes & Bilingual** | Full layout switching across 10 zero-overhead dark themes (Arc, Sequoia, Linear, Raycast, Vercel, Notion, Vision, Studio, Paper) with instant English / Arabic (RTL) toggle. |

---

## Supported Platforms

| Platform | Primary Engine | Auth / Cookies | Notes |
| :--- | :--- | :--- | :--- |
| **Tango Live** | Persistent Browser Pool + WebRTC | Optional (`tango.txt`) | Resolves `/stream/` and `@handle` links to permanent `/profile/` URLs; login cookies prevent 20-min guest drops. |
| **Kick** | Native Rust API + Streamlink | None | Fast `<400ms` native polling with Streamlink fallback. |
| **Twitch** | Streamlink / yt-dlp | Optional | Low-overhead HLS stream copy. |
| **YouTube Live** | yt-dlp (Dual A/V) | Optional | Muxes separate video + audio streams into MP4/MKV. |
| **TikTok Live** | yt-dlp | Recommended | Paced API gate to avoid rate limits. |
| **Instagram Live** | Native Rust API | **Required** | Uses built-in Auto Grab (`sessionid` + `csrftoken`) and caches user IDs. |
| **Chaturbate** | Native Rust API | None | Built-in API pacing + `429` cooldown protection. |
| **Stripchat** | Native Rust API + yt-dlp | None | Automatic WAF cooldown fallback to yt-dlp. |
| **xHamsterLive** | Native Rust API + yt-dlp | None | Stripchat-family native extractor with fallback. |
| **CamSoda** | Native Rust API | None | Direct low-latency HLS extraction. |
| **Fansly** | Native Rust API | Recommended | Captures session cookies + `localStorage` auth token (`fansly_token.txt`). |
| **Bilibili Live** | Native Rust API | Optional | Highest-bitrate HLS (`qn=10000`) extraction. |
| **Direct Streams** | FFmpeg Direct | None | Supports any `.m3u8`, `.flv`, or `rtmp://` URL. |

---

## Quick Start

1. **Download** [`OpenLiveRec-rs.exe`](https://github.com/DNcrus/OpenLiveRec/releases/latest/download/OpenLiveRec-rs.exe) and place it in its own folder (for example `C:\OpenLiveRec-rs\`).
2. **Launch & Auto-Setup** - On first run, open **Settings -> Check / Install Engines** to automatically fetch portable FFmpeg, FFprobe, yt-dlp, Node.js LTS, and `playwright-core`. *(Requires Edge, Chrome, or Brave installed for Tango Live and Cookie Auto Grab.)*
3. **Add Channels** - Click **Add Channel**, paste any supported creator URL, run **SnapTest** to verify detection, and click **Save Channel**.

### Compute Modes

| Mode | Encoder Target | Best For |
| :--- | :--- | :--- |
| **GPU (`gpu`)** | `h264_nvenc`, `h264_qsv`, `h264_amf`, `h264_mf` | Desktop PCs with dedicated GPUs (RTX / Radeon). |
| **Laptop (`laptop`)** | Low-heat `h264_qsv` (`-bf 0 -look_ahead 0`) or 2-thread `x264-Lite` | Thin laptops or secondary always-on recording machines. |
| **CPU (`cpu`)** | Multi-threaded `libx264` (`veryfast`) | Systems without hardware video encoders. |

---

## Diagnostics & Silent-Miss Protection

OpenLiveRec-rs tracks every task with a sticky **EWMA Blindness Guard** (`alpha = 0.45`, latch threshold `>= 0.70`) and standardized error codes for single-step troubleshooting:

| Code | Category | Meaning |
| :--- | :--- | :--- |
| `OLR-M401` | Missed Stream (Immediate) | Broadcaster is live, but media/stream URL returned empty or could not be extracted. |
| `OLR-M402` | Pull Integrity Failure | Stream opened, but recording yielded too few bytes or dropped abnormally. |
| `OLR-M403` | Monitoring Blind | Platform API schema drift or silent block (zero API payloads received). |
| `OLR-M404` | Auth / Rate-Limit Blind | Missing/expired cookies (`401`/`403`) or repeated rate limiting (`429`). |
| `OLR-M405` | Stalled Pull | Active recording stuck at `0 B/s` past the stall grace threshold. |
| `OLR-E101` | Storage I/O | Atomic config or task persistence failure. |
| `OLR-E201` / `E202` | Tango Pool | Persistent browser tab timeout or circuit-breaker daemon recycle. |
| `OLR-E301` | Snap Failure | Network or extractor failure during status check. |
| `OLR-E401` | Recorder Failure | FFmpeg or Tango capture process exited abnormally. |
| `OLR-E501` | Preflight Check | Destination folder not writable or free disk space below safety limit. |

Use **Logs -> Self-Test** to verify Job Objects, disk write permissions, binaries, and the Tango Pool live ping, or **Settings -> Export Full Log** to generate a single diagnostic bundle.

---

## Architecture

| Module | Responsibility |
| :--- | :--- |
| `src-tauri/src/kernel.rs` | Async task supervision loop, smart polling, concurrency queue, disk backfill, sticky alert latches. |
| `src-tauri/src/native_extractors.rs` | Zero-process Rust HTTP extractors (`reqwest` + `rustls`) with connection pooling and API pacing gates. |
| `src-tauri/src/tango_pool.rs` | Persistent Chromium daemon manager (`snap-daemon`), 3-tab semaphore, and circuit breaker. |
| `src-tauri/src/recorder.rs` | FFmpeg & Tango WebRTC recording pipelines, EWMA speed smoothing, stall & size-split watchdogs. |
| `src-tauri/src/merge.rs` | Same-day lossless `-c copy` segment concatenation with atomic backup/swap. |
| `src-tauri/src/math_engine.rs` | EWMA throughput smoother, SplitMix64 decorrelated backoff, logarithmic idle ramp, and `SilentMissGuard`. |
| `src-tauri/src/job_object.rs` | Win32 Job Object isolation and background CPU core affinity pinning. |
| `src-tauri/src/bootstrap.rs` / `updater.rs` | Portable dependency auto-installer and PE-verified self-updater. |

### Portable Runtime Layout

<pre>
OpenLiveRec-rs/
|-- OpenLiveRec-rs.exe        # Single portable binary
|-- bin/                      # Auto-installed portable ffmpeg, ffprobe, yt-dlp, node
|-- data/
|   |-- config.json           # App, storage, engine, and per-site settings
|   |-- tasks.json            # Monitored channels & last-live timestamps
|   |-- alerts.json           # Persisted sticky alerts
|   `-- cookies/              # Local Netscape cookie files (never leaves your PC)
|-- logs/                     # Rotating latest.log, prev.log, and crash.log
`-- tools/tango_engine/       # Embedded Tango WebRTC engine & Cookie Grabber
</pre>

---

## Privacy & License

* **100% Local-First:** All cookies, credentials, recordings, and logs stay strictly on your machine. No telemetry, no analytics, and no external servers other than the streaming platforms you monitor and GitHub Releases when you check for updates.
* **All Rights Reserved (`Copyright (c) 2026 DNcrus`):** Free for personal, non-commercial use only. Selling, commercial use, rebranding, or redistributing without credit/permission is strictly prohibited. See [LICENSE](LICENSE).
