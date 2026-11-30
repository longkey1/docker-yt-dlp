# docker-yt-dlp

## Overview

Run yt-dlp with FFmpeg and Deno for media processing and JavaScript support.

## Image

The image is published to GitHub Container Registry for `linux/amd64` and `linux/arm64`.

```sh
docker pull ghcr.io/longkey1/yt-dlp:latest
```

## Usage

```sh
docker run --rm ghcr.io/longkey1/yt-dlp:latest yt-dlp --version
```

To work with files in the current directory, mount it at `/work` and pass your host user and group IDs so files created by the container are accessible on the host.

```sh
docker run --rm -v "$PWD:/work" -w /work \
  -e LOCAL_UID="$(id -u)" -e LOCAL_GID="$(id -g)" \
  ghcr.io/longkey1/yt-dlp:latest yt-dlp '<URL>'
```

## Tags and updates

- `latest` follows the latest stable yt-dlp release available at build time.
- A tag such as `2026.11.23` matches the installed yt-dlp release. Rebuilds can update the base image and other dependencies for the same yt-dlp version.

Scheduled builds run about once a week.

## Local build

The Debian base image is pinned to Debian 13 (Trixie) in `.base-image`.

```sh
docker build --build-arg BASE_IMAGE="$(cat .base-image)" -t yt-dlp .
```
