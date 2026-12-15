---
name: start-chaos
description: "Orchestrate the full Chaos Studio v2 workflow: auth → workspace → scenario → run. Shares a single state file and supports resume."
---

# StartChaos — Orchestrated Chaos Experiment Pipeline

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

### Workspace Resource Discovery & Validation (Required Before Execute)

Before creating or validating any scenario configuration in Azure SRE Agent:

1. **Check discovered resources:**
   `GET .../workspaces/{ws}/discoveredResources?api-version=2026-08-01-preview`
2. **If `value` is empty** (or if validation returns `ResourceDiscoveryNotReadyError` / `ValidationTargetsUnresolved`):
   - Trigger discovery: `POST .../workspaces/{ws}/discover?api-version=2026-08-01-preview` with body `{}`.
   - Poll `GET .../workspaces/{ws}/discoveredResources?api-version=2026-08-01-preview` every 5–10s until `value` is non-empty and includes the target resource(s).
3. **Target resources explicitly** when creating a configuration for a specific resource (e.g. an AKS cluster): use `resourceTargeting.include.resources: ["<full ARM resource ID>"]` rather than broad location filters.
4. **Poll validation via `validations/latest`** instead of the `Azure-AsyncOperation` URL (which is caller-locked):
   - Trigger: `POST .../workspaces/{ws}/scenarios/{scenario}/configurations/{config}/validate?api-version=2026-08-01-preview`
   - Poll: `GET .../workspaces/{ws}/scenarios/{scenario}/configurations/{config}/validations/latest?api-version=2026-08-01-preview` until `properties.status` is `Succeeded` (or terminal error).

### Execution flow in Azure SRE Agent

1. Accept workspace, resource group, scenario name, and configuration name directly from the user prompt (if configuration name is omitted and the scenario has one configuration, use it — e.g. `rehearsal`; if multiple exist, ask the user which one).
2. Validate the configuration via `az rest --method post --url ".../validate?api-version=2026-05-01-preview"` (or skip if the user explicitly asks to skip validation).
3. Ask the user for explicit confirmation once before calling `/execute` (summarize target, fault, duration, and any scenario caveats).
4. Start the run via `az rest --method post --url ".../execute?api-version=2026-05-01-preview"`.
5. Poll `GET .../runs/{runId}?api-version=2026-05-01-preview` until terminal state (`Succeeded`, `Failed`, `Canceled`), reporting per-action progress and final summary.
6. Record `runStart` / `runEnd` timestamps so `/chaos-impact` can query Log Analytics (`ContainerLogV2`) and Azure Monitor metrics immediately after.

> ⛔ **ABSOLUTE RULE**: Do NOT improvise, skip, or substitute any step. On ANY error, STOP and wait for the user.

## When to use this skill (vs. the MCP server)

This skill is the **human-interactive** path: it persists state, renders cards,
prompts for missing inputs, and generates an HTML report at the end. Use it
when there is a user in the loop.

If you are an **autonomous agent** with no user to prompt — or you need
typed, atomic operations to compose into your own workflow — use the
**`chaos-studio` MCP server** instead (see `mcp/README.md`). The MCP exposes
the same Chaos Studio v2 surface as discrete tools (`chaos_create_workspace`,
`chaos_list_recommended_scenarios`, `chaos_execute_scenario`, …) without the
state file, cards, or interactive prompts.

Both surfaces target `Microsoft.Chaos` `2026-05-01-preview` and use the local
`az login` session for auth.

## How It Works

All pipeline logic lives in `scripts/Invoke-StartChaos.ps1`. The script handles auth, workspace creation, scenario setup, execution, permission validation/fix, and the final summary card.

The AI orchestrator's **only** job is:

1. Set `$env:STARTCHAOS_STATE_PATH` to `${SESSION_DIR}/startchaos-state.json`
2. Run the script
3. Handle exit codes that require user input (see below)
4. Re-run the script with the user's answers as parameters

## Running the Script

```powershell
$env:STARTCHAOS_STATE_PATH = "<session-dir>/startchaos-state.json"
& "<skill-dir>/scripts/Invoke-StartChaos.ps1" @args
```

On resume: the script reads state and skips completed phases automatically.

## Exit Codes → AI Actions

| Exit | Meaning | AI Action |
|------|---------|-----------|
| **0** | Pipeline complete | Done — summary card already rendered by script |
| **1** | Error | STOP. Render the error from script output. Wait for user. |
| **4** | Workspace inputs needed | `ask_user` for: resource group, workspace name, location, identity type, scopes. Re-run with `-ResourceGroup`, `-WorkspaceName`, `-Location`, `-IdentityType`, `-Scopes`. |
| **2** | Scenario selection needed | Read `state.setup.recommendedScenarios` from state file. `ask_user` with scenario names+descriptions as choices. Re-run with `-ScenarioName <chosen>`. |
| **3** | Parameter mode needed | Show the parameter table from the script output. `ask_user` which parameters they want to customize (or accept all defaults). Re-run with `-ParameterMode autofill` and `-ParameterValues @{ key = 'value' }` for any overrides. |

### Important: Exit 2 → 3 chaining

When exit 2 is followed by exit 3 on re-run, combine both user answers in the next invocation:
```powershell
& Invoke-StartChaos.ps1 -ScenarioName "ZoneDown-1.0" -ParameterMode "autofill" -ParameterValues @{ duration = 'PT5M' }
```

### Important: Manual mode does NOT work

`-ParameterMode manual` uses `Read-Host` prompts that do not render in a non-interactive AI session.
**Always use `-ParameterMode autofill`** combined with `-ParameterValues` for any overrides the user requests.
When exit 3 fires, show the user the parameter table from the output, ask which values they want to change, then re-run with autofill + overrides.

## Script Parameters (passed through to sub-phases)

| Parameter | Phase | Description |
|-----------|-------|-------------|
| `-ResourceGroup` | 1 | Azure resource group |
| `-WorkspaceName` | 1 | Workspace name |
| `-Location` | 1 | Azure region (default: westus2) |
| `-IdentityType` | 1 | SystemAssigned or UserAssigned |
| `-UserAssignedIdentityResourceId` | 1 | Required when IdentityType=UserAssigned |
| `-Scopes` | 1 | ARM resource ID(s) for workspace scope |
| `-ScenarioName` | 2 | Selected scenario (e.g. `ZoneDown-1.0`) |
| `-ParameterMode` | 2 | `autofill` (always use this — `manual` does not work in AI sessions) |
| `-ParameterValues` | 2 | Hashtable of parameter overrides, e.g. `@{ duration = 'PT5M' }`. Applied on top of defaults during configuration creation. |
| `-ForceReauth` | 0 | Force re-authentication |

## What the Script Handles (no AI logic needed)

- Phase sequencing and state-based resume
- Auth pre-flight (existing session detection, device-code login)
- Workspace creation, identity binding, RBAC grants
- Scenario evaluation, recommendation discovery, configuration creation
- Pre-run validation and `fixResourcePermissions` auto-remediation
- Run execution, polling, action status tracking
- Final summary card and HTML report generation
- All error cards with remediation commands
