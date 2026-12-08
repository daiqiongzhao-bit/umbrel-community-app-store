# Daiqiong App Store for umbrelOS

A [Umbrel community app store](https://umbrel.com/support/apps/how-to-add-a-community-app-store) sharing **Juju** — a self-hosted, privacy-focused family planner.

> Community app stores are not reviewed or vetted by the Umbrel team. Add this store only if you trust the developer. All app code is open source at [daiqiongzhao-bit/Juju](https://github.com/daiqiongzhao-bit/Juju) (MIT), and container images are built from source by GitHub Actions and published to GHCR.

## Apps

| App | Version | Description |
|-----|---------|-------------|
| Juju | 0.0.74 | Family planner: calendar, tasks, shopping, meals, budget, health, notes |

## Add this store to your Umbrel

**Via the UI (recommended):**

1. Open the **App Store** from the umbrelOS dock.
2. Click the **three dots** in the top-right corner → **Community App Stores**.
3. Paste this repository's URL and click **Add**:
   ```
   https://github.com/daiqiongzhao-bit/umbrel-community-app-store.git
   ```
4. From the three-dots menu → **Community App Stores** → **Open** next to "Daiqiong", then install **Juju** just like any other app.

Only the Umbrel owner account can add app stores and install apps.

**Via CLI (optional):**

```bash
sudo ~/umbrel/scripts/repo add https://github.com/daiqiongzhao-bit/umbrel-community-app-store.git
sudo ~/umbrel/scripts/repo update
sudo ~/umbrel/scripts/app install daiqiong-juju
```

Open Juju at `http://<your-umbrel-ip>:8184` (or via the app tile). The first account you create becomes the family admin.

## Updates

App versions are published as tags in [daiqiongzhao-bit/Juju](https://github.com/daiqiongzhao-bit/Juju/releases) and images as immutable digests in GHCR. To update:

1. In `daiqiong-juju/docker-compose.yml`, replace the `image:` line's tag and digest with the new release's values.
2. In `daiqiong-juju/umbrel-app.yml`, update `version:` (and optionally `releaseNotes:`).
3. Commit and push. Users will see the update in their Umbrel App Store.

To find the latest digest:

```bash
TOKEN=$(curl -s "https://ghcr.io/token?scope=repository%3Adaiqiongzhao-bit%2Fjuju%3Apull&service=ghcr.io" | jq -r .token)
curl -sI -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.oci.image.index.v1+json" \
  "https://ghcr.io/v2/daiqiongzhao-bit/juju/manifests/<VERSION>" \
  | grep -i docker-content-digest
```

## Repository layout

```
umbrel-app-store.yml          # store id "daiqiong" / display name "Daiqiong"
daiqiong-juju/
  umbrel-app.yml              # manifest (metadata, port, privacy notes)
  docker-compose.yml          # service, digest-pinned image, volumes, secrets
  exports.sh                  # per-install secrets derived from the device seed
  data/app/.gitkeep           # persisted app data mount
  data/backups/.gitkeep       # persisted backups mount
```

The app id is `daiqiong-juju`: community store rules require every app id to start with the store id, hence the prefix.

## Links

- Upstream source: https://github.com/daiqiongzhao-bit/Juju (MIT)
- Intro website: https://daiqiongzhao-bit.github.io/Juju/
- Container images: https://github.com/daiqiongzhao-bit/juju/pkgs/container/juju
- Issues / support: https://github.com/daiqiongzhao-bit/Juju/issues
