<p align="center"><img src="assets/icon.png" width="112" alt="Tehope icon"></p>

<h1 align="center">Tehope</h1>
<p align="center"><b>Offline Texas Hold'em against five bot players.</b><br>
A Flutter game for Android, iOS and the web.</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p align="center"><img src="assets/promo/promo.gif" width="720" alt="Tehope promo"></p>

> This is the public showcase for the project. The source code is in a private repository.

**[Live demo](https://tehope.vercel.app)**

## About

Tehope is a six-handed No-Limit Texas Hold'em game you play alone against five bots. It needs no account and no internet, and there are no ads. You pick a table, buy in with coins from your balance, and play hand after hand; what is left in front of you goes back to your balance when you leave. Your statistics build up as you play, so you can see how you play.

The app has no image, font or sound files. The cards, chips, avatars and table are all drawn in code.

## Features

- **Five tables.**
  - The Practice Table is free.
  - Four tables have buy-ins: Kopi Corner (blinds 5/10), Night Market (10/20), Harbor Lights (25/50) and Skyline Lounge (100/200).
- **Bankroll.** You start with 5,000 coins and can claim a 1,000-coin bonus once a day. A table stays locked until you can afford its buy-in.
- **Five bots, three styles:**
  - Ayu and Dodi play steady;
  - Bima and Eka play tight;
  - Citra plays loose and aggressive.
- **Full no-limit betting.** Fold, check or call, and raise. Raises have Min, ½ pot, Pot and All-in presets, plus a slider for any amount.
- **A complete Hold'em engine.**
  - Dealer button and blinds.
  - Side pots for players who are all in.
  - Showdowns ranked on the best five cards.
  - Split pots.
- **Your statistics:**
  - hands played, VPIP, PFR, 3-bet and steal;
  - aggression and fold rate;
  - went to showdown, won at showdown, won when saw the flop;
  - time at the table.

  Tap any statistic to see what it means.
- **Progress.** XP and levels, your biggest pot, and a player name you can change.
- Everything is saved on the device.

## Previews

| | |
|---|---|
| ![](assets/previews/preview-1.png) | ![](assets/previews/preview-2.png) |
| ![](assets/previews/preview-3.png) | ![](assets/previews/preview-4.png) |
| ![](assets/previews/preview-5.png) | ![](assets/previews/preview-6.png) |

## Screenshots

These were taken from the web build at phone size (390 × 844).

| Lobby | Daily bonus claimed | Table |
|---|---|---|
| ![](assets/screenshots/lobby.png) | ![](assets/screenshots/bonus.png) | ![](assets/screenshots/table.png) |
| **Raise panel** | **You win the pot** | **All-in showdown** |
| ![](assets/screenshots/raise.png) | ![](assets/screenshots/showdown-win.png) | ![](assets/screenshots/showdown-allin.png) |
| **Statistics** | **More statistics** | |
| ![](assets/screenshots/stats.png) | ![](assets/screenshots/stats-more.png) | |

## Tech stack

| Part | Technology |
|---|---|
| App | Flutter, Dart 3, Material 3 |
| State | `provider` |
| Storage | `shared_preferences` (profile, coins, statistics) |
| Graphics | `CustomPainter`: cards, chips, avatars and the table are drawn in code |
| Platforms | Android, iOS, web |
| Quality | `flutter analyze` clean; unit tests for the hand evaluator and widget tests for the lobby, bonus and buy-in |

## How it works

- **Game engine.** The game logic is plain Dart with no Flutter code in it. It deals the cards, runs each betting round, keeps track of what every player has put in, splits the pot into side pots and pays the winners.
- **Hand evaluator.** It finds the best five cards out of seven and compares hands, including kickers.
- **Bots.** Each bot rates its hand: before the flop from its two cards, after the flop from its best made hand. It weighs that against the price of calling, with its own style and a bit of randomness, so bots don't always play the same hand the same way.
- **Statistics.** A recorder watches every hand and counts the events behind each statistic, for example voluntarily putting chips in before the flop, raising before the flop, or reaching a showdown.

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
client reviews.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Author

**Alvin Ahmad** · [github.com/qalvinahmad](https://github.com/qalvinahmad)

Tehope is an original game. All of its code, art and text were made for this project.
