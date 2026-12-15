# Showdesk Studio 0.8.3

[Quick start and example shows](Quick-start.md) · [Download for Windows x64](https://github.com/djahriman/Showdesk/releases/tag/v0.8.3)

Save your work and close other versions before launching the portable app. This release is unsigned. Windows may show an unknown publisher warning. The 0.8 series has its own recovery history. Keep your original show and media and save upgraded shows under a fresh name.

## Position a picture

Open **Fieldwork-Picture-in-Picture.mill**. The first cue shows an opening slide beside a cropped test target. Both come from full-width pictures. Try the five layouts with the cue play buttons, or choose the **Layouts** timeline and **Play timeline**.

1. Select a visible layer or clip. Click **Resize** above the Main canvas. You can also use the layer selector above the picture to reach a covered layer.
2. Choose **Layer** to adjust the whole layer or **Clip only** to change just this placement. **Cue layer** indicates an existing cue override. Keyframed clips use **Clip only** to preserve their animation. Existing clip adjustments open in this mode too.
3. Drag **orange corners** to resize proportionally. The opposite corner stays put. Drag **white edge handles** to crop. Hold **Shift** while dragging an edge to trim the opposite edge equally. Check that the circles remain round. Double-click an edge handle to clear that crop without losing the size or position.
4. Drag inside the picture to move it. Snap to the centre or edges. Hold **Alt** to bypass snapping. With the frame focused, use the arrow keys to move one design unit, or Shift and arrows for ten.
5. **Reset** restores size, position and crop in the selected scope. Clip adjustments sit on top of the layer settings. Press **Esc** during a drag to cancel it. Choose **Done** to leave Resize. Save the show to keep your changes.

Changes go live immediately. For private changes, use **Silent edit**. The handles are visible only in the editor. Changing the layout does not take the canvas away from a running Dashboard. To edit Timeline pictures on the canvas, explicitly choose **Play timeline**, then pause if needed. Unlock locked layers before editing. Web players are separate overlays and do not have canvas handles.

## Set up a recording

1. Click **Record output** beside LTC. The show continues while you choose settings.
2. Enter a filename and use **Browse** to choose a folder. The default name includes the local date and time. Showdesk adds the file extension. If a file already exists, choose a different name.
3. Choose the file format and both codecs. Showdesk keeps the setting you changed, adjusts incompatible choices and tells you what changed. Check the extension and the summary before starting.
4. Choose the target frame rate and bitrates. **Auto** scales the video bitrate with the canvas size and frame rate. The storage estimate uses the target rates, so actual file size can vary.
5. Click **Start recording**. The red **Stop** button shows elapsed time. Stop there or with **Stop recording** in Run show. Wait for the saved filename before closing or disconnecting your drive.

### Formats available to the built-in recorder

| File | Video | Audio |
| --- | --- | --- |
| MP4 | H.264, H.265 / HEVC, VP9, AV1 | AAC, Opus |
| Matroska (MKV) | H.264, H.265 / HEVC, VP8, VP9, AV1 | Opus, uncompressed 32-bit float PCM |
| WebM | VP8, VP9, AV1 | Opus |

**No audio** creates a video-only file. The list depends on what the built-in recorder reports for this computer. External FFmpeg encoders and Windows codec packs are separate.

For a first take, try **MP4, H.264, AAC, 30 fps**. These are the defaults when available. The recorder remembers your folder and encoding choices locally after starting. **Defaults** resets encoding without changing the destination. **Cancel** closes setup without creating a file.

### What the recording includes

- The Main picture and, when selected, Main stereo. Master colour, delay, mute and blackout apply. Freeze holds the picture while audio continues. Silent edit records the live programme. Demo mode retains its watermark.
- Editor controls, resize handles, external web overlays, separate audio routes, alternate canvases and downstream projector mapping are excluded.
- The file keeps the opening canvas size up to 3,840 pixels on its longer edge and 8,294,400 pixels total, rounded down to even dimensions. Later aspect changes are letterboxed.
- The frame rate and bitrates are targets. Rehearse on your recording computer with your actual media and drive. Check that your destination player supports the chosen combination. An interrupted recording may be incomplete.

## Dashboard playback while editing Timeline

Start or pause a Dashboard cue, then click **Timeline**, pick a timeline from the top selector or create a new one. The canvas label identifies the Dashboard cue feeding the outputs. Its players, audio, fades and cue clock continue. If you paused before switching, the picture stays at that position.

- Click or drag on the timeline ruler to set the edit cursor. The arrow keys move this cursor. Editing, selecting a region and changing timelines leave the Dashboard transport alone. Each sequence remembers its cursor and horizontal scroll while this show is open.
- The bar under the canvas, right-hand players, GO, Space, P and Run show still control Dashboard. Timed GO, media follow and external control can advance a live cue while you work. Click **Dashboard** to return to the current cue and the original layer selection.
- **Play timeline** deliberately replaces the Dashboard output from the edit cursor. The clip and segment play buttons also take over. Returning to Dashboard after that explicit take recalls the saved cue and layer times paused. Use the Play/Pause control or P to resume. When external chase is active, disconnect it before a manual timeline take.
- When there is no Dashboard playback to retain, opening Timeline works as before. Selecting a different dashboard, opening a different show or using Undo still changes transport state. The layout change does not isolate shared layers, library assets, linked timeline contents or output settings. Use Silent edit when those changes need to stay off air.

## Main playhead

In Dashboard mode the bar under the canvas follows the active movie or clip. Hover over the bar to see a position and total duration. On wider layouts the total also appears beside the bar. Dragging pauses playback while you scrub and resumes it on release if it was running. Use Left and Right to step by one second or hold Shift for a tenth of a second.

When several layers are playing, click a running clip to use it as the reference. Without a selected clip, the bar follows the longest visible video or linked timeline, then audio. It respects clip length, in point, speed and looping. Stills and untimed cues use the existing cue duration. When Timeline controls the output, the bar covers the whole timeline. When Dashboard continues playing during Timeline edits, it stays on the Dashboard clip.

Scrubbing the main bar keeps the other non-independent players aligned within the same cue. An independent layer keeps its own clock. If the reference clip is independent, only its player moves. The cue header still shows the programmed cue timing. Timed GO and timed cue endings keep their own schedules. To change just one player, use its slider on the right.

## Library

Drag a file from the library onto a dashboard cell or timeline layer. The selected file stays highlighted in the same place, so you can drag the next item without scrolling back. Each filter keeps its own scroll position while the show is open.

## Direct video import

Use **Files → Open folder** to select several files, then choose **Add to Library**. You can also choose **Import** or drag files onto a timeline layer. Individual files appear as soon as they are ready. Another selection can be added while an import is running. Cancel a pending file from the Library.

Showdesk opens the original movie. It does not make a second video file on import or playback. The system decoder handles compatible video. If the system cannot open a picture, the software decoder can read frames from the original file into memory. The software path can use significantly more CPU and supports fewer colour formats than hardware playback. Check your actual material before a show.

When Windows cannot decode an embedded soundtrack, Showdesk requests short blocks of audio from the source. **Clip → Soundtrack** lets you select a track when several are present. **Layer → Audio mix** defaults to stereo, including dialogue from the centre channel. Choose discrete output only on a compatible interface. Advanced inspection and software decoding use FFprobe and FFmpeg installed separately on the computer.

## Saving and relocating shows

New desktop video imports are linked to the original files. Both **Save** and automatic recovery use those links. Keep the original folders available. An individual .mill file no longer carries newly linked movies to another PC. Back up the source media with your show.

If a file moved, permission expired or you changed computers, select the missing clip, open **Properties → Clip → Relink media** and choose the original. Save the updated show. Older embedded media and presentation assets can still be stored inside older shows. Opening a show previously saved with a prepared copy cannot restore detail from a different original. Import the original source file to use it directly.

## Players / Time Left

Each active row has a media-type icon, name, time remaining, end behaviour and a pause button. The full-width slider works on both dashboards and timelines.

- Click anywhere on the bar to jump or drag to scrub. Hover to see the target and duration.
- With the slider focused, use **Left** or **Right** to step by one second. Hold **Shift** for a tenth of a second.
- In a dashboard, seeking changes that layer. In a timeline, it moves the common playhead within the selected region.
- Live sources have a distinct icon. Live feeds without a seekable position cannot be scrubbed in the dashboard.

## Output Properties

Choose **Output Properties** beside **Properties** on the right. These are show-wide controls. They affect the composited picture across cues, program preview, projector routes and internal video sends. Reference alignment patterns and the demo watermark are separate. The original media is unchanged.

- **Mode** selects colour, greyscale or a single red, green or blue channel shown as greyscale.
- **RGB levels** defaults to full range. Video levels scale the picture to 16–235. Keep full range if the GPU or destination already performs this scaling. The setting changes image values inside Showdesk and does not configure the physical HDMI or SDI signal.
- Adjust **Brightness**, **Contrast**, **Saturation**, **Gamma** or individual RGB gains. Click a number to type a value. Double-click a slider to restore its default.
- **Bypass** temporarily shows the unadjusted output. **Reset all** restores neutral settings. Blackout still sends black.
- Save the show to keep the settings. Changes affect live output immediately outside Silent edit. Use Apply to live during Silent edit.

Click the toolbar **fps** readout for source frame rate, dropped frames and sync diagnostics. Test at the intended output resolution and display refresh rate.

## Moving clips

- On **Dashboard**, turn on **Edit board**. Drag a clip to an empty cell to move it to another layer, cue, or both. A green outline marks a valid target. A red outline means the destination is unavailable.
- Hold **Ctrl** while dropping to copy a clip. Hold **Shift** to swap two single-cell clips. A clip spanning several cues moves as a unit. There must be room for all its columns.
- On **Timeline**, **Edit timeline** starts enabled. Drag the middle of a clip across time and layers. **Shift** holds its start time fixed. Drag either edge to trim. Use **Alt** to bypass snapping. Switch **Edit timeline** off to select without dragging or trimming.
- **Escape** cancels a drag. A locked layer cannot be a source or destination. Use **Undo** to reverse a completed edit. Undo pauses playback.
- Edits on an active cue can change output. **Silent edit** keeps the running output separate while you make changes. **Run show** is the operator view.

## Editing the grid

- Click a layer name or a cue title, including a generated **Page 1** title, to rename it in place. Enter or clicking away applies the edit. Escape cancels. Changing a page title leaves the linked slide number intact. Use the round play button to launch a cue.
- Click the number beside a name to select a layer or column. Ctrl-click adds or removes individual items. Shift-click selects a range. You can also Ctrl-click or Shift-click the names. Press Ctrl+A with a selection to extend it to that entire axis. Escape clears the selection.
- Press Delete to remove a selection after confirming. Deleting a layer affects all dashboards and timelines. Locked layers protect their clips, and deleting the current cue pauses playback. The grid retains one empty row or column if you remove the last one. Ctrl+Z restores the previous edit and pauses playback.
- Drag the right edge of a heading or the bottom edge of a layer header. All selected headers on that axis take the new size. Double-click an edge to restore automatic sizing. Click the top-left grid corner to size all columns or layers together. Ctrl-click the corner to select only columns or Shift-click to select only layers.
- Click the triangle beside a layer number to hide its opacity and volume controls. Click again to expand. This also works on selected layers. Layer heights and folding apply to the dashboard and timeline. Save your .mill file to keep the layout.

## Timing and output

Choose **Delay** beside **LTC**. Set audio and video individually from 0 to 500 ms, then choose **Apply**. If audio arrives early, add audio delay. If video arrives early, add video delay. **Reset to zero → Apply** restores the direct path. Save the show to keep the values. This adds time to normal device latency.

Audio delay applies to the internal mix and routed audio pairs. Video delay applies to the program canvas, projector surfaces and internal video sends. Blackout bypasses the delay and clears queued frames. Mute takes effect at the final audio fader. The live preview, timecode signal, alignment patterns and separate website or YouTube players have independent timing. Normal frame refresh limits video accuracy. The frame buffer targets 320 MiB across active surfaces and may reduce the captured frame rate with long delays or high resolutions. **Studio → Video playback** shows the current age of the buffered Main frame.

The projector can drive rendering while the main window is minimised. During rehearsal, open the output and check it with your usual foreground applications running. Test external displays and audio devices together before the event.

## Presentations

Import PDF, PPT, PPTX, PPS or PPSX through the library, the folder browser or a timeline drop. Each document is one library item. Double-click it to browse pages privately. Use arrow keys or Page Up and Page Down inside the viewer. When browsing from the Clip inspector, **Set start page** sets the page to recall when that cue next launches.

With desktop PowerPoint installed, Showdesk opens a temporary read-only copy with macros disabled and captures the slide artwork at up to 3840 × 2160, preserving the slide aspect ratio. This includes hidden slides so page numbers stay aligned. Media plays inside Showdesk. PPT and PPS files require PowerPoint for conversion. A saved show includes rendered pages and presentation data, which can substantially increase file size. Treat it as a copy of the presentation when sharing. Use this version or newer to open shows with PowerPoint-rendered images.

For PPTX or PPSX, if desktop rendering fails, Showdesk tries the built-in renderer and warns you to review the layout. **Studio → Internal PowerPoint import** selects that renderer directly. **Studio → PowerPoint backgrounds** requires a successful desktop render. Reimport older decks to obtain new page artwork. Importing a deck leaves its links closed.

- **Preview video** in the private page browser starts muted. Use **Unmute preview** to hear the movie on the system output. Preview audio can be audible on the same device as the show. Close the viewer or change pages to stop preview playback.
- On the dashboard look for the **Video** or **Audio** badge. Choose **Clip → Start media** to follow automatic starts from PowerPoint, start all media automatically or require manual playback. **Play video** is available above the monitor for a single movie. **Media & links** lists individual clips and links. Showdesk reads supported embedded clips, video crops, trim points and PowerPoint volume and mute settings. Test the sound at the intended output before the show.
- **Show website** opens a linked HTTPS poll or chart in a sandbox on one full, unsliced output, or the monitor if no output is open. Use **Return to slide** to close it. **Show YouTube** uses the official embedded player. Sites may require sign-in or prohibit embedding. Web content sits outside the canvas mix. Website audio and controls are independent of the Showdesk faders. Check those links before the event.
- Always review the actual deck. Linked files, missing fonts, unsupported codecs, animations, triggers, overlapping objects, Office add-ins and online embeds may behave differently. Use desktop OSC control for native PowerPoint builds and add-ins.
- PDF files render locally with PDF.js. Linked HTTPS annotations appear under **Media & links**.

- Use the page controls above the monitor or in **Run show**. Page Up and Page Down work while the presentation layer is visible. When multiple presentations are active, the selected visible presentation layer takes priority.
- To change the default starting page or choose a cut or dissolve, select the clip and open **Clip**. Live page turns leave the stored start page alone.
- **New dashboard from pages** creates one column per page on the same layer, using the chosen dissolve as the transition. The previous dashboard stays available. Use GO or a column button to take each page.
- PowerPoint uses fonts available on the conversion machine. For editable Showdesk titles, install the selected fonts on the playback computer.

### OSC slide control

Enable **Devices → OSC input**. Use UDP port 5000. Only enable LAN listening on a trusted network.

| OSC message | Result |
| --- | --- |
| /stage/slide 3 | Show internal page 3, starting at 1 |
| /stage/slide/next | Advance the on-air deck |
| /stage/slide/prev | Return one page |
| /powerpoint/start | Run the chosen desktop slideshow |
| /powerpoint/next or /powerpoint/prev | Move through native builds and slides |
| /powerpoint/slide 3 | Jump to slide 3 in desktop PowerPoint |
| /powerpoint/stop | Exit that desktop slideshow |

For the /powerpoint commands, open the original file in PowerPoint, then choose **Devices → Find open files** and pick its name. Off is the default. The desktop slideshow uses PowerPoint's own windows. Showdesk's blackout, mapping and faders only affect its internal stage. Select Off when finished.

## Live sources

Choose **Live** beside Import. Add a source and drag it onto the dashboard or timeline. The show records placeholders for live inputs. Reconnect them at the venue. Stream URLs are excluded from the show.

- Network URLs use an FFmpeg installation on PATH with H.264 and AAC support. Use a direct HLS, HTTP(S), RTMP(S), RTSP or SRT media endpoint. Input presets are 720p and 1080p. Expect latency from buffering and transcoding.
- For RTMP ingest, start the listener before the encoder. The default server is `rtmp://127.0.0.1:1935/live` and the stream key is `show`. Enter a trusted LAN interface instead for a separate encoder. Stop the listener with **Stop external video**.
- YouTube uses the official player on the first matching open display without slices, or on the monitor when no displays are open. Use a watch or live link with embedding enabled. The player can show its own controls, buffering or ads. It is a separate playback surface outside mapped, mixed, recorded or network video. Switching displays or blacking out can restart the player. Use a direct stream source when compositing is essential.
- For Spout start a local sender first, then choose **Find Spout senders**. Both programs should use the same GPU. Spout and webcams are video only. Use **Stop external video** to release live devices, listeners and streams.

## Canvas and display sizes

Each display in **Outputs** has its own resolution. Choose a preset or enter custom width and height and click Apply. Limits are 64 to 8192 pixels per side and 16 megapixels total. Stretch fills the display, Fit preserves the aspect ratio with letterboxing, and Fill crops to cover. Follow canvas tracks the Studio render size. Windows controls the actual monitor mode. Use **Studio → Canvases & slices** to increase master rendering detail before sending a higher resolution output.

## First rehearsal

1. **Open** a copy of an existing Showdesk .mill file. Save under a fresh name. Earlier versions may lose newer settings. Native .millumin support is limited to selected dashboard information and may require relinking media.
2. **Open folder**, tick files and add them to the library. PDFs and slides stay grouped as presentations. Drag the media onto a timeline layer or dashboard cell. Drag a clip edge to trim. Each layer has opacity, volume and lock controls on the left.
3. For 3840 × 2160 choose **Studio → Canvases & slices → 4K UHD → Set resolution**. The default is 1920 × 1080. **Show Readiness** reports the GPU, sources, audio devices and open displays.
4. Choose **Outputs → Open display**. Move the window to the correct screen and double-click it for fullscreen. Test patterns are local to the selected display. Verify each physical output before going live.
5. Choose **Run show** from a dashboard or a timeline. Click a list item to queue it privately. Use **GO** or Space to take it. At the start GO plays the first item unless you selected another. Up and down change the preview. **P** pauses or resumes, **B** toggles blackout. **Fade to black** uses the duration in Show settings. **Unlock editing** leaves playback running.
6. **Ctrl+S** saves programming, video links, other file media and output geometry in a .mill file. Reconnect cameras and external feeds after loading. Save panel sizes locally with **Studio → Workspace presets**.

## Programming

Click a number next to a slider to enter a value. Enter commits, Escape cancels and clicking away applies a valid edit. Speed accepts 0.25 to 4 in steps of 0.01. Layer and master percentages are 0 to 100.

- Use the two selectors at the top to switch dashboards and timelines. The + buttons create new ones. Switching to Timeline keeps an active Dashboard running. Choosing a different dashboard pauses playback. Layer names, transforms and routing are shared across the show. Removing a layer affects every workspace.
- Drag cue headings to reorder. Use the column menu to insert, copy or delete. Click a column button to play all layers, click it again to pause, then click once more to resume. Shift-click restarts. Set the incoming transition below the heading. Set **Span columns** on a clip to continue through following empty cells. Another clip on that layer replaces it.
- The **Cue** inspector holds notes, colour, duration and end action. Use the player settings or choose wait for GO, pause, stop or follow at duration. **Finish loop on GO** waits for the longest remaining active loop. Press GO again to take immediately.
- **Segments** adds named boundaries at the playhead. Set an intro in seconds to play the opening portion once before repeating the rest. Use **Play** beside a segment to audition it. Shift+Space takes the next segment in the editor. **Snap** aligns drags to markers, neighbouring clips and the playhead. Hold Alt to bypass it.
- **Link timeline** creates a library item. Drag it to a dashboard cell or another timeline and choose a segment in the Clip inspector. Links reflect edits to the source. Circular nesting is blocked.
- **Silent edit** keeps the running output going while you rehearse privately. Exit to return to it. **Ctrl+Z** and **Ctrl+Y** restore snapshots and pause playback. History keeps up to 40 snapshots. Undo or reload requires reconnecting live video.
- Use **Studio → Project recovery** to find the latest automatic copy for a project. **Recover latest** and **Previous recovery** access two recent snapshots. Storage limits apply. Back up .mill files and linked media to another drive.

## Playback diagnostics

Click **FPS** or open **Studio → Video playback**. The panel updates during playback. The last 24 events stay in memory for this show. A render gap means that the drawing loop was delayed. A frame gap measures the time between delivered video frames. Clock difference compares the media clock with the intended position. The dropped frame count comes from the decoder. A gap on a low-frame-rate file may be intentional.

Showdesk keeps file playback at the chosen speed. It ignores brief timing errors and rate-limits corrective seeks. When a single local player seeks during ordinary playback, the playhead can wait up to 1.5 seconds for decoding. External sync, multiple active file players, armed schedules, live inputs and timed dashboard advances keep their own timing. Rehearse difficult clips from their actual in-points. If the same file repeatedly shows long seek times, compare a copy with more frequent keyframes on a local SSD.

## Outputs

The WebGL 2 compositor uses ANGLE and Direct3D 11 on compatible Windows hardware. Some masks, pins and blend modes use additional canvas paths. Hardware decode depends on codec, driver and GPU. Rehearse the actual media at the required frame rate, especially when stacking several 4K players.

Create canvases in Studio and assign them in the Layer inspector. **All canvases** duplicates a layer. Canvases share show timing and resolution. Choose a source per display. Use **Add slice** to combine canvases. Enter rectangles as X, Y, width and height in percent. Full frame is 0 0 100 100. A destination of 50 0 50 100 fills the right half. Blend widths are left, right, top and bottom. Set crop and pins in Outputs.

Open **Audio** and rescan before assigning a layer to another device or pair. The meter measures the primary stereo mix. Master volume, mute and blackout also affect routed players. Pairs above 1/2 require Windows to expose enough channels. Separate devices can drift.

**Studio → Live video** also offers NDI and DeckLink options. One incoming network or card video feed and one Main output are supported. The NDI send offers experimental Main stereo. NDI receive and DeckLink remain video-only. External sends target 1080p25 on a best-effort basis. NDI requires a compatible runtime. The optional DeckLink adapter needs compatible drivers and a DeckLink-enabled FFmpeg build on PATH. Physical video adapters have not been tested end to end.

## Show control

- **LTC** monitors or follows forward timecode. Set input, channel, rate and show start. Chase holds on signal loss. Dashboard LTC launch values and clip LTC starts are seconds relative to show start. Explicit launches select the latest eligible cue. Otherwise the dashboard follows consecutive durations.
- **Studio → LTC generator** sends a separate timed signal. Select a dedicated output first and keep timecode out of speakers. Stop it in the same panel. It runs independently of GO, pause and blackout.
- **Devices** connects MIDI. Enable MIDI Show Control before connecting if needed. **Studio → Remote control** maps a note, controller or key to a command. Stream Deck can send these hotkeys while Studio has focus or use OSC. There is no dedicated Stream Deck plug-in.
- OSC uses UDP 5000 locally. Enable LAN only on trusted networks. Use /stage/go, /stage/back, /stage/pause, /stage/stop, /stage/panic, /stage/cue with an integer starting at 1, /stage/blackout with 0 or 1 and /stage/master with a float from 0 to 1. Art-Net has a separate switch.
- Set local daily launch time and outgoing OSC in Cue. Enter a command per line such as 127.0.0.1 8000 /cue 3. Review before arming in Remote control. Opening a show disarms these commands. Keep Studio running for scheduled playback.
- **Studio → Backup computer** mirrors transport, position and blackout over UDP 5012. Open identical shows on both PCs and enter the other PC's IPv4 address on each. On network loss the receiver continues with its last transport state. Media copying, hardware clock sync and automatic physical output switching are separate tasks.
