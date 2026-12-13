# AURA — releases

**Your Android. Every AI. One Connection.**

AURA turns an Android phone into an MCP (Model Context Protocol) server. AI agents such as Claude, ChatGPT and Gemini can then see the screen, tap, type and swipe, open apps (YouTube, Canva, video editors…), read notifications, and work with files, contacts, the camera and settings. Every action is logged in the app, and sensitive actions need your approval on the phone. No root, no ADB, no PC needed.

## Download

| Version | File | Notes |
|---|---|---|
| **0.1.2 (latest)** | [AURA-0.1.2.apk](releases/v0.1.2/AURA-0.1.2.apk) | Faster and more reliable actions (verified taps and typing, on-phone action plans, smart waits), downloads, and a safety net for payment, banking and messaging apps. Installs over 0.1.0 / 0.1.1. |
| 0.1.1 | [AURA-0.1.1.apk](releases/v0.1.1/AURA-0.1.1.apk) | Zero setup: automatic server, agent and public link. |
| 0.1.0 (preview) | [AURA-0.1.0.apk](releases/v0.1.0/AURA-0.1.0.apk) | First preview |

SHA-256 (0.1.2): `c77a1577fe713d3836ba1156848c8fd324c67a60daab84f48948f2816ef6a96f`

> ⚠️ **Preview build.** It compiles and passes automated tests on a computer, but **has not yet been tested on a real phone**. It is signed with a debug key: fine for sideloading, but Android may warn when you install it.

## Install (3 steps)

1. Download the APK on your phone and open it. Allow "Install unknown apps" if asked.
2. Open AURA. **That's it for setup**: the MCP server starts, an agent "My AI" is created, and a public `https://` link appears on the Home screen under **Your AI connection link**. Tap **Copy link** and paste it into your AI app as a custom connector / MCP server URL.
3. Tap **Turn on screen control** and switch AURA on in Accessibility.
   If the switch is greyed out ("Restricted setting"): **App info → ⋮ (top right) → Allow restricted settings**, then try again.

The link runs on your phone's own internet. No account or token is needed. If the phone goes offline the link stops, and it comes back by itself when you're online again. AURA also restarts after a reboot. Keep the link private: it contains the agent's key.

## Safety

- Each AI agent has its own key and permissions (View / Control / Sensitive), and you can revoke or rotate it any time.
- Sensitive actions (contacts, SMS, camera, mic, files) ask you on the phone first.
- Payment, UPI, banking and trading apps: the AI cannot tap or type in them until you tap Allow on the phone. UPI payment links need approval too.
- Messaging, mail, social and phone apps: the AI can read and navigate, but pressing Send / Post / Call needs your approval every time. The AI cannot approve for you.
- The **Activity** tab shows everything every agent did.
- AURA only uses normal Android permissions. It cannot unlock your phone or capture apps that block screenshots (banking, DRM video).

Please report problems as an issue, with your phone model and Android version.
