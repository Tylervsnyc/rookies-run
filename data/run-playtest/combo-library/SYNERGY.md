# Rookie's Revenge — pair synergy report

Generated 2026-12-11 by `scripts/run-playtest/combo-discover.ts`.

## Combo-gating is KIT-relative (the finding that reshaped this search)

The first pass tested "no single ability out of all 23 solves it" and accepted **0 of the 20 shipped Moat + Colonnade levels** — including the ones we know are combo gates. The measurement was right; the definition was wrong.

`bishop-step`, `knight-hop` and `become-king` are **universal solvents**: they change what Rookie's movement geometry *is* (or make her uncapturable), so they cross any terrain. A level whose difficulty is a terrain signature — a moat, a colonnade, a pen — can essentially never be gated against the full 23. Big summons (`dragon`, `duchess`, `vanguard`) behave the same way on many boards.

The Colonnade *is* gated — against its own kit. `runs.ts` gives it `allowedAbilities: [swap, bishop-squire, magnet, boulder]`, and that is every card the player can ever hold there. So the definition used here is:

> Given a 4-card **kit** K: no-ability <= 8%, every single card in K <= 8%, and at least one **pair** drawn from K inside 60-80% (the ceiling proves the level is HARD, not just that the pair is REQUIRED — spec.ts).

A level gated under MANY kits is more valuable (it can ship in several runs); within one kit, fewer winning pairs is better. A level that also survives every single card in the game is marked `pure` — a bonus tier, never required.

Card pool searched: **23 abilities** → 253 possible pairs. All 23 built abilities → 253 pairs.

Subjects screened: **7657** · combo-gated: **267** · solvable with no ability: 83 · every kit disqualified by one of its own cards: 5472 · a kit survived but no pair cleared: 1499 · failed the high-trial confirm: 336

## Pairs that produced combo-gated levels

