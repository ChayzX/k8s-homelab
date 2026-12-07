# `jmusicbot` namespace

Runs **JMusicBot** on the single-node k3s cluster (`minecraftmachine`, amd64)
using the **vanilla upstream image**:

- Upstream: <https://github.com/arif-banai/MusicBot>
- Image: `ghcr.io/arif-banai/musicbot:<release>` (currently `0.11.0`)

No custom image, patches, GitHub Actions pipeline, R2 sync, health sidecar, or
active-active witness lease. The bot is single-site: `Recreate` plus a
`nodeSelector` guarantee one pod on one host.

| Object | Purpose | Storage |
|---|---|---|
| Deployment `jmusicbot` | Vanilla upstream bot | `jmusicbot-config` (1Gi) at `/musicbot`; `jmusicbot-media` (20Gi) at `/ytdlp-library` |
| CronJob `jmusicbot-autoupdate` | Moves the image to each new upstream release | none |
| Deployment `jmusicbot-release-notifier` | Posts upstream releases to a Discord webhook | `jmusicbot-notifier-data` (256Mi) at `/data` |
| SA `jmusicbot-release-notifier-sa` | Notifier identity, no API access | none |

The bot has **no HTTP listener**, so there are no readiness/liveness probes and
no health Service. Liveness is the process; readiness is "logged into Discord",
which is visible in the logs and in Discord itself.

## Apply order (fresh cluster)

```bash
kubectl apply -f 00-namespace.yaml

# The only imperative Secret is the notifier webhook — see SECRETS.md.
kubectl -n jmusicbot create secret generic jmusicbot-notifier-secrets \
  --from-literal=DISCORD_RELEASE_WEBHOOK_URL='https://discord.com/api/webhooks/...'

kubectl apply -f 10-serviceaccounts.yaml
kubectl apply -f 20-configmap.yaml
kubectl apply -f 30-pvcs.yaml
kubectl apply -f 50-deployment-release-notifier.yaml
kubectl apply -f 40-deployment-jmusicbot.yaml
kubectl apply -f 60-autoupdate.yaml
```

### Seed `config.txt` once on a new/empty PVC

`config.txt` (which contains the Discord bot token) lives on the
`jmusicbot-config` PVC. The off-cluster source of truth is
`/home/chase/docker/jmusicbot/config.txt`. On a fresh PVC the bot will not start
until the file is present, so seed it before scaling the Deployment up:

```bash
kubectl -n jmusicbot scale deploy/jmusicbot --replicas=0

kubectl -n jmusicbot apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: jmusicbot-seed
  namespace: jmusicbot
spec:
  restartPolicy: Never
  securityContext:
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
  containers:
    - name: seed
      image: alpine:3.20
      command: ["sleep", "600"]
      volumeMounts:
        - {name: config, mountPath: /musicbot}
  volumes:
    - name: config
      persistentVolumeClaim:
        claimName: jmusicbot-config
EOF

kubectl -n jmusicbot cp /home/chase/docker/jmusicbot/config.txt \
  jmusicbot-seed:/musicbot/config.txt
kubectl -n jmusicbot exec jmusicbot-seed -- chmod 600 /musicbot/config.txt
kubectl -n jmusicbot delete pod jmusicbot-seed
kubectl -n jmusicbot scale deploy/jmusicbot --replicas=1
```

On an existing deployment you normally do not seed; the PVC is authoritative.
Back it up by copying in the opposite direction, or snapshot the host copy.

## Configuration

Everything is in `config.txt` on the PVC. The settings that matter for this
deployment:

- **Spotify** — `spotify { enabled = true, login = false, autoUpdate = true,
  maxTracks = 1000, askWhenUnsure = true }`. Metadata/search works without a
  login; enable `login = true` only if you have a spare Spotify account and can
  complete the interactive DM login once.
- **Bilibili** — `bilibili { browserCookie = false }`.
- **yt-dlp library** — `ytdlp { path = "/opt/tools/yt-dlp",
  libraryFolder = "/ytdlp-library", mode = "prompt", downloadButton = true }`.
  The init container installs the latest `yt-dlp` + Deno on every pod start;
  songs the bot saves land on the `jmusicbot-media` PVC (20Gi).

