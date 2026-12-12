# OpenBot self-hosted server

Deploys the official OpenBot Linux image ([`ghcr.io/nightly-labs/openbot`](https://github.com/nightly-labs/openbot/pkgs/container/openbot)) as a self-hosted OpenBot server on a Coolify host. Agents, chats, workspaces and provider sign-ins stay on the server, and you reach it from the OpenBot desktop or mobile app, or from `openbot.run/app` with the same account.

OpenBot is made by [Nightly Labs](https://openbot.run/). The image publishes **no web port**: the container only connects out to the OpenBot account and relay services, so this template uses no Coolify domain and no Traefik route.

> The OpenBot source is public under the **PolyForm Noncommercial 1.0.0** license. Hosting it for a company or for other people is commercial use and needs a commercial license. See [Is OpenBot open source?](https://openbot.run/guides/is-openbot-open-source).

## Prerequisites

- A Coolify server with Docker Engine and a 64-bit `linux/amd64` or `linux/arm64` host.
- Enough RAM and disk for the agents you will run. Text work fits in about 2 to 4 GiB; browser and coding agents want 8 GiB or more. The container's memory guard reads the host or container limit.
- An OpenBot account (the email you sign in with) and an AI provider account or API key. The image does not include a model subscription.
- A host that allows user namespaces in containers. Some hosts add AppArmor rules that block them; see [Troubleshooting](#troubleshooting).
- **Tailscale is fine.** The Coolify dashboard can stay tailnet-only, since this template publishes no port and needs no domain. The container only needs outbound HTTPS (image pull, the profile download, and the OpenBot relay).

## Deploy with Coolify

1. Create the resource in Coolify. Leave **Domains** empty: the container serves no web page, and there is no Advanced or Custom Docker Options step. Two ways in:

   - **Git Application (recommended):** create an Application from this repository with the Docker Compose build pack, **Base Directory** `/templates/openbot` and **Docker Compose Location** `/docker-compose.yaml`, then enable **Preserve repository during deployment** under **General > Build pipeline**. The template ships [`seccomp/seccomp.json`](./seccomp/seccomp.json), so the profile file exists in the deployment directory before any container is created and the first deploy cannot race it. Deploy the full file directly.
   - **Pasted Service:** paste [`docker-compose.bootstrap.yaml`](./docker-compose.bootstrap.yaml) and deploy once first. Coolify Services create containers in parallel rather than waiting for the `depends_on` helper, and Docker reads the seccomp profile from the host file when it creates the OpenBot container, so on a first deploy that file must exist beforehand. The bootstrap contains only the `seccomp` helper: it finds the latest OpenBot release, downloads its profile, writes `seccomp/seccomp.json` in the service folder, and exits. Then paste [`docker-compose.yaml`](./docker-compose.yaml) (full file) and deploy again.

2. The `seccomp` helper reruns on the full deploy, refreshes the profile, and OpenBot starts with it applied. A second helper, `seccomp-updater`, then re-checks the latest release every 15 minutes and replaces the profile only when it changed, so the file always matches the release the image tracks. The shipped `seccomp/seccomp.json` is the first-deploy baseline: it is the upstream profile at this template's last update (the profile has been byte-identical across releases so far), and the helpers take over from there.

   The `seccomp` container showing **Exited** after the deploy is normal: it is a one-shot helper, not a long-running service. Coolify paints any non-running container red. The `seccomp-updater` container keeps running and covers the profile.

   There is no version to pin and no checksum to copy: the image uses the `latest` tag, the helpers resolve the latest release themselves, and the downloaded profile's SHA-256 is printed in the helper logs. Nothing in this template needs editing when upstream releases a new version.
3. Sign the server in. Open the service **Terminal** in Coolify, pick the `openbot` container, and run:

   ```sh
   openbot login --name "Coolify server"
   ```

   Enter the email of your OpenBot account and the one-time code. A deploy alone does not sign the server in, and until you do it, the server does not appear in your account. The name must be 6 to 32 characters.
4. Open the OpenBot desktop app or [openbot.run/app](https://openbot.run/app), sign in with the same account, and select **Coolify server** in the server list. Connect a provider there, then create your first agent.

To connect the phone app, run `openbot mobile-connect` in the container terminal and scan the code with the app.

Each deploy reruns the `seccomp` helper, and `seccomp-updater` keeps checking afterwards, so `github.com` and `raw.githubusercontent.com` have to be reachable from the server. The profile is read when the OpenBot container is created, so a changed profile takes effect the next time the container is recreated (a redeploy, or Watchtower's nightly update).

## Persistence and health

- `openbot-data` is the whole server state: `/data/.config/OpenBot/openbot.db`, logs, provider runtimes and browser data, `/data/OpenBot` with agent workspaces, the keyring and its password file, and provider sign-ins. It survives redeploys and image upgrades.
- The volume is part of one container at a time. Do not mount it into a second container.
- The image exposes no HTTP endpoint, so this template has no Compose health check and Coolify cannot use one. The image runs a watchdog: when the main process stops responding for 10 minutes, it exits and the `unless-stopped` policy restarts the container.

## Configuration

No variables are required. The image tracks `latest` and updates itself, see [Upgrades](#upgrades). If you would rather choose your own update moment, set the image tag yourself (for example `ghcr.io/nightly-labs/openbot:0.88.0`) and delete the `seccomp-updater` service: Watchtower then only follows that exact tag, and the one-shot `seccomp` helper still fetches the latest release's profile, which may no longer match your pinned image.

Other options from the upstream image apply as environment variables, for example `OPENBOT_DISPLAY_SIZE=1920x1080` for larger agent screens. Do not add a public port: the only optional port, `OPENBOT_SETUP_PAGE_PORT`, signs in a signed-out server over HTTP and must stay behind a password-protected proxy.

If you share the host with other Coolify services, cap the container with `mem_limit` (for example `mem_limit: 8g`) under the service. The memory guard then queues turns instead of taking memory from the rest of the host.

## Coolify notes

- **No domain, no ports.** Do not attach a Coolify domain or `SERVICE_URL_*` variable. Coolify's proxy has nothing to route to, and the server's own remote access goes out to the OpenBot relay.
- **Tailscale.** Keep the Coolify dashboard on the tailnet if you like. This template does not use Coolify's proxy, so there is no domain, certificate or port to expose on the tailnet, and the container reaches OpenBot through ordinary outbound HTTPS on the host. If the host only reaches the internet through a Tailscale exit node, Docker containers do not follow that route by default; give the host direct outbound access, or the image pull and profile download will fail.
- **Terminal access.** `openbot login`, `openbot status`, `openbot mobile-connect`, `openbot logout` and `openbot name` run inside the container. Coolify's service terminal covers this.
- **Redeploys.** A Coolify redeploy recreates the container with the same named volume. Deleting the Coolify resource leaves the volume on the host, but a new resource gets a new volume name, so copy your data first.
- **Host networking is optional.** On a LAN or Tailscale tailnet, connections can be slow through the bridge network. Adding `network_mode: host` usually fixes that, but it removes the network isolation of the container. Use it only on a host where you trust the other programs.
- **Watchtower and the Docker socket.** The bundled Watchtower service mounts `/var/run/docker.sock`, which gives it root-level control of the host. It only acts on containers labeled `com.centurylinklabs.watchtower.enable=true`, runs daily at midnight, and removes superseded images after an update. Because the image tag is `latest`, Watchtower is what actually delivers new OpenBot releases.

## Upgrades

Upgrades are automatic. Nothing to edit, nothing to redeploy, nothing to do from a particular computer:

1. Upstream publishes a new release. The `seccomp-updater` helper notices within 15 minutes and, if the release changed the seccomp profile, replaces `seccomp/seccomp.json` with the new one. Its log line reads `seccomp updated for vX.Y.Z`.
2. At midnight Watchtower compares the digest of `ghcr.io/nightly-labs/openbot:latest`, pulls the new image, and recreates the `openbot` container. Docker reads the profile file at creation time, so the new container starts with the new release's profile already on disk.
3. The volume is untouched, so agents, chats and sign-ins survive the swap. Check `openbot status` in the container terminal if you want to confirm the version moved.

Two honest caveats:

- **Race window.** If a release lands in the few minutes before midnight and it changed the profile, Watchtower can recreate the container with the previous profile. In practice the profile has been byte-identical across releases (the `0.87.0`, `0.88.0` and `main` copies all hash to the same SHA-256 as of this writing). If OpenBot fails to start after an update, redeploy once from Coolify: the `seccomp` helper refetches the profile and the container starts with it.
- **No automatic downgrade.** A newer OpenBot migrates its database and an older one cannot open it, so Watchtower only ever moves forward. To roll back, restore a compatible backup instead.

The trade-off for never touching this again: `latest` means upstream releases reach your server unreviewed at midnight. Keep a volume backup (see below) and you can always restore.

## Backup and restore

The keyring, its password file and the database must be copied together; workspaces alone are not a complete backup. Stop the container before copying, for example from the Coolify server terminal:

```sh
docker volume ls | grep openbot-data          # find the full volume name
docker stop <openbot-container>
```

Then copy it (replace the volume name with the one above):

```sh
docker run --rm \
  -v <project>_openbot-data:/data:ro \
  -v /root:/backup \
  alpine tar czf /backup/openbot-data.tgz -C /data .
```

Start the container again in Coolify, or with `docker start`. Store the archive away from the server and treat it like the passwords of the account, because the keyring can unlock the data.

To restore, stop OpenBot, put the archive back into an empty volume, and start it with an image at least as new as the one that made the backup.

## Troubleshooting

- **The `seccomp` container is red or exited.** Open its logs. `Exited` alone is expected after a successful deploy. A non-zero exit means the server cannot reach `github.com` or `raw.githubusercontent.com`, or the downloaded file is not a seccomp profile. The `seccomp-updater` log shows the same failures as `seccomp check failed, will retry` and keeps retrying every 15 minutes.
- **The container stops with a message about user namespaces.** The profile was not applied. Check `awk '/Seccomp/{print}' /proc/self/status` in the container terminal: `2` means a filter is active, `0` means it is not. Also check that the host's AppArmor rules allow user namespaces.
- **The server does not appear in the app.** The server is not signed in: run `openbot login` inside the container and use the same account as the app.
- **Agents wait for memory.** `openbot status` shows the ceiling and the level. Give the host more memory or run fewer turns at once.
- **Slow connection on a local network or tailnet.** Try `network_mode: host` as described in [Coolify notes](#coolify-notes).

## References

- [Run OpenBot in Docker](https://github.com/nightly-labs/openbot/blob/main/docs/docker.md)
- [Self-hosted servers](https://github.com/nightly-labs/openbot/blob/main/docs/self-hosted-server.md)
- [Install OpenBot on a VPS](https://openbot.run/guides/install-openbot-vps)
- [Coolify Docker Compose services](https://coolify.io/docs/knowledge-base/docker/compose)
