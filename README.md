# Michael's Listening

A personal dashboard for Spotify listening history: top artists, songs and albums, a week-as-a-record heatmap, monthly trends, streaks, skips, discovery and a year-by-year "wrapped".

Also inside: Wrapped-style story cards for every year (save any card as an image), your eras, an animated artist race, on-this-day, day vs night, listening sessions, period comparisons, forgotten favorites, and generated cover art with Spotify links.

It's one self-contained page (`index.html`) with no build step and no server. Everything runs in your browser, and your data never leaves it.

## Use it

1. Open `index.html`, or the GitHub Pages site if it's turned on for this repo.
2. Press **Upload export** and choose the zip Spotify sends you, as it is or unzipped.
3. It saves your history in this browser, so it's there the next time you open the page.

Without data, it shows invented sample listening so you can explore it.

## Getting your Spotify data

1. Go to spotify.com/account/privacy and log in.
2. Under **Download your data**, tick **Extended streaming history** for your full history, including skips, devices and countries. Basic **Account data** only covers the last year.
3. Press **Request data**, then confirm the email Spotify sends. The extended history can take up to 30 days to arrive.

Both formats work: `Streaming_History_Audio_*.json` (extended) and `StreamingHistory_music_*.json` (account data).

## Built-in data

`data.json` holds my own Spotify extended streaming history, every stream from 2015 to Dec 28, 2026 (about 389,000 streams; Dec 27 and 28 come from the Technical Log export), in a compact column format, so the site opens with my stats. If you upload your own export, it's saved in your browser and shown instead. **Clear my data** goes back to the built-in data.
