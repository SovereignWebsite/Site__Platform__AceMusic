# Does ACE Music v1.1 follow the melody we send? (18 Dec 2026)

Score sent: the Rondo alla Turca x Der Hölle Rache mashup v2 (396 notes, 43 bars, 136 bpm, A minor, melody in V: Ins, no chords). Measured by downloading each take's melody MIDI (download_song format midi) and lining its note sequence up against ours (longest common subsequence, best transposition).

| Style | Take | Length | Notes in its melody | Our notes found in order | Interval similarity |
|---|---|---|---|---|---|
| Samba jazz, flute lead | so_d8c7ae7d | 107 s | 433 | 73 of 396 (18%) | 0.12 |
| Samba jazz, flute lead | so_f20c02df | 144 s | 364 | 71 of 396 (18%) | 0.16 |
| Guitarra portuguesa, "play the written melody exactly, note for note" | so_bd672d14 | 161 s | 798 | 340 of 396 (86%) | 0.60 |
| Guitarra portuguesa, same | so_6c54d875 | 170 s | 945 | 342 of 396 (86%) | 0.52 |
| Guitarra portuguesa, same caption plus "each section once, no repeats"; **chords added to the score** (one per half bar) | so_bc718c5e | 109 s | 558 | 361 of 396 (91%) | 0.74 |
| same | so_d62e8628 | 120 s | 588 | 195 of 396 (49%) | 0.39 |

## What it shows
- The style caption decides how faithful the melody is. A jazz caption invites improvisation: the samba takes kept under a fifth of our melody and moved key. The fado caption with an explicit "note for note" kept 86% at the written pitch.
- Even when faithful, the model plays roughly twice as many notes and runs over twice the written length (77 s written, 161 to 170 s played): it repeats or extends passages around our score.
- Dinis heard the same: he liked a samba take but said it did not follow the melody.

## With chords (second round)
- Chord symbols plus "each section once, no repeats" gave the closest take yet (91%, 109 s against 77 s written, far fewer extra notes), but the other take of the same call strayed (49%). The two takes of one call can differ a lot, so measure both.

## To try next
- Chord symbols in the score (the score-format skill says chords make v1.1 follow our harmony).
- Name every section distinctly and keep the lyric tags to exactly those sections, to discourage repeats.
- Ask in the caption for "each section once, no repeats, no extension".
