# Felt Notes solved preflop spots: open dataset

Solved 6-max, 100bb cash-game preflop spots (facing one limper, facing a
3-bet) whose flops are valued by our own heads-up flop + turn + river solves.
Everything here is produced by solver code in this repository
(`tool/solver/`), reproducible with one command (`tool/solve_all.sh`). No
third-party solver output is used anywhere in the data.

License: **CC BY 4.0** (see `LICENSE-DATA`). Credit "Felt Notes,
https://github.com/sagearbor/texasHoldemGTO".

Generated: 2026-11-01. Total compute: 71 h of flop solving (43 h wall clock) on an Apple M4 (10 cores).

## Files

| File | What | Size |
|---|---|---|
| `preflop.json` | every solved preflop game: hero strategy and per-action EVs by hand class, every other decision node (limper, seats behind, 3-bettor) with its reach, exploitability, fixed-point and validation gates | 444 KB |
| `postflop.json` | per pot type: per hand class flop EV, equity and realisation for both players (weighted over the flop set), per-flop exploitability, the flop set, the c-bet benchmark | 294 KB |

Hand classes are indexed `row * 13 + col` on the usual 13x13 grid (row/col
0 = ace; suited above the diagonal, offsuit below; `classes` in
`preflop.json` lists the names). EVs are in big blinds relative to the start
of the hand (folding a posted blind = minus the blind).

## Results

| Spot | id | Hero plays | Nash gap (bb/hand) | Worst flop expl. (% pot) | Fixed-point delta | Passed |
|---|---|---|---|---|---|---|
| BB vs UTG limp: raise 5bb / check | `cash-limp1-BB` | Raise 5bb 15%, Check 85% | 0.000020 | 0.968 | 0.0064 | yes |
| SB vs UTG limp: iso 5bb / complete / fold | `cash-limp1-SB` | Iso 5bb 14%, Complete 38%, Fold 48% | 0.000019 | 0.969 | 0.0048 | **no** |
| BTN vs UTG limp: iso 4bb / overlimp / fold | `cash-limp1-BTN` | Iso 4bb 22%, Overlimp 10%, Fold 68% | 0.000019 | 0.97 | 0.0058 | yes |
| CO vs UTG limp: iso 4bb / overlimp / fold | `cash-limp1-CO` | Iso 4bb 18%, Overlimp 4%, Fold 78% | 0.000024 | 0.97 | 0.0079 | **no** |
| UTG open, BTN 3-bets 7.5bb | `cash-3b-UTG-ip` | 4-bet 25bb 18%, Call 51%, Fold 31% | 0.000018 | 0.97 | 0.0396 | **no** |
| UTG open, BB 3-bets 10bb | `cash-3b-UTG-blinds` | 4-bet 22bb 18%, Call 33%, Fold 49% | 0.000019 | 0.97 | 0.0205 | **no** |
| CO open, BTN 3-bets 7.5bb | `cash-3b-CO-BTN` | 4-bet 25bb 18%, Call 52%, Fold 29% | 0.000032 | 0.97 | 0.0154 | **no** |
| CO open, BB 3-bets 10bb | `cash-3b-CO-blinds` | 4-bet 22bb 16%, Call 33%, Fold 52% | 0.000020 | 0.969 | 0.0925 | **no** |
| BTN open, SB 3-bets 10bb | `cash-3b-BTN-SB` | 4-bet 22bb 16%, Call 51%, Fold 33% | 0.000018 | 0.967 | 0.1661 | **no** |
| BTN open, BB 3-bets 10bb | `cash-3b-BTN-BB` | 4-bet 22bb 14%, Call 39%, Fold 48% | 0.000025 | 0.97 | 0.0646 | **no** |
| SB open 3bb, BB 3-bets 9bb | `cash-3b-SB-BB` | 4-bet 25bb 19%, Call 41%, Fold 40% | 0.000054 | 0.966 | 0.0311 | **no** |

`Nash gap` is the sum of every player's best-response gain against the
published strategies, in bb per hand dealt into the spot, *within the model
below* (the error of the model itself is not included). `Worst flop expl.`
is the largest exploitability of any flop solve feeding the spot (its own
pots and the pots it borrows tables from), % of the pot. `Fixed-point
delta` is the share of the hero's hands whose strategy would still move if
the preflop game were re-solved with the flop tables measured on the
published ranges (undamped; see Method).

