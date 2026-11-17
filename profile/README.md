# Hecate Hunt

Run existing hunts against your telemetry or turn threat intelligence into proposed
hunt and detection content. Core supplies the engine, Runner coordinates workflows,
and Public supplies a shared catalog. Models propose content; evidence checks,
query guardrails and analyst review govern its use.

[Quickstart](#-5-minute-developer-quickstart) ·
[Commands](#-developer-cheat-sheet) ·
[Workspace model](#architecture-and-workspace-model) ·
[Workflows](#-choose-your-path) ·
[Services](#optional-services--daemons) ·
[Troubleshooting](#-first-run-troubleshooting--diagnostics)

## ⚡ 5-Minute Developer Quickstart

Use Python 3.11.5+, Git, uv and Bash on Linux/macOS or WSL. First-time downloads
may take longer than five minutes. The demo and catalog browsing need no API keys,
model subscription or live SIEM credentials.

```bash
mkdir hecate-dev
cd hecate-dev
git clone https://github.com/Hecate-Org/Hecate-Core.git
git clone https://github.com/Hecate-Org/Hecate-Runner.git
git clone https://github.com/Hecate-Org/Hecate-Public.git
uv venv .venv
source .venv/bin/activate
uv pip install -e './Hecate-Core[all,dev]' -e './Hecate-Runner[dev]'
export HECATE_WORKSPACE="$PWD/Hecate-Public"
export HECATE_BIN="$PWD/.venv/bin/hecate-agent"
cd Hecate-Public
hecate-runner demo
hecate-agent hunt list
```

The demo uses a temporary fixture workspace and mock clients. It adds no hunt to
Public and does not establish live detection coverage. In a new shell, reactivate
the same venv and export the same absolute paths. [Runner onboarding](https://github.com/Hecate-Org/Hecate-Runner/blob/main/docs/ONBOARDING.md)
includes a reusable shell helper and alternative setup details.

## 📋 Developer Cheat Sheet

Replace example hunt and sweep IDs with those from your workspace.

| Task | Command |
| --- | --- |
| Check configured dependencies | `hecate-runner doctor` |
| Browse hunts | `hecate-agent hunt list` |
| Read a hunt | `hecate-agent context --hunt H-0033 --format json` |
| Export detection content | `hecate-agent hunt promote --hunt H-0033 --output sigma` |
| Stage a bounded sweep | `hecate-runner sweep stage --hunt-id H-0033 --days 1` |
| Review queued sweeps | `hecate-runner sweep pending` |
| Approve and execute | `hecate-runner sweep approve <SWEEP-ID>` |
| Refresh ATT&CK data | `hecate-agent attack update` |
| Open the monitor | `hecate-agent monitor` |

Native Sigma conversion uses Core's `transpile_sigma_rule` API. Exporting content
or passing syntax validation does not deploy or execute a detection.

## Architecture and Workspace Model

| Component | Responsibility |
| --- | --- |
| [Core](https://github.com/Hecate-Org/Hecate-Core) | Agents, research, Sigma/query tooling, CLI and monitor |
| [Runner](https://github.com/Hecate-Org/Hecate-Runner) | Intake, scheduling, approvals, integrations, publishing and services |
| [Public](https://github.com/Hecate-Org/Hecate-Public) | Shareable hunts, queries, research and starter knowledge |
| Private enterprise workspace | Verified environment profile, credentials, findings and execution state |
| [.github](https://github.com/Hecate-Org/.github) | Organization documentation; optional to clone |

`HECATE_WORKSPACE` selects content and output locations, independently of where
Core and Runner are installed. Both use its `knowledge/environment.md` and
`knowledge/hunting-knowledge.md`. Complete the starter profile with verified
sources, fields, coverage and retention before live use.

Credentials come from your process environment, ignored workspace `.env`, or
secret store. Both applications can use the same workspace configuration;
existing environment values win and a cwd `.env` is a developer override.
Keep logs, `.hecate/`, private telemetry and findings out of public commits.
Seed a private enterprise workspace with reviewed catalog content; applications
do not automatically merge it with Public.

## 🎯 Choose Your Path

### Path A: Code Contributor (Hacking on Core or Runner)

With the shared venv active, run `python -m pytest tests/ -q` and `ruff check .`
from each source repository. Default tests isolate operator configuration and
block unmocked network calls; external checks require explicit `-m network`
selection and test configuration. Model quality runs remain separate from regular CI.

Editable source changes apply to new processes. Restart long-running applications
and reopen monitors after reviewed updates; installed service runtimes have a
separate update procedure.

### Path B: Threat Hunter (Running Sweeps Against Your SIEM)

In your private workspace, copy `.env.example` only if `.env` does not exist.
Keep `HECATE_RUNNER_QUERY_PROVIDER=mock` for practice. For live queries, select
`splunk`, `sentinel`, `elastic` or `crowdstrike` and configure its endpoint and token.
Keep `HECATE_AUTO_HUNT_APPROVAL_REQUIRED=true`.

```bash
hecate-agent context --hunt H-0033 --format json
hecate-agent hunt update H-0033 --status active
hecate-runner sweep stage --hunt-id H-0033 --days 1
hecate-runner sweep pending
hecate-runner sweep approve "<SWEEP-ID>"
```

Approval executes through the count-first gate and configured fetch limits.
Continuous scheduling uses `HECATE_AUTO_HUNT_EXECUTION_ENABLED=true` and
`hecate-runner sweep daemon`. It does not require CTI polling or new hunts;
optional analysis, pivots and tuning may use models.

### Path C: Detection Engineer (CTI-to-Hunt Generation)

Configure `HECATE_LLM_PROVIDER`, `HECATE_LLM_MODEL`, the endpoint and any provider
credentials. Search and feed integrations have separate settings. Then:

```bash
hecate-agent attack update
hecate-runner draft --file /path/to/source-backed-intelligence.txt --dry-run
hecate-runner draft --file /path/to/source-backed-intelligence.txt
```

Review planning hunts in `hunts/` and candidate rules in `queries/`. For queued
or continuous intake, follow [Runner operating recipes](https://github.com/Hecate-Org/Hecate-Runner/blob/main/docs/HOW_TO.md).
Generation, publication, query deployment and live execution are separate opt-ins.

## Optional Services & Daemons

| Command | Purpose |
| --- | --- |
| `hecate-runner sweep daemon` | Schedule active-hunt sweeps |
| `hecate-runner daemon` | Process configured CTI intake and generate planning hunts |
| `hecate-runner maintenance` | Retry publication and run configured drift/notification work |
| `hecate-runner slack-bot` | Slack approvals, staging and triage |
| `hecate-agent monitor` | Inspect workspace activity in a terminal |

<img width="1705" height="1040" alt="Hecate terminal monitor" src="https://github.com/user-attachments/assets/126a5ea2-1fc9-4b76-b86a-4709f1d30801" />

For Linux deployment, use [Runner services](https://github.com/Hecate-Org/Hecate-Runner/blob/main/docs/SERVICES.md)
and [service isolation](https://github.com/Hecate-Org/Hecate-Runner/blob/main/docs/SERVICE_ISOLATION.md)
for account, path, credential and recovery requirements. Local `.env` flags do
not control Public's GitHub Actions, which use repository secrets and workflow inputs.

Synthetic replay executes no Atomic commands. Live unattended BAS is limited to
reviewed pinned Linux procedures. Smoke checks, local rule matches, native query
matches and fired-alert proof remain separate outcomes. `bas-check` executes lab
procedures; see [BAS boundaries](https://github.com/Hecate-Org/Hecate-Runner/blob/main/docs/BAS_AUTOMATION.md)
for read-only readiness checks and execution limits.

## 🩺 First-Run Troubleshooting & Diagnostics

Run `hecate-runner doctor` to inspect configuration. It is not a live execution test.

| Symptom | Action |
| --- | --- |
| Command or module missing | Activate the shared venv and verify both packages are installed there |
| Empty hunt list | Export the intended absolute `HECATE_WORKSPACE` |
| Missing ATT&CK cache | Run `hecate-agent attack update` |
| No model selected | Check provider, model, endpoint and required credentials |
| No active hunt to stage | Review the hunt, then use `hunt update H-XXXX --status active` |
| Unwanted maintenance drift audits | Set `HECATE_RUNNER_SIEM_DRIFT_AUDIT_INTERVAL_SEC=0` |

Include the command, Python version, repository commits and error text in reports;
remove credentials and private telemetry.

## 📚 Further Reading & References

- [Core installation](https://github.com/Hecate-Org/Hecate-Core/blob/main/docs/INSTALL.md)
- [Core CLI reference](https://github.com/Hecate-Org/Hecate-Core/blob/main/docs/CLI_REFERENCE.md)
- [Runner onboarding](https://github.com/Hecate-Org/Hecate-Runner/blob/main/docs/ONBOARDING.md)
- [Hunt catalog](https://github.com/Hecate-Org/Hecate-Public)
- [Hunting guidance](https://github.com/Hecate-Org/Hecate-Public/blob/main/knowledge/hunting-knowledge.md)

Original code and documentation use the MIT license. Imported intelligence,
quotations and catalog content retain their applicable terms; review each
repository's `LICENSE` and `LICENSES.md` before redistribution.
