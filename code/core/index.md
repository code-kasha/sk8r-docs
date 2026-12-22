# Build with the sk8r core

*These examples target the `sk8r v0.1.1` Python API.*

If you are building a checklist package, let the core handle saving, settings and setup. Your package
decides what counts as a finished task. A truck handles events from a particular AI tool. Neither the
checklist nor the core needs a separate implementation for each AI client.

Follow the [quickstart](../../getting-started.md) to load the tagged source and create a `Project`.
The blocks below run independently in temporary folders, so you can exercise each component on its own.
Use `Project` in your package when you want the components to share the same root and state directory.

## Safewrite

Use the shared writer for project changes. Capture the version you intend to edit before preparing
the replacement. Passing that snapshot lets the writer reject a stale edit.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from sk8r.core.errors import ConcurrentChangeError
from sk8r.core.safewrite import SafeFileWriter, snapshot_file

with TemporaryDirectory() as folder:
    root = Path(folder) / "day-trip"
    root.mkdir()
    writer = SafeFileWriter(root, state_dir=Path(folder) / "state")
    path = root / "trip.txt"
    first = writer.write_text("trip.txt", "Saturday")
    assert first.backup_path is None
    original = snapshot_file(path)
    saved = writer.write_text("trip.txt", "Sunday", expected_snapshot=original)
    assert saved.backup_path.read_bytes() == b"Saturday"

    try:
        writer.write_text("trip.txt", "Monday", expected_snapshot=original)
    except ConcurrentChangeError:
        assert path.read_bytes() == b"Sunday"
        print("The newer plan survived.")
    else:
        raise AssertionError("A stale edit replaced the newer plan")
```

The second save returns a receipt pointing to the Saturday backup. The third attempt still expects
Saturday, so it fails. Read the current file and reconsider the proposed edit before retrying.
Only completed writes belong in undo history.

## Settings

Use the effective setting and its source together when explaining why a value applies. The filenames
below are explicit inputs to the example. They do not prescribe a location for personal settings.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from sk8r.core.settings import SettingsStore

with TemporaryDirectory() as folder:
    personal = Path(folder) / "defaults.toml"
    project = Path(folder) / "sk8r.toml"
    personal.write_text('[project]\nkind = "general"\n', encoding="utf-8")
    project.write_text('[project]\nname = "day-trip"\n', encoding="utf-8")
    values = SettingsStore().load(
        user_defaults_path=personal, project_config_path=project
    )
    assert values.get("project", "name") == "day-trip"
    assert values.get("project", "kind") == "general"
    for key in ("name", "kind", "plan"):
        print(key, values.source_of("project", key))
```

Expect `name project`, `kind user` and `plan default` on separate lines. A module declares its own
settings, defaults and permitted values. Report invalid input to the user. A project cannot override
personal safety settings to make them less restrictive.

## Git

With Git installed, try inspecting an empty local repository. The Git command creates only the temporary
test fixture. The core then lists the new file without staging it or making a commit.

```python
from pathlib import Path
from subprocess import run
from tempfile import TemporaryDirectory

from sk8r.core.git import CoreGit

with TemporaryDirectory() as folder:
    root = Path(folder)
    run(["git", "init", "--quiet"], cwd=root, check=True)
    (root / "trip.txt").write_text("Sunday", encoding="utf-8")
    repo = CoreGit.discover(root)
    status = repo.status()
    assert "trip.txt" in status.untracked
    assert not status.staged
    assert not repo.has_commits()
    print("The itinerary is still untracked.")
```

Route Git operations through the core. During a status check, avoid optional locks, fetching,
credential prompts, external diff programs and text converters. Disable the pager and file-system monitor.
Bound the wait. In an untrusted project, skip checks that could run its filters and tell the caller
which results are missing. An incomplete check cannot establish that a working copy is clean.

The core can make a local commit. Pushing, merging, deleting branches and rewriting history are outside
this interface. An ownership exception is limited to one approved command in one exact directory.

## Records

Use `RecordsStore` to update the Pulse without replacing the tasks below it. Append the reason for
the change separately. This example reopens the records through a second store to check what was saved.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from sk8r.core.records import RecordsStore

with TemporaryDirectory() as folder:
    root = Path(folder) / "day-trip"
    root.mkdir()
    state = Path(folder) / "state"
    records = RecordsStore(root, state_dir=state)
    next_step = "T2: Check Sunday train times. Don't book anything."
    records.update_pulse(
        in_progress=["T1: Plan the Sunday museum visit"], next_step=next_step
    )
    entry, receipt = records.append_log(
        "Moved to Sunday because the museum is closed on Saturday.", actor="planner"
    )
    assert receipt.committed

    reader = RecordsStore(root, state_dir=state)
    pulse = reader.read_pulse(chat_id="trip-review", new_chat=True)
    latest, = reader.read_log_tail(limit=1)
    assert pulse.next_step == next_step
    assert latest.record_id == entry.record_id
    print(latest.message)
    print(pulse.next_step)
