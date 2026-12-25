# Monitoring assets

The deCDN Grafana dashboards and reference Prometheus alert rules, maintained here:
`decdn-node/` for the node, on every deploy path, `sponsord/` for the onboarding
sponsor, `iroh-relay/` for the self-hosted iroh relay and `iroh-dns-server/` for the
self-hosted iroh DNS server, all three on the Ansible and Compose paths, and
`decdn-gateway/` for the public gateway, on the Ansible path. The node's metric surface is documented in
upstream `decdn/decdn`'s `adr/appendix-observability.md`. The node's assets were
imported from `decdn/decdn` (MIT OR Apache-2.0) at `20db95ef`; distributed here under
this repo's MIT license. sponsord's were written here.

| File | What it is |
|------|------------|
| `decdn-node/grafana-dashboard.json` | Fleet overview (`uid: decdn-poc-overview`): status, delivery funnel, slash safety, logs and traces. |
| `decdn-node/dashboard-delivery.json` | Delivery and cache (`uid: decdn-delivery`): serve leg, paying pull leg, cache, origin, warming. |
| `decdn-node/dashboard-chain.json` | Chain, payments and slash safety (`uid: decdn-chain`): watcher liveness, chain RPC, registries, payments, settlement re-anchor. |
| `decdn-node/dashboard-node.json` | Single-node drilldown (`uid: decdn-node`): host, process, iroh transport, DHT and probe, logs, traces. |
| `decdn-node/prometheus-alerts.yml` | Rule groups `decdn-slash-safety`, `decdn-liveness`, `decdn-delivery`. A rule with a matching runbook section carries a `runbook_url` into upstream's `docs/runbook.md`. |
| `decdn-node/prometheus-alerts_test.yml` | promtool unit tests for `DecdnNodeDown`, `DecdnCapacityBondRegistryResyncFailing`, `DecdnBuyerTopupUnresolved`, `DecdnRedemptionMaybeBroadcast`, `DecdnNodeClockSkew`, `DecdnSettlementLedgerWriteFailing`, `DecdnSettlementReanchorBacklog`, `DecdnSettlementReanchorLowerDeposit`, `DecdnOperatorGasLow`, `DecdnOperatorGasReadFailing`, `DecdnNodeBootStuck`, `DecdnNodeRestartLoop`, `DecdnDiskLow`, `DecdnLaneFlushFailures` and `DecdnCacheSizeMeasureFailing` (run by `make lint-helm`; the chart's `.helmignore` keeps them out of the package). |
| `sponsord/` | The onboarding sponsor's dashboard and alert rules ([below](#sponsord)). Not rendered by the chart. |
| `iroh-relay/` | The iroh relay's dashboard and alert rules ([below](#iroh-relay)). Not rendered by the chart. |
| `iroh-dns-server/` | The iroh DNS server's dashboard and alert rules ([below](#iroh-dns-server)). Not rendered by the chart. |
| `decdn-gateway/` | The public gateway's dashboard and alert rules ([below](#public-gateway)). Not rendered by the chart. |

**Editing.** Every `decdn_*` series a panel or rule names must be one `decdn-node`
exports; nothing in CI checks this. See
[`.claude/skills/grafana-dashboards/SKILL.md`](../.claude/skills/grafana-dashboards/SKILL.md)
for the name check, the query traps and the publishing steps. Run `make lint-helm`
after any edit: it runs `promtool check rules` on every `prometheus-alerts.yml`
(PromQL syntax, duplicate keys), `promtool test rules` on each
`prometheus-alerts_test.yml` beside it, and checks that every dashboard parses and has
its own uid. The chart packages everything in `decdn-node/` but what its
`.helmignore` drops (`*_test.yml`), and `make lint-helm` allows only `*.json` and
`prometheus-alerts.yml` in the package, so anything else belongs elsewhere or in
that `.helmignore`.

## The `*Down` alerts

`DecdnNodeDown`, `SponsordDown`, `IrohRelayDown`, `IrohDnsServerDown` and `DecdnGatewayDown` fire on `up == 0`, and also on an
instance whose `up` stopped arriving after it reported in the last day.

- **Why.** On the Ansible path, and with Compose's `alloy` profile, the scraper is
  the Alloy agent on the same host, so when the host, its network or Alloy dies, no
  `up == 0` is ever written. The absence arm is what catches that outage. A central
  Prometheus (the chart's ServiceMonitor, or your own on Compose) writes `up == 0`
  itself, and there the arm fires once the target leaves service discovery.
- **When.** Without a staleness marker (a dead host), about 5 minutes (Prometheus's
  lookback) plus the rule's `for:` after the last sample. With one (the target left
  service discovery), after the `for:`.
- **How long.** It resolves a day after the last sample, even if the target is
  still down.
- **What it carries.** Both arms reduce to `job` and `instance` (and `namespace` for
  the node), so those, `component` and `severity` are the alert's only labels: route
  on them, not on `region` or `deployment_environment`. A changed label on a live
  target does not fire, and a target fires once even when an older label set is
  still in the window.
- **Silence it** before you decommission a host, move a service to a new inventory
  host, drop its profile from a Compose host's `COMPOSE_PROFILES` (Alloy stops
  scraping it), or rename its `job` (`grafana_alloy_*_job`,
  `metrics.serviceMonitor.jobLabel`) or `instance` (`ALLOY_INSTANCE_ID` on Compose):
  the old series fires for a day. On Kubernetes, the same goes for
  scaling a release to zero, or uninstalling one while another release still
  carries the rules. A pod replacement that takes longer than the `for:` (1m) pages.

