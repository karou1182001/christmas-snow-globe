# christmas-snow-globe 🎄❄️

A Pepper's Ghost snow globe that comes alive with Christmas music. It connects to Spotify, checks which song is playing, and changes the scene inside the globe based on the carol.

Made by [That Fairy of Tech](https://instagram.com/thatfairyoftech) ✨

![The 3D North Pole version](docs/north-pole.png)

## How it works

1. The page logs in to your Spotify account (Authorization Code with PKCE, so there's no backend and no secret).
2. Every 4 seconds it asks Spotify what's playing (`GET /v1/me/player/currently-playing`).
3. It picks a video:

| What's playing | Video |
|---|---|
| Nothing, or a song without its own video | Floating Christmas island with extra falling snow (default) |
| "All I Want for Christmas Is You" | Christmas train |
| "Jingle Bells" | Santa's sleigh across the moon |
| "Libre soy" / "Let It Go" | Christmas tree |
| "Let It Snow" / "Frosty the Snowman" | Hologram snowman |
| "Feliz Navidad" | Dancing Santa |

4. Videos crossfade when the song changes, loop seamlessly, and the song title glows for a few seconds.
5. An iPad lies flat under a glass dome with a sheet of acetate at 45°, and the reflection makes the video float inside the globe (the Pepper's Ghost illusion).

There's also a fully 3D North Pole version built with three.js in `north-pole-3d.html`.

## Setup

1. Create an app at [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard). Check **Web API** and add your page URL as a **Redirect URI**, exactly as the page shows it under "Configuración de Spotify".
2. Put your Client ID in the page settings (or edit the default in `index.html`).
3. Host it over HTTPS, for example with GitHub Pages, or run it locally:
   ```
   python3 -m http.server 8000
   ```
   Then open `http://127.0.0.1:8000/` (Spotify doesn't accept `localhost`).
4. Tap **Conectar Spotify**, play a carol, and watch the globe.

## Customize

Add videos to the `videos/` folder, list them in `VIDEOS`, and map songs to them in `SONG_VIDEOS` (or by Spotify track ID in `TRACK_ID_VIDEOS`).

## Building the globe

- A glass dome or upside-down fish bowl
- A sheet of clear acetate, cut and wedged inside at 45°, with the low edge away from you and the high edge toward you
- An iPad or phone lying flat underneath, with brightness at max
- A dark room

Use the flip, size and position buttons on the page to line the reflection up inside the glass.
