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
- A `YYYY.MM.DD` tag matches the installed yt-dlp release. Rebuilds can update the base image and other dependencies for the same yt-dlp version.

Scheduled builds run about once a week.

See the [published tags](https://github.com/users/longkey1/packages/container/package/yt-dlp) for current versions and the [build history](https://github.com/longkey1/docker-yt-dlp/actions/workflows/build_branches.yml) for update results.


Dependabot opens pull requests for Debian major updates. Successful builds and smoke tests on amd64 and arm64 enable automatic merging.

## Local build

The Debian base image is selected by `.base-image/Dockerfile`.

```sh
docker build --build-arg BASE_IMAGE="$(sed -n 's/^FROM //p' .base-image/Dockerfile)" -t yt-dlp .
```
