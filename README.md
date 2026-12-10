<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Comic Display for KOReader

**Comics that look better on colour e-ink.**<br>
Less ghosting, dark borders and a clock in the corner.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-comic-display?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-comic-display/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-comic-display/releases/latest/download/comicdisplay.koplugin.zip"><img src="docs/download.svg" height="46" alt="Download the ZIP"></a>

[**Install**](#install) · [**Report a problem**](../../issues) · [**Deutsch**](README.de.md)

</div>

---

## What it does

- **Less ghosting.** Fast dithering by default, or a clean second refresh when you need it.
- **Dark borders.** The free border beside dark pages turns black, so they no longer sit in a bright frame.
- **A clock in the corner.** Optional, with battery level if you like.
- **Only for comics.** CBZ, CBR, CB7 and CBT, optionally PDF and DjVu. EPUBs are not affected.
- **Survives updates.** It doesn't change any KOReader files.
- **English and German:** the plugin follows KOReader's language.

<div align="center">

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/menu.png" width="260" alt="Comic Display menu"><br><sub>Comic Display menu</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/refresh.png" width="260" alt="Refresh against ghosting: mode, delay, how often"><br><sub>Refresh against ghosting: mode, delay, how often</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/dark-borders.png" width="260" alt="Dark borders settings"><br><sub>Dark borders settings</sub></td></tr>
</table>

</div>

<details>
<summary><b>Refresh against ghosting</b></summary>

On colour e-ink (for example the Kobo Libra Colour), remnants of the previous page often stay visible in comics, even when KOReader does a full refresh on every page. Comic Display has two ways to deal with that:

- **Fast: automatic dithering** (default, the recommended one): no second refresh. Comic Display switches on the screen's colour mode when you turn the page (like KOReader's "Dithering" switch), following the automatic settings below. Fastest, very slight ghosting may remain. You don't need KOReader's dithering switch.
- **Clean: two refreshes** (kept for when you really need it): a **second** full refresh follows as soon as the new page is drawn. Cleanest, but the screen flashes twice. When you turn pages quickly, a pending refresh is dropped, only the page you stop on gets refreshed.

Settings for both modes:

- **Automatic: only colourful pages (experimental)** (default: on). Experimental, like all automatic options here: it guesses from colour and brightness. Ghosting is mainly visible on colourful pages. The next page is checked in the background as soon as KOReader has preloaded it.
- **Also dark black-and-white pages (experimental)** (default: off). For gloomy black-and-white comics.

Only for the clean mode:

- **Delay:** 0.3 s by default. Try "immediately": if the page is clean with it, that's the fastest option. If ghosting remains, increase the delay. A short pause always stays: KOReader draws the new page first, only then can the second refresh follow.
- **Turbo** (only with "immediately", experimental): the new page is first drawn in KOReader's fastest mode, the clean full refresh follows right after.
- **How often:** every page (default), or only every 2nd, 3rd or 5th page.

Tip for the clean mode: you can set KOReader's own "full refresh on every page" back to a normal value, for example every 6 pages, so the screen flashes once per page instead of twice.

</details>

<details>
<summary><b>Dark borders</b></summary>

- **Automatic: only dark pages (experimental)** (default: on). The border turns black when the page itself has a dark edge or the picture reaches the edge (night scenes, black gutters). With a white edge only when the whole page is very dark. Light pages keep their light border. A small buffer stops it from switching back and forth between similar pages.
- Turn the automatic mode off to have black borders on every page.
- In night mode Comic Display stays out of the way.

</details>

<details>
<summary><b>Settings</b></summary>

Open a comic, then go to: top menu → tools icon (wrench) → **Comic Display** (near the top).

- **Refresh against ghosting: fast ▸** with the mode (fast or clean) and all refresh settings
- **Dark borders: on ▸** with its own settings
- **Clock in the corner:** time, optionally with battery, in a corner of the page (corner, size, and style: box, black outline or white outline). Off by default. Works with ZenOS 4.3 too.
- **Also for PDF and DjVu** (for both)

Each part ends with **"How does it work?"**, a short explanation. Long-press an entry for its help text.

</details>

<details>
<summary><b>More screenshots</b></summary>

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/refresh-help.png" width="260" alt="Help text: fast versus clean refresh, delay, turbo"><br><sub>Help text: fast versus clean refresh, delay, turbo</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/dark-borders-help.png" width="260" alt="Help text: black borders, automatic mode"><br><sub>Help text: black borders, automatic mode</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/clock-settings.png" width="260" alt="Clock in the corner: battery, corner, style, size"><br><sub>Clock in the corner: battery, corner, style, size</sub></td></tr>
</table>

</details>

## Install

1. [**Download the ZIP**](https://github.com/Akrota/koreader-comic-display/releases/latest/download/comicdisplay.koplugin.zip) and unpack it. Older versions are under [Releases](../../releases).
2. Copy the folder **`comicdisplay.koplugin`** to KOReader's `plugins` folder. On a Kobo, that is `.adds/koreader/plugins/`.
3. Restart KOReader.

<details>
<summary><b>Works well with</b></summary>

- [Comic Panel Zoom](https://github.com/Akrota/koreader-comic-panel-zoom): has its own refresh on panel change.
- [Comic Dual Page](https://github.com/Akrota/koreader-comic-dual-page): two pages side by side in landscape.

</details>

## More KOReader plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tone curve for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-by-panel view (fork of JorgeTheFox's plugin)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Double pages with detection (fork of KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Convert comics, PDF and EPUB to CBZ on the device</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic folders to series with volume numbers</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive as a cloud library</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoiler-free AI recap for books</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Guitar tabs and chords for e-ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>Keep Wi-Fi on while charging</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Gesture for the ZenOS page browser</td></tr>
</table>

## Tested on

Kobo Libra Colour with KOReader 2026.07.1 (also with ZenOS).

## Who made this

The code was written entirely by **Claude**, an AI by Anthropic (in Claude Code). The owner of this repository came up with the idea, tested the plugin on a Kobo and gave feedback, but did not write the code.

There is no warranty and no guaranteed support. Bug reports are welcome as [issues](../../issues). Please attach `crash.log` from the KOReader folder.

## License

[MIT](LICENSE)

---

<details>
<summary><b>Deutsche Beschreibung</b></summary>

Ein KOReader-Plugin, mit dem Comics auf Farb-E-Ink besser aussehen. Es macht zwei Dinge, jedes mit eigenen Einstellungen:

- **Refresh gegen Ghosting:** Standardmäßig schaltet Comic Display beim Umblättern den Farbmodus des Bildschirms ein (schnell). Ein zweiter Voll-Refresh steht bereit, falls du ihn brauchst (sauber).
- **Dunkle Ränder:** Füllt eine Seite den Bildschirm nicht ganz, wird der freie Rand daneben schwarz statt hell. So stehen dunkle Seiten nicht in einem hellen Rahmen.

Beide teilen sich einen kurzen Blick auf jede Seite (Helligkeit, Farbe, Rand), die Seite wird also nur einmal gemessen.

- Es ändert keine KOReader-Dateien und übersteht deshalb Updates.
- Es wirkt nur bei Comics (CBZ, CBR, CB7, CBT). PDF und DjVu lassen sich zuschalten, EPUBs bleiben unberührt.

Die ausführliche deutsche Anleitung steht in der [README.de.md](README.de.md).

</details>
