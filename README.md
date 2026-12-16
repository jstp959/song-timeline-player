# song-timeline-player

A small web page for playing home-made music-trivia cards. Scanning a card's QR code
opens this page, which starts the song on your chosen Spotify device without showing
the title. The answer is printed on the back of the card.

## How to play

1. **First time on a phone:** scan any card, tap **Connect Spotify**, and approve. You
   need Spotify Premium, and the card maker must have added your Spotify account to
   the app.
2. **Scan a card**, then tap ▶. Nothing plays until you tap. The song plays on the
   last device you chose, whatever is already playing, or this phone. Pick from the
   list if it asks.
3. **Phone asleep or not listed?** iPhones put Spotify to sleep in the background. Tap
   **▶ Play on this phone**, let Spotify open, then switch back to the browser. The
   song starts here, and repeats until the next card so the phone stays reachable.
4. The big button pauses and resumes the song, and **⟲ From the start** replays it.
   **Change speaker** moves the song to another device without restarting it.
5. **📷 Scan next card** scans the next card without leaving the page. Allow camera
   access the first time.
6. A **volume** slider appears for speakers, TVs and computers that allow it. On a
   phone, use its volume buttons.
7. **30 sec / Full song** chooses how much of each song plays. With 30 sec, the song
   pauses after 30 seconds of listening. Then tap ▶ to hear the rest, or ⟲ to hear the
   clip again. The page remembers your choice.
8. Guess the year, place the card on your timeline, then flip it to check.

Tip: play through a speaker, TV or computer. It's more reliable than a phone, and a phone's lock screen shows the song title.

## Privacy

- It's a single static page with no server and no tracking.
- The song id sits after the `#` in the link, so it's never sent to the web host.
- Your Spotify login is stored only in this browser. Use **Troubleshooting → Log out of
  Spotify** to remove it.
- Playback uses the Spotify Web API through your own Spotify login.
- The camera is used only while the scanner is open, and images stay on your phone.
  QR codes are decoded in the browser, using the bundled [jsQR](vendor/jsQR-LICENSE.txt)
  library (Apache-2.0) where needed.

Not affiliated with or endorsed by Spotify or any game publisher.

This page is generated automatically, so don't edit it by hand.
