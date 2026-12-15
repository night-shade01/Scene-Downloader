# Scene

**Scene** is a short-drama streaming theater at [scene.cobrasystems.tech](https://scene.cobrasystems.tech). Browse vertical, cliffhanger-driven dramas and watch every episode right in the site—no need to jump between streaming apps.

## The drama catalog

Scene brings together **624 short dramas and 38,554 episodes** from seven providers:

- ReelShort
- DramaBox
- GoodShort
- DramaWave
- StardustTV
- RaptDrama
- Vigloo

The catalog grows nightly. An automated expansion run fetches new titles, posters, and episode lists; refreshes DramaBox links; samples streams from every provider for playback QA; and regenerates the site.

## A theater for short-form stories

The reels home page opens with crimson curtains and a marquee before revealing a plum-black, crimson, and antique-gold theater. Discover stories through mood and provider shelves, a personalized **Because you watched** rail, or a poster-first catalog with search, filters, sorting, and shuffle. Choose a quick binge, find an epic, or use **Drop me in** to start a random episode.

On desktop, the player sheet includes an episode list, watched progress, episode jumping, playback speed, skip controls, auto-next, fullscreen, recommendations, and shareable links. On phones, watching becomes a full-screen vertical feed: swipe for the next episode, tap to pause, or double-tap to skip. Save titles to **My List**, pick up where you left off, and keep watched-episode progress in your browser.

Playback adapts to the device and stream. Scene identifies ReelShort titles that require HEVC and labels titles that cannot show video as **Sound only**. GoodShort and Vigloo use a bundled player for stream compatibility. Episodes can prefetch on hover or tap, and closing a title stops playback.

## More to explore

The separate Library includes:

- 87 public-domain films
- 24 classic books in a chapter-based reader
- 24 LibriVox audiobooks
- 12 old-time radio dramas with more than 2,000 episodes
- 12 golden-age comics
- 12 playable arcade cabinets

Search and browse Library shelves to discover additional Internet Archive titles. The Library is separate from the short-drama catalog count.

## Built to travel

The generated site is a single, self-contained HTML file. Episode links are fetched during the build and included in that file, so hosting it does not require an API key or a separate downloads folder. Icons are inlined as SVG, and a footer accent picker lets you change the theater colors.

## Android

This repository also includes `Scene.apk` and `Scene-tablet.apk`. To install, download an APK to an Android device, open it, and follow Android's prompts. If asked, allow the app opening the APK to install apps from that source. Only install APKs from sources you trust.
