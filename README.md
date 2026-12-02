<p align="center">
  <img src="media/title.jpg" alt="Kırk Gece" width="100%">
</p>

# Kırk Gece

> **The village sleeps. The legends wake.** An online multiplayer digital card game inspired by Anatolian folklore. You play as one of the creatures of the night, and the villagers are your enemies.

![Unity](https://img.shields.io/badge/Unity-6-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Steam](https://img.shields.io/badge/Steam-P2P%20multiplayer-1B2838?logo=steam&logoColor=white)
![Tests](https://img.shields.io/badge/tests-500%2B%20automated-2EA44F)
![Status](https://img.shields.io/badge/status-complete%2C%20not%20yet%20released-C9A227)

Built by a team of two: [Deniz Bora Uğur](https://github.com/Deniz3448) and [Ahmet Emin](https://github.com/ahmetemin95), September – November 2026.
The game is complete and playable. It has not been released yet, and the source code is private. This repository is a showcase.

---

## The game

- **3–5 players**: online with friends, or solo against bots
- Play as a **Cin, Koca Ayak, Hortlak or Peri**. Kick open doors, fight villagers, trade and bargain with other players, and be the first to reach level 10
- Each round brings a new **Night card** that changes the rules of the table for that round
- An original card set and a full 3D table, characters and animations

<p align="center">
  <img src="media/table.jpg" alt="The table during a match" width="49%">
  <img src="media/fight.jpg" alt="A fight against a villager" width="49%">
</p>
<p align="center">
  <img src="media/characters.jpg" alt="Playable characters" width="98%">
</p>

## Engineering highlights

**Rules engine separated from Unity.**
All game rules live in a plain C# core assembly that knows nothing about rendering. Every action is a command, the engine checks whether it is legal, applies it and emits events. The Unity layer only draws those events. The same engine runs in the client, on the host and inside the tests.

**500+ automated tests.**
EditMode and PlayMode tests cover the rules, combat, turn flow, networking messages and parts of the UI layout. Every change to the rules goes through this suite.

**Bots and a balance simulator.**
Heuristic bot opponents play with the same command API as humans. A match runner plays bot-vs-bot games with fixed random seeds, so every match is reproducible, and writes balance reports with win rates per character and per seat. We used these reports to tune cards.

**Online multiplayer over Steam peer-to-peer.**
- The host's own game runs the server, so there is no separate server process and no IP address to share. Friends join through Steam.
- Every message is tagged with the sender's identity as verified by Steam.
- If the host drops in the middle of a match, another player rebuilds the room from their own state and takes over as host, and the others rejoin automatically.
- If a player disconnects, a bot plays their seat until they reconnect. A turn timer keeps the game moving.

## Architecture

```
KirkGece.Core          rules engine: state, commands, legality, combat, turn flow, seeded RNG
KirkGece.Bots          bot brains, match runner, balance reports
KirkGece.Net           lobby, rooms, host hub, host migration, Steam transport
KirkGece.Presentation  3D table, cards, characters, animation
KirkGece.UI            menus and HUD (UI Toolkit)
Tests                  EditMode + PlayMode suites
```

## Team

We worked in one shared Git repository with feature branches and merges. The commits are split roughly evenly between the two of us (~200 in total).

| | |
|---|---|
| **Both** | rules engine, combat and card rules, test suite |
| **Deniz Bora Uğur** | first online layer (lobby, rooms, server), Night card system and content, 3D room and lighting, rigged and animated character figures, menus and HUD |
| **Ahmet Emin** | Steam online (join by code, host migration, voice chat), bots and balance tools, match flow features (drag and drop, fight preview), sound and music, trailer |

---

<p align="center"><i>© 2026 Deniz Bora Uğur & Ahmet Emin. All rights reserved.</i></p>
