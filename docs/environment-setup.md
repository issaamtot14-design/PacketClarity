# PacketClarity development environment

This guide covers the initial Windows setup for the BSc Cyber Security project.
Use PowerShell from the `PacketClarity` repository root. If you already have
`.venv`, skip to [Verify the environment](#verify-the-environment).

## Reference environment

| Component | Observed on 13 December 2026 |
| --- | --- |
| Platform | Windows 11, 64-bit |
| Python | CPython 3.12.10, 64-bit |
| Package manager | pip 25.0.1 inside `.venv` |
| Git | 2.56.1.windows.2 |
| Editor | VS Code 1.150.0 |

These versions describe the development computer. Minimum versions and
compatibility with third-party models remain open questions. Stage 1 uses
no application dependencies. There is no package installation step or test
suite yet.

## Prepare a fresh checkout

Use a computer with Git and Python already available. For an exact comparison,
use the recorded Python version. Once the milestone is published, a new
developer can run the following from a parent directory.

```powershell
git clone https://github.com/issaamtot14-design/PacketClarity.git
Set-Location -LiteralPath .\PacketClarity
git rev-parse HEAD
```

Record the commit ID with any reproducibility results. A later clone may
contain newer work. Select the reviewed milestone revision before comparing
environments.

### Locate the base interpreter

```powershell
Get-Command python, py -All -ErrorAction SilentlyContinue
```

If available, `py -0p` lists interpreters registered with the Windows launcher.
A WindowsApps alias alone does not confirm which Python will run. The following
example uses the per-user installation path on the development computer.
If yours differs, set `$basePython` to the full path of your Python executable.

```powershell
$basePython = Join-Path $env:LOCALAPPDATA 'Programs\Python\Python312\python.exe'
& $basePython --version
```

Check the version before continuing. If it differs from 3.12.10, record the
difference and agree on the intended baseline before comparing results.

### Create the environment once

Run this only in a fresh checkout without an existing environment.

```powershell
if (-not (Test-Path -LiteralPath .\.venv)) {
    & $basePython -m venv .venv
}
```

Python's [venv module](https://docs.python.org/3.12/library/venv.html)
creates a local environment with its own package directory. Recreate it on
each computer because installed scripts can contain absolute paths. The
bundled pip version can vary. Record any difference before changing packages.

## Verify the environment

These commands work without terminal activation. They use the repository's
interpreter explicitly. The `-B` option avoids writing Python bytecode.

```powershell
$python = '.\.venv\Scripts\python.exe'
& $python -B --version
& $python -B -c "import sys; print(sys.executable); print(sys.prefix != sys.base_prefix)"
& $python -B -c "import site; print(site.ENABLE_USER_SITE); print(site.getsitepackages())"
Get-Content -LiteralPath .\.venv\pyvenv.cfg
& $python -B -m pip --disable-pip-version-check --version
& $python -B -m pip --disable-pip-version-check list --local --no-index
& $python -B -m pip --disable-pip-version-check check
```

- The executable should end in `PacketClarity\.venv\Scripts\python.exe`.
  A prefix comparison of `True` confirms that Python is running in a virtual environment.
- User site access should be `False`. The listed package directories should
  belong to this environment, with `include-system-site-packages = false`
  in `pyvenv.cfg`.
- The pip location should be under `.venv\Lib\site-packages`. The initial
  package list contained only pip. A successful [pip check](https://pip.pypa.io/en/stable/cli/pip_check/)
  exits with code 0. It checks installed dependency relationships only.

Optional activation in the current terminal uses `.\.venv\Scripts\Activate.ps1`.
If PowerShell blocks activation, continue using the explicit interpreter
above. No execution policy change is needed. If pip points elsewhere, check
the interpreter path before installing anything.

## Select Python in VS Code

1. Open the folder containing `README.md` and `.venv` using **File > Open Folder**.
2. In Extensions (`Ctrl+Shift+X`), check for **Python** by Microsoft
   (`ms-python.python`) in the active profile. If missing, install it only
   with approval. Enable it for this workspace if disabled.
3. Press `Ctrl+Shift+P` and run **Python: Select Interpreter**. Choose the
   workspace's `.venv`. If it is missing from the list, enter the full path
   to `.venv\Scripts\python.exe` under this repository.
4. Check the selected interpreter in VS Code. Open a new integrated terminal
   and run `python -c "import sys; print(sys.executable)"` if Python is active.
   Compare the path with the explicit interpreter above. If they differ,
   check terminal activation separately from the editor selection.

See Microsoft's [Python extension guide](https://code.visualstudio.com/docs/languages/python)
and [interpreter selection instructions](https://code.visualstudio.com/docs/python/environments).
Keep local editor preferences out of Git.

## Check Git before review

```powershell
git status --short --branch --ignored
git check-ignore -v -- .venv/ .venv/pyvenv.cfg
git config --local --get user.name
git config --local --get user.email
```

Check author details privately. A fresh clone needs its own local Git
identity if the project uses repository-specific settings. Do not copy
personal values into the log. Expect `!! .venv/` once the environment exists.
Review the exact staged paths and `git diff --cached` before any approved
commit. Staging, committing and pushing require approval.

## Project layout

| Location | Purpose |
| --- | --- |
| `src/packetclarity/` | Future Python package, separate from research material |
| `tests/` | Future automated tests |
| `docs/` | Setup guide, [development log](development-log.md) and reviewed evidence |
| `models/` | Local model binaries and preprocessing objects |
| `datasets/` | Local training and evaluation data, including CSV and JSON |
| `captures/` | Authorised network captures |
| `results/` | Raw experimental outputs awaiting review |

Each empty project directory has a zero-byte `.gitkeep` placeholder. Git
ignores the working contents of the last four directories. CSV and JSON
files elsewhere may be trackable. Inspect filenames and contents before
sharing. A virtual environment provides dependency isolation only. Untrusted
pickle files still require explicit approval and separate security isolation.

## Initial backup policy

The project owner is responsible for recovery. Git exclusions do not make
backup copies. The following policy applies when material is introduced.

| Material | Recovery plan |
| --- | --- |
| Code, documentation and safe placeholders | Keep reviewed versions in Git and verify the remote copy after an approved push. |
| Virtual environment | Recreate using this guide and the dependency records for the chosen revision. |
| Third-party models and datasets | Record source, revision, licence and SHA-256 where applicable. Verify retrieved copies against the recorded hashes. Retain a permitted backup if retrieval is uncertain. |
| Irreplaceable local data, evidence, databases and raw results | Before collection, agree on an encrypted, access-controlled destination separate from the working computer. Check permissions and retention terms before copying. |
| Assessment evidence | Preserve reviewed, sanitised results and their methodology in tracked documentation. Keep sensitive originals restricted. |

Back up approved irreplaceable material after each collection or experiment
and before changing the originals. For live databases use a consistent
snapshot. Record dates and verify the backup by restoring to a separate
approved location and comparing hashes where appropriate. Respect any
required deletion dates. The backup destination and restore test are pending.

## Verification limits

The current checks cover one Windows installation. A clean recreation on
another computer, VS Code interpreter selection and model compatibility
remain unverified. Record subsequent checks in the development log.
