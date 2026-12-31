# OpenTelemetry Collector v0.166.0 — ReadyStack release `v0.166.0-CE-ubuntu24.04-r2`

Generated 2026-12-31 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/otelcol:v0.166.0-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:bef10a4e74e4743939390151f5454a9e36a543dbbf247b8f991b87619cb88876` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:4b333823304408a45f0b17606a9a82125dbc6c15a1bc2713d0762674ff3bfe0c` [`TARGET_DIGEST.txt`].
- **Upstream:** OpenTelemetry Collector v0.166.0 built from source at `v0.166.0` of https://github.com/open-telemetry/opentelemetry-collector-releases — upstream notes: https://github.com/open-telemetry/opentelemetry-collector-releases/releases/tag/v0.166.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `otelcol`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v0.166.0-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (v0.166.0); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/net` at least `v0.64.0` (shipped: `v0.64.0`)
  - `github.com/klauspost/compress` at least `v1.18.7` (shipped: `v1.20.4`)
- OpenTelemetry Collector v0.166.0 is unchanged from the release this supersedes (v0.166.0-CE-ubuntu24.04-r1); this release rebuilds it. Changes: libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.14 (CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024), golang.org/x/net moves from v0.63.0 to v0.64.0 (GO-2026-7051, GO-2026-7052), and the Go toolchain moves from go1.26.11 to go1.26.12. Settings and ports are those of v0.166.0-CE-ubuntu24.04-r1. The image keeps no data and uses no volumes: remove the old container and run this image with the same settings.

## Security status at release (measured 2026-12-28)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `otelcol` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/otelcol:v0.166.0-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The OTLP receiver on 4317/4318 has no authentication in this distribution: publish it on localhost or a private network, or require client certificates (tls client_ca_file) in your own configuration.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:4b333823304408a45f0b17606a9a82125dbc6c15a1bc2713d0762674ff3bfe0c`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 1 of 1 use cases passed (3 authored, 1 kept in the suite; 2 not exercised, see below) against the running image [`docs/validation/test-results.json`].
- The only case is `GET /` (200); the suite checks nothing else.
- 2 further authored checks were not exercised and are not counted above: 2 targeted ports 8888, 55679, which the build's test container does not publish, so they never reached the product (listed under Not exercised in `docs/validation/FAILED_TESTS.md`).

## Known issues

- **high** (upstream): Unauthenticated access by default [`RSD-otelcol-65fbb73b7d`]

## Defects fixed

- 19 problems found before release and fixed before it shipped (19 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/otelcol:v0.166.0-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

