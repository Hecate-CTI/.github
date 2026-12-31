# Hecate

Hecate is an open-source toolkit for threat hunting. Give it a threat report
and a description of your logs. It can draft queries, show which passages
support them and flag gaps for an analyst to investigate.

For example, a report says Word launched PowerShell. With process lineage
you can test for that parent and child. Without the parent field, seeing
PowerShell start cannot answer the same question. Try both cases in the
[offline walkthrough](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/first-hunt/README.md).

## Choose your starting point

| Goal | Repository | What you need |
| --- | --- | --- |
| Read a hunt and its queries | [Public reference library](https://github.com/Hecate-CTI/Hecate-Public/tree/main/reference-manual) | A browser |
| Manage records or build with the Python API | [Core](https://github.com/Hecate-CTI/Hecate-Core) | `hecate-agent` |
| Generate drafts, test and review them | [Runner](https://github.com/Hecate-CTI/Hecate-Runner) | Both repositories in the setup below |
| Operate reviewed hunts | [Runner operations](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/ONBOARDING.md#existing-hunt-execution) | Private workspace, verified data and authorized access |

## Install Core and Runner

Use Git, [uv](https://docs.astral.sh/uv/getting-started/installation/) and
Bash on Linux, macOS or WSL. Python 3.11.5 is the minimum. These commands
use Python 3.13. You need an internet connection to install. The demo needs
no credentials, model server, Docker or security platform.

```bash
mkdir hecate-dev
cd hecate-dev
export HECATE_DEV_ROOT="$PWD"
git clone https://github.com/Hecate-CTI/Hecate-Core.git
git clone https://github.com/Hecate-CTI/Hecate-Runner.git
cd Hecate-Runner
uv sync --locked --no-dev --python 3.13
source .venv/bin/activate
export HECATE_BIN="$VIRTUAL_ENV/bin/hecate-agent"
export HECATE_WORKSPACE="$HECATE_DEV_ROOT/workspace"
mkdir -p "$HECATE_WORKSPACE"
hecate-agent --version
hecate-runner demo
```

The demo uses temporary fixtures and mock clients. Look for a planning
hunt and a research ID. The files disappear when the demo finishes, so
`hecate-agent hunt list` can still be empty.

**Next, [generate a review ZIP offline](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/first-hunt/README.md).**
Stay in `Hecate-Runner`. Extract the evidence, build a query, inspect
its source and repeat with a missing field. See [onboarding](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/ONBOARDING.md)
for returning to a session and troubleshooting.

## How the pieces fit together

- **Core** supplies the CLI, models, query tools and hunt records. The
  [LOCK pattern](https://github.com/Hecate-CTI/Hecate-Core/blob/main/docs/lock-pattern.md)
  organizes the source, observations, checks and lessons for each hunt.
- **Runner** imports Core from its sibling checkout and installs both CLIs
  into `Hecate-Runner/.venv`. It manages review files and optional integrations.
- **Your workspace** holds hunts, research, queries, knowledge and private
  configuration. `HECATE_WORKSPACE` points to it. Keep secrets, logs and
  findings outside public repositories.
- **Public** is optional. Its 21 examples are manually curated or corrected.
  Top-level `hunts/` and `queries/` are intentionally empty. Follow
  [Install and browse](https://github.com/Hecate-CTI/Hecate-Public#install-and-browse)
  to view `reference-manual/` without changing your usual workspace.

## Work with your own report

1. Decide what can leave your machine. For private reports, use
   [local extraction](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/BEHAVIOR-EXTRACTION.md)
   and [telemetry-based composition](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/COMPILE-HUNTS.md).
   Fresh extraction requires a configured local model.
2. For a confirmed public report, the optional [report hunt workflow](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/REPORT-HUNTS.md)
   can send the report and reviewer notes to a cloud model. These calls
   can cost money. A client's field inventory stays local.
3. Compare the queries with the source, check fields and gaps, and test
   expected events and benign alternatives. Record what was tested and what
   remains uncertain. A lab pass alone cannot establish production coverage.

Keep analyst approval, execution, publication and deployment separate.
The operational query backend defaults to Splunk. Use `hecate-runner demo`
for isolated practice. No services are needed for the walkthrough.

## Contribute

Use [Core's development guide](https://github.com/Hecate-CTI/Hecate-Core/blob/main/docs/INSTALL.md)
or [Runner's contributor setup](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/ONBOARDING.md#contribute-and-verify).
Include repository revisions, the command, expected result and redacted
error output in bug reports. Keep customer files, tokens and raw telemetry
out of public issues.

## Optional Services & Daemons

| Command | Purpose |
| --- | --- |
| `hecate-runner sweep daemon` | Schedule active-hunt sweeps |
| `hecate-runner daemon` | Process configured CTI intake and generate planning hunts |
| `hecate-runner maintenance` | Retry publication and run configured drift/notification work |
| `hecate-runner slack-bot` | Slack approvals, staging and triage |
| `hecate-agent monitor` | Inspect workspace activity in a terminal |

<img width="1705" height="1040" alt="Hecate terminal monitor" src="https://github.com/user-attachments/assets/126a5ea2-1fc9-4b76-b86a-4709f1d30801" />

For Linux deployment, use [Runner services](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/SERVICES.md)
and [service isolation](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/SERVICE_ISOLATION.md)
for account, path, credential and recovery requirements. Local `.env` flags do
not control Public's GitHub Actions, which use repository secrets and workflow inputs.

Synthetic replay executes no Atomic commands. Live unattended BAS is limited to
reviewed pinned Linux procedures. Smoke checks, local rule matches, native query
matches and fired-alert proof remain separate outcomes. `bas-check` executes lab
procedures; see [BAS boundaries](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/BAS_AUTOMATION.md)
for read-only readiness checks and execution limits.

## First-run troubleshooting

| Symptom | Check |
| --- | --- |
| Core dependency missing | Put `Hecate-Core` beside `Hecate-Runner` and run the locked sync from Runner |
| Commands missing after reopening a terminal | Reactivate Runner's environment, restore the workspace and run `command -v hecate-agent hecate-runner` |
| Empty list | Check `echo "$HECATE_WORKSPACE"`. Use the reference subdirectory for curated examples |
| No model selected | The demo and offline tutorial work without a model. Configure a provider before fresh extraction |
| Query or integration errors | Check [Runner settings](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/.env.example) and run `hecate-runner doctor` for configuration diagnostics |

## Further reading

- [Core installation](https://github.com/Hecate-CTI/Hecate-Core/blob/main/docs/INSTALL.md)
- [Core CLI reference](https://github.com/Hecate-CTI/Hecate-Core/blob/main/docs/CLI_REFERENCE.md)
- [Runner onboarding](https://github.com/Hecate-CTI/Hecate-Runner/blob/main/docs/ONBOARDING.md)
- [Curated reference material](https://github.com/Hecate-CTI/Hecate-Public)
- [Hunting guidance](https://github.com/Hecate-CTI/Hecate-Public/blob/main/knowledge/hunting-knowledge.md)

Original code and documentation use the MIT license. Imported intelligence,
quotations and catalog content retain their applicable terms; review each
repository's `LICENSE` and `LICENSES.md` before redistribution.
