# Deploy on a home server (Docker / Portainer)

The worker must run on a **residential connection**: ClubSpark's Cloudflare
blocks datacenter IPs (CLUBSPARK.md §1). A home server is ideal. It only
connects out, to Temporal and ClubSpark, so nothing needs port-forwarding.

Two stack files, both in `deploy/stack/`:

| File | Use when |
|---|---|
| `docker-compose.yml` | You want Temporal in the same stack (SQLite-backed dev server + Web UI). |
| `worker-only.yml` | Temporal already runs somewhere; set `TEMPORAL_ADDRESS`. |

## The image

The server does not build anything. `.github/workflows/docker.yml` builds the
worker image on GitHub and publishes it to GitHub Container Registry:

| Tag | Built from |
|---|---|
| `ghcr.io/andycqos74/whataracket-worker:latest` | the default branch, on every push |
| `…:1.2.3`, `…:1.2` | a `v1.2.3` git tag |
| `…:sha-<commit>` | every published build, to pin or roll back |
| any of the above + `-chromium` | the same, with Chromium for phase 2 checkout |

Pull requests and other branches only build the image, to prove it still
builds. Use the Actions tab's "Run workflow" to publish from another branch.

The package is public if the repository is. If Portainer gets "unauthorized"
or "denied" pulling it, open the package on GitHub (profile → Packages →
whataracket-worker → Package settings) and set its visibility to public, or
add ghcr.io as a registry in Portainer with a personal access token that has
`read:packages`.

## Portainer

1. **Stacks → Add stack → Repository.**
2. Repository URL `https://github.com/andycqos74/whataracket`, reference
   the branch you deploy (e.g. `refs/heads/main`), compose path
   `deploy/stack/docker-compose.yml` (or `worker-only.yml`).
3. Environment variables (all optional unless noted):

   | Variable | Default | Notes |
   |---|---|---|
   | `NTFY_TOPIC_URL` | – | e.g. `https://ntfy.sh/<long-random-topic>`. Unset = log only. Treat the topic as a secret. |
   | `NTFY_TOKEN` | – | Only for a protected ntfy server. |
   | `TEMPORAL_ADDRESS` | – | **Required** for `worker-only.yml`, e.g. `192.168.1.20:7233`. |
   | `TEMPORAL_NAMESPACE` | `default` | worker-only |
   | `TEMPORAL_TASK_QUEUE` | `whataracket` | |
   | `TEMPORAL_UI_PORT` / `TEMPORAL_GRPC_PORT` | `8233` / `7233` | full stack: host ports |
   | `CLUBSPARK_ROLE` | – | Role whose booking horizon applies (e.g. `Guest`). Unset = shortest. |
   | `WHATARACKET_TAG` | `latest` | Image tag to run, e.g. `latest-chromium` (adds Chromium for phase 2), `1.2.3` or `sha-abc1234`. |

4. **Deploy the stack.** Portainer pulls the worker image from ghcr.io. A push
   to the default branch publishes a new `latest` a few minutes later; "Pull
   and redeploy" (or a webhook / GitOps update with "Re-pull image" on) picks
   it up.

Temporal Web UI: `http://<server>:8233`.

## Plain Docker Compose

```bash
docker compose -f deploy/stack/docker-compose.yml pull
docker compose -f deploy/stack/docker-compose.yml up -d
```

To run a local build instead, `docker build -t ghcr.io/andycqos74/whataracket-worker:dev .`
and start the stack with `WHATARACKET_TAG=dev`.

## Managing requests

Requests are JSON (see `deploy/requests/example.json` and the
`BookingRequest` type in `packages/domain/src/request.ts`). Use the CLI inside
the worker container (Portainer: container → Console, `/bin/sh`):

```bash
whataracket check '<json>'        # show what matches right now (calls ClubSpark once)
whataracket start '<json>'        # start watching; notifies new matching slots once each
whataracket list
whataracket status tue-thu-evenings
whataracket pause|resume|cancel tue-thu-evenings
whataracket update tue-thu-evenings '<json>'
```

Arguments can be the JSON itself or a file path, e.g. under the `/requests`
volume. From another machine, point `TEMPORAL_ADDRESS` at the server's gRPC
port and run `pnpm cli ...` from a checkout after `pnpm build`.

Phase 1 is **notify-only**: `"action": "notify"`. It never logs in or pays.

## Updating

Wait for the "Docker image" workflow to finish on GitHub, then redeploy the
stack (Portainer: "Pull and redeploy"). To roll back, set `WHATARACKET_TAG` to
an earlier `sha-<commit>` and redeploy. Running requests carry on,
because their state lives in Temporal. A change to workflow logic can break
replay of requests already running; if one gets stuck after an update, cancel
it and start it again. The only state lost is which slots were already notified.
