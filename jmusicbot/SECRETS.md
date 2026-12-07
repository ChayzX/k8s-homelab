# Secrets — `jmusicbot` namespace

No secret values live in this repo. Only **one** imperative Secret remains.

## `jmusicbot-notifier-secrets` — Discord webhook for the release notifier

Supplied from `/home/chase/docker/jmusicbot/.env`, whose only key is
`DISCORD_RELEASE_WEBHOOK_URL`.

```bash
kubectl -n jmusicbot create secret generic jmusicbot-notifier-secrets \
  --from-env-file=/home/chase/docker/jmusicbot/.env
```

A Discord webhook URL is a bearer credential — treat it like a token. The
notifier fails loudly if this Secret is absent (the reference is not
`optional`).

## Removed with the vanilla migration (2026-12)

These objects are no longer part of the design and were deleted from the
cluster:

| Removed | Why |
|---|---|
| `jmusicbot-config-txt` | `config.txt` now lives on the `jmusicbot-config` PVC, not a read-only Secret mount. |
| `jmusicbot-r2` | R2 restore/sync was retired; state is on local-path PVCs. |
| `jmusicbot-witness` | Active-active/Oracle standby was retired; the bot is single-site. |
| `jmusicbot-sa` | The bot needs no ServiceAccount; its pod sets `automountServiceAccountToken: false`. |

## Where the bot token lives now

`config.txt` contains the Discord bot token. It is:

- on the `jmusicbot-config` PVC at `/musicbot/config.txt` (mode 600);
- backed up on the node at `/home/chase/docker/jmusicbot/config.txt`;
- readable by anyone with pod `exec` or PVC access in the `jmusicbot`
  namespace.

Do not commit it, paste it into an issue, or store it in a ConfigMap. To rotate
the token, edit the host file, copy it onto the PVC (or edit it in-pod), and
restart the Deployment.

## Optional: GHCR pull secret

`ghcr.io/arif-banai/musicbot` and
`ghcr.io/chayzx/jmusicbot-release-notifier` are public. If either is made
private, create a pull secret in this namespace:

```bash
kubectl -n jmusicbot create secret docker-registry ghcr-pull-secret \
  --docker-server=ghcr.io \
  --docker-username=chayzx \
  --docker-password='<GITHUB_PAT_WITH_read:packages>'
```

and add `imagePullSecrets: [{name: ghcr-pull-secret}]` to the affected pod
spec. Secrets are namespaced; the one in `pantry-bot` does not apply here.

## Checklist

```bash
kubectl -n jmusicbot get secret jmusicbot-notifier-secrets
kubectl -n jmusicbot get pvc
```

There is no config Secret to check; verify `/musicbot/config.txt` on the PVC
instead (see `README.md`).
