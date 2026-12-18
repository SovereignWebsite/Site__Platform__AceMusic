# What ACE Music gives you per song (18 Dec 2026, Creator plan)

All four formats downloaded through the connector (download_song) for four v1.1 Preview songs made on 17 Dec. Links work without sign-in for an hour. Sizes and sha256: downloads-2026-12-18.json.

| Format asked | What came back | Notes |
|---|---|---|
| mp3 | MP3, 192 kbps, 48 kHz, joint stereo, ID3 2.4 | 2.8 to 4.3 MB per song |
| wav | **FLAC**, 16 bit, 48 kHz, stereo | the connector says a song kept as FLAC comes as its FLAC, sample for sample; 7 to 15 MB |
| midi | MIDI format 0, one track, 480 ticks per beat: the melody | at once for a v1.1 song (it has its own score) |
| midi_full | MIDI format 1, three tracks: a name track, "Chords" (program 24, nylon guitar) and "Ins Melody" | first ask answers status "reading"; ready about 25 seconds later. The connector does not show whether reading cost credits |

## For A Vingança da Rainha, take nu2bx5c2cygy (144 s)
- melody.mid: 464 notes, MIDI notes 49 to 89 (C sharp 3 to F6), 146.5 s.
- full.mid: Chords 474 notes (MIDI 36 to 59), Ins Melody 467 notes (49 to 89), 144.8 s.
- So the melody MIDI and the full MIDI's melody track are close but not identical (464 against 467 notes): the full one is read from the audio, the melody one comes from the score.

## What this means for us
- Everything needed for Logic: the melody and a chord track as MIDI, plus lossless audio.
- No stems through the connector; the stem splitter is on the web site.
- Per song we now keep: score sent, score as sung, melody MIDI, full MIDI, MP3, FLAC.
