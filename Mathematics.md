# Mathematics

This page documents the statistical methods behind MatStat: net and adjusted points, move-level attribution, initiation/offense/defense metrics, per-match rates, z-scores, win rates, PCA, and per-match trends. All formulas are verified against `scripts/helpers.py`, `scripts/storage.py`, `scripts/web/pca.py`, `scripts/web/trend.py`, `scripts/web/search.py`, `scripts/web/stats.py`, `scripts/web/team_eval.py`, and the test suite.

## 0. Data model & notation

Each row of a wrestler's compiled data is one tagged **sequence** with:

- Move lists: $M^{+}$ (team moves), $M^{-}$ (opponent moves) — colon-delimited, parsed to lists; `"nothing"` is a sentinel.
- Score lists: $S^{+}$ (team scores), $S^{-}$ (opponent scores) — codes like `"T"`, `"E"`, `"N2"`, `"PIN"`.
- Attacking flag $a \in \{0,1\}$ (does the tagged wrestler initiate?), match result $r \in \{\text{W}, \text{L}, ""\}$, and an Origin string `"video.mkv:chap"` whose video prefix $v(o)$ identifies the match.

The **ruleset** (from `cfg/config.json`) provides a scoring map $\pi: C \to \mathbb{Z}$ (code → points) and a pin set $P = \{c : c \text{ counts as pin}\}$. Folkstyle defaults: $\pi(\text{T})=3$, $\pi(\text{E})=1$, $\pi(\text{R})=2$, nearfalls 2–5, **$\pi(\text{PIN})=0$** — pins are deliberately scored 0 and handled separately. The pin point value $p$ is 13 in the Folkstyle ruleset but is **configurable per ruleset** (`pin_points` in `cfg/config.json`); every adjusted-points formula below inherits whichever value is active at tabulation time.

## 1. Net points (per sequence) — `CalculateNetPoints`

$$\text{net}(s) = \sum_{c \in S^{+}} \pi(c) \;-\; \sum_{c \in S^{-}} \pi(c)$$

Always from the tagged wrestler's perspective; the attacking flag is **not** consulted. Unknown codes are skipped (warning logged); `PIN` contributes 0. The compiled store keeps stored values verbatim; only legacy 9-column CSV rows parsed through the migration helper are recomputed (`attrs["points_source"]` records which path ran).

## 2. Adjusted net points — the pin bonus — `AdjustedNetPoints`

$$\text{adj}(s) = \text{net}(s) + p \cdot \Big( \mathbb{1}\{\exists c \in S^{+}: c \in P\} \;-\; \mathbb{1}\{\exists c \in S^{-}: c \in P\} \Big)$$

The bonus is an **indicator, applied once per sequence per side** — multiple pin codes in one sequence still give exactly one $\pm p$. A team pin adds $+p$ (e.g. $+13$ in Folkstyle), an opponent pin adds $-p$, both cancel. This single column is the only nontrivial weighting in the whole suite: it feeds search filters, trend's "adjusted" metric, PCA dot coloring, and every report block using adjusted points.

## 3. Pin counting (per-sequence, not per-occurrence) — `PinCount`

$$\text{pins}(C) = \sum_{\text{rows } i} \mathbb{1}\{\exists c \in C_i : c \in P\}$$

A row counts **at most once** (`break` on first hit), so "Pins" = number of sequences containing a pin, matching the fact that a pin ends the match.

## 4. Move-level attribution (equal split) — `_MoveAttribution` / `_GenerateMoveDF`

This is the least obvious arithmetic in the reporting layer. A sequence's points are **split evenly across the non-`"nothing"` moves it lists**: for a sequence with $n = |M^{+} \setminus \{\text{"nothing"}\}|$ moves, each occurrence of move $m$ receives

$$\Delta \text{net}(m) = \frac{\text{net}(s)}{n}, \qquad \Delta \text{adj}(m) = \frac{\text{adj}(s)}{n}, \qquad \text{count}(m) {+}{=} 1$$

A move appearing $k$ times in one sequence receives $k/n$ of the points (each occurrence weighted independently). The move table then has:

$$\text{Count (occ.)} = \text{occurrences}, \quad \text{Avg Net} = \frac{\sum_m \text{net}}{ \text{Count (occ.)}}, \quad \text{Avg Adj} = \frac{\sum_m \text{adj}}{\text{Count (occ.)}}$$

**The average denominator is the occurrence count, not the sequence count** — so "Average Net Points" is per move-occurrence. Pin columns in the same table are per-*sequence* counts over the rows containing the move (so they can disagree with occurrence counts). `"nothing"` is excluded from both the denominator and the table.

**Conservation:** for any sequence with at least one non-`"nothing"` move, the points attributed across its moves sum exactly to the sequence total ($n$ moves × net$/n$ = net), so the move-level tables **partition** the per-sequence totals; all-`"nothing"` or empty sequences contribute nothing.