Spots that fail a validation gate are published with `passed: false` and the
app keeps its previous hand-authored chart for them.

### Flop solves: exploitability

| Pot type | Pot (bb) | Flops | Exploitability, % pot (min-max) | Correction solves | Iterations (median) | Compute (h) |
|---|---|---|---|---|---|---|
| `3BP:BTN-BB` | 20.5 | 54 | 0.72-0.93 | 0.50-0.97 | 75 | 2.6 |
| `3BP:BTN-SB` | 21 | 54 | 0.77-0.97 | 0.52-0.97 | 73 | 2.8 |
| `3BP:CO-BB` | 20.5 | 54 | 0.71-0.96 | 0.53-0.97 | 76 | 1.8 |
| `3BP:CO-BTN` | 16.5 | 54 | 0.68-0.96 | 0.70-0.97 | 77 | 1.5 |
| `3BP:SB-BB` | 18 | 54 | 0.78-0.94 | 0.76-0.97 | 71 | 2.0 |
| `3BP:UTG-BB` | 20.5 | 54 | 0.65-0.97 | 0.54-0.97 | 85 | 1.2 |
| `3BP:UTG-BTN` | 16.5 | 54 | 0.68-0.97 | 0.55-0.97 | 78 | 1.0 |
| `4BP:BTN-BB` | 44.5 | 54 | 0.24-0.88 | 0.26-0.89 | 50 | 0.5 |
| `4BP:BTN-SB` | 45 | 54 | 0.26-0.81 | 0.27-0.88 | 50 | 0.5 |
| `4BP:CO-BB` | 44.5 | 54 | 0.31-0.95 | 0.20-0.96 | 50 | 0.3 |
| `4BP:CO-BTN` | 51.5 | 54 | 0.22-0.97 | 0.26-0.97 | 50 | 0.4 |
| `4BP:SB-BB` | 50 | 54 | 0.25-0.95 | 0.25-0.96 | 50 | 0.7 |
| `4BP:UTG-BB` | 44.5 | 54 | 0.27-0.86 | 0.29-0.96 | 50 | 0.2 |
| `4BP:UTG-BTN` | 51.5 | 54 | 0.18-0.95 | 0.23-0.97 | 50 | 0.4 |
| `ISO:BB-UTG` | 10.5 | 54 | 0.64-0.95 | 0.60-0.97 | 105 | 5.9 |
| `ISO:BTN-UTG` | 9.5 | 54 | 0.73-0.97 | 0.76-0.97 | 92 | 3.1 |
| `ISO:CO-UTG` | 9.5 | 54 | 0.74-0.97 | 0.76-0.96 | 96 | 3.1 |
| `ISO:SB-UTG` | 11 | 54 | 0.75-0.95 | 0.61-0.97 | 100 | 5.1 |
| `LIMP:BB-UTG` | 2.5 | 54 | 0.87-0.97 | 0.77-0.97 | 125 | 14.9 |
| `SRP:BTN-BB` | 5.5 | 54 | 0.85-0.97 | 0.80-0.97 | 105 | 4.1 |
| `SRP:CO-BB` | 5.5 | 54 | 0.88-0.97 | 0.82-0.97 | 109 | 3.0 |
| `SRP:CO-BTN` | 6.5 | 54 | 0.83-0.97 | 0.78-0.97 | 110 | 4.4 |
| `SRP:SB-BB` | 6 | 54 | 0.83-0.96 | 0.78-0.95 | 118 | 7.0 |
| `SRP:UTG-BB` | 5.5 | 54 | 0.74-0.97 | 0.84-0.97 | 109 | 1.9 |
| `SRP:UTG-BTN` | 6.5 | 54 | 0.66-0.95 | 0.71-0.97 | 123 | 2.5 |

### Acceptance checks (independent of the pipeline)

A spot reaches the app only if it passes the pipeline gates below **and**
`tool/solver/acceptance.py`, run from the main branch at merge time
(`--write` records `accepted` per spot). Those checks are poker facts and
convergence tests: at least 40 flops per pot type, every flop solve under
1% of the pot exploitable, the strategy is a best response to its own EVs,
a bigger pair / better kicker / suited version is never worth more than
0.05bb less, AA/KK never fold, trash never raises a limper, the CO/BTN fold
weak offsuit hands to a limper, and the CO plays tighter than the BTN.

