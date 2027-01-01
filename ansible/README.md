# ansible — deCDN deployment

Declarative Ansible project for deploying deCDN nodes, one or a fleet, over a
hardened host baseline. The roles and these playbooks also ship as two collections on
Ansible Galaxy: [`decdn.node`](https://galaxy.ansible.com/ui/repo/published/decdn/node/) (what a node operator runs) and
[`decdn.publisher`](https://galaxy.ansible.com/ui/repo/published/decdn/publisher/) (what a publisher runs beside its
origin nodes), so a fleet can run from a private repository that holds only its
inventory, with the collections in place of this project: start from the
[root README's quickstart](../README.md#quickstart-ansible-from-galaxy), and translate the
`make` targets below with
[From `make` to `ansible-playbook`](../examples/collection-fleet/README.md#from-make-to-ansible-playbook)
(`make deploy-node LIMIT=<host>` is `ansible-playbook decdn.node.node -l <host>`). How
the collections are built:
[Packaging as Galaxy collections](#packaging-as-galaxy-collections-decdnnode-decdnpublisher).

| Playbook | Purpose | Make target |
|----------|---------|-------------|
| **`site.yml`** | Everything in the inventory: `node.yml`, then `publisher.yml`. | `make check` / `make deploy` |
| **`node.yml`** | **Node operators.** Harden the host and deploy a public deCDN **cache node** (`decdn-node`) on hosts in `decdn_nodes` that are not in `decdn_origin_nodes`. | `make check-node` / `make deploy-node` |
| **`publisher.yml`** | **Publishers.** `origin.yml`, `sponsord.yml`, `iroh_relay.yml`, `iroh_dns_server.yml` and `decdn_gateway.yml`, in that order. | `make check-publisher` / `make deploy-publisher` |
| `origin.yml` | Harden the host and deploy a publisher's **origin node**: `decdn-node` with an origin backend, on hosts in `decdn_origin_nodes` (a child of `decdn_nodes`). Refuses an origin outside `decdn_nodes` or without a backend. | `make check-origin` / `make deploy-origin` |
| `backup.yml` | Encrypted backup of a node's identity or full state, of sponsord's credentials and of a gateway's wallet and namespace pointers. | `make backup` |
| `decommission.yml` | Stop a node, an iroh relay, an iroh DNS server, a public gateway, the onramp and sponsord and remove their services (keeps the keys; no on-chain steps). | `make decommission` |
| `sponsord.yml` | Harden the host and deploy **sponsord**, the onboarding sponsor, on hosts in `sponsord_hosts`, with or without a node; then its public **sponsord-onramp** (behind nginx) on hosts in `sponsord_onramp_hosts`. Also run by `publisher.yml`. | `make check-sponsord` / `make deploy-sponsord` |
| `iroh_relay.yml` | Harden the host and deploy a self-hosted **iroh relay** (`iroh-relay`), the fallback path for peers that cannot hole-punch, on hosts in `iroh_relay_hosts`. Also run by `publisher.yml`. | `make check-relay` / `make deploy-relay` |
| `iroh_dns_server.yml` | Harden the host and deploy a self-hosted **iroh DNS server** (`iroh-dns-server`), the pkarr relay and DNS server nodes are discovered through, on hosts in `iroh_dns_server_hosts`. Also run by `publisher.yml`. | `make check-dns` / `make deploy-dns` |
| `decdn_gateway.yml` | Harden the host and deploy a **public gateway** (`decdn gateway --public-url`) on a domain of your own, behind nginx with a wildcard certificate, on hosts in `decdn_gateway_hosts`. Also run by `publisher.yml`. | `make check-gateway` / `make deploy-gateway` |

```
baseline        host hardening: DevSec os/ssh, nftables default-deny inbound,
   │            fail2ban, unattended-upgrades, chrony, an admin sudo user
   ├─ grafana_alloy   opt-in Grafana Cloud agent (metrics, journald, traces), loopback-only
   ├─ decdn_node      public QUIC udp/4433; metrics + admin loopback; signed-tarball or
   │                  local-build install; hardened systemd unit; backup/decommission
   ├─ sponsord        treasury signer + PaymentPool keeper; loopback API; DynamicUser
   │  │               unit with systemd credentials; standalone or beside a node
   │  └─ sponsord_onramp  the public gate + installers on sponsord's host; loopback
   │                      listener behind nginx (lego HTTP-01 TLS, tcp/80 + tcp/443)
   ├─ iroh_relay      self-hosted iroh relay; its own Let's Encrypt TLS on tcp/80 +
   │                  tcp/443, QUIC address discovery udp/7842; loopback metrics
   ├─ iroh_dns_server self-hosted pkarr relay + DNS server for node discovery; its own
   │                  Let's Encrypt TLS on tcp/443, DNS on udp+tcp/53; loopback metrics
   └─ decdn_gateway   public HTTP gateway on loopback, paying from its own pool;
                      nginx in front (tcp/80 + tcp/443, lego wildcard certificate)
```

## Security model

The repo-wide model is in the [root README](../README.md#security-model). What is
specific to this path:

- **nftables is the firewall.** SSH plus the node's **udp/4433** (via
  `baseline_extra_inbound`) are the only holes, plus **tcp/80 + tcp/443** for nginx on a
  `sponsord_onramp_hosts` host, **tcp/80, tcp/443 + udp/7842** for the relay on an
  `iroh_relay_hosts` host and **tcp/443, udp/53 + tcp/53** for the DNS server on an
  `iroh_dns_server_hosts` host and **tcp/80 + tcp/443** for nginx on a
  `decdn_gateway_hosts` host; metrics 9090, the admin RPC 9191, sponsord 8090, the
  onramp 8080, the relay's metrics 9092, the DNS server's metrics 9117 and health
  listener 9118, and the gateway 8484 and its metrics 9094 stay loopback. Baseline turns off `os_hardening`'s ufw config template
  (`ufw_manage_defaults: false`) so a misleading DROP-policy `/etc/default/ufw` is never
  written. Do not install or enable ufw: it would replace the nftables ruleset and drop
  QUIC and SSH.
- **Two homes for the RPC URL**: a `0600 /etc/decdn/decdn.env` written on the host
  (preferred; the role gates on it but never reads it back), or a git-ignored
  `host_vars/<node>/secret.yml` the role renders into that same file. Details:
  [`roles/decdn_node/README.md` § Secrets](roles/decdn_node/README.md#secrets).
- **DevSec hardening can't sever the node.** Baseline overrides a few `os_hardening` sysctls so hardening can't sever node
  connectivity: it preserves IPv6 RA/autoconf (`baseline_preserve_ipv6_autoconf`, so
  SLAAC-assigned addresses survive) and can loosen reverse-path filtering for multi-homed
  hosts (`baseline_rp_filter_loose`).

## Requirements

- Control machine: **Ansible ≥ 2.15**, `ansible-lint`, `yamllint`.
- Target: **Debian 12 (bookworm) / 13 (trixie)** or **Ubuntu 24.04 (noble) / 26.04
  (resolute)** host(s), x86_64 or aarch64, reachable over SSH with a sudo-capable user.
  `make molecule` converges `decdn_node` on all four (`grafana_alloy`'s install path on
  Debian 12 only); `baseline` is verified on real
  hosts (see `roles/baseline/README.md` § Platforms).
  - **Ubuntu sudo-rs note:** 25.10+ (and 26.04) ship `sudo-rs` as the default `sudo`,
    which doesn't honor the custom `-p` become prompt Ansible relies on — so
    `--ask-become-pass` hangs with "Timeout waiting for privilege escalation prompt". On
    an affected host uncomment `ansible_become_exe: /usr/bin/sudo.ws` for that host in
    `hosts.yml` (see the note in `inventory/hosts-node.yml.example`) to route become through
    classic sudo.

## Setup

```bash
cd ansible
make deps                                    # vendor pinned collections into ./collections
cp inventory/hosts-node.yml.example inventory/hosts.yml       # node operators
cp inventory/hosts-publisher.yml.example inventory/hosts.yml  # or publishers
$EDITOR inventory/hosts.yml                   # set your hosts
$EDITOR inventory/group_vars/all.yml          # optional: override admin user/keys, allowlists
```

The per-node **secret** (`decdn_rpc_url`, which may embed a provider API key, plus any
environment-borne secrets like AWS keys for an S3 origin) has two homes — pick one.
**Preferred:** provision a `0600 /etc/decdn/decdn.env` on the target host and leave
`decdn_rpc_url` empty, so nothing sensitive is stored on or transits this machine. The role
then leaves that file's contents alone, enforcing only `0600 decdn:decdn`. Full commands and
the file format are in
[`roles/decdn_node/README.md` § Secrets](roles/decdn_node/README.md#secrets) — the single
canonical copy; don't duplicate them here.

**Or** carry it in inventory, and the role authors `decdn.env` from those values on every run:

```bash
HOST=decdn-node-1   # or origin-1, the publisher example's host
cp inventory/host_vars/$HOST/secret.yml.example inventory/host_vars/$HOST/secret.yml
$EDITOR inventory/host_vars/$HOST/secret.yml   # set decdn_rpc_url
```

The role fails loud when neither exists, and — once it has recorded a checksum for the file —
when the two would collide: an inventory value that would discard a host-side edit, or an
empty `decdn_rpc_url` that turns out to mean "`secret.yml` went missing" rather than "the host
owns this file".

`inventory/hosts.yml` is git-ignored. This repo is public, and real host IPs never belong in
it.

### Private fleet inventory

To track a real fleet, keep its inventory in a **private overlay** outside this repo and
point the deploy targets at it:

```bash
mkdir -p ../../decdn-fleet                                  # a PRIVATE repo/dir
cp inventory/hosts-node.yml.example ../../decdn-fleet/hosts.yml  # then fill it in
make check  INVENTORY=../../decdn-fleet/hosts.yml LIMIT=<host>
make deploy INVENTORY=../../decdn-fleet/hosts.yml LIMIT=<host>
```

Ansible loads `group_vars/` and `host_vars/` from beside whichever `hosts.yml` you pass, so
the overlay carries its own: create them next to its `hosts.yml`, starting from the public
`inventory/group_vars/` and `inventory/host_vars/` templates. Git-ignore
`host_vars/*/secret.*` in the private repo, so it never tracks a per-node secret (and
`group_vars/*/secret.*` for a secret a whole group shares; a `group_vars/<group>/`
directory silently replaces a `group_vars/<group>.yml` beside it, so move that file to
`<group>/main.yml` first). To share those secrets through the private repo instead,
commit them ansible-vault encrypted as `vault.yml` beside where `secret.yml` would go,
and export `ANSIBLE_VAULT_PASSWORD_FILE` before `make check`/`make deploy` (not
`ANSIBLE_ARGS=--ask-vault-pass`, which the targets' `LIMIT` guard also passes to its own
`ansible-playbook` run, so it asks twice):
[`examples/collection-fleet/README.md` § Encrypted secrets](../examples/collection-fleet/README.md#encrypted-secrets-optional)
covers the password, and has a pre-commit hook and CI step worth copying into the
overlay. Both assume the vars live under `inventory/`: with `group_vars/` and
`host_vars/` beside the overlay's `hosts.yml`, as here, drop the `inventory/` prefix
from the hook's `files:` and `exclude:` regexes and from the CI step's `git ls-files`
pathspecs, or the hook skips the overlay's vault files and the CI step finds none and
never uses the password. This repo is public, so it git-ignores `vault.*` under
`inventory/`. The public
`inventory/group_vars/` and `inventory/host_vars/` are **not** loaded for it. (Deploying from
the Galaxy collections instead? [`examples/collection-fleet/`](../examples/collection-fleet/README.md)
is a ready-made private repository for that path, inventory templates and `.gitignore` included.) Add child groups
of your own when hosts differ by group (disk size, an egress cap on metered bandwidth), each
with a `group_vars/<group>.yml`. Origins go in `decdn_origin_nodes`, as a child of
`decdn_nodes` (see `inventory/hosts-publisher.yml.example`). Settings every host needs regardless of
inventory, currently the public firewall holes (the node's udp/4433, tcp/80 + tcp/443
for nginx on `sponsord_onramp_hosts` with `sponsord_onramp_proxy: nginx`, tcp/80 +
tcp/443 on `iroh_relay_hosts` plus udp/7842 unless
`iroh_relay_enable_quic_addr_discovery` is false, tcp/443 + udp/53 + tcp/53 on
`iroh_dns_server_hosts`), live in
`playbooks/group_vars/`, so an overlay can't drop them: `all.yml` builds the list from the
host's groups and each group's file (`decdn_nodes.yml`, `decdn_origin_nodes.yml`,
`sponsord_hosts.yml`, …) applies it. Override
`baseline_extra_inbound` per host in `host_vars` if you have to. Playbook group_vars beat
inventory group_vars.

By default baseline **deploys you as yourself**: the runner (your control-machine `$USER` +
its autodetected `~/.ssh` key, `id_ed25519` > `ecdsa` > `rsa`) is prepended as the head of
the one operator list, `baseline_sudo_users`. Add other admins there — list yourself (same
name) to override the auto-detected head with explicit keys. Set
`baseline_sudo_autodetect_runner: false` to skip the runner and provision only the explicit
list (e.g. from CI). baseline **asserts a non-root account with a key resolves** before
`ssh_hardening` disables root + password login, so you can't lock yourself out.

The inventory template sets **no `ansible_user`**, so Ansible connects as your local `$USER`
— the same account baseline creates. That account doesn't exist yet on a fresh box, so
bootstrap each new host once as a sudo-capable user (root, or the image's default user such
as `ubuntu`):

```bash
make deploy LIMIT=decdn-node-1 ANSIBLE_ARGS='-u root'   # first converge only; swap root for your image's bootstrap user
make deploy LIMIT=decdn-node-1                          # every run after that first converge succeeds
```

Set a per-host `ansible_user` only when the admin account's name differs from your `$USER`
(you listed a different name in `baseline_sudo_users`) or you set
`baseline_sudo_autodetect_runner: false`. Never set it to the bootstrap user: an inventory
`ansible_user` beats `-u`, and root login is gone after the first converge. For the same
reason, add a per-host `ansible_user` only after that host's bootstrap run, or `-u` is
ignored on the first converge.

---

## Deploy the deCDN node (primary)

**Prerequisites** (see `roles/decdn_node/README.md` for the full flow):

1. **Binaries.** Pick `decdn_node_install_method`:
   - **`release`** (the default) downloads the release tarballs from
     `decdn_node_release_base` and verifies them against the GPG-signed `SHA256SUMS`.
     `decdn_node_version` defaults to the decdn/decdn release line this repo pins (the
     role's `defaults/main.yml`, `"X.Y"`): each run installs the line's newest
     finished release, so a patch release arrives with the next deploy. Set an exact
     `"X.Y.Z"` to hold a host on one release. The sponsord roles and the gateway role
     pin the same decdn/decdn line the same way (`sponsord_version`,
     `sponsord_onramp_version`, `decdn_gateway_version`).
   - **`source`** clones `decdn_node_source_repo` (default `decdn/decdn` on GitHub) at
     `decdn_node_source_ref` (any tag, branch or SHA) **on the node** and builds it there
     as an unprivileged `decdn-build` user, in a fresh environment per commit, with a
     sha256-pinned rustup and the toolchain the commit's `rust-toolchain.toml`
     pins. No control-machine toolchain needed; the host pays the build in time,
     RAM and disk.
   - **`manual`** copies `decdn-node` and `decdn` built on the control machine
     (`decdn_release_target_dir`, or both `decdn_node_manual_bin_src` and
     `decdn_cli_manual_bin_src`). Cross-compile for aarch64 hosts; the role derives
     each host's target from its architecture and checks the ELF before shipping.
2. **Per-node config** in `inventory/host_vars/<node>/main.yml` (committed): the binary
   sources, `decdn_region`, the cache origin, and the chain, as
   `decdn_network: arbitrum-sepolia`. The network profile supplies `chain_id` and every
   contract address from the role's mirror of upstream's deployment manifest
   ([`roles/decdn_node/README.md` § Network profiles](roles/decdn_node/README.md#network-profiles-decdn_network)),
   so nothing is hand-copied. Plus the one secret, the RPC URL: provisioned as
   `/etc/decdn/decdn.env` on the host (preferred, see [Setup](#setup)) or in a sibling
   git-ignored `secret.yml` (copy the shipped `host_vars/decdn-node-1/secret.yml.example`).
3. The **eth keystore + password file** provisioned on the host (operator step — the wallet
   must be funded + staked per the deCDN node-onboarding ADR, 019). As the `decdn` user,
   create the password file FIRST (`key-gen` reads it, never creates it), then generate the
   keys into the data dir — pass `--output-dir` explicitly (a bare `decdn key-gen` writes to
   `~/.decdn`, which the node won't read). Full copy-pasteable sequence: see
   [`roles/decdn_node/README.md`](roles/decdn_node/README.md) step 2. Or set
   `decdn_node_generate_keystore: true` to have the role do all of that on first converge
   (never overwriting existing material); funding + staking stay manual regardless.

```bash
make check          # dry run (--check --diff); asserts fire if required knobs are missing
make deploy         # provision + start every service in the inventory
make deploy-node    # node operators: the cache nodes only
make deploy-publisher  # publishers: origins, sponsord, relays, DNS servers only
```

All of them are **fleet-wide by default** — every host their playbooks target. Scope a run with
`LIMIT`:

```bash
make check  LIMIT=decdn-node-1                    # dry-run one host
make deploy LIMIT=decdn-node-1                    # converge one host
make deploy LIMIT='decdn-node-1,decdn-node-2'     # a list
make deploy LIMIT='!decdn-node-2'                 # any ansible host pattern
```

Quote the pattern at your own prompt — your shell runs before make does, and eats a bare
`!decdn-node-2` (history expansion) or `decdn-node-*` (globbing).

Use `LIMIT` when **bringing up a new node**: that host's first converge connects as the
bootstrap user (`ANSIBLE_ARGS='-u root'`, see [Setup](#setup) above), creates the operator
account and then lets `ssh_hardening` disable root + password login. Every later run
connects as your `$USER` with no flag. You do not want that bootstrap play — or its `-u root`
— reaching nodes already serving paid traffic. Same when re-running a single node after a config change, a failed play, or a
binary bump.

`make check`, `deploy` (and their `-node`, `-origin`, `-publisher`, … variants), `backup` and
`decommission` refuse to run if `LIMIT`, `ANSIBLE_ARGS` or `INVENTORY` reaches them from an
exported shell variable, or if `LIMIT` or `INVENTORY` expands empty: all ways a run looks
scoped but silently targets something else. They also refuse a run in which the playbook
selects no host, and a `LIMIT` that includes any host the playbook does not run on, both of
which Ansible itself reports as success: `make deploy-node LIMIT=<an origin>` or
`LIMIT='node-1,origin-1'` (an origin is deployed by `deploy-origin`), `make deploy-origin
LIMIT=<a cache node>`. For a group `LIMIT` that mixes kinds, subtract what the target does
not cover (`LIMIT='eu:!decdn_origin_nodes'`) or use `make deploy`
([`scripts/limit-guard.sh`](../scripts/limit-guard.sh)). `make decommission` additionally requires `LIMIT` on the command line.

`ANSIBLE_ARGS` passes anything else straight through. Quote the whole value at your prompt,
or make will read the extra words as its own goals and flags (a bare `-vv` is make's `-v`);
the recipe's shell then splits it back into separate flags, so inner quoting works. Write a
literal `$` as `$$`:

```bash
make deploy LIMIT=decdn-node-1 ANSIBLE_ARGS='--tags decdn_node -vv'
make deploy LIMIT=decdn-node-1 ANSIBLE_ARGS='--start-at-task="Install decdn-node + decdn CLI"'
```

> **Watch the PLAY RECAP.** A *well-formed* argument that selects nothing is not an error:
> `--tags decdn-node` (hyphen, vs the real `decdn_node`) runs zero tasks and still exits 0,
> and so does a `--limit` passed in `ANSIBLE_ARGS` (only `LIMIT` is checked). A malformed
> flag fails loudly; these do not. Confirm the recap lists the hosts you expected.

Then confirm:

```bash
systemctl status decdn-node
ss -lun | grep 4433            # public QUIC listener
ss -ltn | grep -E '9090|9191'  # metrics + admin — 127.0.0.1 ONLY
curl -s 127.0.0.1:9090/metrics # 200 once up
sudo -u decdn decdn node health --config /etc/decdn/node.toml   # admin RPC; full readiness needs on-chain registration
decdn config validate --config /etc/decdn/node.toml   # the role runs this too, on every deploy
```

The node serves paid traffic only **after** on-chain stake + registration (ADR 019
§2.2–2.3) — an operator action, not automated here, but no longer a raw contract call:
`decdn setup` walks the whole of Phase 2, and `decdn node bond` / `register` are the
primitives underneath it. All take `--dry-run`. See
[`roles/decdn_node/README.md`](roles/decdn_node/README.md#on-chain-onboarding).

### Grafana Cloud observability (opt-in)

A third role, `grafana_alloy`, installs a loopback-only
[Grafana Alloy](https://grafana.com/docs/alloy/) agent that ships the node's metrics, the
machine's own metrics, journald, the agent's health and the daemon's OTLP traces to your
Grafana Cloud org. One mirrored inventory flag drives both roles:

```yaml
decdn_grafana_cloud_enabled: true   # group_vars or host_vars
```

Only the API token is secret. It lives on each host in `0600 /etc/grafana-alloy.env`, or
in the git-ignored `secret.yml` as `grafana_alloy_api_token`. The endpoints and instance
IDs are ordinary inventory variables. Setup, token handling, upgrade notes, cost
guardrails and rollback: [`roles/grafana_alloy/README.md`](roles/grafana_alloy/README.md).
To import the deCDN dashboards and alert rules into that stack, see
[`monitoring/`](../monitoring/README.md).

### sponsord (optional)

The fourth role, `sponsord`, deploys the deCDN onboarding sponsor. It holds the
treasury wallet that owns a PaymentPool pool, signs capabilities for its onramp and
keeps the pool topped up. It needs no node. Put its host in the `sponsord_hosts` group:
a dedicated host or a node host listed in both groups. Then run
`make deploy-sponsord`; `make deploy` covers it too.

- **The treasury wallet** is yours to provision on the host, or, with
  `sponsord_generate_treasury_wallet: true`, the role creates it there and stops until
  you have funded it and opened its pool.
- **The API token** is generated on the host.
- **The RPC URL** is dual-homed like `decdn_rpc_url`.
- **Observability:** with Grafana Cloud on, Alloy scrapes sponsord on hosts in
  `sponsord_hosts` and the node on hosts in `decdn_nodes`
  (`playbooks/group_vars/all.yml`).

Setup and variables: [`roles/sponsord/README.md`](roles/sponsord/README.md).

Its public side, `sponsord-onramp` (the Turnstile gate, the installers, the capability API),
is the fifth role, `sponsord_onramp`. List the sponsord host in `sponsord_onramp_hosts`
as well; `make deploy-sponsord` runs it after the daemon.

- **The Turnstile secret** comes from `sponsord_onramp_turnstile_secret` in the
  git-ignored `host_vars/<host>/secret.yml`, or from a file you write on the host. The
  onramp reads the daemon's own API token.
- **nginx** (the default) terminates TLS for `sponsord_onramp_domain`, with a
  certificate lego obtains over ACME HTTP-01 (`sponsord_onramp_acme_email` required),
  and opens tcp/80 and tcp/443. Set `sponsord_onramp_proxy: none` to bring your own
  proxy. A Caddy the role ran before is retired on the next converge.
- **The RPC URL it gets is public**: it is handed to every user, so it must hold no key.

Setup and variables: [`roles/sponsord_onramp/README.md`](roles/sponsord_onramp/README.md).

### iroh relay (optional)

The sixth role, `iroh_relay`, deploys a self-hosted
[iroh relay](https://github.com/n0-computer/iroh). Peers that cannot hole-punch
fall back to it, and its QUIC address discovery helps the rest hole-punch. Nodes use
n0's public relays until `decdn_relay_urls` names yours; the ADRs expect production
to self-host them as operational infrastructure, not as an incentivized role. Put
each relay on a host of its own (or beside a node) in `iroh_relay_hosts`, then run
`make deploy-relay`; `make deploy` covers it too.

- **It terminates its own TLS.** It gets a Let's Encrypt certificate for
  `iroh_relay_hostname` itself, so the name's A/AAAA records must point at the host,
  and tcp/443 must reach it from the internet. It opens tcp/80, tcp/443 and udp/7842;
  `iroh_relay_hosts` and `sponsord_onramp_hosts` exclude each other (both want 80
  and 443).
- **You provision no secret,** and it needs no backup: the relay generates its
  ACME account key and TLS key itself, and Let's Encrypt re-issues on a new host.
- **Pointing nodes at it** replaces n0's relays, so deploy at least two first.
- **Only listed endpoint IDs may relay through it by default** (`iroh_relay_access:
  allowlist`): the playbook reads every `decdn_nodes` host's ID with `decdn whoami`
  (so a relay deploy needs SSH to every node) and adds `iroh_relay_allowlist`. A node
  whose ID cannot be read, duplicate IDs or an empty list fail the deploy. decdn
  clients use a fresh key per fetch and cannot be listed, so they reach a node homed
  on the relay only if the node is directly reachable; nodes behind NAT that serve
  clients need relays with `iroh_relay_access: everyone`.
- **Re-deploy the relays after adding a node or rotating its key** (`make
  deploy-relay`): until then they refuse it. They restart one at a time.
- **Observability:** with Grafana Cloud on, Alloy scrapes the relay on hosts in
  `iroh_relay_hosts`; the dashboard and alert rules are in
  [`monitoring/iroh-relay/`](../monitoring/iroh-relay/).

Setup and variables: [`roles/iroh_relay/README.md`](roles/iroh_relay/README.md).

### iroh DNS server (optional)

The seventh role, `iroh_dns_server`, deploys a self-hosted
[iroh DNS server](https://github.com/n0-computer/iroh) (`iroh-dns-server`): the
pkarr relay nodes publish their signed address records to, and the DNS server peers
resolve them through. Nodes use n0's `dns.iroh.link` until
`decdn_discovery_pkarr_url` and `decdn_discovery_dns_origin` name yours. Put it on a
host of its own (or beside a node) in `iroh_dns_server_hosts`, then run `make
deploy-dns`; `make deploy` covers it too.

- **It is authoritative for a delegated zone.** The parent zone delegates
  `iroh_dns_server_hostname` to the host (NS + glue A record); the server answers
  that name's NS, SOA and A itself, and Let's Encrypt resolves it through that
  delegation. On a host behind NAT, set `iroh_dns_server_rr_a` to the public address.
- **It terminates its own TLS** on tcp/443 and answers DNS on udp/53 and tcp/53 at
  one address (the host's default IPv4 by default, so systemd-resolved's stub keeps
  127.0.0.53). `iroh_dns_server_hosts` excludes `iroh_relay_hosts` and
  `sponsord_onramp_hosts` (all want 443).
- **You provision no secret,** and it needs no backup: nodes republish their records
  every 5 minutes.
- **Clients need the same origin.** Pointing nodes at it drops their n0 leg, so a
  client resolves them by pkarr only with the same `[network.discovery] dns_origin`.
- **One server per origin.** Upstream has no replication; the role README records
  the single point of failure as an open question.
- **Observability:** with Grafana Cloud on, Alloy scrapes it on hosts in
  `iroh_dns_server_hosts`; the dashboard and alert rules are in
  [`monitoring/iroh-dns-server/`](../monitoring/iroh-dns-server/).

Setup and variables: [`roles/iroh_dns_server/README.md`](roles/iroh_dns_server/README.md).

### Public gateway (optional)

The eighth role, `decdn_gateway`, deploys deCDN's public HTTP gateway (`decdn gateway
--public-url`) on a domain of your own: `https://<domain>/<hash>`, a bundle as a
website at `https://<hash32>.<domain>/`, and a namespace's at `https://<ns>.<domain>/`
once its owner points it there. Put it on a host of its own (or beside a node) in
`decdn_gateway_hosts`, then run `make deploy-gateway`; `make deploy` covers it too.

- **It pays for every request** from its own pool, funded by a wallet of its own
  (`decdn_gateway_generate_keystore` mints one), within
  `decdn_gateway_allowance_bytes_per_day`.
- **nginx terminates TLS** in front of it, with a wildcard certificate for
  `<domain>` and `*.<domain>` that lego obtains over ACME DNS-01 through your DNS
  provider (`decdn_gateway_acme_dns_provider`, its token in a root-only env file on
  the host). nginx also limits `PUT /_pointer` per client address.
  `decdn_gateway_hosts` excludes `sponsord_onramp_hosts`, `iroh_relay_hosts` and
  `iroh_dns_server_hosts` (all want 443).
- **Namespace-hint hosts** (`<ns>.<hash32>.<domain>`, where the gateway's `?ns=`
  redirect lands) have no certificate: no wildcard covers two labels
  (decdn/decdn#2784).
- **Back up** the wallet and the namespace pointers (`make backup`).
- **Observability:** with Grafana Cloud on, Alloy scrapes it on hosts in
  `decdn_gateway_hosts`. Its dashboard and alert rules are in
  [`monitoring/decdn-gateway/`](../monitoring/decdn-gateway/).

Setup and variables: [`roles/decdn_gateway/README.md`](roles/decdn_gateway/README.md).

### Backup and decommission

```bash
make backup LIMIT=<host>                                           # encrypted identity backup
make backup LIMIT=<host> ANSIBLE_ARGS='-e decdn_backup_scope=full'  # full state (stops the node briefly; stays on the host)
make decommission LIMIT=<host>                                     # typed confirmation; keeps the identity
```

Backups need `decdn_backup_age_recipients` (public keys); on `sponsord_hosts` they
archive the treasury keystore and password, the API token and the Turnstile secret.
On a gateway host they archive its wallet and namespace pointers. On a sponsord
host, decommission refuses while sponsord holds an unconfirmed pool top-up. An iroh relay has nothing to back up; its decommission keeps its config and
Let's Encrypt state. Restore, host migration and the on-chain exit:
[`docs/lifecycle.md`](../docs/lifecycle.md).

---

## Testing

```bash
make lint           # yamllint + ansible-lint (production profile)
for pb in playbooks/*.yml; do ansible-playbook "$pb" --syntax-check -i localhost,; done
make molecule       # every molecule scenario, in parallel (needs Docker)
make molecule SCENARIOS='sponsord schema'   # …only these
make molecule-changed  # …only those your branch can affect, as CI picks them for a PR
make molecule JOBS=2   # …two at a time (the default follows the host's inotify limit, 4 on a stock host)
make molecule-serial   # …one at a time, when a failure needs readable output

# from the repo ROOT — the only test that uses a real Grafana Alloy binary
make lint-alloy     # render grafana_alloy's templates, then `alloy validate` them
```

`make molecule` runs every scenario under `molecule/`: **`default`** (described below),
`schema` (config key-set drift against the upstream field list), `validation`,
`validation-alloy` and `validation-sponsord` (bad knobs, for every role, must be rejected
by their own asserts; one scenario per role group), `generate-keystore` (opt-in
host-side wallet), `host-env` (host-provisioned `/etc/decdn/decdn.env`),
`slow-readiness` (advisory boot-readiness probe timeout), `grafana-cloud` (the opt-in
observability wiring — see [Grafana Cloud observability](#grafana-cloud-observability-opt-in)),
`grafana-cloud-token` (the same wiring with the API token carried through
git-ignored inventory instead: role-authored env file + provenance record),
`os-matrix` (default's plays on Debian 13, Ubuntu 24.04 and Ubuntu 26.04; `default`
itself is Debian 12), `lifecycle` (a `decdn_network` profile with an override, both
backup scopes decrypted and checked, a rejected and a real decommission),
`sponsord` (`playbooks/sponsord.yml` on a host with no node: generated token, credential
rotation restart, the fatal `/healthz` gate, the top-up hold guard, Alloy scraping sponsord and not the node;
`grafana-cloud` covers sponsord co-located with a node), `sponsord-install` and
`sponsord-wallet` (the same converge, then release mode against a signed loopback
mirror; and treasury wallet generation and the `secret.env` provenance guards),
`sponsord-onramp` (the onramp beside its daemon, behind the real distro
nginx with a self-signed certificate: the https chain, the client address nginx passes
on, a Turnstile rotation restart, the fatal gates), `sponsord-onramp-nginx` (the same
converge, then `none` mode, a broken upstream behind nginx, a refused foreign nginx
site, the retirement of the role's earlier Caddy, ACME against an ACME server that
does not answer), `sponsord-onramp-turnstile` (the same converge, then a custom gate
page and the Turnstile secret from inventory),
`sponsord-onramp-source` (the same converge, then both sponsord roles built from a
fixture repo with `install_method: source`), `sponsord-onramp-lifecycle` (the same converge, then
sponsord's backup decrypted and checked, decommission refused for a held top-up and a
bad confirmation, then a real one), `iroh-relay` (the relay against a stub: restarts,
the fatal gate, the port guard), `iroh-relay-certificate`, `iroh-relay-gate` and
`iroh-relay-access` (the same converge, then the certificate check; the other gate
refusals and QAD off; and the bind addresses and the access modes),
`iroh-relay-install` and `iroh-relay-lifecycle`
(the same converge, then the release install and decommission), `iroh-dns-server`
(the DNS server against a stub: restarts, the fatal gate, the port guard by address),
`iroh-dns-server-certificate`, `iroh-dns-server-gate`, `iroh-dns-server-install` and
`iroh-dns-server-lifecycle` (the same converge, then the certificate check, the
other gate refusals and the wildcard DNS bind, the release install and
decommission), `source-build` (the
node built from source on the host: the build sandbox, stamps, a moved branch),
`source-build-rollback` (the same converge, then a broken commit rolled back by SHA),
`source-build-recovery` (the same converge, then the install-method switch, an
untrusted earlier build home and a lost restart), and
`cloud-init` and `cloud-init-publisher` (the `cloud-init/` templates booted for real).
A slow scenario is split along its side effects rather than allowed to set the wall
clock on its own.
They are independent, so they run concurrently, and each line of output is prefixed with its scenario name
because the runs interleave. `make molecule-serial` is the escape hatch when that
interleaving gets in the way of reading a failure. Each scenario takes its own host-wide
lock, so two checkouts or agents can run different scenarios at once, but never the same
one (its container names are fixed); `make deps` refuses to rewrite `collections/` under
a running scenario. CI runs each scenario on its own runner.

`grafana-cloud` runs against a *stub* Alloy that exits 0 for every subcommand, so it
proves the role's plumbing but cannot prove the rendered `config.alloy` is loadable.
That gap is closed by `make lint-alloy` (repo root; CI job `alloy-config`), which renders
the templates in twelve variable combinations — including one with every observability
sub-knob off, which must reproduce the pre-machine-monitoring pipeline exactly — and runs
the **real**, digest-pinned Alloy
binary's `alloy validate` over them plus a check that every `ExecStart` flag actually
exists in `alloy run --help`. Re-run it when bumping `grafana_alloy_version`. See
[`tests/alloy-config/`](tests/alloy-config/).

The `default` scenario converges the **`decdn_node`** role in a privileged systemd
container against a stub daemon: it installs via the `manual` method (no
published release needed), stages a placeholder keystore, renders `node.toml` + the
hardened unit, starts the service, and passes the role's own `/metrics` readiness probe;
`verify.yml` then asserts the node user, valid TOML, a valid systemd unit, loopback-only
metrics binding, and the `0600` secret env file. It does **not** exercise real node logic
or a live chain — full paid-traffic readiness still needs on-chain registration and a real
release. `baseline` is not exercised in a container — the scenario connects over Docker
(not SSH), and baseline's host-level hardening (nftables default-deny, DevSec os/ssh
hardening, fail2ban) isn't meaningful in a throwaway container; `make check` covers it as
a non-mutating dry run.

## Configuration

Defaults live in each role (`roles/*/defaults/main.yml`); override in `group_vars`
(shared) or `host_vars` (per node; `main.yml` committed config, `secret.yml` git-ignored for
the RPC URL when it is not provisioned on the host instead). Highlights:

| Var | Default | Notes |
|-----|---------|-------|
| `baseline_sudo_users` | `[]` | The one operator list (`{name, keys, passwordless?}`); the auto-detected runner head (`$USER` + `~/.ssh` key) is prepended, all created before SSH hardening. |
| `baseline_sudo_autodetect_runner` / `baseline_sudo_passwordless` | `true` / `true` | Prepend the runner as head (`false` = explicit list only); key-only NOPASSWD + locked-password default. |
| `baseline_extra_inbound` | `[]` | public inbound ports; `decdn_nodes` opens udp/4433. |
| `baseline_preserve_ipv6_autoconf` | `true` | Keep IPv6 RA/autoconf under hardening; set `false` for static-IPv6 hosts. |
| `baseline_rp_filter_loose` | `false` | `true` loosens reverse-path filtering (`rp_filter=2`) for multi-homed nodes. |
| `decdn_node_install_method` | `release` | `release` (the newest release of the `decdn_node_version` line, or that exact release), `source` (build `decdn_node_source_ref` on the node) or `manual` (copy a control-machine build). |
| `decdn_node_source_repo` / `decdn_node_source_ref` | `decdn/decdn` on GitHub / `""` | `source` only: the repo (no credentials in the URL) and the tag, branch or SHA to build. |
| `decdn_node_target` | from the host | The release target triple, derived from the host architecture (x86_64 or aarch64). |
| `decdn_network` | `""` | `arbitrum-sepolia` sets `chain_id` and every contract address from the role's manifest mirror; inventory values still win. `""` = set them yourself. |
| `decdn_rpc_url` | `""` | **required** per node, from a host-provisioned `0600 /etc/decdn/decdn.env` (preferred) *or* `host_vars/<node>/secret.yml`. |
| `decdn_region` / `decdn_bind_port` / `decdn_rate_per_mb` | `""` / `4433` / `10` | node identity, QUIC port, USDC base units/MB. |
| `decdn_env_checksum_file` / `decdn_env_overwrite_host_file` | `/etc/decdn/.decdn.env.sha256` / `false` | Provenance record for the secret env file (`0600 root`), and the opt-in that lets an inventory `decdn_rpc_url` overwrite a host-edited one. |
| `decdn_grafana_cloud_enabled` | `false` | ONE mirrored knob (identical default in both roles) wiring on Grafana Cloud observability: installs + configures `grafana_alloy` — node metrics, machine metrics, journald, agent health — AND injects `otlp_endpoint` into `node.toml`. Only the API token is provisioned per host *or* carried by `grafana_alloy_api_token` in git-ignored inventory; the rest are inventory variables. Label/cost guardrails in the role README. |
| `grafana_alloy_api_token` / `_env_checksum_file` / `_overwrite_host_file` | `""` / `/etc/grafana-alloy.env.sha256` / `false` | The dual-homed Grafana Cloud token and its provenance machinery (`#39` parity with the row above); the record path is fixed to `<secret-file>.sha256` and survives disable with the secret. See [`roles/grafana_alloy/README.md`](roles/grafana_alloy/README.md). |
| `decdn_backup_age_recipients` / `decdn_backup_scope` | `[]` / `identity` | Public keys backups are encrypted to (required for `make backup`), and `identity` or `full`. See [`docs/lifecycle.md`](../docs/lifecycle.md). |

---

## Packaging as Galaxy collections (`decdn.node`, `decdn.publisher`)

The eight roles and the playbooks are also packaged as two collections, published on
Ansible Galaxy (`ansible-galaxy collection install decdn.node` or `decdn.publisher`),
for operators who run a fleet from an inventory and the collections alone
(`ansible-playbook -i inventory/hosts.yml decdn.publisher.site`) or bring their own playbooks:

| Collection | Roles | Playbooks | For |
|---|---|---|---|
| **`decdn.node`** | `baseline`, `decdn_node`, `grafana_alloy` | `node`, and node-only `backup` and `decommission` | node operators |
| **`decdn.publisher`** | `sponsord`, `sponsord_onramp`, `iroh_relay`, `iroh_dns_server`, `decdn_gateway` | every playbook here (`site`, `node`, `publisher`, `origin`, `sponsord`, `iroh_relay`, `iroh_dns_server`, `decdn_gateway`, `backup`, `decommission`) | publishers; depends on `decdn.node` |

Each collection's overlay lives in [`galaxy/<collection>/`](galaxy/) (`galaxy.yml`, the
collection `README.md`/`CHANGELOG.md`, `meta/runtime.yml`, `roles.txt` and
`playbooks.txt`, the lists of the roles and playbooks it ships, and for `decdn.node`
a `playbooks/` holding its node-only `backup.yml` and `decommission.yml`). It is
deliberately **not** a `galaxy.yml` at the project root: `galaxy/build.sh <collection>`
stages only that collection's roles and playbooks into a clean
`ansible_collections/decdn/<collection>/` tree and builds the artifact, so this project
stays a plain Ansible project (the `make deploy`/`lint` flow is unchanged). Every role
under `roles/` ships in exactly one collection, and every playbook under `playbooks/` in
at least one (`make test-scripts` checks).

The playbooks ship as they are here, with `playbooks/group_vars/` beside them: a
collection playbook loads the `group_vars/` next to it as this project does, with the
same precedence, so the firewall holes and Alloy toggles come along unchanged.
`galaxy/stage-playbooks.py` qualifies their role references (`role: baseline` →
`decdn.node.baseline`) at staging; the playbooks here stay unqualified, so an
installed collection can never stand in for `roles/` on a deploy. Every playbook a
collection imports must ship in it too, so a run never leaves the collection and never
mixes two releases' `group_vars/`: that is why `decdn.publisher` carries its own
`node.yml`. `decdn.node`'s `backup.yml` and `decommission.yml` are the node plays of
the fleet-wide ones (`make test-scripts` keeps them equal).

```bash
make build          # stage + build -> build/decdn-{node,publisher}-<version>.tar.gz
make galaxy-check   # build + validate both: galaxy-importer (the checks Galaxy runs), then
                    # galaxy/check-playbooks.sh (the playbooks by FQCN, their firewall holes)
make build-node     # or galaxy-check-node, build-publisher, galaxy-check-publisher: one
```

CI's `galaxy-build` job builds and validates both collections on every `ansible/**`
change. Publishing happens from a `node-collection-vX.Y.Z` or
`publisher-collection-vX.Y.Z` tag through `.github/workflows/release-collection.yml`,
each collection on its own version (the Helm chart is released separately), cut on
`main` by `scripts/release.sh`: see [RELEASING.md](../RELEASING.md). Each
`galaxy/<collection>/CHANGELOG.md` section is generated at release from the
conventional commit subjects that touched that collection's roles, its playbooks
(with `playbooks/group_vars/`), its overlay, `galaxy/build.sh` or
`galaxy/stage-playbooks.py`, so give the PR a title that reads as a changelog entry.
