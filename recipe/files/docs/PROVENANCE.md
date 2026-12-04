# Provenance — OpenTelemetry Collector (`v0.166.0-CE-ubuntu24.04-r1`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/open-telemetry/opentelemetry-collector-releases
- Revision built: `v0.166.0` (commit `d104c3ca0d4086782b1fc6a23c34df1fe6cc2497`)
- Source tree: `9c00ea1bf4b5b5d763fe8bd9417373178f8989ff54ed79553482de23d1321e46` over 185 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796330114` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/otelcol:v0.166.0-CE-ubuntu24.04-r1` — index digest `sha256:3c48be9df08dff8f2ce155a6ac440f4b49cc0081e3f0eeea03a55d9839419c17` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:0b01cd7d5588a08dd8179800c7e73419b84f1ce687b3c408f289ea5b70f7cf2b` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/otelcol:v0.166.0-CE-ubuntu24.04-r1`

## Pinned inputs, and why

- 26 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 5, pins in the kit's dockerfiles 7, readystack's build engine 5, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-otelcol-v0.166.0-CE-ubuntu24.04-r1.trail.json`, published beside this archive and signed with the release key (`ReadyStack-otelcol-v0.166.0-CE-ubuntu24.04-r1.trail.json.sigstore`), and readable at https://readystack.dev/products/otelcol/trail/v0.166.0-CE-ubuntu24.04-r1.

