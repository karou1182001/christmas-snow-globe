# christmas-snow-globe 🎄❄️

A Pepper's Ghost snow globe that comes alive with Christmas music. It connects to Spotify, checks which song is playing, and changes the scene inside the globe based on the carol.

Made by [That Fairy of Tech](https://instagram.com/thatfairyoftech) ✨

![The North Pole scene, awake](docs/north-pole.png)

## How it works

1. The page logs in to your Spotify account (Authorization Code with PKCE, so there's no backend and no secret).
2. Every 4 seconds it asks Spotify what's playing (`GET /v1/me/player/currently-playing`).
3. It picks a scene:

| What's playing | Scene |
|---|---|
| "Mi burrito sabanero" | A little donkey walks through the North Pole 🫏 |
| "Feliz Navidad" | Fireworks over the North Pole 🎆 |
| "Jingle Bells" | Santa's sleigh flies across the aurora 🛷 |
| Any other Christmas song (by title or from your Christmas playlist) | The North Pole wakes up: lights, aurora, snow ✨ |
| Non-Christmas music, paused, or nothing | The globe falls asleep 😴 |

4. The scene is drawn on a black `<canvas>`. An iPad lies flat under a glass dome with a sheet of acetate at 45°, and the reflection makes the scene float inside the globe (the Pepper's Ghost illusion).

![The globe, asleep](docs/asleep.png)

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

Edit `SONG_SCENES` at the top of the script to map more songs to scenes, or add track IDs to `TRACK_ID_SCENES`.

## Building the globe

- A glass dome or upside-down fish bowl
- A sheet of clear acetate, cut and wedged inside at 45°, with the low edge away from you and the high edge toward you
- An iPad or phone lying flat underneath, with brightness at max
- A dark room

Use the flip and size buttons on the page to line the reflection up inside the glass.
