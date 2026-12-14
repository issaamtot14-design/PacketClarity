# PacketClarity — AI Development Instructions

## 1. Project overview

PacketClarity is a BSc Cyber Security final year project.

The project investigates whether independently validated community
feedback can improve machine learning-based network intrusion detection
while protecting against incorrect feedback and data poisoning.

The current version is limited to the local computer's own network
traffic. Preserve the objectives of AI-assisted intrusion detection
and attack classification, independent community feedback validation,
data poisoning protection, model retraining and comparative evaluation.

This is an academic research and software development project.

Technical understanding, security, reproducibility, maintainability
and experimental evidence take priority over development speed.

## 2. Development workflow

Develop PacketClarity incrementally, one small task at a time.

Before implementing any task:

1. Explain the objective.
2. Explain why the task is necessary.
3. Identify files that will be created or modified.
4. Explain the proposed technical approach.
5. Identify relevant risks and limitations.
6. Obtain explicit approval from the project owner.

Do not begin implementation until approval has been received.

After completing an approved task:

1. Explain what was implemented.
2. Explain the important sections of code.
3. Explain how to run or reproduce the implementation.
4. Report actual testing results.
5. Identify outstanding problems and limitations.
6. Suggest the next individual task.
7. Wait for further approval.

Do not automatically proceed to the next development stage.

Do not implement unrelated features or expand the approved scope.

## 3. Programming language and technologies

Python is the primary programming language.

The proposed desktop graphical interface framework is PySide6.

Other proposed technologies include:

- Scikit-learn for machine learning.
- Scapy for network traffic analysis.
- Pandas and NumPy for data processing.
- SQLite for local data storage.
- Pytest for automated testing.

These technologies remain subject to investigation and approval.

Do not install dependencies without explicit approval.

Explain the purpose, benefits, limitations and compatibility
requirements of every proposed dependency.

Do not introduce additional programming languages, external AI APIs,
web frameworks or hosted services without prior discussion and approval.

The application should support local operation without requiring
a publicly hosted server.

## 4. Code quality and readability

- Prefer straightforward, readable Python.
- Use meaningful variable, function and class names.
- Follow established Python coding conventions.
- Avoid unnecessary abstractions and dependencies.
- Do not overengineer the application.
- Keep functions focused on clearly defined responsibilities.
- Explain the purpose of new files, functions and classes.
- Include useful comments for non-obvious logic.
- Explain important code in beginner-friendly language.
- Preserve technical accuracy when explaining concepts.

The project owner must be able to understand, maintain and explain
the implementation independently.

## 5. Architecture and design decisions

Discuss architectural decisions before implementing them.

For each significant decision, explain:

- The problem being addressed.
- The proposed solution.
- Relevant alternatives.
- Advantages and disadvantages.
- Security implications.
- Effects on maintainability and reproducibility.

Do not make significant architectural changes without explicit
approval from the project owner.

### Replaceable traffic collection

Keep collection separate from feature extraction, detection, feedback
validation, storage and retraining. Pass only approved, minimised local
flow records to downstream components. Keep capture-library details
inside the collector and discuss the record format before implementation.

A future authorised network-wide version would require a separate scope
decision, written permissions, privacy and ethics review, and new tests.
Do not add a wider collection mode or a switch to enable one in this version.

## 6. Security requirements

Consider security throughout development.

Pay particular attention to:

- Untrusted machine learning model files.
- Malformed or malicious network capture files.
- Input validation.
- Sensitive network traffic and personal information.
- Database security.
- Evidence integrity.
- Data poisoning.
- Model integrity.
- Dependency vulnerabilities.
- Safe file handling.
- Least privilege.

Only perform network monitoring and security testing within
authorised environments.

Do not expose credentials, sensitive network captures or private
information through source code, logs or version control.

### Local monitoring and privacy

- Allow passive monitoring only on an authorised local computer acting
  as an endpoint. Exclude forwarded, mirrored and unrelated traffic.
  Reject ambiguous records. If the local boundary cannot be enforced,
  stop collection. Apply the same boundary to imported captures.
