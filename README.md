<p align="center">
  <img src="docs/assets/bazarr-scribe-adapter-docker-logo.svg" alt="bazarr-scribe-adapter logo" width="160" height="160">
</p>

<h1 align="center">bazarr-scribe-adapter-docker</h1>

<p align="center"><strong>Docker image for Bazarr Scribe Adapter</strong></p>

<p align="center">
  <a href="https://github.com/edbfi/bazarr-scribe-adapter-docker/actions/workflows/call-build.yml?query=branch%3Arelease"><img src="https://img.shields.io/github/actions/workflow/status/edbfi/bazarr-scribe-adapter-docker/call-build.yml?branch=release&amp;event=push&amp;label=CI&amp;style=flat" alt="CI on release"></a>
  <a href="https://github.com/moby/moby" title="Moby source"><img src="https://img.shields.io/badge/Docker-2496ED?style=flat&amp;logo=docker&amp;logoColor=white" alt="Docker"></a>
  <a href="https://github.com/edbfi/bazarr-scribe-adapter"><img src="https://img.shields.io/badge/Bazarr_Scribe_Adapter-3E8F8D?style=flat" alt="Bazarr Scribe Adapter"></a>
  <br>
  <a href="https://github.com/edbfi/bazarr-scribe-adapter-docker/blob/release/LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue?style=flat" alt="Docker packaging license: GPL-3.0"></a>
  <a href="https://github.com/edbfi/bazarr-scribe-adapter/releases/latest"><img src="https://img.shields.io/github/v/release/edbfi/bazarr-scribe-adapter?sort=semver&amp;style=flat&amp;color=blue" alt="Latest app release"></a>
</p>

[Bazarr Scribe Adapter](https://github.com/edbfi/bazarr-scribe-adapter) lets Bazarr get missing subtitles transcribed by ElevenLabs Scribe. To set it up, follow its [quick start](https://github.com/edbfi/bazarr-scribe-adapter#quick-start).

> [!WARNING]
> ElevenLabs charges for transcription, and the audio leaves your server. See [privacy and cost](https://github.com/edbfi/bazarr-scribe-adapter#privacy-and-cost).

## Channels

The image is `ghcr.io/edbfi/bazarr-scribe-adapter-docker`, for amd64 and arm64.

| Tag | Contains |
| --- | --- |
| `release`, `latest` | The latest stable release |
| `nightly` | The latest commit on the app's `main` branch, which may be unstable |

To stay on one build, pick a tag ending in a commit, such as `release-a9db215`, from the [full list](https://github.com/edbfi/bazarr-scribe-adapter-docker/pkgs/container/bazarr-scribe-adapter-docker/versions). Version tags such as `release-0.2.0` move when the image is rebuilt.

## Using the image

- **Permissions:** the adapter runs as `PUID` and `PGID`, both `1000` by default. That user must be able to read every key file you mount.
- **Data:** keep `/config` on a volume. `/config/data` holds transcripts and every paid response, and without it files are paid for again. At each start, the image gives that folder to `PUID` and closes it to other users.
- **Stopping:** set `stop_grace_period: 35m`. A running transcription gets 30 minutes to finish, but Docker stops waiting after 10 seconds by default.
- **Port:** the adapter listens on `9000`. Set `PORT` to change it, and use the same port in Bazarr and the health check. The adapter has no login, so don't publish the port. Bazarr reaches it over their shared Docker network.
- **Health check:** the image has none built in. To add one, use `curl -fsS http://localhost:9000/healthz`.

The adapter's own settings are in [setup and operation](https://github.com/edbfi/bazarr-scribe-adapter/blob/main/docs/setup.md). The [image page](https://web.edb.fi/containers/bazarr-scribe-adapter/) has a `docker run` example.

## License

The Docker packaging is [GPL-3.0](LICENSE). The app is [AGPL-3.0-or-later](https://github.com/edbfi/bazarr-scribe-adapter/blob/main/LICENSE).
