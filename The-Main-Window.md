![The main window with several shows](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/main.png)

Each show gets one line, which you can expand to see its tracks. A DVD is listed the same way, one row per title.

| Column | What it shows |
|---|---|
| Name | The show folder, then each file in it |
| Format | Codec and resolution (e.g. FLAC 16/44.1, VOB · LPCM) |
| Bits, Rate, Length, Ch | Bit depth, sample rate, exact length and number of channels |
| SBE | Sector boundary errors: whether a track ends on a CD sector boundary |
| Source | The verdict of the Lossless? analysis; click it for the full report |
| Speed | The result of the Speed? estimate |
| Result | The outcome of the last check you ran |

The show line sums up the whole folder: overall format, total length, a count of the Lossless? verdicts ("8 Lossless, 2 Unsure") and the overall result ("All 26 checksums OK", "13 tracks, CD-ready, FFP-ready"). Results are colored: green when everything is fine, orange for something worth a look, red for a problem.

All actions live in five menus: **Add**, **Check**, **Create**, **Convert** and **Torrent**. With nothing selected, an action applies to the whole list, as the status bar reminds you; select shows or tracks to work on those only. A long job can be interrupted with **Stop**. The **Log** panel at the bottom keeps the details of everything that was done; **Clear** empties it and **Save log…** writes it to a file. The latest summary line ("26 checksum(s) verified: 26 OK") is always shown next to it.

![The right-click menu](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/context-menu.png)

Right-click a show or a track for the actions that apply to it: spectrogram, torrents, check against a torrent, copy the FFP, **See lossless analysis…** and **See speed analysis…** for the last reports, and **Remove from list**.
