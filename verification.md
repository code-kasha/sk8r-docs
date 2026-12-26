# Core documentation checks

## Release verification

The quickstart, the [CLI walkthrough](using/cli.md), and all seven core examples passed on Windows with
Python 3.14.5 against the [v0.7.0 release](https://github.com/code-kasha/sk8r/tree/v0.7.0) at `4edbecf`
(283 tests in the suite, on Windows and Linux with no failures; `ruff`, `pyright`, and wheel build green).

The quickstart, the [CLI walkthrough](using/cli.md), and all seven core examples passed on Windows with
Python 3.14.5 against the [v0.6.0 release](https://github.com/code-kasha/sk8r/tree/v0.6.0) at `73051e6`
(276 tests in the suite, on Windows and Linux with no failures; `ruff`, `pyright`, and wheel build green).

The quickstart, the [CLI walkthrough](using/cli.md), and all seven core examples passed on Windows with
Python 3.14.5 against the [v0.5.0 release](https://github.com/code-kasha/sk8r/tree/v0.5.0) at `a764738`
(220 tests in the suite, 2 of them skipped on each platform, on Windows and Linux with Python 3.14; `ruff`, `pyright`, and wheel build green).

The quickstart, the [CLI walkthrough](using/cli.md), and all seven core examples passed on Windows with
Python 3.14.5 against the [v0.4.1 release](https://github.com/code-kasha/sk8r/tree/v0.4.1) at `e561e5e`
(138 tests in the suite, 2 of them skipped on each platform, on Windows with Python 3.14 and Linux with Python 3.12; `ruff`, `pyright`, and wheel build green).

The quickstart, the [CLI walkthrough](using/cli.md), and all seven core examples passed on Windows with
Python 3.14.5 against the [v0.4.0 release](https://github.com/code-kasha/sk8r/tree/v0.4.0) at `6531897`
(78/78 tests passed across Python 3.11–3.14 and Windows Python 3.12 CI with `ruff`, `pyright`, and wheel build green).

The quickstart, the [CLI walkthrough](using/cli.md), and all seven core examples passed on Windows with
Python 3.14.5 against the [v0.3.0 release](https://github.com/code-kasha/sk8r/tree/v0.3.0) at `c547b4a`
(49/49 tests passed across Python 3.11–3.13 CI with `ruff`, `pyright`, and wheel build green).

The quickstart and all seven core examples passed on Windows with Python 3.14.5 against
the [v0.2.0 release](https://github.com/code-kasha/sk8r/tree/v0.2.0) at `c09b10e`.

The quickstart and all seven core examples also passed on Windows with Python 3.14.5 against
the [v0.1.1 release](https://github.com/code-kasha/sk8r/tree/v0.1.1) at `b2c64d7`.

The [quickstart](getting-started.md) and all seven Python examples in the [core guide](code/core/index.md)
passed on Windows with Python 3.14.5 against `sk8r v0.1.0` at `0102b08`.
The core release suite passed 42 tests. The interactive workflows still need end-to-end verification.

## Prior development checks on 21 December 2026

Windows, Python 3.14.5, Neon's `0.1.0.dev0` development checkout. All seven Python blocks in the
[core reference](code/core/index.md) ran with separate namespaces. File examples used temporary folders.
That development checkout passed 67 tests, including 65 unit tests, one integration test and one source style check.

| Example | Observed result | Related unit tests passed |
| --- | --- | --- |
| Safe saving | The backup held Saturday. A stale edit failed and Sunday survived. | 16 |
| Settings | The project supplied the name, the user supplied the kind and the built-in default supplied the plan. | 6 |
| Git | The itinerary remained untracked, with nothing staged or committed. | 8 |
| Records | A second store read the saved next step and retrieved the same decision by checking its log ID. | 7 |
| Undo | Declining preserved the note. Approving restored it and left the later train time intact. | 13 |
| Setup | Declining left the project empty. Approval created three files. The next plan was empty. | 13 |
| Connection | The registered checklist command returned only the unchecked train task. | 2 |

Separate setup checks preserved comments and spacing with LF and CRLF line endings. Undo restored
the original bytes. An unsupported inline-table change stopped without modifying the file.

The records tests also covered hand edits and repeated warnings. Undo tests covered damaged history,
corrupted backups and reversing several changes to one file. A second store in one Python process
does not exercise a real chat handover. The application-level checks below still need a release build.

## Before publication

Use a fresh temporary project for each check. Record the build, platform, actual result and any limitations.

| Area | Exercise | Expected evidence |
| --- | --- | --- |
| Setup | Preview twice, change a target after approval, then rerun after successful setup. | Changed plans need fresh approval. A repeat run duplicates nothing. |
| Local records | Start with existing instructions and an occupied note name. Try a linked working copy. | Existing files stay intact. Shared exclude changes require consent. |
| Settings | Set the trip's project kind to `general`. Try relaxing a personal guard restriction there. | Only that project changes kind. The unsafe override is rejected. |
| Git | Try a real monitor, filter and hook in a disposable untrusted repository. | No unexpected execution. Skipped comparisons are visible. |
| Records | Run the Sunday exercise in a fresh shared copy with another AI tool. | Correct day, reason, next task and booking limit, with no invented train time. Record both client versions. |
| Undo | Edit one saved file manually and damage an unrelated history entry. | Preview distinguishes restorable and skipped changes. The manual edit survives. |
| Non-code files | Restore a changed document from an external checkpoint and reverse a rename. | Original contents match and the documents stayed outside Git. |
| Extension connection | Load a small checklist alongside a broken extension. | The failure is reported and the working checklist remains usable. |

Add exact commands and example output only after trying them on the matching build. Check the offline
guides against the same version. Keep private notes, paths and credentials out of published examples.
