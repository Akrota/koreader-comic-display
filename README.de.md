<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Comic Display für KOReader

**Comics, die auf Farb-E-Ink besser aussehen.**<br>
Weniger Ghosting, dunkle Ränder und eine Uhr in der Ecke.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-comic-display?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-comic-display/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-comic-display/releases/latest/download/comicdisplay.koplugin.zip"><img src="docs/download-de.svg" height="46" alt="ZIP herunterladen"></a>

[**Installieren**](#installieren) · [**Problem melden**](../../issues) · [**English**](README.md)

</div>

---

## Was es macht

- **Weniger Ghosting.** Standardmäßig schnelles Dithering, bei Bedarf ein sauberer zweiter Refresh.
- **Dunkle Ränder.** Der freie Rand neben dunklen Seiten wird schwarz, statt hell zu leuchten.
- **Uhr in der Ecke.** Auf Wunsch, auch mit Akkustand.
- **Nur für Comics.** CBZ, CBR, CB7 und CBT, auf Wunsch auch PDF und DjVu. EPUBs bleiben unberührt.
- **Übersteht Updates.** Es ändert keine KOReader-Dateien.
- **Deutsch und Englisch:** das Plugin richtet sich nach der Sprache von KOReader.

<div align="center">

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/menu.png" width="260" alt="Comic-Display-Menü"><br><sub>Comic-Display-Menü</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/refresh.png" width="260" alt="Refresh gegen Ghosting: Modus, Verzögerung, wie oft"><br><sub>Refresh gegen Ghosting: Modus, Verzögerung, wie oft</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/dark-borders.png" width="260" alt="Einstellungen für dunkle Ränder"><br><sub>Einstellungen für dunkle Ränder</sub></td></tr>
</table>

<sub>Die Bilder zeigen die englische Oberfläche. In einem deutschen KOReader sind die Texte deutsch.</sub>

</div>

<details>
<summary><b>Refresh gegen Ghosting</b></summary>

Auf Farb-E-Ink (zum Beispiel Kobo Libra Colour) bleiben bei Comics oft Reste der vorigen Seite sichtbar, selbst wenn KOReader bei jeder Seite voll auffrischt. Comic Display hat zwei Wege dagegen:

- **Schnell: Dithering automatisch** (Standard, die empfohlene Einstellung): kein zweiter Refresh. Comic Display schaltet beim Umblättern den Farbmodus des Bildschirms ein (wie KOReaders Schalter „Dithering“), passend zu den Automatik-Einstellungen unten. Am schnellsten, ganz leichtes Ghosting kann bleiben. KOReaders Dithering-Schalter brauchst du nicht.
- **Sauber: zwei Refreshes** (nur noch da, falls du ihn wirklich mal brauchst): Gleich nach dem Zeichnen der neuen Seite folgt ein **zweiter** Voll-Refresh. Am saubersten, der Bildschirm blitzt aber zweimal. Blätterst du schnell weiter, wird nur die Seite aufgefrischt, auf der du stehen bleibst.

Einstellungen für beide Modi:

- **Automatik: nur farbige Seiten (experimentell)** (Standard: an). Experimentell wie alle Automatiken hier: Sie schätzt nach Farbe und Helligkeit. Ghosting sieht man vor allem auf farbigen Seiten. Die nächste Seite wird im Hintergrund geprüft, sobald KOReader sie vorgeladen hat.
- **Auch dunkle Schwarzweiß-Seiten (experimentell)** (Standard: aus). Für düstere Schwarzweiß-Comics.

Nur für den Modus „Sauber“:

- **Verzögerung:** standardmäßig 0,3 s. Probier „sofort“: Ist die Seite damit sauber, ist das am schnellsten. Bleibt Ghosting, die Verzögerung erhöhen. Eine kurze Pause bleibt immer: KOReader zeichnet erst die neue Seite, dann kann der zweite Refresh folgen.
- **Turbo** (nur mit „sofort“, experimentell): Die neue Seite wird zuerst im schnellsten Modus von KOReader gezeichnet, der saubere Voll-Refresh folgt gleich danach.
- **Wie oft:** bei jeder Seite (Standard) oder nur jede 2., 3. oder 5. Seite.

Tipp für „Sauber“: KOReaders eigenes „Voll-Refresh bei jeder Seite“ kannst du wieder auf einen normalen Wert stellen, zum Beispiel alle 6 Seiten, dann blitzt der Bildschirm einmal pro Seite statt zweimal.

</details>

<details>
<summary><b>Dunkle Ränder</b></summary>

- **Automatisch: nur dunkle Seiten (experimentell)** (Standard: an). Der Rand wird schwarz, wenn die Seite selbst einen dunklen Rand hat oder das Bild bis an den Rand geht (Nachtszenen, schwarze Stege). Bei weißem Seitenrand nur, wenn die ganze Seite sehr dunkel ist. Helle Seiten behalten ihren hellen Rand. Eine kleine Pufferzone verhindert, dass es zwischen ähnlichen Seiten hin- und herspringt.
- Ohne Automatik sind die Ränder auf jeder Seite schwarz.
- Im Nachtmodus hält sich Comic Display heraus.

</details>

<details>
<summary><b>Einstellungen</b></summary>

Einen Comic öffnen, dann: oberes Menü → Werkzeug-Symbol → **Comic Display** (weit oben).

- **Refresh gegen Ghosting: schnell ▸** mit dem Modus (schnell oder sauber) und allen Refresh-Einstellungen
- **Dunkle Ränder: an ▸** mit eigenen Einstellungen
- **Uhrzeit in der Ecke:** Zeit, auf Wunsch mit Akku, in einer Ecke der Seite (Ecke, Größe und Stil: Kasten, schwarzer oder weißer Umriss). Ab Werk aus. Funktioniert auch mit ZenOS 4.3.
- **Auch bei PDF und DjVu** (für beides)

Jeder Bereich endet mit **„Wie funktioniert das?“**, einer kurzen Erklärung. Langes Drücken auf einen Eintrag zeigt seinen Hilfetext.

</details>

<details>
<summary><b>Weitere Bildschirmfotos</b></summary>

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/refresh-help.png" width="260" alt="Hilfetext: schneller gegen sauberer Refresh, Verzögerung, Turbo"><br><sub>Hilfetext: schneller gegen sauberer Refresh, Verzögerung, Turbo</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/dark-borders-help.png" width="260" alt="Hilfetext: schwarze Ränder, Automatik"><br><sub>Hilfetext: schwarze Ränder, Automatik</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/clock-settings.png" width="260" alt="Uhrzeit in der Ecke: Akku, Ecke, Stil, Größe"><br><sub>Uhrzeit in der Ecke: Akku, Ecke, Stil, Größe</sub></td></tr>
</table>

</details>

## Installieren

1. [**ZIP herunterladen**](https://github.com/Akrota/koreader-comic-display/releases/latest/download/comicdisplay.koplugin.zip) und entpacken. Ältere Versionen stehen unter [Releases](../../releases).
2. Den Ordner **`comicdisplay.koplugin`** in den `plugins`-Ordner von KOReader kopieren. Auf dem Kobo ist das `.adds/koreader/plugins/`.
3. KOReader neu starten.

<details>
<summary><b>Passt gut zu</b></summary>

- [Comic Panel Zoom](https://github.com/Akrota/koreader-comic-panel-zoom): hat einen eigenen Refresh beim Panelwechsel.
- [Comic Dual Page](https://github.com/Akrota/koreader-comic-dual-page): zwei Seiten nebeneinander im Querformat.

</details>

## Weitere KOReader-Plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tonwertkurve für Comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-für-Panel-Ansicht (Fork von JorgeTheFox)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Doppelseiten mit Erkennung (Fork von KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Comics, PDF und EPUB auf dem Gerät in CBZ umwandeln</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic-Ordner zu Reihen mit Bandnummern</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive als Cloud-Bibliothek</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoilerfreier KI-Rückblick auf Bücher</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Gitarren-Tabs und Chords für E-Ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>WLAN anlassen, solange das Gerät lädt</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Geste für den ZenOS-Seitenbrowser</td></tr>
</table>

## Getestet auf

Kobo Libra Colour mit KOReader 2026.07.1 (auch mit ZenOS).

## Wer das gemacht hat

Den Code hat vollständig **Claude** geschrieben, eine KI von Anthropic (in Claude Code). Der Inhaber dieses Projekts hatte die Idee, hat das Plugin auf einem Kobo getestet und Rückmeldungen gegeben, aber keinen Code geschrieben.

Keine Gewährleistung und kein garantierter Support. Fehlermeldungen gern als [Issue](../../issues). Bitte `crash.log` aus dem KOReader-Ordner anhängen.

## Lizenz

[MIT](LICENSE)
