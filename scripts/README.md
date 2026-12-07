# Operational scripts (k3s versions)

Kubernetes replacements for the three host/Docker scripts. **The originals are
untouched** — these are new files, meant to be swapped in by hand during the
serial cutover.

| New file | Replaces | Runs |
|---|---|---|
| `minecraft_backup.py` | `~/docker/observability/monitoring/minecraft-exporter/minecraft_backup.py` | `minecraft-backup.timer` (user), daily 04:00 |
| `minecraft_exporter.py` | `~/docker/observability/monitoring/minecraft-exporter/minecraft_exporter.py` | `minecraft-exporter.service` (user), always on |

**Retired:** the former local tracker sync script. Its
cron line is gone; issue tracking now lives in the owning GitHub repository and
the appropriate GitHub Project board (see `../AGENTS.md`).

The workload scripts below are runbooks and are installed manually as part of
the migration.

`k3s-control-plane-backup.sh` creates the encrypted k3s datastore/server-token
recovery artifact. It must be run as root from a terminal so the operator can
enter and separately retain the symmetric passphrase; it never writes a
plaintext archive to the recovery destination.

`k3s-control-plane-restore-check.sh` performs the non-destructive rehearsal for
that artifact. It decrypts into a temporary directory, checks the SQLite/Kine
contents, and removes the temporary plaintext files; it never replaces the
live k3s datastore.

`k3s-control-plane-isolated-restore.sh` performs the stronger disposable
rehearsal. It decrypts the artifact into a temporary root-only directory,
starts the matching K3s image in a disposable Docker bridge network on localhost port
`16443`, verifies the restored API and expected namespaces, and removes the
temporary container, network, and plaintext data on exit. It never mounts the
live K3s directory. Run it with `sudo` and enter the paper-held passphrase at
the local terminal.

## Network validation

Run `network-validation.sh` from a node host network namespace to record
management, kubelet, cluster-DNS, service/pod, and home NodePort paths:

```bash
SOURCE_LABEL=minecraftmachine scripts/network-validation.sh
```

The script is read-only and exits non-zero when a required path fails. Expected
failures for a source without Tailscale or without a route to the home LAN
remain visible in the evidence rather than being hidden by changing targets.

---

## Monitoring

Uptime Kuma has been decommissioned. In-cluster workload, node readiness,
Cloudflare connector, and functional-health alerting is handled by
`observability/k3s-watcher/` and Prometheus. External reachability is handled
by UptimeRobot: use per-node Ping/Port monitors, not a shared Cloudflare
hostname, when distinguishing the home and Oracle hosts.


---

## 1. JMusicBot updater — removed

`scripts/auto-update.sh` was deleted with the 2026-12 move to the vanilla
upstream image. JMusicBot updates itself in-cluster: the
`jmusicbot-autoupdate` CronJob in `jmusicbot/60-autoupdate.yaml` polls the
latest `arif-banai/MusicBot` GitHub release every 10 minutes and moves the
Deployment to that release's immutable image tag. There is no local build,
side-load, manifest rewrite, or host cron entry to maintain.

The historical local-build design is in git history and is intentionally not
carried forward.

---

## 2. `minecraft_backup.py`

**What changed**

- **RCON through the cluster, two paths tried in order:**
  1. `kubectl exec deploy/minecraft -n minecraft -- rcon-cli <cmd>` when the
     server image ships an RCON client. Detection is at runtime
     (`command -v rcon-cli || command -v mcrcon`) rather than assumed, because
     the Minecraft manifests were being written in parallel and did not exist
     when this was written — so the script adapts to whichever image is chosen
     instead of guessing. `mcrcon` is handled too (it needs explicit args).
  2. Otherwise the original raw-socket RCON client, pointed at the RCON
     Service's **ClusterIP**, resolved with `kubectl` each run. ClusterIPs are
     reachable from the node itself (kube-proxy programs the same rules for
     host-originated traffic), so no NodePort is needed. If the configured
     Service name is missing, it falls back to scanning the namespace for any
     Service exposing 25575.
- **PVC host path resolved dynamically.** `kubectl get pv -o json`, filtered on
  `spec.claimRef` matching `minecraft/minecraft-world`, reading
  `spec.hostPath.path` or `spec.local.path` (local-path-provisioner emits either
  depending on version). Hardcoding `pvc-<uuid>_minecraft_minecraft-world` would
  work until the first PVC recreate and then silently back up nothing.
- **Hibernation branching removed** (msh retired; always-on at Xmx3G). Replaced
  by a **readiness** check: if `deployment/minecraft` has no Ready replica
  (mid-rollout, crash-loop, image pull), the RCON save is skipped with a clear
  log line and **the on-disk data is still archived**. A pod that is down is not
  writing to the world, so a slightly stale archive is both safe and much better
  than a failed backup.
- **Refuses to produce an empty archive.** It always includes `world`; on
  pre-26.2 layouts it also includes `world_nether` and `world_the_end`. Paper
  26.2 migrated those dimensions under `world/dimensions`, so archiving the
  `world` directory captures all three dimensions instead of producing a
  misleadingly small tarball.
