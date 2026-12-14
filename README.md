# song-timeline-player

A small web page for playing home-made music-trivia cards. Scanning a card's QR code
opens this page, which starts the song on your chosen Spotify device without showing
the title. The answer is printed on the back of the card.

## How to play

1. **First time on a phone:** scan any card, tap **Connect Spotify**, and approve. You
   need Spotify Premium, and the card maker must have added your Spotify account to
   the app.
2. **Scan a card.** The song starts on your Spotify device: the last one you chose,
   whatever is already playing, or this phone. Pick from the list if it asks.
3. **Phone not listed?** Tap **Open Spotify on this phone**, let Spotify open, then
   switch back to the browser. The song starts by itself.
4. The big button pauses and resumes the song, **⟲ From the start** replays it, and
   **Change speaker** switches device.
5. Guess the year, place the card on your timeline, then flip it to check.

Tip: play through a speaker or TV. On a phone, the lock screen shows the song title.

## Privacy

- It's a single static page with no server and no tracking.
- The song id sits after the `#` in the link, so it's never sent to the web host.
- Your Spotify login is stored only in this browser. Use **Troubleshooting → Log out of
  Spotify** to remove it.
- Playback uses the Spotify Web API through your own Spotify login.

Not affiliated with or endorsed by Spotify or any game publisher.

This page is generated automatically, so don't edit it by hand.