## 5. Initiation metrics — `_InitiationStats` / `GenerateInitiationDFBySegment`

Partition rows by attacking flag: $N = |\text{All}|$, $N_a = |\{a=1\}|$, $N_d = N - N_a$.

$$\text{Attacks / Sequences} = \frac{N_a}{N} \quad (0 \text{ if } N = 0)$$

plus per-partition sums and means of both $\text{net}$ and $\text{adj}$ (8 more metrics; all guarded to 0/0.0 when a partition is empty). `GenerateInitiationDFBySegment` computes the same 12 metrics on four segments — **All, Wins ($r=\text{W}$), Losses ($r=\text{L}$), Unrecorded** — where unrecorded rows land in All and Unrecorded only, never Wins/Losses.

Naming note: "Net Points Attacking/Defending" are the **raw** net sums (`COL_NET_POINTS`); the "Adjusted Net Points …" metrics are the pin-bonus variant (`COL_ADJUSTED_NET_POINTS`). The unadorned names are the raw ones.

## 6. Per-match rates — `GenerateRatesDF`

Matches are **distinct video prefixes** of the Origin index: $M = |\{v(o_i)\}|$. Every rate divides by $M$, so more tagged sequences per match don't inflate rates:

$$\text{Net pts/match} = \frac{\sum \text{net}}{M}, \quad \text{Attacks/match} = \frac{N_a}{M}, \quad \text{Defenses/match} = \frac{N - N_a}{M}, \quad \text{Pins/match} = \frac{\text{pinned matches}(S^{+})}{M}$$

Empty input → divisor forced to 1.0 (rates 0). Each rate is rounded to 2 decimals **individually**.

## 7. Team summary z-scores — `GenerateTeamSummaryDF`

Each wrestler contributes their per-match rate vector; every rate column (except `Matches`) gets

$$z_{w} = \frac{x_w - \bar{x}}{s}, \qquad s = \sqrt{\tfrac{1}{n}\textstyle\sum_w (x_w - \bar{x})^2} \quad (\text{population std, } ddof=0), \qquad z = 0 \text{ if } s = 0$$

Zero-variance guard: identical wrestlers → all z = 0 (not NaN). The `Team Mean` row is appended **after** the standardization pass, so it is not part of the z-computation and its `(z)` cells are NaN. Because the population-std z-scores satisfy $\sum_w z_w = 0$ and $\sum_w z_w^2 = n$ over the team, $|z_w| \le \sqrt{n-1}$ — a two-wrestler team always shows exactly $\pm 1$.

## 8. Match outcomes / win rate — `GenerateMatchOutcomesDF`

$$W = \sum_{m \in M} \mathbb{1}\{r_m = \text{W}\}, \quad L = \sum_{m \in M} \mathbb{1}\{r_m = \text{L}\}, \quad \text{Win Rate} = \frac{W}{W + L} \quad (\text{blank if } W + L = 0)$$

A **match** is a distinct video prefix $m = v(o)$ of the Origin index, so a match with several tagged sequences counts exactly once. `Matches` is $|M|$, `Recorded = W + L`, and `Unrecorded = Matches - Recorded`. **Unrecorded matches are excluded from the denominator**, so the win rate is the MLE of the per-match success probability; with no recorded outcome the cell is blank (NaN), never a misleading `0.0`.

**Contradictory results are a hard error.** If the rows of one match disagree (`W` vs `L`), `MatchOutcomeConflictError` is raised and both the Team Evaluation report and re-tabulation refuse to proceed; a blank row beside a non-blank one is not a conflict. Pins/times-pinned count distinct matches in which at least one sequence contains a pin.

## 9. Perspective swap (dual-wrestler mode) — `storage.swap_perspective`

Each row is inverted for the opponent's bucket: $\text{net} \to -\text{net}$, $\text{adj} \to -\text{adj}$, $M^{+} \leftrightarrow M^{-}$, $S^{+} \leftrightarrow S^{-}$, $a \to 1 - a$, $r \to \neg r$ (W↔L), and the colon-paired tie-up `"yours:theirs"` reversed to `"theirs:yours"`. This makes both wrestlers' compiled rows consistent from their own perspectives. The legacy CSV string helper `SwapPerspectiveCSV` still implements the same transform for tooling and tests.

## 10. PCA — `GenerateMoveMatrix` / `FirstPrincipalComponent` (web: `pca.py`)

### 10a. Move-count matrix

Rows = one per **row position** (grouping is positional, not by Origin label, so duplicate Origins from dual-mode perspective swaps stay separate). Columns = kept moves; entries = **occurrence counts** (duplicates within a sequence count). `"nothing"` is dropped before one-hot encoding.

**Rare-move filter** (`pca.py`): keep moves with count $\geq$

$$k_{\min} = \max\bigl(3,\; \text{round}(0.05\, n)\bigr)$$

