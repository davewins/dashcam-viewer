# dashcam-viewer

A tiny, dependency-free web viewer for dashcam clips that are filed as `YYYY-MM-DD/Normal|Parking|Event/NAME.MP4`
(the layout written by [70mai-dashcam-sync](https://github.com/davewins/70mai-dashcam-sync)). No database, no
application server: just nginx plus a shell loop running ffmpeg.

- Date picker, flagged with **⚠ event** and **● parking** counts so you can see which days need a look.
- Thumbnail grid per day, filter by Normal / Parking / Event, click to play, switch front and rear, download.
- Thumbnails are made once per clip by ffmpeg and cached (320 px JPEG, one frame 3 s in).
- Clips are mounted read-only; the viewer never changes them. There is **no authentication**: keep it on your LAN
  or put it behind a reverse proxy that has one.
- Front and rear files are paired by the 6-digit clip counter in the file name.

```bash
git clone https://github.com/davewins/dashcam-viewer && cd dashcam-viewer
export CLIPS_DIR=/path/to/Dashcam DATA_DIR=/path/to/cache    # DATA_DIR/thumbs is created by ffmpeg's user
mkdir -p "$DATA_DIR/thumbs" && docker compose up -d           # then open http://localhost:8230/
```

`PORT`, `BIND` (for example `192.168.1.10` to listen on one interface only), `PUID`/`PGID` (must be able to read the
clips and write `DATA_DIR/thumbs`) are optional. A day can be linked directly: `http://host:8230/#2026-10-01`.

## Map

`www/map.html` (linked from the header and from a 📍 on each clip card) shows a day's journeys on an OpenStreetMap map
(Leaflet, bundled in `www/vendor/`; the browser fetches map tiles from tile.openstreetmap.org). It needs a
`YYYY-MM-DD/gps.txt` next to the clip folders, which 70mai-dashcam-sync writes (raw lines of the camera's GPS log:
`unix_time,A,lat,lon,...,clip name,...`). Days without that file have no map.

![Whole-day overview: each journey is a coloured route, listed with times and distance in the sidebar](docs/map-day-overview.png)

![A selected journey: its clips are listed under it (thumbnails blurred here) and the route is drawn on the map](docs/map-journey-clips.png)

- Journeys are runs of clips where the car moved; stretches where it stood still appear as one grey "Stopped" marker.
- Click a journey in the sidebar to list its clips with thumbnails; click anywhere on the route to see the clip recorded
  there (with earlier/later buttons); click a clip dot or thumbnail to play it.
- Each route is labelled with its start (▶) and end (■) time, plus a time per minute along the way. Labels that would
  overlap are hidden and fill in as you zoom; the 🕒 Times button turns the in-between times off.
- Journeys that contain Event or Parking clips are flagged in the list (⚠ / ●). Those clips are not in the GPS log, so
  each is placed on the journey or stop that covers its time (or the nearest within 30 minutes).
- The camera writes its GPS timestamps 8 hours behind its wall clock, so times are taken from the clip file names.
- Layout works on phones (map on top, list below). Link to a day or clip: `map.html#d=2026-12-17&c=20261217-180057`.

## Playback

70mai clips are H.265 (HEVC). Safari, Edge and the Home Assistant companion apps play them; Chrome depends on your
hardware. If the video stays black, use Download and play it in VLC. Transcoding is deliberately not included.

## Home Assistant

`homeassistant/dashcam_event_alert.yaml` sends a notification when an Event or Parking clip arrives (using the MQTT
messages from 70mai-dashcam-sync), linking to that day in the viewer. A Lovelace `iframe` card pointing at the viewer
also works.

## Licence

MIT.

## Look and feel

The page uses the vewins brand kit: logo, favicon, colour tokens (`www/brand/tokens.css`) and a starfield background. It follows the OS light/dark setting by default, and the **Light/Dark** button in the header overrides it (remembered in the browser). To rebrand, replace the files in `www/brand/` and the favicons in `www/`.

The date list only requests the `Normal`/`Parking`/`Event` folders that exist for each day, so there are no 404s in the browser console.