> Reminder: HOCON block syntax is `spotify { ... }`, not `spotify: ...`.

## Automatic updates

`60-autoupdate.yaml` runs every 10 minutes:

1. Reads `https://api.github.com/repos/arif-banai/MusicBot/releases/latest`.
2. If the Deployment is already on that tag, exits.
3. Otherwise `kubectl set image` to `ghcr.io/arif-banai/musicbot:<tag>` and waits
   for the rollout.

It is the only updater. There is no Portainer stack, Keel, Watchtower, or custom
build pipeline for this workload. A failed poll (GitHub down/rate limit) leaves
the current version running; the next run retries.

## Verify

```bash
kubectl -n jmusicbot get deploy,pod,cronjob,pvc -o wide
kubectl -n jmusicbot logs deploy/jmusicbot -c ytdlp-tools --tail=20
kubectl -n jmusicbot logs deploy/jmusicbot -c jmusicbot --tail=80
```

Expected:

- pod `1/1 Running`, image matches the latest upstream release;
- init log `yt-dlp + deno installed`;
- bot log `yt-dlp <version> found at /opt/tools/yt-dlp (prompt mode)` and
  `Login Successful!` / `Finished Loading!`;
- all three PVCs `Bound`.

Functional check (from inside the pod):

```bash
POD=$(kubectl -n jmusicbot get pod -l app.kubernetes.io/name=jmusicbot \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n jmusicbot exec "$POD" -- \
  yt-dlp --skip-download --no-warnings --print '%(title)s' \
  'https://www.youtube.com/watch?v=dQw4w9WgXcQ'
```

Then confirm the bot is online in Discord and can join/play. For the yt-dlp
library, trigger a download in Discord and check
`/musicbot/Playlists/ytdlp-library.txt` and `/ytdlp-library/`.

## Upgrade / rollback

- **Normal**: do nothing; the CronJob follows upstream releases.
- **Pin manually**:
  `kubectl -n jmusicbot set image deployment/jmusicbot jmusicbot=ghcr.io/arif-banai/musicbot:<tag>`.
- **Roll back**: `kubectl -n jmusicbot rollout undo deployment/jmusicbot`.

The CronJob will move the bot forward again on its next successful poll; to hold
a version, suspend it first:

```bash
kubectl -n jmusicbot patch cronjob jmusicbot-autoupdate \
  -p '{"spec":{"suspend":true}}'
```

## Backup / recovery

State is on two PVCs:

- `jmusicbot-config` — config, per-guild settings, OAuth/Spotify tokens,
  playlists.
- `jmusicbot-media` — downloaded library (regenerable).

The off-cluster copies are under `/home/chase/docker/jmusicbot/` on the node.
Node-loss recovery: recreate the namespace, PVCs, and notifier Secret, apply the
manifests, then seed `config.txt` from the host copy (above). See
`docs/recovery/runbooks/jmusicbot.md`.

## Design notes

**Why vanilla upstream.** The custom image, patch set, health endpoint, R2 sync,
and witness lease were all maintenance surface. The upstream project publishes a
release image on GHCR, so the smallest correct deployment is the official image
plus a PVC and a release-tracking CronJob.

**Why a PVC instead of the old config Secret.** JMusicBot rewrites files in
`/musicbot` (settings, tokens, playlists). A read-only Secret mount produced
"read-only file system" warnings and required a rollout restart for every config
edit. A writable PVC is the upstream-supported model; the token is protected by
node and namespace access, not by the Secret object.

**Why the yt-dlp init container.** The upstream image (Debian 13, glibc) does
not ship `yt-dlp`, Deno, or ffmpeg. yt-dlp needs a JavaScript runtime on PATH
and the standalone glibc binaries are the supported path. The init container
fetches them into an `emptyDir` and exits 0 even on failure, so a GitHub outage
disables the library feature for that run instead of crash-looping the bot.

**Why `Recreate`.** The PVCs are RWO and JMusicBot assumes a single writer for
its state files. `Recreate` makes the old pod terminate before the new one
mounts.
