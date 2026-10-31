![Settings window](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/settings.png)

Everything is set once, in **Settings**, and **Reset to defaults** brings back the original choices.

**Checksum files to create.** Choose which files **Create checksums** writes: FFP (FLAC fingerprints), MD5 (whole files), ST5 (audio data fingerprints, in shntool's format) and SFV (CRC32 of whole files, found on older sets). Tick **Overwrite existing checksum files** to replace the ones already there. **Windows line endings (CRLF)** writes the files the way Windows tools do.

**MP3 copies.** Where the MP3 copies go: next to the show folder by default, or in a folder of your choice.

**Torrents.** The announce URLs for Dime a Dozen and The Traders' Den, the folder where new torrents are saved, and **Add a tracker** for any other site. **Private torrent** turns off DHT and peer exchange, as private trackers require. **Tag each torrent with its site** gives every torrent its own source tag, so the same show can be seeded on several sites at once.

**setlist.fm.** Your API key for fetching setlists. **Get a free key** opens setlist.fm's page to create one.

**General.** How many files are processed in parallel, whether file details are read automatically when you add shows, whether Lossless? also looks for AAC coding traces (slower), and what Tag and rename does by default: write the tags, rename the files, or both.
