# PacketClarity development log

This log records decisions and evidence for the BSc Cyber Security project.
Dates use UK local time. Record observed results separately from planned checks.

## 13 December 2026 — Stage 1, Tasks 1.1 and 1.2

### Repository and development rules

The initial clone contained a tracked `README.md`. The project owner approved
incremental development, explicit task approvals and a single checkpoint
after the environment review. `AGENTS.md` records the workflow, academic
integrity requirements, third-party provenance records and security rules.
`.gitignore` keeps local environments, sensitive data and generated files
out of normal Git additions.

The earlier Git checks used `git check-ignore --no-index` with representative
paths. All 91 expected exclusions and 26 intended trackable paths behaved
as expected. These checks covered the existing virtual environment and
hypothetical examples without creating model, capture or dataset files.
The original README was unchanged at this point.

## 13 December 2026 — Stage 1, Tasks 1.3 to 1.5

### Objective and decisions

Establish a repeatable Windows development environment before investigating
model compatibility. The starting commit was
`d960e8c6e62f71d5f2ecab39f6d9052ae3b8905f` on `main`.

- Reuse the existing `.venv` and record its actual versions. Defer dependency
  selection and packaging until the model requirements are understood.
- Reserve `src/packetclarity/` for the package and `tests/` for automated
  tests. This keeps source files separate from research data. Import and
  installation configuration will be decided when package work starts.
- Use `models/`, `datasets/`, `captures/` and `results/` for local material.
  All six reserved directories have empty, trackable `.gitkeep` files.
- Document setup, checks and a separate recovery policy in the
  [environment guide](environment-setup.md). Keep editor selection local.

### Verification evidence

| Check | Observation |
| --- | --- |
| Interpreter | Base Python and the environment executable both reported CPython 3.12.10 on 64-bit Windows 11. |
| Isolation | The active prefix matched the repository's `.venv` and differed from the base prefix. User site access was disabled. The only site-packages path belonged to `.venv`. |
| Package manager | pip 25.0.1 ran from `.venv`. Only pip appeared in the local package list. `pip check` exited 0 with no broken requirements. |
| Git | Version 2.56.1.windows.2. Both local author fields were populated. `main` and the locally recorded `origin/main` pointed to the starting commit. No remote fetch was performed. |
| Editor | VS Code 1.150.0 was present. The default extension profile had no entry for `ms-python.python`. The active editor selection could not be confirmed. |

### Issues and limitations

The terminal resolved bare `python` to a WindowsApps alias. The launcher
reported no interpreters in the restricted account. Running the launcher
by its full path under the project owner's account found Python 3.12.
Calling the environment executable directly allowed the documented checks
to run without changing PATH, the execution policy or the Python installation.

The guide's existing-environment checks ran on this computer. Fresh
recreation and verification on a second computer are pending. The project
owner still needs to check the VS Code profile and interpreter selection.
The backup destination and a restore test remain open. No model, dataset,
application feature or detection performance has been evaluated.

### Contributions

The project owner defined the research goals, approved the scope and
configured the local Git identity. Codex assisted with the repository
inspection, development rules, Git exclusions, folder structure,
documentation and verification under that approval.

## 13 December 2026 — Stage 1, Tasks 1.6 to 1.8

### Documentation and milestone review

Codex recorded the verified work here and appended the setup link to
`README.md`. The first 502 bytes still matched the original SHA-256 digest
`AE0A7F319393528ED16B439DC945B2129EDE15D889EFA24C2FA132F8F998530C`.
Git reported eight added lines and zero deletions. The hashes of
`AGENTS.md` and `.gitignore` were unchanged.

The repeated Git checks passed for 91 excluded paths and 26 trackable
paths, including ordinary Python source and nested placeholders. Git
reported `.venv/` as ignored. All six real placeholders were empty and
visible to Git. The four local documentation links, including the section
anchor, resolved. Whitespace and basic credential pattern checks found
no issues. These checks cover the reviewed files and example paths only.

The review set consists of the README change and ten untracked files
(two project rules files, two guides and six placeholders). The index was
unchanged. The next step is owner review of the outstanding editor and
recreation checks before a separate decision on the milestone commit.

## 14 December 2026 — Stage 1 scope decision and final review

### Interpreter verification

The project owner confirmed that the VS Code integrated terminal displayed
`(.venv)` and that `sys.executable` resolved to the repository's
`.venv\Scripts\python.exe`. This resolves the terminal check left open on
13 December. The owner supplied the terminal observation. Codex separately
ran the interpreter by path. Editor and debugger settings were outside
that direct check.

### Research scope and rationale

The project owner restricted passive monitoring to connections where the
authorised local computer is an endpoint. Network-wide monitoring,
promiscuous mode and active external scanning are prohibited. This limits
exposure of other users' traffic and limits what the detector can observe.
Results from this version cannot establish network-wide coverage.

The collector must be replaceable and pass only necessary local flow
features to the rest of the application. Exclude transit traffic and
ambiguous records, stop if the boundary cannot be enforced, and retain
no raw packets or payloads. Any future network-wide collector would
require a separately authorised version and renewed review.

The objectives remain AI-assisted detection and attack classification,
independent validation of community feedback, data poisoning protection,
model retraining and comparative evaluation. Check model compatibility
against the permitted fields before selecting a model.

Codex updated the project instructions and README and drafted the
[legal and ethical considerations](legal-and-ethical-considerations.md)
using UK legislation, ICO guidance and UKRI research ethics guidance.
These are requirements for future work. The review did not authorise or
implement traffic collection.

### Final Stage 1 checks

- The base and local interpreters reported Python 3.12.10. The local
  executable used the expected virtual environment, with user and system
  site packages excluded. Only pip 25.0.1 appeared in the local list.
  `pip check` returned 0.
- Both local Git author fields were populated. The configured origin
  matched the repository. Local `main` and the cached `origin/main` still
  pointed to the starting commit. Nothing was staged.
- All 117 Git path examples behaved as expected, with 91 ignored and
  26 trackable. The six placeholders remained empty and trackable.
  The environment guide and ignore file matched their previous hashes.
- The review set now contains one tracked README change and 11 untracked
  files, including the new ethics document. The README scope revision
  supersedes the earlier append-only change.

### Open items

Independent recreation, a backup destination and a restore exercise remain
pending. The university's ethics route, applicable permissions and data
protection assessment need confirmation before the relevant research.
Runtime privacy controls and model suitability remain untested. The next
decision is the project owner's review of the milestone.
