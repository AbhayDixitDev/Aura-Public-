# AURA — releases

**Your Android. Every AI. One Connection.**

AURA turns an Android phone into an MCP (Model Context Protocol) server. AI agents such as Claude, ChatGPT and Gemini can then see the screen, tap, type and swipe, open apps (YouTube, Canva, video editors…), read notifications, and work with files, contacts, the camera and settings. Every action is logged in the app, and sensitive actions need your approval on the phone. No root, no ADB, no PC needed.

## Download

| Version | File | Notes |
|---|---|---|
| 0.1.0 (preview) | [AURA-0.1.0.apk](releases/v0.1.0/AURA-0.1.0.apk) | Android 11+, arm64-v8a and x86_64 |

SHA-256: `6dabab888d884490e088dd7561c61a2e5342d12883f52fde5c868b9a221e1352`

> ⚠️ **Preview build.** It compiles and passes automated tests on a computer, but **has not yet been tested on a real phone**. It is signed with a debug key: fine for sideloading, but Android may warn when you install it.

## Install

1. Download the APK on your phone and open it. Allow "Install unknown apps" for your browser or file manager if asked.
2. Open AURA → **Setup → Permission manager** → enable **Accessibility**.
   If the switch is greyed out ("Restricted setting"): open **App info → ⋮ (top right) → Allow restricted settings**, then try again.
3. Grant the other permissions you need (notifications, contacts, camera…).
4. On **Home**, tap **Start**.
5. **Agents → Add agent**: choose what the AI may do, then copy its URL and key into your AI app. **Test connection** checks that it works.
6. To reach the phone from anywhere: **Setup → Tunnel configuration** → paste a free ngrok authtoken → **Remote connectivity → Start tunnel**. The tunnel runs inside the app on your phone's own internet. It stops when the phone is offline and reconnects automatically when it's back online.

## Safety

- Each AI agent has its own key and permissions (View / Control / Sensitive), and you can revoke or rotate it any time.
- Sensitive actions (contacts, SMS, camera, mic, files) ask you on the phone first.
- The **Activity** tab shows everything every agent did.
- AURA only uses normal Android permissions. It cannot unlock your phone or capture apps that block screenshots (banking, DRM video).

Please report problems as an issue, with your phone model and Android version.
