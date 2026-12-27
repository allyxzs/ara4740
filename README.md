# Stage Makeup Planner · ARA 4740

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4740/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4740/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Stage Makeup Planner logo">

**Local stage makeup planner with goals, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local stage makeup planner with goals, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A premiere date becomes a weekly number: scenes left divided by rehearsal weeks. Adjust the pace, never the warm-up or the rest day.
- Stage makeup is drawing for the last row: test under the actual light, photograph from the house, and keep skin-safe products per actor, never shared.
- Progress is information, not pressure: a slower rehearsal week is data for the plan, and rest and warm-up come before speed to the premiere.
- Everything stays on this device: export a local JSON backup you control; nothing about your productions or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:47400> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned makeup designs** = `36.0`
- **Already done** = `9.0`
- **Done per week** = `1.0`
- **Weeks in the plan** = `9.0`

Outputs:

- **Still to do**: `27.0`
- **Needed per week**: `3.0`
- **Projected by the deadline**: `18.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4740 demo
Stage Makeup Planner
{"agent": "ara4740", "name": "Stage Makeup Planner", "inputs": [36.0, 9.0, 1.0, 9.0], "result": [27.0, 3.0, 18.0, 25.0]}
$ ./bin/ara4740 calculate 36.0 9.0 1.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4740","port":47400}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your stage data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Protected plays and texts appear only as short excerpts with credit; check performance rights before staging any work that is not yours. Stage makeup is drawing for the last row: test under the actual light, photograph from the house, and keep skin-safe products per actor, never shared.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (47xx · Theatre, Stage & Performance).
