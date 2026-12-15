# Showdesk Studio 0.8.3 quick start

[Download for Windows x64](https://github.com/djahriman/Showdesk/releases/download/v0.8.3/Showdesk-Studio-0.8.3-Windows-x64.exe) · [Picture-in-picture sample](https://github.com/djahriman/Showdesk/releases/download/v0.8.3/Fieldwork-Picture-in-Picture.mill) · [Operator guide](Guide.md)

Close other Showdesk versions first. Keep your original show and media, and save this version under a new name. Older releases ignore new crops and clip adjustments. Your existing activation still applies. Windows may warn about the unsigned portable executable.

## Position a picture

Open **Fieldwork-Picture-in-Picture.mill**. The first cue shows an opening slide beside a cropped test target. Both come from full-width pictures. Try the five layouts with the cue play buttons, or choose the **Layouts** timeline and **Play timeline**.

![Selected camera layer with corner and crop handles](Canvas-controls.png)

1. Select a visible layer or clip. Click **Resize** above the Main canvas. You can also use the layer selector above the picture to reach a covered layer.
2. Choose **Layer** to adjust the whole layer or **Clip only** to change just this placement. **Cue layer** indicates an existing cue override. Keyframed clips use **Clip only** to preserve their animation. Existing clip adjustments open in this mode too.
3. Drag **orange corners** to resize proportionally. The opposite corner stays put. Drag **white edge handles** to crop. Hold **Shift** while dragging an edge to trim the opposite edge equally. Check that the circles remain round. Double-click an edge handle to clear that crop without losing the size or position.
4. Drag inside the picture to move it. Snap to the centre or edges. Hold **Alt** to bypass snapping. With the frame focused, use the arrow keys to move one design unit, or Shift and arrows for ten.
5. **Reset** restores size, position and crop in the selected scope. Clip adjustments sit on top of the layer settings. Press **Esc** during a drag to cancel it. Choose **Done** to leave Resize. Save the show to keep your changes.

Changes go live immediately. For private changes, use **Silent edit**. The handles are visible only in the editor. Changing the layout does not take the canvas away from a running Dashboard. To edit Timeline pictures on the canvas, explicitly choose **Play timeline**, then pause if needed. Unlock locked layers before editing. Web players are separate overlays and do not have canvas handles.

## Make your first recording

![Record output with MP4, H.264 and AAC selected](Record-output.png)

1. Click **Record output**, enter a filename and choose **Browse** to select the folder.
2. Start with **MP4**, **H.264**, **AAC** and **30 fps**. Check the file extension and estimated space per hour. If a selection changes another setting, the window tells you which one changed.
3. Click **Start recording**, switch cues, then use the red **Stop** control. Wait for the saved filename to appear. The picture-in-picture example is silent. To check audio, include a clip routed to Main stereo.

The recorder captures Main, including the demo watermark when applicable. It excludes web overlays, editor controls, separate audio outputs and downstream projector mapping. See [recording formats and limits](Guide.md#set-up-a-recording) before a live event.

## Dashboard playback while editing Timeline

Start or pause a Dashboard cue, then click **Timeline**, pick a timeline from the top selector or create a new one. The canvas label identifies the Dashboard cue feeding the outputs. Its players, audio, fades and cue clock continue. If you paused before switching, the picture stays at that position.

- Click or drag on the timeline ruler to set the edit cursor. The arrow keys move this cursor. Editing, selecting a region and changing timelines leave the Dashboard transport alone. Each sequence remembers its cursor and horizontal scroll while this show is open.
- The bar under the canvas, right-hand players, GO, Space, P and Run show still control Dashboard. Timed GO, media follow and external control can advance a live cue while you work. Click **Dashboard** to return to the current cue and the original layer selection.
- **Play timeline** deliberately replaces the Dashboard output from the edit cursor. The clip and segment play buttons also take over. Returning to Dashboard after that explicit take recalls the saved cue and layer times paused. Use the Play/Pause control or P to resume. When external chase is active, disconnect it before a manual timeline take.
- When there is no Dashboard playback to retain, opening Timeline works as before. Selecting a different dashboard, opening a different show or using Undo still changes transport state. The layout change does not isolate shared layers, library assets, linked timeline contents or output settings. Use Silent edit when those changes need to stay off air.

## Rehearse cue changes

![Run show with Welcome on air and Countdown queued](Run-show.png)

1. Open the [nine-cue Fieldwork rehearsal](https://github.com/djahriman/Showdesk/releases/download/v0.8.1/Fieldwork-Rehearsal.mill) from the previous release. It uses generated titles and colours with no linked files, audio or outgoing commands. Demo mode overlays a watermark.
2. Click **Show Readiness** beside Run show. Try the Review filter. With no projector window open, a display warning is expected. Click **Export report** to save a dated JSON report of the checks. The totals count checks. One cue can have several checks.
3. Close the panel. Click **Run show**, then **GO** once to start. Use **Rundown ↗** for a read-only caller window. GO again starts a 20-second countdown. The opening follows automatically. The next manual GO skips the partner card and takes the speaker slide.
4. Choose a different NEXT cue during the countdown. While in Run show, a manually selected NEXT is also the next automatic take. The controller honours external chase separately. Arrow keys select, Space takes, P pauses and B toggles blackout.
5. Choose **Unlock editing**. Open **Studio → Rundown** to include the optional section. Shift-select consecutive column numbers to move, group or duplicate a block. Click **Cue** to give a cue a section name, skip flag or named follow destination.
6. Use **Studio → Layer groups** to fade, mute, fold or lock related layers. In **Layer**, choose **Override in this cue** to set position, rotation, scale, opacity and volume for this cue. Clear the override to inherit the whole layer again.

## Rehearse before opening the doors

![Show Readiness with a display window to review](Show-Readiness.png)

- **Show Readiness** checks linked sources, timing conflicts, presentation warnings, fonts, output windows, devices, external control and timecode state. **Locate** can pause playback and switch workspace. **Source** opens Media desk. Pause and disconnect chase for **Check video frames**. It tests native movie in-points. It cannot certify every frame, plug-in, decoder or downstream receiver.
- **Studio → Media desk** or **Find → Media desk** offers source preview, placement list, source trims for new clips, last 10/20/30 seconds and replacement across the show. Preview starts muted. Choose headphones deliberately. Browser-playable sources use this viewer. Software-only codecs may require the main player.
- **Locate folder** searches recursively for missing links. New links compare name, size and a SHA-256 sample at the beginning, middle and end. Old links use size and modification time. Confirm matches before committing. The .mill file does not carry newly linked movies. Keep the originals available on every computer.
- **Watch folder** checks a chosen directory every six seconds while paused. Open the Inbox after two stable scans. New, modified and deleted items await review. There is no automatic live replacement. Folder watches are session-only.
- **Ctrl+K** searches media and placements. **New timeline** builds a timeline from a source. **Strips** requests thumbnails and waveforms for visible regions while paused. FFmpeg and FFprobe on PATH are required for waveform analysis and some difficult formats. No proxy movie is generated. Choose the ruler rate in **Studio → Show settings**.
- Text clips can display a title, clock, countdown or elapsed time. A linked timeline can expose title text per placement. Use a single calculation like 100 / 4 when typing a slider value.
- Save a separate 0.8 show before experimenting. **Studio → Project recovery** lists the latest automatic copy for each project identity. Two recent snapshots also remain available. Save As retains the same project identity. Recovery is separate from the 0.7 series and does not back up original video files.

## Live output

- **Freeze** holds canvas pictures while transport and audio continue. **Release picture** returns to the current position. Blackout takes priority and restores the held image until released. External web overlays cannot be frozen. The control is separate from pausing a clip.
- During **Silent edit**, the programme keeps the prior master colour. **Output Properties → Apply to live** commits a grade. **Revert** or exiting drops unapplied colour changes. Blackout stays live. Rehearse web overlays and external hardware separately.
- **Outputs** selects a Windows display for window placement. Verify position and double-click for fullscreen. **Studio → Canvases & slices** saves named sizes and allows pixel entry for slice rectangles. The core render size is shared.
- **Studio → Display calibration** adjusts one route after master colour. Try the luma histogram, blend gamma, bow, RGB trims or a normalised 2–33 point .cube table. LUTs require WebGL2. Verify your physical display. Rendering remains SDR. **Studio → Multiview** samples the Main canvas and open display windows at low rate.
- **Audio → A/V sync pulse** plays one brief test tone and shows a white flash on Main after confirmation. Start at low volume. Confirm the selected physical bus. Master video/audio delay and routed pairs can change measured timing.
- **Studio → Live video** includes screen/window selection with confirmation and an optional live microphone/line input. It starts at zero gain and feeds Main until disconnected. Use headphones to prevent feedback. Never select a timecode feed as live sound.
- The external video send target remains best-effort 1080p25. **Send Main stereo** is an experimental NDI sender option. Verify both channels and lip sync at a physical receiver. Separate buses and web overlays are excluded. NDI receive and DeckLink are video-only. The DeckLink adapter requires compatible drivers and an FFmpeg build with DeckLink support.
- The GPU chroma key supports green and blue on normal compositing. Masks, pins, other blend modes or fallback rendering may bypass the key. Inspect every output. The wipe applies to the main canvas. Use fades when comparing alternate canvas routes.

## Control and backup

- **Studio → Control tracks** stores offset events for the selected cue or active timeline. Use Dry run before arming. OSC takes an IPv4 address, UDP port, slash address and number. MIDI takes three decimal bytes for a note or controller. Art-Net sets relative channels 1–8 and values 0–255. MIDI output selection and Art-Net must be enabled separately. Keep commands disarmed for editing and seeking. Test loop and chase behaviour against safe receivers.
- **Studio → Remote control** maps keys or MIDI globally or per workspace. A named cue target follows its ID. A numbered target remains tied to its slot. Copy OSC addresses from this panel. Existing commands remain available on port 5000. New addresses include /stage/play, /stage/hold, /stage/next with a one-based cue number in Run show, /stage/seek with seconds, negative seconds from end or a time string, /stage/freeze and /stage/release.
- **LTC generator** requires an explicit connected output. Use a dedicated interface isolated from audience speakers. Recheck after any device change. The generator runs independently of transport. **Backup computer** checks a configuration signature and reports a lost heartbeat at the receiver. Open matching shows on both machines. This is a transport mirror. It does not copy files, switch the projector, provide hardware frame lock or guarantee failover.
- Click **fps** for the decoder and playback diagnostics. Export the report for a rehearsal. Render interval and dropped frames are software observations. Measure the display and audio hardware separately.
