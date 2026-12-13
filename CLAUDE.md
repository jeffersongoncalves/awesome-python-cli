# CLAUDE.md

## What This Repo Is

A generated awesome list. `README.md` is rendered by `awesome.js` in [`jeffersongoncalves/jeffersongoncalves`](https://github.com/jeffersongoncalves/jeffersongoncalves) and pushed here by its `update-awesome.yml` workflow on every `plugins.json`/`awesome.js` change and daily at 06:00 UTC. Only `README.md` is overwritten; other files (like this one) are kept.

**Never edit `README.md` here** — fix the generator or the data in the profile repo instead.

## Where the content comes from

- **Active projects:** the `cliPython` key of `plugins.json` (Python CLIs on PyPI; `pypi` field carries the PyPI project name). Currently empty: every Python CLI was ported to Rust (`awesome-rust-cli`, `cliRust` key) in December 2026.
- **Archived projects:** the `archived` array of the `cliPython` entry in `LISTS` (`awesome.js`), as `[title, repo, successor]`. They render in the "🗄️ Archived" table (project → Rust replacement) and don't count toward the total.

## Archiving a CLI (manual step)

When a CLI from this list gets archived:

1. Remove it from `cliPython` in `plugins.json`.
2. Add `[title, repo, successor]` to the `cliPython` entry's `archived` array in `awesome.js`.
3. Commit + push the profile repo (`git pull` first — its CI commits to `master`); the workflow republishes this README.

Skipping step 2 makes the project disappear from this list without a trace — that is how this repo went blank after the Rust ports.
