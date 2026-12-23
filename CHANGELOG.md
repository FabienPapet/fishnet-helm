# Changelog

All notable changes to this chart are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this chart adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-23

### Added

- Security hardening defaults: the worker now runs unprivileged (uid/gid 1000,
  `runAsNonRoot`, seccomp `RuntimeDefault`) with a read-only root filesystem,
  all capabilities dropped and no service-account token mounted. A disk-backed
  `/tmp` emptyDir holds the Stockfish binaries fishnet extracts at startup
  (`tmpVolume.enabled` / `tmpVolume.sizeLimit`).
- Optional memory-backed `/dev/shm` mount for the Stockfish NNUE shared memory
  introduced in fishnet 2.12 (`shm.enabled` / `shm.sizeLimit`, default off).
- `values.schema.json`: Helm now rejects malformed values (typos, invalid
  enums) at install time.

### Changed

- `appVersion` pinned to fishnet `2.15.1` instead of `latest`, and
  `image.pullPolicy` default changed to `IfNotPresent`: deployments are now
  reproducible and rollbacks reliable. Bump `appVersion` deliberately to
  upgrade fishnet.
- README: corrected the `strategy` default (`Recreate`), documented the OCI
  install, key rotation semantics, `CORES`, and the update-strategy rationale.
- The ArgoCD example Application pins `targetRevision` to a released tag
  instead of tracking `main`.
- Chart released under the MIT license; CHANGELOG added.

## [0.1.0] - 2026-08-05

Initial release.

### Added

- Deployment of the [fishnet](https://github.com/lichess-org/fishnet) client
  (distributed Stockfish analysis for lichess.org) with a `Recreate` update
  strategy by default, since a worker reserves a whole set of CPUs.
- fishnet key management: inline `key.value` rendered into a chart-managed
  Secret (with a checksum annotation that rolls pods on rotation), or
  `key.existingSecret` referencing a pre-existing Secret. Install fails fast
  when neither is provided.
- Optional ServiceAccount creation, image pull secrets, extra env, node
  selector, tolerations and affinity.
- helm-unittest suite, CI (lint, unit tests, kubeconform validation), OCI
  release to GHCR on tag, and an ArgoCD Application example.

[Unreleased]: https://github.com/FabienPapet/fishnet-helm/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/FabienPapet/fishnet-helm/releases/tag/v0.2.0
[0.1.0]: https://github.com/FabienPapet/fishnet-helm/releases/tag/v0.1.0