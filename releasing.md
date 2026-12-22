# Release sk8r and its docs together

Use this checklist for each release until sk8r 2.0 has a dedicated directory in this repository.

1. Agree on the release scope and pair the code and docs changes with links to the tracking issues. Record the candidate commit in each repository.
2. In the code repository, update the package version and homepage. Run the core suite, doc sync, type checks, and wheel build. Check that the wheel includes the packaged docs and license.
3. In the public docs repository, rerun every runnable example against that exact code candidate. Use temporary project and state directories. Record the code SHA, platform, Python version, and results, and label any interactive walkthrough that still needs a live run.
4. Update both short homepages together. Show the current 2.0 foundation version and link to live 1.x. Pin public links to the code tag, including its packaged docs index and any linked decision records. Publish or resolve the code tag before publishing docs that link to it.
5. Review the pair together. After publication, check that the tag resolves to the reviewed code commit, the public docs point to the same release, and links resolve. Record both published SHAs in the release issue.

For implementation details, see the [packaged checklist for v0.3.0](https://github.com/code-kasha/sk8r/blob/v0.3.0/src/sk8r/docs/releasing.md).

## Verified baseline

The `v0.2.0` code release at [`c09b10e`](https://github.com/code-kasha/sk8r/tree/v0.2.0)
pairs with public docs at [`fb03e7c`](https://github.com/code-kasha/sk8r-docs/tree/fb03e7c15cb709c9e530e17d70161ed099632843).
The core suite passed 44 tests across Python 3.11–3.13 CI, and eight Python examples passed on Windows with Python 3.14.5.
[Verification notes](verification.md)

## What shipped in v0.3.0

- A zero-dependency stdlib CLI (`sk8r.cli`, `[project.scripts] sk8r = "sk8r.cli:main"`, and `python -m sk8r`) wrapping `Project` and `sk8r.docs`, leaving `sk8r.core` untouched. [CLI reference](https://github.com/code-kasha/sk8r/blob/v0.3.0/src/sk8r/docs/code/cli.md)
- Read/check commands (`setup plan/check`, `doctor`, `status`, `docs list/read`) and guarded mutating workflows (`setup apply`, `pulse read/set`, `log read/append`, `undo list/preview/restore`) with fail-closed `--yes` / `--dry-run`, `allow_abbrev=False`, preview-to-apply `plan_digest` pinning, `--project` directory validation, `--local` undo isolation, sanitized terminal text, pure-ASCII JSON, and deterministic exit codes (`0`/`1`/`2`).

[CLI shell issue (#16)](https://github.com/code-kasha/sk8r/issues/16) · [CLI mutating workflows issue (#17)](https://github.com/code-kasha/sk8r/issues/17) · [CLI PR (#18)](https://github.com/code-kasha/sk8r/pull/18) · [Release PR (#19)](https://github.com/code-kasha/sk8r/pull/19)
