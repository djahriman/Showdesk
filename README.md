# Showdesk Studio

**Cue-based playback for Windows** · [Download 0.8.1 for Windows x64](https://github.com/djahriman/Showdesk/releases/download/v0.8.1/Showdesk-Studio-0.8.1-Windows-x64.exe) · [Sample show](https://github.com/djahriman/Showdesk/releases/download/v0.8.1/Fieldwork-Rehearsal.mill) · [Quick start](Quick-start.md) · [Operator guide](Guide.md)

Build a running order for a conference, theatre show or multi-screen presentation. Put the walk-in loop, opening film, speaker slides and closing titles in cue columns. Press a column’s play button to launch its layers together, or use **GO** to step through the show.

![Showdesk Studio with the nine-cue Fieldwork rehearsal open in Dashboard](Showdesk-Studio.png)

## Try the rehearsal

1. Download **Showdesk-Studio-0.8.1-Windows-x64.exe** and **Fieldwork-Rehearsal.mill** from [Releases](https://github.com/djahriman/Showdesk/releases/tag/v0.8.1). The portable app is unsigned. Windows may show an unknown publisher warning.
2. Open the sample in Showdesk. Choose **Show Readiness** to check media, devices, timing and displays. A display warning is expected when no output window is open.
3. Choose **Run show** and press **GO** for the welcome screen. Press **GO** again for a 20-second countdown. The opening follows automatically. The next **GO** skips the optional card and takes the speaker slide.
4. Choose **Unlock editing** and switch to **Timeline**. The Dashboard cue keeps its current playback state while you position the edit cursor. **Play timeline** takes control of the output. Returning after that take restores the Dashboard paused.

When upgrading, keep a copy of the original show and media. Save the new show under a different name. Demo mode adds a watermark to video output. You can activate the same app without reinstalling.

## A$199 per terminal

A one-time payment covers a perpetual licence for this release on one Windows installation. **Corporate and bulk licence pricing is available.** [Email for a quote](mailto:ahrimanrules@hotmail.com?subject=Showdesk%20Studio%20bulk%20licensing) with your terminal count before placing a larger order.

1. Open **Buy / Activate** on the terminal you want to license. Check that it shows an **SD1** terminal code.
2. [Pay A$199 via PayPal](https://paypal.me/djahriman/199AUD) to **@djahriman**. Keep your transaction ID.
3. Select **Open email** or **Copy request**. Send your terminal code and PayPal transaction ID to **[ahrimanrules@hotmail.com](mailto:ahrimanrules@hotmail.com?subject=Showdesk%20Studio%20activation)**.
4. After payment verification, you’ll receive an unlock key by email. Paste the complete **SDK1** key into **Buy / Activate** and select **Activate**. Keep the email for your records.

Each terminal has a separate code. Activation works offline once you have the key. If you reinstall Windows and your code changes, email your original payment reference and the new code.

## Inside Showdesk

| Task | Tools |
| --- | --- |
| Call the show | Column play and pause, transitions, auto-follow, skipped cues, manual NEXT and a detachable rundown |
| Program a sequence | Layer groups, cue overrides, trims, timeline zoom, keyframes, linked timelines and resizable grids |
| Work with media | Direct movie playback, source trims, full-length scrubbing, audio track selection and stereo downmix |
| Present a deck | PowerPoint and PDF pages, slides as cue columns and supported embedded media |
| Route displays | GPU compositing, custom canvas sizes, slices, corner pinning, edge blending, master colour and display calibration |
| Connect the desk | OSC, MIDI, LTC and MTC, Art-Net, Spout input, NDI and DeckLink video, cameras and streams |
| Rehearse and recover | Show Readiness reports, media relinking, project recovery, picture freeze and independent audio and video delay |

## Before going live

Use 64-bit Windows with a Direct3D 11-capable GPU. Performance at 4K depends on your GPU, codec, media and layer count. Rehearse on the target machine. Desktop PowerPoint and the original fonts give the closest slide appearance. Some animations, interactive sites and embedded formats may behave differently. Check every slide and media cue.

Showdesk links to original video files. Keep them available on every playback computer. Some formats and network sources need FFmpeg and FFprobe. NDI requires a compatible runtime. NDI stereo send is experimental. NDI receive and DeckLink are video-only. DeckLink needs compatible drivers and an FFmpeg build with DeckLink support. External sends target 1080p25. Test the full signal path on your equipment.

[Licence terms](LICENSE.txt) · [Third-party notices](NOTICES.txt) · [Support](mailto:ahrimanrules@hotmail.com?subject=Showdesk%20Studio%20support)

The application is distributed through [GitHub Releases](https://github.com/djahriman/Showdesk/releases). The automatically generated source archives contain the public documentation and screenshots.
