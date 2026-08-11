# MatStat

MatStat is a Python 3.13 suite for the statistical analysis and move- and position-specific film generation of **folkstyle wrestling** film. It is a descriptive tool, not a predictive one — its goal is to statistically describe wrestlers so coaches can spot insights about technique and the effectiveness of moves, ties, and combinations of them.

## What it does

MatStat tags wrestling matches, extracts sequence data, generates statistical reports, and creates highlight reels. It embeds chapter metadata directly into video files as the data source for analyzing wrestler performance, move effectiveness, and match dynamics.

The workflow:

1. **Tag** — upload raw footage, then mark each action sequence with ties, moves, and scoring. Output is a new `.mkv` with embedded chapter metadata.
2. **Tabulate** — extract the chapter data from every tagged video and aggregate it into per-wrestler CSV files (`stats/wrestler_data/`).
3. **Analyze & use** — reports, clip reels, cross-wrestler search, PCA, and per-match trends all read from those CSVs.

## Key features

- **Single web interface** — a FastAPI web app (`uvicorn scripts.web.app:app --reload`) with seven tabs: Log Match, Tabulate & Report, Combine Clips, Search, Pattern Map, Trends, Review & Fix. Browsers can't play `.mkv`, so videos stream as progressive HLS previews that start within seconds while the rest encodes in the background.
- **Batch video upload** into the untagged pool, with per-file success/conflict/error reporting.
- **Interactive tagging** of sequences with ties/positions, moves, and scoring (each move can be counted multiple times per sequence).
- **Dual-wrestler mode** — tag both wrestlers in one pass with their own ties and a match outcome (Win/Loss); per-wrestler stats are derived for both sides automatically.
- **Match dates** — record a `YYYY-MM-DD` date per match; stored as a `Match Date` column in compiled CSVs, powering per-match trends over a season.
- **Ruleset-driven scoring** — the point values behind net-point statistics come from the active ruleset in `cfg/config.json` (folkstyle defaults, plus Freestyle and Greco-Roman templates).
- **Cross-wrestler search**, **interactive PCA** (brush-select sequences on an offense-vs-defense component scatter), and **Trends** (per-match net/adjusted points with cumulative and rolling averages).
- **Authentication** — password-protected by default to guard wrestler PII and video; single active session, HMAC-signed cookies, `Secure`-cookie support for HTTPS.

## Quick start

```bash
git clone https://github.com/MDKattner/MatStat.git
cd MatStat

# NixOS
nix-shell
uvicorn scripts.web.app:app --reload     # http://127.0.0.1:8000

# Other platforms
pipenv install
pipenv run uvicorn scripts.web.app:app --reload
```

Auth is on by default — set `MATSTAT_PASSWORD`, or use `MATSTAT_AUTH=off` for a trusted local setup.

## Configuration

Tagging options live in `cfg/` as JSON — `config.json` (moves, ties, active ruleset, per-ruleset scoring outcomes) and `Wrestlers.json` (roster, gitignored — it holds real names). Edit them directly or through the built-in Config Editor (header gear button).

## Development

Run the 380-test pytest suite with `pytest` (~6s). See the repository `AGENTS.md` for the full code-style and architecture guide.

> This wiki is versioned as a git submodule at `wiki/` in the MatStat repository. Clone with `git submodule update --init`; changes are pushed to the wiki's `master` branch.
