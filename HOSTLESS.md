# Deploy AnGe-Panel on Hostless

This deployment profile is intended for a **private, personal or internal self-hosted instance**. The upstream project is proprietary; do not redistribute a modified image, offer it as a paid hosted service, or remove its notices. See `LICENSE` and obtain the author's written permission for commercial hosting or redistribution.

## What this profile changes

- Uses the upstream Dockerfile and official release binary.
- Maps Hostless's runtime `PORT` to AnGe-Panel's documented `-port` option and binds to `0.0.0.0`.
- Uses the attached persistent disk at `/data` through the documented `-data-dir` option.
- Avoids creating symlinks under `/app`, because Hostless keeps the image filesystem read-only.
- Limits the app to one replica because its data is stored locally in SQLite and on one attached disk.

## Hostless setup

1. Create a **private fork** of this repository in your Git provider and connect that repository to Hostless. Keep the repository private; do not publish a repackaged image.
2. Create an **App**, not a Static Site. Select Docker as the build system, or let `hostless.yaml` select it. Keep the working directory at the repository root.
3. Ensure the app uses `hostless.yaml` from the repository root. It selects `Dockerfile`, one replica, and a TCP health check. In the app's port settings, set **container port to `3005`** (the port exposed by the upstream Dockerfile); Hostless will provide that value through `PORT`.
4. Attach one persistent disk to the app with mount path **`/data`**. Start with 1 GiB and increase it if your uploads or assets need more space. The disk is required: the root filesystem is read-only and data outside the disk does not persist.
5. Do not override `PORT`, `HOST`, `ANGE_PORT`, or `ANGE_DATA_DIR` unless you intentionally change the storage layout. Hostless supplies `PORT`; the entrypoint maps it to AnGe-Panel's `-port` flag and forces `-host 0.0.0.0`.
6. Deploy and open the generated HTTPS URL. On first startup, the entrypoint seeds the empty `/data/conf`, `/data/database`, and `/data/uploads` directories from the official image, then starts the app with `-data-dir /data`.

## Important operational notes

- Keep `max_replicas: 1`; do not enable autoscaling or multiple replicas with the local SQLite database and a single disk.
- Back up `/data` regularly. A deployment rollback restores the image, not the contents of the disk.
- The app's built-in upgrade feature is designed for its supported Docker/Linux/OpenWrt environments. On Hostless, update by deploying a new upstream release through the repository's Docker build and verify the persistent `/data` contents afterward.
- Hostless's default TCP health check verifies that the app accepts connections. It does not verify database integrity or login functionality.
- This profile does not deploy the browser extension; install the extension separately from the official Chrome Web Store if needed.

## Troubleshooting

- **Read-only filesystem:** confirm the disk is attached at exactly `/data` and that `ANGE_DATA_DIR` is not set to another path.
- **Port or health-check failure:** confirm Hostless is supplying `PORT` and that no custom start command bypasses `/entrypoint.sh`.
- **Data reset after redeploy:** confirm the persistent disk is still attached at `/data`; do not use ephemeral `/tmp` or `/root` for the data directory.
