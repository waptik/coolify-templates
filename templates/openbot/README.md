# OpenBot self-hosted server

Deploys the official OpenBot Linux image ([`ghcr.io/nightly-labs/openbot`](https://github.com/nightly-labs/openbot/pkgs/container/openbot)) as a self-hosted OpenBot server on a Coolify host. Agents, chats, workspaces and provider sign-ins stay on the server, and you reach it from the OpenBot desktop or mobile app, or from `openbot.run/app` with the same account.

OpenBot is made by [Nightly Labs](https://openbot.run/). The image publishes **no web port**: the container only connects out to the OpenBot account and relay services, so this template uses no Coolify domain and no Traefik route.

> The OpenBot source is public under the **PolyForm Noncommercial 1.0.0** license. Hosting it for a company or for other people is commercial use and needs a commercial license. See [Is OpenBot open source?](https://openbot.run/guides/is-openbot-open-source).

## Prerequisites

- A Coolify server with Docker Engine and a 64-bit `linux/amd64` or `linux/arm64` host.
- Enough RAM and disk for the agents you will run. Text work fits in about 2 to 4 GiB; browser and coding agents want 8 GiB or more. This template caps the `openbot` container at **`mem_limit: 8g`** by default (see [Memory cap](#memory-cap)) — on a smaller host lower the cap before the first deploy, and leave headroom for Coolify itself and the other services on the host. The container's memory guard reads the host or container limit and queues turns instead of taking memory from the rest of the host.
- An OpenBot account (the email you sign in with) and an AI provider account or API key. The image does not include a model subscription.
- A host that allows user namespaces in containers. Some hosts add AppArmor rules that block them; see [Troubleshooting](#troubleshooting).
- **Tailscale is fine.** The Coolify dashboard can stay tailnet-only, since this template publishes no port and needs no domain. The container only needs outbound HTTPS (image pull, the profile download, and the OpenBot relay).

## Deploy with Coolify

Leave **Domains** empty in every path below: the container serves no web page, there is no Traefik route, and there is no Advanced or Custom Docker Options step. Two ways in:

### Option A: Git Application (recommended)

The Application tracks this repository, so a redeploy always uses the files exactly as committed here, including the shipped seccomp profile. This is the path the rest of this README assumes.

1. In Coolify, open the **Project** and **Environment** where the server should live, then click **+ New > Application**.
2. Choose **Public Repository** (or **GitHub App** if you have connected GitHub to Coolify).
3. Enter this repository and confirm it, then set the fields exactly as follows, and click **Continue** / **Save**:

   | Setting | Value |
   |---|---|
   | Repository | `https://github.com/waptik/coolify-templates` |
   | Branch | `main` |
   | Build strategy / Build pack | `Docker Compose` |
   | Base Directory | `/templates/openbot` |
   | Docker Compose Location | `/docker-compose.yaml` |
   | Domains | *(leave empty)* |

4. **Before the first deploy**, open the new Application's **General > Build pipeline** settings (on newer Coolify versions: **Settings > Build pipeline**), turn **Preserve repository during deployment** on, and save. This step is not optional for this template:
   - The repo ships [`seccomp/seccomp.json`](./seccomp/seccomp.json), and Docker reads that file from the host when it creates the `openbot` container.
   - With Preserve on, Coolify copies the whole template folder, profile included, into the deployment directory before any container is created, so the profile always exists in time. No start order can race it.
   - With Preserve off, the shipped file never reaches the deployment directory and the first deploy fails with `opening seccomp profile ... no such file or directory`. (A second deploy then usually works, because the `seccomp` helper has written the file by then — but do not rely on that.)
5. Click **Deploy** and watch the result:
   - Images are pulled (`ghcr.io/nightly-labs/openbot:latest`, `curlimages/curl`, `nickfedor/watchtower`).
   - The `seccomp` helper prints `latest release vX.Y.Z` and a SHA-256 line, refreshes `seccomp/seccomp.json`, and exits. Afterwards it shows as **Exited** and Coolify paints it red — that is normal for a one-shot helper that finished successfully.
   - `seccomp-updater` and `watchtower` show **Running**, and `openbot` shows **Running**.
6. Sign the server in (next section, step 1).

### Option B: Pasted Docker Compose Service

Use this only if you cannot or do not want to create a Git Application. A pasted Service has no Git source in Coolify, so it never receives repo files or template fixes on its own — you re-paste [`docker-compose.yaml`](./docker-compose.yaml) by hand whenever this template changes. To move an existing pasted Service to a Git Application later, follow [Migrate from a pasted Docker Compose Service to a Git Application](#migrate-from-a-pasted-docker-compose-service-to-a-git-application).

1. In Coolify, open the **Project** and **Environment**, click **+ New > Docker Compose** (a Service with a pasted compose file; wording varies slightly by Coolify version), and leave **Domains** empty.
2. Open [`docker-compose.bootstrap.yaml`](./docker-compose.bootstrap.yaml) in this repo, copy the whole file, paste it into Coolify's **Edit Compose File**, and save.
3. Click **Deploy**. This bootstrap file contains only the `seccomp` helper. It has one job: find the latest OpenBot release, download its seccomp profile, write `seccomp/seccomp.json` in the service folder on the host, and exit. Wait until the deploy finishes and the helper has exited cleanly.
   - Why bootstrap at all: Coolify Services create containers in parallel rather than waiting for the `depends_on` helper, and Docker reads the seccomp profile from the host file when it creates the `openbot` container. On a first deploy that file must therefore exist *before* the full stack is deployed, and only an earlier, completed deploy can guarantee that.
   - If you deploy the full file first anyway, `openbot` fails with `opening seccomp profile (./seccomp/seccomp.json) failed: ... no such file or directory`. Recover by deploying the bootstrap file once, then the full file.
4. Open [`docker-compose.yaml`](./docker-compose.yaml) in this repo, copy the whole file, paste it over the bootstrap in **Edit Compose File**, save, and click **Deploy** again. Now that the profile file already exists on the host, the full stack (`seccomp`, `seccomp-updater`, `watchtower`, `openbot`) starts regardless of container order.
5. Sign the server in (next section, step 1).

### After either deploy path

1. Sign the server in. A deploy alone does not sign the server in, and until you do this the server does not appear in your account:
   1. Open the resource's **Terminal** in Coolify and pick the `openbot` container.
   2. Run:

      ```sh
      openbot login --name "Coolify server"
      ```

   3. Enter the email of your OpenBot account and the one-time code sent to it. The name must be 6 to 32 characters; `Coolify server` is only a suggestion — pick any name you will recognise in the server list.
2. Open the OpenBot desktop app or [openbot.run/app](https://openbot.run/app), sign in with the **same account**, and select your new server (for example **Coolify server**) in the server list.
3. Connect an AI provider there (API key or provider sign-in), then create your first agent.
4. Optionally connect the phone app: run `openbot mobile-connect` in the same container terminal and scan the code with the app.

Worth knowing after a successful deploy:

- The `seccomp` helper reruns on every full deploy and refreshes the profile, and `seccomp-updater` then re-checks the latest release every 15 minutes and replaces the profile only when it changed, so the file always matches the release the image tracks. The shipped `seccomp/seccomp.json` is only the first-deploy baseline: it is the upstream profile at this template's last update (byte-identical across releases so far), and the helpers take over from there.
- There is no version to pin and no checksum to copy: the image uses the `latest` tag, the helpers resolve the latest release themselves, and the downloaded profile's SHA-256 is printed in the helper logs. Nothing in this template needs editing when upstream releases a new version.
- `github.com` and `raw.githubusercontent.com` have to be reachable from the server. The profile is read when the `openbot` container is created, so a changed profile takes effect the next time the container is recreated (a redeploy, or Watchtower's nightly update).

## Migrate from a pasted Docker Compose Service to a Git Application

If you first deployed this template by pasting the compose file into a Coolify Service (Option B above), you cannot convert that Service in place: it has no Git source, no repository files, and no **Preserve repository** behaviour. Instead, create a Git Application beside it, copy your data across once, and retire the old Service. The template then stays clean and every future template fix reaches you by redeploying the Git Application.

End state: the Git Application owns its own fresh `openbot-data` volume, your agents/chats/sign-ins were carried over by a one-time volume copy, and rollback stays possible throughout because the copy reads from the old volume and never writes to it.

**Hard rules**

- **Never run both resources at once on the data.** The database and keyring must belong to one container at a time. Stop the old Service before copying, and keep the new Application stopped until the copy is done.
- Do not point the new Application at the old volume with an `external: true` volume. That would work, but the old volume's real name is specific to your server, so it cannot go into this public template, and every future template update would have to be landed in your personal copy first. Copy once instead (below).
- When deleting the old Service at the end, leave any **"Permanently delete all volumes associated with this resource"** option **unticked** until you are sure; Coolify selects volume deletion by default in some versions.

### Step 1: Create the Git Application

Follow [Option A](#option-a-git-application-recommended) above exactly: same Project and Environment as the old Service, repository `https://github.com/waptik/coolify-templates`, branch `main`, build strategy `Docker Compose`, **Base Directory** `/templates/openbot`, **Docker Compose Location** `/docker-compose.yaml`, Domains empty, and **Preserve repository during deployment** turned on and saved *before* the first deploy.

### Step 2: First deploy of the new Application (creates its volume)

1. Click **Deploy** on the new Application and let it finish.
2. Verify the stack starts: `seccomp` exited cleanly, `seccomp-updater` and `watchtower` running, `openbot` running. The `seccomp` log should print `latest release vX.Y.Z`.
3. **Do not sign in** if the new instance comes up empty, and do not create agents in it yet. This deploy exists only to create the new Application's own empty `openbot-data` volume and prove the stack starts.
4. **Stop the new Application** again. It must not write to its volume during the copy.

Because the shipped `seccomp/seccomp.json` plus Preserve on make the profile exist before any container is created, there is no bootstrap step and no first-deploy race on this path. If the first deploy nevertheless fails with the seccomp profile missing, check that Preserve is really on, then deploy once more — by then the `seccomp` helper has written the file into the deployment directory.

### Step 3: Stop everything and open the host terminal

1. Make sure the new Git Application is stopped.
2. Stop the old pasted Service. If this chat/agent is running from that old Service, it goes offline now; that is expected.
3. Open the **host** terminal: **Servers > your server > Terminal** (the terminal button on the server page). This is the host shell, not the Service's sidebar Terminal.

### Step 4: Identify the two volumes

```sh
docker volume ls | grep openbot-data
```

- **Old volume:** its name contains the old Service's resource ID.
- **New volume:** its name contains the new Application's resource ID.
- Cross-check both names on each resource's **Persistent Storage** page in Coolify before copying. Do not guess from memory — copying the wrong pair either fails harmlessly or, worse, overwrites data you meant to keep. Write both names down; they are used as `<OLD>` and `<NEW>` below.

### Step 5: Backup the old volume, then copy it into the new volume

```sh
mkdir -p /root/backups
docker run --rm -v <OLD>:/src:ro -v /root:/bak alpine \
  tar czf /bak/openbot-pre-migration.tgz -C /src .
```

Replace `<OLD>` with the exact old volume name from Step 4. This treats the backup like passwords (see [Backup and restore](#backup-and-restore)).

Then copy old into new:

```sh
docker run --rm -v <OLD>:/src:ro -v <NEW>:/dst alpine \
  sh -c 'cd /src && tar cf - . | (cd /dst && tar xpf -)'
```

Replace `<OLD>` and `<NEW>` with the exact names from Step 4. The old volume is mounted read-only (`:ro`), so a mistake here cannot damage the source.

### Step 6: Start the new Application and verify

1. **Deploy** (or Start) the new Git Application.
2. Check the runtime logs: `seccomp` exited cleanly, `seccomp-updater` and `watchtower` running, `openbot` running and staying up.
3. Open the OpenBot app, sign in with the same account, and select your server. Confirm your agents, chats and provider sign-ins survived, and send a test message — the migrated server should answer from the copied workspace.
4. If it asks for sign-in, or the server shown is empty: open the new Application's **Terminal**, pick the `openbot` container, and run:

   ```sh
   openbot login --name "Coolify server"
   ```

   Complete the email code. If two servers with the same name appear in the list, pick the new one and ignore the old.
5. (Optional) Connect the phone app again: `openbot mobile-connect` in the `openbot` container terminal, then scan the code.

### Step 7: Retire the old Service, carefully

1. Only after Step 6 passes, delete the old pasted Service.
2. If Coolify offers **"Permanently delete all volumes associated with this resource"**, leave it **unticked**. The old volume staying on the host costs disk space only and is your rollback until you remove it manually later.
3. Copy `/root/backups/openbot-pre-migration.tgz` somewhere off-server when convenient.

**Rollback:** if the new Application misbehaves, stop it and start the old Service again. Its volume was never written to during the migration, because the copy mounted it read-only.

From here on, redeploys and Watchtower handle updates automatically; there is nothing left to paste by hand.

## Persistence and health

- `openbot-data` is the whole server state: `/data/.config/OpenBot/openbot.db`, logs, provider runtimes and browser data, `/data/OpenBot` with agent workspaces, the keyring and its password file, and provider sign-ins. It survives redeploys and image upgrades.
- The volume is part of one container at a time. Do not mount it into a second container, and do not run two OpenBot resources against copies of it at the same time.
- A Coolify redeploy recreates the container with the same named volume. Deleting the Coolify resource leaves the volume on the host, but a new resource gets a new volume name, so copy your data first (see [Migrate](#migrate-from-a-pasted-docker-compose-service-to-a-git-application) for the volume-to-volume copy commands).
- The image exposes no HTTP endpoint, so this template has no Compose health check and Coolify cannot use one. The image runs a watchdog: when the main process stops responding for 10 minutes, it exits and the `unless-stopped` policy restarts the container.

## Configuration

No variables are required. The image tracks `latest` and updates itself, see [Upgrades](#upgrades).

If you would rather choose your own update moment, set the image tag yourself (for example `ghcr.io/nightly-labs/openbot:0.88.0`) and delete the `seccomp-updater` service: Watchtower then only follows that exact tag, and the one-shot `seccomp` helper still fetches the latest release's profile, which may no longer match your pinned image.

Other options from the upstream image apply as environment variables, for example `OPENBOT_DISPLAY_SIZE=1920x1080` for larger agent screens. Do not add a public port: the only optional port, `OPENBOT_SETUP_PAGE_PORT`, signs in a signed-out server over HTTP and must stay behind a password-protected proxy.

### Memory cap

The `openbot` service ships with a hard cap, `mem_limit: 8g`, so one runaway agent cannot take the whole host from Coolify and its other services. OpenBot's memory guard reads this limit and queues turns when it fills, instead of the host swapping or the kernel killing containers at random. The cap applies only to the `openbot` container; the tiny `seccomp`, `seccomp-updater` and `watchtower` helpers are not capped.

How to change it:

1. Pick a value that fits both your workload and your host. Leave headroom for Coolify itself, the helpers, and any other services on the host — a cap larger than the host's RAM does not create RAM, it only makes the memory guard overestimate what is available.

   | Host RAM (example) | Suggested cap | Workload |
   |---|---|---|
   | 4 GiB | `mem_limit: 2g` to `4g` | Text-only agents |
   | 8 GiB | `mem_limit: 4g` | Text, light browser work |
   | 16 GiB+ | `mem_limit: 8g` (default) or more | Browser and coding agents |

2. Apply it according to how you deployed:
   - **Pasted Service:** edit `mem_limit` under the `openbot` service in the pasted compose (**Edit Compose File**), save, and redeploy.
   - **Git Application:** edit `mem_limit` in `templates/openbot/docker-compose.yaml` in your fork/branch of this repo (or in this repo, for maintainers), push, and redeploy the Application. Editing the compose only inside Coolify is not enough here — the next redeploy from Git overwrites it. If you only need a temporary change on a Git Application, make it in Coolify for the one deploy, then land the same change in Git.
3. Redeploy. The cap is set when Docker creates the container, so it takes effect on the recreate that the redeploy (or Watchtower's nightly recreate, if you changed it in Git and pushed) performs. Confirm with `openbot status` in the container terminal, which shows the ceiling the guard is using.
4. To remove the cap entirely, delete the `mem_limit: 8g` line. The container then uses all host memory and the guard falls back to the host total — only sensible on a dedicated host that runs nothing else.

If agents start waiting for memory, raise the cap (if the host has RAM to spare) or run fewer turns at once; see [Troubleshooting](#troubleshooting).

## Coolify notes

- **No domain, no ports.** Do not attach a Coolify domain or `SERVICE_URL_*` variable. Coolify's proxy has nothing to route to, and the server's own remote access goes out to the OpenBot relay.
- **Tailscale.** Keep the Coolify dashboard on the tailnet if you like. This template does not use Coolify's proxy, so there is no domain, certificate or port to expose on the tailnet, and the container reaches OpenBot through ordinary outbound HTTPS on the host. If the host only reaches the internet through a Tailscale exit node, Docker containers do not follow that route by default; give the host direct outbound access, or the image pull and profile download will fail.
- **Terminal access.** `openbot login`, `openbot status`, `openbot mobile-connect`, `openbot logout` and `openbot name` run inside the container. Coolify's service terminal covers this.
- **Redeploys.** A Coolify redeploy recreates the container with the same named volume. Deleting the Coolify resource leaves the volume on the host, but a new resource gets a new volume name, so copy your data first.
- **Host networking is optional.** On a LAN or Tailscale tailnet, connections can be slow through the bridge network. Adding `network_mode: host` usually fixes that, but it removes the network isolation of the container. Use it only on a host where you trust the other programs. Add it under the `openbot` service (for a Git Application, in the repo file; for a pasted Service, in the pasted compose) and redeploy.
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

The keyring, its password file and the database must be copied together; workspaces alone are not a complete backup. Treat the archive like the passwords of the account, because the keyring can unlock the data.

### Backup

1. Stop the `openbot` container first, so the database is not copied mid-write. Either stop the resource in Coolify, or from the Coolify **server terminal** (host shell, **Servers > your server > Terminal**):

   ```sh
   docker volume ls | grep openbot-data          # find the full volume name
   docker stop <openbot-container>
   ```

2. Copy the whole volume into an archive (replace the volume name with the one above):

   ```sh
   docker run --rm \
     -v <volume-name>:/data:ro \
     -v /root:/backup \
     alpine tar czf /backup/openbot-data.tgz -C /data .
   ```

3. Start the container again in Coolify, or with `docker start <openbot-container>`.
4. Store `/root/openbot-data.tgz` (adjust the path if you changed the mount above) away from the server.

### Restore

1. Stop OpenBot so nothing writes to the target volume.
2. Put the archive back into an **empty** `openbot-data` volume:

   ```sh
   docker volume ls | grep openbot-data
   docker run --rm -v <volume-name>:/data -v /root:/backup alpine \
     sh -c 'cd /data && tar xzf /backup/openbot-data.tgz'
   ```

3. Start the resource with an image at least as new as the one that made the backup — a newer OpenBot migrates its database forward and an older one cannot open it.

## Troubleshooting

- **The `seccomp` container is red or exited.** Open its logs. `Exited` alone is expected after a successful deploy. A non-zero exit means the server cannot reach `github.com` or `raw.githubusercontent.com`, or the downloaded file is not a seccomp profile. The `seccomp-updater` log shows the same failures as `seccomp check failed, will retry` and keeps retrying every 15 minutes. Fix outbound HTTPS first; no redeploy trick helps until the helpers can download.
- **`opening seccomp profile ... no such file or directory` on deploy.** The profile file did not exist when Docker created the `openbot` container. On a Git Application: turn **Preserve repository during deployment** on, save, and deploy again. On a pasted Service: deploy [`docker-compose.bootstrap.yaml`](./docker-compose.bootstrap.yaml) once first, then the full file (see [Option B](#option-b-pasted-docker-compose-service)). Also check the deploy log for `The "TAG" variable is not set` warnings — those mean the compose was pasted with single `$TAG` instead of the escaped `$$TAG` in this repo, so Compose blanked the shell variables before the helpers ran; re-copy the file from this repo.
- **The container stops with a message about user namespaces.** The profile was not applied. Check `awk '/Seccomp/{print}' /proc/self/status` in the container terminal: `2` means a filter is active, `0` means it is not. Also check that the host's AppArmor rules allow user namespaces.
- **The server does not appear in the app.** The server is not signed in: run `openbot login` inside the container and use the same account as the app.
- **Agents wait for memory, or the container keeps restarting.** Check `openbot status` in the container terminal — it shows the ceiling (the `mem_limit` from this template, 8g by default) and the current level. If the container is being OOM-killed it will show as exited/restarting in Coolify and the host log carries the kill. Raise `mem_limit` if the host has RAM to spare (see [Memory cap](#memory-cap)), lower it if OpenBot is starving Coolify itself, and run fewer heavy turns at once on small hosts.
- **Slow connection on a local network or tailnet.** Try `network_mode: host` as described in [Coolify notes](#coolify-notes).

## References

- [Run OpenBot in Docker](https://github.com/nightly-labs/openbot/blob/main/docs/docker.md)
- [Self-hosted servers](https://github.com/nightly-labs/openbot/blob/main/docs/self-hosted-server.md)
- [Install OpenBot on a VPS](https://openbot.run/guides/install-openbot-vps)
- [Coolify Docker Compose services](https://coolify.io/docs/knowledge-base/docker/compose)
