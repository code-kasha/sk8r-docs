# Release sk8r and its docs together

Use this checklist for each release until sk8r 2.0 has a dedicated directory in this repository.

1. Agree on the release scope and pair the code and docs changes with links to the tracking issues. Record the candidate commit in each repository.
2. In the code repository, update the package version and homepage. Run the core suite, doc sync, type checks, and wheel build. Check that the wheel includes the packaged docs and license.
3. In the public docs repository, rerun every runnable example against that exact code candidate. Use temporary project and state directories. Record the code SHA, platform, Python version, and results, and label any interactive walkthrough that still needs a live run.
4. Update both short homepages together. Show the current 2.0 foundation version and link to live 1.x. Pin public links to the code tag, including its packaged docs index and any linked decision records. Publish or resolve the code tag before publishing docs that link to it.
5. Review the pair together. After publication, check that the tag resolves to the reviewed code commit, the public docs point to the same release, and links resolve. Record both published SHAs in the release issue.

For implementation details, see the [packaged checklist for v0.7.0](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/releasing.md).

## Verified baseline

The `v0.7.0` code release at [`4edbecf`](https://github.com/code-kasha/sk8r/tree/v0.7.0) pairs with the docs commit that adds this line.
The `v0.6.0` code release at [`73051e6`](https://github.com/code-kasha/sk8r/tree/v0.6.0)
pairs with public docs at [`3e5e1cf`](https://github.com/code-kasha/sk8r-docs/tree/3e5e1cf).
The `v0.5.0` code release at [`a764738`](https://github.com/code-kasha/sk8r/tree/v0.5.0)
pairs with public docs at [`d13e09d`](https://github.com/code-kasha/sk8r-docs/tree/d13e09d).
The `v0.4.1` code release at [`e561e5e`](https://github.com/code-kasha/sk8r/tree/v0.4.1)
pairs with public docs at [`22090cc`](https://github.com/code-kasha/sk8r-docs/tree/22090cc).
The `v0.4.0` code release at [`6531897`](https://github.com/code-kasha/sk8r/tree/v0.4.0)
pairs with public docs at [`26898e6`](https://github.com/code-kasha/sk8r-docs/tree/26898e6).
[Verification notes](verification.md)

## What shipped in v0.7.0

- **A security fix for Claude Code:** it now asks sk8r about delete and move commands behind `sudo`, `env`, `exec`, `xargs` with options, `rg --pre` and `start`. Run setup again. [Release notes](https://github.com/code-kasha/sk8r/releases/tag/v0.7.0) · [Claude Code](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/using/claude.md)
- **Git commands:** `git rm`, `git mv` and `git worktree remove` are stopped when they hit your rules, guard files or project. For OpenCode, run setup again. [OpenCode](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/using/opencode.md)
- **Your choice, and why:** unsaved work, saved Git settings and nicknames stay yours to manage. Every guide says so.
- **Antigravity:** plugins from 0.4.0 to 0.5.0 guard your file edits again after an update. [Antigravity](https://github.com/code-kasha/sk8r/blob/v0.7.0/src/sk8r/docs/using/antigravity.md)
- **Fewer false alarms** for text in `sed`, `awk`, `pytest -k`, `gh pr` and `gh issue`.

## What shipped in v0.6.0

- **Security fixes:** please update from `v0.5.0`. [Release notes](https://github.com/code-kasha/sk8r/releases/tag/v0.6.0)
- **One guard for all four AI tools:** file edits, and delete and move commands, are checked the same way in Claude Code, Codex, Antigravity and OpenCode. Run setup again for Codex, Antigravity and OpenCode. In Codex, trust the changed hooks afterwards. [Codex](https://github.com/code-kasha/sk8r/blob/v0.6.0/src/sk8r/docs/using/codex.md) · [Antigravity](https://github.com/code-kasha/sk8r/blob/v0.6.0/src/sk8r/docs/using/antigravity.md) · [OpenCode](https://github.com/code-kasha/sk8r/blob/v0.6.0/src/sk8r/docs/using/opencode.md)
- **Antigravity's name:** use `--ext antigravity` instead of `--ext agy`.
- **Your own truck:** a blueprint for connecting another AI tool. [Guide](https://github.com/code-kasha/sk8r/blob/v0.6.0/src/sk8r/docs/using/new-truck.md)
- **Setup and Doctor** say what the guard checks, what it doesn't, and what stays your responsibility.

## What shipped in v0.5.0

- **Guard for commands in Claude Code:** delete and move commands are checked before they run, and Claude is told when a command changes the project's rules. Run setup for Claude Code again to get it. [Claude Code guide](https://github.com/code-kasha/sk8r/blob/v0.5.0/src/sk8r/docs/using/claude.md)
- **Guard files:** all four AI tools protect the guard files of every tool. You change those files yourself.
- **Undo:** works after Git changes line endings, and keeps older steps when part of its history is damaged. [Recovery guide](https://github.com/code-kasha/sk8r/blob/v0.5.0/src/sk8r/docs/using/recovery.md)
- **Doctor and log:** a `TODO.md` that isn't UTF-8 is named as such, and log entries with several lines keep their words apart.

## What shipped in v0.4.1

- **Security fix (`#40`):** sk8r starts only programs that are installed outside the project. Update from `v0.4.0` or older. [Release notes](https://github.com/code-kasha/sk8r/releases/tag/v0.4.1)
- **Trucks (`#35`, `#36`, `#39`):** Claude Code, Codex and OpenCode, opt-in like Antigravity. [Claude Code](https://github.com/code-kasha/sk8r/blob/v0.4.1/src/sk8r/docs/using/claude.md) · [Codex](https://github.com/code-kasha/sk8r/blob/v0.4.1/src/sk8r/docs/using/codex.md) · [OpenCode](https://github.com/code-kasha/sk8r/blob/v0.4.1/src/sk8r/docs/using/opencode.md)
- **Private files (`#37`):** Git ignores handoffs by default, `sk8r commit` refuses private files, and Doctor reports more of them. [Privacy guide](https://github.com/code-kasha/sk8r/blob/v0.4.1/src/sk8r/docs/using/privacy.md)
- **Locks and undo (`#34`):** a crashed command no longer leaves the project locked, and `sk8r undo resolve` clears recovery markers you have checked.

## What shipped in v0.3.1 and v0.4.0

- **Safe local commits & opt-in extensions (`v0.3.1`, `#21`, `#22`):** `sk8r commit` over `CoreGit` and explicit opt-in `--ext` / `sk8r ext list|run` via `CoreConnection`.
- **Core safety hardening (`#27`):** undo preflight + honest committed-state errors and recovery markers, centralized private-state symlink/reparse validation, lock metadata/diagnostics, and an acyclic `sk8r.core`.
- **First Bucket 2 AI-client truck (`#28`, `#29`):** `sk8r.trucks.agy` (`--ext agy`) with native `.agents/plugins/sk8r/` plugin, fail-closed `PreToolUse` guard, read-only `SessionStart` summary, and dedicated `sk8r-agy-hook` console script. [Antigravity truck reference](https://github.com/code-kasha/sk8r/blob/v0.4.0/src/sk8r/docs/code/trucks/agy.md) · [Antigravity guide](https://github.com/code-kasha/sk8r/blob/v0.4.0/src/sk8r/docs/using/antigravity.md)
- **Hardening & Windows CI (`#29`–`#33`):** Markdown handoff/Pulse/Doctor/Setup fixes, Windows Python 3.12 CI coverage with 8.3 short-path handling, and updated recovery/Doctor docs.

[Core hardening (#27)](https://github.com/code-kasha/sk8r/pull/27) · [Antigravity truck (#28)](https://github.com/code-kasha/sk8r/pull/28) · [Windows CI & review fixes (#31)](https://github.com/code-kasha/sk8r/pull/31) · [Release PR (#33)](https://github.com/code-kasha/sk8r/pull/33)
