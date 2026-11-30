# Kubernetes

The Developer area of the main window shows a **Kubernetes** section for a cluster whose API server is on this Mac. It reads the current `kubectl` context. A cluster on another machine is named and never queried. Everything here is true of `main` at b109a19; the code is [`Sources/SightglassDeveloper/Kubernetes/KubernetesReader.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassDeveloper/Kubernetes/KubernetesReader.swift).

**Limit:** this was checked only against recorded fixtures. No live local cluster was available, so the section has not been seen working against a real cluster.

## When it appears

- Only when `kubectl` is installed at one of these paths (the first that exists is used): `/usr/local/bin/kubectl`, `/opt/homebrew/bin/kubectl`, `~/.rd/bin/kubectl`, `~/.orbstack/bin/kubectl`, `/Applications/Docker.app/Contents/Resources/bin/kubectl`.
- Only when a current context is set. With no `kubectl` or no context, the section is not shown.
- Only in the main window's Developer area, between Containers and Listening ports. It is not in the Developer panel, and there is no `sightglass` command for it.

It is read when the area opens and then once a minute while it stays open, at utility priority, together with the runtime disk use.

## What it runs

Every call has a 10 s timeout and runs with only `PATH=/usr/bin:/bin` and `HOME` in its environment.

1. `kubectl config view --minify -o json`, to learn the current context and its API server.
2. If the API server is not on this Mac, nothing else runs. The section shows the context and "The current context points at a cluster that is not on this Mac; Sightglass reads only local clusters".
3. For a local server: `kubectl get namespaces -o json --request-timeout=5s` and `kubectl get pods --all-namespaces -o json --request-timeout=5s`. If either fails, the section shows "The cluster did not answer".
4. `kubectl top pods --all-namespaces --no-headers --request-timeout=5s`, for CPU and memory. This needs the cluster's metrics API.

An API server counts as local when its host is `localhost`, `127.0.0.1` (or any `127.*` address), `::1`, `kubernetes.docker.internal`, `host.docker.internal`, or a name ending in `.localhost`. A local cluster whose API server has another address (for example a virtual machine's own address) counts as remote and is not read.

Sightglass never changes the context, never writes to the cluster and never runs `kubectl` against a remote server.

## What it shows

The section title gives the context name and the number of namespaces. Then one row per pod, sorted by namespace and name:

| Column | Content |
|---|---|
| POD | Pod name |
| NAMESPACE | Its namespace |
| STATE | The pod phase (`Running`, `Pending`, `Succeeded`, `Failed`, `Unknown`), or a waiting container's reason such as `CrashLoopBackOff` or `ImagePullBackOff`, which wins as in `kubectl`. States other than Running and Succeeded are drawn in the critical colour. |
| READY | Ready containers over all containers |
| RESTARTS | Container restarts, summed; drawn in the warning colour when above 0 |
| CPU | From the metrics API |
| MEMORY | Working set, from the metrics API |

When the metrics API does not answer, CPU and memory show a dash with the reason "The metrics API did not answer". They are never shown as zero. A local cluster with no pods shows "No pods."

## Tests

The reader is tested with fixtures for a local cluster, a missing metrics API, a remote context (only `config view` runs) and no context, and with unit tests for the parsers (`250m` is 0.25 cores, `1Gi` and `900Ki` in bytes) and for the local-host rule.

See also [[Developer tools]], [[Privacy and permissions]].
