# AURA — releases

**Your Android. Every AI. One Connection.**

AURA turns an Android phone into an MCP (Model Context Protocol) server. AI agents such as Claude, ChatGPT and Gemini can then see the screen, tap, type and swipe, open apps (YouTube, Canva, video editors…), read notifications, and work with files, contacts, the camera and settings. Every action is logged in the app, and sensitive actions need your approval on the phone. No root, no ADB, no PC needed.

## Download

| Version | File | Notes |
|---|---|---|
| **0.6.1 (latest)** | [AURA-0.6.1.apk](releases/v0.6.1/AURA-0.6.1.apk) | Link stays up through the phone's frequent network notices |
| 0.6.0 | [AURA-0.6.0.apk](releases/v0.6.0/AURA-0.6.0.apk) | localhost.run link (fast, free, no account) next to loca.lt |
| 0.5.9 | [AURA-0.5.9.apk](releases/v0.5.9/AURA-0.5.9.apk) | Home screen shows why the link is not up yet |
| 0.5.8 | [AURA-0.5.8.apk](releases/v0.5.8/AURA-0.5.8.apk) | Clear link errors (relay down / VPN DNS) |
| 0.5.7 | [AURA-0.5.7.apk](releases/v0.5.7/AURA-0.5.7.apk) | ngrok removed; clear Tailscale steps |
| 0.5.6 | [AURA-0.5.6.apk](releases/v0.5.6/AURA-0.5.6.apk) | Games: open_and_run, real ready checks, cells by row/col, batch drags, better board finding, visible-only tap_text, safe scroll, skills with solution input |
| 0.5.5 | [AURA-0.5.5.apk](releases/v0.5.5/AURA-0.5.5.apk) | Approval pop-ups on/off switch; no 'allow for 10 minutes' |
| 0.5.4 | [AURA-0.5.4.apk](releases/v0.5.4/AURA-0.5.4.apk) | Claude connects again: back to the loca.lt link (Cloudflare quick links block Claude) |
| 0.5.3 | [AURA-0.5.3.apk](releases/v0.5.3/AURA-0.5.3.apk) | Apps connect again: phones that had a loca.lt link get that same link back |
| 0.5.2 | [AURA-0.5.2.apk](releases/v0.5.2/AURA-0.5.2.apk) | Faster games and web pages: links wait for their app and a ready text; short, fast waits in scripts; find() falls back to reading pixels; trace() picks tap or slide; one-stroke slides; no hang on a stuck gesture; slow calls reported |
| 0.5.0 | [AURA-0.5.0.apk](releases/v0.5.0/AURA-0.5.0.apk) | Much faster: run_script (read, decide and tap on the phone in one step), read_grid for boards, tap_sequence for quick taps, OCR fill-in for screen text, step timings; Cloudflare link for new installs, one-tap switch and same-Wi-Fi link; real app name instead of the Transsion panel |
| 0.4.13 | [AURA-0.4.13.apk](releases/v0.4.13/AURA-0.4.13.apk) | No black apps on the AI screen; asks you before taking over an app you have open; clearer approval prompts with the AI's reason |
| 0.4.12 | [AURA-0.4.12.apk](releases/v0.4.12/AURA-0.4.12.apk) | Link stays up through phone calls (reconnects after; data-during-calls switch) |
| 0.4.11 | [AURA-0.4.11.apk](releases/v0.4.11/AURA-0.4.11.apk) | list_media images fix; compose_image text width/right align, 200 layers, gallery photos |
| 0.4.10 | [AURA-0.4.10.apk](releases/v0.4.10/AURA-0.4.10.apk) | One touch = one action; real key and finger tools; upload/download links for big files; compose_image designer |
| 0.4.9 | [AURA-0.4.9.apk](releases/v0.4.9/AURA-0.4.9.apk) | AI-screen reliability (taps, typing, screenshots, no restarts); save_to_gallery + downloads folder; long calls stay connected |
| 0.4.8 | [AURA-0.4.8.apk](releases/v0.4.8/AURA-0.4.8.apk) | Background mode: keyboard no longer closes/blinks/sticks; apps the AI uses are silent |
| 0.4.7 | [AURA-0.4.7.apk](releases/v0.4.7/AURA-0.4.7.apk) | Your own tools show in aura_status, so every AI chat sees them |
| 0.4.6 | [AURA-0.4.6.apk](releases/v0.4.6/AURA-0.4.6.apk) | Make your own tools (Tools > My tools) from a skill, a link or steps; AIs see them at once |
| 0.4.5 | [AURA-0.4.5.apk](releases/v0.4.5/AURA-0.4.5.apk) | Write your own tool descriptions (Tools screen); AIs see them at once; tool search |
| 0.4.4 | [AURA-0.4.4.apk](releases/v0.4.4/AURA-0.4.4.apk) | Simpler Home and Settings. New tools: speak_text, make_voiceover, media_control, set_alarm, set_timer, flashlight, edit_image, make_post_image, qr_code. The AI waits while you use the phone (OWNER_ACTIVE), stops if the app changes (FOREGROUND_CHANGED), never acts in your AI chat app, re-checks text before Send; agent-screen screenshots no longer black; deep links report screen_changed. |
| 0.4.3 | [AURA-0.4.3.apk](releases/v0.4.3/AURA-0.4.3.apk) | 'Show AI on my screen' switch on the Booster card. Off (default): the AI works only on its hidden screen and nothing it does touches your screen; its typing no longer steals your keyboard; it never takes an app you are using. On: watch the AI on your screen. |
| 0.4.2 | [AURA-0.4.2.apk](releases/v0.4.2/AURA-0.4.2.apk) | get_screen_text: exact screen text without screenshots (scroll_pages reads whole pages). Skills: save_skill / run_skill / list_skills replay proven app plans, 14 built-in (YouTube, Instagram, Facebook, X, LinkedIn, Play Store, Maps, Spotify, web). New research tools web_search and wikipedia. |
| 0.4.1 | [AURA-0.4.1.apk](releases/v0.4.1/AURA-0.4.1.apk) | AURA Booster restarts without Wi-Fi through its own private debugging port (Wi-Fi is needed only once after a phone restart; switch on the Booster card). A stopped Booster restarts by itself within 20 s. After an update the public link keeps its usual address. |
| 0.4.0 | [AURA-0.4.0.apk](releases/v0.4.0/AURA-0.4.0.apk) | New tools: trending_topics, search_news, search_suggestions (Google/YouTube keywords for SEO and posts), fetch_url, on-phone video/audio editing (trim, mute, resize, caption, join, extract audio, thumbnail), phone_tune for a faster phone. AURA Booster keeps running after an update. |
| 0.3.13 | [AURA-0.3.13.apk](releases/v0.3.13/AURA-0.3.13.apk) | Screen control no longer drops in the middle of long tasks; drawn paths rest on the last point so games count the final cell; run_actions takes up to 1000 steps; all screenshots use one size. |
| 0.3.12 | [AURA-0.3.12.apk](releases/v0.3.12/AURA-0.3.12.apk) | The agent screen wakes itself when the phone locks (apps no longer freeze or show black); the link reconnects to the same address when you switch between Wi-Fi and mobile data. |
| 0.3.11 | [AURA-0.3.11.apk](releases/v0.3.11/AURA-0.3.11.apk) | The public link keeps the same address (if loca.lt hands out a temporary one, AURA switches back within minutes); screen control turns itself back on after Android stopped AURA; "Content Loading…" screens count as loading. |
| 0.3.10 | [AURA-0.3.10.apk](releases/v0.3.10/AURA-0.3.10.apk) | New "Let AURA run in the background" card: battery Unrestricted, and a button that opens your phone's Auto-start screen (Infinix/Tecno Phone Master, Xiaomi, Oppo, Vivo, Huawei). AURA Booster also keeps AURA from being put to sleep. |
| 0.3.9 | [AURA-0.3.9.apk](releases/v0.3.9/AURA-0.3.9.apk) | AURA Booster no longer stops after a few minutes when the phone blocks AURA in the background, and the one-time pairing no longer expires after 7 days. |
| 0.3.8 | [AURA-0.3.8.apk](releases/v0.3.8/AURA-0.3.8.apk) | AURA Booster starts again and keeps working after an update; "ready" checks and observe ignore the status bar; the public link keeps its address after restarts; tap_text picks the exact word; wait_for_text skips text fields; type_text never guesses a field. |
| 0.3.6 | [AURA-0.3.6.apk](releases/v0.3.6/AURA-0.3.6.apk) | AURA Booster: setup keeps running when you leave the screen, the helper registers more reliably, and the card shows the exact reason if it can't start. |
| 0.3.5 | [AURA-0.3.5.apk](releases/v0.3.5/AURA-0.3.5.apk) | Fixes AURA Booster "Stream closed". localtunnel is the default link again; the free Cloudflare quick link (no account) is one tap in Setup and falls back automatically if it can't connect. |
| 0.3.4 | [AURA-0.3.4.apk](releases/v0.3.4/AURA-0.3.4.apk) | Correct "app in front" detection; text reading splits neighbouring buttons; AI agents can no longer see or touch the AURA app itself (approvals, connection key); Cloudflare quick link option. |
| 0.3.3 | [AURA-0.3.3.apk](releases/v0.3.3/AURA-0.3.3.apk) | Safer text taps: tap_text / wait_for_text / read_screen stay inside the app in front and never touch the phone's Home/Back bar or status bar; they wait for a just-launched app to finish loading. AURA Booster restarts itself after updates (no Wi-Fi needed). Battery reminder on Home. |
| 0.3.2 | [AURA-0.3.2.apk](releases/v0.3.2/AURA-0.3.2.apk) | **Free Cloudflare quick link that stays the same** across restarts and reboots (no account, no card). Step-by-step in-app setup for ngrok. Older versions from 0.3.0 update automatically. |
| 0.3.1 | [AURA-0.3.1.apk](releases/v0.3.1/AURA-0.3.1.apk) | AURA Booster now connects on Wi-Fi networks that block discovery (fixes "Connecting to the phone…" getting stuck). Built-in Cloudflare quick link (free, no account). 0.3.0 updates to this automatically. |
| 0.3.0 | [AURA-0.3.0.apk](releases/v0.3.0/AURA-0.3.0.apk) | **Auto-updates** (no more manual installs after this one), no more "Restricted setting" block for screen control, and a big speed pass: the AI can read and tap text in apps like Canva (on-device text recognition, English + Hindi), waits smartly for exports, and drags timeline clips reliably. Installs over older versions. |
| 0.2.0 | [AURA-0.2.0.apk](releases/v0.2.0/AURA-0.2.0.apk) | **AURA Booster**: the AI gets its own screen, so you keep using your phone, and it keeps working while the phone is locked. One-time setup on Wi-Fi, no PC, no extra app. Installs over older versions. |
| 0.1.2 | [AURA-0.1.2.apk](releases/v0.1.2/AURA-0.1.2.apk) | Faster and more reliable actions (verified taps and typing, on-phone action plans, smart waits), downloads, and a safety net for payment, banking and messaging apps. Installs over 0.1.0 / 0.1.1. |
| 0.1.1 | [AURA-0.1.1.apk](releases/v0.1.1/AURA-0.1.1.apk) | Zero setup: automatic server, agent and public link. |
| 0.1.0 (preview) | [AURA-0.1.0.apk](releases/v0.1.0/AURA-0.1.0.apk) | First preview |

