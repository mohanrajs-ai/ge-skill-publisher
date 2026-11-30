# External Skill to Gemini Enterprise Publisher (`external_skill_publisher/`)

A stateless, CLI-based utility under `/Users/mohanrajs/aops/external_skill_publisher` that takes any skill file (`SKILL.md`, Claude skill directory, or `.zip` archive) and a **Gemini Enterprise (GE) Engine ID**, pushes the skill package directly to the **GCP Agent Platform Skill Registry (`agentregistry.googleapis.com/v1alpha`)**, shares and enables it on the target **Gemini Enterprise Engine (`discoveryengine.googleapis.com/v1alpha`)**, and returns the **Registry URL** and **Shared Engine Skill**.

- **Zero Database Tracking**: Does not write to any local SQLite or PostgreSQL database.
- **Zero Local Catalog Mutation**: Packages the skill purely in memory and streams it directly to Google Cloud APIs.
- **No Governance Pipeline Lock-In**: Runs directly from the command line without intermediate approval gates.

---

## Architecture & Execution Flow

```mermaid
flowchart LR
    IN["CLI Inputs<br/>• --skill-file (SKILL.md)<br/>• --engine-id (GE Engine ID)"] --> PKG["Step 1: In-Memory Packaging<br/>(importer.py)<br/>• Parse YAML Frontmatter<br/>• Map 1P Manta Connectors<br/>• Parameterize {{engine_id}}<br/>• Build Base64 ZIP Archive"]
    PKG --> REG["Step 2: Push to Skill Registry<br/>(registry_publisher.py)<br/>• POST agentregistry.googleapis.com/v1alpha<br/>• Bind roles/agentregistry.viewer<br/>• Output: Registry URL & URN"]
    REG --> GE["Step 3: Share to GE Engine<br/>(ge_sharer.py)<br/>• POST/PATCH discoveryengine.googleapis.com/v1alpha<br/>• :publish, :enableAgent, ALL_USERS<br/>• Bind roles/discoveryengine.agentUser<br/>• Output: Shared Engine Skill & URL"]
```

---

## Step-by-Step Usage Guide

### Step 1: Authenticate with Google Cloud
Ensure your local Application Default Credentials (ADC) are authenticated and have access to the target GCP project (default: `cymbal-app-514110`):

```bash
gcloud auth application-default login
gcloud config set project cymbal-app-514110
```

---

### Step 2: Prepare or Locate Your Skill File
You can pass **any** of the following as `--skill-file` (`-f`):
1. **A standalone `SKILL.md` file** (from Claude Code `~/.claude/skills/<skill-name>/SKILL.md`, Cursor, Antigravity, or a local Markdown file).
2. **A skill folder** containing `SKILL.md` plus optional helper subfiles (`scripts/*.py`, `references/*.md`).
3. **A `.zip` archive** containing `SKILL.md`.

#### Example `SKILL.md` Structure
```markdown
---
name: claude-cloud-finops-anomaly-investigator
description: Investigates cloud FinOps cost anomalies and correlates billing spikes with Jira and ServiceNow.
allowed-tools: ServiceNow, Jira, Confluence, Outlook, Teams, SharePoint
version: 1.0.0
---

# Cloud FinOps Cost Anomaly Investigator

## Overview
Investigates unexpected cloud spend spikes and correlates them with recent engineering change tickets...

## Workflow Steps
### Step 1: Correlate Cost Spikes with ServiceNow Change Requests
...
```

> **Tip**: To view the ready-to-use sample Claude skill files included in this repository, run:
> ```bash
> cd /Users/mohanrajs/aops/external_skill_publisher
> ./publish_skill --list-samples
> ```

---

### Step 3: Identify Your Target Gemini Enterprise Engine ID(s)
Choose one or more Gemini Enterprise Engine IDs (`--engine-id` / `-e`) where the skill should be shared and enabled, for example:
- `cymbal-dev-sandbox-app` *(Cymbal AI Skill Dev Sandbox)*
- `cymbal-finance-app` *(Cymbal Finance & Accounting Assistant)*
- `cymbal-hr-app` *(Cymbal People & HR Assistant)*
- `cymbal-service-desk-app` *(Cymbal Service Desk Assistant)*

---

### Step 4: Run `./publish_skill` to Push to Skill Registry & Share to GE

Navigate to `/Users/mohanrajs/aops/external_skill_publisher` and run `./publish_skill`:

#### Option A: Share a Skill File to a Single GE Engine
```bash
cd /Users/mohanrajs/aops/external_skill_publisher

./publish_skill \
  --skill-file ./sample_external_skills/claude-cloud-finops-anomaly-investigator/SKILL.md \
  --engine-id cymbal-dev-sandbox-app
```

