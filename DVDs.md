## Media info

![Media info for a concert DVD](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/mediainfo.png)

Add a `VIDEO_TS` folder and the DVD joins the list. **Media info** (Ctrl+I) gives a technical summary in the style of MediaInfo, ready to paste into a post:

- the type of disc and whether it fits a DVD-5 (single layer) or needs a DVD-9 (dual layer);
- for each title set, its VOB files, size, duration and bitrate;
- the video stream: codec, resolution, PAL or NTSC, frame rate, aspect ratio and bitrate;
- every audio track with its codec, channels, sample rate, bitrate and language, clearly marked **lossless** (LPCM) or **lossy** (AC-3, DTS, MPEG);
- what can be done with the audio: a lossless track can be extracted to WAV or FLAC without any loss, while lossy-only audio is best kept as its original stream;
- subtitles, titles and chapters.

**Copy** puts the summary on the clipboard.

## Extract DVD audio

![Extract DVD audio window](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/extract.png)

**Extract DVD audio** lists the audio tracks of a title and lets you pick one. It gathers that track from all the VOB files of the title and writes one file per title in the DVD's folder.

- An **LPCM** track becomes a **FLAC** file, bit for bit.
- A **lossy** track (AC-3, DTS, MPEG) is saved as its **original stream**, unchanged. Converting it would only lose more.
