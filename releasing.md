# Release sk8r and its docs together

Use this checklist for each release until sk8r 2.0 has a dedicated directory in this repository.

1. Agree on the release scope and pair the code and docs changes with links to the tracking issues. Record the candidate commit in each repository.
2. In the code repository, update the package version and homepage. Run the core suite, doc sync, type checks, and wheel build. Check that the wheel includes the packaged docs and license.
3. In the public docs repository, rerun every runnable example against that exact code candidate. Use temporary project and state directories. Record the code SHA, platform, Python version, and results, and label any interactive walkthrough that still needs a live run.
4. Update both short homepages together. Show the current 2.0 foundation version and link to live 1.x. Pin public links to the code tag, including its packaged docs index and any linked decision records. Publish or resolve the code tag before publishing docs that link to it.
5. Review the pair together. After publication, check that the tag resolves to the reviewed code commit, the public docs point to the same release, and links resolve. Record both published SHAs in the release issue.

For implementation details, see the [packaged checklist for v0.2.0](https://github.com/code-kasha/sk8r/blob/v0.2.0/src/sk8r/docs/releasing.md).

## Verified baseline

The `v0.1.0` code release at [`0102b08`](https://github.com/code-kasha/sk8r/tree/v0.1.0)
pairs with public docs at [`3879ffe`](https://github.com/code-kasha/sk8r-docs/tree/3879ffe8dd0c356f919505383c5fadbf8e26da21).
The core suite passed 42 tests, and eight Python examples passed on Windows with Python 3.14.5.
[Verification notes](verification.md)

## What shipped in v0.2.0

- An external adapter test fixture exercises `EXTENSION_API_VERSION = 1`, including fail-closed dispatch before guarded actions. [Connection reference](https://github.com/code-kasha/sk8r/blob/v0.2.0/src/sk8r/docs/code/core/connection.md)
- Undo regression tests cover fallback to the last-good history, receipt deduplication within a store, and dry-run ordering. [Undo reference](https://github.com/code-kasha/sk8r/blob/v0.2.0/src/sk8r/docs/code/core/undo.md)

Client prompts, events, and SDK dependencies belong in trucks. The adapter fixture ships in the test suite.

[Paired release and scope issue](https://github.com/code-kasha/sk8r/issues/7)
