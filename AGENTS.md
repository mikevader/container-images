# AGENTS.md

Custom Docker images for the homelab cluster, built on `ghcr.io/mikevader/` base images. Shared homelab conventions and the other repos: `~/Developer/projects/k3s-home/AGENTS.md`.

- Each app has: `Dockerfile`, `VERSION` (current version), `PLATFORM` (target arch), `latest-version.sh` (checks upstream), `goss.yaml` (container tests).
- Dockerfiles use `COPY ./apps/<name>/...` paths — images are built from the repo root.
- Base images live in `base/` (alpine, ubuntu variants) and are referenced as `ghcr.io/mikevader/<base>`.