| pair | levels | slots | best win % | unique-answer levels | pure levels |
|---|---|---|---|---|---|
| `bishop-step+boulder` | 15 | L7 L8 L9 | 100% | 10 | 0 |
| `dragon+duchess` | 15 | L6 L7 L8 L9 L10 | 93% | 7 | 0 |
| `aegis+dragon` | 13 | L7 L8 L9 L10 | 80% | 9 | 0 |
| `boulder+dragon` | 11 | L7 L8 L9 L10 | 77% | 9 | 0 |
| `aegis+page` | 10 | L7 L8 L9 L10 | 80% | 6 | 0 |
| `bishop-squire+queen-pulse` | 9 | L7 L8 L9 | 77% | 5 | 0 |
| `become-king+bishop-step` | 8 | L7 L8 | 80% | 2 | 0 |
| `bishop-step+dragon` | 8 | L7 L8 L9 | 100% | 1 | 0 |
| `bishop-step+rewind` | 8 | L7 L8 L9 | 100% | 5 | 0 |
| `page+rewind` | 8 | L7 L8 L9 | 77% | 5 | 0 |
| `bishop-step+decoy` | 7 | L7 L8 L9 | 93% | 2 | 0 |
| `bishop-step+rabies-dart` | 7 | L7 L8 | 97% | 1 | 0 |
| `dragon+smoke` | 7 | L7 L8 L10 | 80% | 1 | 0 |
| `dragon+vanguard` | 7 | L7 L8 L9 L10 | 80% | 4 | 0 |
| `freeze-ray+page` | 7 | L7 L8 L9 L10 | 80% | 5 | 0 |
| `page+smoke` | 7 | L7 L8 L9 L10 | 77% | 6 | 0 |
| `queen-pulse+smoke` | 7 | L7 L8 L9 | 77% | 5 | 0 |
| `aegis+queen-pulse` | 6 | L7 L8 L9 | 80% | 5 | 0 |
| `bishop-step+freeze-ray` | 6 | L7 L8 | 100% | 3 | 0 |
| `bishop-step+smoke` | 6 | L7 L8 L10 | 100% | 2 | 0 |
| `boulder+queen-pulse` | 6 | L7 L8 | 77% | 3 | 0 |
| `decoy+dragon` | 6 | L7 L8 L10 | 80% | 3 | 0 |
| `dragon+freeze-ray` | 6 | L7 L9 L10 | 97% | 0 | 0 |
| `bishop-step+convert` | 5 | L7 L8 | 77% | 2 | 0 |
| `convert+queen-pulse` | 5 | L7 L8 L10 | 97% | 4 | 0 |
| `dragon+queen-pulse` | 5 | L7 L8 L9 | 80% | 2 | 0 |
| `duchess+freeze-ray` | 5 | L7 L9 | 97% | 2 | 0 |
| `freeze-ray+queen-pulse` | 5 | L8 L9 L10 | 80% | 3 | 0 |
| `poison-dart+queen-pulse` | 5 | L7 L8 L9 | 83% | 2 | 0 |
| `queen-pulse+vanguard` | 5 | L7 L8 | 97% | 2 | 0 |
| `aegis+bishop-step` | 4 | L7 L8 L9 | 100% | 1 | 0 |
| `aegis+duchess` | 4 | L7 L9 | 73% | 1 | 0 |
| `become-king+queen-pulse` | 4 | L7 L8 | 67% | 2 | 0 |
| `become-king+rewind` | 4 | L7 L9 | 80% | 3 | 0 |
| `bishop-squire+twin` | 4 | L7 L8 L10 | 80% | 3 | 0 |
| `bishop-step+duchess` | 4 | L7 | 73% | 2 | 0 |
| `bishop-step+vanguard` | 4 | L7 L8 | 100% | 2 | 0 |
| `convert+dragon` | 4 | L7 L9 L10 | 67% | 2 | 0 |
| `convert+page` | 4 | L8 L9 L10 | 80% | 1 | 0 |
| `duchess+rabies-dart` | 4 | L7 L8 | 77% | 2 | 0 |
| `duchess+vanguard` | 4 | L7 L8 L9 | 83% | 1 | 0 |
| `freeze-ray+twin` | 4 | L7 L8 L9 | 83% | 4 | 0 |
| `become-king+freeze-ray` | 3 | L7 | 80% | 1 | 0 |
| `become-king+poison-dart` | 3 | L7 L8 | 73% | 1 | 0 |
| `bishop-squire+swap` | 3 | L7 L8 L9 | 100% | 2 | 0 |
| `bishop-step+poison-dart` | 3 | L7 L8 | 80% | 2 | 0 |
| `boulder+summon-knight` | 3 | L7 L8 | 87% | 2 | 0 |
| `convert+rewind` | 3 | L7 L8 L10 | 80% | 2 | 0 |
| `convert+smoke` | 3 | L7 L8 L10 | 63% | 3 | 0 |
| `dragon+rabies-dart` | 3 | L8 L10 | 80% | 1 | 0 |
| `dragon+rewind` | 3 | L7 L9 | 100% | 0 | 0 |
| `dragon+summon-knight` | 3 | L7 L8 | 80% | 2 | 0 |
| `duchess+rewind` | 3 | L7 L8 | 80% | 2 | 0 |
| `duchess+smoke` | 3 | L7 L9 | 67% | 1 | 0 |
| `page+queen-pulse` | 3 | L7 L9 L10 | 73% | 0 | 0 |
| `rewind+twin` | 3 | L7 L9 | 80% | 1 | 0 |
| `sacrifice+twin` | 3 | L7 | 80% | 3 | 0 |
| `become-king+decoy` | 2 | L8 | 67% | 0 | 0 |
| `become-king+dragon` | 2 | L7 L10 | 77% | 1 | 0 |
| `bishop-squire+bishop-step` | 2 | L9 | 80% | 2 | 0 |
| `bishop-step+page` | 2 | L7 | 63% | 2 | 0 |
| `boulder+convert` | 2 | L7 L8 | 67% | 1 | 0 |
| `boulder+knight-hop` | 2 | L7 | 100% | 0 | 0 |
| `boulder+page` | 2 | L9 L10 | 73% | 1 | 0 |
| `convert+summon-knight` | 2 | L7 | 77% | 0 | 0 |
| `decoy+duchess` | 2 | L7 L10 | 77% | 0 | 0 |
| `decoy+page` | 2 | L7 L10 | 63% | 2 | 0 |
| `decoy+queen-pulse` | 2 | L7 | 63% | 2 | 0 |
| `dragon+twin` | 2 | L9 | 73% | 1 | 0 |
| `duchess+page` | 2 | L7 L9 | 60% | 2 | 0 |
| `freeze-ray+summon-knight` | 2 | L7 L9 | 87% | 2 | 0 |
| `page+summon-knight` | 2 | L8 L9 | 70% | 2 | 0 |
| `smoke+twin` | 2 | L7 L9 | 87% | 1 | 0 |
| `summon-knight+swap` | 2 | L6 L7 | 96% | 0 | 0 |
| `bishop-squire+convert` | 1 | L8 | 63% | 0 | 0 |
| `bishop-squire+dragon` | 1 | L7 | 77% | 1 | 0 |
| `bishop-squire+duchess` | 1 | L7 | 75% | 1 | 0 |
| `bishop-squire+freeze-ray` | 1 | L8 | 60% | 0 | 0 |
| `bishop-squire+knight-hop` | 1 | L7 | 70% | 0 | 0 |
| `bishop-squire+rabies-dart` | 1 | L7 | 73% | 1 | 0 |
| `bishop-squire+vanguard` | 1 | L9 | 87% | 1 | 0 |
| `bishop-step+summon-knight` | 1 | L8 | 60% | 1 | 0 |
| `bishop-step+twin` | 1 | L7 | 97% | 0 | 0 |
| `convert+decoy` | 1 | L7 | 63% | 0 | 0 |
| `convert+freeze-ray` | 1 | L7 | 70% | 0 | 0 |
| `convert+twin` | 1 | L7 | 80% | 0 | 0 |
| `convert+vanguard` | 1 | L10 | 67% | 1 | 0 |
| `decoy+summon-knight` | 1 | L8 | 77% | 1 | 0 |
| `dragon+poison-dart` | 1 | L9 | 63% | 1 | 0 |
| `duchess+queen-pulse` | 1 | L8 | 73% | 0 | 0 |
| `duchess+summon-knight` | 1 | L9 | 73% | 1 | 0 |
| `duchess+swap` | 1 | L6 | 70% | 0 | 0 |
| `freeze-ray+knight-hop` | 1 | L7 | 100% | 0 | 0 |
| `knight-hop+smoke` | 1 | L7 | 100% | 0 | 0 |
| `knight-hop+twin` | 1 | L7 | 100% | 0 | 0 |
| `knight-hop+vanguard` | 1 | L7 | 100% | 0 | 0 |
| `page+rabies-dart` | 1 | L7 | 73% | 1 | 0 |
| `poison-dart+summon-knight` | 1 | L9 | 63% | 1 | 0 |
| `poison-dart+twin` | 1 | L8 | 67% | 1 | 0 |
| `queen-pulse+rabies-dart` | 1 | L7 | 73% | 0 | 0 |
| `queen-pulse+summon-knight` | 1 | L7 | 60% | 1 | 0 |
| `queen-pulse+twin` | 1 | L7 | 80% | 0 | 0 |
| `rewind+summon-knight` | 1 | L7 | 93% | 0 | 0 |
| `smoke+summon-knight` | 1 | L7 | 97% | 0 | 0 |
| `swap+vanguard` | 1 | L7 | 100% | 0 | 0 |

