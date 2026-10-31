![Lossless? verdicts on several shows](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/lossless-list.png)

Lossless? checks whether a "lossless" file really comes from a lossless source. It spots MP3 and AAC transcodes, upsampled audio, fake 24-bit and lossyWAV, and it recognises FM broadcasts instead of wrongly calling them lossy. The verdict goes to the Source column; when it depends on a cutoff, the frequency is shown with it ("Unsure 20.7 kHz", "Lossy 16.0 kHz").

The verdicts are honest about what can and cannot be told:

| Verdict | What it means |
|---|---|
| Lossless | No encoder lowpass, high frequencies present: no sign of lossy encoding or upsampling |
| Likely lossless | No encoder lowpass and no MP3 coding traces, but little treble above 15 kHz, where an encoder's lowpass shows best |
| FM broadcast | Recorded off air: the 19 kHz stereo pilot tone or the 15 kHz FM lowpass |
| Unsure | A lowpass where an MP3 at 320 kbps would cut, but some recorders' anti-alias filters also cut there |
| Unclear | Almost no content above 15 kHz (common with audience and analog-tape recordings), so encoder traces cannot be seen |
| Lossy? | A brick-wall lowpass where an MP3/AAC at about 128 kbps cuts, but without encoder holes; a digital lowpass filter (some remasters) looks the same |
| Lossy | A lowpass with encoder holes below it: a lossy source, likely or with high confidence |
| Lossy (MP3 traces) | Decoded from an MP3: the file still holds the rounding pattern of an MP3 encoder |
| Lossy (MP3) | An MP3 file, lossy by its format; it is measured anyway |

A spectrum alone cannot prove a 320 kbps transcode. So on top of the usual spectral measurements, Bootleg Toolbox analyses the sound again with an MP3 encoder's own filter bank, at every possible position. A file decoded from an MP3 falls back onto the encoder's rounding grid in many bands, far above the other positions, even at 320 kbps; genuine audio stays around 2 %, at no particular position. The same search for AAC is slower, so it is optional (see [Settings](Settings)).

## The report

![Lossless? report for a lossless track](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/report-lossless.png)

Click a verdict in the Source column to open its report. At the top, the verdict and a one-sentence explanation. Then every measurement with its value, colored by how suspicious it is, and a short note on what is normal for each kind of source:

- **Highest frequencies**: whether there is a brick-wall lowpass, and where. FM stereo stops at 15 kHz, MP3/AAC encoders cut between about 15 and 20 kHz, a converter's anti-alias filter sits around 20–22 kHz, and analog tape rolls off gently.
- **Content above 15 kHz**: how much treble is left, compared with the 1–4 kHz band. Below about -67 dB there is too little to see an encoder at all.
- **Encoder holes below the cutoff**: perceptual encoders switch the top bands on and off from frame to frame; FM and analog sources don't.
- **Noise floor above the cutoff**: a lossy file converted back leaves digital silence there, while a tuner or sound card adds steady hiss after any encoder.
- **19 kHz FM stereo pilot**: if the tone is there, the show was recorded off air, and its exact frequency measures the tape speed.
- **Stereo width**: how far the difference channel sits below the sum; concert mixes usually sit 4 to 10 dB below, and 20 dB or more is nearly mono.
- **MP3 coding traces**: the share of bands that fall onto an MP3 encoder's rounding grid. Genuine audio stays around 2 %, "within the normal range"; a file decoded from an MP3 shows far more, at one particular position.
- **Treble roll-off** (called **Edge of the lowpass** when there is a cutoff): how fast the level falls. Encoders and digital filters drop by hundreds of dB per octave; tape, microphones and analog filters by tens.

The **Reasoning** section then walks through the verdict step by step, and the **Conclusion** sums it up. **Copy report** puts it all on the clipboard, ready to paste into a forum post or a message to the person who sent you the show. **Spectrogram** opens the track's [spectrogram](Spectrograms).

Here is a report for a track decoded from an MP3. Its cutoff at 20.4 kHz could pass for a converter's filter, but the encoder holes, the digital silence above the cutoff and the edge of the lowpass (over 2 000 dB per octave) all point to an encoder, and the MP3 traces settle it: 12.6 % of the bands match, 31 standard deviations above chance. The cutoff points to an MP3 at about 320 kbps.

![Lossless? report for a track decoded from an MP3](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/report.png)

## A whole show at once

![Lossless? analysis of a whole show](https://raw.githubusercontent.com/bootleg-toolbox-group/bootleg-toolbox/main/docs/screenshots/lossless-show.png)

Click the verdict on a show line to get the analysis of the whole show: every track with its verdict and a **See more** button, then the reasoning ("25 track(s) analysed: 16 Lossy, 7 Lossy (MP3 traces), 2 Likely lossless") with the explanation for a typical track, and the conclusion.