```

For existing logs, appends store the new chunk and its offset, length and checksum. The writer checks
metadata and up to the last 1,024 bytes. An earlier edit that leaves the metadata and tail unchanged
can go unnoticed. Undo checks the appended slice before truncating it.

`read_log_tail` defaults to 20 entries and a 65,536-byte read limit. The latest entry answers this
example because the log contains one decision. In a busy project, check that an entry concerns the
current task. A receipt's `committed` flag describes the file write, not a Git commit.

Show `pulse.visible_warnings` to the current chat. Use `pulse.warnings` to inspect all detected issues,
including ones already shown. Set `new_chat=True` on the first read of a new chat. See the
[hand-edited plan](../../using/records.md) for a task that can trigger a warning.

## Undo

Connect the writer to `UndoStore` before saving. Here both files already exist. Someone adds a train
time after the writer saves the itinerary. Only the museum note should be restored.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from sk8r.core.safewrite import SafeFileWriter
from sk8r.core.undo import UndoStore

with TemporaryDirectory() as folder:
    root = Path(folder) / "day-trip"
    root.mkdir()
    state = Path(folder) / "state"
    trip, note = root / "trip.txt", root / "museum.txt"
    trip.write_text("Saturday", encoding="utf-8")
    note.write_text("Check hours", encoding="utf-8")
    writer = SafeFileWriter(root, state_dir=state)
    undo = UndoStore(root, state_dir=state, writer=writer)
    writer.set_commit_callback(undo.record_receipt)
    writer.write_text("trip.txt", "Sunday")
    writer.write_text("museum.txt", "Closed Saturday")
    trip.write_text("Sunday, 09:15 train", encoding="utf-8")

    plan = undo.plan_undo()
    assert len(plan.items) == 2 and plan.actionable_count == 1
    for item in plan.items:
        print(item.record.relative_path, "restore" if item.will_undo else "leave")
    assert undo.apply_undo(plan, confirm_fn=lambda _: False).cancelled
    assert note.read_text(encoding="utf-8") == "Closed Saturday"

    # Simulate approval for this temporary example only.
    result = undo.apply_undo(plan, confirm_fn=lambda _: True)
    assert (result.undone_count, result.left_count) == (1, 1)
    assert note.read_text(encoding="utf-8") == "Check hours"
    assert trip.read_text(encoding="utf-8") == "Sunday, 09:15 train"
```

In an application, present the paths, actions, skip reasons, available backup locations and any
`plan.damaged` entries to the person deciding. Return their actual answer from `confirm_fn`.
Applying a nonempty plan without confirmation raises `ConfirmationRequiredError`. Report the actual
outcomes after applying the plan. See the [recovery walkthrough](../../using/recovery.md).

## Setup

Use the same plan for the preview and the approval. This example previews an empty project, declines
once and then simulates approval inside the temporary directory. A second preview should be empty.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from sk8r.core.setup import SetupEngine

with TemporaryDirectory() as folder:
    root = Path(folder) / "day-trip"
    root.mkdir()
    engine = SetupEngine(root, state_dir=Path(folder) / "state")
    options = dict(mode="project", project_name="day-trip", guard_choice="strict")
    plan = engine.plan_setup(**options)
    print(*plan.preview_lines(), sep="\n")
    assert engine.apply_setup(plan, confirm_fn=lambda _: False).cancelled
    assert not list(root.iterdir())

    # Simulated consent only for these temporary files.
    result = engine.apply_setup(plan, confirm_fn=lambda _: True)
    assert len(result.applied) == 3
    assert {p.name for p in root.iterdir()} == {"sk8r.toml", "TODO.md", "log.md"}
    assert engine.plan_setup(**options).is_empty
```

Inspect `plan.failures` for extension planners that failed. The remaining steps can still be reviewed.
Use the same project and state directories for planning and applying. Pass personal defaults through
`user_defaults_path` or `user_data` so the preview validates the proposed guard choice. In local mode
without Git metadata, supply an external `state_dir`. Omit `project_name` and `project_kind` on a rerun
to keep the existing values. Setup edits supported values in place and preserves comments. If the
target is multiline, inside an inline table or ambiguous, handle `SetupError` by showing the reason
and asking for a manual edit. Generate a fresh plan afterward.

In a real application, show the proposed changes and collect the person's decision in `confirm_fn`.
If a target changes and setup raises `SetupDriftError`, generate a new preview and ask again.
Keep `allow_external` off unless the person has approved the specific external paths. Automatic
project undo does not restore external configuration. See [local and shared setup](../../using/setup.md).

## Connection

Use `CoreConnection` to register an `Extension`. A checklist needs only one command to start.
This example calls it directly in Python. It requires no package installation or CLI entry point.

```python
from sk8r.core.connection import CommandSpec, CoreConnection, Extension

def pending(lines):
    return [line[6:] for line in lines if line.startswith("- [ ] ")]

connection = CoreConnection()
checklist = Extension(
    name="trip-checklist",
    commands=(CommandSpec(name="pending", summary="List open tasks", handler=pending),),
)
if not connection.register(checklist):
    raise RuntimeError(connection.failure_messages())
tasks = ["- [x] Choose the day", "- [ ] Check Sunday trains"]
assert connection.run_command("pending", tasks) == ["Check Sunday trains"]
print(connection.run_command("pending", tasks))
```

The command returns only the unchecked item. Add contributions as the package grows.

| Field | What a checklist could contribute |
| --- | --- |
| `commands` | A `CommandSpec` for listing open tasks |
| `settings` | A `SettingSpec` for the list location |
| `messages` | Message IDs and their default wording |
| `checks` | A `CheckSpec` to see whether the list is readable |
| `setup_steps` | A `SetupStep` that proposes creating the list in the shared preview |
| `moments` | A `MomentSpec` that responds to `chat_start` |
| `guide_topic` | A `GuideTopic` explaining how to use the checklist |

Pass the project's setup engine as `CoreConnection(setup_engine=engine)` before registering setup
steps. To load an extension from a factory, use `load_factory(name, factory)`. Inspect `failures()`
for the name, stage and reason if loading fails. Registration is explicit in this build.
