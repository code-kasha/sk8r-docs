# Use the sk8r CLI

*These examples target the `sk8r v0.6.0` stdlib CLI (`sk8r` when installed, or `python -m sk8r` from source).*

`sk8r.cli` wraps `sk8r.core.project.Project` and `sk8r.docs` with zero third-party runtime dependencies.
Every mutating command is non-interactive and fail-closed: preview first, then confirm explicitly with `--yes`
(and optionally pin the exact reviewed plan with `--expect-digest`).

Follow the [quickstart](../getting-started.md) to check out `v0.6.0` and set `$env:PYTHONPATH = "$PWD/src"`
(or install the wheel so `sk8r` is on `PATH`).

## Preview, apply, update, and undo in a temporary folder

Run this Python snippet to exercise the CLI end to end in a temporary folder with `--json` output,
digest pinning, Pulse/log updates, health checks, and partial undo recovery:

```python
import io
import json
from contextlib import redirect_stdout
from pathlib import Path
from tempfile import TemporaryDirectory

from sk8r.cli import EXIT_OK, main


def run_json(argv):
    buf = io.StringIO()
    with redirect_stdout(buf):
        code = main(argv)
    return code, json.loads(buf.getvalue())


with TemporaryDirectory() as folder:
    root = Path(folder) / "day-trip"
    root.mkdir()
    state = Path(folder) / "state"
    common = ["--project", str(root), "--state-dir", str(state), "--json"]

    code, plan = run_json([*common, "setup", "plan", "--mode", "project", "--name", "day-trip"])
    assert code == EXIT_OK and not plan["is_empty"]

    code, applied = run_json(
        [
            *common,
            "setup",
            "apply",
            "--mode",
            "project",
            "--name",
            "day-trip",
            "--yes",
            "--expect-digest",
            plan["plan_digest"],
        ]
    )
    assert code == EXIT_OK and applied["ok"] and applied["applied_count"] == 3

    code, pulse = run_json(
        [*common, "pulse", "set", "--in-progress", "T1: Plan Sunday visit", "--next", "Check train times"]
    )
    assert code == EXIT_OK and pulse["next_step"] == "Check train times"

    code, log_out = run_json(
        [*common, "log", "append", "Moved to Sunday; museum closed Saturday.", "--actor", "planner"]
    )
    assert code == EXIT_OK and log_out["actor"] == "planner"

    code, doctor = run_json([*common, "doctor", "--quick"])
    assert code == EXIT_OK and doctor["is_healthy"]

    (root / "TODO.md").write_text("# Hand-edited plan\n", encoding="utf-8")
    code, undo_plan = run_json([*common, "undo", "preview"])
    assert code == EXIT_OK and undo_plan["actionable_count"] > 0

    code, restored = run_json(
        [*common, "undo", "restore", "--yes", "--expect-digest", undo_plan["plan_digest"]]
    )
    assert code == EXIT_OK and restored["undone_count"] > 0 and restored["left_count"] > 0
    assert (root / "TODO.md").read_text(encoding="utf-8") == "# Hand-edited plan\n"
    print("CLI workflow verified; hand-edited TODO.md survived undo.")
```

## Command overview

| Command | Purpose |
| --- | --- |
| `python -m sk8r setup plan\|check\|apply` | Preview setup, check drift (exit `1` if pending or failed), or apply (`--yes` / `--dry-run`, optional `--expect-digest`) |
| `python -m sk8r doctor [--quick]` | Read-only health checks; exits `1` when broken findings exist |
| `python -m sk8r status [--workspace]` | Git worktree root, branch, HEAD, and status counts (or workspace-wide read-only status) |
| `python -m sk8r commit` | Safe local-only Git commit via `CoreGit` (`--yes` / `--dry-run`). It refuses files that sk8r treats as private |
| `python -m sk8r guard check` | Validate committed agreement and write-guard policy |
| `python -m sk8r handoff write\|latest\|list\|read\|close` | Create, inspect, and close Markdown session handoffs |
| `python -m sk8r docs list\|read <topic>` | Browse packaged offline documentation from any directory |
| `python -m sk8r pulse read\|set` | Read or update `TODO.md` Pulse (`--in-progress`, `--next`, `--clear-*`) |
| `python -m sk8r log read\|append` | Read tail (`--limit >= 1`) or append a decision to `log.md` |
| `python -m sk8r undo list\|preview\|restore` | Inspect history, preview, or restore (`--yes` / `--dry-run`, optional `--expect-digest`; blocked in `--local` mode) |
| `python -m sk8r undo resolve` | Clear recovery markers after you checked the files they name (`--id` or `--all`, with `--yes` / `--dry-run`) |
| `python -m sk8r --ext <name> ext list\|run` | Load an opt-in extension (`claude`, `codex`, `antigravity` or `opencode`) and list or run its commands |

Global flags (`--project`, `--state-dir`, `--local`, `--json`) can appear before, between, or after subcommands.

## Safety boundaries and exit codes

- **No flag abbreviations:** `argparse` prefix abbreviation is disabled (`allow_abbrev=False`), so `--y` or `--a` fails with exit `2` without writing.
- **Existing `--project` directory required:** non-`docs` commands reject missing or non-directory `--project` paths with exit `2` before creating any folders.
- **Digest pinning:** `--expect-digest` binds `setup apply` to `plan_digest` and `undo restore` to `undo_plan_digest` (both `history_digest` and each item's actionable decision), failing closed with exit `1` if the plan changes between preview and apply.
- **Local-mode isolation:** `--local` keeps project files untouched and refuses `undo restore` (`UnsafePathError`).
- **Deterministic exit codes:** `0` for success (including intentional partial undo restores where hand-edited files are left untouched), `1` for domain/health/setup-failure/I/O errors, and `2` for CLI usage errors or missing `--yes` confirmation.

For full implementation details, symbol map, and design decisions, see the [packaged CLI reference for v0.6.0](https://github.com/code-kasha/sk8r/blob/v0.6.0/src/sk8r/docs/code/cli.md).
