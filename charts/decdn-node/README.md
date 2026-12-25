# decdn-node Helm chart

Deploys one **deCDN node** (`decdn-node`) on Kubernetes. It is the Kubernetes
counterpart of the Ansible
[`decdn_node` role](https://github.com/decdn/devops/blob/main/ansible/roles/decdn_node/README.md)
and keeps the same guarantees:

- no secrets in git or in values
- missing required values, secret-bearing keys and chart-managed keys fail at render time
- one public hole (QUIC udp/4433)
- no baked-in protocol facts

It serves both kinds of operator. A **node operator** runs a cache node: no origin
backend, so it fills a miss from other nodes. A **publisher** runs an origin node: the
same release with an origin backend in `config`; see
[Running an origin (publishers)](#running-an-origin-publishers).

One release is one node identity: one keystore and one data dir. To run a fleet, install
one release per node. The StatefulSet is fixed at one replica, because two pods sharing a
keystore would double-sign.

`node.toml` renders against upstream `crates/common/src/config/types.rs`. Every section
there is `deny_unknown_fields`, so an unknown key crash-loops the pod. CI renders the
chart's own fixtures (`ci/*.yaml`) and checks every emitted key against the same
committed inventory the Ansible `schema` molecule scenario uses
([`schema-keys.txt`](https://github.com/decdn/devops/blob/main/ansible/molecule/schema/files/schema-keys.txt)).
Re-sync it when bumping the decdn version. Keys and value types **you** add to `config` are
validated only by the daemon at startup (a typo is a crash-loop, not a render error),
and unlike the Ansible role the chart runs no in-cluster `decdn config validate` (the
image carries the `decdn` CLI since v0.0.2, but the chart does not call it).

## What it deploys

| Object | Purpose |
|--------|---------|
| `StatefulSet` (1 replica) | `decdn-node run` under a non-root, read-only-rootfs, all-caps-dropped pod. It includes a `prepare` init container. |
| `PersistentVolumeClaim` (`data`) | The data dir: node identity, voucher state, and the cache. |
| `ConfigMap` | The rendered `node.toml`. Its checksum rolls the pod on any change. |
| `Service` (quic) | Public UDP. The type is `LoadBalancer`, `NodePort` or `ClusterIP`, with `externalTrafficPolicy: Local`. |
| `Service` (metrics) | ClusterIP only, never public. |
| `Service` (headless) | The StatefulSet's governing Service: no ports, only the pod's DNS record. |
| `NetworkPolicy` | Ingress allows QUIC from anywhere and metrics only from `metrics.networkPolicy.from`. Egress is open unless `networkPolicy.egress` is set. |
| `ServiceMonitor` | Optional (`metrics.serviceMonitor.enabled`). Adds the `job`, `region`, `deployment_environment` and `instance` target labels the dashboards and alerts in `files/monitoring/` select on. |
| `PrometheusRule` | Optional (`metrics.prometheusRule.enabled`). The deCDN reference alert rules (`files/monitoring/`). |
| `ConfigMap` × 4 (dashboards) | Optional (`metrics.grafanaDashboards.enabled`). The deCDN Grafana dashboards (`files/monitoring/`), labelled for the Grafana sidecar. |

What it does **not** do:

- **Create Secrets.** The operator provisions them.
- **Generate keys.** Run `decdn key-gen` on your workstation before installing (see
  [Secrets](#secrets)).
- **Stake or register on-chain** (ADR 019 Phase 2). Run `decdn setup` off-cluster.

## Prerequisites

- **Kubernetes ≥ 1.25**, with a CNI that enforces NetworkPolicy (the chart relies on it
  to keep metrics private), and a StorageClass that can provision a volume larger than
  `config.cache.cache_size_mb` + `config.cache.disk_headroom_mb` (daemon default 8192 MiB).
  With the defaults (10240 + 8192 MiB), the 20Gi `persistence.size` is tight. The one
  volume holds the cache and the daemon's state, payment records included, and the
  chart cannot split them, so leave room: with no space left the node cannot record payments.
- **UDP reachability.** Either a load balancer that supports UDP Services, or
  `quic.hostPort.enabled` on nodes with a public IP.
- **An image.** By default the chart runs `ghcr.io/decdn/decdn-node:<appVersion>`:
  `appVersion` is the decdn/decdn release line the chart is synced against (`X.Y`),
  a tag upstream moves to each new release in the line. With that default
  `image.pullPolicy` resolves to `Always`, so a restarted pod (`kubectl rollout
  restart statefulset/<release>`) runs the line's newest release; Helm does not roll
  the pod on its own when the tag moves. `Always` also means every container start,
  a crash restart included, needs the registry: while ghcr.io is unreachable the pod
  cannot start, even with the image cached. Set `image.tag` to an exact `X.Y.Z` to hold
  the node on one release (`IfNotPresent`), or pin `image.digest` in production:
  take it from the release's
  `decdn-node-image-digest.txt` (`image-digest.txt` in v0.0.1), after checking its
  `.asc` against the keys in
  [SECURITY.md](https://github.com/decdn/devops/blob/main/SECURITY.md#release-verification).
  To run an unreleased build, follow the header of the upstream `decdn/Dockerfile`: `cargo build --release -p
  decdn-node -p decdn-cli`, copy both binaries to `dist/<arch>/`, then `docker build`. The
  Dockerfile only packages those binaries, on `debian:bookworm-slim` (glibc 2.36), so build
  on a system with glibc ≤ 2.36 or they will not start.
- **The `decdn` CLI on your workstation**, for `key-gen`, `setup`, and `node health`
  through a port-forward.

## Secrets

The chart only **references** Secrets. Create them out of band and keep the source files
off shared disks.

```bash
# 1. Node identity, generated off-cluster.
umask 077
mkdir -p ./node-1 && openssl rand -base64 32 > ./node-1/keystore.password
decdn key-gen --output-dir ./node-1 --keystore-password-file ./node-1/keystore.password

kubectl -n decdn create secret generic decdn-node-1-keys \
  --from-file=keystore.json=./node-1/keystore.json \
  --from-file=node.secret=./node-1/node.secret \
  --from-file=keystore.password=./node-1/keystore.password

# 2. The RPC endpoint (it may embed an API key): the k8s equivalent of
#    /etc/decdn/decdn.env. Use one key per variable (--from-literal), not
#    --from-file=decdn.env.
kubectl -n decdn create secret generic decdn-node-1-env \
  --from-literal=DECDN_RPC_URL='https://…'
```

Only **named** keys from the env Secret reach the node: `secrets.env.rpcUrlKey` (default
`DECDN_RPC_URL`) and anything in `secrets.env.passthroughKeys` (for example
`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` for an S3 origin). The chart deliberately
does not use `envFrom`: upstream lets every `DECDN_*` env var override `node.toml`, so a
stray `DECDN_BIND_PORT`, `DECDN_METRICS_BIND`, `DECDN_ETH_KEYSTORE`, `DECDN_CHAIN_ID` or
address variable would silently bypass the managed keys and the schema checks. For the
same reason `DECDN_*` names in `passthroughKeys` are refused.

If a Secret or a named key is missing, the pod does not start: it stays in
`ContainerCreating` (a `FailedMount` event, for the keystore Secret) or
`CreateContainerConfigError` (for an env key). Check `kubectl describe pod`.

Back up `./node-1` offline. It is the node's on-chain identity. The data dir is not a
backup, because the init container overwrites the key files from the Secret on every
pod start.

**Why the init container?** Upstream refuses `keystore.json` and `node.secret` if they are
symlinks or carry any group or world permission bit, and a data dir with group or world
bits. Secret volume files are symlinks (and `fsGroup` adjusts their modes), so they can't
be used in place. On every pod start, `prepare` creates `data_dir` as a subdirectory of
the PVC (the PVC root carries `fsGroup` bits), installs those two files into it at `0600`,
and installs `keystore.password` into an in-memory volume instead. The password is never
written to the PVC, so a volume snapshot or backup does not hold both the keystore and the
password that unlocks it. The Secret itself is mounted only in the init container, never
in the daemon.

## Required values

| Value | Notes |
|-------|-------|
| `secrets.keystore.existingSecret` | Holds the keys `keystore.json`, `node.secret` and `keystore.password`. Rename them with `secrets.keystore.keys.*`. |
| `secrets.env.existingSecret` | Holds `DECDN_RPC_URL` (key name: `secrets.env.rpcUrlKey`). |
| `config.identity.region` | ISO 3166-1 alpha-2, uppercase. |
| `config.blockchain.chain_id` | For example, `421614` (Arbitrum Sepolia). |
| `config.blockchain.{payment_pool,capacity_bond,slash_judge,content_blacklist}_address` | Non-zero `0x` addresses. |

Take chain IDs and contract addresses from the deployment manifest for your chain. Never
make them up. The quickest correct source is the CLI itself: `decdn config init --chain
arbitrum-sepolia --output /tmp/node.toml` writes the manifest's `[blockchain]` section,
and the Ansible role's mirror of the same manifest is
[`networks.yml`](https://github.com/decdn/devops/blob/main/ansible/roles/decdn_node/vars/main/networks.yml).
(The chart has no `network` shortcut yet; the addresses stay explicit in values.) Values
are validated by `values.schema.json` plus template guards, so a missing or malformed
value fails `helm install` with a message that names it.

```yaml
# values-node-1.yaml
image:
  digest: sha256:…
secrets:
  keystore: {existingSecret: decdn-node-1-keys}
  env: {existingSecret: decdn-node-1-env}
config:
  identity: {region: DE}
  blockchain:
    chain_id: 421614
    payment_pool_address: "0x…"
    capacity_bond_address: "0x…"
    slash_judge_address: "0x…"
    content_blacklist_address: "0x…"
```

```bash
# From the OCI registry, at a released version:
helm install decdn-node-1 oci://ghcr.io/decdn/charts/decdn-node --version X.Y.Z \
  -n decdn -f values-node-1.yaml

# Changes not released yet, from a checkout of this repo:
helm install decdn-node-1 charts/decdn-node -n decdn -f values-node-1.yaml
```

The chart is listed on
[Artifact Hub](https://artifacthub.io/packages/helm/decdn-node/decdn-node), and each
version's changes are in its
[CHANGELOG](https://github.com/decdn/devops/blob/main/charts/decdn-node/CHANGELOG.md).

Published charts are signed with cosign, and every release after 0.1.0 also carries
build-provenance attestations;
[RELEASING.md](https://github.com/decdn/devops/blob/main/RELEASING.md#verifying-a-release)
shows how to verify one.

## Configuration (`config`)

`config` mirrors `node.toml` section for section. The role's variable names map onto it
directly: `decdn_cache_size_mb` becomes `config.cache.cache_size_mb`, and
`decdn_tinylfu_sketch_bytes` becomes `config.cache.tinylfu.sketch_bytes`. The role's
[README](https://github.com/decdn/devops/blob/main/ansible/roles/decdn_node/README.md)
documents each knob. Any key you do not set takes the daemon default, and a `null` value removes a chart default.

Chart defaults that differ from the daemon's are the same as the role's:

- `cache.max_blob_size_mb: 1024`: the bytes held for one blob (an own-origin blob above it
  is refused; a pull-through serves ranges of a larger one while the bytes held fit), a
  deliberate cap at one tenth of the default cache (the daemon default is
  `min(51200, cache_size_mb)`). It must be at least 1: the cache engine's admit gate has
  no zero special-case, despite the CLI help, so `0` refuses every own-origin blob.
- `observability.log_format: json` (the daemon default is `pretty`).
- `cache.cache_size_mb: 10240` and `payment.rate_per_mb: 10` are pinned explicitly, at the
  daemon's own values.

**Managed keys.** The chart sets these to match the pod spec. Setting any of them in
`config` fails the render. (Their `DECDN_*` env equivalents cannot be injected either;
see [Secrets](#secrets).)

| Key | Set from |
|-----|----------|
| `identity.data_dir`, `cache.cache_dir`, `blockchain.eth_keystore` | Fixed PVC paths (`/var/lib/decdn/node`, `/var/lib/decdn/node/cache`, and `keystore.json` inside the data dir) |
| `network.bind_port` | `quic.port` |
| `observability.metrics_port` | `metrics.port` |
| `observability.metrics_bind` | Always `0.0.0.0`; see [Network](#network) |

**Forbidden keys.** `rpc_url`, `access_key_id`, `session_token`, and any key containing
`password` or `secret` (dashes count as underscores) are refused anywhere in `config`.
`config` renders to a ConfigMap, which is readable by anyone with configmap read access in
the namespace. The guard checks key names only: never embed a credential in a value
either (such as `https://user:pass@…` in an origin URL). Put secrets in the env Secret.

**Pod overrides.** `podLabels` cannot re-set a chart label (that would detach the pod from
its StatefulSet selector and Services), `podAnnotations` cannot re-set `checksum/config`
or set a legacy AppArmor/seccomp annotation
(`container.apparmor.security.beta.kubernetes.io/*`, `seccomp.security.alpha.kubernetes.io/*`,
`container.seccomp.security.alpha.kubernetes.io/*`) to `unconfined`. Their other values
(`runtime/default`, `localhost/<profile>`) stay allowed: before Kubernetes 1.30 the
annotation is the only way to pick an AppArmor profile.
`podSecurityContext` / `securityContext` can be changed (for example, a different
non-root uid) but the render fails if the result runs as root (uid, gid or `fsGroup` 0,
supplemental group 0, or no `runAsGroup` at either level, which leaves a uid the image
has no passwd entry for in gid 0), allows privilege escalation or privileged mode, makes
the root filesystem writable, adds capabilities, drops fewer than `ALL`, unmasks `/proc`
(`procMount: Unmasked`), sets a seccomp or AppArmor profile to `Unconfined`, or has no
`RuntimeDefault`/`Localhost` seccomp profile at either level (the kubelet's default is
`Unconfined` unless it runs with `seccompDefault: true`). Both levels are checked, since a container's `securityContext` overrides
the pod's.

**Name length.** The full name (`fullnameOverride`, else
`<release>-<nameOverride or decdn-node>`, or just the release name when it already
contains that name) must be 52 characters or fewer: each StatefulSet pod gets a
`controller-revision-hash` label of `<name>-<hash>`, at most 63 characters, so with a
longer name the StatefulSet cannot create its pod.

**Other render-time checks.** Every top-level `config` entry must be a table; a `null`
inside a list element is refused (omit the key instead); and whole numbers of 2^53 or more
are refused, because values files decode numbers as float64 and they would render rounded.

**Origins.** Use either `config.cache.origin` (one origin) or `config.cache.origins` (an
ordered, non-empty list), not both. For S3 credentials, use
`credentials: {source: default-chain}` and either pass the AWS variables through
`secrets.env.passthroughKeys`, or use IRSA (the role-ARN annotation in
`serviceAccount.annotations`) or an EKS Pod Identity association. Both webhooks inject
their own token volume, so they should work with the chart's
`automountServiceAccountToken: false` (not yet tested in a cluster). If you set
`networkPolicy.egress`, allow STS (or the Pod Identity agent). Never put credentials in
`config`.

## Running an origin (publishers)

An origin is a node with an origin backend: the canonical source of a publisher's
namespace content
([ADR 001](https://github.com/decdn/decdn/blob/main/adr/001-network.md)). The chart has no
separate mode for it. Add the backend to `config.cache` (see [Origins](#configuration-config)
above for the two forms and S3 credentials):

```yaml
# values-origin-1.yaml, on top of the required values
config:
  cache:
    origin:
      kind: s3
      bucket: my-namespace-content
      region: eu-central-1
      credentials: {source: default-chain}
secrets:
  env:
    existingSecret: decdn-origin-1-env
    passthroughKeys: [AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY]
```

With a backend set, the daemon derives `cache.node_to_node_pull_through_enabled` to
`false` (misses fill from the backend) and defaults `cache.relay_foreign_namespaces` to
`false`, so the node serves only what its backend holds and declines the rest, even a
blob already in its cache
([ADR 002 § Retrieval by namespace](https://github.com/decdn/decdn/blob/main/adr/002-content-addressing.md#retrieval-by-namespace),
[ADR 037](https://github.com/decdn/decdn/blob/main/adr/037-regional-proxy-warming.md#warming-is-a-relay-edge-mechanism)).
An `fs` origin reads its content from `origin.volume`, any one Kubernetes volume source
without a `name` (a PVC, NFS, CSI, …). The chart mounts it read-only at `/srv/decdn-origin`
in the daemon container only, the path the Compose `origin` profile uses (with
`origin.subPath`, only that subdirectory of the volume is mounted there):

```yaml
origin:
  volume:
    persistentVolumeClaim:
      claimName: my-namespace-content   # provisioned by you, e.g. ReadOnlyMany or NFS-backed
config:
  cache:
    origin:
      kind: fs
      path: /srv/decdn-origin
```

Every fs origin's `path` must be `/srv/decdn-origin` or a directory under it. The render
fails on an fs origin without a `path` or without `origin.volume`, on an `origin.volume`
that no fs origin reads, and on `origin.subPath` without `origin.volume`.

The chart also sets `readOnly: true` on the volume source itself wherever the source
has the field (`persistentVolumeClaim`, `csi`, the block and cloud-disk sources, and
`nfs`, `cephfs`, `glusterfs`, `quobyte`). For a PVC or a CSI or disk volume, that flag,
not the mount's, is what stops the kubelet applying the pod's `fsGroup` ownership, which
would recursively re-group and re-mode your content; for a network share it mounts the
export read-only. `hostPath`, `emptyDir`, `image` and `ephemeral` are passed through
(nothing there is re-owned in place), and any other source fails the render. So the
files must already be readable by the pod's uid or `fsGroup` (1000 by default). A
`hostPath` source works, but it ties the node to one Kubernetes node and hands the pod a
host directory, so prefer a PVC, NFS or CSI volume. The content stays off the data PVC,
so the node cannot write to it, and a snapshot of the data volume (which holds the node
identity) does not carry it. CI renders the multi-origin form (`ci/ci-origins.yaml`:
http, fs and s3) and checks its keys against the upstream schema.

Configuring a backend does not make the node an origin on-chain: the namespace's publisher
seats the node's operator with `OriginAssignment.addOrigin`
([ADR 011](https://github.com/decdn/decdn/blob/main/adr/011-content-takedown.md#origin-assignment-authority)).
Until then it serves its bytes as a cache does. With Ansible, the same node is a
`decdn_origin_nodes` host (a child group of `decdn_nodes`, which `origin.yml` requires)
with `decdn_cache_origin_kind` (or `decdn_cache_origins`) set, deployed by
[`playbooks/origin.yml`](https://github.com/decdn/devops/blob/main/ansible/playbooks/origin.yml).

## Network

- **QUIC** (`quic.port`, default 4433/udp) is the only public port.
  - `service.type: LoadBalancer` (the default) gives the node a public UDP address,
    and `externalTrafficPolicy: Local` preserves the client source IPs the node
    sees. `service.loadBalancerIP` sets the Service field Kubernetes has
    deprecated since 1.24; many providers want an annotation in `service.annotations`
    instead, so check yours.
  - For bare-metal-style nodes, set `quic.hostPort.enabled: true` and
    `service.enabled: false`.
- **The node cannot see its public address.** On a pod network with private addresses,
  its default route's source address is the pod IP, and the address iroh observes
  through a relay is the cluster's egress (SNAT) address, not the load balancer's. So
  its pkarr record does not reliably carry the address the chart exposes, and at
  bring-up it logs that it is behind NAT and sets `decdn_node_public_address` to 0:
  both are expected. Peers that read the registry learn a forwarded address from the
  node's on-chain `multiaddrs`
  ([ADR 019 § NAT and Multiaddr Handling](https://github.com/decdn/decdn/blob/main/adr/019-node-onboarding.md#nat-and-multiaddr-handling),
  [ADR 001 § Node Discovery](https://github.com/decdn/decdn/blob/main/adr/001-network.md#node-discovery-registry)),
  which you register off-cluster with the same keystore. Pass
  `--multiaddr /ip4/<address>/udp/<port>/quic-v1` (repeatable; `/ip6/` for IPv6) to
  `decdn setup` or `decdn node register`: without it they register the public address
  of the machine they run on, if it has one, which is not the node's. On a registered
  node, `decdn node update-multiaddrs --multiaddr …` replaces the whole set; the node
  must be active, and a governance-set cooldown (at most a day) runs from registration
  and from each update, so get the address right the first time (`decdn setup
  --dry-run` shows it). The address and port are:
  - `LoadBalancer`: the load balancer's IP and `quic.port` (the install notes print
    the command that reads it; `helm get notes` shows them again). A load balancer
    that reports only a hostname needs its static IPs: a multiaddr is `/ip4` or `/ip6`
    only.
  - `NodePort`: the public IP of the Kubernetes node the pod runs on and the
    `nodePort`. With the default `externalTrafficPolicy: Local`, no other node forwards
    it, so pin the pod with `nodeSelector`; with `Cluster`, any node's IP works, at
    the cost of the client source IP.
  - `hostPort`: the public IP of the Kubernetes node the pod runs on and
    `quic.hostPort.port` (pin the pod with `nodeSelector` so it stays true).

  Registration helps only dialers that read the registry. Without a registered
  address, and for a client that resolves nodes only through pkarr/DNS, inbound
  reaches the node by hole-punching or an iroh relay, at a latency cost
  (`decdn_inbound_connections_relayed_total` counts relayed inbound).
- **Metrics** bind `0.0.0.0` inside the pod rather than loopback, which the Ansible role
  requires. That is how kubelet probes and Prometheus reach `/metrics`. Metrics are
  exposed only by a ClusterIP Service, and the NetworkPolicy admits TCP to that port only
  from `metrics.networkPolicy.from`. That list is empty by default, so no scraper is
  allowed. Kubelet probes are unaffected: the NetworkPolicy spec always allows traffic
  between a pod and the node it runs on.
  - The NetworkPolicy is what keeps metrics private, so `networkPolicy.enabled: false`
    fails the render unless `networkPolicy.allowUnrestrictedMetrics: true` accepts that
    every pod in the cluster can reach them.
  - With the policy enabled, `metrics.serviceMonitor.enabled` without any
    `metrics.networkPolicy.from` entry fails the render. The chart cannot check that your
    entries actually select Prometheus.
- **The admin RPC** is hardcoded to `127.0.0.1` upstream and cannot be reached from the
  pod network. Use a port-forward:

  ```bash
  kubectl -n decdn port-forward pod/decdn-node-1-0 9191
  DECDN_ADMIN_URL=http://127.0.0.1:9191 decdn node health
  ```

## Monitoring

The chart ships the deCDN Grafana dashboards and Prometheus alert rules in
`files/monitoring/`, which in this repo links to
[`monitoring/decdn-node/`](https://github.com/decdn/devops/blob/main/monitoring/README.md).
With the Prometheus Operator and a Grafana sidecar (kube-prometheus-stack), turn them on next to the
ServiceMonitor:

```yaml
metrics:
  networkPolicy:
    from:
      - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: monitoring}}
  serviceMonitor:
    enabled: true
    deploymentEnvironment: prod        # feeds the dashboards' $env variable
    labels: {release: kube-prometheus-stack}   # whatever your serviceMonitorSelector needs
  prometheusRule:
    enabled: true
    labels: {release: kube-prometheus-stack}   # ruleSelector
  grafanaDashboards:
    enabled: true                      # label/labelValue must match the sidecar's
```

- The alert rules and dashboards select across **every** node Prometheus scrapes, and
  the dashboards have fixed uids. Enable `prometheusRule` and `grafanaDashboards` on
  **one** release per Prometheus/Grafana, or alerts fire once per release and
  dashboards collide.
- `metrics.serviceMonitor.jobLabel` (default `decdn-node`) is the `job` the dashboards
  and the `DecdnNodeDown` alert expect. `region` comes from `config.identity.region`.
- `DecdnNodeDown` also fires when a node's `up` stops arriving: a pod replacement that
  takes longer than its `for:` (1m) pages, and scaling a release to zero or changing
  `jobLabel` fires for up to a day. Silence it for planned work
  ([monitoring README](https://github.com/decdn/devops/blob/main/monitoring/README.md#the-down-alerts)).
- Loki and Tempo panels stay empty unless the node's logs and traces reach those
  backends; the chart ships neither.

## Probes and lifecycle

- **The startup probe asks the admin RPC.** The default `startupProbe` runs
  `decdn node health` (the CLI the image ships, as the Compose healthcheck does). The
  admin RPC starts only once boot has finished: RPC preflight, identity and keystore
  load, cache and endpoint build, then the chain bring-up (CapacityBond registry and
  slash-watcher enumerations, the first ContentBlacklist sync and DHT bootstrap).
  - The default `startupProbe` allows 10 minutes (5s × 120), upstream's own budget for
    retrying the boot chain reads, then restarts the container. A slow RPC delays
    readiness.
  - It needs the admin RPC: the render fails when `config.observability.admin_port` is
    `0` and the default `startupProbe` is in use. Replace its handler with
    `startupProbe.exec: null` plus an `httpGet` on `/metrics`, which then proves only
    that the listener is up.
  - A failed bring-up, such as an unreachable RPC, exits the container and Kubernetes
    restarts it.
- **Readiness and liveness read `/metrics`.** There is no `/health` HTTP route. Kubernetes
  runs both only after the startup probe passes. From the decdn release that adds
  `decdn_node_boot_ready`, `/metrics` answers from process start, with the gauge at `0`
  until boot finishes, so an `httpGet` on it proves only that the listener is up. The
  `DecdnNodeBootStuck` alert ([`monitoring/decdn-node/`](https://github.com/decdn/devops/blob/main/monitoring/decdn-node/prometheus-alerts.yml))
  reads the gauge and fires on a boot that never finishes.
  - **Overriding a probe's handler.** Helm merges your values into the defaults, so set
    the default handler to `null` (for example `startupProbe.exec: null`); a probe with
    two handlers fails the render. An older values file that copies the earlier
    `httpGet` startupProbe therefore fails until it nulls `exec`. Once it does, its pod
    can go Ready while the node is still booting.
  - **Ready and serving are moments apart.** The paid-delivery QUIC protocols register
    just after boot, once the first ContentBlacklist sync (part of boot) has passed. A
    pod whose startupProbe is an `httpGet` can go Ready before that; check the logs
    before counting on traffic.
- **SIGTERM runs a graceful drain.** `terminationGracePeriodSeconds` defaults to 300, the
  role's `TimeoutStopSec`. Killing a pod mid-drain loses paid deliveries, so do not
  force-delete it.
- **A config the daemon rejects recovers without a manual delete.** Every `node.toml`
  section rejects unknown keys, so a typo in `config` crash-loops the pod. The
  StatefulSet uses `podManagementPolicy: Parallel`, so a fixed `helm upgrade` (or a
  `helm rollback`) replaces the crash-looping pod. Under the `OrderedReady` default the
  controller would wait for that pod to become Ready first, and you would have to
  delete it by hand.
- **`persistence.size` is fixed at install.** It lives in the StatefulSet's
  `volumeClaimTemplates`, which Kubernetes does not let an upgrade change, so a new value
  fails `helm upgrade`. To grow the data volume (the StorageClass must have
  `allowVolumeExpansion: true`), resize the claim, recreate the StatefulSet object
  without touching the pod, then set `persistence.size: 40Gi` in your values file
  (not with `--set`, or the next upgrade without it reverts the size and fails) and
  upgrade:

  ```bash
  kubectl -n decdn patch pvc data-decdn-node-1-0 \
    -p '{"spec":{"resources":{"requests":{"storage":"40Gi"}}}}'
  kubectl -n decdn delete statefulset decdn-node-1 --cascade=orphan
  helm upgrade decdn-node-1 charts/decdn-node -n decdn -f values-node-1.yaml
  ```

  The pod keeps running throughout; the upgraded StatefulSet adopts it. A CSI driver
  that expands only offline grows the filesystem once the pod is deleted and recreated
  (`kubectl -n decdn delete pod decdn-node-1-0`; the StatefulSet recreates it). The
  same orphan-and-upgrade step applies to an install made from this repo's `main`
  before `podManagementPolicy` and `serviceName` changed (both are immutable too); the
  adopted pod restarts once if the pod template changed.
- **Config changes roll the pod** through the ConfigMap checksum. Secret changes do not:
  after rotating the keystore or RPC URL, run
  `kubectl rollout restart statefulset/<release>`. The daemon's partial
  SIGHUP hot reload (`log_level`, `pinned_hashes`, `[security]`, `[content]`,
  `[load_shed]`) is not used, because a ConfigMap update reaches the mounted file with a
  delay and a restart is deterministic.

## On-chain onboarding

The node serves paid traffic only after it is staked and registered (ADR 019 Phase 2).
That is a manual operator step, as it is for the Ansible path. Run `decdn setup`, which
supports `--dry-run`, from your workstation against the same keystore you put in the
Secret. Pass the node's public QUIC address with `--multiaddr` (see [Network](#network)):
from inside the pod the node cannot see it, and without the flag `decdn setup` registers
the public address of the machine it runs on, if it has one, which is not the node's.
It takes `--mbps` and `--region` too, and, like every on-chain command, reads the RPC
endpoint from `--rpc-url` or its config's `blockchain.rpc_url`, never `DECDN_RPC_URL`
([Running on-chain commands](https://github.com/decdn/devops/blob/main/docs/lifecycle.md#running-on-chain-commands)).

## Development

```bash
make lint-helm       # helm lint --strict, positive/negative render tests, kubeconform, schema keys
make security-helm   # KICS over the rendered manifests (fail on HIGH)
cli="$(scripts/fetch-decdn-cli.sh /tmp/decdn)" && DECDN_CLI="$cli" make lint-helm
                     # also run the real `decdn config validate` on each ci/*.yaml render,
                     # with the newest decdn release of the appVersion line (signature-checked)
DECDN_CLI=../decdn/target/release/decdn make lint-helm
                     # the same, with a local decdn build
```

CI's `helm` job runs `make lint-helm` with the fetched binary, so every chart PR and
every decdn bump is validated against the pinned release's. Without `DECDN_CLI`,
`make lint-helm` reports `SKIPPED: decdn config validate`. Keep the fetch out of a
prefix assignment (`DECDN_CLI="$(…)" make …`): that drops its exit status, so a
failed fetch would skip the check rather than fail.

The `ci/*.yaml` values files mirror the three plays of the molecule `schema` scenario:
every knob with an S3 origin, the multi-origin list, and resolve-only discovery. When you
add a knob to one, add it to the other.