- **`save-on` failure gets its own alert.** Leaving autosave off is worse than a
  failed backup, and it used to be able to fail inside `finally` and be masked.
- **Low-disk warning** on the backup filesystem (same 5900rpm `/dev/sda2` as the
  cluster; a full disk takes k3s down with it).

**Preserved:** 7-day retention and the same `world-backup-<ts>.tar.gz` naming and
prune logic, output to `/home/chase/minecraft-backups/`, Discord DM alerting,
env-var config style, and the `save-off` → `save-all flush` → 5s sleep → tar →
`save-on` sequence.

### Timer change

The unit needs no edit beyond the `ExecStart` path:

```ini
# ~/.config/systemd/user/minecraft-backup.service
ExecStart=/home/chase/docker/observability/node_exporter/.venv/bin/python3 /home/chase/k8s-homelab/scripts/minecraft_backup.py
```
then `systemctl --user daemon-reload`. The timer itself is unchanged.

The existing `EnvironmentFile=` still supplies `MINECRAFT_RCON_PASSWORD`,
`DISCORD_BOT_TOKEN`, `DISCORD_USER_ID`. **Remove or blank
`MINECRAFT_WORLD_DIR`** from that file (it currently points at
`/home/chase/minecraft`) — when it is set, it *pins* the path and disables PVC
resolution. That is deliberate (useful for restores), but it means a stale value
would keep backing up the old host directory forever after cutover. This is the
single easiest way to get a silently wrong backup, so check it.

---

## 3. `minecraft_exporter.py`

**What changed**

- **RCON host** is `$MINECRAFT_RCON_HOST` if set, else the RCON Service's
  ClusterIP resolved via `kubectl` and **re-resolved whenever a connection
  fails** (ClusterIPs change when a Service is recreated).

  *Why ClusterIP and not node IP + NodePort:* a NodePort puts an RCON port on
  the LAN, and RCON's handshake sends the password in cleartext. ClusterIPs are
  reachable from the node itself, so we get the in-cluster path with no new
  externally-reachable surface. The only cost is a `kubectl` dependency the
  script needs anyway for the world directory.

- **`minecraft_process_cpu_percent` and `minecraft_process_memory_bytes` are
  REMOVED** (recommendation (b)). They came from `psutil` scanning the host
  process table for `paper.jar`; from outside the pod's PID namespace that finds
  nothing, so they could only go stale or zero.

  They are deliberately not re-implemented by querying Prometheus/cAdvisor and
  re-exporting: that means Prometheus scraping this exporter to read back a value
  Prometheus already scraped from the kubelet one hop earlier — redundant, an
  extra failure domain, an extra scrape interval of staleness, and a permanent
  source of "why do these two panels disagree".

  **Tradeoff, stated plainly:** the metric *names* change, so every panel or
  alert rule referencing the old gauges must be rewritten.

  **For the dashboard agent** — the "Minecraft memory vs its 8Gi limit" panel
  should use cAdvisor directly:

  ```promql
  # used
  container_memory_working_set_bytes{namespace="minecraft",pod=~"minecraft-.*",container="minecraft"}
  # limit
  container_spec_memory_limit_bytes{namespace="minecraft",pod=~"minecraft-.*",container="minecraft"}
  # cpu cores
  rate(container_cpu_usage_seconds_total{namespace="minecraft",pod=~"minecraft-.*",container="minecraft"}[5m])
  # oom kills
  increase(container_oom_events_total{namespace="minecraft",pod=~"minecraft-.*"}[24h])
  ```

  `working_set` (not RSS) is the number the kubelet actually compares against the
  limit when deciding to OOM-kill, so the replacement panel is *more* correct
  than the gauge it replaces, not merely equivalent.

  **This has a Prometheus prerequisite.** The plan drops the standalone cadvisor
  container because "the kubelet exposes it natively" — that is true, but the
  kubelet serves it at `https://<node>:10250/metrics/cadvisor` behind
  authn/authz. Prometheus therefore needs a scrape job using its ServiceAccount
  token (`bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token`,
  `tls_config.ca_file: .../ca.crt`, `insecure_skip_verify: true` for the node's
  self-signed cert) and a ClusterRole granting `nodes/metrics`. Without that job,
  none of the four queries above exist and the panel is blank.

- **World size** (`minecraft_world_size_bytes`) is kept, with the PVC host path
  resolved the same way as in the backup script. It degrades to a logged warning
  rather than an exception — this process is what DMs you when Minecraft stops
  answering, and it must never fall over because a disk walk failed.
- **Down-alerts include pod state** (`CrashLoopBackOff` vs `ContainerCreating`
  vs a normal rollout). A rollout and a crash-loop produce identical socket
  errors; the difference decides whether you get out of bed. Cosmetic only, no
  new metrics.

**Preserved exactly:** `minecraft_tps_1m/5m/15m`, `minecraft_players_online`,
`minecraft_players_max`, `minecraft_server_up`, `minecraft_world_size_bytes`,
port 9202, the 15s poll, the low-TPS streak logic and thresholds, the alert
cooldown, and the startup DM.

