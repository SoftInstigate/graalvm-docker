# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

No application code: it builds slimmed-down GraalVM Community JDK 25 Docker images, published as `softinstigate/graalvm` on Docker Hub (amd64 + arm64). Two variants:

- `Dockerfile.distroless` — default image (`latest`, `25`, `25.4`, full version). Based on `gcr.io/distroless/base-debian12:nonroot`, no shell, `ENTRYPOINT` is `java`, so `docker run` args are JVM args (`-jar app.jar`).
- `Dockerfile` — `-shell` variant on `debian:stable-slim`, `CMD ["/bin/sh"]`, includes locales.

Both are multi-stage: a `downloader` stage fetches the GraalVM tarball from `graalvm-ce-builds` GitHub releases (mapping `TARGETARCH` amd64/arm64 → `linux-x64`/`linux-aarch64`) and strips unneeded parts (jmods, static libs, `lib/svm`, src.zip, demos, JavaFX/native-image libs, etc.); the final stage copies only `/opt/graalvm`. The distroless Dockerfile additionally has a `runtime-deps` stage that copies `libz.so*` (not in distroless base) plus CA certs from the downloader.

## Commands

```bash
# Local single-arch build
docker build -f Dockerfile.distroless -t myimage:25 .
docker build -t myimage:25-shell .

# Multi-arch build AND push both variants (needs buildx + Docker Hub login)
./build-multiarch.sh

# Release: CI builds and pushes on any tag push
git tag 25.4.4.1.1-graalce && git push origin 25.4.4.1.1-graalce
```

There are no tests or linters. Verify changes by building locally and running e.g. `docker run --rm myimage:25 -version`. `bin/*.sh` are legacy scripts; don't rely on them.

## Version bumps (the same values live in 4 places)

`GRAALVM_VERSION`, `GRAALVM_RELEASE_TAG`, and `GRAALVM_ARCHIVE_VERSION` are duplicated as defaults in `Dockerfile`, `Dockerfile.distroless`, `build-multiarch.sh`, and `env:` in `.github/workflows/docker-image.yml`. Update all four, plus the version in `README.md` tag tables. Values aren't derivable from each other by simple rule, e.g. version `25.4.4.1.1`, release tag `graal-25.4.4.1.1`, archive `25i4-25.0.4.1.1`; the download URL is `.../download/${GRAALVM_RELEASE_TAG}/graalvm-community-jdk-${GRAALVM_ARCHIVE_VERSION}_${arch}_bin.tar.gz`. Release tag naming has changed between GraalVM releases (see git history), so confirm the URL actually resolves.

## CI

`.github/workflows/docker-image.yml` triggers only on tag pushes (any tag; include `skip ci` in the commit message to skip). Tags pushed: `latest`, git tag, major, major.minor, full version (distroless) and the same with `-shell` suffix (shell). Major/minor are derived by cutting `GRAALVM_VERSION` on dots, not from the git tag.

## Gotchas

- The README's size figures and "What's Removed" table can drift from the Dockerfiles (e.g. AWT libs were re-added in a recent commit); the Dockerfiles are the source of truth. The README links to `openwiki/architecture/docker-build.md`, which doesn't exist in the repo.
- The two Dockerfiles' cleanup lists differ slightly (distroless also deletes `*.diz`/`*.debuginfo`); keep them in sync intentionally when editing.
