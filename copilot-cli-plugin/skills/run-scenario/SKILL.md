---
name: run-scenario
description: "Execute a ScenarioConfiguration and stream ScenarioRun status with per-action breakdown until terminal state."
---

# RunScenario — Scenario Execution & Status Streaming

## Azure SRE Agent Runtime Mode (Managed Identity Auth)

When running inside **Azure SRE Agent** (where the built-in Azure CLI tool runs with the SRE Agent's managed identity, while the local shell terminal is NOT signed in to `az login` and does NOT have the `az chaos` extension):

- **Do NOT run `az login`, `az chaos`, or the local PowerShell scripts (`scripts/Invoke-*.ps1`) in the terminal.**
- **Do NOT require `startchaos-state.json` or block because a custom scenario has `recommendationStatus: NotEvaluated` or an existing configuration name (such as `rehearsal`).**
- **Use the SRE Agent's built-in Azure CLI (`az rest` / `az resource` / `az monitor`) directly** with API version `2026-05-01-preview` — it automatically authenticates using the SRE Agent's managed identity.

### Direct ARM REST endpoints for `Microsoft.Chaos` (`api-version=2026-05-01-preview`)

- **Get workspace:**
  `GET https://management.azure.com/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Chaos/workspaces/{ws}?api-version=2026-05-01-preview`
- **List available Chaos Studio fault actions (including AKS pod faults like `microsoft-containerservice-podnetworkloss/1.0`):**
  `GET https://management.azure.com/subscriptions/{sub}/providers/Microsoft.Chaos/locations/{location}/actions?api-version=2026-08-01-preview`
- **Create/update a custom scenario:**
  `PUT .../workspaces/{ws}/scenarios/{scenario}?api-version=2026-08-01-preview`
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

This skill is the **human-interactive** path: it reads run context from `startchaos-state.json`, renders status cards, and persists the run result. Use it when there is a user in the loop.

If you are an **autonomous agent** with no user to prompt, use `chaos_execute_scenario` + `chaos_get_scenario_run` (MCP) for a non-interactive run-and-poll flow. Cancellation: `chaos_cancel_scenario_run`. See `mcp/README.md`.

Both surfaces target `Microsoft.Chaos` `2026-05-01-preview` and use the local `az login` session for auth.

## How It Works

All execution and status-streaming logic lives in `scripts/Invoke-RunScenario.ps1`. The script handles confirmation gating, starting the run via `az chaos scenario run start --skip-validation --no-wait`, ScenarioRun ID resolution (start result + `run list` fallback), per-poll status rendering via `az chaos scenario run show`, terminal-state detection, and the final summary.

The AI orchestrator's **only** job is:

1. Set `$env:STARTCHAOS_STATE_PATH` to `${SESSION_DIR}/startchaos-state.json`.
2. Run the script.
3. Handle exit codes (see below).

The script takes **no parameters**: configuration name, scenario, and workspace are all read from state.

## Prerequisites

- `state.setup.status == "done"` (configuration must exist and be validated)
- `state.setup.configuration.id` populated

## Running the Script

```powershell
$env:STARTCHAOS_STATE_PATH = "<session-dir>/startchaos-state.json"
& "<skill-dir>/scripts/Invoke-RunScenario.ps1"
```

For non-interactive sessions, set `$env:STARTCHAOS_NONINTERACTIVE=1` to skip the confirmation prompt.

## Exit Codes → AI Actions

| Exit | Meaning | AI Action |
|------|---------|-----------|
| **0** | Run reached a terminal state (Succeeded / Failed / Canceled) | Done — final card already rendered by script. Inspect `state.run.status` for terminal classification. |
| **1** | Hard error before/during execution | STOP. Render the error from script output. Wait for user. State has `run.lastError`. |

## Cancellation

On `Ctrl+C`, the script invokes `ScenarioRuns_Cancel` (POST `.../runs/{runId}/cancel`) best-effort and persists `state.run.lastError = "user-cancelled"`.

## What the Script Handles (no AI logic needed)

- Confirmation card with scenario, parameters, and scope summary (suppressed when `STARTCHAOS_NONINTERACTIVE=1`)
- Run start via `az chaos scenario run start --skip-validation --no-wait` (validation already gated upstream)
- ScenarioRun ID resolution from the start result, with `az chaos scenario run list` fallback
- Per-poll status via `az chaos scenario run show`: top status, elapsed time, per-action `scenarioRunSummary[]` table, resource count, error counts
- Terminal-state detection (`Succeeded`, `Failed`, `Canceled`) and final summary card
- Atomic state writes with error envelopes
- Cancellation handling

## Related Skills

- `setup-scenario` — must complete before this skill
- `chaos-impact` — post-run Azure Monitor impact synthesis
- `start-chaos` — orchestrator that invokes this skill
