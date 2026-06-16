---
title: "Installation"
description: "Install haokan from a release, with go install, or from source."
weight: 20
---

## Prebuilt binaries

Every [release](https://github.com/tamnd/haokan-cli/releases) carries archives for Linux, macOS,
and Windows on amd64 and arm64, plus deb, rpm, and apk packages for Linux.
Download, unpack, put `haokan` on your `PATH`, done. The `checksums.txt`
on each release is signed with keyless [cosign](https://docs.sigstore.dev/) if
you want to verify before running.

## With Go

```bash
go install github.com/tamnd/haokan-cli/cmd/haokan@latest
```

That puts `haokan` in `$(go env GOPATH)/bin`, which is `~/go/bin` unless
you moved it. Make sure that directory is on your `PATH`.

## From source

```bash
git clone https://github.com/tamnd/haokan-cli
cd haokan-cli
make build        # produces ./bin/haokan
./bin/haokan version
```

## Container image

```bash
docker run --rm ghcr.io/tamnd/haokan:latest --help
```

## Checking the install

```bash
haokan version
```

prints the version and exits.