## Socket abilities — which cards show up in the most gating pairs

The card that appears in the most winning pairs is the one to build future runs around.

| ability | gating pairs it appears in | gated levels | pairs |
|---|---|---|---|
| `dragon` | 17 | 74 | `aegis+dragon`, `become-king+dragon`, `bishop-squire+dragon`, `bishop-step+dragon`, `boulder+dragon`, `convert+dragon`, `decoy+dragon`, `dragon+duchess`, `dragon+freeze-ray`, `dragon+poison-dart`, `dragon+queen-pulse`, `dragon+rabies-dart`, `dragon+rewind`, `dragon+smoke`, `dragon+summon-knight`, `dragon+twin`, `dragon+vanguard` |
| `bishop-step` | 17 | 68 | `aegis+bishop-step`, `become-king+bishop-step`, `bishop-squire+bishop-step`, `bishop-step+boulder`, `bishop-step+convert`, `bishop-step+decoy`, `bishop-step+dragon`, `bishop-step+duchess`, `bishop-step+freeze-ray`, `bishop-step+page`, `bishop-step+poison-dart`, `bishop-step+rabies-dart`, `bishop-step+rewind`, `bishop-step+smoke`, `bishop-step+summon-knight`, `bishop-step+twin`, `bishop-step+vanguard` |
| `queen-pulse` | 16 | 59 | `aegis+queen-pulse`, `become-king+queen-pulse`, `bishop-squire+queen-pulse`, `boulder+queen-pulse`, `convert+queen-pulse`, `decoy+queen-pulse`, `dragon+queen-pulse`, `duchess+queen-pulse`, `freeze-ray+queen-pulse`, `page+queen-pulse`, `poison-dart+queen-pulse`, `queen-pulse+rabies-dart`, `queen-pulse+smoke`, `queen-pulse+summon-knight`, `queen-pulse+twin`, `queen-pulse+vanguard` |
| `duchess` | 14 | 41 | `aegis+duchess`, `bishop-squire+duchess`, `bishop-step+duchess`, `decoy+duchess`, `dragon+duchess`, `duchess+freeze-ray`, `duchess+page`, `duchess+queen-pulse`, `duchess+rabies-dart`, `duchess+rewind`, `duchess+smoke`, `duchess+summon-knight`, `duchess+swap`, `duchess+vanguard` |
| `convert` | 13 | 31 | `bishop-squire+convert`, `bishop-step+convert`, `boulder+convert`, `convert+decoy`, `convert+dragon`, `convert+freeze-ray`, `convert+page`, `convert+queen-pulse`, `convert+rewind`, `convert+smoke`, `convert+summon-knight`, `convert+twin`, `convert+vanguard` |
| `summon-knight` | 13 | 18 | `bishop-step+summon-knight`, `boulder+summon-knight`, `convert+summon-knight`, `decoy+summon-knight`, `dragon+summon-knight`, `duchess+summon-knight`, `freeze-ray+summon-knight`, `page+summon-knight`, `poison-dart+summon-knight`, `queen-pulse+summon-knight`, `rewind+summon-knight`, `smoke+summon-knight`, `summon-knight+swap` |
| `page` | 12 | 47 | `aegis+page`, `bishop-step+page`, `boulder+page`, `convert+page`, `decoy+page`, `duchess+page`, `freeze-ray+page`, `page+queen-pulse`, `page+rabies-dart`, `page+rewind`, `page+smoke`, `page+summon-knight` |
| `freeze-ray` | 11 | 40 | `become-king+freeze-ray`, `bishop-squire+freeze-ray`, `bishop-step+freeze-ray`, `convert+freeze-ray`, `dragon+freeze-ray`, `duchess+freeze-ray`, `freeze-ray+knight-hop`, `freeze-ray+page`, `freeze-ray+queen-pulse`, `freeze-ray+summon-knight`, `freeze-ray+twin` |
| `bishop-squire` | 11 | 23 | `bishop-squire+bishop-step`, `bishop-squire+convert`, `bishop-squire+dragon`, `bishop-squire+duchess`, `bishop-squire+freeze-ray`, `bishop-squire+knight-hop`, `bishop-squire+queen-pulse`, `bishop-squire+rabies-dart`, `bishop-squire+swap`, `bishop-squire+twin`, `bishop-squire+vanguard` |
| `twin` | 11 | 21 | `bishop-squire+twin`, `bishop-step+twin`, `convert+twin`, `dragon+twin`, `freeze-ray+twin`, `knight-hop+twin`, `poison-dart+twin`, `queen-pulse+twin`, `rewind+twin`, `sacrifice+twin`, `smoke+twin` |
| `smoke` | 9 | 35 | `bishop-step+smoke`, `convert+smoke`, `dragon+smoke`, `duchess+smoke`, `knight-hop+smoke`, `page+smoke`, `queen-pulse+smoke`, `smoke+summon-knight`, `smoke+twin` |
| `rewind` | 8 | 32 | `become-king+rewind`, `bishop-step+rewind`, `convert+rewind`, `dragon+rewind`, `duchess+rewind`, `page+rewind`, `rewind+summon-knight`, `rewind+twin` |
| `decoy` | 8 | 22 | `become-king+decoy`, `bishop-step+decoy`, `convert+decoy`, `decoy+dragon`, `decoy+duchess`, `decoy+page`, `decoy+queen-pulse`, `decoy+summon-knight` |
| `vanguard` | 8 | 22 | `bishop-squire+vanguard`, `bishop-step+vanguard`, `convert+vanguard`, `dragon+vanguard`, `duchess+vanguard`, `knight-hop+vanguard`, `queen-pulse+vanguard`, `swap+vanguard` |
| `boulder` | 7 | 38 | `bishop-step+boulder`, `boulder+convert`, `boulder+dragon`, `boulder+knight-hop`, `boulder+page`, `boulder+queen-pulse`, `boulder+summon-knight` |
| `become-king` | 7 | 21 | `become-king+bishop-step`, `become-king+decoy`, `become-king+dragon`, `become-king+freeze-ray`, `become-king+poison-dart`, `become-king+queen-pulse`, `become-king+rewind` |
| `rabies-dart` | 6 | 16 | `bishop-squire+rabies-dart`, `bishop-step+rabies-dart`, `dragon+rabies-dart`, `duchess+rabies-dart`, `page+rabies-dart`, `queen-pulse+rabies-dart` |
| `poison-dart` | 6 | 14 | `become-king+poison-dart`, `bishop-step+poison-dart`, `dragon+poison-dart`, `poison-dart+queen-pulse`, `poison-dart+summon-knight`, `poison-dart+twin` |
| `knight-hop` | 6 | 2 | `bishop-squire+knight-hop`, `boulder+knight-hop`, `freeze-ray+knight-hop`, `knight-hop+smoke`, `knight-hop+twin`, `knight-hop+vanguard` |
| `aegis` | 5 | 34 | `aegis+bishop-step`, `aegis+dragon`, `aegis+duchess`, `aegis+page`, `aegis+queen-pulse` |
| `swap` | 4 | 5 | `bishop-squire+swap`, `duchess+swap`, `summon-knight+swap`, `swap+vanguard` |
| `sacrifice` | 1 | 3 | `sacrifice+twin` |