#### Expected CLI Output
```text
========================================================================================
SKILL REGISTRY & GEMINI ENTERPRISE SHARE RESULT
========================================================================================
Skill ID                  : claude-cloud-finops-anomaly-investigator
Input Skill File          : /Users/mohanrajs/aops/external_skill_publisher/sample_external_skills/claude-cloud-finops-anomaly-investigator/SKILL.md
----------------------------------------------------------------------------------------
Registry URL              : https://agentregistry.googleapis.com/v1alpha/projects/cymbal-app-514110/locations/global/skills/private-claude-cloud-finops-anomaly-investigator
Registry URN              : urn:skill:projects-457338748091:locations:global:private-claude-cloud-finops-anomaly-investigator
Registry Resource         : projects/cymbal-app-514110/locations/global/skills/private-claude-cloud-finops-anomaly-investigator
----------------------------------------------------------------------------------------
Shared Engine [1]         : cymbal-dev-sandbox-app (LIVE_GCP_API)
Shared Engine Skill       : projects/457338748091/locations/global/collections/default_collection/engines/cymbal-dev-sandbox-app/assistants/default_assistant/agents/11584131941333453577
Shared Engine Skill URL   : https://discoveryengine.googleapis.com/v1alpha/projects/457338748091/locations/global/collections/default_collection/engines/cymbal-dev-sandbox-app/assistants/default_assistant/agents/11584131941333453577
Sharing Scope & IAM Role  : ALL_USERS (roles/discoveryengine.agentUser)
========================================================================================
```

#### Option B: Share a Skill File Across Multiple GE Engines Simultaneously
```bash
./publish_skill \
  -f ./sample_external_skills/claude-secops-cve-remediation-advisor/SKILL.md \
  -e cymbal-dev-sandbox-app cymbal-finance-app
```

#### Option C: Specify Custom Project, Location, or IAM Principals
```bash
./publish_skill \
  -f ~/.claude/skills/my-custom-skill/SKILL.md \
  -e cymbal-dev-sandbox-app \
  --project-id cymbal-app-514110 \
  --location global \
  --principals domain:mohanrajs.altostrat.com group:ge-skill-developers@mohanrajs.demo.altostrat.com
```

#### Option D: Machine-Readable JSON Output (`--json`)
```bash
./publish_skill \
  -f ./sample_external_skills/claude-cloud-finops-anomaly-investigator/SKILL.md \
  -e cymbal-dev-sandbox-app \
  --json
```

#### Option E: Offline Dry-Run Mode (`--dry-run`)
Validates skill packaging and prints the target **Registry URL** and **Shared Engine Skill URL** without making live HTTP calls:
```bash
./publish_skill \
  -f ./sample_external_skills/claude-cloud-finops-anomaly-investigator/SKILL.md \
  -e cymbal-dev-sandbox-app \
  --dry-run
```

---

### Step 5: Verify the Published Skill via `curl` (Optional)

You can directly query the **Registry URL** and **Shared Engine Skill URL** printed by the CLI using your `gcloud` access token:

```bash
# 1. Verify the skill in GCP Agent Platform Skill Registry
curl -s -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "x-goog-user-project: cymbal-app-514110" \
  "https://agentregistry.googleapis.com/v1alpha/projects/cymbal-app-514110/locations/global/skills/private-claude-cloud-finops-anomaly-investigator" | jq .

# 2. Verify the shared skill agent in Gemini Enterprise (Discovery Engine)
curl -s -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "x-goog-user-project: cymbal-app-514110" \
  "https://discoveryengine.googleapis.com/v1alpha/projects/457338748091/locations/global/collections/default_collection/engines/cymbal-dev-sandbox-app/assistants/default_assistant/agents/11584131941333453577" | jq .
```

---

## CLI Options Reference

| Flag / Option | Short | Default | Description |
| :--- | :--- | :--- | :--- |
| `--skill-file <PATH>` | `-f`, `-s` | *(Required)* | Path to the input `SKILL.md` file, Claude skill directory, or `.zip` archive (can also be passed as the first positional argument). |
| `--engine-id <ID ...>` | `-e`, `-t` | `cymbal-dev-sandbox-app` | One or more Gemini Enterprise Engine IDs to share and enable the skill in. |
| `--project-id <PROJECT>` | — | `cymbal-app-514110` | Target Google Cloud Project ID. |
| `--location <LOC>` | — | `global` | GCP location for Skill Registry and Discovery Engine. |
| `--principals <P ...>` | — | `domain:mohanrajs.altostrat.com ...` | Cloud Identity users, groups, or domains granted `roles/discoveryengine.agentUser` and `roles/agentregistry.viewer`. |
| `--dry-run` | — | `False` | Compute and display the Registry URL and Shared Engine Skill resource without making live GCP API calls. |
| `--json` | — | `False` | Print the full output receipt as formatted JSON. |
| `--list-samples` | — | `False` | List bundled sample Claude `SKILL.md` files. |

---

## Running Unit Tests

```bash
cd /Users/mohanrajs/aops/external_skill_publisher
PYTHONPATH=. /Users/mohanrajs/aops/aihub/.venv/bin/pytest tests/ -v
```
# ge-skill-publisher
