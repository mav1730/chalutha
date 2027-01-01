# CHALU THA · Vol. IV

**Two chairs. One radio.**

A nostalgic walk through a 2000s Indian *gali* of ten shops. Step into a room, invite a friend, and both of you hear the same second of the same song — like a real shop radio that was already playing when you arrived.

**Live:** [chalutha.vercel.app](https://chalutha.vercel.app/)

## Concept

Public rooms share one frequency. Anyone in that shop is on the same timeline. A private booth closes the door: copy a link, sit two chairs, and the station still does not wait for you.

Audio is streamed through YouTube’s official player from curated official uploads. The site does not host music files.

## Features (as implemented)

- Ten themed shops with deep-cut catalogs, memory lines, and room-specific rules (coin timers, 20-second caller clips, volume lock, power cuts, and more)
- Shared radio sync — join mid-song on a public frequency or a private booth
- **Jam with a friend** — booth links via URL hash; presence over `BroadcastChannel` (same browser profile) and PeerJS (cross-device)
- YouTube IFrame player with dead-track handling and shop-themed UI overlays
- Named seats, IST clock, ambient FX layers, and a small installable web manifest

## The shops

| Shop | What you actually hear |
| --- | --- |
| Deluxe Saloon | *Pehla Nasha*, *Ho Gaya Hai Tujhko* |
| STD / PCO | *Main Yahaan Hoon* |
| Cyber Café '06 | *It's the Time to Disco*, *Dance Pe Chance* |
| Lab PC-01 | *Mitwa* |
| Caller Tune Shop | 20 seconds of *Tujh Mein Rab Dikhta Hai* |
| Chitrahaar | *Tujhe Dekha Toh*, *Phir Milenge Chalte Chalte* |
| Sleeper Berth 2 | *Suraj Hua Maddham* leaking from the side-upper |
| Xerox Uncle | *Tujh Mein Rab Dikhta Hai* — facing him, not you |
| Night Chemist | *Kal Ho Naa Ho* at 2am, fridge louder than the radio |
| Generator Shaadi | *Maahi Ve*, *Say Shava Shava*, *Mehndi Laga Ke Rakhna*, *Bole Chudiyan* |

## Tech stack

- HTML, CSS, and vanilla JavaScript (no framework, no build step)
- [YouTube IFrame API](https://developers.google.com/youtube/iframe_api_reference) for playback
- [PeerJS](https://peerjs.com/) (`peerjs@1.5.4` via unpkg) plus `BroadcastChannel` for booth presence
- [Google Fonts](https://fonts.google.com/): Cinzel, Cormorant Garamond, Outfit, Yatra One

## Run locally

Static site. No install or build required.

```bash
python3 -m http.server 8765
```

On Windows you can use `py -3 -m http.server 8765`, or from this repo:

```bash
npm start
# or: npm run start:npx
```

Then open [http://127.0.0.1:8765/](http://127.0.0.1:8765/).

## Project structure

```
├── index.html              # App shell and screens
├── 404.html                # SPA-style bounce for deep links
├── css/app.css             # Theme, layout, overlays
├── js/themes.js            # Shop catalogs, rules, quotes
├── js/app.js               # Player, rooms, jam/peer logic
├── img/                    # Shop stills
├── favicon.svg
├── manifest.webmanifest
├── robots.txt
├── package.json            # Convenience start scripts only
└── .github/workflows/      # Optional GitHub Pages workflow (not currently live)
```

## Credits

- **Music:** streamed from YouTube via the official IFrame player; catalogs point at curated official uploads
- **Peer networking:** PeerJS (BSD-style license) loaded from unpkg
- **Typography:** Google Fonts (Cinzel, Cormorant Garamond, Outfit, Yatra One)
- **Imagery:** shop stills in `img/` ship with the project; no separate third-party photo credits are listed in the repo

## License

MIT — see [LICENSE](LICENSE). Created by Yash Mishra.
