<div align="center">

<img src="assets/branding/app-icon.webp" alt="Ludo Pow! icon" width="110" />

# Ludo Pow!

**Comic-style Ludo and Snakes & Ladders: online, with friends or against the computer.**

**Mobile · Coming soon**<br/>
Flutter · Dart · Firebase

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)

<img src="assets/screenshots/ludo-pow-boards.webp" width="400" alt="Promotional art of a Ludo board and a Snakes and Ladders board" />
&nbsp;&nbsp;&nbsp;
<img src="assets/screenshots/ludo-pow-play-online.webp" width="400" alt="Promotional art with play online and play with friends buttons" />
<br/><sub>Promotional artwork, not screenshots.</sub>

</div>

---

## Coming Soon

Ludo Pow! is coming soon.

<!-- fw-sale:start -->
## Reach & Availability

| | |
|---|---|
| **Product sale** | This is a Future Watch product and it is **available to buy or license** for your own business. [Ask about buying Ludo Pow](https://futurewatch.co/contact?type=product&ref=ludo-pow) or email [hassanalialvi1117@gmail.com](mailto:hassanalialvi1117@gmail.com). |
<!-- fw-sale:end -->

## Product at a Glance

| | |
|---|---|
| **What it is** | Board games with online and offline play |
| **Availability** | Coming soon |
| **Variants** | Classic, Arrow, Blitz, Master, plus Snakes & Ladders |
| **Languages** | English, Arabic, Spanish, Hindi, Indonesian |
| **Coins** | Virtual, with no cash value |

## Product Showcase

The images are promotional artwork, not screenshots.

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/ludo-pow-boards.webp" width="420" alt="Promotional art of a Ludo board and a Snakes and Ladders board"/><br/><sub><b>Two games</b><br/>Ludo and Snakes & Ladders</sub></td>
    <td align="center"><img src="assets/screenshots/ludo-pow-play-online.webp" width="420" alt="Promotional art with play online and play with friends buttons"/><br/><sub><b>Play</b><br/>Online or with friends</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/ludo-pow-friends.webp" width="420" alt="Promotional art of friends around a Ludo board"/><br/><sub><b>Friends</b><br/>Play together</sub></td>
    <td align="center"><img src="assets/screenshots/ludo-pow-modes.webp" width="420" alt="Promotional art of Snakes and Ladders with play modes"/><br/><sub><b>Modes</b><br/>Online, friends, computer</sub></td>
  </tr>
</table>

## Key Features

- **Play modes.** Online matches, private rooms with a share code, or offline against bots.
- **Social.** Friends, in-match chat and emoji reactions.
- **Progression.** Daily bonus, missions, levels and cosmetics.

## Engineering Highlights

### One simple model for the board
- **Problem:** rules, bots and animation all need to agree on where every token is.
- **Approach:** a token position is a single number: in base, on the shared track, in the home column or finished.
- **Outcome:** rules and bot logic are small and testable.

### The same game online and offline
- **Problem:** online play should not require a second implementation of the rules.
- **Approach:** the controller talks to a match backend interface; a Firestore match service implements it for online games.
- **Outcome:** offline, bot and online matches share one engine.

### Fair seating
- **Problem:** players choose colours, and two-player games should sit face to face.
- **Approach:** seats keep free choices and the rest are assigned, with opposite corners for two players.
- **Outcome:** consistent boards for every player.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Ludo Pow! system overview" width="900" />
</p>

```mermaid
flowchart TD
    subgraph L0["Screens"]
        N0_0["Lobby"]
        N0_1["Board"]
        N0_2["Shop"]
        N0_3["Friends"]
    end
    subgraph L1["Engine"]
        N1_0["Rules"]
        N1_1["Variants"]
        N1_2["Bots"]
    end
    subgraph L2["Backend"]
        N2_0["Rooms"]
        N2_1["Matches"]
        N2_2["Chat"]
    end
    subgraph L3["Services"]
        N3_0["Firebase"]
        N3_1["Ads"]
        N3_2["Push"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State | Riverpod |
| Backend | Firebase (Auth, Firestore, Remote Config, Messaging, Crashlytics) |
| Other | QR codes, deep links |

## Documentation

| Read | For |
|---|---|
| [Product overview](docs/PRODUCT_OVERVIEW.md) | What it does and for whom |
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | Context, approach and key decisions |
| [Architecture](docs/ARCHITECTURE.md) | Layers and flows |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |

## Source Code

This repository is a portfolio showcase for an application that is coming soon. Its source code is maintained privately. See [RIGHTS.md](RIGHTS.md) for usage terms.
