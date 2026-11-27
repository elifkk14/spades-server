# Spades (Batak) — Real-Time Multiplayer

A four-player online Spades game with room management, bidding, trump logic and a
server-authoritative turn engine, played over WebSockets.

**▶️ [Live demo](https://spades-server.vercel.app)** — open it in two browser windows to play against yourself.

---

## Features

- **Rooms:** create a room and share its code; up to four players join, and a player who
  disconnects is shown to the others as offline
- **Bidding:** players bid in turn; the highest bidder picks the trump suit, and if everyone
  passes the dealer must take the hand at 4
- **Trick play:** the server enforces follow-suit, the must-beat rule (play higher in the led
  suit when you can) and when trump may be played, then resolves the trick winner
- **Turn engine:** the server owns whose turn it is and which phase the hand is in; a bid or
  card sent out of turn is rejected
- **Scoring (Batak rules):** the bid winner scores bid × 10 plus one per extra trick, or loses
  bid × 10 on a miss; the others score 10 per trick and lose bid × 10 if they take none;
  totals carry across rounds
- **Live sync:** every client sees each change immediately over Socket.IO

## Architecture

The design is **server-authoritative**: clients never compute game state. They send
intents ("I bid 4", "I play the 9 of hearts") and the server validates them against the
rules, mutates the authoritative state, and broadcasts the result. This is what keeps a
card game honest — a modified client cannot see other hands or play an illegal card.

```mermaid
flowchart LR
    C1["Client 1"] <-->|Socket.IO| S
    C2["Client 2"] <-->|Socket.IO| S
    C3["Client 3"] <-->|Socket.IO| S
    C4["Client 4"] <-->|Socket.IO| S
    S["Express + Socket.IO server"] --> GR["GameRoom<br/>players · seats · lifecycle"]
    GR --> SG["SpadesGame<br/>deal · bidding · trick &amp; trump rules · scoring"]
    SG -->|"authoritative state"| S
```

`GameRoom` owns the lobby concerns — who is seated, joining and leaving, when a hand can
start. `SpadesGame` is pure game logic: dealing, bid validation, legal-move checks, trick
resolution and scoring. Keeping them separate means the rules can be tested without a
socket connection (there are no automated tests yet), and the transport can change without
touching the ruleset.

## Tech stack

**Server** — Node.js · Express · Socket.IO · uuid
**Client** — web client (React + Tailwind CSS) with `socket.io-client`

## Project structure

```
server/
  server.js          Express + Socket.IO wiring, event handlers
  game/
    GameRoom.js      room lifecycle, seating, player tracking
    SpadesGame.js    dealing, bidding, trump & trick rules, scoring
client/
  src/               web client
```

## Running locally

```bash
# server
cd server
npm install
npm start          # http://localhost:3001

# client (in a second terminal)
cd client
npm install
npm start          # http://localhost:3000
```

## License

MIT — see [LICENSE](LICENSE).

---

Built by **Elif Konak** — [portfolio](https://elifkk14.github.io) · [LinkedIn](https://www.linkedin.com/in/elif-konakk/)
