# sk8r docs

[![sk8r CI](https://github.com/code-kasha/sk8r/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/code-kasha/sk8r/actions/workflows/ci.yml)
[![Release v0.7.0](https://img.shields.io/badge/release-v0.7.0-blue)](https://github.com/code-kasha/sk8r/releases/tag/v0.7.0)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB)](https://github.com/code-kasha/sk8r/blob/v0.7.0/pyproject.toml)
[![sk8r core license: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/code-kasha/sk8r/blob/v0.7.0/LICENSE)
[![Offline docs](https://img.shields.io/badge/docs-offline-0A7EA4)](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/INDEX.md)

sk8r helps people and AI assistants pick up project work across sessions. Use [sk8r 1.x](https://github.com/code-kasha/sk8r-1.x) for the live tool. The 2.0 build ships `sk8r.core`, its offline companion docs (`sk8r.docs`), a zero-dependency stdlib CLI (`sk8r.cli`), domain packages (`sk8r.guard`, `sk8r.handoff`, `sk8r.workspace`), and opt-in trucks for Claude Code, Codex, Google Antigravity and OpenCode (`sk8r.trucks`, `--ext <name>`).

> **sk8r 0.7.0 is out. Do you use Claude Code? Please update, and run setup again.** Claude Code didn't ask sk8r about delete and move commands behind `sudo`, `env` and a few others. The guard now also checks Git commands such as `git rm`, in Claude Code, Codex, Antigravity and OpenCode. It's a helmet, not a wall, so keep your backups. **If you use OpenCode, run setup again too.** [What's new, and what to do](https://github.com/code-kasha/sk8r/releases/tag/v0.7.0)
>
> **Still on 0.4.0 or older?** Those versions could also run a program from an untrusted project, mainly on Windows. sk8r 1.10.0 is not affected by that. [About that fix](https://github.com/code-kasha/sk8r/releases/tag/v0.4.1)

- [Run your first safe write](getting-started.md) in a temporary project.
- [Use the CLI](using/cli.md) with `sk8r` / `python -m sk8r` (`v0.7.0`).
- [Build with the core](code/core/index.md) using the `v0.7.0` Python API.
- Connect your AI tool: [Claude Code](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/using/claude.md), [Codex](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/using/codex.md), [Antigravity](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/using/antigravity.md) or [OpenCode](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/using/opencode.md). Install sk8r outside your project first.
- [Keep private notes out of a shared repository](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/using/privacy.md).
- Explore the workflows for [setup](using/setup.md), [project records](using/records.md), and [recovery](using/recovery.md).

See the [verification notes](verification.md) for the checks run against `sk8r v0.7.0`.

[Licensing across releases](licensing.md) · [Paired release checklist](releasing.md)
