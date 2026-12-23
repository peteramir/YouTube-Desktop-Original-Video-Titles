# YouTube Desktop Original Video Titles

See video titles in the language the creator used, even when YouTube shows you a translation. Works on the **Home feed** and **search results**, including Shorts and new videos that load as you scroll.

Channel pages, playlists, subscriptions, and watch pages stay unchanged. Your YouTube language settings, audio tracks, and subtitles stay the same too.

Before

<img src="https://github.com/peteramir/YouTube-Desktop-Original-Video-Titles/blob/main/Before.png" alt="Before">

After

<img src="https://github.com/peteramir/YouTube-Desktop-Original-Video-Titles/blob/main/After.png" alt="After">

## How it works

The userscript and Chrome extension use the same JavaScript. When a video card loads, the script reads the video ID from its link and asks YouTube’s oEmbed endpoint for the title. If the returned title differs, the script updates the card and its tooltip.

**Each new video ID can trigger an extra request to YouTube**, even if the title is already in its original language. The script keeps up to 1,000 titles in memory in the current tab, so a video you saw on Home can reuse its title in search results. It runs up to two requests at a time and cancels outstanding requests when you leave both supported pages.

The title you see depends on what YouTube returns. If the lookup fails or YouTube returns the same translation, the card keeps its existing title. No third-party translation service or analytics is involved.

## Installation

Choose **one** option and refresh your open YouTube tabs.

### Option 1 · Userscript (recommended)

[**Install the userscript from Greasy Fork**](https://update.greasyfork.org/scripts/612101/YouTube%20Desktop%20%E2%80%93%20Disable%20Automatic%20Video%20Title%20Translation%20%28Home%20%20Search%29.user.js)

Install a userscript manager such as [Tampermonkey](https://www.tampermonkey.net/), open the link above, and confirm installation.

For **automatic updates**, enable update checks in your userscript manager.

### Option 2 · Chrome extension (Manifest V3)

[**Download the Chrome extension from GitHub Releases**](https://github.com/peteramir/YouTube-Desktop-Original-Video-Titles/releases/tag/Release)

1. Under **Assets**, download the extension ZIP and extract it.
2. Open `chrome://extensions` in Chrome or `brave://extensions` in Brave.
3. Enable **Developer mode**, click **Load unpacked**, and select the extracted folder containing `manifest.json`.

**Manual updates are required.** Download the latest extension ZIP from the release page above, replace the files in the same folder, click **Reload** on the extension card, and refresh YouTube.

The extension uses a content script and has no background service worker.

## 📺 Watch YouTube on a Samsung TV?

I first built the option to disable automatic title translation for [**my TizenTube fork for Samsung TVs**](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0) and later brought it to desktop. The fork works with YouTube’s TV interface (Leanback), and I tested it on **Samsung Tizen 4.0**.

On TV, you can also display full video titles so you can read longer titles without opening each video.

The fork also lets you watch without ads, skip 10 seconds with one press of the remote, resume after an accidental exit, and follow English and Arabic subtitles word by word.

[**Explore the TV features and installation guide →**](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0)

## My other repos

- [An alternative Youtube app for Samsung TVs Ad-free](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0)

- [Youtube Desktop Playlist Grid](https://github.com/peteramir/YouTube-Desktop-Playlist-Grid)

- [YouTube Desktop Word by Word Subtitles](https://github.com/peteramir/YouTube-Desktop-Word-by-Word-Subtitles)

- [Youtube Desktop Premium Logo](https://github.com/peteramir/YouTube-Desktop-Premium-Logo)

## ⚠️ Disclaimer

This independent, open-source project has no affiliation with Google or YouTube. Neither company endorses or sponsors it.

Title changes are local to your browser. They never edit the creator’s published video metadata.

All trademarks and logos belong to their respective owners.

## License

The original code is available under the [MIT License](./LICENSE).
