# Self-compaction extension

The code lives in its own repository: [`demetre19/omp-compaction`](https://github.com/demetre19/omp-compaction). Settings, commands, and behavior are documented in its README. Tested with OMP 19.7.0.

## Install or update

```bash
# install
git clone https://github.com/demetre19/omp-compaction ~/.omp/agent/extensions/omp-compaction
# update
git -C ~/.omp/agent/extensions/omp-compaction pull
```

Restart open OMP sessions afterwards; a running session keeps the version it started with.

## December 2026 fixes

| Symptom | Cause | Fix |
| --- | --- | --- |
| The agent got stuck at the hard cutoff and could not compact | OMP 19.7 exposed `self_compact` only through `bash` and `eval`, which the cutoff lock blocks | `self_compact` and `view_context` are direct tools; calls through `eval` also pass the lock |
| At the cutoff, blocked tools told the agent not to call any tool, even with no note saved | One message covered both cases | With no note saved, the message tells the agent to call `self_compact` |
| Long instructions meant for the agent appeared in the transcript | The notification reused the agent's prompt | One short line at warning and cutoff; the notice phase shows only in the gauge |
| A role in `compactDisabledRoles` was ignored after `/new`, after an automatic model fallback, or in a subagent | OMP records no role, `fallback`, or `subagent:<Name>` in those cases | The selected role carries over, and a subagent counts as the role it was spawned with |

## Providers that wrap another CLI

A provider that runs another agent's CLI and returns only its final text cannot call OMP tools, so its model can never call `self_compact`. Two changes are needed:

1. Add it to `compactDisabledModels` in `~/.omp/agent/self-compact.json`, for example `"meta-cli/*"`. Native compaction then handles those sessions.
2. Set `usage.contextTokens` in the provider's final message to the size of the transcript OMP sent plus the reply. CLI usage totals are summed over every inner model call; without `contextTokens`, OMP reads that sum as context size and compacts far too early.
