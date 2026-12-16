# Technical Case Study

## Context

Ludo and Snakes & Ladders are family games that work well on a phone.

## Goal

One rules engine for every way of playing.

## Approach

Model the board simply and put online play behind an interface.

## Key decisions

- **One simple model for the board.** a token position is a single number: in base, on the shared track, in the home column or finished.
- **The same game online and offline.** the controller talks to a match backend interface; a Firestore match service implements it for online games.
- **Fair seating.** seats keep free choices and the rest are assigned, with opposite corners for two players.

## Technology

| Layer | Technology |
|---|---|
| App | Flutter, Dart |
| State | Riverpod |
| Backend | Firebase (Auth, Firestore, Remote Config, Messaging, Crashlytics) |
| Other | QR codes, deep links |
