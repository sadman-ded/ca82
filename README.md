# A little something for Zinia 🌻

A mobile-first, single-page interactive story. It uses the supplied fest photo at `assets/fest-memory.webp` and the YouTube video ID from the provided link.

## Run locally

Open `index.html` in a modern browser. For the most reliable asset loading, run a local static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish

Upload the whole folder to a static host such as GitHub Pages or Vercel. Keep the `assets` folder beside `index.html`.

## Notes

- Music begins after the first visitor interaction because mobile browsers commonly block autoplay with sound. The YouTube player can be opened from the music control; volume is set low through the YouTube IFrame Player API.
- The YouTube player remains an actual YouTube embed with its native interface.
- Replace `assets/fest-memory.webp` if you want to use a different photo.
- The emotional paragraph has been gently rephrased to avoid framing a difficult period in overly heavy terms.
