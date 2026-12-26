
<p align="center">
  <img src="docs/icon.png" width="84" alt="SourceView icon">
</p>

<p align="center">
  <a href="https://github.com/JerryCZZ/SourceView/releases/latest">
    <img src="https://img.shields.io/github/v/release/JerryCZZ/SourceView" alt="Latest Release">
  </a>
  <a href="https://github.com/JerryCZZ/SourceView/issues">
    <img src="https://img.shields.io/github/issues/JerryCZZ/SourceView?style=flat" alt="Issues">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/license/JerryCZZ/SourceView?style=flat">
  <img src="https://img.shields.io/github/last-commit/JerryCZZ/SourceView?style=flat">
</p>
<h1 align="center">SourceView</h1>

<p align="center">
  <a href="https://github.com/JerryCZZ/SourceView/issues">Issue Report</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://github.com/JerryCZZ/SourceView/issues">Feature Suggestion</a>
</p>

<p align="center">
  For issue use <strong>BUG</strong> label and for feature suggestion use <strong>Feature suggestion</strong> label.
</p>

<a href ="https://github.com/JerryCZZ/SourceView#work-in-progress">WIP</a> | <a href="https://github.com/JerryCZZ/SourceView#installation">Installation</a> | <a href="https://github.com/JerryCZZ/SourceView#privacy">Privacy</a> | 

<p align="center">
  <a href="https://github.com/JerryCZZ/SourceView/releases/latest">
    <img src="https://images.icon-icons.com/3053/PNG/512/google_chrome_macos_bigsur_icon_190133.png" width="62" alt="Chrome icon">
  </a>
  <a href="https://jerryczz.github.io/SourceView/sourceview-2.56.3.xpi">
    <img src="https://images.icon-icons.com/3053/PNG/512/firefox_macos_bigsur_icon_190172.png" width="62" alt="Firefox icon">
  </a>
  <img src="https://images.icon-icons.com/3053/PNG/512/opera_macos_bigsur_icon_189868.png" width="62" alt="Opera icon">
  <img src="https://images.icon-icons.com/3053/PNG/512/microsoft_edge_macos_bigsur_icon_189983.png" width="62" alt="Edge icon">
</p>

<p align="center">
  <img src="docs/screenshots/player.jpg" alt="SourceView player playing Sintel with subtitles" width="100%">
</p>

I made SourceView for sites where the video itself is fine, but everything around it isn't: every click on the player opens two ad tabs, the player loses your position after a refresh, and the subtitles can't be resized. SourceView picks up the stream the page is loading (HLS, DASH or MP4) and plays it in its own player, either in place of the original one or in a separate tab.

It runs in Firefox and in Chromium browsers (Brave, Chrome, Edge). It doesn't work with DRM-protected services like Netflix or Disney+, and it isn't meant to.

<p align="center">
  <img src="docs/screenshots/demo.webp" alt="Replacing a page's player with SourceView" width="100%">
</p>

## What it does

### Player

- Replaces the page's player right where it was, or opens the video in its own tab. One click in the toolbar or <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>.
- Remembers where you stopped and offers to continue next time. The Memory tab lists what you're in the middle of.
- Quality, audio track and speed, picture-in-picture with subtitles, volume remembered per site.
- Night audio mode that keeps dialogue audible, and a fill mode that crops black bars.
- Media keys work, and Windows shows the title and poster in its media overlay.
- If a video link expires, the player quietly gets a fresh one from the page.

### Subtitles

- Uses the subtitles the page loads, or your own `.srt`/`.vtt` (just drop the file on the player).
- Size, color, outline, background and position. Drag them with the mouse if they cover something.
- Timing fix with <kbd>G</kbd>/<kbd>H</kbd> and frame-rate conversion.
- AI translation through Claude or DeepL with your own API key. Translations are saved, so you pay for each one only once.

### Skipping openings

- For anime, it looks up the opening, ending, recap and preview on AniSkip (and Anime Skip, if you add a Client ID).
- The parts show up in color on the timeline and a Skip button appears when one starts. Skipping can also be automatic.
- It's switched on per site, so it stays out of the way everywhere else.

### Pages that fight back

