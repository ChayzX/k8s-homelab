# JMusicBot runbook

JMusicBot runs only on `minecraftmachine` (home k3s, amd64) in the `jmusicbot`
namespace. There is no standby site, witness lease, R2 sync, health endpoint, or
custom image. It uses the vanilla upstream image
(`ghcr.io/arif-banai/musicbot:<release>`), pinned to the node with `Recreate`
and a `nodeSelector`.

State lives on local-path PVCs:

- `jmusicbot-config` (1Gi) — `config.txt`, `serversettings.json`,
  `youtubetoken.txt`, `spotifycookie.txt`, `Playlists/`.
- `jmusicbot-media` (20Gi) — yt-dlp downloads (regenerable).

The off-cluster backup is `/home/chase/docker/jmusicbot/` on the node.

## Health check

```bash
kubectl -n jmusicbot get deploy,pod,cronjob,pvc -o wide
kubectl -n jmusicbot logs deploy/jmusicbot -c jmusicbot --since=15m \
  | grep -E 'Login Successful|Finished Loading|ERROR|WARN' | tail -50
kubectl -n jmusicbot logs deploy/jmusicbot -c ytdlp-tools --tail=20
```

There is nothing to probe: the bot has no HTTP listener. "Healthy" means the pod
is `Running`, the log shows `Login Successful!` and `Finished Loading!`, and the
bot is online in Discord.

## Automatic updates and rollback

The `jmusicbot-autoupdate` CronJob (every 10 minutes) moves the Deployment to
the latest `arif-banai/MusicBot` GitHub release and waits for the rollout.

```bash
kubectl -n jmusicbot get cronjob jmusicbot-autoupdate
kubectl -n jmusicbot get jobs --sort-by=.metadata.creationTimestamp | tail
kubectl -n jmusicbot logs job/<latest> --tail=50
```

Roll back a bad release:

```bash
kubectl -n jmusicbot rollout undo deployment/jmusicbot
```

To hold a version, suspend the CronJob first:

```bash
kubectl -n jmusicbot patch cronjob jmusicbot-autoupdate \
  -p '{"spec":{"suspend":true}}'
```

## Recover after losing the node

1. Rebuild k3s on `minecraftmachine`.
2. Recreate the namespace and the notifier Secret (see
   `jmusicbot/SECRETS.md`).
3. Apply `jmusicbot/10-serviceaccounts.yaml`, `20-configmap.yaml`,
   `30-pvcs.yaml`, and `50-deployment-release-notifier.yaml`.
4. Seed `config.txt` onto the new `jmusicbot-config` PVC from
   `/home/chase/docker/jmusicbot/config.txt` (procedure in
   `jmusicbot/README.md`), then apply `40-deployment-jmusicbot.yaml` and
   `60-autoupdate.yaml`.
5. Confirm `Login Successful!` in the logs and the bot online in Discord.

If the PVC survived (node reinstall on the same disk), skip the seed step.
Re-download library tracks through Discord; `jmusicbot-media` is not backed up.

## Release notifier

```bash
kubectl -n jmusicbot logs deploy/jmusicbot-release-notifier --tail=50
```

It should show a poll cycle within 15 minutes and no webhook 401/404.