## Pairs played against a surviving kit that never gated a level

Real signal: a pair that has been played on several surviving levels and never gated one is a WEAK partnership, not just an untested one.

| pair | levels it was played on |
|---|---|
| `aegis+sacrifice` | 419 |
| `bishop-squire+page` | 230 |
| `boulder+rewind` | 230 |
| `sacrifice+smoke` | 229 |
| `magnet+rewind` | 224 |
| `aegis+twin` | 218 |
| `aegis+decoy` | 203 |
| `rabies-dart+twin` | 202 |
| `become-king+duchess` | 193 |
| `poison-dart+rabies-dart` | 191 |
| `magnet+sacrifice` | 179 |
| `become-king+page` | 176 |
| `boulder+duchess` | 168 |
| `rewind+smoke` | 168 |
| `freeze-ray+sacrifice` | 166 |
| `aegis+summon-knight` | 165 |
| `bishop-squire+smoke` | 163 |
| `freeze-ray+rabies-dart` | 163 |
| `become-king+twin` | 162 |
| `become-king+vanguard` | 161 |
| `bishop-squire+magnet` | 159 |
| `rabies-dart+sacrifice` | 159 |
| `aegis+bishop-squire` | 158 |
| `decoy+poison-dart` | 157 |
| `duchess+sacrifice` | 157 |
| `poison-dart+rewind` | 156 |
| `become-king+summon-knight` | 155 |
| `bishop-squire+summon-knight` | 155 |
| `decoy+twin` | 155 |
| `page+twin` | 155 |
| `sacrifice+vanguard` | 154 |
| `duchess+magnet` | 153 |
| `smoke+vanguard` | 153 |
| `decoy+magnet` | 152 |
| `freeze-ray+magnet` | 152 |
| `aegis+freeze-ray` | 151 |
| `become-king+bishop-squire` | 151 |
| `boulder+freeze-ray` | 151 |
| `boulder+magnet` | 151 |
| `convert+magnet` | 151 |
| `dragon+page` | 151 |
| `freeze-ray+rewind` | 151 |
| `freeze-ray+vanguard` | 151 |
| `magnet+smoke` | 151 |
| `poison-dart+smoke` | 151 |
| `rabies-dart+smoke` | 151 |
| `aegis+magnet` | 150 |
| `aegis+poison-dart` | 150 |
| `become-king+boulder` | 150 |
| `become-king+convert` | 150 |
| `become-king+magnet` | 150 |
| `bishop-squire+decoy` | 150 |
| `bishop-squire+poison-dart` | 150 |
| `bishop-squire+rewind` | 150 |
| `bishop-squire+sacrifice` | 150 |
| `bishop-step+magnet` | 150 |
| `bishop-step+sacrifice` | 150 |
| `boulder+smoke` | 150 |
| `boulder+vanguard` | 150 |
| `convert+duchess` | 150 |
| `convert+rabies-dart` | 150 |
| `convert+sacrifice` | 150 |
| `decoy+vanguard` | 150 |
| `dragon+magnet` | 150 |
| `dragon+sacrifice` | 150 |
| `duchess+poison-dart` | 150 |
| `magnet+page` | 150 |
| `magnet+queen-pulse` | 150 |
| `magnet+summon-knight` | 150 |
| `magnet+twin` | 150 |
| `magnet+vanguard` | 150 |
| `page+poison-dart` | 150 |
| `poison-dart+sacrifice` | 150 |
| `poison-dart+vanguard` | 150 |
| `rabies-dart+rewind` | 150 |
| `rabies-dart+vanguard` | 150 |
| `rewind+vanguard` | 150 |
| `sacrifice+summon-knight` | 150 |
| `summon-knight+vanguard` | 150 |
| `twin+vanguard` | 150 |
| `aegis+boulder` | 149 |
| `aegis+convert` | 149 |
| `aegis+rabies-dart` | 149 |
| `aegis+vanguard` | 149 |
| `become-king+rabies-dart` | 149 |
| `become-king+sacrifice` | 149 |
| `boulder+decoy` | 149 |
| `boulder+poison-dart` | 149 |
| `boulder+rabies-dart` | 149 |
| `boulder+sacrifice` | 149 |
| `decoy+freeze-ray` | 149 |
| `decoy+rewind` | 149 |
| `decoy+sacrifice` | 149 |
| `decoy+smoke` | 149 |
| `freeze-ray+poison-dart` | 149 |
| `magnet+poison-dart` | 149 |
| `magnet+rabies-dart` | 149 |
| `page+vanguard` | 149 |
| `queen-pulse+rewind` | 149 |
| `queen-pulse+sacrifice` | 149 |
| `rewind+sacrifice` | 149 |
| `summon-knight+twin` | 149 |
| `boulder+swap` | 2 |
| `freeze-ray+swap` | 2 |
| `knight-hop+swap` | 2 |
| `smoke+swap` | 2 |
| `aegis+knight-hop` | 1 |
| `become-king+swap` | 1 |
| `bishop-step+swap` | 1 |
| `convert+knight-hop` | 1 |
| `convert+swap` | 1 |
| `dragon+swap` | 1 |
| `page+swap` | 1 |
| `rabies-dart+swap` | 1 |
| `rewind+swap` | 1 |
| `swap+twin` | 1 |
| `bishop-squire+boulder` | 0 |
| `dragon+knight-hop` | 0 |
| `knight-hop+poison-dart` | 0 |
| `knight-hop+sacrifice` | 0 |
| `magnet+swap` | 0 |
| `poison-dart+swap` | 0 |

## Untested pairs

26 of 253 pairs have never been played against a surviving candidate. Widen with `--max-kits`, or extend `data/run-playtest/pair-hypotheses.json` to reorder the head of the search.

`_scans/` holds the full measured row for every subject scored with `--score-all` (the shipped-run ground truth); `_ledger.jsonl` is the resume ledger.