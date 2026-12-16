# Architecture

A shared engine with local and online match backends.

![System overview](../assets/diagrams/system-overview.svg)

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

## Layers

| Layer | Parts |
|---|---|
| Screens | Lobby, Board, Shop, Friends |
| Engine | Rules, Variants, Bots |
| Backend | Rooms, Matches, Chat |
| Services | Firebase, Ads, Push |

## Main flow

1. A player creates or joins a match.
2. Turns are applied to the engine.
3. Online moves are shared through the match service.
4. Results award virtual coins and progress.

The labels here are conceptual. They do not reproduce production identifiers.
