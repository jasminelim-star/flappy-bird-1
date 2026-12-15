# Flap Happy

A bright cartoon game inspired by Flappy Bird. Tap to keep a red cardinal flying through the gaps in the pipes, grab coins, and catch shields and magnets on the way. It starts gentle and speeds up as your score climbs.

It's a Progressive Web App (PWA): people can install it on phones and computers, and it plays offline after the first visit.

<p align="center">
  <img src="screenshots/title-narrow.webp" alt="Start screen" width="240">
  <img src="screenshots/play-narrow.webp" alt="Gameplay" width="240">
</p>

## How to play

- Tap, click or press Space to flap.
- Fly through the gaps. Each pipe you pass scores a point.
- Grab coins. A **shield** saves you from one crash, and a **magnet** pulls coins in for 7 seconds.
- Pause with the button in the corner, or with P or Esc.

Each player's best score and coin total are saved on their own device.

## Run it locally

There's no build step. It's plain HTML, CSS and JavaScript.

```bash
npx serve .
# or
python3 -m http.server 8080
```

Then open http://localhost:3000 (or http://localhost:8080). Installing and offline play need `localhost` or HTTPS, so opening `index.html` straight from disk runs the game but skips those features.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import this repository.
2. Leave the framework preset as **Other**, the build command empty and the output directory as the project root.
3. Click **Deploy**.

Or from a terminal, run `npx vercel --prod` in this folder.

`vercel.json` sets the headers the service worker and manifest need, so updates reach players promptly.

## Install it

- **Android, Chrome or Edge:** tap **Install** on the start screen, or use the browser menu → *Install app*.
- **iPhone or iPad:** in Safari, tap Share → **Add to Home Screen**. The Install button on the start screen shows these steps.

## Project structure

| Path | What it is |
| --- | --- |
| `index.html` | The whole game: canvas drawing, physics, screens and controls |
| `manifest.webmanifest` | App name, colours, icons and install-dialog screenshots |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/` | App icon masters (`icon.svg` rounded, `icon-maskable.svg` full-bleed, `favicon.svg`) and their PNG exports |
| `favicon.ico` | Browser-tab icon (16, 32 and 48 px) |
| `fonts/` | Self-hosted Lilita One and Nunito fonts, with their licences |
| `screenshots/` | Screenshots shown in the install dialog |
| `vercel.json` | Caching and security headers for Vercel |

## Updating

Changes to `index.html` reach players on their next online visit. If you change icons, fonts or other cached files, bump `CACHE` in `sw.js` (for example to `flap-happy-v2`) so returning players get the new versions.

## Credits

Fonts: [Lilita One](https://fonts.google.com/specimen/Lilita+One) and [Nunito](https://fonts.google.com/specimen/Nunito), both under the SIL Open Font License 1.1. The licence texts are in `fonts/`.
