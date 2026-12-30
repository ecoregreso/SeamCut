# SeamCut

Make short ads, edit footage and mix audio on your computer. SeamCut runs in your browser and uses local FFmpeg for rendering. No account, API key, cloud upload or npm package installation is required.

## Make a short ad

1. Open **Ad builder**. On an empty timeline, pick a video or photo from your computer or library. A photo starts at nine seconds. If you already have an edit, the builder uses the whole timeline or the section you highlighted.
2. Write a **Hook**, one **Benefit** and a **Call to action**. Choose **Create ad** to time and animate all three lines. Longer videos leave room after the benefit for a product demonstration.
3. Press **Play**. When you're happy with the result, choose **Export video** and then **Download video**. The MP4 includes the text and sound. Upload it to your chosen platform yourself.

**TikTok 9:16** sets 1080 × 1920 at 30 fps. **Fill** centers the picture and crops its edges. Choose **Fit** to keep everything visible, or **Current format** to keep the existing dimensions and frame rate. These settings affect the whole sequence even when text covers a selection. **Guides** shows an approximate safe area in the monitor only. The original media stays intact. Earlier projects open with their existing settings and full-picture framing.

### Edit just the text

Choose **Text** or press **T** at the playhead or over a highlighted section. Select a title to change its words, style or animation. Choose **None** for static text. Drag the words on the picture to reposition them. Drag the block on the text track to move it in time or pull either end to trim it. Use **Replay** to see the entrance again.

Open **Timing**, **Font and colors** or **Position and layers** for precise adjustments. Text can overlap, split, duplicate, move behind another layer and be copied or deleted. Undo also works on the full set of three titles. Text remains editable in the saved project and never extends its duration.

Use **Captions** to import a UTF-8 `.srt` file with timestamps. Captions become editable text blocks. SeamCut trims them to the sequence and skips cues starting beyond the end. A project can hold 200 overlays with up to 300 characters each. Common emoji use the text color.

### Choose or import a font

Select a title, open **Font and colors**, then open **Font**. The 19 built-in choices are grouped by style. Try Anton for a headline, Pacifico for handwritten copy, or Rubik Glitch for a digital effect. The font list shows samples in browsers that support styled menus. Choosing a font updates the picture immediately.

Click **Import font** to add one or more `.ttf` or `.otf` files up to 16 MB each. The first available font applies to the selected title. Undo restores the previous choice. Imported fonts stay available to future projects under **Imported**. Reimporting the same file does not add a duplicate.

