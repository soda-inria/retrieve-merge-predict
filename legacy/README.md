Legacy environment files
===

These are the environment files used before the switch to [pixi](https://pixi.sh).
They are kept here for one release for reference only. The supported way to set up
the environment is now the `pixi.toml` (and `pixi.lock`) in the root of the
repository; see the "Environments and tasks" section of the main `README.md`.

The TMLR version of the paper is the main target of this repository; the VLDB
version is older and is kept for reference only.

- `environment.yaml` + `requirements.txt`: the paper-era pins used to produce the
  results in the VLDB version of the paper. They are mirrored by the `legacy`
  pixi environment, which reproduces the git tag `vldb_revision` (reference only).
- `requirements-torch.txt`: the full freeze used for the TMLR neural-network runs
  (pandas 2.2.2, numpy 1.26.4, scikit-learn 1.5.1, pyarrow 17, pytabkit 0.0.1,
  torch 2.4.1, polars-lts-cpu 0.20.5). It is mirrored by the `tmlr` pixi
  environment, which reproduces the git tag `tmlr-submission`.
- `uv.lock`: the `uv` resolution of the HEAD dependencies from just before the
  pixi migration (pandas 1.5.3, polars-lts-cpu, torch, and the HEAD-only
  packages skrub and pytabkit). Kept for reference; do not use it to install.

Do not update these files. Update `pixi.toml` instead.
