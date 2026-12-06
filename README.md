# Çini Deck

A DJ deck you play with your keyboard, in the browser.

**Play it:** https://eraybalat.com/dj/

![Çini Deck](screenshot.jpg)

## What it does

- Search YouTube or paste a link, and the full song plays inside the page.
- Search 30-second previews, or drop in your own audio file. Every effect works on these.
- Keyboard pads: drums, chops, loops, filters, vocals-only, echo throw, drops, tape stop, spinback.
- Mixer: music / beat / FX / master faders with meters, crossfader, 3-band EQ, filter, beat FX (echo, reverb, flanger, roll).
- Deck: scrolling waveform with beat grid, jog wheel, hot cues, beat loops, tempo, sync, key lock.
- MIX: pick the next track while one is playing and it is tempo-matched and blended in over 4 bars (previews and files).
- AI visuals that change with the song and slam on every drop: per-song scenes, a recurring character, Seljuk tile pieces and a few animals. Pick a look (Mix, Cool, Close, Funny, Hero, Tile).
- A light snowfall over the tile wall from November to February.
- English and Turkish.

## Run it locally

No build step. Serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## How it was made

- Code written with Claude (Opus 5.5 and Fable 5.2) in Claude Code.
- Visuals generated with Seedream and Nano Banana 2 on [fal](https://fal.ai).
- Plain HTML, CSS and JavaScript in one file (`index.html`), Web Audio API for all sound. No frameworks.

## Notes

- The repo contains no music and no lyrics: only code, beat timings and AI-generated images.
- YouTube audio cannot be processed by the page (browser security), so filters and EQ do not apply to it. Drums, chops, drops and tape stop do. Use "Connect a tab" for full effects on any tab's audio.
- YouTube search uses public Piped / Invidious instances and can be unavailable at times; pasting a link always works.

## License

Code: MIT, see [LICENSE](LICENSE). Fonts (Inter, IBM Plex Mono, Instrument Serif, Instrument Sans) are under the SIL Open Font License.

Made by [Eray Balat](https://eraybalat.com/).
