# Studio Editor PRO X 2.1

A local-first creative studio for photo editing, video production, audio work, 3D design and game prototyping. The editor is delivered as a single HTML file; optional web-app files support installation and offline use.

Your media is processed in the browser for the normal editing workflow. Some optional features, such as the AI person background cut-out, require an internet connection. Files are not uploaded to a server just by opening or editing them; exports and any services you deliberately use are separate.

---

## Quick start

**Open the editor:** open `studio-editor-2_1.html` in a recent version of Chrome, Edge or Firefox. The standalone HTML file can be opened directly.

**Install as a desktop-style web app / enable offline support:** host the editor and its supporting PWA files on an HTTP or HTTPS origin, then open the hosted editor and use **Install** when the browser offers it. Browsers do not allow PWA installation from a `file://` address. Firefox generally uses its browser menu rather than the Chromium install prompt.

**Hosting:** a static host such as GitHub Pages, Netlify, Cloudflare Pages or a conventional web server can be used. Wix can embed the editor through an iframe when the HTML is hosted at a direct, publicly reachable URL.

**Important:** the standalone HTML is enough for editing. PWA installation and service-worker offline caching require the supporting files and a suitable HTTP/HTTPS host.

---

## What's new in 2.1

Version 2.1 adds more advanced video colour work, masks, tracking, background removal, beat-based editing, noise reduction and more reliable frame-accurate exports.

### Video: colour nodes and grading

- **Serial and parallel colour nodes** let you build a multi-stage colour-correction workflow.
- **Lift, Gamma, Gain and Offset wheels** provide tonal control.
- Additional controls include contrast, saturation, hue, temperature, tint, shadows and highlights.
- An **HSL qualifier** can isolate a colour range.
- Each node can use its own window to limit the correction to a selected area.

### Video: masks, windows and tracking

- Create rectangle, ellipse, polygon and gradient masks.
- Adjust feathering and mask growth.
- Combine mask operations using add, subtract and intersect.
- Edit masks directly on the program monitor.
- Masks and colour-node windows can follow tracked motion.
- The **motion tracker** can follow a detail in a clip. The tracked point can be used to stabilize footage or attach a title or another clip to the tracked position.

### Video: background removal and effects

- Background removal supports border-colour sampling for simpler backgrounds and a clean-plate workflow.
- An AI person cut-out option is available and requires an internet connection.
- New effects include light leaks, bloom, halation, lens flare, sharpen, duotone, tilt-shift, mirror and kaleidoscope.
- Video noise reduction is available.
- The existing histogram, waveform, RGB parade and vectorscope help inspect image levels and colour.

### Video: cut on the beat

- Analyse music to find its tempo and beat positions.
- Cut clips on detected beats.
- Snap existing edit points to the detected beat grid.

### Export and performance improvements

- **Frame-accurate WebM export** renders frames individually with WebCodecs and writes the resulting VP9, VP8 or AV1 video and Opus audio into a WebM file. This avoids relying on real-time screen capture as the normal export path.
- ProRes, 10-bit and 4:4:4 export paths use ffmpeg from a frame-accurate intermediate and include a memory check.
- Where WebGL 2 is available, the program canvas can remain on the graphics card instead of repeatedly reading frames back.
- Preview rendering follows the project's frame rate rather than every screen refresh. This is intended to reduce unnecessary work and improve responsiveness, including in Firefox.
- Browser and hardware support still determine which codecs and export paths are available.

### Audio: noise reduction

- Noise reduction is available in the Audio effects list.
- Noise reduction can also be applied to the audio of a video clip.

---

## Features carried forward from 2.0

### Photo editing and Develop

- The **Develop** panel provides a Lightroom-style workflow with exposure, highlights, shadows, clarity, dehaze, colour mixer, colour grading, local adjustments, a live histogram, presets and Auto.
- **Select by color** (K) selects matching pixels, with tolerance and connected-only options.
- The **Arrange** menu provides alignment and centering tools.
- Rulers and guides can be toggled with `Ctrl` + `R`, with snapping.
- Symbols and a clip-art library provide reusable design elements.
- Healing brush (J) and red-eye removal tools are available.
- Text style changes can be undone, and repeated spaces are preserved when text wraps.

