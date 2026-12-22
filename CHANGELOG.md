# Changelog

All notable changes to this chart are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this chart adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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

[Unreleased]: https://github.com/FabienPapet/fishnet-helm/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/FabienPapet/fishnet-helm/releases/tag/v0.1.0