### Deployment decision: it stays a **host systemd unit**

Recommended over moving it in-cluster, for three reasons:

1. **Monitoring independence.** This process is the thing that tells you
   Minecraft is down. In-cluster on a *single-node* cluster it shares every
   failure mode with its subject; a k3s or node problem silences the alarm
   precisely when it matters.
2. **No image to build.** There is no python image for this. In-cluster means
   either a new local build + `k3s ctr images import` cycle on every script
   edit, or a ConfigMap plus pip-install-at-startup. Both are more moving parts
   than the venv that already exists at
   `~/docker/observability/node_exporter/.venv`.
3. The migration plan explicitly prefers fewer simultaneous changes, and this is
   the same call already made for `node_exporter` (native binary on :9100, kept
   as a static scrape target because it is genuinely a host thing).

The cost is scraping it as a static node-IP target instead of by Service DNS —
identical to node_exporter, and accepted for the same reason. **No manifest is
provided**, on purpose: shipping one that references an image nobody builds
would be worse than shipping none. If it is ever moved in-cluster, set
`MINECRAFT_RCON_HOST=minecraft-rcon.minecraft.svc.cluster.local` and
`MINECRAFT_WORLD_DIR=<mount path>` and nothing in the script needs to change.

### Service change

```ini
# ~/.config/systemd/user/minecraft-exporter.service
ExecStart=/home/chase/docker/observability/node_exporter/.venv/bin/python3 /home/chase/k8s-homelab/scripts/minecraft_exporter.py
```
then `systemctl --user daemon-reload && systemctl --user restart minecraft-exporter`.
Same `EnvironmentFile`; same caveat about `MINECRAFT_WORLD_DIR` as above.

`psutil` is no longer imported (the venv can keep it; other scripts use it).

### Prometheus change

The existing job points at `host.docker.internal:9202`, which does not resolve
from an in-cluster Prometheus. Repoint to the node IP — the same edit the plan
already calls for on the `:9100` and `:9201` jobs:

```yaml
  - job_name: minecraft-exporter
    static_configs:
      - targets: ["192.168.40.208:9202"]
```

---

## One-time host permission fix (both python scripts)

Both scripts read the world data at
`/var/lib/rancher/k3s/storage/pvc-<uuid>_minecraft_minecraft-world`. The world
*files* are written by the container as UID 1000 (= `chase`), so they are
readable — but the intermediate directories under `/var/lib/rancher` are
root-owned and may not be traversable by a user-level systemd unit.

Check first:

```bash
sudo ls -ld /var/lib/rancher /var/lib/rancher/k3s /var/lib/rancher/k3s/storage
```

If the user cannot traverse them, either:

```bash
# grant traversal (does not expose file contents beyond what mode bits allow)
sudo chmod o+rx /var/lib/rancher /var/lib/rancher/k3s /var/lib/rancher/k3s/storage
```

or move `minecraft-backup.{service,timer}` to a **system** unit running as root
(`/etc/systemd/system/`), which sidesteps it entirely at the cost of root-owned
backup tarballs.

Both scripts fail loudly on this rather than producing empty output: the backup
raises with the exact `chmod` command, and the exporter logs a warning noting
that world-size gauges will sit at 0 (a permission problem otherwise looks
exactly like a healthy empty world).

---

## Assumptions

`/home/chase/k8s-homelab/minecraft/` was **empty** when these were written (the
manifests are being authored in parallel), and k3s was not yet installed, so
nothing here could be executed against a live cluster. Everything below is
assumed, and every one of them is an env var — no file edits needed to correct
them.

| Assumption | Env var | Used by |
|---|---|---|
| Deployment `minecraft` in ns `minecraft` | `MINECRAFT_DEPLOYMENT`, `MINECRAFT_NAMESPACE` | backup, exporter |
| PVC named `minecraft-world` | `MINECRAFT_PVC` | backup, exporter |
| PVC holds the whole server dir, worlds at `<pvc>/world` etc. | `MINECRAFT_WORLD_DIR` (pins the path) | backup, exporter |
| ClusterIP Service `minecraft-rcon` exposing 25575 | `MINECRAFT_RCON_SERVICE`, `MINECRAFT_RCON_PORT`, `MINECRAFT_RCON_HOST` | backup, exporter |
| Pods carry label `app=minecraft` | — (cosmetic; only the alert's pod-state hint) | exporter |
| `k3s` at `/usr/local/bin/k3s`, kubeconfig at `/etc/rancher/k3s/k3s.yaml` mode 644 | `KUBECONFIG` | all three |

Where the assumption is most likely to be wrong (the RCON Service name), both
python scripts fall back to scanning the namespace for a Service exposing 25575
rather than failing.

The PVC-path resolution and Discord-alert helpers are **duplicated** between the
two python scripts rather than factored into a shared module. That matches the
originals — the Discord helper was already duplicated — and keeps each file
independently copyable, which is what actually happens to these during a
cutover.
