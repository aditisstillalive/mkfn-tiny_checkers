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
  captures and quiet moves come from whole-board shifts.
- Search: iterative-deepening PVS, transposition table probed before move
  generation, killer and history ordering, late-move reductions, forced
  captures searched past the horizon, the 40-ply no-capture and 400-ply
  rules inside the tree; mate scores prefer the shortest win.
- Eval: tapered piece-square tables for men and kings (opening and
  endgame), tempo and a trade-down term, fitted by logistic (Texel)
  regression on self-play outcomes; the score fades toward the 40-ply
  draw as quiet plies pile up.
- Time: a fixed node count for the trial, shared over games and moves
  with a floor for endgame moves, and a fixed-size ponder while the house
  thinks. No clock is read, so a replay plays the same moves.

MIT licensed, see LICENSE.
