# Engineering Challenges

## 1. One simple model for the board

**Problem:** rules, bots and animation all need to agree on where every token is.

**Approach:** a token position is a single number: in base, on the shared track, in the home column or finished.

**Trade-off:** screen coordinates are derived separately.

**Outcome:** rules and bot logic are small and testable.

## 2. The same game online and offline

**Problem:** online play should not require a second implementation of the rules.

**Approach:** the controller talks to a match backend interface; a Firestore match service implements it for online games.

**Trade-off:** network state has to be reconciled with local turns.

**Outcome:** offline, bot and online matches share one engine.

## 3. Fair seating

**Problem:** players choose colours, and two-player games should sit face to face.

**Approach:** seats keep free choices and the rest are assigned, with opposite corners for two players.

**Trade-off:** assignment rules must handle every room size.

**Outcome:** consistent boards for every player.
