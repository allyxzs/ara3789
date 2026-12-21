# Ancient Calendars Routine Coach · ARA 3789

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans a gentle time routine for ancient calendar cycles: sessions, milestones, review time and a 4-week goal.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans a gentle time routine for ancient calendar cycles: sessions, milestones, review time and a 4-week goal. The demo is offline and deterministic: same input, same output, every time.

- Short sessions you repeat beat heroic sessions you skip.
- Review is where time sense gets built: redraw the week from memory.
- Count milestones checked, not hours guessed.
- End each session choosing tomorrow's first milestone.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:37890> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Routine sessions per week** = `3.0`
- **Minutes per session** = `55.0`
- **Milestones per session** = `8.0`
- **Review share (%)** = `25.0`

Outputs:

- **Routine hours per week**: `2.75`
- **Milestones per week**: `24.0`
- **Review minutes per week**: `41.25`
- **4-week sessions goal**: `12.0`

```console
$ ./bin/ara3789 demo
Ancient Calendars Routine Coach
{"agent": "ara3789", "name": "Ancient Calendars Routine Coach", "inputs": [3.0, 55.0, 8.0, 25.0], "result": [2.75, 24.0, 41.25, 12.0]}
$ ./bin/ara3789 calculate 3.0 55.0 8.0 25.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3789","port":37890}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a live clock: this agent has no calendar sync, no time-zone database and no live data - every span, cycle, offset and hour is a number you type, and the demo uses fixed dates (start day-of-year 15, hour 9) so results are deterministic offline. Date math is proleptic Gregorian-style counting for the stated model; real holidays, DST rules, historical calendars and astronomy need official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
