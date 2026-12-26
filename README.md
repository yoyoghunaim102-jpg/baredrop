<div align="center">

<img src="assets/banner.jpg" alt="baredrop — P2P Encrypted File Transfer" width="100%" />

# baredrop

**Zero-ad, zero-server-storage peer-to-peer file & text transfer directly in your browser.**

[![License: MIT](https://img.shields.io/badge/License-MIT-white.svg?style=flat-square&labelColor=0a0a0c&color=26262a)](LICENSE)
[![Encryption: E2EE](https://img.shields.io/badge/E2EE-ECDH_P--256_+_AES--256--GCM-34d399?style=flat-square&labelColor=0a0a0c)](SECURITY.md)
[![Stack: Single HTML](https://img.shields.io/badge/Stack-Single_File_HTML-f5f5f7?style=flat-square&labelColor=0a0a0c&color=26262a)](#architecture)
[![Hosting: GitHub Pages](https://img.shields.io/badge/Deploy-GitHub_Pages-f5f5f7?style=flat-square&labelColor=0a0a0c&color=26262a)](#deploy-your-own-copy)

[Features](#features) · [Quick Start](#quick-start) · [Architecture](#architecture) · [Security](#security) · [Install as App](#install-on-iphone--android) · [Contributing](CONTRIBUTING.md)

</div>

---

baredrop is a lightweight, single-file WebRTC file and text transfer app designed for fast, private sharing between iPhone, Android, macOS, Windows, and Linux. Open it on two devices, pair with a 4-character code or QR scan, and send full-resolution photos, 4K videos, files, or notes straight device-to-device with no cloud upload and no account required.

<p align="center">
  <img src="assets/preview.jpg" alt="baredrop across laptop and smartphone" width="100%" />
</p>

## Features

- **Direct P2P transfers (zero compression):** Streams files over WebRTC DataChannels with configurable chunk sizes (`16 KB`, `64 KB` default, `128 KB`) and backpressure flow control (`1 MB` high / `256 KB` low) so large 4K videos stay stable on mobile browsers.
- **Double-layer end-to-end encryption:** Every pairing generates ephemeral `ECDH P-256` keys in RAM and derives a session-only `AES-256-GCM` key. Every message, filename, control packet, and binary chunk uses a unique random 96-bit IV and monotonic sequence counter.
- **Anti-MITM safety code:** Compare the green `XXXX · XXXX` Short Authentication String (SAS) badge on both devices to verify your encrypted session.
- **Effortless pairing:** Use the 4-character code, show a QR code, scan directly with the built-in camera QR scanner, or share a `?connect=CODE` pairing link.
- **Built for daily workflows:**
  - Optional on-device **HEIC → JPG** conversion via `heic2any`
  - **Ctrl+V** screenshot and clipboard image paste-to-send
  - **Save All ZIP** batch download for multiple received files via `JSZip`
  - **In-app media lightbox** for instant photo and video previews
  - **Native Share Sheet bridge** to hand received files straight to AirDrop or Quick Share
  - **Chunk resume** if a connection drops mid-transfer
  - **Wake Lock toggle** to keep phone screens awake during large transfers
  - **Hold-to-confirm Clear** (`650 ms`), optional completion chime, and desktop notifications
- **Single-file architecture:** Everything lives in `index.html` with a dot-matrix dark hardware OS aesthetic (`Doto`, `Inter`, and `JetBrains Mono`).

## Quick Start

1. Open the hosted baredrop URL on **Device A** and **Device B**.
2. Wait for the status dot to turn green (**Ready to pair**).
3. On **Device B**, either:
   - Enter Device A's 4-character code and tap **Pair**, or
   - Tap **Scan** to scan Device A's QR code with the camera, or
   - Open the copied pairing link directly.
4. Confirm the green **E2EE · XXXX · XXXX** safety code matches on both screens.
5. Drop files, tap to browse, paste a screenshot (`Ctrl+V`), or switch to **Text & Link** to send encrypted notes.

## Deploy Your Own Copy

Because baredrop is a single static HTML file, you can host it free on GitHub Pages with no build step and no server:

### Option 1: GitHub Actions (Included)
1. Push this repository to GitHub (keeping `index.html` in the root).
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to **GitHub Actions**.
4. Every push to `main` automatically deploys via `.github/workflows/pages.yml`.

### Option 2: Branch Deployment
1. Go to **Settings → Pages**.
2. Select **Deploy from a branch** → branch `main` → folder `/ (root)`.
3. Click **Save**.

## Install on iPhone & Android

baredrop dynamically generates PNG touch icons and a web app manifest so it installs like a native app:

- **iPhone (Safari):** Open your GitHub Pages URL → tap **Share** → **Add to Home Screen**.
- **Android (Chrome):** Open your GitHub Pages URL → tap the **⋮** menu → **Install app** or **Add to Home screen**.

> **Tip for large videos on iOS:** Keep baredrop open on screen while sending 4K videos and enable **Wake Lock** in the Transfers header.

## Architecture

<p align="center">
  <img src="assets/architecture.jpg" alt="baredrop PeerJS signaling and direct WebRTC E2EE architecture" width="100%" />
</p>

By default, baredrop uses the free public PeerJS signaling broker (`0.peerjs.com:443`) with Google and Cloudflare STUN servers (`stun.l.google.com:19302` and `stun.cloudflare.com:3478`). You can swap in your own self-hosted PeerJS broker host and port anytime inside **Settings**.

### Tech Stack

| Component | Library / API | Purpose |
| :--- | :--- | :--- |
| Styling & Icons | Tailwind CSS `3.4.17`, Lucide `0.460.0` | Dark dot-matrix UI and monochrome icons |
| P2P Transport | PeerJS `1.5.4` + WebRTC DataChannel | Peer discovery and direct binary streaming |
| Encryption | Web Crypto API (`ECDH P-256`, `AES-256-GCM`) | Ephemeral key exchange, encryption, and SAS |
| QR Pairing | QRCode.js `1.0.0`, jsQR `1.4.0` | QR generation and camera scanning |
| Media & Archives | heic2any `0.0.4`, JSZip `3.10.1` | On-device HEIC conversion and batch ZIP downloads |
| Fonts | `Doto`, `Inter`, `JetBrains Mono` | Dot-matrix display, UI sans, and technical monospace |

## Security

Read the full breakdown in [SECURITY.md](SECURITY.md). At a glance:

- **No plaintext application frames** are accepted after the initial `e2ee-hello` key exchange.
- **Auto-accept is overridden** for executable and script extensions (`.exe`, `.apk`, `.sh`, `.ps1`, `.bat`, `.js`, `.dmg`, and more).
- **Filename sanitization** strips path traversal, null bytes, and control characters (capped at 180 characters).
- **Abuse guards** enforce a `4 GB` single-file cap, `256 KB` text cap, `50` pending offers cap, and `60` control packets/second rate limit.
- **Browser hardening** via strict `Content-Security-Policy` and `no-referrer` headers so pairing codes do not leak in URL referrers.

> **Honest limitation:** The signaling broker temporarily sees your IP address and 4-character pairing ID to introduce the two devices—never your files, filenames, text, or encryption keys.

## Repository Structure

```text
baredrop/
├── index.html                  # Complete single-file application
├── assets/
│   ├── banner.jpg              # README hero banner
│   ├── preview.jpg             # Laptop & smartphone showcase mockup
│   ├── architecture.jpg        # Signaling & E2EE data-flow diagram
│   └── logo.svg                # Geometric open-core drop icon
├── .github/
│   ├── workflows/
│   │   └── pages.yml           # Auto-deploy to GitHub Pages
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.yml
│   │   └── feature_request.yml
│   └── PULL_REQUEST_TEMPLATE.md
├── README.md
├── SECURITY.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── CHANGELOG.md
├── LICENSE
└── .gitignore
```

## Contributing

Contributions, bug reports, and UI polish ideas are welcome. Please review [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

Released under the [MIT License](LICENSE).