where $n$ = number of sequences (`sequences` layout) or number of distinct $(wrestler, video)$ pairs (`matches` layout), and "count" = number of **distinct rows** (or distinct groups, via `.max()` collapsing presence to 0/1 per group) containing the move. Note `round` is banker's rounding (half-to-even).

### 10b. First principal component (SVD-based)

Preprocessing depends on layout, applied to the count matrix $X$:

| Step | `sequences` | `matches` |
|---|---|---|
| Row normalize | $\tilde{x}_{ij} = x_{ij} / \sum_j x_{ij}$ (zero rows unchanged) | — |
| Per-match means | — | rows averaged per $(wrestler, video)$ before PCA |
| Center | $\tilde{x}_{ij} - \bar{x}_j$ | same |
| Standardize | **no** (covariance PCA) | $z_{ij} = \tilde{x}_{ij} / s_j$, $s_j$ = population std ($ddof{=}0$), zero-variance columns ÷1.0 |

Rationale (from the code): row-normalizing sequences makes rows comparable on move *mix* rather than tagging volume; z-scoring matches prevents column scale from dominating. Column z-scoring is deliberately skipped on sparse near-binary sequence rows because it over-amplifies rare moves.

Then **economy SVD** (no covariance matrix is ever formed): $X = U S V^{\mathsf{T}}$,

$$\text{scores} = s_1 u_1 = X v_1 \quad (\text{since } X v_1 = s_1 u_1), \qquad \text{loadings} = v_1, \qquad \text{ratio} = \frac{s_1^2}{\sum_i s_i^2}$$

- `scores` = the orthogonal projection of each row onto the direction of maximum variance of the prepared matrix; per-row scalar form $\text{score}_i = \sum_j \tilde{x}_{ij} v_{1j}$.
- `loadings` = the unit-norm first right singular vector (direction cosines in move space).
- **Sign convention:** the component is flipped so the largest-magnitude loading is positive; **scores and loadings are negated together**, preserving $\text{scores} = X v_1$. This makes orientation reproducible across library versions.
- **Ratio interpretation:** for the covariance (sequences) layout the ratio equals $\lambda_1 / \text{tr}(C)$ — the share of total variance along PC1; for the z-scored (matches) layout it is the share of total *standardized* variance, $\lambda_1 / p$ for $p$ kept moves. Either way it is computed on the prepared matrix, so the percentages reflect the transformed space.
- Zero total variance → all-zero scores, ratio 0.0.
- Two **independent** PCAs run per figure: one on $M^{+}$ (offense, x-axis), one on $M^{-}$ (defense, y-axis). The explained-variance ratio appears in the axis titles as a percentage. Dot color encodes adjusted net points (red→gray→green, symmetric around 0) — per-sequence in the `sequences` layout, the **per-match mean** in the `matches` layout.

## 11. Trends — `build_trend_figure` (per-match net/adjusted points)

Undated rows are dropped (count reported). Each match aggregates its sequences:

$$p_m = \sum_{\text{rows in } (date, video)} \text{net}(s) \quad \text{or} \quad \text{adj}(s)$$

ordered by date (YYYY-MM-DD lexicographic = chronological), ties by video. Then

$$\text{cumulative}_i = \frac{1}{i}\sum_{j \le i} p_j \quad (\text{running mean}), \qquad \text{rolling}_i = \frac{1}{\min(i, w)}\sum_{j = \max(1, i - w + 1)}^{i} p_j$$

The rolling average is a **trailing** pandas window ($center=False$) with `min_periods=1` — the first $w-1$ points use partial windows, so the series is defined from match 1. Note that with `min_periods=1`, $\text{rolling}_i = \text{cumulative}_i$ for $i \le w$; the two curves coincide until the window fills. Color scale: $c_{max} = \max(1, \max_i |p_i|)$.

## 12. Search — `execute_search`, deliberately no math

`execute_search` is a pure **filter pipeline**: no ranking, no weighting, no sorting. The pin bonus enters only through the precomputed `Adjusted Net Points` column (inclusive range filter $[\min, \max]$). Result order = wrestler name order (alphabetical), then stored row order. Attacks vs. defense is always a partition, never a multiplier — worth stating explicitly since it's a common assumption.

## 13. Conventions & edge cases worth documenting

- All score arithmetic uses `np.int16`; attribution uses float.
- All standard deviations are **population** ($ddof=0$, numpy default).
- All rounding is Python `round` (banker's rounding), applied per metric.
- Zero-denominator guards everywhere: attack ratio → 0.0, rates divisor → 1.0, z-scores → 0, win rate → 0.0, PCA zero-variance columns → ÷1.0, PCA zero-sum rows → ÷1.0.
- `W/L` and pin counts are per **sequence row**, not per match — a documented caveat for win rates and match outcomes.
- "Averages" mean different things in different tables: per-sequence (initiation), per-occurrence (move tables), per-match (rates, trends).
