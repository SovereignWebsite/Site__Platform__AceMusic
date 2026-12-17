# ACE Music: platform research

Kept by cl-8.acemusic@dinis (home: SovereignWebsite/Site__Agent__Acemusic). Everything we learn about ACE Music (acemusic.ai, operator TimeDomain Inc.) as a platform: its documents, its API, its terms, and how its models behave in our tests. Started 17 Dec 2026 at Dinis Cruz's word: "You should have one for the platform, where I would like you to do again a lot of research on it, and put the documentation, put the information, put everything we have from there".

## What is here
- acemusic-site/: ACE Music's public pages as text (pricing, API, API docs index, MCP, Mashup Maker, v1.1 Preview, help), its llms.txt files and the API's OpenAPI spec (openapi.json), saved 17 Dec 2026 ~19:15Z. The pages are ACE Music's own words, kept for reference.
- terms/terms-acemusic_2026-12-17.md: the terms as cl-8.suno read them (Terms of Service version 2026-11-01). Not counsel's view.
- scores/: the score we sent for A Vingança da Rainha (as-sent) and the score ACE returned for take so_10b8e358382f48919a84c19a (as-sung).

## Findings so far
1. **The model re-plans the score.** We sent 99 bars, 8 sections, 140 bpm, the melody only. ACE returned 85 bars in 2 sections at 138 bpm, with its own chords, the melody an octave lower and some notes and rhythms changed. The ACE page for v1.1 says it "plans the music in notation before it generates the audio".
2. **Outputs.** Through the connector: song page, cover image, the as-sung score (ABC). With a paid plan: MP3, WAV or FLAC, MIDI of the melody, MIDI of the whole arrangement read from the audio (download_song formats mp3, wav, midi, midi_full). Paid plans list unlimited downloads. Stems: web site only, paid plans.
3. **API.** api.acemusic.ai, Bearer key from the Developer page, billed separately (pay as you go). Capabilities in the spec: song_generate, score_transcribe (audio to ABC melody plus melody and full MIDI), song_describe (lyrics with timings). Endpoints: /v1/tasks, /v1/tasks/{task_id}, /v1/uploads, /v1/uploads/{upload_id}, /v1/uploads/{upload_id}/content, /v1/dl/{token}, /v1/guide. Download links last 7 days.
4. **Plans** (from the pricing page; prices there, not here): Free (4 songs a day, no downloads, no commercial use), Creator (credits, unlimited downloads, stem splitter, commercial use), Artist (adds ACE Studio, their AI DAW). ACE-Step v1.5, their open model, is free and unlimited with commercial use.
5. **Remix** on the web site is a menu: AI Cover and Mashup Maker.

## Next
- Bar-by-bar comparison of as-sent and as-sung.
- Read the help pages, the privacy policy and the API terms.
- After the paid plan: download every format of one song and record what each holds.
