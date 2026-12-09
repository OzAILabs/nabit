<p align="center">
  <img src="images/banner.png" alt="Nabit: screen capture, markup and recording for Windows" width="100%">
</p>

<p align="center">
  <b>Capture anything on your screen, explain it in seconds, and send it where it needs to go.</b><br>
  Scrolling capture · Step-by-step guides · Arrows, callouts and steps · Blur · Grab Text · Screen recording with Auto Zoom · One-click sharing
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9PG1M2J775CJ"><b>Get it from the Microsoft Store</b></a> ·
  <a href="../../releases/latest">Download the installer</a> ·
  <a href="#features">Features</a> ·
  <a href="FEATURES.md">Every feature</a> ·
  <a href="#free-with-pro-for-899">Free, with Pro for $8.99</a> ·
  <a href="#install">Install</a> ·
  <a href="#for-it-teams">For IT teams</a>
</p>

---

<p align="center">
  <a href="https://ozailabs.github.io/nabit/tour.html"><img src="images/video.jpg" alt="Watch the two-minute tour of Nabit (video)" width="100%"></a>
</p>

![The Nabit Editor with a marked-up capture](images/editor-dark.png)

## Features

### Capture the whole page, not just what fits on the screen
Point Nabit at a window or an area and it scrolls the content for you, joining it into one tall image.
Long web pages, chats, documents and lists all come out in one piece.

![Scrolling capture](images/scrolling-capture.gif)

### Explain it in seconds
Arrows that curve, callouts you type straight into, numbered steps that count themselves, shapes,
highlights, stamps, text and freehand pen. Everything stays editable until you share it.

![Marking up a capture](images/markup.gif)

### Turn a task into a step-by-step guide
Start **Step Capture**, pick an area and just do the task. Every click takes a picture with a numbered
step where you clicked, and the steps come out as one guide, each picture whole, ready to share. The
markers stay editable, so you can move, resize or restyle them afterwards.

![A step-by-step guide made with Step Capture](images/step-guide.png)

### Hide what's private
Blur or pixelate names, emails and numbers before anyone else sees them.

### Grab the text
Copy the text out of any capture. It is read on your PC, and nothing is uploaded.

![Grab Text](images/grab-text.png)

### Keep it in view
**Pin** any capture to the screen: it floats above every window while you work, at its real size.
Drag it, resize it with the wheel, make it see-through, and close it when you are done.

![A chart pinned above another window](images/pin.png)

### Record the screen, and draw on it as you go
Record any part of the screen with the system sound and your microphone, and draw arrows and boxes
on the screen while you record. Show the keyboard shortcuts you press, so viewers can follow along.
Trim, cut and join recordings in the Editor, save frames, or make a GIF.

### Zoom in on what matters
**Auto Zoom** moves in smoothly on every click and back out when things go quiet, so viewers always see
what you did. Choose how far, how fast and for how long, and see the result at once. **Hide an area**
blurs a password, a name or an address for the whole video or just part of it.

![Auto Zoom in the Editor](images/auto-zoom.png)

![Names and email addresses hidden in a recording](images/hide-area.png)

![Recording with Screen Draw](images/recording.png)

![The keys pressed, shown in a recording](images/keystrokes.png)

### Make your markup move
Arrows draw themselves, callouts type themselves and steps pop in one after another. Save it as a GIF.

![Animated markup](images/animation.png)

### Point things out while you present
**Draw on Screen** puts arrows, boxes and numbered steps over anything on any display, for meetings,
screen sharing and lessons. No recording needed.

![Drawing on the screen with Draw on Screen](images/draw-on-screen.png)

### Send it anywhere
Copy it and paste it into a chat or a document, drag it out of Nabit into any program, or send it to a
file, an email or an FTP server. Save as PNG, JPG, WebP, AVIF, PDF and more.

![A capture and a recording shared into a team chat](images/share-to-chat.png)

### Light or dark, your way
Nabit follows the Windows theme, or keeps the one you choose. The toolbar, keys, styles and themes
can all be set up the way you work.

![The Editor in the light theme](images/editor-light.png)

![The Capture window](images/capture-window.png)

**[See every feature, all 191 of them, and which are in Nabit Pro](FEATURES.md)**

## Private by design

Nabit works on your PC. Your captures and recordings are kept in your own Library folder and are
never sent anywhere unless you share them yourself. Text recognition runs on your PC too. Nabit checks
for a newer version only when you ask it to, or once a day if you switch that on.

## Free, with Pro for $8.99

Nabit is free: capture the screen, mark it up, blur, grab text, pin captures to the screen, record,
and share, with no time limit and no watermark.

**Nabit Pro** adds scrolling and timed captures, Step Capture, capture presets, the webcam, Screen Draw,
Draw on Screen, keystrokes and pointer effects in recordings, Auto Zoom, the Simplify, Cut Out, Magic
Wand, Smart Move and Auto-Fill tools, effects, animation, video editing (including hiding an area),
templates, batch export, and sharing to FTP and other programs. It is $8.99,
once, and every 1.x update is included.

Every new install has all of Nabit Pro for its first 14 days. After that Nabit carries on free; Pro
features show a small **PRO** badge, and anything you made with them still opens, exports and shares.
[Every feature](FEATURES.md) lists what is Standard and what is Pro.
Nabit Pro is bought inside the [Microsoft Store version of Nabit](https://apps.microsoft.com/detail/9PG1M2J775CJ).

## Install

**From the Microsoft Store (recommended):** get [Nabit Screen Capture](https://apps.microsoft.com/detail/9PG1M2J775CJ). It installs and
updates itself, and Nabit Pro is bought right inside it.

**With the installer:**

1. Download the latest `Nabit-<version>-x64.msi` from [Releases](../../releases/latest).
2. Run it. Nabit and the Nabit Editor appear in the Start menu.

The installer is not yet code-signed, so Windows SmartScreen may say it comes from an unknown
publisher. Choose **More info**, then **Run anyway**.

Nabit needs Windows 10 version 2004 or later, or Windows 11, 64-bit. Everything else it needs is
included in the installer.

## For IT teams

The installer is a standard per-machine MSI, built for Intune, Configuration Manager and Group Policy.

| What | Command |
|---|---|
| Silent install | `msiexec /i Nabit-<version>-x64.msi /qn` |
| Silent install with a license key for every user of the PC | `msiexec /i Nabit-<version>-x64.msi /qn LICENSEKEY="NABIT1...."` |
| Silent uninstall | `msiexec /x {ProductCode} /qn` |

A license key gives Nabit Pro to every user of the PC. It can also be set for a whole organization with the registry value `LicenceKey` (string, spelled this way)
under `HKLM\SOFTWARE\Policies\OzAILabs\Nabit`, for example from an Intune script or Group Policy
Preferences. Users can enter their own key in Help > License.

Nabit from the installer checks for updates only from Help > Check for Updates, or once a day if a
user switches that on. To switch update checks off for everyone, set the DWORD `CheckForUpdates` to 0
under `HKLM\SOFTWARE\Policies\OzAILabs\Nabit`.

Uninstalling removes the programs and leaves each user's captures and settings.

## License

Nabit is proprietary software by OzAILabs. Its source code is not public. Third-party notices are
in the app under Help > Third-Party Notices.

© 2026 OzAILabs. All rights reserved.
