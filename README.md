# sk8r docs

[![sk8r CI](https://github.com/code-kasha/sk8r/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/code-kasha/sk8r/actions/workflows/ci.yml)
[![Release v0.4.0](https://img.shields.io/badge/release-v0.4.0-blue)](https://github.com/code-kasha/sk8r/releases/tag/v0.4.0)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB)](https://github.com/code-kasha/sk8r/blob/v0.4.0/pyproject.toml)
[![sk8r core license: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/code-kasha/sk8r/blob/v0.4.0/LICENSE)
[![Offline docs](https://img.shields.io/badge/docs-offline-0A7EA4)](https://github.com/code-kasha/sk8r/blob/v0.4.0/src/sk8r/docs/INDEX.md)

sk8r helps people and AI assistants pick up project work across sessions. Use [sk8r 1.x](https://github.com/code-kasha/sk8r-1.x) for the live tool. The 2.0 build ships `sk8r.core`, its offline companion docs (`sk8r.docs`), a zero-dependency stdlib CLI (`sk8r.cli`), domain packages (`sk8r.guard`, `sk8r.handoff`, `sk8r.workspace`), and the first Bucket 2 AI-client truck (`sk8r.trucks.agy`, opt-in via `--ext agy`).

- [Run your first safe write](getting-started.md) in a temporary project.
- [Use the CLI](using/cli.md) with `sk8r` / `python -m sk8r` (`v0.4.0`).
- [Build with the core](code/core/index.md) using the `v0.4.0` Python API.
- [Try the Antigravity truck](https://github.com/code-kasha/sk8r/blob/v0.4.0/src/sk8r/docs/using/antigravity.md) (`--ext agy`, `sk8r-agy-hook`).
- Explore the workflows for [setup](using/setup.md), [project records](using/records.md), and [recovery](using/recovery.md).

See the [verification notes](verification.md) for the checks run against `sk8r v0.4.0`.

[Licensing across releases](licensing.md) · [Paired release checklist](releasing.md)