- Blocks the ad windows and tabs a page opens when you click. Sign-in pop-ups from Google, Apple or Microsoft still work.
- A diagnostics page for when the player doesn't work somewhere. It writes an anonymous report you can send me.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/skip-opening.jpg" alt="Skip opening button"></td>
    <td width="50%"><img src="docs/screenshots/player-settings.jpg" alt="Player settings menu"></td>
  </tr>
  <tr>
    <td align="center"><sub>Skip button and colored parts on the timeline</sub></td>
    <td align="center"><sub>Quality, opening skipping, speed and audio</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/player-subtitles.jpg" alt="Subtitles menu"></td>
    <td width="50%"><img src="docs/screenshots/diagnostics.png" alt="Diagnostics page"></td>
  </tr>
  <tr>
    <td align="center"><sub>Subtitles and AI translation</sub></td>
    <td align="center"><sub>Diagnostics</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/popup-page.png" alt="Extension window, Page tab" width="270"></td>
    <td width="33%"><img src="docs/screenshots/popup-memory.png" alt="Extension window, Memory tab" width="270"></td>
    <td width="33%"><img src="docs/screenshots/popup-settings.png" alt="Extension window, Settings" width="270"></td>
  </tr>
  <tr>
    <td align="center"><sub>Captured videos and per-site switches</sub></td>
    <td align="center"><sub>Continue watching</sub></td>
    <td align="center"><sub>Accent color and opening skipping</sub></td>
  </tr>
</table>

## Work in progress:

- Reworking the system for skipping intros, outros, etc

- Skipping will no longer be limited to anime and will expand to TV shows / movies

- Publishing extension for Firefox, Opera and Edge

## Installation

SourceView isn't in the Chrome Web Store or listed on addons.mozilla.org, so you install it from here.

### Firefox (140 or newer)

Open [sourceview-2.55.2.xpi](https://jerryczz.github.io/SourceView/sourceview-2.56.3.xpi) in Firefox and confirm the installation. The file is signed by Mozilla.

After that, Firefox updates SourceView by itself, usually within a day of a new version. To check right away, go to `about:addons`, click the gear and choose **Check for Updates**.

### Brave, Chrome, Edge

1. Download the ZIP from the [latest release](../../releases/latest) and unzip it somewhere it can stay. The browser loads the extension from that folder, so don't delete it.
2. Open `brave://extensions` (or `chrome://extensions`, `edge://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and pick the folder with `manifest.json` in it.

Chromium browsers don't update extensions installed this way. For a new version, unzip it over the old folder and click the reload arrow on the SourceView card. Your settings stay.

## Using it

1. Open a page with a video and start it, so SourceView can see the stream.
2. Click the SourceView icon and **Replace player**, or press <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>.
3. If the page loaded more than one video, pick the right one in the extension window.

On sites you visit often, turn on **Replace player automatically** in the extension window and skip step 2.

### Keyboard shortcuts in the player

| Key | Action |
|---|---|
| <kbd>Space</kbd> | Play / pause |
| <kbd>←</kbd> <kbd>→</kbd> | Back / forward 5 s |
| <kbd>A</kbd> <kbd>D</kbd> | Back / forward 90 s |
| <kbd>↑</kbd> <kbd>↓</kbd> | Volume |
| <kbd>Shift</kbd>+<kbd>,</kbd> <kbd>Shift</kbd>+<kbd>.</kbd> | Slower / faster |
| <kbd>F</kbd> | Fullscreen |
| <kbd>P</kbd> | Picture-in-picture |
| <kbd>Z</kbd> | Fill screen |
| <kbd>N</kbd> | Night audio mode |
| <kbd>I</kbd> | Stream statistics |
| <kbd>G</kbd> <kbd>H</kbd> | Shift subtitles by 100 ms |
| <kbd>K</kbd> | List of shortcuts |

### Optional keys

None of these are needed for normal playback.

- **AI translation:** a Claude API key (Claude Console) or a DeepL API key (the free plan works). Paste it on the **Translation** tab and click **Test key**.
- **Anime Skip:** a free Client ID from anime-skip.com adds a second source of opening times. Without it, only AniSkip is used.

The **Keys and IDs** section in the extension's help (the **?** button) walks through getting each one.

## Privacy

There's no SourceView server and nothing is collected. Settings, saved positions, translations and API keys stay in your browser.

The extension only communicates to:
- the video sites themselves,
- Anthropic or DeepL, and only with subtitle text you asked to translate,
- AniList, AniSkip and Anime Skip, and only the anime title and episode number, on sites where opening skipping is on.

SourceView plays only what the page already loads. It doesn't download or host anything. Please respect each site's terms and the rights of whoever made the video.

## Credits

- [hls.js](https://github.com/video-dev/hls.js), Apache License 2.0
- [dash.js](https://github.com/Dash-Industry-Forum/dash.js), BSD 3-Clause License
- Opening times from [AniSkip](https://aniskip.com) and [Anime Skip](https://anime-skip.com), anime lookup through [AniList](https://anilist.co)

The video in the screenshots is [Sintel](https://durian.blender.org), © copyright Blender Foundation, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The subtitles in the screenshots are made up for the demo.

Claude is a trademark of Anthropic. DeepL is a trademark of DeepL SE. SourceView isn't affiliated with either.

## License

Copyright (C) 2026 JerryCZZ

SourceView is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or any later version. It comes with no warranty. See [LICENSE](LICENSE) for the full text.

hls.js and dash.js in the `lib` folder keep their own licenses (Apache 2.0 and BSD 3-Clause).
