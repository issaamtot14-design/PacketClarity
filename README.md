# PacketClarity

PacketClarity is a BSc Cyber Security project investigating whether
independently validated community feedback can improve AI-assisted
intrusion detection on the local computer while limiting data poisoning.

## Project Status

Stage 1 covers project organisation and the development environment.
Traffic collection, detection and retraining are planned research work.

## Objectives

- Machine learning-based intrusion detection and attack classification.
- Passive analysis of the local computer's own network traffic.
- Independent community feedback validation.
- Data poisoning prevention.
- Model retraining and performance evaluation.

## Monitoring scope and privacy

Only traffic sent or received by the authorised computer as an endpoint
is in scope. Forwarded or mirrored traffic and traffic between other
devices are excluded. Network-wide monitoring, promiscuous mode and
active external scanning are prohibited.

The design calls for short, user-controlled sessions and only the flow
features needed for the approved experiment. Processing stays local.
Raw packets, message contents and credentials must not be retained or
submitted with feedback.

The collector will be replaceable so that a future, separately authorised
version could support wider monitoring without changing the detection
logic. This version has no network-wide mode.

See [legal and ethical considerations](docs/legal-and-ethical-considerations.md)
for testing boundaries, privacy safeguards and research approvals.

## Technology

Python is the primary language. Proposed technologies include
scikit-learn, PySide6, Scapy and SQLite.

## Development setup

Instructions for recreating and verifying the development
environment are available in the
[environment setup guide](docs/environment-setup.md).

The [development log](docs/development-log.md) records decisions,
verification results and outstanding limitations.
