# Security Policy

baredrop is built to transfer files and text directly between your devices with zero server storage and zero account passwords. This document explains how encryption and active safety guards work, along with honest limitations.

## Cryptographic Architecture

1. **Key Exchange (`ECDH P-256`):**
   - Each peer connection generates a fresh, non-extractable ephemeral `ECDH P-256` key pair in browser RAM via the Web Crypto API.
   - Public keys are exchanged in the single `e2ee-hello` handshake frame.
2. **Session Encryption (`AES-256-GCM`):**
   - Both devices derive a session-only `AES-256-GCM` key (`256-bit`, non-extractable).
   - Once the handshake completes, **all** unencrypted application frames are rejected.
   - Every text message, filename, control message, and binary file chunk is encrypted with a unique random `96-bit` IV (`crypto.getRandomValues`) and a strictly increasing monotonic sequence counter (`seq`) to drop replayed or out-of-order packets.
3. **Short Authentication String (SAS):**
   - Both devices compute a deterministic `SHA-256` digest over the sorted public keys and display the first 8 hex characters as `XXXX · XXXX`.
   - Compare this code visually on both screens to verify no interceptor sits between your devices.

## Active Safety Walls

- **Dangerous file warning & auto-accept override:** Incoming files with executable or script extensions (`.exe`, `.msi`, `.bat`, `.cmd`, `.com`, `.scr`, `.pif`, `.ps1`, `.vbs`, `.vbe`, `.js`, `.jse`, `.wsf`, `.wsh`, `.hta`, `.jar`, `.apk`, `.aab`, `.dmg`, `.pkg`, `.app`, `.sh`, `.zsh`, `.bash`, `.command`, `.reg`, `.lnk`, `.dll`, `.sys`, `.iso`) automatically bypass Auto-accept and show an explicit security warning modal.
- **Filename sanitization:** Strips null bytes, ASCII control characters, leading dots, and path separators (`\`, `/`, `:`, `*`, `?`, `"`, `<`, `>`, `|`), capping filenames at `180` characters.
- **Resource & flood guards:**
  - Single-file safety cap: `4 GB`
  - Text message cap: `256 KB`
  - Maximum concurrent pending offers: `50`
  - Control-packet rate limit: `60` packets per `1000 ms` window
- **Browser hardening:**
  - Strict `Content-Security-Policy` (`object-src 'none'`, `frame-ancestors 'none'`, `base-uri 'self'`)
  - `meta name="referrer" content="no-referrer"` to prevent `?connect=CODE` query parameters from leaking in HTTP Referer headers

## Honest Limitations

- **Signaling metadata:** The default public PeerJS broker (`0.peerjs.com:443`) temporarily sees your IP address and short pairing code to introduce both peers. It never sees your files, filenames, messages, or encryption keys. You can point baredrop to your own PeerJS server in **Settings**.
- **HTTPS requirement:** The Web Crypto API (`crypto.subtle`) requires a secure context (`https://` or `localhost`).
- **Sender trust:** Encryption protects transit, not intent. Always verify the sender before opening unexpected files, and regenerate your pairing code after sessions on public Wi-Fi.

## Reporting a Vulnerability

If you discover a security issue in baredrop, please **do not** open a public issue with exploit details.

1. Use GitHub's **Security → Advisories → Report a vulnerability** tab (if enabled on the repository), or email **[security@example.com]**.
2. Include a clear description, reproduction steps, affected browser/OS, and potential impact.
3. Expect an acknowledgment within a few days and coordinated disclosure once a fix is ready.
