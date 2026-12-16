# DeltaForge Compute Node

**Run more workloads at once without moving your data or rewriting your queries.**

DeltaForge gives teams one set of tables for [scheduled imports](https://deltaforge.org/pipeline-workflow), [graph analysis](https://deltaforge.org/graph) and [reporting](https://deltaforge.org/adbc). As more people use the platform, add workers to keep queries moving when those workloads overlap.

Each query runs on one worker. Additional workers increase the number of queries that can run at the same time. Your team keeps its existing connections.

[Starting on your desktop?](https://deltaforge.org/install) The app already includes a worker. To expand an installation, [check your plan](https://deltaforge.org/pricing) and choose the container or binary below.

## Docker (worker pre-shipped)

A distroless image with the compute node baked in is published on every release:

```bash
docker pull ghcr.io/deltaforge-org/compute:latest

docker run --rm \
  -e CONTROL_PLANE_URL=https://control.example.com \
  -e BIND_HOST=0.0.0.0 -e BIND_PORT=8081 \
  -p 8081:8081 \
  ghcr.io/deltaforge-org/compute:latest
```

To bake the worker into your own image, use the [`Dockerfile`](Dockerfile) in
this repo with the released binary in the build context:

```bash
# Download the compute-node binary for your platform from the Releases page,
# place deltaforge-compute next to the Dockerfile, then:
docker build -t my-org/deltaforge-compute .
```

## Binary install

Download the compute-node binary for your platform from the
[Releases](https://github.com/deltaforge-org/delta-forge-compute/releases) page
(Linux/macOS tarball, Windows zip), then run it pointed at your control plane:

```bash
CONTROL_PLANE_URL=https://control.example.com \
BIND_HOST=0.0.0.0 BIND_PORT=8081 \
  ./deltaforge-compute
```

## Configuration

| Env var | Default | Meaning |
| --- | --- | --- |
| `CONTROL_PLANE_URL` | `http://control-plane:3000` | Control plane to register with |
| `BIND_HOST` | `0.0.0.0` | Listen address |
| `BIND_PORT` | `8081` | Listen port |
| `MAX_CONCURRENT_QUERIES` | `16` | Concurrency ceiling |
| `QUERY_TIMEOUT_SECS` | `300` | Per-query timeout |
| `WORKER_THREADS` | `0` (auto) | Tokio worker threads |
| `ENABLE_RESULT_CACHE` | `true` | In-process result cache |

The control plane (server) is published separately with the full DeltaForge
package; the compute node connects to it.

## Support

Issues and questions:
[github.com/deltaforge-org/delta-forge-compute/issues](https://github.com/deltaforge-org/delta-forge-compute/issues).
