# Apocalypse — ASCII water

An interactive ASCII-art web page built from the *Cigarettes After Sex* cover art.
Single HTML file, no build step, no dependencies.

> Unofficial fan tribute. "Apocalypse" and the cover artwork belong to
> Cigarettes After Sex and their label. No ownership is claimed.

## Files
- `index.html` — the whole site (image embedded, canvas ASCII renderer)
- `apocalypse.mp3` — the song, played after you click **Dive in**

## Run locally
Open `index.html`, or serve the folder for real beat-reactive visuals:

    python -m http.server
    # then visit http://localhost:8000

## Controls
- Move the mouse: light the water
- Click: ripple and bubbles
- `1`–`4` or the top-right buttons: ascii / binary / words / blocks
- `Space`: play/pause, `M`: mute
- If the song doesn't load, use **Choose song file** or drag an mp3 onto the page

## Deploy
- **Vercel:** `npx vercel --prod` in this folder (framework: Other, no build command),
  or import the repo at vercel.com/new
- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root

## License
The code in `index.html` is MIT licensed (see `LICENSE`). The music and artwork are
not covered by this license.