SHA-256 (0.6.1): `66cd93a0ab54a98a103f2d55801bf9818a53218d69f62d3c2c23b6b432815710`

From 0.3.0 on, AURA updates itself from this page (Settings → Updates). Updates must be signed with the same key, or AURA refuses them.

> ⚠️ **Preview build.** It compiles and passes automated tests on a computer, but **has not yet been tested on a real phone**. It is signed with a debug key: fine for sideloading, but Android may warn when you install it.

## Install (3 steps)

1. Download the APK on your phone and open it. Allow "Install unknown apps" if asked.
2. Open AURA. **That's it for setup**: the MCP server starts, an agent "My AI" is created, and a public `https://` link appears on the Home screen under **Your AI connection link**. Tap **Copy link** and paste it into your AI app as a custom connector / MCP server URL.
3. Tap **Turn on screen control** and switch AURA on in Accessibility.
   If the switch is greyed out ("Restricted setting"): **App info → ⋮ (top right) → Allow restricted settings**, then try again.

The link runs on your phone's own internet. No account or token is needed. If the phone goes offline the link stops, and it comes back by itself when you're online again. AURA also restarts after a reboot. Keep the link private: it contains the agent's key.

## AURA Booster (optional, recommended)

Home → **AURA Booster** → **Set up**, while the phone is on Wi-Fi. AURA turns on Developer options and Wireless debugging and pairs with the phone itself. Type your PIN if Android asks. If it can't finish, a notification asks you for the 6-digit pairing code.

After that:
- The AI opens apps on its own hidden screen, so your screen stays yours. Tap **Watch the AI** to see it live.
- The AI keeps working while your phone is locked.
- After a reboot, Booster restarts by itself on a Wi-Fi network you used before.
- To stop it: **Stop** on the same card.

## Safety

- Each AI agent has its own key and permissions (View / Control / Sensitive), and you can revoke or rotate it any time.
- Sensitive actions (contacts, SMS, camera, mic, files) ask you on the phone first.
- Payment, UPI, banking and trading apps: the AI cannot tap or type in them until you tap Allow on the phone. UPI payment links need approval too.
- Messaging, mail, social and phone apps: the AI can read and navigate, but pressing Send / Post / Call needs your approval every time. The AI cannot approve for you.
- The **Activity** tab shows everything every agent did.
- AURA only uses normal Android permissions. It cannot unlock your phone or capture apps that block screenshots (banking, DRM video).

Please report problems as an issue, with your phone model and Android version.
