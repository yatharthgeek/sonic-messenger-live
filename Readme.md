# Sonic Messenger

A dark-themed, cross-platform messenger built in **Python**, **Web (WebRTC)**, and **Android (APK)** — designed by [@yatharthgeek](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fyatharthgeek).

Sonic Messenger lets you chat either **globally over the internet** (via encrypted peer-to-peer WebRTC in a browser or the Android APK) or **directly on a local Wi-Fi/hotspot** (via the original Python TCP socket protocol).

---

## Features

### Online Room (Web App & Android APK)
- **Browser + APK compatible:** Friends on Android APK, iOS, or desktop browsers join the exact same room using a short room code (`SONIC-XXXX`) or shareable `?room=` invite link.
- **No backend server to manage:** Powered by WebRTC (PeerJS) with DTLS encryption in transit and Google STUN servers for direct peer-to-peer connections worldwide.
- **Image sharing:** Send photos directly inside chat bubbles with automatic client-side resizing/compression (max `1024px` JPEG), tap-to-zoom full-screen preview, and one-tap download.
- **Live background notifications (APK):** High-priority Android heads-up alerts with sender name, message preview (including `"Sent a photo"`), sound/vibration, and a saved **Alerts / Muted** toggle.
- **Dark theme:** Obsidian `#0D1117` UI with cyan accents, color-coded sender names, and timestamps.

### Classic LAN Mode (Android APK & Python CLI)
- **Background TCP server on Android:** Runs the `server.py` protocol on port `55555` inside an Android **Foreground Service** (with an ongoing notification and **Stop Server** action) while letting the host phone chat via `127.0.0.1`.
- **100% Python compatible:** Works directly with the original `server.py` and `client.py` scripts on the same Wi-Fi or personal hotspot.

---

## Quick Start

### 1. Host the Web App on GitHub Pages (Free)
1. Upload `index.html` to the root of this repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch** → `main` / `/ (root)` → **Save**.
4. Open your live site at `https://yatharthgeek.github.io/sonic-messenger/`.

### 2. Use the Android APK (`v2.2`)
1. Download and extract `sonic-messenger.apk` from the release archive.
2. Install it on your Android phone (Android 5.0+, `minSdk 21` / `targetSdk 34`; enable **Install unknown apps** if prompted).
3. Choose your mode:
   - **Open Online Chat (WebRTC):** Tap **Create Room & Start Chat** to host a global room and share the code/invite link, or enter a code to join.
   - **Host Server & Join Chat (LAN TCP):** Starts the TCP server on port `55555` in the background and joins your own room locally.
   - **Connect & Chat (LAN TCP):** Enter the host phone's or PC's local IP address and port `55555`.

### 3. Run the Original Python CLI (LAN TCP)
Start the server:
```bash
python3 server.py
# Enter host IP (e.g., 0.0.0.0 or your local Wi-Fi IP)
```

Connect from another terminal or device:
```bash
python3 client.py
# Choose your username
# Enter the server IP address
```

---

## Mode Comparison & Security

| Mode | Scope | Encryption | Image Sharing | Background Alerts | Python CLI Compatible |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Online Room (WebRTC)** | Worldwide (Internet) | DTLS (encrypted in transit) | Yes | Yes (while app stays in background) | No |
| **Classic LAN (TCP `55555`)** | Same Wi-Fi / Hotspot | Plaintext (use VPN on untrusted networks) | No | Yes (APK while backgrounded) | Yes |

### Important Notes
- **WebRTC NAT traversal:** Most home Wi-Fi and mobile networks connect directly, though some strict corporate/college firewalls may block direct P2P traffic without a TURN server.
- **Notifications:** Background pop-up alerts work while the app remains open in the background or with the screen off. Swiping the app closed ends the connection (no remote push server/FCM is used).
- **Room privacy:** Online room codes (`SONIC-XXXX`) have 9,000 combinations, and direct P2P connections expose peer IP addresses inside the same room. Share codes only with people you trust.

---

## Repository Contents

```text
sonic-messenger/
├── index.html          # Single-file dark-themed WebRTC web app for GitHub Pages
├── server.py           # Original Python TCP chat server (port 55555)
├── client.py           # Original Python TCP chat client
├── LICENSE             # MIT License
└── README.md           # Documentation
```

---

## Author

Designed and built by **[@yatharthgeek](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fyatharthgeek)**.

## License

This project is licensed under the [MIT License](https://www.google.com/search?q=LICENSE).
