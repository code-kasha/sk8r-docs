# Run your first safe write

You’ll save a museum itinerary, update it, and see what happens when a second editor tries to save an older version. The example uses a temporary folder and the `sk8r v0.7.0` Python library.

With Git and Python 3.11 or newer, run these commands in PowerShell from a folder where you want the source checkout:

```powershell
git clone --branch v0.7.0 https://github.com/code-kasha/sk8r.git sk8r-v0.7.0
Set-Location sk8r-v0.7.0
$env:PYTHONPATH = "$PWD/src"
```

Save the following as `safe_write.py` in a scratch folder and run `python <path-to-safe_write.py>` in the same PowerShell session.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from sk8r.core import Project
from sk8r.core.errors import ConcurrentChangeError
from sk8r.core.safewrite import snapshot_file

with TemporaryDirectory() as temporary:
    base = Path(temporary)
    root = base / "day-trip"
    root.mkdir()
    project = Project(root, state_dir=base / "state")
    writer = project.writer
    writer.write_text("trip.txt", "Saturday")
    original = snapshot_file(root / "trip.txt")
    receipt = writer.write_text("trip.txt", "Sunday", expected_snapshot=original)
    assert receipt.backup_path and receipt.backup_path.read_bytes() == b"Saturday"

    try:
        writer.write_text("trip.txt", "Monday", expected_snapshot=original)
    except ConcurrentChangeError:
        assert (root / "trip.txt").read_bytes() == b"Sunday"
        print("Stale edit blocked. Sunday survived.")
    else:
        raise AssertionError("The stale edit should have been rejected")
```

Both edits used the Saturday snapshot. The Sunday edit succeeded and saved a backup. The Monday edit encountered the newer file, so the writer stopped. A caller handling this error should read the current file and reconsider the proposed change before retrying.

Continue with [the CLI guide](using/cli.md) or [the core guide](code/core/index.md) for setup, undo, project records, local Git, and extensions.
