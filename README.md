# channel-mirrors

Republishes public conda packages on ghcr.io.

Every day this repository mirrors [conda.anaconda.org/esrf-bcu](https://conda.anaconda.org/esrf-bcu) to
`oci://ghcr.io/beamcoast/esrf-bcu`, using the same layout as
[`oci://ghcr.io/channel-mirrors/conda-forge`](https://github.com/channel-mirrors/mirrormirror). It is built on
[conda-oci-mirror](https://github.com/channel-mirrors/conda-oci-mirror) and runs on GitHub Actions in the
`ghcr.io/prefix-dev/pixi:latest` container.

## Layout

```text
ghcr.io/beamcoast/esrf-bcu/<subdir>/<name>:<version>-<build>     one tag per package build
ghcr.io/beamcoast/esrf-bcu/<subdir>/repodata.json:latest         channel index
```

See the [conda-oci-mirror README](https://github.com/channel-mirrors/conda-oci-mirror#what-is-mirrored) for how tags
are encoded and which layers a manifest has.

Use it with pixi:

```toml
[workspace]
channels = ["oci://ghcr.io/beamcoast/esrf-bcu", "conda-forge"]
```

## Workflow

[`.github/workflows/mirror.yml`](.github/workflows/mirror.yml) runs daily at 03:17 UTC, one job per subdir. Each
run uploads only packages that are new upstream, then publishes `repodata.json`. You can also start it by hand from
the Actions tab, and choose:

- `package`: `all` (the default) mirrors the whole channel. A name or glob mirrors only matching packages and
  skips the repodata shards.
- `full_scan`: lists every package's tags, which catches drift such as a tag deleted by hand.
- `dry_run`: downloads and stages packages but pushes nothing.

By default the workflow authenticates with the workflow token (`packages: write`). If you add a classic PAT with
the `write:packages` scope as the `GHA_PAT` repository secret, the workflow uses it instead.

New ghcr packages may be created as **private**. If they are, make them public in the organisation's package
settings so pixi and conda can pull them without logging in.

## Local use

```bash
pixi run conda-oci mirror --channel esrf-bcu --subdir noarch --package louie --registry ghcr.io/beamcoast --dry-run
```

Even a dry run lists tags on ghcr, which requires credentials. Set `ORAS_USER` and `ORAS_PASS` (a token with
`read:packages`) first. Running `pixi update` bumps conda-oci-mirror to its latest `main`.
