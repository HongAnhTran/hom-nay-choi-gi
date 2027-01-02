[Tiếng Việt](README.md) | **English**

![Hôm nay chơi gì? Ten games for two](docs/cover.png)

# Hôm nay chơi gì? ("What shall we play today?")

Ten two-player games that run in a phone browser. One person creates a room and shares a link; the other taps it and plays. No install, no account, no ads.

**[Play it →](https://honganhtran.github.io/hom-nay-choi-gi/)** The interface is in Vietnamese. On your own? Choose "Chơi chung trên máy này" (play on this device) to look around.

## The games

| Name in the app | Meaning | Game |
| --- | --- | --- |
| **Caro XO** | Caro XO | Gomoku: five in a row wins. On hard, you can also capture pairs. |
| **Săn số** | Number hunt | Numbers are scattered on a page, and the faster eye wins. On hard, they swap places after every find. |
| **Dò mìn** | Minesweeping | Two-player minesweeper. On easy you avoid the mines. On higher levels you race to find them, on boards that never require guessing. |
| **Sudoku** | Sudoku | Both players solve one shared grid at the same time, competing for cells. Harder deductions score more. On the higher levels, digits in marked cells stay hidden from the other player. |
| **Nhớ số** | Number recall | See the board for a few seconds, then take turns uncovering the numbers in order. One more number each round, three mistakes and you lose. On hard, two tiles swap places after they are covered. |
| **Lật hình** | Flip the pictures | Memory pairs. After a miss, medium lets you swap two cards and hard lets you shift a whole row or column, to scramble what your opponent remembers. |
| **Đoán mật mã** | Crack the code | Take turns at one shared code (bulls and cows) and see every clue the other gets. Three difficulty levels. |
| **Bộ ba** | Trios | Race to find three cards whose every feature is all the same or all different. Three difficulty levels. |
| **Cờ gánh** | Carrying chess | A folk game from Quảng Nam: step between two enemy pieces and both turn to your colour. |
| **Cờ vua** | Chess | Chess with full international rules and move hints. |

![Screens of all ten games](docs/games.png)

## Three steps to a match

![Home, room, and the rules screen before a match](docs/flow.png)

Create a room, pick a game, read the rules, and both players tap **Sẵn sàng** (Ready).

## Problems and decisions

| When two people play over their phones | What the app does |
| --- | --- |
| Nobody wants an account or an install for a few rounds | Join by link; match data travels directly between the two devices |
| Locking the screen or switching apps drops the connection | Detects the loss, holds the seat for 90 seconds, and resumes the same match |
| One player switches games mid-match | Switching or restarting needs the other player's consent |
| The room dies when the host leaves | The remaining player becomes host, with the same code and link |
| Code-breaking in parallel feels like playing alone | One shared code, alternating guesses and visible clues, so every guess helps both players |
| Classic memory pairs rely on luck and waiting | On hard, a miss lets you shift a whole row or column by one, so both players must keep updating what they remember |
| Mis-taps on a small board | Gomoku uses one tap to aim and a second to place |
| Number recall would leak answers through sync data | Once covered, positions stay on the host and each tile is sent only when opened |
| A number grid is too easy to scan | Numbers are scattered freely, varied in size and angle, never overlapping |
| A hint button can make a match unfair | Off by default, and enabled for both players or neither |
| Sharing one device can reveal hidden information | A cover screen appears when the device changes hands |

## How it works

```mermaid
flowchart LR
  A["Host device<br/>holds state, enforces rules"] <-->|"WebRTC: actions, state"| B["Second player"]
  A -.->|"registers room code"| S["PeerJS<br/>only introduces the two devices"]
  B -.->|"looks up room code"| S
```

- **No server of its own.** The whole app is one `index.html` on GitHub Pages. Devices connect over WebRTC through [PeerJS](https://peerjs.com/).
- **Host-authoritative.** The guest sends actions only. The host validates them against the rules and returns the new state, which keeps both sides consistent.
- **Hidden information stays hidden.** In lật hình, the guest receives only the pictures currently face up. Secret codes stay on the host device.
- **Seeded randomness.** Boards are generated from one shared number, so both devices draw the same board without sending it.
- **Reconnection without losing the match.** A heartbeat spots dead connections, and a per-room identity token restores the player's seat and the latest state.
- **Puzzles generated on the device.** Bộ ba controls how many valid trios are on the table at each level. In Sudoku, every match gets a new random grid with only 24 to 28 givens, checked to have one solution that needs no guessing. Difficulty is graded by the reasoning required, not only by the number of givens.
- **Host migration.** When the host leaves or stays offline too long, the other device reclaims the same room code. A returning host rejoins as the second player.
- **Drawn in code.** Pieces, boards and icons are SVG or CSS, and sounds come from Web Audio, so play needs no image or audio downloads.
- **Accessible.** Keyboard operable, labelled for screen readers, and respects reduced-motion settings.

**Stack:** HTML, CSS, vanilla JavaScript, WebRTC (PeerJS), chess.js, Web Audio, Wake Lock, Web Share.

### Run locally

```bash
git clone https://github.com/HongAnhTran/hom-nay-choi-gi.git
cd hom-nay-choi-gi
python3 -m http.server 8000
```

Open `http://localhost:8000`. There is nothing to install or build.

### Known limits

- If the host leaves mid-match, the room survives but that match ends.
- Some networks block direct connections; traffic may then go through PeerJS relay servers, or fail to connect.
- It is made for people who know each other and does not stop someone determined to tamper with the code.

## Copyright

© 2026 [HongAnhTran](https://github.com/HongAnhTran). All rights reserved.

You are welcome to play the game and read the source. Please ask before copying, modifying, redistributing or using it commercially. See [LICENSE](LICENSE).

Built with [PeerJS](https://github.com/peers/peerjs) (MIT), [chess.js](https://github.com/jhlywa/chess.js) (BSD 2-Clause) and the [Be Vietnam Pro](https://fonts.google.com/specimen/Be+Vietnam+Pro) typeface (SIL OFL), which belong to their respective authors.
