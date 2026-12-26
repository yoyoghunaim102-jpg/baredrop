# Contributing to baredrop

Thank you for your interest in improving baredrop! Contributions of bug fixes, accessibility upgrades, performance tweaks, and documentation improvements are welcome.

## Guiding Principles

- **Keep it single-file:** The core app lives inside `index.html` with zero build step so anyone can host it free on GitHub Pages in seconds.
- **Zero ads, zero tracking, zero server storage:** Do not introduce analytics, telemetry, ads, or persistent backend requirements.
- **Security first:** Any new wire message must flow through `secureSend()` / `decryptEnvelope()` after the `e2ee-hello` handshake. Never weaken the CSP or filename sanitizer.
- **Mobile parity:** Test changes on both desktop and mobile viewports (especially Safari on iOS and Chrome on Android).

## Running Locally

Because Web Crypto (`crypto.subtle`) and camera QR scanning require a secure context, serve the repository over `localhost`:

```bash
# Python 3
python3 -m http.server 8000

# Or Node.js
npx serve .
```

Then open `http://localhost:8000` in two browser windows (or an incognito window) to test pairing and transfers.

## Pull Request Checklist

- [ ] Tested pairing via 4-character code and/or QR code
- [ ] Tested both file and text transfers
- [ ] Verified the green E2EE SAS code appears and matches on both peers
- [ ] Checked layout on both narrow mobile (~390px) and desktop widths
- [ ] No console errors, new plaintext network calls, or unnecessary dependencies
- [ ] Updated `README.md` or `CHANGELOG.md` if behavior changed

## Reporting Bugs

Please open an issue using the **Bug Report** template with your browser, OS, PeerJS broker setting, and steps to reproduce.
