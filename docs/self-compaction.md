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
| A role in `compactDisabledRoles` was ignored after `/new`, after an automatic model fallback, or in a subagent | OMP records no role, `fallback`, or `subagent:<Name>` in those cases | The selected role carries over; subagents use OMP's own compaction |
| A session stayed locked after a failed compaction | The tools stayed blocked and nothing retried the summary | It retries at once with a summary made without a model; if that also fails, the note comes back, the tools are released, and OMP compacts |
| A subagent returned "Compacting; resuming after the handoff." instead of its result, or died with `Interrupted by user`; `omp -p` exited with the task unfinished | The extension has to end the run to compact, and the first stop of a subagent is its final answer | Subagents and one-shot runs use OMP's own compaction, which works inside the run |
| OMP's own compaction was cancelled again and again | The extension cancelled it every time it started | It waits at most once so the agent can write its note; overflow compaction is never held back |

## Matching OMP settings

The extension should act first, with OMP's own compaction as the backstop. The values and reasons are in the repository's [Recommended OMP settings](https://github.com/demetre19/omp-compaction#recommended-omp-settings).

## Providers that wrap another CLI

A provider that runs another agent's CLI and returns only its final text cannot call OMP tools, so its model can never call `self_compact`. Four changes are needed; the last two also let it serve as a cheap `compactionModel`:

1. Add it to `compactDisabledModels` in `~/.omp/agent/self-compact.json`, for example `"meta-cli/*"`. Native compaction then handles those sessions.
2. Set `usage.contextTokens` in the provider's final message to the size of the transcript OMP sent plus the reply. CLI usage totals are summed over every inner model call; without `contextTokens`, OMP reads that sum as context size and compacts far too early.
3. When OMP sends no tools with a request, it wants text only, such as a summary. Run the CLI without tools, for one step, in an empty folder. Otherwise the CLI agent starts working on the transcript instead of summarising it.
4. In those replies, rewrite `<files>` inside a sentence (for example as `[files]`), in the streamed text as well. OMP 19.7 deletes everything from the first `<files>` to the last `</files>` before it adds its own file list to the summary.
5. Give it fallback models. When the CLI fails, is missing or hangs, pass the same request to another model inside the provider; otherwise OMP compacts with the session's own, possibly expensive, model. Role names are case-sensitive here: `pi/FALLBACK` resolves, `pi/fallback` does not. Skip a fallback that points back at the CLI.
