---
name: chaos-impact
description: "Synthesize an Azure Monitor impact report for a Chaos Studio v2 ScenarioRun: pulls the run, walks targeted resources, queries metrics/logs/activity-log/alerts over the run window ± buffer, and renders a Markdown + JSON impact card."
---

# ChaosImpact — Post-Run Azure Monitor Synthesis

## Azure SRE Agent Runtime Mode (Managed Identity Auth)

When running inside **Azure SRE Agent** (where the built-in Azure CLI tool runs with the SRE Agent's managed identity, while the local shell terminal is NOT signed in to `az login` and does NOT have the `az chaos` extension):

- **Do NOT run `az login`, `az chaos`, or the local PowerShell scripts (`scripts/Invoke-*.ps1`) in the terminal.**
- **Do NOT require `startchaos-state.json` or block because a custom scenario has `recommendationStatus: NotEvaluated` or an existing configuration name (such as `rehearsal`).**
- **Use the SRE Agent's built-in Azure CLI (`az rest` / `az resource` / `az monitor`) directly** with API version `2026-05-01-preview` — it automatically authenticates using the SRE Agent's managed identity.

### Direct ARM REST endpoints for `Microsoft.Chaos` (`api-version=2026-05-01-preview`)

- **Get workspace:**
  `GET https://management.azure.com/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Chaos/workspaces/{ws}?api-version=2026-05-01-preview`
- **List scenarios:**
  `GET .../workspaces/{ws}/scenarios?api-version=2026-05-01-preview`
- **List configurations for a scenario:**
  `GET .../workspaces/{ws}/scenarios/{scenario}/configurations?api-version=2026-05-01-preview`
- **Validate an existing configuration (LRO):**
  `POST .../workspaces/{ws}/scenarios/{scenario}/configurations/{config}/validate?api-version=2026-05-01-preview`
- **Execute a scenario configuration (returns `scenarioRunId`):**
  `POST .../workspaces/{ws}/scenarios/{scenario}/configurations/{config}/execute?api-version=2026-05-01-preview`
- **Poll a scenario run (every ~30s until `Succeeded`, `Failed`, or `Canceled`):**
  `GET .../workspaces/{ws}/scenarios/{scenario}/runs/{runId}?api-version=2026-05-01-preview`
- **List runs for a scenario (fallback to resolve `runId`):**
  `GET .../workspaces/{ws}/scenarios/{scenario}/runs?api-version=2026-05-01-preview`
- **Cancel an in-flight run:**
  `POST .../workspaces/{ws}/scenarios/{scenario}/runs/{runId}/cancel?api-version=2026-05-01-preview`

### Execution flow in Azure SRE Agent

1. Accept workspace, resource group, scenario name, and configuration name directly from the user prompt (if configuration name is omitted and the scenario has one configuration, use it — e.g. `rehearsal`; if multiple exist, ask the user which one).
2. Validate the configuration via `az rest --method post --url ".../validate?api-version=2026-05-01-preview"` (or skip if the user explicitly asks to skip validation).
3. Ask the user for explicit confirmation once before calling `/execute` (summarize target, fault, duration, and any scenario caveats).
4. Start the run via `az rest --method post --url ".../execute?api-version=2026-05-01-preview"`.
5. Poll `GET .../runs/{runId}?api-version=2026-05-01-preview` until terminal state (`Succeeded`, `Failed`, `Canceled`), reporting per-action progress and final summary.
6. Record `runStart` / `runEnd` timestamps so `/chaos-impact` can query Log Analytics (`ContainerLogV2`) and Azure Monitor metrics immediately after.

> ⛔ **ABSOLUTE RULE**: Do NOT improvise, skip, or substitute any step. On ANY error, STOP and wait for the user.

## When to use this skill (vs. the MCP server)

This skill is the **human-interactive** path: it resolves run context from the
shared `startchaos-state.json`, prompts for missing inputs via exit codes, and
renders a Markdown card plus a JSON sidecar. Use it when there is a user in the
loop — typically right after `/start-chaos` (or as a post-step of it).

If you are an **autonomous agent** with no user to prompt, call the three
Monitor tools on the `chaos-studio` MCP server directly (`monitor_query_metrics`,
`monitor_query_logs`, `monitor_search_activity_log`) and assemble your own
report. The PowerShell skill and the MCP tools are two independent surfaces
over the same Azure endpoints — neither calls the other.

Both surfaces target `Microsoft.Chaos` `2026-05-01-preview` plus the pinned
Azure Monitor API versions in `scripts/Constants.ps1`, and use the local
`az login` session for auth.

## How It Works

All synthesis logic lives in `scripts/Invoke-ChaosImpact.ps1`. The script
resolves the ScenarioRun, discovers Log Analytics workspaces via diagnostic
settings, runs the Monitor query fan-out, classifies signals, and writes both
artifacts.

The AI orchestrator's **only** job is:

1. Set `$env:STARTCHAOS_STATE_PATH` to `${SESSION_DIR}/startchaos-state.json`
   (the skill **reads** but does not **write** this file).
2. Run the script with `-ScenarioRunId <id>` (positional accepted).
3. Handle exit codes that require user input (see below).
4. Re-run the script with the user's answers as parameters.

## Running the Script

```powershell
$env:STARTCHAOS_STATE_PATH = "<session-dir>/startchaos-state.json"
& "<skill-dir>/scripts/Invoke-ChaosImpact.ps1" -ScenarioRunId <runId> @extraArgs
```

When invoked standalone (no prior `start-chaos` state file), the orchestrator
must supply `-SubscriptionId`, `-ResourceGroup`, `-WorkspaceName`, and
`-ScenarioName` — otherwise the script exits 2.

## Exit Codes → AI Actions

| Exit | Meaning | AI Action |
|------|---------|-----------|
| **0** | Report generated | Done — print the Markdown card from script output. |
| **1** | Hard error | STOP. Render the error from script output. Wait for user. |
| **2** | Missing run context | `ask_user` for any of: `-SubscriptionId`, `-ResourceGroup`, `-WorkspaceName`, `-ScenarioName`, `-ScenarioRunId`. Re-run with the supplied parameters. |
| **3** | Log Analytics workspace not discoverable for ≥ 1 resource, AND `-LogAnalyticsWorkspaceId` not supplied | `ask_user` whether to (a) supply a workspace ID (re-run with `-LogAnalyticsWorkspaceId <id>`) or (b) proceed without log signals (re-run with `-LogAnalyticsWorkspaceId none`). |
| **4** | Permission gap (caller lacks `Monitoring Reader` on one or more target resource groups) _(Epic 3 — not yet implemented)_ | `ask_user` to confirm best-effort partial report (re-run with `-AllowPartial`) or abort. |

## Script Parameters

| Parameter | Description |
|---|---|
| `-ScenarioRunId` | Required (positional). The ScenarioRun resource name. |
| `-SubscriptionId` / `-ResourceGroup` / `-WorkspaceName` / `-ScenarioName` | Run context. Read from `startchaos-state.json` when omitted; required otherwise. |
| `-Buffer` | ISO-8601 duration added before/after the run window. Default `PT5M`. |
| `-LogAnalyticsWorkspaceId` | Optional override when diag-settings discovery fails for some resources. Pass `none` to explicitly skip log signals. |
| `-MaxResources` | Per-run resource cap. Default `50`. Instance-level targets (VMSS / AKS) are collapsed to parent before counting. |
| `-OutputDir` | Where to drop artifacts. Default `$env:STARTCHAOS_SESSION_DIR` or current directory. |
| `-IncludeBaseline` | When set, also computes baseline samples (the `-Buffer × 2` window before run start). Default on. |
| `-Format` | `markdown`, `json`, or `both`. Default `both`. |
| `-AllowPartial` | Continue past permission gaps and emit a `partial` report. _(Epic 3 — not yet implemented; currently accepted but has no effect.)_ |

## What the Script Handles (no AI logic needed)

- Run resolution and targeted-resource flattening (collapses instance-level → parent)
- `MaxResources` cap with explicit coverage caveats
- Diagnostic-settings discovery + per-resource workspace caching
- Azure Monitor metrics / Log Analytics / Activity Log / Alerts / Service Health fan-out
- Baseline subtraction and signal classification
- Markdown report card + JSON sidecar artifact
- All error cards with remediation commands
