# tiny checkers

[![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/aditisstillalive/mkfn-tiny_checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/aditisstillalive/mkfn-tiny_checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

An English draughts (8x8 checkers) engine in at most 4,096 bytes of
Python 3.13 standard library, entered in the make.fun bounty
tiny-checkers-01-run-20261201.

`main.py` is the engine packed by `makefun compress` (an LZMA stream and
a two-line unpacker); its readable source travels with the transcripts.

- Board: 36-bit padded bitboards, so every diagonal is a shift by 4 or 5;
  captures and quiet moves are found with whole-board shifts.
- Search: iterative-deepening PVS with a transposition table, killer and
  history ordering, late-move reductions, forced captures searched past
  the horizon, and the 40-ply no-capture and 400-ply rules inside the
  tree. Mate scores prefer the shortest win.
- Budget: a fixed node count for the whole trial shared out over the
  games and moves left, never a clock, so a replay plays the same moves.

MIT licensed, see LICENSE.
