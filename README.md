# fvs-build

Reusable GitHub workflows that build the Forest Vegetation Simulator (FVS) from USDA Forest Service (and other compatible) sources into Linux, Windows, and macOS binaries (executables and shared libraries), with provenance and SBOMs.

If you want to use FVS rather than build it, start with one of these:

- [fvs-workspace](https://github.com/Vibrant-Planet-Open-Science/fvs-workspace): the FVS GUI and R and Python notebooks in JupyterLab, on Binder or with Docker.
- [microfvs](https://github.com/Vibrant-Planet-Open-Science/microfvs): build and run FVS simulations from Python, on your own computer or through a web service.
- [fvs2py](https://github.com/Vibrant-Planet-Open-Science/fvs2py): a Python wrapper of the FVS API, loading the shared libraries that [fvs-runtime](https://github.com/Vibrant-Planet-Open-Science/fvs-runtime) installs with `pip`.

## Variants

All 24 FVS variants are addressable by their two-letter codes. The workspace image and default workflow builds include the 22 US variants only. In the table below, Canadian variants are marked with † because they don't currently build successfully from the official FVS repository (see [Known upstream issues](#known-upstream-issues-in-usdaforestserviceforestvegetationsimulator)).

| Code | Region |
| --- | --- |
| `ak` | Alaska |
| `bc` | British Columbia (Canada) † |
| `bm` | Blue Mountains |
| `ca` | Inland California / Southern Cascades |
| `ci` | Central Idaho |
| `cr` | Central Rockies |
| `cs` | Central States |
| `ec` | East Cascades |
| `em` | Eastern Montana |
| `ie` | Inland Empire |
| `kt` | Klamath / Tetons |
| `ls` | Lake States |
| `nc` | Inland California (North-Central) |
| `ne` | Northeast |
| `oc` | ORGANON Southwest (Oregon) |
| `on` | Ontario (Canada) † |
| `op` | ORGANON Pacific Northwest (coastal) |
| `pn` | Pacific Northwest |
| `sn` | Southern |
| `so` | South-Central Oregon / Northeast California |
| `tt` | Tetons |
| `ut` | Utah |
| `wc` | West Cascades |
| `ws` | West Sierras |

## Build FVS with reusable GitHub workflows

Four reusable `workflow_call` workflows build the native binaries (one each for Linux, macOS and Windows) and the FVS workspace image (the FVS GUI, the executables, and the `rFVS` and `fvs2py` packages that load FVS through its shared libraries).

### Supported FVS versions

The workflows build from `USDAForestService/ForestVegetationSimulator` and support release tags from **FS2026.3** on. Earlier releases include copies of the `volume/NVEL` submodule with stale gfortran `.mod` files, which break the build. Upstream tags use `YYYY.N.P` from `2027.1.0` on; `2027.1.1` is the default ref and the one CI tests.

### Calling the workflows

Call a workflow from a job with `uses: Vibrant-Planet-Open-Science/fvs-build/.github/workflows/<file>@<tag>`, pinned to a release tag. Each native workflow uploads one bundle per platform: the executable and shared library for each variant, provenance, and an SPDX SBOM. [`docs/workflow-interface.md`](docs/workflow-interface.md) has every input, output and bundle layout, an example of [one native build](docs/workflow-interface.md#calling-the-workflow), and one of [a native build feeding a container image](docs/workflow-interface.md#composing-native--container).

Each workflow also has a manual `dispatch-*.yml` driver, used for testing; the command to run each one is in its section of `workflow-interface.md`.

## Known upstream issues in `USDAForestService/ForestVegetationSimulator`

### `bc` and `on` source lists are incomplete

`bin/FVSbc_sourceList.txt` and `bin/FVSon_sourceList.txt` reference Fortran routines (`dbs_fiavbc_cutlst`, `dbs_fiavbc_atrtls`, `dbs_fiavbc_trls`, `dbsreference`) from `vbase/cuts.f` and `base/fvs.f` but do not include the files that **define** those routines — `dbsqlite/dbs_fiavbc_*.f` and `vdbsqlite/dbsreference.f`, all of which are present in the `pn`/`nc`/etc. source lists. The result is undefined-symbol errors at the final shared-library link step:

```
undefined reference to `dbs_fiavbc_cutlst_'
undefined reference to `dbsreference_'
```

This is a source-list completeness bug in upstream `USDAForestService/ForestVegetationSimulator`. Until a fix lands there, omit `bc` and `on` from the `variants` option.

## Acknowledgment and disclaimer

FVS is developed and maintained by the USDA Forest Service, and this project builds on the source code and documentation the Forest Service publishes. fvs-build is an independent project of Vibrant Planet and is not affiliated with or endorsed by the USDA Forest Service. Any opinions, findings, conclusions, or recommendations expressed here are those of the authors and should not be construed to represent any official USDA or U.S. Government determination or policy. The use of trade or firm names is for reader information and does not imply endorsement by the U.S. Department of Agriculture of any product or service.

## Releases

Releases are cut by [release-please](https://github.com/googleapis/release-please). PRs are squash-merged, so each PR title must be a [Conventional Commit](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `build:`, `docs:`, …; `!` or a `BREAKING CHANGE:` footer for breaking changes). release-please keeps an open release PR that bumps the version, `CHANGELOG.md` and the `@vX.Y.Z` pins in `docs/workflow-interface.md`; merging it tags the release. Before 1.0, a breaking change bumps the minor version and a feature or fix bumps the patch. Dependabot keeps the GitHub Actions current with `build(deps):` PRs, which count toward the next release.

## Repository layout

- `meson.build`, `meson_options.txt` and `tools/parse_sourcelist.py`: the Meson build, which reads each variant's `bin/FVS<v>_sourceList.txt` from the FVS source tree and defines its executable and shared library.
- `.github/workflows/`: the reusable `build-*.yml` workflows, their `dispatch-*.yml` drivers, PR CI and release-please.
- `tools/ci/`: the scripts those workflows run, from resolving the variant list through configure, smoke tests, the FVS source's own regression tests and artifact checks to assembling the bundle and its provenance.
- `docker/`: `Dockerfile.fvs-workspace`, with the workspace image's launch shim and proxy package under `docker/fvs-workspace/`.
- `docs/`: [`workflow-interface.md`](docs/workflow-interface.md) (the contract for callers), [`local-builds.md`](docs/local-builds.md) (running Meson by hand) and [`fvs-workspace-container.md`](docs/fvs-workspace-container.md) (maintainer notes for the workspace image).
- `release-please-config.json`, `.release-please-manifest.json` and `.github/dependabot.yml`: releases (see [Releases](#releases)) and dependency updates.
