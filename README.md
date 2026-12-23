# fishnet Helm chart

Deploy [fishnet](https://github.com/niklasf/fishnet) — the distributed Stockfish
analysis client for [lichess.org](https://lichess.org) — on Kubernetes.

## Prerequisites

- Kubernetes 1.19+
- Helm 3.x
- A fishnet registration key from <https://lichess.org/get-fishnet>

## Install

From the OCI registry:

```sh
helm install fishnet oci://ghcr.io/fabienpapet/charts/fishnet \
  --version 0.1.0 \
  --set key.value=YOUR_FISHNET_KEY
```

Or from a checkout:

```sh
helm install fishnet ./fishnet-helm --set key.value=YOUR_FISHNET_KEY
```

Or reference an existing Secret:

```sh
kubectl create secret generic fishnet --from-literal=KEY=YOUR_FISHNET_KEY
helm install fishnet ./fishnet-helm --set key.existingSecret=fishnet
```

Rotating the key: with `key.value`, changing it and upgrading rolls the pods
(a checksum annotation tracks the chart-managed Secret). With
`key.existingSecret`, update the Secret yourself — the chart cannot observe
its content, so `helm upgrade` alone will not roll the pods.

## Configuration

| Key | Default | Description |
| --- | --- | --- |
| `replicaCount` | `1` | Number of fishnet worker pods. |
| `image.repository` | `niklasf/fishnet` | Image repository. |
| `image.tag` | `""` | Image tag. Defaults to chart `appVersion` (`2.15.1`), pinned for reproducible deployments. |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy. |
| `key.value` | `""` | Inline fishnet key, rendered into a chart-managed Secret. |
| `key.existingSecret` | `""` | Name of an existing Secret holding the key. Takes precedence over `key.value`. |
| `key.secretKey` | `KEY` | Key within the Secret holding the fishnet key. |
| `resources` | `7` CPU / `1512Mi` mem (limits = requests) | Pod resource requests/limits. |
| `strategy` | `Recreate` | Deployment update strategy. See [Update strategy](#update-strategy). |
| `shm.enabled` / `shm.sizeLimit` | `false` / `256Mi` | Mount a memory-backed emptyDir at `/dev/shm` (see [Shared memory](#shared-memory)). |
| `extraEnv` | `[]` | Extra environment variables. Avoid a `KEY` entry here: it would collide with the chart-managed one. |
| `nodeSelector` / `tolerations` / `affinity` | `{}` / `[]` / `{}` | Scheduling controls. |
| `serviceAccount.create` | `false` | Create a ServiceAccount. |

You must set either `key.value` or `key.existingSecret`; otherwise install fails fast.

Values are validated against `values.schema.json`: known blocks (`image`, `key`,
`strategy`, `serviceAccount`) reject typos and invalid enums at install time.
The top level is permissive so adding new values never breaks existing installs.

## Resources

fishnet is CPU-bound. The defaults request 7 CPUs per pod, matching a dedicated
node. Tune `resources` and `replicaCount` to your cluster.

fishnet uses `n-1` cores by default; set `CORES` through `extraEnv` (e.g.
`CORES: all`) to use the full CPU limit instead.

## Update strategy

The default is `Recreate`, not the Kubernetes-default `RollingUpdate`: a fishnet
worker reserves a whole set of CPUs, so a rolling update would need a second
node's worth of free CPU to schedule the surge pod — on a node sized for one
worker the rollout would stall indefinitely. fishnet is a stateless batch worker
and Lichess reassigns unfinished batches, so the brief gap costs nothing.

If you run several replicas with spare capacity, switch back explicitly:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
```

## Shared memory

Since fishnet 2.12 the Stockfish NNUE weights are kept in shared memory, which
significantly improves performance for most clients. Kubernetes gives each
container only 64Mi of `/dev/shm` by default, below the 256m upstream recommends.
Enable the memory-backed mount when running fishnet ≥ 2.12:

```sh
helm install fishnet ./fishnet-helm --set key.value=YOUR_KEY --set shm.enabled=true
```

A memory-backed emptyDir counts against the container memory limit, so budget
`shm.sizeLimit` on top of `resources.limits.memory`.
## Uninstall

```sh
helm uninstall fishnet
```

## License

[MIT](LICENSE)
