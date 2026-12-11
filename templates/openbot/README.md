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

1. Create a **Docker Compose** service in Coolify and paste [`docker-compose.yaml`](./docker-compose.yaml). Leave **Domains** empty: the container serves no web page, and there is no Advanced or Custom Docker Options step.
2. Deploy. A short-lived `seccomp` container downloads the profile of the pinned release, checks its SHA-256, writes `seccomp/seccomp.json` in the service folder, and exits. OpenBot starts after it, with the profile applied.

   The `seccomp` container showing **Exited** after the deploy is normal: it is a one-shot helper, not a long-running service. Coolify paints any non-running container red.
3. Sign the server in. Open the service **Terminal** in Coolify, pick the `openbot` container, and run:

   ```sh
   openbot login --name "Coolify server"
   ```

   Enter the email of your OpenBot account and the one-time code. A deploy alone does not sign the server in, and until you do it, the server does not appear in your account. The name must be 6 to 32 characters.
4. Open the OpenBot desktop app or [openbot.run/app](https://openbot.run/app), sign in with the same account, and select **Coolify server** in the server list. Connect a provider there, then create your first agent.

To connect the phone app, run `openbot mobile-connect` in the container terminal and scan the code with the app.

Each deploy reruns the `seccomp` helper and rewrites the profile, so `raw.githubusercontent.com` has to be reachable from the server. The profile is read when the OpenBot container is created, so a changed profile takes effect on the same deploy.

## Persistence and health

- `openbot-data` is the whole server state: `/data/.config/OpenBot/openbot.db`, logs, provider runtimes and browser data, `/data/OpenBot` with agent workspaces, the keyring and its password file, and provider sign-ins. It survives redeploys and image upgrades.
- The volume is part of one container at a time. Do not mount it into a second container.
- The image exposes no HTTP endpoint, so this template has no Compose health check and Coolify cannot use one. The image runs a watchdog: when the main process stops responding for 10 minutes, it exits and the `unless-stopped` policy restarts the container.

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `OPENBOT_VERSION` | `0.87.0` | Image tag, and the release tag of the seccomp profile. Pin a release so upgrades happen when you choose. |

The SHA-256 in the `seccomp` helper is the checksum of the 0.87.0 profile. When you change `OPENBOT_VERSION`, update that checksum too, or the deploy stops at the checksum check.

Other options from the upstream image apply as environment variables, for example `OPENBOT_DISPLAY_SIZE=1920x1080` for larger agent screens. Do not add a public port: the only optional port, `OPENBOT_SETUP_PAGE_PORT`, signs in a signed-out server over HTTP and must stay behind a password-protected proxy.

If you share the host with other Coolify services, cap the container with `mem_limit` (for example `mem_limit: 8g`) under the service. The memory guard then queues turns instead of taking memory from the rest of the host.

## Coolify notes

- **No domain, no ports.** Do not attach a Coolify domain or `SERVICE_URL_*` variable. Coolify's proxy has nothing to route to, and the server's own remote access goes out to the OpenBot relay.
- **Tailscale.** Keep the Coolify dashboard on the tailnet if you like. This template does not use Coolify's proxy, so there is no domain, certificate or port to expose on the tailnet, and the container reaches OpenBot through ordinary outbound HTTPS on the host. If the host only reaches the internet through a Tailscale exit node, Docker containers do not follow that route by default; give the host direct outbound access, or the image pull and profile download will fail.
- **Terminal access.** `openbot login`, `openbot status`, `openbot mobile-connect`, `openbot logout` and `openbot name` run inside the container. Coolify's service terminal covers this.
- **Redeploys.** A Coolify redeploy recreates the container with the same named volume. Deleting the Coolify resource leaves the volume on the host, but a new resource gets a new volume name, so copy your data first.
- **Host networking is optional.** On a LAN or Tailscale tailnet, connections can be slow through the bridge network. Adding `network_mode: host` usually fixes that, but it removes the network isolation of the container. Use it only on a host where you trust the other programs.
- **Watchtower and the Docker socket.** The bundled Watchtower service mounts `/var/run/docker.sock`, which gives it root-level control of the host. It only acts on containers labeled `com.centurylinklabs.watchtower.enable=true`, runs daily at midnight, and removes superseded images after an update. The pinned `OPENBOT_VERSION` tag normally leaves it with nothing to do.

## Upgrades

OpenBot does not update itself in a container: a new image replaces it.

The template includes the repository's standard Watchtower service, which checks labeled images daily at midnight. The image tag is pinned, so in normal operation Watchtower finds no new image and changes nothing. It must not jump releases on its own: the `seccomp` profile is downloaded for one release, and a newer image can expect a newer profile. Upgrade through a Coolify redeploy instead, so the helper fetches the matching profile.

1. Set `OPENBOT_VERSION` to a newer release (see the [releases](https://github.com/nightly-labs/openbot/releases)) and update the SHA-256 in the `seccomp` helper for that release.
2. Back up the volume first, see below.
3. Redeploy. The helper fetches the matching profile, then OpenBot starts. Check `openbot status` in the container terminal and the deployment logs.

Do not go back to an older tag: a newer OpenBot migrates its database and an older one cannot open it. To roll back, restore a compatible backup instead.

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

- **The `seccomp` container is red or exited.** Open its logs. `Exited` alone is expected after a successful deploy. A non-zero exit means the checksum does not match the pinned release, or the server cannot reach `raw.githubusercontent.com`.
- **The container stops with a message about user namespaces.** The profile was not applied. Check `awk '/Seccomp/{print}' /proc/self/status` in the container terminal: `2` means a filter is active, `0` means it is not. Also check that the host's AppArmor rules allow user namespaces.
- **The server does not appear in the app.** The server is not signed in: run `openbot login` inside the container and use the same account as the app.
- **Agents wait for memory.** `openbot status` shows the ceiling and the level. Give the host more memory or run fewer turns at once.
- **Slow connection on a local network or tailnet.** Try `network_mode: host` as described in [Coolify notes](#coolify-notes).

## References

- [Run OpenBot in Docker](https://github.com/nightly-labs/openbot/blob/main/docs/docker.md)
- [Self-hosted servers](https://github.com/nightly-labs/openbot/blob/main/docs/self-hosted-server.md)
- [Install OpenBot on a VPS](https://openbot.run/guides/install-openbot-vps)
- [Coolify Docker Compose services](https://coolify.io/docs/knowledge-base/docker/compose)
