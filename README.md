<p align="center">
  <img src="docs/assets/bazarr-scribe-adapter-docker-logo.svg" alt="bazarr-scribe-adapter-docker logo" width="160" height="160">
</p>

<h1 align="center">bazarr-scribe-adapter-docker</h1>

<p align="center"><strong>Multi-architecture Docker packaging for Bazarr Scribe Adapter</strong></p>

<p align="center">
  <a href="https://github.com/edbfi/bazarr-scribe-adapter-docker/blob/release/LICENSE" title="Docker packaging license; the application is licensed separately">
    <img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=flat" alt="Docker packaging license: GPL-3.0">
  </a>
  <a href="https://github.com/moby/moby" title="Moby source, the open-source foundation of Docker Engine">
    <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&amp;logo=docker&amp;logoColor=white" alt="Docker">
  </a>
  <a href="https://git.savannah.gnu.org/cgit/bash.git/" title="GNU Bash source">
    <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat&amp;logo=gnubash&amp;logoColor=white" alt="Bash">
  </a>
  <a href="https://github.com/edbfi/bazarr-scribe-adapter-docker/actions/workflows/call-build.yml?query=branch%3Arelease"><img src="https://img.shields.io/github/actions/workflow/status/edbfi/bazarr-scribe-adapter-docker/call-build.yml?branch=release&amp;event=push&amp;label=CI&amp;style=flat" alt="CI"></a>
</p>

Docker packaging for [Bazarr Scribe Adapter](https://github.com/edbfi/bazarr-scribe-adapter).

The `release` branch builds the latest Bazarr Scribe Adapter release tag. The `nightly` branch builds the latest commit on `main`; do not treat a nightly image as a stable release.

## Releases

The release channel follows the app's latest published, non-prerelease GitHub Release with a plain `X.Y.Z` tag (release titles may say `v`). Publish only an owner-approved, tested commit from `main`; never move a published tag. A bare tag does not publish anything.

## Environment Variables

- `PUID`, `PGID`, `UMASK` and `TZ` work as on every Hotio image; the app runs as `PUID:PGID`.
- `SCRIBE_LANGUAGES` and `SCRIBE_CAPTIONS` are described in the [app README](https://github.com/edbfi/bazarr-scribe-adapter#configuration).
- The ElevenLabs key is a file mounted read-only at `/run/secrets/elevenlabs_key`, readable by `PUID`.
- State lives in `/config/data` (mode 0700). Keep it: it holds the ledger, cache and saved responses.

```yaml
services:
  bazarr-scribe-adapter:
    image: ghcr.io/edbfi/bazarr-scribe-adapter-docker:release
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - SCRIBE_LANGUAGES=en:eng,da:dan,ur:urd,tr:tur
      - SCRIBE_CAPTIONS=false
    volumes:
      - /path/to/config:/config
      - /path/to/elevenlabs_key:/run/secrets/elevenlabs_key:ro
    healthcheck:
      test: ["CMD", "curl", "-fsS", "-o", "/dev/null", "http://localhost:9000/healthz"]
    stop_grace_period: 35m
```

Put the adapter on the same Docker network as Bazarr and set Bazarr's WhisperAI URL to `http://bazarr-scribe-adapter:9000`; no host port is needed. `stop_grace_period` bounds how long a stop waits for a running transcription to finish. Run the operator CLI as the service user; `$video` must be the exact absolute path Bazarr sends:

```sh
docker compose exec bazarr-scribe-adapter s6-setuidgid hotio /app/.venv/bin/python -m bazarr_scribe_adapter.app --language "$language" --arm "$video" "$max_seconds"
```

## Building

Images are built and published by the Hotio workflows in `edbfi/base-image`. `.github/workflows/call-build.yml` runs on every push (except to a branch named `workflows`), builds and smoke-tests (`/status`) linux/amd64 and linux/arm64, then publishes `ghcr.io/edbfi/bazarr-scribe-adapter-docker:<branch>`, `<branch>-<commit>` and `<branch>-<version>` (from `release` also `latest`). `.github/workflows/call-update.yml` runs hourly: it evaluates the `__command` keys in `meta.json` (the latest release tag as `version`, the current `alpinevpn` base image as `upstream_tag_sha`) and commits any change, which triggers a new build.

To build locally, run `./build.sh amd64` or `./build.sh arm64` from the repository root (needs `docker` and `jq`); `./build.sh update` refreshes `meta.json` the way the hourly workflow does.

## License

- Docker packaging: [GPL-3.0 license](LICENSE).
- Application: [AGPL-3.0-or-later source repository](https://github.com/edbfi/bazarr-scribe-adapter).

`.gitattributes`, `.gitignore`, `build.sh`, `packages.txt`, `meta.json`, both Dockerfiles, `.github/workflows/call-build.yml`, `.github/workflows/call-update.yml` and the s6 `type`, `up`, `dependencies.d/*` and `run` files derive from [hotio/qbittorrent](https://github.com/hotio/qbittorrent) and are GPL-3.0. edbfi modified `meta.json`, both Dockerfiles, `call-build.yml`, `call-update.yml`, `init-setup-app/run` and `service-bazarr-scribe-adapter/run` in 2026-12.