- Prohibit network-wide monitoring, promiscuous mode and active external
  scanning, including during feedback validation and testing.
- Require explicit local start and stop controls. Justify each feature,
  limit collection time, prefer in-memory aggregates and discard unused
  data. Do not retain raw packets, payloads, credentials or browsing content.
- Minimise identifiers and retention. Keep evidence local and restrict
  access. Never send traffic or raw evidence with community feedback.
- Test these constraints using synthetic cases before any live trial.
  Follow the [legal and ethical considerations](docs/legal-and-ethical-considerations.md)
  and obtain applicable permissions and ethics clearance first.

### Machine learning model safety

Treat third-party machine learning models as untrusted until
appropriately investigated.

Pickle-based files can execute arbitrary code during deserialisation.

Do not load untrusted pickle files or other unsafe serialised
models without:

1. Discussing the security risks.
2. Obtaining explicit approval.
3. Establishing an appropriate isolated testing environment.

Investigate model provenance, licensing, compatibility and
preprocessing requirements before integration.

## 7. Testing and reproducibility

Test each implemented component before progressing to the next.

- Report actual test results.
- Explain testing methods and expected behaviour.
- Document failures and unexpected behaviour.
- Identify components that remain untested.
- Record relevant dependency versions.
- Preserve reproducible experimental conditions.
- Protect evaluation datasets from training data contamination.

Maintain a record of third-party model and dataset sources, versions,
licences and SHA-256 hashes where applicable.

Never claim that an untested feature works.

Never conceal errors, failed experiments or technical limitations.

## 8. Academic integrity and experimental results

Never fabricate:

- Accuracy scores.
- Experimental findings.
- Performance measurements.
- Security findings.
- Test results.
- References or citations.

Clearly distinguish between:

- Results reported by third parties.
- Independently reproduced results.
- Proposed functionality.
- Implemented functionality.
- Tested functionality.

An improvement in machine learning performance is a research
objective and is not guaranteed.

Report negative and inconclusive results honestly.

Preserve reviewed and sanitised experimental results for academic
assessment.

Clearly distinguish the project owner's work from third-party
libraries, pretrained models and AI-assisted contributions.

## 9. File management and version control

### Permanent Git security rules

- Work only within the PacketClarity project directory. Do not access
  other repositories.
- The project owner performs all remote Git operations manually.
  Never run `git push`, `git pull`, `git fetch` or any other remote Git
  operation, directly or through another tool.
- Do not access, inspect, modify or request GitHub authentication
  credentials.
- Do not change Git remotes or authentication settings.
- Obtain the project owner's explicit approval for both staging and
  committing. Approval applies only to the specified local changes.
- Before every approved commit, review all staged files for sensitive
  information and unintended changes.

### File and repository care

- Preserve existing files and user changes.
- Do not delete or overwrite existing work without approval.
- Do not modify unrelated files.
- Do not create, delete or switch Git branches without approval.
- Do not perform destructive Git operations without approval.
- Do not upload datasets, models or sensitive information
  to external services without approval.
- Respect the repository's .gitignore rules.
- Establish a separate backup strategy for important files excluded
  from Git version control.

Explain proposed Git operations before performing them.

## 10. Documentation

Maintain appropriate documentation throughout development covering:

- Development progress.
- Architectural decisions and their justification.
- Dependencies and their purpose.
- Security considerations.
- Testing methodology.
- Experimental procedures.
- Experimental results.
- Technical limitations.
- Problems encountered and their resolutions.
- References and third-party attribution.
- AI-assisted development contributions.

Documentation must accurately reflect the current implementation
and available experimental evidence.

Do not describe proposed features as completed features.

## 11. Approval and clarification

When requirements are unclear, ask the project owner for
clarification before proceeding.

Do not assume approval for future tasks based on approval
of a previous task.

Always respect the agreed development scope and workflow.
