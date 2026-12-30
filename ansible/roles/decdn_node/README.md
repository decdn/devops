# roles/decdn_node

Provisions a **public deCDN node** (`decdn-node` daemon) under a hardened systemd
unit. Three install methods (`decdn_node_install_method`): `release` (the default)
pulls a pinned GitHub Release tarball and verifies it against the GPG-signed
`SHA256SUMS` manifest, `source` clones a git ref on the node and builds it there,
and `manual` copies locally-built binaries from the Ansible control machine. This
is the repo's deployment (`playbooks/site.yml`).

**Pinned release line.** `decdn_node_version` defaults to the decdn/decdn release
line this repo pins ([`defaults/main.yml`](defaults/main.yml)), `"X.Y"`: every
run installs the newest finished `vX.Y.N` release, so a new patch release reaches the
node (and restarts it) on the next deploy, with no new release of this role. Set an
exact `"X.Y.Z"` to hold a host on one release. See [Bumping the decdn release](#bumping-the-decdn-release)
to move the line. CI tests the role against stub binaries, not these releases.

**Schema tracking.** This role renders `node.toml` against the config schema of
the newest `decdn/decdn` release of the line `decdn_node_version` pins (a patch
release is not expected to change it). Upstream marks every config
section `#[serde(deny_unknown_fields)]` and defines **no** serde aliases, so a key
this role emits that your binary does not know is a startup crash-loop, not a
warning. The role runs `decdn config validate` against the installed binary after
templating, so a mismatch fails the deploy with the daemon's own error message
instead. The `molecule/schema` scenario guards the same thing in CI.

## What this role does (and does not)

Per the deCDN node-onboarding ADR (019), a node only serves paid traffic after
**on-chain stake + registration**. That split maps onto this role as:

- **Ansible (this role): Phase 1 host prep + Phase 3 startup** — install binaries,
  create the `decdn` user + dirs, render `node.toml` + a hardened unit, open the
  public QUIC port, start the daemon, and run a best-effort boot-readiness probe
  on `/metrics` (see [Readiness](#readiness)).
- **Operator (manual, NOT automated here):** Phase 1 **key material** (generate the
  node + eth keys) and Phase 2 **on-chain** (fund + stake the wallet, register the
  node). These are no longer raw contract calls — upstream shipped a guided
  onboarding CLI, `decdn setup`, over the `decdn node bond` / `register`
  primitives (`unbond` / `deregister` are the exit path, which setup never calls).
  See [On-chain onboarding](#on-chain-onboarding).

## Prerequisites

1. **The binaries.** Pick an install method with `decdn_node_install_method`:

   - **`release`** — the role downloads `decdn-node-<ver>-<target>.tar.gz` (and the
     `decdn` CLI) from `decdn_node_release_base` (default
     `https://github.com/decdn/decdn/releases/download`), then **verifies both**:
     it fetches the release's `SHA256SUMS` and `SHA256SUMS.asc`, checks the
     detached signature against the maintainer keyring vendored at
     `files/decdn-release-KEYS.asc` (a byte copy of `decdn/decdn`'s `KEYS`; upstream's rule
     is that a good signature from *any* key in that file is authentic), and only
     then checks the tarballs against the manifest. `gnupg` is installed on the
     target for this. Set `decdn_release_keyring` to pin your own export, or
     `decdn_verify_release_signature: false` for an air-gapped mirror that strips
     the signature — that takes the tarballs on trust.

     `decdn_node_version` (default: the pinned release line) names the release:
     - **A line, `"X.Y"`:** the target host reads `decdn_node_release_index`
       (GitHub's release list for decdn/decdn) on every run and takes the highest
       `vX.Y.N` that is not a draft or a prerelease and has a `SHA256SUMS.asc`
       (`tasks/resolve-release.yml`). The list only chooses the tag: the download
       is verified exactly as for an exact pin, against the resolved version. Check
       mode reads the list too, so `make check` shows the upgrade a run would make.
       GitHub allows 60 unauthenticated API requests an hour per address, one per
       host per run: a large fleet behind one address pins an exact version, or
       serves the list from a mirror.
     - **An exact `"X.Y.Z"`:** that release, with no lookup.

     Quote it: an unquoted `0.10` is the number `0.1`, which the role refuses. The
     release must be reachable from the target host; override
     `decdn_node_release_base` (and, for a line, `decdn_node_release_index`) for a
     mirror.
   - **`source`** — the role builds the two binaries **on the node** from
     `decdn_node_source_repo` (default `https://github.com/decdn/decdn.git`) at
     `decdn_node_source_ref`, which is required and may be any tag, branch or SHA:
     - The build runs as the unprivileged system user `decdn_build_user`
       (`decdn-build`), never root: cargo runs every dependency's build script.
     - **Every new commit builds in a fresh environment**, so nothing one build
       leaves behind (a tampered toolchain, cargo config, crate cache, git hook
       or `target/`) can reach a later build of a ref you trust:
       - The home, `decdn_build_home` = `/var/lib/decdn-build`, is root's. Root
         installs the toolchain there, fetches the source into a root-only git
         clone, and exports the commit with `git archive` into a work directory
         created for that build.
       - The build user writes only that work directory, with its own
         `CARGO_HOME`, `TMPDIR` and `HOME`. It is deleted after a successful
         install (kept after a failure, for inspection).
       - cargo runs in a transient systemd unit (`systemd-run`) as the build user:
         the whole filesystem read-only except the work directory, private
         `/tmp`, `/var/tmp`, `/dev/shm` and IPC, no new privileges. When the unit
         ends systemd kills its whole cgroup, so no process of the build outlives
         it.
       - The build user may not use cron or at (`/etc/cron.deny`, `/etc/at.deny`).
         Before the layout is touched, any process, crontab or at job of the
         build user is removed. A build home root does not own (an earlier
         layout) is deleted rather than reused.
       - The binaries are installed by `files/install-build-output.py`. It walks the
         path without following symlinks and refuses anything but a regular file
         owned by the build user, so a build script cannot point root at another
         file.
       - The cost: each new commit is a full build that downloads its crates
         again.
     - The toolchain comes from `rustup-init` pinned by `decdn_rustup_version` and a
       per-target `decdn_rustup_sha256`, installed by root with no default
       toolchain. Root then installs the toolchain the commit's
       `rust-toolchain.toml` names (channel, profile, components), so the build
       uses exactly what upstream pins. A commit without one is refused.
       `build-essential`, `cmake`, `git`, `acl` and `ca-certificates` are
       installed from apt.
     - The build is `cargo build --release --locked`, async (up to
       `decdn_node_source_build_timeout` seconds), so it survives a dropped SSH
       session. `decdn_node_source_build_jobs` sets `CARGO_BUILD_JOBS`; lower it on
       a host that runs out of memory compiling. A failed build names these knobs.
     - `/usr/local/lib/decdn/installed-source` records `<repo>@<commit>`. A run
       that resolves the same commit, with both binaries installed, skips the
       build; a moved branch or a new ref rebuilds. The stamp is removed before
       anything is installed and written back only after the `--version`
       backstop passes, so a commit that fails it is rebuilt on the next run, and
       rolling the ref back to the previous commit reinstalls that.
     - `decdn_node_version` is not checked in this mode: the backstop only
       requires the binaries to run. To build exactly a release, set
       `decdn_node_source_ref` to its tag (`v<version>`).
     - The repo URL may not carry a secret: no password, no user on an http(s)
       URL, no query. The upstream repo is public; for a private fork, root does
       the fetch, so give root on the node an ssh deploy key and the git host's key
       in root's `~/.ssh/known_hosts` (the clone does not accept unknown host
       keys), and use `ssh://git@host/path` or `git@host:path`.
     - The build costs the node a Rust toolchain and the git clone under
       `/var/lib/decdn-build`, plus, during a build, a work directory holding the
       whole build tree (several GB), and far more RAM and CPU than the daemon
       itself needs. The `sponsord` roles share the user, home and toolchain on a
       co-located host, each with its own clone.
   - **`manual`** — the role copies the two binaries from the
     Ansible control machine. Point it at them **either** way:
     - **`decdn_release_target_dir`** (recommended) — the Cargo `target/release`
       dir. The role derives both binary paths from it, **falls back** to the
       cross / `--target` output dir (`target/{{ decdn_node_target }}/release`)
       when the plain dir lacks them, and — crucially — **validates on the control
       machine that both binaries are ELF for `decdn_node_target`** before shipping
       them. A host-native `cargo build --release` on a non-Linux control machine
       (macOS) silently produces a Mach-O the Linux node cannot exec; this catches
       that with an actionable error instead of an opaque first-start failure.
       Cross-compile for the node: `cross build --release --target
       {{ decdn_node_target }}` (or `cargo build --release --target …`).
     - **`decdn_node_manual_bin_src` + `decdn_cli_manual_bin_src`** — explicit paths,
       copied **verbatim**. This is the escape hatch: the role trusts them and does
       *not* consult `decdn_node_target` (so a test-harness stub that is legitimately
       not an ELF for the node's arch still works). You own building for the host's
       architecture. Set **both together
       or neither** (a partial pair is rejected); when both are set they **take
       precedence** over `decdn_release_target_dir`, so a host can override a
       fleet-wide target dir without having to blank it.

     **Architecture.** `decdn_node_target` is derived from the host's gathered
     architecture: `x86_64-unknown-linux-gnu` on x86_64,
     `aarch64-unknown-linux-gnu` on aarch64 (Graviton, Ampere, Hetzner CAX). It
     picks the release tarball, the pinned `rustup-init` in `source` mode and the
     ELF check above. A play with
     `gather_facts: false` must set it explicitly (or gather `min`); an explicit
     value that disagrees with the host fails the deploy.

     Build both `decdn-node` and `decdn` from the upstream `decdn` repo, or install
     the published crates on the control machine (`cargo install --locked --target
     <decdn_node_target> decdn-node@<version> decdn-cli@<version>`; crates.io
     carries no maintainer signature, unlike the release tarballs). They land in
     `~/.cargo/bin`, so point `decdn_node_manual_bin_src` / `decdn_cli_manual_bin_src`
     at them.
     `decdn_node_version` is not checked in this mode: the `--version` backstop
     only requires the binaries to run.

2. **Eth wallet (operator-provisioned).** Generate the node identity + eth
   keystore on the host, as the `decdn` user, directly into the data dir. `key-gen`
   **reads** the password file — it does *not* create it — so make it first:

   ```bash
   # 1) create the keystore password file FIRST (key-gen reads it; never creates it)
   umask 077
   openssl rand -base64 32 | sudo -u decdn tee /etc/decdn/keystore.password >/dev/null
   sudo -u decdn chmod 600 /etc/decdn/keystore.password

   # 2) generate keys INTO the data dir. Pass --output-dir explicitly: a bare
   #    `decdn key-gen` writes to ~/.decdn and the node would NOT find its keys.
   sudo -u decdn decdn key-gen \
     --output-dir /var/lib/decdn \
     --keystore-password-file /etc/decdn/keystore.password
   # prints: node id: <NodeId>   eth address: <0x…>

   # 3) verify all three are present (the role locks them to 0600 on deploy)
   ls -l /var/lib/decdn/node.secret /var/lib/decdn/keystore.json \
         /etc/decdn/keystore.password
   ```

   This writes `/var/lib/decdn/node.secret` + `/var/lib/decdn/keystore.json`.
   **Fund** the printed eth address, then bond + register it — see
   [On-chain onboarding](#on-chain-onboarding).

   The role **refuses to start** until the keystore, node identity (`node.secret`),
   and password file all exist — by default it never generates wallet material
   itself. Set
   `decdn_node_generate_keystore: true` to have the role run the `key-gen` above
   for you on first converge (it mints a random password file too, and never
   overwrites existing material) — but the wallet is still **unfunded + unstaked**,
   so the funding + registration steps below stay manual either way.

## Required variables (set in `host_vars/<node>/`)

The install method's input (none in `release` mode, where `decdn_node_version`
has a default; `decdn_node_source_ref` in `source` mode; in `manual` mode either
`decdn_release_target_dir` or `decdn_node_manual_bin_src` + `decdn_cli_manual_bin_src`;
see [Prerequisites](#prerequisites) above), an RPC endpoint (sensitive — may embed an
API key; provision it on the host or set `decdn_rpc_url` in the git-ignored
`secret.yml` — see [Secrets](#secrets)), `decdn_region` (ISO 3166-1 alpha-2), and
the chain: **either** `decdn_network` **or** the **four** contract addresses below
(all `0x`+40-hex, none the zero address).

### Network profiles (`decdn_network`)

```yaml
decdn_network: arbitrum-sepolia   # the only chain upstream's `config init --chain` knows today
```

sets `decdn_chain_id` and **all eight** contract addresses (the four below plus
the optional SlashAppeal, OriginAssignment, PublisherRegistry and USDC) from the
role's mirror of upstream's deployment manifest,
[`vars/main/networks.yml`](vars/main/networks.yml). That file is generated by
`scripts/sync-network-profiles.py` from `contracts/deployments/<chainId>.json` in `decdn/decdn`
and the `KNOWN_CHAINS` registry in `crates/cli/src/known_chains.rs`, which is exactly
what `decdn config init --chain` bakes in, generated at the tag `decdn_node_version`
pins. A weekly CI job flags when the mirror no longer matches that tag, and when
upstream has cut a newer release.

The profile only supplies defaults: an address you also set in inventory wins, and
the role prints which ones differ from the profile. It refuses an unknown network
name and an inventory `decdn_chain_id` that disagrees with the profile. Leave
`decdn_network: ""` (the default) to set the chain yourself, e.g. for a private
deployment:

| Variable | Contract | Why required |
|---|---|---|
| `decdn_payment_pool_address` | PaymentPool | Settlement. Renamed from `decdn_payment_channel_address` — pairwise channels were replaced by a shared payment pool. |
| `decdn_capacity_bond_address` | CapacityBond | Stake + registration. |
| `decdn_slash_judge_address` | SlashJudge | EIP-712 `verifyingContract` (ADR 014). |
| `decdn_content_blacklist_address` | ContentBlacklist | **Newly required.** Upstream refuses to resolve a config without it: an absent or zero address is a fail-open compliance trap, and serving a blacklisted hash past its window is slashable (ADR 011/031). |

Contract addresses and chain-id are protocol facts. Without a profile, copy them
from that deployment's manifest (`contracts/deployments/<chainId>.json`) and never
guess. Upstream redeploys wholesale, so re-sync the whole set rather than patching
lines, or use `decdn_network` and let the mirror carry it.

Optional (omitted from `node.toml` unless set):

- `decdn_slash_appeal_address` — SlashAppeal (ADR 028); only `decdn appeal slash`
  uses it. The daemon accepts the key but never resolves or reads it.
- `decdn_origin_assignment_address` and `decdn_publisher_registry_address` — the
  ADR 022 chain-backed origin directory. **Independently optional** (the old "both
  or neither" rule went away with the whole-directory mirror): the daemon reads
  OriginAssignment for cache-miss pull-through fallback, and only validates
  PublisherRegistry, which `decdn publish` consumes.
- `decdn_usdc_address` — a CLI-only `[blockchain]` key. The daemon accepts but
  never parses it — only `decdn setup` / `decdn pool` read it. It lives in
  `node.toml` because the section is `deny_unknown_fields` and the CLI shares the
  file, which also means nothing downstream catches a malformed value — hence the
  role's own shape assert. (The former `decdn_swap_*` knobs for the on-chain swap
  path were removed upstream.)
- `decdn_cache_origin_kind` (`http`|`fs`|`s3`) + that kind's fields — the origin
  backend a publisher's **origin node** fills a cache miss from (in this repo's
  playbooks, a `decdn_origin_nodes` host; `playbooks/origin.yml` requires one).
  Unset ⇒ no `[cache.origin]`: a **cache node**, which fills a miss from other nodes
  (`decdn_node_to_node_pull_through_enabled`, which the daemon derives on without an
  origin) and
  fails it `NoOrigin` when none of them has the blob. For an
  ordered fallback chain use `decdn_cache_origins` (a list of the same per-kind
  dicts) instead — the two forms are mutually exclusive upstream and the role
  fails loud if both are set.
- `decdn_cache_origin_namespaces` — **required whenever an origin is configured**:
  the namespace ids the origin root serves, a non-empty list of distinct positive
  integers (e.g. `[1]`), rendered as `namespaces = [..]` on the origin entry. The
  daemon refuses to load an origin entry without it, so the role fails the play when
  `decdn_cache_origin_kind` is set and this list is empty or malformed. A miss in
  namespace `0` tries every root; a miss in namespace `N` tries only the roots that
  list `N`. The node also attests in these namespaces. In the `decdn_cache_origins`
  form, each entry carries its own `namespaces` key with the same rules
  (`{kind: fs, path: /srv/content, namespaces: [1]}`).
- **Origin store layout.** An origin root is an in-place index: the publisher's
  files stay at their own paths, and one `.decdn/{hh}/{H}.meta` per blob holds its
  size, size proof, source paths and bao outboard. `decdn origin index <root>`
  writes that index. A root in the older `{hh}/{H}` + `.obao4` + `.sizeproof`
  layout does not serve: re-index it with `decdn origin index <root>` before nodes
  on a binary with the in-place index (decdn/decdn#3038) are rolled onto it. This
  applies to the testnet origin stores.
- `decdn_extra_env` — extra `KEY: value` pairs appended to the 0600
  `/etc/decdn/decdn.env` **when the role authors that file** (i.e. `decdn_rpc_url`
  is set). With a host-provisioned env file the role rejects it rather than
  silently dropping it — put those lines in the host file instead. See
  [Secrets](#secrets) and [S3 credentials](#s3-credentials).
- `decdn_node_generate_keystore` (default `false`) — opt-in turnkey wallet. When `true`
  the role runs `decdn key-gen` on the host **only if the keystore is absent** (minting a
  random `0600` password file first, but only when the keystore is *also* absent) — it
  never overwrites an existing wallet, and it will not mint a password beside a
  pre-existing keystore (that password couldn't decrypt it; the gate fails loud instead so
  you supply the matching one). The generated wallet is still **unfunded + unstaked**.
  Leave `false` to keep the operator-provisioned posture.
- `decdn_readiness_retries` (default `30`) + `decdn_readiness_delay` (default `2`, seconds)
  — bound the boot-readiness probe window on `/metrics` (`retries × delay`, so ~60 s
  at these defaults). A **timeout** only warns; it never fails the deploy — but a non-200 *answer*
  does. See [Readiness](#readiness).

### Optional tuning knobs

These expose daemon config fields that most operators never touch. Each defaults to
`""` (or `[]`/`{}`), meaning **omit the key and use the daemon's own default** — set one
only to override; an explicit `0`/`false` **is** emitted (`0` is meaningful — e.g.
`decdn_gc_interval_sec: 0` disables the GC sweep). A malformed or out-of-range value
fails loud at deploy time, and `decdn config validate` catches anything the role's own
asserts miss. See `defaults/main.yml` for every knob's upstream default, unit and range.

- **Payment / credit** — `decdn_rate_per_mb`,
  `decdn_credit_max` (bare-integer bytes), `decdn_credit_ramp_divisor`,
  `decdn_frame_target_bytes` (`1..=1048576`), `decdn_voucher_commit_interval_ms`.
  The node advertises `rate_per_mb` verbatim and never clamps it to the delivery
  floor, which is a redemption-time credit clamp rather than a quote gate — see
  ADR 003 §Rate-floor enforcement and ADR 005 §Rate bounds for the authoritative
  behaviour, and ADR 019 §Step 3.3 for the operator-facing rate choice. There is no
  `delivery_floor` / `delivery_ceiling` knob any more.
- **Settlement / payment pool** — `decdn_redeem_threshold_micro_usdc`,
  `decdn_redeem_max_vouchers_per_tx`, `decdn_redeem_interval_secs`,
  `decdn_buyer_working_deposit_micro_usdc`, `decdn_buyer_max_approve` (bool),
  `decdn_pool_min_remaining_deposit_micro_usdc`, and the per-signer floor knob
  `decdn_pool_floor_signer_live_windows` (live concurrency cap in credit windows;
  daemon default `8`). All µUSDC unless noted.
- **Cache sizing + eviction** — `decdn_cache_size_mb`, `decdn_disk_headroom_mb`
  (free disk the eviction driver keeps unused on the `cache_dir` volume; daemon
  default `8192`; `0` opts out of the disk clamp, and from the decdn release after
  v0.3.1 keeps 2 GiB), `decdn_cache_dir` (give the cache
  a volume of its own by mounting one at the default path, `/var/lib/decdn/cache`: the
  unit makes everything outside `/var/lib/decdn` read-only;
  [requirements](https://github.com/decdn/devops/blob/main/docs/requirements.md#disk)),
  `decdn_max_blob_size_mb`
  (the bytes held for one blob: an own-origin blob above it is refused, a pull-through
  serves ranges of a larger one while the bytes held fit; daemon default
  `min(51200, cache_size_mb)`; must be `<=` it), `decdn_max_rate_per_mb`
  (buyer-side rate ceiling), `decdn_gc_interval_sec`, `decdn_fs_rescan_interval_sec`,
  `decdn_max_probe_holds`, `decdn_stake_lane_reserved_holds`, `decdn_pinned_hashes`
  (64-char **lowercase-hex** BLAKE3), `decdn_cache_user_agent`, the
  `decdn_eviction_*` family, and the `decdn_origin_probe_*` TTLs (which must satisfy
  `negative <= fault <= positive`). **The eviction hysteresis gap is structural:**
  `decdn_eviction_target_pct` must be at least **5** below
  `decdn_eviction_high_water_pct`, not merely below it.
- **Admission / eviction policy (ADR 040)** — `decdn_eviction_policy`
  (`lru`|`tinylfu`), `decdn_admission_policy` (`always`|`tinylfu`) and the
  `decdn_tinylfu_*` knobs. `decdn_tinylfu_sketch_bytes` has a **hard floor of
  16384**, and the floor applies even on the stock `lru`/`always` policies because
  the default serve-economics policy builds the same sketch.
- **Refuse-to-serve economics (ADR 041)** — `decdn_serve_economics_policy`
  (`off`|`margin`), `decdn_serve_economics_discount` (a **float** in `(0.0, 1.0]`,
  not basis points), `decdn_serve_economics_n_max`, and the warming budget/refill pair.
- **Node-to-node pull-through (#29)** — `decdn_node_to_node_pull_through_enabled`
  (bool) gates all serve-time origin pull from upstream nodes. Unset, the daemon
  derives it: on without an origin, off with one;
  `decdn_node_pull_probe_fanout`, `decdn_node_pull_timeout_sec`,
  `decdn_node_pull_stall_window_sec` and `decdn_node_pull_min_throughput_bps` tune it.
  The last two replaced a single stall timeout: a leg is now abandoned when it
  delivers under the throughput floor across the window, not merely when it goes
  quiet. `decdn_relay_foreign_namespaces` (origin-only node policy) has a
  **role-derived** default — `false` when an origin backend is configured, `true`
  when none — so leave it unset unless you mean to pin it.
- **Origin retry + circuit breaker** — the `decdn_origin_retry_*` and
  `decdn_circuit_breaker_*` families.
- **Blockchain watchers** — `decdn_rpc_watchdog_interval_sec` (`0` or `>= 10`),
  `decdn_event_poll_interval_ms` (`>= 250`), `decdn_content_blacklist_poll_interval_sec`
  (`>= 1`), `decdn_chain_staleness_grace_sec` (seconds the node may go without a
  successful chain read before it stops serving — ADR 011; `> 0`, daemon default
  `1800`), `decdn_fee_shares_poll_interval_sec`, `decdn_get_logs_max_block_span`
  (`>= 1`, daemon default `10000`: the ceiling on one `eth_getLogs` block span. The
  poller halves its window on a range rejection and grows it back, so leave this
  unset unless `decdn_chain_get_logs_range_rejections_total` keeps rising; then set
  it to the lowest `decdn_chain_get_logs_span` reached while it does, not to the
  limit your provider quotes).
- **Network** — `decdn_relay_urls` (list; the singular `relay_url` config key no
  longer exists). Operator-run address discovery (#818) via
  `decdn_discovery_pkarr_url` (publishes this node's record — **requires**
  `decdn_discovery_dns_origin`, which resolves peers) and/or `decdn_discovery_dns_origin`
  **on its own**, a resolve-only node that never publishes; and/or
  `decdn_discovery_peers` (a map of 64-char lowercase-hex NodeId to
  `{relay_url, addrs}`). Setting either mechanism drops the n0 discovery leg.
  The [`iroh_dns_server`](../iroh_dns_server/README.md) role deploys the server the
  first two point at (`https://<hostname>/pkarr` and `<hostname>`); clients resolve
  such nodes by pkarr only with the same `dns_origin`.
  `decdn_client_region_allowlist` (a `[client]` knob) narrows which regions this
  node discovers/probes **as a client** to a list of ISO 3166-1 alpha-2 codes;
  `[]` ⇒ no filter.
- **`decdn` CLI self-update notice** — `decdn_self_update_check` (`[self_update]
  check`, decdn v0.2; CLI-only, the daemon ignores it) defaults to `false`: the
  once-a-day "a newer release exists, run `decdn self-update`" line the CLI prints
  after a command run at a terminal is wrong advice on a host this role manages (see
  [On-chain onboarding](#on-chain-onboarding)). `true` turns it on; `""`/`null`
  omits the section, which an exact `decdn_node_version` below `0.2` needs.
- **Abuse limits + load shedding** — `decdn_security_max_concurrent_handlers`,
  `decdn_load_shed_*` (`policy` is `resource-pressure`|`always-admit`; the low-water
  serve mark must be `<=` the high), and the `decdn_dht_rate_limit` /
  `decdn_serve_rate_limit` (`[serve.rate_limit]`, decdn v0.3:
  inbound client requests) **dicts** (any subset of five keys; rate keys are floats,
  the rest integers — an unknown key is rejected at deploy time, because the template
  would otherwise silently drop it).
- **Local denylist** — `decdn_content_denied_hashes` /
  `decdn_content_denied_origins` (node-local, independent of the on-chain blacklist).
- **Observability** — `decdn_otlp_endpoint` (OTLP/gRPC span export, always compiled in;
  must be `http://host:port`, e.g. `http://localhost:4317` — no `https://`, path or
  userinfo).

## Secrets

Every secret this role needs ends up in exactly one place on the host: `0600`
files under `/etc/decdn` and `/var/lib/decdn`, owned by the `decdn` user. The
wallet material (`keystore.json`, `node.secret`, `keystore.password`) is
provisioned — or, with `decdn_node_generate_keystore`, minted — **on the host**,
and never touches the control machine. The one
operator-supplied secret — the chain RPC URL, which may embed a provider API key,
plus anything else the daemon reads from its environment — has two authoring
paths:

| | Host-provisioned (preferred) | Inventory-carried |
|---|---|---|
| Set | `decdn_rpc_url: ""` (the default) | `decdn_rpc_url` in `host_vars/<node>/secret.yml` |
| Who writes `/etc/decdn/decdn.env` | you, on the target | the role, on every converge |
| Secret on the control machine | never | plaintext, git-ignored |
| Extra env vars | further `KEY=value` lines in that file | `decdn_extra_env` |

On the host path the role never reads the file's contents back — that would put
the secret on the control machine, defeating the point. It reads only a **sha256**
of the file (which does cross to the control machine, to be compared and written
back as the record below), and on that path it confines itself to:

- enforcing `0600 decdn:decdn` on the file, content untouched, after refusing to
  touch it at all unless it is a regular file (a symlink would have root apply
  that ownership to whatever it points at);
- grepping for a `DECDN_RPC_URL=` line with a non-whitespace value, failing loud
  if there is none.

**Provisioning it.** Do this on the target as **root** — on a host that has never
been converged the `decdn` account does not exist yet (this role creates it, and
chowns the file on the next run), so `install -o decdn` / `chown decdn:decdn`
would fail. The full template, including the S3 credential block, is
[`files/decdn.env.example`](files/decdn.env.example):

```bash
umask 077          # so the file is never briefly world-readable
sudo mkdir -p /etc/decdn
echo 'DECDN_RPC_URL=https://your-endpoint.example/rpc' | sudo tee /etc/decdn/decdn.env >/dev/null
sudo chmod 600 /etc/decdn/decdn.env   # belt-and-braces: sudo may apply its own umask
```

systemd's `EnvironmentFile` parser is shell-*like* but not a shell: one `KEY=value`
per line, no `export`, no expansion — and it **skips** a line it cannot parse,
logging a warning to `journalctl -u decdn-node` that is easy to miss, so the
variable is simply absent at runtime. Single-quote any host-provisioned value
containing a space, quote, backslash, `$` or backtick. On the inventory path the
role renders `decdn_rpc_url` and every `decdn_extra_env` value with `to_json`
(systemd EnvironmentFile double-quotes). The role runs `decdn config validate` in a
transient unit (`systemd-run`) with the same `EnvironmentFile`, so systemd parses the
file for the check exactly as it does for the daemon: `$VAR` / `$(…)` in a URL stay
literal, and a line systemd skips is missing in both.

**No links.** The role fails on a symlink at any of these paths: the data, cache and
config directories, an `fs` origin's directory, `keystore.json`, `node.secret` and
`keystore.password`. To keep one on other storage, bind-mount it there.

### The provenance record

`/etc/decdn/.decdn.env.sha256` (`0600 root`, `decdn_env_checksum_file`) holds
`<source> <sha256>` — which path wrote the file, and what its contents hashed to —
as of the last converge that got the daemon running:

```text
host 3b1f…c7    # the operator owns /etc/decdn/decdn.env
inventory 9a4e…21    # this role rendered it from decdn_rpc_url
```

It is written on **both** paths, which is exactly why the `source` token is needed
and cannot be inferred from the hash: a matching hash only means "unchanged since
the last converge". A bare `stat` tells you even less — a file the role wrote last
week exists exactly as much as an operator-provisioned one. From this the role gets
three behaviours:

- **Restart on an out-of-band edit.** Record ≠ file on the host path ⇒ the unit is
  restarted so the daemon picks up the new values. The record is written *after*
  the restart, so a run that aborts in between leaves the old value in place and
  the next converge re-detects — the signal is never burned by a failed deploy.
- **"`secret.yml` went missing" ≠ "the host owns this now."** An empty
  `decdn_rpc_url` against a file recorded as `inventory` *and* unchanged since is
  treated as a lost inventory value and fails loud, instead of silently deploying a
  stale endpoint. To migrate a node to the host path deliberately, `sudo rm` the
  record once — that is the explicit hand-over.
- **No silent clobbering.** An inventory `decdn_rpc_url` against a file recorded as
  `host`, or one whose hash no longer matches, fails loud rather than discarding
  those lines; set `decdn_env_overwrite_host_file: true` to confirm. With **no**
  record (a host that predates this) the role cannot tell, so it warns and starts
  tracking.

If neither authoring path is satisfied the role fails before touching the host,
with the provisioning commands above in the failure message.

### S3 credentials

The role deliberately **never** writes static AWS keys into `node.toml`: that file
is `0640` and diffable, and committing credentials to it would break this repo's
no-secrets rule. Only `source = "default-chain"` is templated. Set
`decdn_cache_origin_s3_use_default_chain: true` (plus an optional
`decdn_cache_origin_s3_profile`) and supply the keys through the `0600` env file.
On the host, as further lines in `/etc/decdn/decdn.env`:

```ini
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_SESSION_TOKEN=...          # assume-role / SSO only
```

…or, if you are carrying the RPC URL in inventory anyway, through `decdn_extra_env`
(the role then renders both into the same file):

```yaml
# host_vars/<node>/secret.yml (git-ignored)
decdn_extra_env:
  AWS_ACCESS_KEY_ID: "AKIA..."
  AWS_SECRET_ACCESS_KEY: "..."
  AWS_SESSION_TOKEN: "..."     # assume-role / SSO only
```

`default-chain` is the full AWS credential chain — those environment variables
first, then a `~/.aws/credentials` profile, then an IAM role or instance profile —
so an S3, R2, B2 or MinIO origin works with no secret in a tracked file, and an
instance profile needs no credentials at all, just the toggle. Note the region is
**not** taken from `AWS_REGION`: it comes from `[cache.origin].region`
(`decdn_cache_origin_s3_region`).

## Config reload

SIGHUP (and `decdn node reload`, which shares its mutex) re-reads the config file
and applies **five** sections: `observability.log_level`, `cache.pinned_hashes`,
all of `[security]`, all of `[content]`, and all of `[load_shed]`. Everything else
logs "requires restart" and keeps its running value — notably `payment.rate_per_mb`,
which upstream demoted to restart-required.

The unit exposes `ExecReload`, and the role ships a `Reload decdn-node` handler,
but the `node.toml` task still notifies a **restart**: a template diff carries no
information about which sections changed, so choosing reload is an operator's
deliberate call.

See `roles/decdn_node/defaults/main.yml` for the full knob list, defaults and units.

## On-chain onboarding

The role stops at ADR 019 Phase 1 (host prep) and Phase 3 (startup). Phase 2 — fund,
bond, register — is the operator's, but it is **no longer a set of raw contract
calls**: upstream ships a guided CLI. Every one of these takes `--dry-run`. They need
`--rpc-url` (see "The RPC URL is the exception" below), so on the node run them
through the `decdn_chain` helper from
[`docs/lifecycle.md` § Running on-chain commands](../../../docs/lifecycle.md#running-on-chain-commands),
which runs as `decdn` with `/etc/decdn/decdn.env` and adds `--config`, `--rpc-url` and
`--keystore-password-file`.

```bash
# Guided path: pre-flight checks (clock skew, gas, balances), key generation,
# bond and registration, ending in a readiness summary. Thin orchestration over
# `key-gen` / `node bond` / `node register` — it submits no transaction they do
# not. (The exit path below is NOT part of setup.)
decdn_chain setup --mbps 100 --region US \
  --multiaddr /ip4/<public-ip>/udp/4433/quic-v1 --yes --accept-terms

# Or drive the primitives directly:
decdn_chain node bond --mbps 100   # CapacityBond.bond + declareMbps (idempotent:
                                   # tops up only the shortfall, so a re-run after a
                                   # partial failure converges rather than over-bonding)
decdn_chain node register --region US \
  --multiaddr /ip4/<public-ip>/udp/4433/quic-v1 \
  --accept-terms                   # CapacityBond.registerNode — builds the EIP-712
                                   # binding + ed25519 ownership signatures locally.
                                   # --region is REQUIRED (no default).
```

On a dual-stack host, add `--multiaddr /ip6/<public-ipv6>/udp/4433/quic-v1` as well.
Builds since decdn/decdn#2144 (`869141e9`) bind QUIC on both `0.0.0.0:4433` and
`[::]:4433`; check `ss -ulpn` shows `[::]:4433` first. Older builds are IPv4-only on
that port, so register `/ip4/` only there.
To get the address to fund, run `whoami` as `decdn` (also in that section of
`docs/lifecycle.md`). `keystore.json` has no plaintext address field.

```bash
sudo systemd-run --pty --wait --collect -p User=decdn \
  /usr/local/bin/decdn --config /etc/decdn/node.toml whoami \
  --keystore-password-file /etc/decdn/keystore.password
```

Never run `decdn self-update` (decdn v0.2) on a host this role manages. Under plain
`sudo` it replaces `/usr/local/bin/decdn` outside the role's signed-release install,
and the next deploy fails its version check instead of repairing it. The role takes
the pinned line's newest release on every run; to move, change `decdn_node_version`.
The CLI's daily notice suggesting it is off in the rendered `node.toml`
(`decdn_self_update_check`), which these recipes pass as `--config`.

Exiting is the reverse, in order: `decdn node deregister` (leaves the active set
and clears the declared tier — the bond stays deposited and **fully slashable**),
then `decdn node unbond --all` (starts the unbonding window; the node is INACTIVE
for its whole duration, and a second call withdraws once it matures).

`decdn node rotate-key --key iroh` rotates the node's iroh identity. `--key` is
required and has no default; `--key eth` is a different, much heavier operation —
it moves the whole Ethereum identity, which means deregister, a full unbond window,
and re-bonding (resetting `firstBondedAt`).

**Running these from a playbook:** `decdn setup` and `decdn node register` prompt
for terms acceptance and abort in any non-TTY context, so both need
`--accept-terms`; `setup` additionally needs `--yes` to skip its bond-amount
confirmation. All of them read the contract addresses from the `node.toml` this role
renders (`--config /etc/decdn/node.toml`), so those only have to be right once.

**The RPC URL is the exception.** These commands do not read `DECDN_RPC_URL` from the
environment (only the daemon does), and this role keeps `rpc_url` out of `node.toml`
because it may embed an API key. Pass it with `--rpc-url`. The `decdn_chain` helper in
[`docs/lifecycle.md` § Running on-chain commands](../../../docs/lifecycle.md#running-on-chain-commands)
does that from `/etc/decdn/decdn.env`, as the `decdn` user. The tradeoff: the URL sits
in the `decdn` process's argv while the command runs, where other local users can see
it with `ps`. The section there covers the shared-host workaround and the upstream fix
(`env = "DECDN_RPC_URL"` on the CLI's `--rpc-url`).

## Network

| Port | Proto | Bind | Public? |
|------|-------|------|---------|
| `decdn_bind_port` (4433) | QUIC/UDP | 0.0.0.0 | **yes** — opened via `baseline_extra_inbound` |
| metrics (9090) | TCP | 127.0.0.1 | no |
| admin RPC (9191) | TCP | 127.0.0.1 | no |

## Readiness

After starting the daemon the role polls
`http://127.0.0.1:<metrics_port>/metrics` until the node reports boot-ready, then
asserts that the systemd unit is in the `running` state.

Boot-ready means `/metrics` answers 200 and either says exactly
`decdn_node_boot_ready 1` or has no `decdn_node_boot_ready` series at all (a sample
the probe cannot read, such as a labelled one, counts as still booting). A release that carries
[decdn/decdn#2821](https://github.com/decdn/decdn/pull/2821) serves `/metrics`
from process start and holds the gauge at `0` through the RPC preflight and the
boot chain reads, so a 200 alone proves only that the listener is up. Older
releases export no gauge and bind `/metrics` only once boot has finished, so for
them a 200 is still enough.

The probe is **advisory** on timeout: exhausting the window logs a warning but
does **not** fail the deploy. A healthy node can take many minutes to boot (a slow
RPC, chain-read retries). A short probe that hard-failed would therefore
false-fail a healthy deploy, and stretching it to cover the worst case would hang
every deploy for that whole window, so a timeout warns and moves on. The warning
says whether the node was still booting (`decdn_node_boot_ready 0`) or never
answered. A boot that never finishes fires the `DecdnNodeBootStuck` alert
([`monitoring/decdn-node/`](../../../monitoring/decdn-node/)). A metrics endpoint
that *answers* with a non-200 error is treated differently: that is a fault, not
slow startup, so it **fails** the deploy loudly.

The follow-on assert that the `decdn-node.service` unit is `running` (via
`service_facts`) is a **backstop, not a full health check**. It catches a daemon
that exited/failed or a fast crash-loop that tripped systemd's start limit — but
the unit is `Type=simple`, so a wedged-but-alive or slow-crash-looping process
still reports `running`. A *persistent* probe timeout is therefore **not provably
benign**: confirm the node out-of-band before trusting it. Tune the probe window
with `decdn_readiness_retries` × `decdn_readiness_delay` (see
`defaults/main.yml`). When the probe times out, confirm readiness once the node
has settled:

```bash
curl -s http://127.0.0.1:9090/metrics | grep -E '^decdn_node_boot_ready '   # 1 once booted
journalctl -u decdn-node -e               # look for "node runtime ready"
```

Note that neither check proves the node is serving **paid** traffic — that
additionally requires on-chain stake + registration (see
[On-chain onboarding](#on-chain-onboarding)); verify with `decdn node health`.

## Files on the host

- `/usr/local/bin/decdn-node`, `/usr/local/bin/decdn` — daemon + CLI
- `/etc/decdn/node.toml` (`0640 decdn`) — rendered config; non-secret (no `rpc_url`), so it stays `--check`-diffable
- `/etc/decdn/decdn.env` (`0600 decdn`) — the one operator-supplied secret, `DECDN_RPC_URL` (+ any extra env vars), read by the unit via `EnvironmentFile`; role-authored or host-provisioned ([Secrets](#secrets))
- `/etc/decdn/.decdn.env.sha256` (`0600 root`) — role-managed `<source> <sha256>` record of the above: provenance marker, and the trigger for a restart after an out-of-band edit. Not a secret store
- `/etc/decdn/keystore.password` (`0600 decdn`) — operator-provisioned
- `/var/lib/decdn/` (`0700 decdn`) — `node.secret`, `keystore.json`, `cache/`, state
- `/etc/systemd/system/decdn-node.service` — hardened unit, with `LimitNOFILE=65536`

## Day-2

```bash
systemctl status decdn-node
journalctl -u decdn-node -e
# Admin RPC (127.0.0.1:9191). All of these accept --json and --timeout-ms, and
# honour DECDN_ADMIN_URL; `node top` scrapes /metrics and honours DECDN_METRICS_URL.
decdn node health        # identity + process uptime
decdn node status        # DHT health: routing-table fill, active stakers, republish depth
decdn node lanes         # per-lane accrued claim, voucher age, redemption-threshold state
decdn node slashes       # slashes detected against this operator, with appeal deadlines
decdn node top           # live activity: streams, cache hit rate, bytes returned
decdn node evict <HASH>  # force a blob out of the local cache (takedown, corruption)
decdn node reload        # re-read node.toml, apply the five hot-reloadable sections
decdn node drain --wait  # graceful shutdown. Without --wait it is fire-and-forget
                         # (the response means "asked to stop", not "stopped");
                         # --wait polls to completion (--wait-timeout-secs 30).
                         # Under this role's unit (Restart=always) systemd starts
                         # a drained daemon again 5 s later: to take the node
                         # down, use `systemctl stop decdn-node` (same graceful
                         # path, via SIGTERM) or `make decommission`
                         # (which also removes a co-located sponsord).

# Read-only chain query, not admin RPC: lists active registered nodes and maps
# node-ids/regions to operator addresses. Loads no keystore and spends nothing.
decdn node lookup --region US --probe

# If this node is slashed (surfaced by `decdn node slashes` / admin_v1_slashes),
# file an appeal within the ADR 028 window. Needs decdn_slash_appeal_address set in
# node.toml (else pass --slash-appeal-address / DECDN_SLASH_APPEAL_ADDRESS):
decdn appeal slash <SLASH_ID> <EVIDENCE_BUNDLE_HASH>
```

Backups, restores, moving a node to a new host and decommissioning: `make backup`,
`make decommission` and the procedures in [`docs/lifecycle.md`](../../../docs/lifecycle.md).

Upgrades (`release` mode): with a release line, re-deploy — a newer release in the
line no longer matches the version stamp, so the node re-installs and restarts. With
an exact pin, or to move to a new line, change `decdn_node_version` and re-deploy.
The persistent `node.secret` and `keystore.json` are untouched. A new upstream line is
bumped in this repo as below.

Upgrades (`manual` mode): there is **no** version stamp — rebuild the binaries
locally and re-deploy. `copy` compares checksums and re-pushes (and restarts) only
when the control-machine binary actually changed.

Upgrades (`source` mode): move the branch `decdn_node_source_ref` names, or point it
at a new tag or SHA, and re-deploy. The `<repo>@<commit>` stamp no longer matches,
so the node rebuilds (incrementally: `target/` is kept), reinstalls and restarts.

Switching methods: every method clears the other methods' stamps on the host, so
returning to `release` (or `source`) afterwards always re-fetches (or rebuilds) and
re-installs — even when `decdn_node_version` (or the commit) is unchanged.

A binary installed by a run that then failed before its restart handler ran is
still restarted onto: the role records the daemon binary's sha256 after the start
(`decdn_bin_checksum_file`) and restarts the daemon when the installed binary no
longer matches it. On a host that has no record yet (its first run on this role
version), the record is initialised from the binary in place before anything is
installed, so that first run is covered too, and an unchanged daemon is not
restarted.

Every method clears both install stamps before it replaces the first binary, and
records its own only after the `--version` backstop passes, so an install
interrupted half way (a method switch included) is always redone. In `source` mode
the backstop runs the freshly built binaries in a throwaway sandboxed unit
(`systemd-run` with `DynamicUser`, no network, a read-only filesystem), never as
root.

After switching away from `source` for good, `/var/lib/decdn-build` and the
`decdn-build` user stay behind (shared with the `sponsord` roles). Once no role on
the host builds from source: `userdel decdn-build && rm -rf /var/lib/decdn-build`,
and drop its line from `/etc/cron.deny` and `/etc/at.deny`.

## Bumping the decdn release

The role defaults (this role's and the two sponsord roles': one decdn/decdn release
ships the node, the CLI, sponsord and the onramp), the onramp's installer pin and the
chart's `appVersion` name a release line, so a decdn/decdn release in that line reaches
deployments on its own. What cannot resolve a line names one release, and moves on
every upstream release: Compose's three image digests and onramp installer pin, the
chart's example digest, the commented exact-pin examples, and the generated mirrors. `scripts/open-decdn-bump.sh
[vX.Y.Z]` opens that PR: decdn's `sign-release.sh` runs it at the end of each decdn
release, and a maintainer runs it by hand from a decdn/devops clone (with no tag, it
takes decdn's latest release). It works in a worktree at `origin/main`, takes the
digests from the release's assets once their signatures verify against
`files/decdn-release-KEYS.asc`, and lists in the PR body what is left: any schema-key
or KEYS change, a generated mirror that changed within the line, and any generator
that failed. `--dry-run` prints the diff and the PR body instead. The weekly
`upstream-drift` workflow fails while the exact copies are behind the line's newest
release, or a new line is out.

- **A patch release (a `vX.Y.N` in the pinned line `X.Y`)** is a repo-only change: steps 2
  to 4, 6 and 7 below. No release of the collections or the chart is needed, unless
  the mirrors changed (the deployed roles carry them), which the PR body says.
- **A new line (a release outside `X.Y`)** is every step, and the collections and the chart need a
  release after it (RELEASING.md). CI's `helm` job validates the chart against the
  new release's binary (step 5), so a bump PR with no "Needs work" list and a green
  CI needs no hand edits.

The steps:

1. The line: `decdn_node_version` in `defaults/main.yml`, `sponsord_version` in
   `roles/sponsord/defaults/main.yml`, `sponsord_onramp_version` plus
   `sponsord_onramp_decdn_release` (`vX.Y`) in `roles/sponsord_onramp/defaults/main.yml`,
   and `decdn_gateway_version` in `roles/decdn_gateway/defaults/main.yml`.
   If upstream moved `MIN_DECDN_RELEASE` (`crates/sponsord-onramp/src/config.rs`), add
   the new floor to the onramp role's "Refuse a decdn release below the installers'
   floor" assert and a case to `molecule/validation-sponsord`.
2. The generated mirrors, from a decdn checkout at the new tag:
   `scripts/sync-network-profiles.py <checkout> --ref v<version>` and
   `ansible/molecule/schema/files/gen-schema-keys.py <checkout> >
   ansible/molecule/schema/files/schema-keys.txt` (run on a checkout of the tag).
   If the schema keys changed, re-sync `templates/node.toml.j2` (and the chart's
   `values.config`). The generator refuses a config struct its `STRUCT_PATHS` does
   not map (a section upstream added): map it to its TOML path, then decide whether
   the role renders it (v0.2's `[self_update]`, CLI-only, is rendered off).
3. Compose's onramp installer pin: `ONRAMP_DECDN_RELEASE` (`v<version>`) and
   `ONRAMP_DECDN_SUMS_SHA256` (`sha256sum SHA256SUMS` once `SHA256SUMS.asc`
   verifies) in `compose/sponsord-onramp.env.example`. The role reads both from the
   release itself.
4. `DECDN_IMAGE_DIGEST`, `SPONSORD_IMAGE_DIGEST` and `SPONSORD_ONRAMP_IMAGE_DIGEST` in
   `compose/.env.example` (and the node's example digest in
   `charts/decdn-node/values.yaml`), from the release's signed
   `decdn-node-image-digest.txt` (`image-digest.txt` in v0.0.1),
   `sponsord-image-digest.txt` and `sponsord-onramp-image-digest.txt`.
5. The line again: `appVersion` in `charts/decdn-node/Chart.yaml` and the image tag in
   its `artifacthub.io/images` annotation. CI's `helm` job then validates the chart
   against the line's newest `decdn` (`scripts/fetch-decdn-cli.sh`, the same
   resolution and signature check as this role's).
6. `files/decdn-release-KEYS.asc`, if upstream's `KEYS` changed (the sponsord,
   sponsord_onramp and decdn_gateway roles' byte copies with it, and `SECURITY.md`'s
   fingerprints).
7. The commented exact-pin examples (`decdn_node_version`, `decdn_node_source_ref`,
   `sponsord_version`, `sponsord_source_ref`, `sponsord_onramp_version`,
   `sponsord_onramp_source_ref`, `sponsord_onramp_decdn_release` and
   `decdn_gateway_version`, in the inventory
   templates, their `examples/collection-fleet` copies and
   `cloud-init/user-data-publisher.yaml`), and for a new line AGENTS.md's "Pinned
   upstream releases". Other docs name the pin,
   never its number. The changelog entry is the PR title (`feat`, `fix` or `chore`,
   not `ci` or `build`, which the changelogs leave out; RELEASING.md).
8. The monitoring assets, by hand (nothing in CI checks the node's metric names):
   diff upstream's `adr/appendix-observability.md` and the `INBOUND_FAILURE_REASONS`
   list in `crates/node/src/metrics.rs` between the two tags, fix any renamed or
   removed `decdn_*` name in `monitoring/decdn-node/`, add a new inbound failure
   reason to both "Unattributed stream failures" panels, and chart or alert on new
   series worth it (`.claude/skills/grafana-dashboards/SKILL.md`). The same for
   sponsord's `monitoring/sponsord/` against `crates/sponsord/src/metrics.rs`, and the
   env var names Compose and the sponsord roles render against
   `crates/sponsord*/src/config.rs`. Republish the Grafana Cloud copies after the merge.

`make test-scripts` fails while the three roles' lines, the onramp's decdn line, the
chart's `appVersion` and its `artifacthub.io/images` image or AGENTS.md's pinned line
disagree, while Compose's onramp pin is not a release of the line, or while the KEYS
copies and SECURITY.md disagree; the weekly `upstream-drift` job checks the exact
copies against the line's newest release.
