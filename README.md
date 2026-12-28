# 🎆 ARA 5885 · Planner · Auroras & Sky Phenomena

[![CI](https://github.com/allyxzs/ara5885/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5885/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5885/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5885/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5885/)

## About
A local-first, trilingual night sky agent for **Auroras & Sky Phenomena** in the **Planner** role. **Function:** Educational geomagnetic activity schedule. Plan dates, targets, tasks and reminders for the night sky.

- 🎆 Educational geomagnetic activity schedule
- 🎆 Auroras & Sky Phenomena: set the target date and work backwards
- 🎆 Pack a red flashlight, warm clothes and your checklist
- 🎆 Log what you saw and review the session afterwards

## Screenshot
![ARA 5885 screenshot](docs/screenshot.png)

## Demo
![ARA 5885 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy, safety & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Sky safety: never look directly at the Sun; solar viewing only with a certified solar filter. Educational tool, not a substitute for official forecasts or observatory guidance.

## Development
Crystal is the primary language: the tested core lives in `src/ara5885.cr` with specs in `spec/ara5885_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