### Validation gates

Checked in the pipeline (`tool/solver/validate.py`) and again on the shipped
file by `test/solved_data_test.dart`:

* AA and KK never fold (the BB facing a limper always raises them).
* Preflop Nash gap below 0.001bb per hand; in the multiway limp games every
  player's own best-response gain is below 0.001bb too.
* Every flop solve feeding the spot is under 1% of the pot exploitable.
* Fixed point: at most 5% of the hero's hands (combo- and reach-weighted)
  move when the game is re-solved with the flop tables measured on the
  published ranges, undamped.
* Trash (72o, 82o, 92o, 32o, 42o, 83o, T2o, J3o) never iso-raises a limper.
* Facing a limper, the CO and BTN fold offsuit junk (K2o-K3o, Q2o-Q4o,
  J2o-J4o, T2o-T4o, 92o-94o, 82o-84o, 72o-73o, 62o, 52o, 42o, 32o) at least
  95% of the time.
* SB facing a limper: 86s is not a 100% complete, and at least two suited
  connectors mix.
* CO facing a limper plays tighter than the BTN (more players behind it),
  and its iso range is no wider.
* Facing a limper, every seat behind the hero is a solved player that can
  raise over the hero's limp or complete and 3-bet its iso (the v1 model
  folded them, which overrated overlimping).
* Borrowed flop tables (see Method): re-solving with a second, equally
  plausible donor pot for every borrowed table moves at most 5% of the
  hero's hands.
* Pairs: the aggressive action's EV never drops by more than 0.1bb from a
  smaller pair to the next bigger one.