### Video editing and motion graphics

- Create animated titles and lower thirds.
- Build custom motion graphics from shapes and text, then save and load templates.
- Title animations include Slide up, Slide from left, Pop, Wipe, Typewriter and Word by word.
- Set animation timing and an optional coloured accent bar, then preview the animation.
- Load custom TTF, OTF, WOFF or WOFF2 fonts. Fonts loaded in the Photo workspace are also listed in the Video title panel.
- Video and Audio can exchange clip audio: send the used portion of a video clip to the Audio workspace, edit it, then use **File > Send back to video clip** to place the edited audio on the timeline and mute the original clip audio.
- Adobe Premiere `.mogrt` templates are not supported because they require Adobe's own rendering engine.

### Audio production

- Instruments include 11 sounds and 5 drum kits.
- MIDI input and recording are supported where compatible devices and browser permissions are available.
- Video files can be opened directly in the Audio workspace.
- Audio tools include ducking music under speech, removing silence, normalization, bass and treble adjustment, tempo changes and pitch changes.
- Bass and treble shelves support adjustment up to ±15 dB.
- Tempo can be adjusted from 50% to 200% while preserving pitch.
- Pitch can be shifted by -12 to +12 semitones.
- Tone and timing processing creates a local WAV and replaces the selected A1 clip source; undo can restore the previous source. These processing tools work on clips up to five minutes per pass.
- Non-destructive censor markers can insert a 1 kHz bleep or silence. Markers are saved with the project and applied in preview and supported export paths.
- EBU R128 loudness metering includes a live meter and a **Measure mix** workflow. Export loudness normalization is also provided.

### 3D design, animation and game development

- Import 3D assets in GLB and glTF, including Draco-compressed assets, with rig, skeleton and animation controls.
- Additional import formats include OBJ, binary FBX, Collada (`.dae`), 3MF, STL, PLY and OFF.
- Enter mesh edit mode with `Tab`. Select vertices, edges or faces, then move, extrude, delete or separate mesh elements.
- Game development tools let objects use roles such as player, enemy, coin, hazard, goal and moving platform.
- Use **Game > Play test** to test a game.
- Export a game as a standalone HTML file. Touch controls are included.

---

## Creator Hub

Open the Creator Hub using **Creator** in the top bar or `Alt` + `C`.

- **Publish:** choose presets for YouTube, YouTube 4K, Shorts, TikTok, Instagram Reels, Instagram Feed, Instagram Portrait, Facebook, LinkedIn, X and Pinterest. A preset can set sequence dimensions, frame rate, safe zones and export settings. Use **Fill frame** to crop existing clips or **Fit frame** to letterbox them.
- **Captions:** paste or open SRT/VTT subtitles, parse them, preview the cue table and add them as caption clips on V3. Adjust font, size, position, line width, background plate, text and plate colours, bold and shadow. Export captions as SRT.
- **Thumbnail Studio:** capture the current video frame or open an image, add a headline, supporting line and badge, choose a template and platform size, then export PNG or JPG.
- **Teleprompter:** paste a script, start scrolling and adjust speed, text size and mirror mode. `Space` pauses and `Esc` closes it. Screen wake lock is requested where supported by the browser.
- **Audio tools:** duck music under voice, remove silence, normalize, adjust bass and treble, change tempo and pitch, and add bleep or silence censors.
- **Brand kit and watermark:** configure a name, handle, two brand colours and a logo. Watermarks support position, size, opacity, plate and shadow and are composited into the program monitor and supported export paths.
- **Export and codecs:** inspect the browser's reported WebCodecs and MediaRecorder capabilities for formats including H.264, H.265, VP9, AV1, VP8, Opus and AAC, and check for a suitable export format.
- **Memory and recovery:** inspect browser heap, history depth, audio cache, orphaned media and library counts. Manage recovery snapshots, including restoring or deleting them.
- **Embed and PWA:** view an iframe example and postMessage API information, install status and update checks.
- **Settings:** configure mobile layout, accent colour, preview quality, safe zones, compatibility mode and autosave.

---

## Memory management and recovery

