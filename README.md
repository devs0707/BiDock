<p align="center">
  <img src="docs/logo.svg" width="96" height="96" alt="BiDock logo: a phone tucked into the corner of a Mac screen">
</p>

<h1 align="center">BiDock</h1>

<p align="center">
  <b>Your Android phone, docked to your Mac.</b><br>
  Notifications, texts, calls, clipboard, screen and files, directly over your Wi-Fi or a USB cable.<br>
  No cloud, no account, encrypted end to end. Free.
</p>

<p align="center">
  <img src="docs/screenshots/mac-home.png" width="860" alt="BiDock on the Mac: the connected phone, its status, quick actions, notifications, what's playing and a drop zone for files">
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest version</b></a>
</p>

## Contents

- [What it does](#what-it-does)
- [Which phone app to choose](#which-phone-app-to-choose)
- [Install on the Mac](#install-on-the-mac)
- [Install on the phone](#install-on-the-phone)
- [Pair the phone with the Mac](#pair-the-phone-with-the-mac)
- [Why the phone asks for each permission](#why-the-phone-asks-for-each-permission)
- [Privacy](#privacy)
- [Known limits](#known-limits)
- [Questions, bugs and ideas](#questions-bugs-and-ideas)

## What it does

- **Notifications** from the phone on the Mac, with each app's own icon and name. Reply, act, dismiss, and mute noisy apps. One-time codes and bank messages show only the app's name in Mac banners; you read them in BiDock.
- **Texts**: read and answer conversations and start new ones (BiDock Full).
- **Calls**: see who's calling, answer, decline, end and dial from the Mac. You talk on the phone (BiDock Full).
- **Screen mirroring**: the phone's screen live on the Mac, with its sound. With BiDock Full you can also tap, swipe, scroll and type from the Mac.
- **Files and photos, both ways, any size**: drop files on the Mac window, or use "Send to Mac" in any app's share menu on the phone. Progress, speed and time left; pause, resume and cancel; an interrupted copy picks up where it stopped, and every file is checked when it arrives. Apps and scripts sent to the Mac wait for you to accept them.
- **Clipboard, including pictures**, both ways.
- **Media controls**: what's playing on the phone, with play, pause, skip and seek from the Mac.
- **Find my phone**, and **Ring my Mac** from the phone.
- **Several phones** on one Mac, over Wi-Fi or USB, even when the phone is the Wi-Fi hotspot.

<table>
  <tr>
    <td width="50%"><b>Copies with progress, speed and time left</b><br><img src="docs/screenshots/mac-transfers.png" width="420" alt="Transfers: overall progress, a paused copy, a copy to try again and finished copies"></td>
    <td width="50%"><b>Two phones, one over USB and one over Wi-Fi</b><br><img src="docs/screenshots/mac-two-phones-menu.png" width="420" alt="The phone switcher listing two phones with their connection and battery"></td>
  </tr>
</table>

## Which phone app to choose

There are two versions of the phone app. Install **one** of them (they can't be installed side by side).

| | BiDock | BiDock Full |
|---|---|---|
| Notifications, clipboard, files, photos, screen mirroring, media controls, Find my phone | ✓ | ✓ |
| Texts on the Mac | | ✓ |
| Calls on the Mac (see who's calling, answer, dial) | | ✓ |
| Control the phone from the Mac | | ✓ |
| Permissions asked | fewer | more (texts, calls, contacts) |

Not sure? Start with **BiDock**. You can switch later; you'll pair the phone again once.

## Install on the Mac

Needs a Mac with Apple silicon (M1 or later) and macOS 12 or later.

1. Download **BiDock-0.1.0-mac-arm64.dmg** from [Releases](../../releases/latest), open it and drag **BiDock** into **Applications**.
2. Open BiDock. Because this free version isn't notarised by Apple yet, macOS stops it the first time:
   - **Right-click** (or Control-click) BiDock in Applications, choose **Open**, then **Open** again; or
   - open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to BiDock.
3. You only do this once. The very first launch can take up to a minute while macOS checks the app.

BiDock on the Mac doesn't ask for Bluetooth, camera or microphone access.

## Install on the phone

Needs Android 8.0 or later.

1. On the phone, download **BiDock-0.1.0-standard.apk** (or **BiDock-0.1.0-full.apk**) from [Releases](../../releases/latest).
2. Open the file. If Android asks, allow your browser or Files app to **install unknown apps**.
3. If **Play Protect** shows a warning, tap **More details → Install anyway**. BiDock isn't on Google Play yet, and BiDock Full asks for text and call permissions, which Play Protect is careful about. Leave Play Protect itself on.
4. For BiDock Full on Android 13 or later: before turning on "Use this phone from the Mac", go to **Settings → Apps → BiDock Full → ⋮ → Allow restricted settings**.

## Pair the phone with the Mac

1. Put the phone and the Mac on the same Wi-Fi (or connect them with a USB cable).
2. On the Mac, open BiDock and click **Pair a phone**. A QR code appears.
3. On the phone, open BiDock and tap **Scan the code**.
4. Check both screens show the same six digits, then tap **Codes match** on both.
5. Allow the permissions you want (see below). You can change them any time in BiDock → Settings → Permissions.

## Why the phone asks for each permission

Every permission belongs to a feature, and you can say no to any of them; only that feature stops working.

| Permission | Used for | Version |
|---|---|---|
| Notifications | BiDock's own status notice and file alerts | both |
| Notification access | Showing phone notifications on the Mac | both |
| Photos and videos | "Recent photos" on the Mac | both |
| Camera | Scanning the pairing QR code, nothing else | both |
| Microphone | The phone's sound on the Mac while mirroring the screen (not calls) | both |
| SMS (read, send, receive) | Reading and answering texts on the Mac | Full |
| Contacts | Showing names instead of numbers in texts and calls | Full |
| Phone and call log | Showing who is calling (Android gives the caller's number only with these) | Full |
| Answer and make calls | The Answer, Decline and Call buttons on the Mac | Full |
| Accessibility (optional) | Tapping, scrolling and typing on the phone from the Mac | Full |

## Privacy

Everything stays between your phone and your Mac. There's no server, no account and no analytics. Notifications, texts, clipboard, screen and files travel only over your own network or USB cable, encrypted end to end, after you've checked the six-digit pairing code. Nothing is sent to us or to anyone else.

## Known limits

- **Not notarised / not on Google Play yet.** Expect the one-time macOS and Play Protect prompts described above.
- **Call audio stays on the phone.** You can answer, decline, end and dial from the Mac, but you talk on the phone or its headset.
- **Screen sharing** asks for permission on the phone each time it starts, and apps that block screenshots (banking, protected video) show black.
- **Clipboard on Android 10+:** Android doesn't let apps read the clipboard in the background, so copies on the phone sync while BiDock is open, or with the "Send clipboard" Quick Settings tile. Copies on the Mac always reach the phone.
- **Mac with Intel chips** isn't supported in this version.
- **Not built yet:** pictures in texts (MMS), and the phone as a webcam.

## Questions, bugs and ideas

Open an [issue](../../issues): tell us your phone model, Android version, macOS version and what happened. Ideas and feature requests are very welcome. Please don't post screenshots that show your own messages, numbers or notifications.

---

BiDock™ is free to use. © 2026 BiDock. All rights reserved. See [LICENSE](LICENSE).