Imported fonts stay on this computer in `data/fonts/`. Project files reference them by content. To open a project elsewhere, import the same font files there. If a font is missing, the preview uses Lato until you restore the font or select another. Use fonts you have permission to include in your videos. Bundled font files and their licenses are in `public/fonts/`. The additional display faces come from [Google Fonts](https://github.com/google/fonts).

To render text, use FFmpeg with the [ass filter](https://ffmpeg.org/ffmpeg-filters.html#ass). Run `node scripts/doctor.mjs` to check support.

## Start on Ubuntu / Linux

Extract the ZIP, open its `SeamCut` folder in a terminal, and run:

```bash
bash start.sh
```

The launcher checks dependencies and opens the editor. Keep the terminal open while editing. Press **Ctrl+C** in the terminal to stop. If the browser does not open, use the exact local address printed in the terminal (normally `http://127.0.0.1:4317`).

Requirements: **Node.js 20 or newer**, **FFmpeg / FFprobe 6 or newer** with the `libx264` and AAC encoders, and a current desktop browser with Web Audio and MP4/H.264 playback. The ZIP contains complete runnable application source, not bundled operating-system runtimes. On Ubuntu, install missing dependencies using your normal package manager:

```bash
sudo apt install nodejs ffmpeg
```

Check the installed Node version with `node --version`. `npm` is optional for normal use. Node and FFmpeg must be discoverable on PATH, or use the configuration below.

## Windows and macOS

On **Windows**, install Node.js and FFmpeg/FFprobe, add their executables to PATH, and double-click `start.cmd`.

On **macOS**, install Node.js and FFmpeg/FFprobe, then run `bash start.sh` in the extracted folder. `start.command` is also included; executable permissions may need restoring after extraction. Homebrew users can install prerequisites with `brew install node ffmpeg`.

The code is intended for all three operating systems. The tested environment and verification limits for this release are recorded in `SECTION-CROP-TEST-REPORT.md`; the earlier reports are retained as historical records. The presence of a launcher does not mean an OS-specific installer was tested.

## First edit

1. Choose **Import media**, or drop files onto the editor.
2. Click **+ Sequence** on a video or image card to append it to V1.
3. Select a clip in V1 to edit it in the Inspector. For an image, use **Duration (s)** to set how long it stays on screen. New stills start at 3 seconds.
4. Scrub the timeline and click **Split**. Use **Copy**, **Cut**, **Paste**, **Delete**, the move arrows, or drag clips to change the sequence.
5. Add music using **+ Audio**. It starts at the current playhead position in its own audio lane.
6. Click **Select section**, then drag across part of V1 or an audio lane such as A1/A2. Use **Apply speed**, **Apply volume** or **Silence range** to affect that highlighted section. Turn **Select section** off to drag clips again.
7. For a whole video clip, use **Draw / adjust crop** in its Inspector. For a highlighted video section, use **Crop section**. Drag the crop box or its handles and click **Apply crop**.
8. Click **Smooth all joins** to blend adjacent clips. Use **Transitions** or a join marker to change one join's effect and duration, then **Apply & preview** to watch it.
9. Click **Render preview** to inspect the native render, or **Export video** to create the finished MP4. Wait for completion and choose **Download video**.

Changes are nondestructive. The original source files are never rewritten.

Use the **Images** filter to find imported PNG, JPEG, WebP, GIF, BMP, TIFF, and AVIF files. GIF and APNG imports use their first frame. To make an end card, append the image after the last video clip and set its duration before exporting.

## Editing controls

| Task | How |
| --- | --- |
| Remove a video from the library | Click **Remove** on its card. Use **Removed** and **Restore** to put it back. Timeline clips continue to use the saved source. |
| Fill a crop with video | Import the replacement into the media library. Select a clip and open **Crop picture**, or highlight a V1 section and open **Crop section**. Draw the box, choose a **Replacement video**, and select **Outside the crop box** to keep the boxed picture in place or **Inside the crop box** to replace it. Use **Crop replacement video** to choose part of the second picture. Set its start time and click **Apply crop**. The selected footage fills the target at its original aspect ratio. Its last frame holds if it ends early, and the original audio continues. |
| Inspect individual frames | Pause and use Previous/Next or Left/Right. The source-frame bar shows the original frame number and timestamp. Enter a frame number and click **Go** to jump directly. |
| Save a 4K image | Move to the frame, choose **4K still** in the monitor or press **F**, then choose **Download PNG** or **Add to library**. |
| Export every frame | In **4K still**, select **Frame range**, set the first and last source frame or choose **Whole clip**, then export. |
| Select one frame | Click **Select frame**, then use Copy, Cut, or Delete in Video mode. |
| Trim at the displayed frame | **Trim in here** starts with it; **Trim out here** ends after it, keeping that frame. |
| Trim a clip | Select it and change **Source in** / **Source out** in the Inspector. Values refer to original source seconds. |
| Split video | Move the playhead inside footage, choose Video mode, and click **Split** or press **S**. |
| Split added audio | Select the audio clip, place the playhead within it, and click **Split** in Audio mode. |
| Copy / cut a whole clip | Select the clip, then **Copy** / **Cut**. Paste at the playhead. |
| Highlight part of a track | Enable **Select section** and drag across V1, A1, A2, etc. Shift-drag works without enabling the toggle. The Track selector and Inspector identify the target. |
| Copy / cut a time range | Highlight a section or enter **In** and **Out**. Choose the intended track in **Track**, then use Copy, Cut, Paste or Delete. **All sound · mixed audio** copies the audible mix. |
| Reorder video | Drag a clip onto a different position, or select it and use the earlier/later arrow buttons. |
| Move added audio | Turn **Select section** off, then drag its audio block or change **Start on timeline** in the Inspector. Drop into another audio lane or use **Audio track** in the Inspector to change lanes. |
| Change final playback speed | Select a clip and set **Clip speed**, from 0.25× to 4×. Audio pitch is preserved. |
| Change speed in one section | Highlight the section on V1 or one audio lane, choose **Speed**, then **Apply speed**. Later content on that track shifts to accommodate the new duration. |
| Change volume in one section | Highlight the section, set **Volume** from 0% to 200%, then **Apply volume**. On V1 this changes the attached original sound. |
| Change preview speed | Use **Speed** below the picture. This changes preview playback only. |
| Zoom the preview | Choose **Zoom** beneath the picture. Drag to pan while zoomed, or focus the picture and use Shift + arrow keys. Choose **Fit** to see the full frame again. |
| Resize the preview | Drag the grip below the player to change its height, or the grip beside the Inspector to change its width. Focus a grip and use the arrow keys for small adjustments. Double-click a grip to reset it. |
| Crop a whole video clip manually | Select it, then **Draw / adjust crop** in the Inspector. Draw or move the box, resize its edges/corners, then **Apply crop**. The existing preset and percentage controls remain available. |
| Crop only a video section | Highlight part of V1 and click **Crop section**. The crop applies only inside that section; surrounding pictures stay unchanged. |
| Adjust light, color, or sharpness | Select a clip and click **Adjust**. Choose **Auto enhance** or adjust the tone, saturation, warmth, sharpness and denoise sliders. Choose **Whole frame** or **Add area** to draw a rectangle with its own settings. Areas stay in place throughout the clip. **Apply full-frame settings to all clips** uses the same whole-frame settings across the sequence. |
| Set output resolution or frame rate | Use **Resolution** and **FPS** at the top of the Inspector, including while a clip or section is selected. |
| Smooth the whole sequence | Click **Smooth all joins** to add a 0.4-second Smooth blend to every existing join, capped for short clips. Undo restores the previous joins. |
| Edit one transition | Click **Transitions** or a join marker, choose the join, effect, and duration, then apply. **Apply & preview** plays that join and stops after it. The outgoing clip's Inspector also remains available. |
| Add audio | Click **+ Audio** on an imported audio or video source. New audio starts in its own lane; use **Audio track** in the Inspector to place clips together. |
| Remove original sound | Select the video and click **Remove audio**, or check **Mute this clip’s audio**. |
| Detach audio | Select a video and click **Detach audio**. The original sound is muted and becomes an independent editable audio clip. |
| Remove added audio | Select it and click **Remove audio clip**, or Delete. |
| Remove or replace an exact audio range | Choose **Edit audio…** above the timeline, or open **Replace audio** in the clip Inspector. Pick a track, enter timeline In and Out, and listen to the edit before applying. |
| Silence selected time | Highlight a section, leave the silence selector on **Selected track**, then click **Silence range**. Choose All audio, Original audio or Added audio only when you want that broader scope. Click its silence block or **Restore** to bring sound back. |
| Copy a mixed audio segment | Choose **All sound · mixed audio** in Track and set a time range. Copy renders that exact audible mix, including speed, overlaps, volume, fades and silences, into a reusable WAV clip. |
| Audio fades / volume | Select an audio clip and set fades and volume in the Inspector. |
| Undo / redo | Use the top bar or keyboard shortcuts. Up to 80 editing states are retained in memory. |

### Select a section on one track

Use **Select section**, then drag horizontally across the part you want on **V1** or one audio lane such as **A1** or **A2**. You can also hold **Shift** while dragging. The highlight stays on the chosen track, and the Inspector changes to **Selected section**. A section can cross several clips on that track. Entering **In** and **Out**, or using **Set in / Set out**, refines the same range.

The **Track** selector chooses V1, an individual audio lane, or **All sound · mixed audio**. Clicking a lane label also selects that track. Audio lanes retain their identity when clips are split, trimmed, copied within the lane or edited; simultaneous music and narration do not become one target just because their time intervals overlap. Each newly added audio clip starts on its own lane. To combine clips on a lane, use the clip's **Audio track** selector or drag it into that lane with Select section turned off.

**Apply speed** sets the source playback speed for only the chosen section, from 0.25× to 4×. **Apply volume** sets only that section's sound level, from 0% to 200%. **Silence range** with **Selected track** silences only the chosen lane; V1 means the original sound attached to the video. These actions can also be applied from the Selected section Inspector. Each application is one Undo step.

For a mixed-audio selection, use copy/cut/paste, silence or audio replacement. Select an individual track before changing section speed or volume. A speed edit on overlapping clips within the same audio lane asks you to move them onto separate lanes first, so the later timing is unambiguous.

### Manual visual crop

To crop an entire video clip, clear the time selection, click that clip and choose **Draw / adjust crop** in the Inspector. To crop only part of the picture track, highlight that part of V1 and choose **Crop section**. The crop window shows the uncropped source frame for a whole clip; a section with active transitions is prepared first so the displayed picture matches the composition being edited.

Drag the box to move it, drag its edges or corners to resize it, or choose **Draw new crop** and drag out a new rectangle. Dragging outside the current box also starts a new crop. Choose Free, 16:9, 9:16, 1:1 or Original aspect, or enter exact left/top/width/height percentages. Focus the box or a handle and use arrow keys to move that part by one source pixel; hold Shift for ten pixels. **Reset full image** returns to the whole picture.

The highlighted area is kept. **Apply crop** commits the change as one Undo step; **Cancel** leaves the project unchanged. **Crop section** affects only the highlighted time interval. If that section spans several clips without transitions, the same normalized crop rectangle is applied to each intersected clip. Review each scene when their subjects or framing differ. Choose **Resolution** in the Inspector for the final landscape, portrait or square canvas.

### How ranges, overlaps, and timing work

Video clips form a sequential picture track. A transition overlaps the outgoing and incoming clip, shortening the total sequence by the overlap. The overlap is capped at half of either neighboring clip. A transition on the final clip has no effect until another clip follows it.

**Smooth blend** eases the picture crossfade at both ends and uses an equal-power original-audio fade. **Dissolve** uses a linear picture/audio blend, **Fade to black** fades through black, and **Wipe left** / **Slide left** move the boundary. **Cut** removes the overlap. These are conventional video transitions; they do not synthesize new AI video frames or guarantee that unrelated scenes will look like a continuous camera shot.

**Smooth all joins** applies the effect as one undoable action. The Transitions dialog lets you choose a particular join, apply one effect to all joins, remove effects, and see the actual overlap for short clips. Transitions overlap existing footage, so the video sequence becomes shorter. Added audio retains its explicit timeline position. **Apply & preview** applies the displayed settings and plays a short interval around that join; use **Render preview** for the encoded result. Detaching a Smooth blend's source audio preserves its fade curve.

Splitting or editing video pictures in a time range with active transitions first renders the picture track and its attached sound to a new media file. Section speed, volume and crop edits use this preparation when needed to preserve the composition and timing. Existing added audio and silence ranges remain separate. Undo restores the earlier editable clips. This preparation can take time on long or high-resolution footage, and creates an additional media file. A section silence alone does not require this render.

Changing **section speed** shifts later content only on the chosen track. Speeding up V1 shortens that picture section and moves later video earlier, while independent music/narration keep their assigned timeline positions. Speeding up A1 moves later A1 clips earlier and leaves V1/A2 unchanged. Slowing a section down extends it and moves later clips on that same track later. Track-specific silence follows that track's speed change; broad timeline silence ranges retain their assigned positions. This behavior is separate from inserting or deleting time below.

Deleting a **video time range** ripples later video and added audio left; audio spanning the deleted range is split. Pasting a video range inserts time and splits/shifts added audio accordingly. Reordering or removing a **whole selected clip** changes the picture sequence while added audio stays at its explicitly assigned time. Use time-range edits when you want music and narration to ripple together with footage.

Audio paste overlays the existing sound. In **Edit audio…**, enter timeline In and Out in seconds with millisecond precision. Choose the video's original sound, one added-audio lane, or all audio. For a replacement, choose or import a source file, cue the waveform, and enter Source In and Source Out. An empty Source Out fits the available audio into the selected timeline length. A shorter replacement clears the remainder of the range on the chosen track. The edge fade controls how quickly the replacement fades in and out.

Use **Listen before** and **Listen after** to hear the mix around an edit. For a long range, select which boundary to hear. Applying the edit creates one Undo step. Silence ranges include the start and exclude the end.

Audio section edits preserve the source clip's existing fades across new internal cuts, rather than restarting a fade on every piece. If you explicitly change a fragment's **Fade in** or **Fade out** control, it replaces the inherited fade envelope with the displayed fade settings for that fragment.

The final video frame is held when added audio extends beyond the picture track. Audio-only projects can also export as MP4 with a black picture.

## Preview and export

Live preview uses browser media elements, Web Audio, and canvas. It is responsive but depends on browser decoding and machine load. **Render preview** uses the same native engine as final export, at a smaller picture size, and is the reliable check for the final composition.

Paused inspection decodes the requested original source picture with FFmpeg. **Preview frame steps** means Left and Right use the output frame rate while source timing loads or is unavailable. Once the timing is available, navigation uses actual decoded presentation timestamps, including variable frame rates and fractional rates such as 30000/1001. Clip speed is taken into account. Source-frame numbers start at 1 and refer to the full imported source; a trimmed clip can therefore start at a higher frame number. During a transition, the selected active video clip determines which source the counter and trim controls refer to; both pictures are composed in the preview.

Video splits, range edits, and numeric video trims snap to source-frame boundaries. A range edit across transitions uses the existing rendered-sequence preparation, whose frame boundaries follow the sequence frame rate. Audio edits retain continuous time precision. The output still uses the chosen sequence frame rate, so rate conversion can repeat or drop source pictures and round duration to output-frame intervals. A selection shorter than one output frame still retains a picture.

Source inspection and exact video captures support up to 250,000 decoded frames per imported video and require reliable, strictly increasing presentation timestamps. A long source can take time to index or decode. The cached inspection preview fits within 1280 × 720 and respects source rotation. Existing media can be inspected without reimporting it.

### 4K stills and image enhancement

Use the arrow keys or **Source frame** to find a picture. Press **F** or choose the camera button **4K still** to pause there. SeamCut renders PNGs locally from the original video or the full-size imported image. Landscape and square projects use a 3840 × 2160 canvas. Portrait projects use 2160 × 3840. The picture retains its proportions, with black padding where needed. Lower-resolution pictures are upscaled with Lanczos filtering. The output cannot recover details the camera missed. Preview zoom, pan and the project's video export resolution do not affect the capture.

- **Current frame** includes the edits, transition and text visible at the playhead. Pause on a title and choose **Download PNG** to make a cover image. **Add to library** creates an image you can reuse in the sequence without changing the timeline.
- **Frame range** saves one PNG per original frame in the active video clip. Both frame numbers are inclusive. **Whole clip** uses the entire trimmed clip. The preview shows the first frame of the range. During a transition, select the clip you want on V1. Each image includes that clip's crop, replacement and picture adjustments before transitions and text overlays. Speed and output FPS do not repeat or skip frames.
- **Auto enhance** analyzes the sample image and sets the sliders. The same settings apply across a batch. **Warmth** shifts midtones toward amber or blue. **Denoise** smooths small variations while preserving edges. Compare with **Show original** or use **Reset sliders**. The preview approximates fine detail at a smaller size. Changes here affect only the PNGs. To keep adjustments on a clip or a selected area in your project and MP4, use **Adjust** in the monitor.

Batch exports can use several gigabytes. Check the count, size estimate and available disk space before starting. SeamCut creates a separate folder under `data/exports/Stills-…` and shows its full path on completion. Files use the source numbering, for example `frame-000042.png`. Keep the dialog open during export. **Cancel export** or closing the dialog stops the batch and removes partial files. A batch also stops if free space falls below 256 MiB.

### Video export

Video exports use MP4, H.264 video, AAC stereo audio, and the chosen sequence frame rate/resolution. Video effects require encoding. The current renderer uses CPU encoding with a bounded thread count; it does not select GPU/NVENC encoding automatically. Very slow motion repeats/interpolates timing using the available source frames; it does not generate optical-flow frames.

Rendering occurs in a background subprocess. The dialog shows progress and supports cancellation. Closing the dialog does not itself cancel an active render; use **Cancel render** when you want to stop it.

## Saving and moving projects

The editor autosaves the current sequence to `data/project.json` and maintains a browser backup. **Save project** downloads an editable JSON project containing references to media. **Open project** loads that JSON; if references are missing, import the original files and use **Relink files**.

Project JSON does not embed video or audio. Generated mixed-audio selections and flattened video are media too. For a complete portable working folder, keep the application and its entire `data` folder together. Internal media paths are rebased when this folder moves. A project without its referenced media is not a complete backup.

### Disk use

Each browser import stores one source copy in `data/media`. Unsupported browser formats also get a preview proxy. Audio extraction and transition preparation create new media, and exports are stored in `data/exports` until you remove them. Editing controls remove timeline references, not the source bytes. No repeated full-project workspace copies are created.

Keep the `data` folder while working. When you no longer need a working session, stop the editor and archive or remove its data only after preserving any exported videos and source material you need. The application does not automatically erase imported media or completed exports.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Space | Play / pause |
| T | Add text at the playhead or over the highlighted section |
| F | Open 4K stills |
| Left / Right arrow | Pause and step one original source frame |
| S | Split at the playhead |
| I / O | Set range In / Out |
| Shift + drag on a track | Highlight a section of that track |
| Ctrl/Cmd+C, X, V | Copy, cut, paste in the active mode |
| Delete / Backspace | Remove selected clip or range |
| Ctrl/Cmd+Z | Undo |
| Ctrl/Cmd+Shift+Z or Ctrl/Cmd+Y | Redo |
| Ctrl/Cmd+S | Download project JSON |
| Escape | Clear the time range |

Editor shortcuts are ignored while typing in an input or while a dialog is open. The manual crop dialog has its own arrow-key controls for its focused box or resize handle.

## Configuration

| Variable | Purpose |
| --- | --- |
| `SEAMCUT_DATA_DIR` | Alternative location for media, project state, previews, and exports. |
| `SEAMCUT_PORT` | Preferred local port. The launcher tries the next port if it is already occupied. |
| `FFMPEG_PATH` | Path to the FFmpeg executable when not on PATH. |
| `FFPROBE_PATH` | Path to the FFprobe executable when not on PATH. |

To launch without opening a browser:

```bash
node scripts/start.mjs --no-open
```

To diagnose prerequisites:

```bash
node scripts/doctor.mjs
```

## Source structure

| File | Responsibility |
| --- | --- |
| `server.mjs` | Local HTTP API, streaming media imports, persistence, job queue, HTTP range support. |
| `engine.mjs` | Validates projects and generates native FFmpeg filter graphs. |
| `public/text-editor.mjs`, `public/text-editor.css` | Ad builder, text controls, captions and timeline interactions. |
| `public/text-overlays.mjs`, `public/text-layout.mjs`, `public/framing.mjs` | Shared timing, validation, animation, wrapping and framing. |
| `public/text-preview.mjs`, `text-render.mjs` | Canvas preview and FFmpeg title rendering for video and covers. |
| `public/text-fonts.css`, `public/text-metrics.mjs` | Built-in typefaces and advance widths. Run `node scripts/font-metrics.mjs` after changing the bundled list. |
| `font-info.mjs`, `font-library.mjs` | OpenType metrics shared by the font catalog and local imports, with storage scoped to the editor's data folder. |
| `source-frames.mjs` | Original frame timestamps, exact frame decoding, bounded caches. |
| `public/frames.mjs` | Source-frame lookup, stepping, and timeline/source mapping. |
| `public/transitions.mjs` | Shared blend/gain curves, join locations, and nondestructive transition application. |
| `public/range-edits.mjs` | Track-specific section effects, clipboard fragments and timing changes. |
| `public/audio-envelope.mjs` | Source fade envelopes retained across audio section edits. |
| `public/crop-editor.mjs`, `public/crop-editor.css` | Original-picture crop window, normalized geometry, drag/resize and keyboard controls. |
| `public/model.mjs` | Shared timeline operations and undo history. |
| `public/player.mjs` | Live video/canvas preview and audio playback. |
| `public/app.mjs` | UI actions and state orchestration. |
| `public/index.html`, `public/styles.css` | Editor layout and visual styling. |
| `scripts/` | Launch, prerequisite checks, and development entry point. |
| `test/` | Reproducible validation. See `SECTION-CROP-TEST-REPORT.md`. |

The code uses ES modules and no runtime npm dependencies. Native FFmpeg does decoding, filtering, mixing, and encoding. An optional `electron.cjs` shell is included for later desktop packaging; the tested browser launcher is the default. Electron itself is not bundled, and the optional shell is not a signed/packaged installer.

## Re-run validation

```bash
npm test
```

The media suite creates temporary footage and tones, exercises real API operations, decodes the exported files, and checks timing, pixels, amplitude, and frequency. It removes its temporary working directory when complete. It does not use or modify your projects.

To run the same real-browser interface and playback checks used for this release, without installing npm packages:

```bash
node scripts/qa.mjs
```

Click **Run all UI tests** in the page that opens. Allow the test page to open its same-origin editor tab, keep that tab open, and return to the results page. Then open **Native playback tests** and click **Run playback tests**. These tests generate small synthetic clips, use a temporary data folder and a separate port, and remove their temporary pages/fixtures when you stop the test launcher with Ctrl+C. They do not open your working project. The real browser tests exercise the actual local API and FFmpeg; they do not mock backend responses.

Open **Source frame tests** and run both **Run frame playback tests** and **Run editor frame controls** for the 1.0.1 frame-specific browser checks.

Open **Smooth transition tests** for the 1.0.2 picture, audio, and production-control checks. Run **Run smooth playback tests** and **Run transition controls**. For the controls suite, click **Enable playback and run transition checks** in the newly opened editor window; this supplies the real user gesture that browsers require for audio playback.

Open **Section and crop tests** and run **Run section controls** followed by **Run visual crop controls** for the 1.0.3 targeted-track and manual-crop checks. Run production-interface suites one at a time because they reset the temporary sequence.

An additional optional automated player regression file, `test/player.mjs`, uses Playwright and Chromium. These are development dependencies only. The browser test launcher above is the simpler route. See the test report for the environment actually used during this release.

## Reference documentation

- [FFmpeg filters](https://ffmpeg.org/ffmpeg-filters.html): crop, tempo, fades, transitions, mixing, silence and output composition.
- [Electron process model](https://www.electronjs.org/docs/latest/tutorial/process-model): explains the optional desktop shell's Node/Chromium split.
- [Wails architecture](https://wails.io/docs/howdoesitwork): alternative Go application host; not a dependency of SeamCut.
# SeamCut
