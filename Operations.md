# Operations

## Daily success criteria

A run is complete only when:

- the intended report date exists on `origin/main`;
- the publish validator passed;
- Vercel deployed the corresponding commit;
- the live report shows the correct date and populated category views.

## First response

| Symptom | Inspect first | Important constraint |
|---|---|---|
| Run stops before collection | OpenRouter pricing guard or mocked tests | Do not bypass the price ceiling without reviewing expected spend. |
| Sources are empty or partial | gathering logs and `endpoint_status.json` | Preserve successful categories and the paid X checkpoint. |
| Analysis or synthesis fails | caller-level LLM telemetry and phase status | Identify timeout, quota, invalid JSON, or removed model before rerunning. |
| Report fails validation | uploaded candidate `summary.json` and validator output | Do not weaken the gate to make the run green. |
| Site remains stale | generated commit and Vercel deployment | Separate pipeline publication failure from frontend deployment failure. |

## Rerun safety

- Keep the same target date when recovering a run.
- A reusable gathering checkpoint can prevent duplicate GetXAPI spend.
- Do not stack a rerun on a queued or active pipeline.
- Missing enrichment links do not block publication; malformed or ungrounded links are removed.
- Invalid candidates are discarded and the last valid report remains live.

The watchdog checks production during the recovery window and may dispatch one guarded recovery run. For exact commands, thresholds, diagnostics, and completion criteria, use the canonical [operations runbook](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/operations.md) and [deployment guide](https://github.com/BlockFrame/wiredframe-radar/blob/main/docs/deployment.md).
