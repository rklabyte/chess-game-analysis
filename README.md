# What decides a chess game: colour, skill or opening?

An Excel analysis of **19,113 Lichess games** looking at what really decides who wins (colour, rating gap, opening or game speed) and which openings a player should study at each level.

![Dashboard](dashboard.png)

👉 [**Open the full Excel analysis** (view online, no download needed)](https://1drv.ms/x/c/DFD4B7428C718266/IQCQcWYkkNtpQowtMc9bmQyGAR_Cw2mcgqSPObskLuRL1-0)

## Key findings

- **Skill matters most.** A player rated 400+ points higher wins 86% of decisive games, compared with 14% when 400+ points lower: a 72-point swing, 3× the effect of the opening and 16× the effect of playing white.
- **White has a small advantage.** White wins 49.9% of games, black 45.4% (4.6% draws).
- **Some openings are weak even between equal players.** Van't Kruijs (1.e3) gives white only 33% wins against a 49% average in evenly matched games.
- **The best opening depends on your level.** Some openings stop working against stronger players (Bishop's Opening: 60% → 41% white wins), while the English (white) and Indian setups (black vs 1.d4) work at every level.
- **Strong players resign instead of getting checkmated.** Resignations rise from 46% (beginners) to 69% (experts), checkmates fall from 40% to 13%.
- **Speed changes how games end, not who wins.** Faster games have 2.6× more timeouts and fewer draws, but the stronger player wins about 65% of games at every speed.

## Questions answered

1. Does white really have an advantage?
2. Do higher-rated players win more often, and by how much?
3. Which openings have the best win rate?
4. Do games end differently at higher levels?
5. Does white's advantage change with level?
6. Do strong players use different openings from beginners?
7. How are games split by game speed? Do faster games lead to more mistakes?
8. Do people choose different openings or more gambits in faster games?
9. Which openings win most when players are evenly matched?
10. Learner's guide: which openings to study at each level?
11. Which factor moves the win rate the most?

## Method

**Tool:** Microsoft Excel (web)

- **Cleaning:** removed 945 duplicate games and kept the raw data untouched in a separate sheet.
- **Helper columns** built with formulas (`IF`, `AND`/`OR`, `SEARCH`, `LEFT`/`FIND`, `XLOOKUP`): rating gap, player level, opening family, game speed, early loss, gambit flag, first move.
- **Pivot tables** for every question, using percentages so groups of different sizes can be compared.
- **Fair comparisons:** openings were also compared only between evenly matched players (rating gap under 100), to separate the effect of the opening from the effect of who plays it.
- **Documentation:** every step, definition and correction is recorded in the *Log & Notes* sheet, and every finding in the *Analysis* sheet.

## Limitations

- The dataset has almost no fast games (no bullet, 4 blitz), so very fast games could not be studied.
- Some groups are small (20–60 games), so those results are treated as hints, not firm conclusions.
- The data shows correlations, not causes: for example, an opening's results can depend partly on who chooses it.

## Files

- [Full Excel analysis (view online)](https://1drv.ms/x/c/DFD4B7428C718266/IQCQcWYkkNtpQowtMc9bmQyGAR_Cw2mcgqSPObskLuRL1-0): data, Log & Notes, Analysis, Dashboard and one sheet per question
- `dashboard.png`: dashboard screenshot

## Data

[Chess Game Dataset (Lichess)](https://www.kaggle.com/datasets/datasnaek/chess) on Kaggle: 20,058 games, 19,113 after removing duplicates.

## Possible next steps

- Test whether gambits work better against beginners (requires tagging which side plays each gambit).
- Repeat the speed analysis with a larger Lichess dataset that includes bullet and blitz games, using SQL and Python.

---

**Author:** Rugilė Klabytė · [LinkedIn](https://www.linkedin.com/in/rugile-klabyte)
