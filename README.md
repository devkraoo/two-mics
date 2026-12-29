# Two Mics

A two-person karaoke page. Serve `index.html`, `sleeve.css`, `cherries.svg`, `songs.js`, `og.png` and `config.js` together at the same path on an HTTPS host. Localhost links only work on the originating device.

## Sing together

Start a duet, allow microphone access and share the invitation privately. Anyone with the link could join the open spot. The second singer opens it and taps Join the duet. Use headphones. PeerJS uses public signaling and WebRTC, so some networks may block the call. For one phone, choose Share one phone.

Tap a title to set up a scored duet. Pick timed lyrics from LRCLIB or paste LRC text. Tap lines to assign parts. Sing a cappella or add a matching backing file up to 30 MB. The file and lyrics go to your partner over the peer connection. Headphone monitoring is optional and can have noticeable delay.

Timed duets score the percentage of assigned line time with detected pitched sound. Humming can count. The three built-in classics compare pitch with the melody in any octave. On one device the same mic scores both parts during shared lines.

The separate Video button opens a synchronized player where available. Voice time measures detected pitched sound over playback, including instrumental sections. Network delay, ads and buffering can affect sync.

## Search every song, not just the songbook (optional, free)
In Google Cloud, make a project, enable YouTube Data API v3 and create an API key. Restrict it to your site's address and to that API, then put it in `config.js` as `YOUTUBE_SEARCH_KEY`. The default free quota has allowed about 100 searches a day; check the current number in the console.

## Try it on this Mac
`python3 -m http.server 8000`, then open http://localhost:8000
