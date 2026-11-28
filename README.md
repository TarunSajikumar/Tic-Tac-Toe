# Tic Tac Toe Arena

A neon-styled web Tic Tac Toe game built for solo and multiplayer gamers, featuring cross-device **Online Multiplayer (WebRTC P2P)**, **Local 2-Player**, and an **Unbeatable Minimax AI**.

## Features

- **Online Multiplayer (Cross-Device & Same-Browser)**
  - **Host & Join via Room Code:** Generate a 6-character room code or shareable `?room=CODE` invite link.
  - **WebRTC Peer-to-Peer (PeerJS) + BroadcastChannel Fallback:** Works across different devices over the internet (no backend server required) and falls back seamlessly across browser tabs.
  - **Live Gamer HUD:** Real-time connection status badge, player name exchange, scoreboard, alternating first-turn rounds, quick gamer emotes (`🔥 GG!`, `⚡ Nice!`, `😎 Easy`, `🤔 Hmm`, `👏 Rematch`), and synchronized rematches.
- **Local 2-Player Mode:** Pass-and-play on the same device with custom player names and round-by-round score tracking.
- **VS AI Arena:** Choose between **Unbeatable (Minimax)** and **Casual** AI difficulties.
- **Gamer Profile & Stats:** Saves your Gamer Tag, sound preference, and career Wins / Draws / Losses / Best Streak in `localStorage`.
- **Visual & Audio Polish:** Winning-line highlight animation, hover move previews, Web Audio synthesized SFX (with mute toggle), and responsive mobile/desktop layout.

## How to Play

1. Open `index.html` in any modern web browser (or host it directly with GitHub Pages).
2. Enter your **Gamer Tag**.
3. Choose a mode:
   - **Host Online Match:** Share the generated room code or invite link with a friend.
   - **Join Online Match:** Enter your friend's room code (or open their `?room=CODE` link directly).
   - **Local 2-Player:** Enter both player names and play on one screen.
   - **VS AI Arena:** Challenge the Unbeatable or Casual AI.

## Tech Stack

- Pure HTML5, CSS3, and Vanilla JavaScript (`index.html`)
- [PeerJS](https://peerjs.com/) (WebRTC data channels for serverless online multiplayer)
- `BroadcastChannel` API (local tab-to-tab fallback)
- Web Audio API (synthesized sound effects)
