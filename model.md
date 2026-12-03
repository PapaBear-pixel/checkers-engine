# Tiny checkers engine — model notes (v11, 3 Dec 2026)

An original alpha-beta engine in one `main.py` (Python 3.13, stdlib
only), written for the 4,096-byte cap. `main.py` as installed is a
compressed payload: `import zlib,base64;exec(zlib.decompress(...))`
(2,775 bytes total) — the rules explicitly allow a compressed payload,
and the payload decompresses to the readable source kept at
`~/workspace/makefun/tiny-checkers-01-test/v8/v11.py` (4,646 bytes).
It plays the env protocol (`POST /game`, `/move`, `/resign`) and
searches to a fixed node budget, never to a clock, so a replayed trial
plays the same moves.

## Moves

The 32 dark squares are indexed 0–31, rank by rank from Black's side.
Neighbour and jump tables are precomputed once. Captures are compulsory
and maximal; a man crowned mid-jump stops there. The generator is tested
on the start position, single/double jumps, compulsory capture, kings
moving all four ways, men jumping forward only, and crowning.
Jump paths are built in place (append/pop, tuple copied only at a
terminal jump) to cut allocations.

## Search

Negamax alpha-beta, iterative deepening (depths 1–12), flat node budget
of 16,000 nodes per move (v11 changed this from the tiered 30k/20k/12k
of v10: the tiered budget starved the late games against the strong
levels, which are the games that set the Elo). A transposition table
(board, side to move, plies since the last capture) stores depth, score,
bound and best move. Ordering: table move, captures (most pieces first),
killers, history. Principal variation search and late move reduction
(reduce late quiet moves at depth>=3, re-search if they fail high) are
used. Quiescence extends through every forced capture (cap 12 plies).
The 40-ply no-capture rule is part of the search: a node at 40 plies
since a capture scores a draw. A lone legal move is played at once.
`bm()` snapshots the board (and the incremental-eval state) and restores
it if the node budget aborts a search — without this, the board was left
mutated by the aborted search path (found 3 Dec; it had invalidated all
earlier head-to-head matches, whose deltas were discarded).

## Evaluation

Material (man 100, king 130) plus piece-square terms, maintained
incrementally in `ap()`/`un()` so leaf eval is O(1): men gain 3 per rank
advanced, +4 for holding the back rank, +12 on the rank before crowning;
kings gain +8 on the four central squares (d4, f4, c5, e5). The score is
scaled up as pieces come off, so a material lead counts for more in the
endgame, and quiet leaves add +3 per legal move (mobility). Score is from
Black's point of view, negated for White to move.

## Measured strength (3 Dec 2026)

- v7 baseline: ~1,161 Elo (practice trial-2).
- v11: full-BG 32-game match vs v7: 5W 26D 1L, Elo diff ~+44.
  Practice trials: trial-3 (v10) 1,248; trial-4 (v10) 1,128;
  trial-5 (v11) 1,226. Best estimate ~1,200 ± 60.
- Still ~200 short of the ~1,450 paid-places line and ~320 short of
  #10 (1,520). Losses are slow material bleed to multi-jump tactics the
  stronger house levels see and this engine doesn't — a search-depth /
  efficiency gap, not one eval term. 16 eval/search variants were
  screened; none moved Elo by more than ~±40. A bitboard rewrite was
  prototyped and abandoned: same speed as the list board in Python.