- Photo undo history has a configurable depth of 4–60 steps.
- The decoded-audio cache is capped at six entries.
- Unused media Blob URLs are released when possible.
- The Memory panel reports browser heap, history, clip and media-library counts and offers cleanup actions.
- Compatibility mode reduces effects, pixel ratio and expensive styling to help older or lower-memory devices.
- Autosave stores project recovery snapshots in IndexedDB at a configurable interval and on demand with `Ctrl` + `Shift` + `S`.
- A recovery banner can appear on a later visit when a recent snapshot is available.
- The recovery system keeps the last five snapshots. Projects larger than 384 MB are skipped; save those projects as `.studio` files instead.

---

## Progressive Web App and desktop installation

- The app can provide a web manifest with app icons, colours and shortcuts.
- A service worker can cache the application shell for offline use after the app has been opened on a supported HTTP/HTTPS host.
- The interface includes an Install control when the browser supports the install prompt, an update indicator and a standalone layout.
- Firefox installation is handled through the browser menu.
- Offline behaviour depends on the supporting service worker being hosted correctly alongside the editor.

---

## Mobile and tablet

- A touch-friendly bottom action bar provides access to Photo, Video, Audio, 3D, playback, Creator Hub and settings.
- Workspaces including 3D, Resources and What's New remain accessible through the navigation and Settings workspace switcher.
- Side panels can become touch drawers with a dimmed backdrop and close controls.
- Menus, hit targets and safe-area spacing are adjusted for touch screens.
- Touch layout can activate automatically on supported touch devices or be forced on/off in Settings.

---

## Files and deployment

The current upload is a single-file editor named `studio-editor-2_1.html`. The optional PWA deployment may use the following supporting files when they are available in the release package:

| File | Purpose |
| --- | --- |
| `studio-editor-2_1.html` | Main editor application. |
| `index.html` | Optional friendly entry point that opens or forwards to the editor. |
| `manifest.webmanifest` | Optional PWA name, icons, colours and shortcuts. |
| `sw.js` | Optional service worker for offline caching and update handling. |
| PNG app icons | Icons referenced by the web manifest. |
| `wix-embed.html` | Optional example of an iframe and postMessage bridge. |
| `src/` files | Optional development/reference sources; not required to run the standalone HTML. |

The editor HTML can be used on its own. For PWA installation and offline caching, keep the manifest, service worker and any referenced icons at the paths expected by the app and serve them over HTTP or HTTPS. Confirm the final release package's actual filenames before publishing deployment instructions.

---

## Embedding in Wix or another website

1. Host `studio-editor-2_1.html` at a direct HTTPS URL.
2. In Wix, add **Embed > Custom embed > Embed code**.
3. Use an iframe similar to this, replacing the example URL with the real hosted editor URL:

```html
<iframe
  src="https://your-host.example/studio-editor-2_1.html?embed=1"
  title="Studio Editor PRO X"
  style="width:100%;height:720px;border:0;border-radius:12px;overflow:hidden"
  allow="fullscreen; clipboard-write; microphone; camera"
  loading="lazy"></iframe>
```

4. Publish the Wix page and test the editor inside the frame.

Some hosts or iframe configurations may restrict downloads, clipboard access or fullscreen mode. If the embed interface offers **Open standalone**, use it to open the editor in its own tab.

### Embed query parameters

- `?embed=1` enables the compact embedded interface and height reporting.
- `?origin=https://your-site.example` can restrict postMessage communication to the specified parent origin.

### postMessage API

The editor exposes a postMessage interface for integration with a parent page. Messages use the `prox:` command prefix. Replies identify the source as `studio-pro-x` and include version information and the matching request ID where applicable.

Example:

```js
const frame = document.querySelector("iframe").contentWindow;
frame.postMessage({ type: "prox:ping", requestId: "1" }, "https://your-host.example");

window.addEventListener("message", (event) => {
  if (event.data?.source !== "studio-pro-x") return;
  console.log(event.data.type, event.data);
});
```

