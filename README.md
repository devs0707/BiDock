<p align="center">
  <img src="docs/logo.svg" width="96" height="96" alt="BiDock logo: a phone tucked into the corner of a Mac screen">
</p>

<h1 align="center">BiDock</h1>

<p align="center">
  <b>Your Android phone, docked to your Mac.</b><br>
  Notifications, clipboard, screen and files, directly over your Wi-Fi or a USB cable.<br>
  No cloud, no account, encrypted end to end. Free.
</p>

<p align="center">
  <img src="docs/screenshots/mac-home.png" width="860" alt="BiDock on the Mac: the connected phone, its status, quick actions, notifications, what's playing and a drop zone for files">
</p>

## Download

Version 0.1.0, free. These links download the app files directly from this repository's [Releases](../../releases/latest) page.

| For | File | Size |
|---|---|---|
| **Mac** (Apple silicon, macOS 12+) | [⬇ BiDock-0.1.0-mac-arm64.dmg](https://github.com/devs0707/BiDock/releases/download/v0.1.0/BiDock-0.1.0-mac-arm64.dmg) | 116 MB |
| **Mac** (same app, as a .zip) | [⬇ BiDock-0.1.0-mac-arm64.zip](https://github.com/devs0707/BiDock/releases/download/v0.1.0/BiDock-0.1.0-mac-arm64.zip) | 113 MB |
| **Android phone** (Android 8+) | [⬇ BiDock-0.1.0.apk](https://github.com/devs0707/BiDock/releases/download/v0.1.0/BiDock-0.1.0.apk) | 2.4 MB |

To check a download is genuine, compare its SHA-256 with [SHA256SUMS.txt](https://github.com/devs0707/BiDock/releases/download/v0.1.0/SHA256SUMS.txt) (on a Mac: `shasum -a 256 <file>`). Then follow the install steps below.

<p align="center">
  <a href="mailto:bidock.app@gmail.com">Send feedback</a>
</p>

## Contents

- [Download](#download)
- [What it does](#what-it-does)
- [Install on the Mac](#install-on-the-mac)
- [Install on the phone](#install-on-the-phone)
- [Pair the phone with the Mac](#pair-the-phone-with-the-mac)
- [Why the phone asks for each permission](#why-the-phone-asks-for-each-permission)
- [Privacy](#privacy)
- [Known limits](#known-limits)
- [Feedback and contact](#feedback-and-contact)

## What it does

- **Notifications** from the phone on the Mac, with each app's own icon and name. Reply, act, dismiss, and mute noisy apps. One-time codes and bank messages show only the app's name in Mac banners; you read them in BiDock.
- **Screen mirroring**: the phone's screen live on the Mac, with its sound.
- **Files and photos, both ways, any size**: drop files on the Mac window, or use "Send to Mac" in any app's share menu on the phone. Progress, speed and time left; pause, resume and cancel; an interrupted copy picks up where it stopped, and every file is checked when it arrives. Apps and scripts sent to the Mac wait for you to accept them.
- **Clipboard, including pictures**, both ways.
- **Media controls**: what's playing on the phone, with play, pause, skip and seek from the Mac.
- **Find my phone**, and **Ring my Mac** from the phone.
- **Several phones** on one Mac, over Wi-Fi or USB, even when the phone is the Wi-Fi hotspot.

<p align="center">
  <img src="docs/screenshots/mac-transfers.png" width="760" alt="Transfers on the Mac: overall progress, a paused copy, a copy to try again and finished copies"><br>
  <i>Copies with progress, speed and time left</i>
</p>

## Install on the Mac

Needs a Mac with Apple silicon (M1 or later) and macOS 12 or later.

1. Download [**BiDock-0.1.0-mac-arm64.dmg**](https://github.com/devs0707/BiDock/releases/download/v0.1.0/BiDock-0.1.0-mac-arm64.dmg), open it and drag **BiDock** into **Applications**.
2. Open BiDock. Because this free version isn't notarised by Apple yet, macOS stops it the first time:
   - **Right-click** (or Control-click) BiDock in Applications, choose **Open**, then **Open** again; or
   - open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to BiDock.
3. You only do this once. The very first launch can take up to a minute while macOS checks the app.

BiDock on the Mac doesn't ask for Bluetooth, camera or microphone access.

## Install on the phone

Needs Android 8.0 or later.

1. On the phone, download [**BiDock-0.1.0.apk**](https://github.com/devs0707/BiDock/releases/download/v0.1.0/BiDock-0.1.0.apk).
2. Open the file. If Android asks, allow your browser or Files app to **install unknown apps**.
3. If **Play Protect** shows a warning, tap **More details → Install anyway**. BiDock isn't on Google Play yet. Leave Play Protect itself on.

## Pair the phone with the Mac

1. Put the phone and the Mac on the same Wi-Fi (or connect them with a USB cable).
2. On the Mac, open BiDock and click **Pair a phone**. A QR code appears.
3. On the phone, open BiDock and tap **Scan the code**.
4. Check both screens show the same six digits, then tap **Codes match** on both.
5. Allow the permissions you want (see below). You can change them any time in BiDock → Settings → Permissions.

## Why the phone asks for each permission

Every permission belongs to a feature, and you can say no to any of them; only that feature stops working.

| Permission | Used for |
|---|---|
| Notifications | BiDock's own status notice and file alerts |
| Notification access | Showing phone notifications on the Mac |
| Photos and videos | "Recent photos" on the Mac |
| Camera | Scanning the pairing QR code, nothing else |
| Microphone | The phone's sound on the Mac while mirroring the screen |

BiDock doesn't ask for access to your texts, calls, contacts or call history.

## Privacy

Everything stays between your phone and your Mac. There's no server, no account and no analytics. Notifications, clipboard, screen and files travel only over your own network or USB cable, encrypted end to end, after you've checked the six-digit pairing code. Nothing is sent to us or to anyone else.

## Known limits

- **Not notarised / not on Google Play yet.** Expect the one-time macOS and Play Protect prompts described above.
- **Screen sharing** asks for permission on the phone each time it starts, and apps that block screenshots (banking, protected video) show black.
- **Clipboard on Android 10+:** Android doesn't let apps read the clipboard in the background, so copies on the phone sync while BiDock is open, or with the "Send clipboard" Quick Settings tile. Copies on the Mac always reach the phone.
- **Mac with Intel chips** isn't supported in this version.
- **Not built yet:** the phone as a webcam.

## Feedback and contact

We'd love to hear how BiDock works for you: what you like, what's missing and what goes wrong.

- **Email:** [bidock.app@gmail.com](mailto:bidock.app@gmail.com), for feedback, questions, ideas, or anything else.
- **GitHub:** open an [issue](../../issues) for a bug or an idea. Tell us your phone model, Android version, macOS version and what happened.

Please don't send screenshots that show your own notifications or personal details.

---

BiDock™ is free to use. © 2026 BiDock. All rights reserved. See [LICENSE](LICENSE).
