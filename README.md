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
- `SCRIBE_LANGUAGES`, `SCRIBE_CAPTIONS` and `SCRIBE_LOG_LEVEL` are described in the [app README](https://github.com/edbfi/bazarr-scribe-adapter#configuration).
- `SCRIBE_CONFIG` optionally points to a TOML file for the automation worker and ElevenLabs keys; see below.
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
    volumes:
      - /path/to/config:/config
      - /path/to/elevenlabs_key:/run/secrets/elevenlabs_key:ro
    healthcheck:
      test: ["CMD", "curl", "-fsS", "-o", "/dev/null", "http://localhost:9000/healthz"]
    stop_grace_period: 35m
```

Put the adapter on the same Docker network as Bazarr and set Bazarr's WhisperAI URL to `http://bazarr-scribe-adapter:9000` with **Pass video name** enabled and Whisper fallback off; no host port is needed. On `docker stop`, Granian gives a running transcription up to 30 minutes to finish; keep `stop_grace_period` above that. Run the operator CLI as the service user; `$video` must be the exact absolute path Bazarr sends:

```sh
docker compose exec bazarr-scribe-adapter s6-setuidgid hotio /app/.venv/bin/python -m bazarr_scribe_adapter.app --language "$language" --arm "$video" "$max_seconds"
```

### Automation

When the `SCRIBE_CONFIG` file lists a `[[bazarr]]` instance, a worker inside the adapter scans its Wanted list. `mode` is `dry-run` (default, log only), `translate` (translate existing subtitles through Bazarr, no paid transcription) or `automatic` (also transcribe, within the required `budget` of audio seconds). Only transcriptions the worker starts in `automatic` mode draw on the budget; any other paid transcription, in any mode, still needs a permit (`--arm`). The file is read once at startup and every path in it is inside the container:

```toml
mode = "automatic"

[budget]
max_seconds = 7200       # per file
daily_seconds = 14400
monthly_seconds = 216000

[[bazarr]]
name = "main"
url = "http://bazarr:6767"
key_file = "/run/secrets/bazarr_key"
targets = ["en", "da", "ur"]   # optional
```

The app README's [Worker scope](https://github.com/edbfi/bazarr-scribe-adapter#worker-scope) and [Translation lifecycle](https://github.com/edbfi/bazarr-scribe-adapter#translation-lifecycle) sections cover the other `[[bazarr]]` keys, such as `max_translations`, and how the worker retries translations through Bazarr. To follow translations in Lingarr, the adapter must reach Lingarr at the address Bazarr uses, or at `lingarr_url`.

Save it as `/config/data/scribe.toml`, add `SCRIBE_CONFIG=/config/data/scribe.toml` and a read-only mount for each `key_file` to the compose file (the TOML and every key file must be readable by `PUID`), then recreate the container with `docker compose up -d`. To write it interactively instead, run the setup wizard in a private terminal:

```sh
docker compose exec bazarr-scribe-adapter s6-setuidgid hotio /app/.venv/bin/python -m bazarr_scribe_adapter.setup
```

After you type `APPLY` the wizard can also change live Bazarr and Lingarr settings; `--check` only previews. Its default path is the current `SCRIBE_CONFIG`, or `/config/data/scribe.toml` when unset. Point `SCRIBE_CONFIG` at the file it writes (a `.new` file beside any existing TOML), then recreate the container.

## Building

Images are built and published by the Hotio workflows in `edbfi/base-image`. `.github/workflows/call-build.yml` runs on every push (except to a branch named `workflows`), builds and smoke-tests (`/status`) linux/amd64 and linux/arm64, then publishes `ghcr.io/edbfi/bazarr-scribe-adapter-docker:<branch>`, `<branch>-<commit>` and `<branch>-<version>` (from `release` also `latest`). `.github/workflows/call-update.yml` runs hourly: it evaluates the `__command` keys in `meta.json` (the latest release tag as `version`, the current `alpinevpn` base image as `upstream_tag_sha`) and commits any change, which triggers a new build.

To build locally, run `./build.sh amd64` or `./build.sh arm64` from the repository root (needs `docker` and `jq`); `./build.sh update` refreshes `meta.json` the way the hourly workflow does.

## License

- Docker packaging: [GPL-3.0 license](LICENSE).
- Application: [AGPL-3.0-or-later source repository](https://github.com/edbfi/bazarr-scribe-adapter).
