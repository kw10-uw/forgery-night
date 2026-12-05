# Forgery Night 🎨🎭

A party game of art & lies. The TV is the gallery, everyone's phone is a paintbrush.
Everyone gets a secret word — except the **forger**, who only knows the category and has to bluff their way through.

## How to play
1. Open the GitHub Pages link on a laptop plugged into the TV and press **📺 Host**.
2. Everyone scans the QR code (or opens the link and types the room code). 3–12 players.
3. Each exhibit: hold your phone to see your secret, draw, admire the gallery, vote out the forger.
4. A caught forger can still steal points by guessing the word.

**Host keys:** `Space` = start / skip, `M` = music on/off. Fullscreen button is bottom-right.

## Scoring
- Forger escapes: **+3**
- Forger caught: every innocent **+1**, and **+1** more for voting correctly
- Caught forger guesses the word: **+2**
- Crowd-favourite masterpiece (solo rounds): **+1**
- Secret Mission artist gets accused: **+2**

## Twists
Lights Out · Ink Shortage · Wobbly Wrists · Speed Painting · Open Studio · Charcoal Only · Mirror Hands · Double Forgery · Leaked Memo · Secret Mission

There are a few hidden interactions too. Find them yourselves. 🤫

## Tech
One `index.html`, no build step. Phones connect to the TV peer-to-peer over WebRTC ([PeerJS](https://peerjs.com)).
To test alone, add `?local` to the URL and open the host and players as tabs in one browser.
