# Two Mics

A two-person karaoke page. Serve `index.html`, `sleeve.css`, `cherries.svg`, `songs.js`, `og.png` and `config.js` together at the same path on an HTTPS host. Localhost links only work on the originating device.

## Sing together

Start a duet, allow microphone access and share the invitation privately. Anyone with the link could join the open spot. The second singer opens it and taps Join the duet. Use headphones. PeerJS uses public signaling and WebRTC, so some networks may block the call. For one phone, choose Share one phone.

Search the songbook and tap a song. It plays inside the page on both phones, and each singer taps Play once. Ads, buffering and network delay can put you out of sync; the page corrects itself every few seconds. When the song ends, each singer holds their own cherry, and if you both do, they kiss.

`songs.js` is the songbook. Add a line with a title, an artist and one or more YouTube video ids. If one stops playing, the page moves to the next.

## Search every song, not just the songbook (optional, free)
In Google Cloud, make a project, enable YouTube Data API v3 and create an API key. Restrict it to your site's address and to that API, then put it in `config.js` as `YOUTUBE_SEARCH_KEY`. The default free quota has allowed about 100 searches a day; check the current number in the console.

## Try it on this Mac
`python3 -m http.server 8000`, then open http://localhost:8000