* Dominance: a bigger pair, a better kicker (AK > AQ > AJ > AT > A9, KQ > KJ >
  KT > K9, QJ > QT > Q9, JT > J9) or the suited version of a hand is never
  worth more than 0.05bb less (best action's EV).
* Facing a 3-bet, AA and KK 4-bet (together at least one full combo-weight),
  and QQ and AKs never fold.
* Flop benchmark (reported, see below): BTN vs BB single-raised pot on an
  A-high dry flop should c-bet often and mostly small.

| Spot | Failed gates |
|---|---|
| `cash-limp1-BB` | none |
| `cash-limp1-SB` | SB: 86s not 100% complete (86s complete 1.000); SB: suited connectors mix (mixed: []) |
| `cash-limp1-BTN` | none |
| `cash-limp1-CO` | dominance: a bigger pair / better kicker / suited hand is never worth 0.05bb less (QTs +0.475 > QJs +0.309) |
| `cash-3b-UTG-ip` | pairs: aggressive EV never drops more than 0.1bb with a bigger pair (66 -2.496 vs 77 -4.415); dominance: a bigger pair / better kicker / suited hand is never worth 0.05bb less (88 -1.467 > 99 -1.529; 55 -0.627 > 66 -1.812) |
| `cash-3b-UTG-blinds` | pairs: aggressive EV never drops more than 0.1bb with a bigger pair (77 -2.768 vs 88 -3.430); dominance: a bigger pair / better kicker / suited hand is never worth 0.05bb less (55 -1.590 > 66 -2.499) |
| `cash-3b-CO-BTN` | dominance: a bigger pair / better kicker / suited hand is never worth 0.05bb less (55 -0.328 > 66 -0.968; 22 -1.211 > 33 -1.375; KTs -1.318 > KJs -1.381; QTs -1.403 > QJs -1.756) |
| `cash-3b-CO-blinds` | fixed point: under 5% of hero's hands move between the last two rounds (0.0925); dominance: a bigger pair / better kicker / suited hand is never worth 0.05bb less (66 -1.616 > 77 -1.816; 55 -1.279 > 66 -1.616; 22 -2.125 > 33 -2.482; QTs -1.915 > QJs -2.352) |
| `cash-3b-BTN-SB` | fixed point: under 5% of hero's hands move between the last two rounds (0.1661); dominance: a bigger pair / better kicker / suited hand is never worth 0.05bb less (33 -0.693 > 44 -1.120; J9s -1.081 > JTs -1.342) |
| `cash-3b-BTN-BB` | fixed point: under 5% of hero's hands move between the last two rounds (0.0646); pairs: aggressive EV never drops more than 0.1bb with a bigger pair (33 -3.045 vs 44 -3.912); dominance: a bigger pair / better kicker / suited hand is never worth 0.05bb less (22 -1.674 > 33 -1.789; QTs -1.197 > QJs -1.496) |
| `cash-3b-SB-BB` | pairs: aggressive EV never drops more than 0.1bb with a bigger pair (22 -3.787 vs 33 -4.452); dominance: a bigger pair / better kicker / suited hand is never worth 0.05bb less (55 -0.882 > 66 -1.021; QTs -1.825 > QJs -2.205) |

### Flop benchmark: A-high dry single-raised pot

BTN (in position) after the BB checks, single-raised pot, ranges from the solved BTN-vs-BB 3-bet game:

| Flop | Check | Bet 33% | Bet 75% | Flop expl. (% pot) | Iterations |
|---|---|---|---|---|---|
| As7d2c | 3% | 95% | 1% | 0.14 | 281 |
| Ah8c3d | 3% | 95% | 2% | 0.14 | 261 |

Reference: full-tree solvers put BTN vs BB on A-high dry boards at roughly 80%+ c-bets, almost all with the small size. With the solved preflop ranges the pipeline gets 99% (A72r) and 96% (A83r) c-bets, about 94% of hands small: high frequency and mostly small, so the benchmark the earlier flop+turn attempt failed (about 50%) passes. Caveats: the ranges come from the last fixed-point round of the BTN-vs-BB 3-bet game, which had not settled (see Limitations); the BB flats about as often as in the app's chart (53% vs 52% of hands) but with a different mix, and the frequency overshoots the reference. With the chart ranges instead, the same tree gives 58% (44% small, 14% big), see the cross-check below, so the benchmark result is sensitive to the BB's flat range.

### Cross-check

TexasSolver (github.com/bupticybee/TexasSolver, AGPL) was built locally,
outside this repository, and used only as an independent check; none of its
code or output is in this dataset or the app. Test spot: BTN vs BB
single-raised pot on As7d2c, pot 5.5bb, 97.5bb behind, the app's BTN open
chart vs the chart BB flat range, a tree as close to ours as TexasSolver's
menu allows (flop 33% / 75% for the BTN, no BB donk, 75% turn and river
bets, pot-size raises, all-in options; TexasSolver rounds bets to whole
chips).

| Solver | Exploitability (% pot) | BTN after BB checks: check / bet 33% / bet 75% |
|---|---|---|
| TexasSolver, 125 iterations | 1.16 | 30% / 53% / 17% |
| Felt Notes postflop.cpp, raise 3x, 150 iterations | 0.47 | 42% / 44% / 14% |
| Felt Notes postflop.cpp, raise 6.4x (about pot), 125 iterations | 0.84 | 39% / 38% / 23% |

Both solvers agree on the shape (bet more often than not, small more than
big; big pairs and strong aces bet, weak kings and middle cards mix) and
differ by about 10 points in c-bet frequency, which is within what the
remaining tree differences (raise sizes, all-in options, chip rounding) and
convergence at about 1% of the pot move flop frequencies by. With these
chart ranges neither restricted tree reaches the 80%+ that full-tree solvers
report; with the pipeline's solved ranges our tree does (benchmark above).
The solver agrees with an independent one; the c-bet frequency is driven by
the ranges and the bet menu.

## Method

One pipeline, three solvers, iterated:

1. **Facing-a-3-bet games** (`tool/solver/preflop.py`): two-player games
   over the 169 hand classes with exact card-removal pair counts, solved
   with Discounted CFR (alpha 1.5, beta 0, gamma 2) until the Nash gap is
   below 2e-5bb per hand. Everyone not in the spot folds. Terminal values:
   * fold: the pot goes to the other player;
   * all-in preflop: pot x all-in equity (169x169 Monte Carlo table, 100k
     deals per class pair);
   * heads-up flop: pot x realisation-adjusted share
     `s = e R1 / (e R1 + (1 - e) R2)`, where `e` is the all-in equity of the
     two classes and `R` is the solved realisation factor (flop EV / (equity x
     pot)) of that class for that player in that pot type (step 3).
2. **Facing-a-limper games** (`tool/solver/multiway.py`, trees in
   `tool/solver/limp.py`): the hero, the limper and **every seat behind the
   hero** are solved players (the CO game has five: CO, UTG, BTN, SB, BB).
   * Over the hero's overlimp or complete each seat behind may raise (BTN
     to 5bb, blinds to 6bb; the BB may check); once one raises, the seats
     after it fold; the limper folds or calls; the hero folds, calls, or (if
     the limper folded) re-raises to 4x, which the raiser folds, calls (all-in
     equity, SPR about 2) or jams. Nobody raises: a three-way limped pot
     with the BB.
   * Over the hero's iso (4bb, 5bb from the SB) the BTN folds, calls or
     3-bets to 12bb, the SB folds or 3-bets to 15bb, the BB folds, calls or
     3-bets to 15bb; once one calls or 3-bets, the seats after it fold.
     After a 3-bet the limper folds and the hero folds, calls or 4-bets
     (2.2x in position, 2.5x out of position), then the 3-bettor folds,
     calls or jams. After a cold call the limper folds or calls (three-way
     pot). Nobody behind acts: the limper folds, calls or re-raises to 4x.
   * Card removal is exact between the hero and each opponent and ignored
     between two opponents (a star-shaped deal model; with two players it is
     exactly the model of step 1).
   * Three-way flops: share `e_i R_i / sum_j e_j R_j` from a 169^3 three-way
     equity tensor (10k Monte Carlo deals per class triple) and the
     aggressor's / callers' realisation tables of the matching heads-up pot;
     limped three-way pots use the BB's table for the first seat to act, the
     limper's for the last and their mean in between. This keeps the pot
     whole, so the game is zero-sum overall; it is a model, not a multiway
     solve.
   * Heads-up pots the limp games reach: the hero vs the limper after an iso
     (`ISO:<hero>-UTG`) and the BB's limped pot are solved (step 3). The
     rest borrow the table of the matching open-raise pot: hero iso, BTN or
     BB calls -> `SRP:<hero>-<seat>`; a seat 3-bets the iso ->
     `3BP:<hero>-<seat>` (`4BP` after a 4-bet); a seat raises the limps and
     the hero or limper calls -> that seat's own `ISO:<seat>-UTG` pot
     (raiser = aggressor table). The borrowing gate re-solves each game with
     a second donor for every borrowed table (e.g. `SRP:UTG-BTN` for
     `SRP:CO-BTN`); hero strategy change: `limp1-SB` 0.0224, `limp1-BTN` 0.0436, `limp1-CO` 0.0379.
   * CFR has no convergence guarantee with more than two players, so the
     Nash gap (sum of every player's best-response gain) is measured and
     gated like the heads-up games.
3. **Flop solves** (`tool/solver/postflop.cpp`): the full heads-up game from
   the flop to the river, every turn and river card dealt, exact hole-card
   combos with card removal, no card or action abstraction beyond the bet
   menu; Discounted CFR vectorised over combos, sorted-strength showdown
   evaluation; turn cards related by a suit symmetry of the flop are solved
   once (exact). Bet menu (fractions of the pot):
   * flop: the player in position may bet 33% or 75% after a check; the
     player out of position may bet 33% or 75% only if it made the last
     preflop raise (no donk bets);
   * turn and river: 75% for either player;
   * raises: to 3x the bet, one per street, then an all-in re-raise;
   * a bet or raise leaving less than 20% of the stack behind becomes all-in.
   Every solve runs until it is under 0.97% of the pot exploitable
   (checked by a best-response pass). Per class EVs are averaged over the
   flop set with its weights, giving `R`; every class with any weight in the
   range is in the solve, so `R` is measured, not sampled. Classes with a
   tiny share of the range are shrunk lightly toward a weighted linear fit of
   `R` on equity, which also fills classes that never reach the flop;
   clipped to [0.2, 2.0].
4. **Fixed point** between the preflop games and the flop tables:
   * round 0: the preflop games with starting tables (the v1 dataset's
     published tables; any table works, only the starting point changes);
   * pass A: every pot solved on 12 flops of the set (the heaviest
     of each stratum) with the round-0 ranges; round 1 re-solves the
     preflop games with those tables (a cheap way to start pass B near the
     fixed point; these tables are rank-biased and are not published);
   * pass B: every pot solved on all 54 flops with the round-1
     ranges; these are the EV tables published in `postflop.json`;
   * round k: the 14-flop correction subset (Qs9h7h, Ks4h4s, Ts8s6h, 9s6s3s, Ts7h2h, AsAhTd, Js5h3d, As6s2h, 8s7h5d, Ks8h4s, AsTh5d, KsJh8d, QsQh4h, 6s4h2d; chosen
     greedily from the set and re-weighted so it matches the population
     margins as closely as 14 flops can) is re-solved with the
     current ranges and the
     all-flop tables corrected by the change seen there,
     `R = R_B(all) + R_sub(now) - R_B(sub)`, damped with the previous
     round, and the preflop games are re-solved (continuing CFR from the
     previous round's regrets);
   * check: after each round the correction is measured on the current
     ranges and applied **undamped**; the share of hero hands that moves is
     the published `fixedPointDelta`.

   | Round | Damping | Hero delta vs previous round (max) | Undamped check (max) | Largest mean change in R |
|---|---|---|---|---|
| 2 | 1.0 | 0.4291 | 0.4218 | - |
| 3 | 1.0 | 0.4218 | 0.3997 | 0.2989 |
| 4 | 0.5 | 0.3098 | 0.3751 | 0.2492 |
| 5 | 0.333 | 0.2427 | 0.3465 | 0.0607 |
| 6 | 0.25 | 0.233 | 0.3489 | 0.0826 |
| 7 | 0.2 | 0.2596 | 0.3291 | 0.0408 |
| 8 | 0.167 | 0.1241 | 0.307 | 0.0263 |
| 9 | 0.143 | 0.1831 | 0.3097 | 0.0201 |
| 10 | 0.125 | 0.1884 | 0.3518 | 0.0222 |
| 11 | 0.111 | 0.1683 | 0.2766 | 0.0118 |
| 12 | 0.1 | 0.1729 | 0.3115 | 0.0143 |
| 13 | 0.091 | 0.1697 | 0.3172 | 0.0092 |
| 14 | 0.083 | 0.1955 | 0.3039 | 0.0076 |
| 15 | 0.077 | 0.2103 | 0.3115 | 0.0057 |
| 16 | 0.071 | 0.1555 | 0.3082 | 0.0078 |
| 17 | 0.067 | 0.1661 | 0.297 | 0.0086 |

**Flop set** (`tool/solver/flops.py`): the 22,100 flops are reduced to the
1,755 suit-isomorphism classes, split into 11 strata (unpaired rainbow and
two-tone by high card A / K / Q-J / T-or-lower, monotone, paired with a T+ or
lower pair); 54 representatives are allocated to the strata by
weight and chosen as weighted k-medoids over rank features (including
which ranks are on the board). Each representative's starting weight is the
share of flops nearest to it; a bounded calibration (each weight within
0.25x-4x of its start) then makes the set reproduce the exact population
stratum shares, the distribution of the highest card, and the probability
that each rank appears on the flop (largest error 2e-4). Without that, a
subset over-represents some ranks and biases the realisation of the
matching pocket pairs: v1's 11 flops valued 66 above 77.

| Flop | Stratum | Weight | Medoid weight |
|---|---|---|---|
| Js9s2h | QJ-twotone | 4.63% | 1.57% |
| AsJs9h | A-twotone | 3.82% | 1.95% |
| Ts7h2h | T--twotone | 3.77% | 2.12% |
| Ks4h4s | paired-low | 3.41% | 1.47% |
| 7s5h3h | T--twotone | 2.99% | 2.12% |
| 8s5h4s | T--twotone | 2.92% | 1.85% |
| Qs9h7h | QJ-twotone | 2.87% | 1.95% |
| Js9h6d | QJ-rainbow | 2.82% | 2.17% |
| 8s7h5d | T--rainbow | 2.75% | 1.74% |
| 9s6s3s | monotone | 2.71% | 1.70% |
| KsJh8d | K-rainbow | 2.60% | 1.95% |
| 5s3h3d | paired-low | 2.53% | 1.92% |
| Qs5h2s | QJ-twotone | 2.41% | 1.79% |
| KsQh7h | K-twotone | 2.35% | 1.79% |
| Ks8h4s | K-twotone | 2.35% | 2.01% |
| AsAhTd | paired-high | 2.31% | 2.21% |
| Ts5h2d | T--rainbow | 2.20% | 1.41% |
| JsJhTd | paired-high | 2.19% | 2.44% |
| AsQh3h | A-twotone | 2.14% | 1.74% |
| Ts2h2s | paired-low | 2.11% | 1.30% |
| QsQh4h | paired-high | 2.11% | 1.95% |
| As6s2h | A-twotone | 2.07% | 1.74% |
| Ks5h3h | K-twotone | 2.04% | 1.79% |
| AsQh7d | A-rainbow | 2.04% | 1.52% |
| AsKh8d | A-rainbow | 2.03% | 1.41% |
| Qs6h2d | QJ-rainbow | 1.94% | 1.30% |
| As6h3d | A-rainbow | 1.93% | 2.06% |
| KsTh4d | K-rainbow | 1.82% | 2.06% |
| Ks6h3d | K-rainbow | 1.54% | 1.95% |
| AsJs7s | monotone | 1.52% | 1.67% |
| Js5h3d | QJ-rainbow | 1.51% | 1.74% |
| 6s4h2d | T--rainbow | 1.46% | 1.95% |
| 9s6h3d | T--rainbow | 1.44% | 2.17% |
| KsJh6s | K-twotone | 1.41% | 1.79% |
| AsKh8s | A-twotone | 1.39% | 1.74% |
| QsTh4d | QJ-rainbow | 1.35% | 1.95% |
| Ts8h4d | T--rainbow | 1.28% | 1.85% |
| 9s8h4h | T--twotone | 1.20% | 1.52% |
| Qs8h7d | QJ-rainbow | 1.18% | 1.63% |
| AsTh5d | A-rainbow | 1.17% | 2.17% |
| QsTh3s | QJ-twotone | 1.17% | 1.63% |
| 6s4s2h | T--twotone | 1.17% | 1.90% |
| 9s6s3h | T--twotone | 1.14% | 2.17% |
| 9s9h8d | paired-low | 1.13% | 2.26% |
| 7s6h6d | paired-low | 1.00% | 2.05% |
| Qs8s4s | monotone | 0.94% | 1.81% |
| As7h4s | A-twotone | 0.89% | 1.85% |
| Qs8s4h | QJ-twotone | 0.87% | 1.79% |
| KsTs5h | K-twotone | 0.81% | 1.57% |
| JsTs8h | QJ-twotone | 0.64% | 2.12% |
| Js6h3h | QJ-twotone | 0.62% | 2.33% |
| Ts8s6h | T--twotone | 0.50% | 2.01% |
| AsTh5s | A-twotone | 0.43% | 1.74% |
| Qs7h7d | paired-low | 0.39% | 1.57% |

**Inputs that are not solved** (assumptions):

* Opening ranges facing a 3-bet are the app's approximate 6-max RFI charts
  (2.5bb opens, 3bb from the SB).
* The UTG limper plays a fixed loose-passive range:
  `22-TT, JJ:0.3, QQ+:0.15, A2s-AJs, AQs:0.4, AKs:0.2, K8s+, Q9s+, J9s+, T8s+, 97s+, 86s+, 75s+, 64s+, 54s, A8o-AJo, AQo:0.5, AKo:0.2, KTo+, QTo+, JTo, T9o:0.5`. Its responses after the limp are solved.

**Game simplifications**:

* 6-max, 100bb effective, blinds 0.5/1, no ante, **no rake**.
* Facing a 3-bet: everyone not named in the spot folds. Sizes: 3-bet 7.5bb in
  position, 10bb from the blinds (9bb BB vs SB); 4-bet 22bb in position, 25bb
  out of position; 5-bet all-in. The SB 3-bets or folds (no flat) against
  the BTN.
* Facing a limper: the trees above (no cold 4-bets, no squeezes of a raise
  by the seats after the raiser, the SB never completes behind a limper it
  can raise, the limper folds to a 3-bet of an iso). The BB spot is folded
  to the BB.
* Flops: the bet menu above, 54 flops, every solve under
  0.97% of the pot. The flop strategies are a by-product; the
  dataset publishes their EVs, not their actions, except for the benchmark.

## Limitations



## Reproduce

```bash
tool/solve_all.sh      # about 43 hours on an Apple M4; resumes if interrupted
```

Needs clang++ (C++17) and python3 with numpy. Scratch goes to `tmp/solve`
(gitignored, about 1 GB) and is safe to delete afterwards. Round 0 starts
from `tmp/solve/start_R.json` if present (the v1 run used its own published
`realisationUsed` tables), otherwise from a prior.