## On Kubernetes

The chart renders `decdn-node/` when asked (see the
[chart README](../charts/decdn-node/README.md#monitoring)); it reads the files through
`charts/decdn-node/files/monitoring`, a symlink to `decdn-node/` that `helm package`
turns into regular files. `metrics.prometheusRule.enabled` creates a `PrometheusRule`, and
`metrics.grafanaDashboards.enabled` creates one sidecar-labelled ConfigMap per
dashboard. `metrics.serviceMonitor` adds the target labels they select on (`job`,
`region`, `deployment_environment`, `instance`).

## On the Ansible and Compose paths (Grafana Cloud)

The `grafana_alloy` role already stamps the labels these assets expect: the node's
metrics carry `job="decdn-node"`, `region` and `deployment_environment`; machine
metrics and logs carry `job="integrations/node_exporter"`. Compose's `alloy` profile
runs a configuration generated from the role's template
([compose/README.md](../compose/README.md#grafana-cloud-alloy)), with the same labels,
and its containers' journal lines carry the units the roles install
(`unit="decdn-node.service"`, `unit="sponsord.service"`, …), so the log panels match
on both. So:

- **Dashboards:** in Grafana, *Dashboards → New → Import*, upload each
  `decdn-node/*.json`, and
  pick your Prometheus, Loki and Tempo datasources for the `DS_*` variables. Loki and
  Tempo panels stay empty unless logs and traces are shipped.
- **Alerts:** load `decdn-node/prometheus-alerts.yml` as a rule group, e.g. with
  `mimirtool rules load decdn-node/prometheus-alerts.yml` against your Grafana Cloud Prometheus
  endpoint, or through *Alerting → Alert rules → Import*.

## sponsord

`sponsord/` holds the same pair for the deCDN onboarding sponsor (decdn/decdn's `sponsord` crate),
which runs on the Ansible and Compose paths only. The chart never renders it: its
`files/monitoring` symlink reaches `decdn-node/` alone, and `make lint-helm` checks that
the packaged chart carries nothing else.

| File | What it is |
|------|------------|
| `sponsord/dashboard-sponsord.json` | `uid: decdn-sponsord`: pool balance, the top-up hold, keeper reads and top-ups, capabilities issued, errors by code, the daemon's and the onramp's logs. |
| `sponsord/prometheus-alerts.yml` | Rule group `sponsord`: down, keeper failing, a stale pool read (or none since start), a held top-up (and one held over 2 h), an empty pool, sponsord's own request errors. `runbook_url` points at upstream's `docs/sponsord/operator.md`, "Monitor". |

They select `job="sponsord"`, which the `grafana_alloy` role (and Compose's `alloy`
profile) stamps on sponsord's
`/metrics` (`grafana_alloy_sponsord_job`); log panels select `unit="sponsord.service"`
and `unit="sponsord-onramp.service"` with the `level` label the role parses. Import
them as above, e.g. `mimirtool rules load sponsord/prometheus-alerts.yml`. Every
`sponsord_*` series they name must be one upstream's `crates/sponsord/src/metrics.rs`
exports; `make lint-helm` runs `promtool check rules` on the rules and the unit tests
in `sponsord/prometheus-alerts_test.yml`, and checks the dashboard's uid.

The treasury wallet's own USDC and gas balance, which pays every top-up, is not
covered: sponsord does not export it. Watch that address with a balance exporter of
your own; `SponsordKeeperFailing` is the symptom when it runs dry.

## iroh relay

`iroh-relay/` holds the same pair for the self-hosted iroh relays
([`roles/iroh_relay`](../ansible/roles/iroh_relay/README.md)), which run on the Ansible
path and as Compose's `relay` profile. The chart never renders it.

| File | What it is |
|------|------------|
| `iroh-relay/dashboard-iroh-relay.json` | `uid: decdn-iroh-relay`: up, connected clients, connections per day, open QAD connections, relayed bandwidth and packets (and drops), connects, https connections and errors, QUIC address discovery, rate limiting, the relay's log. |
| `iroh-relay/prometheus-alerts.yml` | Rule group `iroh-relay`: down, most https connections erroring, most QAD handshakes failing (both point at the certificate), dropping relayed packets, rate limiting (info). |
| `iroh-relay/exported-metrics.txt` | The `/metrics` of the pinned `iroh-relay` release. `make lint-helm` fails on a `relayserver_*` name the dashboard or rules use that is not in it. |

They select `job="iroh-relay"`, which the `grafana_alloy` role stamps on the relay's
`/metrics` (`grafana_alloy_iroh_relay_job`); the log panel selects
`unit="iroh-relay.service"` with the parsed `level`. On Compose, the `alloy` profile
on the relay's host scrapes `127.0.0.1:9092/metrics` as `job="iroh-relay"` and labels
the container's journal lines `unit="iroh-relay.service"`, so the dashboard and its
log panel work unchanged; without that profile, the scrape is your own. Import them
as above, e.g.
`mimirtool rules load iroh-relay/prometheus-alerts.yml`. `make lint-helm` also runs
`promtool check rules` and the unit tests in `iroh-relay/prometheus-alerts_test.yml`.

The certificate's expiry is not covered: iroh-relay renews it itself but exports
nothing about it. Watch `https://<hostname>/healthz` with a blackbox or synthetic check
of your own.

## iroh DNS server

`iroh-dns-server/` holds the same pair for the self-hosted iroh DNS server
([`roles/iroh_dns_server`](../ansible/roles/iroh_dns_server/README.md)), the pkarr
relay nodes publish to and the DNS server clients resolve them through. It runs on
the Ansible path and as Compose's `dns` profile. The chart never renders it.

| File | What it is |
|------|------------|
| `iroh-dns-server/dashboard-iroh-dns-server.json` | `uid: decdn-iroh-dns-server`: up, publishes and DNS requests per day, zones cached, mean HTTP duration, pkarr publishes (update and no-op), the record store, DNS requests by transport, lookups by answer, HTTP requests, the server's log. |
| `iroh-dns-server/prometheus-alerts.yml` | Rule group `iroh-dns-server`: down, lookup errors rising against the server's own last day, publishes stopped (no pkarr put in 30 minutes after some in the last day; nodes republish every 5). |
| `iroh-dns-server/exported-metrics.txt` | The `/metrics` of the pinned `iroh-dns-server` release. `make lint-helm` fails on a `dns_server_*` name the dashboard or rules use that is not in it. |

They select `job="iroh-dns-server"`, which the `grafana_alloy` role stamps on the
server's `/metrics` (`grafana_alloy_iroh_dns_server_job`); the log panel selects
`unit="iroh-dns-server.service"` with the parsed `level`. On Compose, the `alloy`
profile on the server's host scrapes `127.0.0.1:9117/metrics` as
`job="iroh-dns-server"` and labels the container's journal lines
`unit="iroh-dns-server.service"`, so the dashboard and its log panel work unchanged;
without that profile, the scrape is your own. Import them as above, e.g.
`mimirtool rules load iroh-dns-server/prometheus-alerts.yml`. `make lint-helm` also
runs `promtool check rules` and the unit tests in
`iroh-dns-server/prometheus-alerts_test.yml`.

The lookup-error rule is a rise, not a share: the server counts every answer other
than NOERROR and NXDOMAIN as an error, including the NOTIMP it gives a scanner's
UPDATE or STATUS probe, so a public udp/53 has a steady floor of them. A failing
record store answers REFUSED, which counts too. A query for a name outside its
origins is NXDOMAIN and an AXFR is NOERROR with no answer, so both count as not
found. In a server's first ~8 hours its day's baseline is short, and any steady
error rate over the floor fires.

`IrohDnsServerNoPublishes`, like the `*Down` alerts, fires for up to a day on a
server that went quiet on purpose: silence it before you re-point the nodes
elsewhere, decommission the host, or drop `dns` from a Compose host's
`COMPOSE_PROFILES` ([docs/lifecycle.md](../docs/lifecycle.md#iroh-dns-server)).

The certificate's expiry is not covered: iroh-dns-server renews it itself but
exports nothing about it. Watch `https://<hostname>/healthz` with a blackbox or
synthetic check of your own, and DNS from outside the host with `dig`: the server
itself (`dig @<hostname> <hostname> SOA`) and the delegation through a public
resolver (`dig <hostname> SOA`). `IrohDnsServerNoPublishes` is the
symptom when nodes cannot reach the https listener.

## Public gateway

`decdn-gateway/` holds the same pair for the public gateway
([`roles/decdn_gateway`](../ansible/roles/decdn_gateway/README.md)), which runs on the
Ansible path. The chart never renders it.

| File | What it is |
|------|------------|
| `decdn-gateway/dashboard-decdn-gateway.json` | `uid: decdn-gateway`: up, requests served and bytes per day, pulls in flight, 503s per day, requests per minute by answer, bandwidth, the allowance (402) and pool (503) refusals, pointer updates, the gateway's log. |
| `decdn-gateway/prometheus-alerts.yml` | Rule group `decdn-gateway`: down, the pool cannot pay (503, critical), the daily allowance spent (402), most pulls failing (502). |
| `decdn-gateway/exported-metrics.txt` | The gateway's metrics from the pinned decdn release. `make lint-helm` fails on a name the dashboard or rules use that is not in it. |

They select `job="decdn-gateway"`, which the `grafana_alloy` role stamps on the
gateway's metrics listener (`grafana_alloy_decdn_gateway_job`); the log panel selects
`unit="decdn-gateway.service"` with the parsed `level`. Import them as above, e.g.
`mimirtool rules load decdn-gateway/prometheus-alerts.yml`. `make lint-helm` also runs
`promtool check rules` and the unit tests in `decdn-gateway/prometheus-alerts_test.yml`.

Not covered: the wallet's balance (the gateway exports none; `DecdnGatewayPoolCannotPay`
is the symptom) and the certificate's expiry (lego renews it from a timer; watch
`https://<domain>/` with a blackbox check of your own).
