# Changelog

All notable changes to **baredrop** are documented in this file.

## [2.0.0] - 2026-12-26

### Added
- Double-layer end-to-end encryption using ephemeral `ECDH P-256` key exchange and session-only `AES-256-GCM` with per-message random 96-bit IVs and monotonic replay counters.
- Short Authentication String (`XXXX · XXXX`) badge for anti-MITM verification across paired devices.
- Active safety walls: dangerous file extension warning modal overriding auto-accept, filename sanitization, `4 GB` file cap, `256 KB` text cap, pending offer cap, and control-packet rate limiting.
- Built-in camera QR scanner (`jsQR`) alongside QR generation (`QRCode.js`) and `?connect=CODE` pairing links.
- Optional on-device HEIC → JPG conversion (`heic2any`).
- Global `Ctrl+V` screenshot and image paste-to-send.
- Batch **Save All ZIP** download (`JSZip`).
- In-app media lightbox preview for images and videos.
- Native Web Share API bridge for AirDrop and Quick Share.
- Chunk resume support when a connection drops mid-transfer.
- Screen Wake Lock toggle, hold-to-confirm Clear History (`650 ms`), completion chime, and desktop notifications.
- Dynamic PNG touch icons and web app manifest for iOS Safari and Android Chrome Home Screen installation.
- Dot-matrix hardware OS visual theme (`Doto`, `Inter`, `JetBrains Mono`).
