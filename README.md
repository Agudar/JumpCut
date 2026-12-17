<p align="center">
  <img src="docs/images/icon.png" width="104" alt="Jumpcut icon: an open-mouthed cat on green">
</p>

<h1 align="center">Jumpcut</h1>

<p align="center">
  A video editor for Windows where Claude makes the first cut and you fine-tune it.<br>
  <a href="https://github.com/Agudar/JumpCut/releases/latest"><b>Download the latest version</b></a> · Windows 10 / 11 (64-bit)
</p>

![Jumpcut editing a vlog: the media bin, the preview with a location label, the label's properties and a multi-track timeline](docs/images/editor.png)

## How it works

1. **Bring your footage.** Import the videos and photos from your phone or camera. Jumpcut links them where
   they are; nothing is copied.
2. **Claude makes the first cut.** Select the clips, press **Make the cut** and pick a length (about 1, 3, 5
   or 10 minutes, or free). Claude transcribes the clips, picks the moments, builds a hook, cuts tight and
   adds location labels and subtitles.
3. **You fine-tune it.** Trim and move things on the timeline, change anything in the properties panel.
4. **Leave notes, Claude applies them.** Press **M** on the timeline or **P** on the picture and write what
   you want ("shorten here", "this label should say…"). Claude works through the notes and answers each one.
5. **Export for YouTube.** An HDR master, an SDR copy and an SRT subtitle file in one go.

Claude’s changes go into the undo history like your own, so you can always go back.

## Made with Jumpcut

<table>
  <tr>
    <td><img src="docs/images/frame-label.jpg" alt="A frame with a location label: Fen ve Teknoloji Lisesi, 22:30"></td>
    <td><img src="docs/images/frame-print.jpg" alt="A frame with a location label and a photo print in the corner"></td>
    <td><img src="docs/images/frame-ending.jpg" alt="The last frame: a photo print with a sticker and a handwritten caption, and a closing title"></td>
  </tr>
  <tr>
    <td align="center">Location labels with the time</td>
    <td align="center">Photo prints over the video</td>
    <td align="center">Titles, prints and stickers</td>
  </tr>
</table>

These frames are rendered by Jumpcut itself, exactly as they appear in the exported video.

## Features

### Transcript and subtitles

![The transcript panel next to the preview, with the clip's properties on the right](docs/images/transcript.png)

- Speech recognition runs on your own computer with **Whisper large-v3**, fast on NVIDIA graphics cards.
- The transcript shows which words made it into the edit and which were cut out. Double-click a word to
  correct a mishearing.
- Subtitles are timed word by word and exported as an **SRT** file, the way YouTube wants them. Burning
  them into the picture is optional.

### Labels, titles and prints

![The label library with a preview, and the labels used in the project](docs/images/labels.png)

- **Location labels** in the style of an iOS notification (Liquid Glass): the place, the time and a soft
  notification sound.
- **Titles** with pop, rise, zoom and fade animations, two-tone emphasis and outlines.
- **Photo prints** with stickers and handwritten captions, and **screenshots** that freeze a moment.
- **Blur** boxes that follow what they cover, and **censor** bleeps.
- Everything placed over the video stays attached to its moment when you trim or reorder the clips.

### Editing

- A magnetic main track with B-roll lanes, snapping, ripple trims and split.
- Zoom and pan keyframes (Ken Burns in one click), crop, rotation, rounded corners, speed.
- **Properties panel:** every setting of the selected items, for several items at once.
  **Shift + right-click** copies a property, **Shift + left-click** pastes it into another field, as in
  Unreal Engine.
- Photo clips can swap their photo: pick another one, or drag it onto the Photo field from the media bin.

### Sound

- Music ducks under speech by itself.
- Loudness is brought to **−14 LUFS**, the level YouTube plays at.
- A sound-effects library, volume keyframes and fades.

### Export

<p align="center">
  <img src="docs/images/export.png" width="600" alt="The export dialog with the YouTube preset: an HDR file, an SDR file and an SRT file">
</p>

- **YouTube:** an HDR master (HEVC 10-bit, HLG, BT.2020), an SDR copy (H.264, BT.709) and the SRT file.
- The SDR copy has two looks: **Vivid + sharp**, which keeps the detail of windows, sky and lights in HDR
  footage, or **Classic**.
- Encoded in one pass from the camera files. **Quick draft** makes a 720p version for a fast look.

### Claude

- The **Claude** panel: talk about the edit and ask for changes. Claude edits the project through
  Jumpcut's `jumpcut` command line, and you watch the changes appear on the timeline.
- Effort from Low to Highest: more thinking for bigger jobs.

## Requirements

| | |
|---|---|
| **Windows** | Windows 10 or 11, 64-bit |
| **FFmpeg** | Downloaded on first start (about 110 MB) to `%LOCALAPPDATA%\Programs\FFmpeg` and kept up to date. Other apps that use the same folder share it. |
| **Transcripts** (optional) | Whisper, installed from the app when you want it: about 4.7 GB with the libraries for an NVIDIA graphics card, about 3.2 GB without (it then runs on the processor, more slowly). Goes to `%LOCALAPPDATA%\Programs\Whisper`. |
| **Claude** (optional) | [Claude Code](https://claude.com/claude-code) (the app can install it) and your own Anthropic API key from [platform.claude.com](https://platform.claude.com/keys/api-keys), added in **Settings › Claude**. Anthropic bills its use per token. |

## Install

1. Download `Jumpcut-Setup-<version>.exe` from the [latest release](https://github.com/Agudar/JumpCut/releases/latest).
2. Run it. The installer is not code-signed, so Windows SmartScreen may warn: choose **More info › Run anyway**.
3. On its first start Jumpcut downloads FFmpeg, then you can make your first project.

**Updates:** Jumpcut checks this repository and tells you when a new version is out. **Update** closes the
app and opens the new version.

**Uninstalling** leaves FFmpeg and Whisper in `%LOCALAPPDATA%\Programs`, because other apps may use them.

## Where your things are

- Projects, the sound library, the cache and the settings are in `%USERPROFILE%\Jumpcut`. Your footage is
  linked, never copied or changed.
- **Upgrading from 0.2.x:** the first start moves the old Turkish-named folders (Projeler, Kutuphane,
  Onbellek, ayarlar.json) to their new names and updates the paths inside the projects.

## Language

Turkish (the default) and English: **Settings › General › Language**.

## Privacy

Your footage stays on your computer: editing, transcription and export all run locally. The Claude features
send what Claude reads (the project, transcripts and the frames it looks at) to Anthropic's API under your
key.

## Versions

What changed in each version is in the [releases](https://github.com/Agudar/JumpCut/releases). The source
code is private; this repository holds the releases the app updates from.

---

Made by [Agudar](https://github.com/Agudar). The screenshots and frames are from a vlog about Game Jam Trabzon
2026, edited in Jumpcut.
