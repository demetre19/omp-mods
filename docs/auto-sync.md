# Automatic settings sync between two Macs

[`omp-auto-sync`](../artifacts/auto-sync/omp-auto-sync) keeps OMP's models, roles and compaction settings the same on two Macs. Change something on either one and the other has it within 15 minutes. Written for OMP 19.7.0; needs only the system Python.

## What it syncs

- `models.yml`, `self-compact.json` and the `meta-cli-subscription.js` provider
- `modelRoles`, `enabledModels`, `modelProviderOrder`, `cycleOrder` and `compaction` in `config.yml`
- the [`omp-compaction`](https://github.com/demetre19/omp-compaction) extension, by fast-forward pull; a copy with local changes is left alone

Everything else in `config.yml`, including the auth broker token, stays on its own machine. Named profiles are not synced.

## Install

Pick the Mac that is always on as the hub. It needs ssh access to the other one without a password prompt.

```sh
cp artifacts/auto-sync/omp-auto-sync ~/.local/bin/
echo '{"peer": "ssh-name-of-the-other-mac"}' > ~/.config/omp-auto-sync.json
omp-auto-sync --dry-run
omp-auto-sync --prefer hub    # first run only: whose settings to start from (hub or peer)
omp-auto-sync --install       # every 15 minutes
```

Nothing is installed on the other Mac.

## When both sides changed

If the same item changed on both Macs, neither copy is touched and both show a notification. Choose on the hub:

```sh
omp-auto-sync --prefer peer compaction
```

## Safety

- After writing, it checks that OMP can still load its models and roles. If not, the old files go back and you get a notification.
- Replaced files are kept in `~/.omp/agent/backups-auto-sync` (last 20). They include `config.yml`, so treat them as private.
- If the other Mac is asleep, it tries again on the next run.
- Log: `~/.local/state/omp-auto-sync/sync.log`. Stop it with `omp-auto-sync --uninstall`.

Open OMP sessions keep their old settings until restarted.
