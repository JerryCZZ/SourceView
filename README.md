<h1 align="center">
  <img src="icons/m/icon128.png" width="72" alt=""><br>
  SourceView
</h1>

<p align="center">
  Find the video a page is playing and watch it in a clean, fast player — with subtitles, AI translation and Picture-in-Picture.
</p>

<p align="center">
  <img src="docs/screenshots/player.png" alt="SourceView player with subtitles" width="860">
</p>

SourceView is a browser extension for Brave, Chrome and other Chromium browsers. It detects the HLS, DASH and MP4 streams a page loads and plays them in its own player. The player can replace the page's player in place or open in a separate tab. You get the same controls, subtitles and shortcuts on every site.

## Features

**Player**
- Plays HLS (`.m3u8`), DASH (`.mpd`) and MP4 sources detected on the current tab.
- Replaces the page's player in place or opens in its own tab (<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>).
- Loads nothing until you press play, so pinned tabs stay light.
- Quality, audio track and playback speed (0.5–2×) selection.
- Picture-in-Picture that keeps your subtitles.
- Remembers where you stopped and your volume on each site.
- Skips ±5 s and ±90 s, plus a full set of keyboard shortcuts (press <kbd>K</kbd> in the player for the list).

**Subtitles**
- Picks up subtitles the page loads, or lets you open your own SRT/VTT files with automatic encoding detection.
- Adjustable size, color, outline or background box, position and timing.
- AI translation with Claude or DeepL using your own API key. Translations are cached, so you only pay for them once.

**Extension window**
- Lists the videos and subtitle languages found on the page; click one to play it directly.
- Per-site switches for capturing, blocking pop-up ads, opening the player automatically and autoplay.
- Manages saved positions, translations and volumes.
- Accent color of your choice, Czech and English interface, and backup and restore of all settings.

## Screenshots

<table>
  <tr>
    <td><img src="docs/screenshots/player-settings.png" alt="Player settings menu"></td>
    <td><img src="docs/screenshots/player-subtitles.png" alt="Subtitle menu"></td>
  </tr>
  <tr>
    <td align="center">Settings: quality, audio, source and speed</td>
    <td align="center">Subtitles: tracks, timing, look and translation</td>
  </tr>
</table>

<table>
  <tr>
    <td><img src="docs/screenshots/popup.png" alt="Extension window with captured videos" width="260"></td>
    <td><img src="docs/screenshots/popup-color.png" alt="Accent color picker" width="260"></td>
    <td><img src="docs/screenshots/popup-translate.png" alt="AI translation settings" width="260"></td>
  </tr>
  <tr>
    <td align="center">Captured videos</td>
    <td align="center">Accent color</td>
    <td align="center">AI translation</td>
  </tr>
</table>

## Installation

SourceView is not in the Chrome Web Store. You install it as an unpacked extension.

### Option A: ready-made package

1. Download the latest ZIP from [Releases](../../releases/latest).
2. Unzip it into a folder you will keep (the browser loads the extension from there).
3. Open the extensions page: `brave://extensions`, `chrome://extensions` or `edge://extensions`.
4. Turn on **Developer mode**.
5. Click **Load unpacked** and select the folder that contains `manifest.json`.

### Option B: from source

1. Click **Code → Download ZIP** (or clone the repository) and unzip it.
2. Download the two player libraries into the `lib` folder, keeping these exact file names:

   | Library | Purpose | Save as |
   |---|---|---|
   | [hls.js](https://cdn.jsdelivr.net/npm/hls.js@1/dist/hls.min.js) | HLS streams (`.m3u8`), needed on most sites | `lib/hls.min.js` |
   | [dash.js 4.7.4](https://cdn.jsdelivr.net/npm/dashjs@4.7.4/dist/dash.all.min.js) | DASH streams (`.mpd`), optional | `lib/dash.all.min.js` |

3. Continue with steps 3–5 of Option A.

### Updating

Replace the files in the extension folder with the new version, then click the reload icon on SourceView's card on the extensions page.

### AI translation (optional)

Open the extension window, go to **Translation**, choose Claude or DeepL and paste your API key. The **Where do I get a key?** link takes you to the right page. The key is stored only in your browser.

## How to use

1. Open a page with a video and start playing it, so SourceView can capture the source.
2. Click the SourceView icon and press **Replace player**, or use <kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd>.
3. If the page offers several sources, pick one in the extension window or in the player's settings.

## Privacy

SourceView has no servers and collects no data. Settings, positions and translations stay in your browser's local storage. Subtitle text is sent only to the translation service you choose (Anthropic or DeepL), and only when you ask for a translation.

SourceView only plays streams that the page itself loads. It does not host or download content. Please respect each site's terms and the rights of content owners.

## License and credits

SourceView: license to be added (see `LICENSE`).

SourceView uses these open-source libraries:

- [hls.js](https://github.com/video-dev/hls.js) by video-dev, licensed under the [Apache License 2.0](https://github.com/video-dev/hls.js/blob/master/LICENSE).
- [dash.js](https://github.com/Dash-Industry-Forum/dash.js) by the DASH Industry Forum, licensed under the [BSD 3-Clause License](https://github.com/Dash-Industry-Forum/dash.js/blob/development/LICENSE.md).

Claude is a trademark of Anthropic. DeepL is a trademark of DeepL SE. SourceView is not affiliated with either company.
