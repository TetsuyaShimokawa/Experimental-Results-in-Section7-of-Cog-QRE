# Experimental Data — *Cognitive Quantal Response Equilibrium and Context Effects in Games*

This repository contains the anonymized laboratory-experiment data underlying the
manuscript **"Cognitive Quantal Response Equilibrium and Context Effects in
Games."** The experiment studies equilibrium selection in normal-form games and
how it is shifted by *attention manipulation* (the addition of dominated /
"decoy" alternatives), together with each participant's Cognitive Reflection Test
(CRT) score and a short game-comprehension (knowledge) assessment.

## Files

| File | Description |
|------|-------------|
| `cogqre_experiment_data.csv` | One row per participant (N = 199). Choices, CRT, knowledge, and condition. |
| `README.md` | This documentation. |

## Anonymization and ethics

The study was reviewed and approved by the Institutional Review Board of Tokyo
University of Science, and informed consent was obtained from all participants.
**All direct identifiers have been removed**: participant names, student numbers,
and submission IDs are replaced by anonymous codes `P001`–`P199`, and no
image/photo submissions are included. Participants cannot be re-identified from
this file.

## Dataset: `cogqre_experiment_data.csv`

- **Unit of observation:** one participant per row (N = 199).
- **Encoding:** UTF-8; comma-separated; first row is the header.
- **Missing values:** empty cells indicate a game block the participant did not
  complete (see the `*_complete` flags).

### Columns

| Column | Type | Description |
|--------|------|-------------|
| `participant_id` | string | Anonymous participant code (`P001`–`P199`). |
| `source` | string | Data-collection session (see **Conditions** below). |
| `knowledge` | integer (0–4) | Game-comprehension assessment score. |
| `crt_score` | integer (0–10) | Cognitive Reflection Test score (ten-item CRT). |
| `col_game1_choice` … `col_game8_choice` | integer (1–4) | Strategy chosen when the participant played as the **column** player in games 1–8. |
| `row_game1_choice` … `row_game8_choice` | integer (1–4) | Strategy chosen when the participant played as the **row** player in games 1–8. |
| `col_complete` | boolean | `True` if all eight column-player games were completed. |
| `row_complete` | boolean | `True` if all eight row-player games were completed. |
| `all_complete` | boolean | `True` if both column and row blocks were completed. |

**Choice coding.** A choice value is the 1-based index of the strategy the
participant selected. The number of available strategies depends on the game
(2 for the basic coordination game; 3–4 for the asymmetric-dominance and Kreps
games), so observed values range from 1 to 4.

### Game key (indices 1–8)

Each participant played all eight games once as the column player and once as the
row player. `AM` stands for **Attention Manipulation**: a baseline game augmented
with dominated/decoy alternatives intended to redirect attention and shift
equilibrium selection.

| Index | Game |
|-------|------|
| 1 | Basic Coordination Game |
| 2 | AM Asymmetric Dominance Coordination Game 1 |
| 3 | AM Asymmetric Dominance Coordination Game 2 |
| 4 | AM Asymmetric Dominance Coordination Game 3 |
| 5 | AM Asymmetric Dominance Coordination Game 4 |
| 6 | AM Kreps Game 1 |
| 7 | AM Kreps Game 2 |
| 8 | AM Kreps Game 3 |

Full payoff matrices for each game are given in the manuscript.

### Conditions (`source`)

Data were collected across four sessions:

| `source` | N | Session type |
|----------|---|--------------|
| `macro_c1` | 84 | Large-class session 1 |
| `macro_c2` | 84 | Large-class session 2 |
| `semi_1` | 11 | Seminar session 1 |
| `semi_2` | 20 | Seminar session 2 |

The seminar sessions used a slightly different on-screen game labeling, which has
been harmonized to the canonical eight games above. One seminar-only Kreps
variant without a large-class counterpart was excluded during harmonization.

### Completeness

Of the 199 participants, **179 completed all sixteen game blocks**
(`all_complete == True`). The remaining 20 partially completed records are
retained for transparency; filter on `all_complete` to restrict analyses to
finishers.

## Not included

- Per-trial response times and the raw, per-participant submission files.
- Photo/image submissions (excluded for privacy).

These can be made available in anonymized form by the corresponding author upon
reasonable request.

## Citation

If you use these data, please cite:

> Shimokawa, T. and Nakazato, S. *Cognitive Quantal Response Equilibrium and
> Context Effects in Games.* (Working paper.)

## License

Released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)**
license, unless stated otherwise.

## Contact

Tetsuya Shimokawa — Department of Business Economics, Tokyo University of Science
— simokawa@rs.tus.ac.jp