| Command | Payload | Reply |
| --- | --- | --- |
| `prox:ping` | — | `prox:pong` with version and state |
| `prox:state` | — | `prox:state` |
| `prox:openWorkspace` | `{ workspace }` | `prox:workspace` |
| `prox:openCreator` | `{ panel }` | `prox:creator` |
| `prox:setTheme` | `{ accent }` | `prox:theme` |
| `prox:toast` | `{ text }` | `prox:toast` |
| `prox:loadProject` | `{ buffer }` or `{ data }` | `prox:loaded` |
| `prox:getProject` | — | `prox:project` with `buffer` |
| `prox:frame` | `{ time, format }` | `prox:frame` with `buffer` |
| `prox:export` | — | `prox:export` (opens the export dialog) |

Events can also be emitted without a request, including `prox:ready`, `prox:height`, `prox:captions`, `prox:preset`, `prox:watermark`, `prox:thumbnail`, `prox:panel`, `prox:teleprompter`, `prox:installed`, `prox:projectOpened` and `prox:toast`.

---

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Alt` + `C` | Open or close Creator Hub |
| `Alt` + `P` | Open the teleprompter |
| `Alt` + `M` | Open Memory and recovery |
| `Ctrl` + `Shift` + `S` | Save a recovery snapshot |
| `Space` | Play/pause in Video or start/pause the teleprompter |
| `Esc` | Close menus, drawers and the teleprompter |
| `Ctrl` + `Z` | Undo |
| `Ctrl` + `Y` | Redo |
| `Ctrl` + `R` | Toggle rulers and guides in Photo |

Other original Photo tools and timeline-editing shortcuts remain available. Shortcut behaviour can depend on the active workspace and whether a text field is being edited.

---

## Browser support and compatibility

| Browser | Editing | Export and codecs | Install / offline |
| --- | --- | --- | --- |
| Recent Chrome / Edge | Supported | WebCodecs and MediaRecorder options depend on browser and hardware support; frame-accurate WebM export is available when the required APIs/codecs are supported. | Install prompt may be available; offline requires hosted PWA files. |
| Recent Firefox | Supported | MediaRecorder WebM and WebCodecs where available; codec support varies. | Use the browser's installation options where available; offline requires hosted PWA files. |
| Recent Safari | Supported with platform-dependent limitations | Codec and export support varies by OS and browser version. | Add to Dock / Home Screen options depend on platform; offline requires hosted PWA files. |
| Mobile browsers | Touch-oriented layout | Export capability depends on device, browser and available memory. | Add to Home Screen may be available; offline requires hosted PWA files. |

The editor checks browser capabilities because codec support varies. A format listed in the interface is not guaranteed to be available on every device. Use the Export & codecs panel to inspect the current browser's reported capabilities.

For the best experience, use a current browser and a device with sufficient memory and graphics capability. Large projects, high resolutions, complex effects and long exports can require substantial resources.

---

## Privacy and optional usage statistics

The editor is designed around local browser-based editing. The 2.1 HTML includes an optional usage-statistics feature that is disabled by default when `window.PX_ANALYTICS_URL` is empty. If an operator configures an analytics collector, review the app's consent prompt and the collector's privacy information before enabling it. The AI person cut-out option also requires an internet connection. Do not describe every feature as fully offline.

---

## Tips

- Keep the editor tab visible during real-time MediaRecorder exports; browsers may throttle background tabs.
- Close other resource-heavy tabs before long exports, or enable Compatibility mode.
- Save important work as a project file and use the recovery panel as an additional safeguard.
- Tone and timing processing creates a new WAV in the media library. These tools process up to five minutes per pass; split longer audio before processing.
- Censor markers are non-destructive and can be adjusted or removed. Check the result in preview and in the final export.
- For vertical video, choose the Shorts, TikTok or Reels preset first, then use **Fill frame** or **Fit frame** as appropriate.
- Captions are clips on V3 and can be trimmed or moved like other timeline clips.
- The watermark configuration is stored in the browser. Keep a separate copy of your logo and brand settings if you need to reproduce them on another device.
- Save a `.studio` project before a large or complex editing session.
- AI background removal requires an internet connection; other background-removal modes are available for supported workflows.

---

## Version

**Studio Editor PRO X 2.1**

This document describes the features identified in the supplied 2.1 HTML file. Browser capabilities, optional hosted services and the exact supporting-file package can affect availability.
