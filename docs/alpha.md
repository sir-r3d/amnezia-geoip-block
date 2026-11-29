# ALPHA — v0.2.2 Application Build Reference

**Status: ALPHA planning document.** This is the point of reference for
building the v0.2.2 application from scratch. It is written so that a future
engineer or AI agent can pick it up without the conversation history and
implement the project correctly.

Companion documents:

- `PLAN.md` — full product plan history (v0.2 design, v0.2.1 installer modes,
  v0.2.2 single-application architecture).
- `README.md` — public bilingual runbook of the v0.1 approach (historical).

Working name: **`amnezia-egress-block`** (CLI name; final name is a release
decision). All identifiers below use this name.

**Convention used in this document:**

- `[STEP-N]` — ordered implementation step. Do them in order.
- **DoD** (Definition of Done) — verifiable condition to mark the step complete.
- **Error check** — known failure modes to test for at that step.
- **P0 / P1 / P2** — priority: P0 = absolutely required for the program to
  function at all, P1 = quality of life, P2 = secondary/future.

---

## 1. Product summary

A single Python 3 (standard library only) command-line application that
installs, maintains, and removes a destination-IP firewall policy for Amnezia
VPN client traffic on an Ubuntu + Docker host.

Core loop: **discover → validate → reconcile → report.**

- Discovers which Docker containers carry protected VPN egress paths.
- Builds ipsets from configured list sources.
- Installs exactly one tagged `iptables` rule per verified path in Docker's
  `DOCKER-USER` chain.
- Re-runs on a systemd timer and after boot so the policy survives container
  recreation, IP changes, and reboots.
- Removes everything it created — and nothing else — via `remove`.

Non-goals: managing VPN containers, editing Amnezia configuration, flushing
any firewall chain, blocking anything by default beyond the documentation
test set.

---

## 2. Hard requirements

### 2.1 Reversibility (installation must be 100% reversible)

1. **Ownership tagging.** Every created resource carries an owner marker:
   - iptables rule: `-m comment --comment 'amnezia-egress-block:v0.2.2'`
   - ipsets: prefix `aeb_` (`aeb_v4`, `aeb_v6`, `aeb_v4_new`, `aeb_v6_new`)
   - systemd units: `amnezia-egress-block.service` / `.timer`
   - files: only under `/usr/local/bin`, `/usr/local/lib/amnezia-egress-block`,
     `/etc/amnezia-egress-block`, `/var/lib/amnezia-egress-block`
2. **State ledger.** Before the first mutation, record intended actions in
   `state.json`; update it after each completed phase. `remove` reads the
   ledger — it never guesses.
3. **Backup before overwrite.** `install` copies any pre-existing config to
   `/var/lib/amnezia-egress-block/backup-<utc>/` before writing.
4. **Inverse operations only.** `remove` deletes rules by exact match, destroys
   project ipsets, uninstalls project units, deletes project files. It never
   runs `iptables -F/-X`, `nft flush`, `docker` mutations, or package removal.
   The `ipset` package stays installed.
5. **Transaction boundaries.** If any install phase fails, run the inverse of
   all completed phases in reverse order (journal in `state.json`), leaving the
   system as it was, then exit non-zero.
6. **No disruption by design.** The policy only ADDS drop rules for selected
   VPN egress sources; SSH, host traffic, Docker management, Hiddify, and all
   unmanaged containers are untouched at every moment. Rule application is
   additive (`-I` insert or `-A` append), never replacing chain contents.

**Error check (R1):** after `install` then `remove` on a test VM, the output of
`iptables-save`, `ipset list -n`, `systemctl list-unit-files`, and the file
trees under the four owned paths must be byte-identical to the pre-install
snapshot (except the optional kept config, when `--purge` was not used).

### 2.2 Failsafe behavior (failure matrix)

| # | Failure scenario | Required behavior |
|---|---|---|
| F1 | Unexpected shutdown during install | Journal in `state.json` records the last completed phase. Next run detects "partial" status, offers `rollback` (inverse phases) or completes. No half-applied rules: each rule is written atomically and logged as it lands. |
| F2 | Unexpected shutdown during reconcile/update | Kernel `ipset swap` is atomic: either old or new set is active. Orphaned `*_new` sets from an interrupted run are detected and destroyed at the start of the next run. |
| F3 | Network/connection loss during list download | Download has timeouts, retries, and `--fail` semantics. On any failure: keep the current active set, log the error, exit non-zero (never install an empty or partial list). |
| F4 | Host IP change (server readdressed) | Rules must NOT embed the host's public IP. Only container-side post-NAT source addresses and bridge interfaces are used, and these are re-discovered every reconcile. A host IP change requires no config edit. |
| F5 | Container IP change / Docker reshuffle (recreate, network recreate, compose force-recreate) | Selectors match container ID/name/label, never a stored IP. Every reconcile re-inspects and rewrites only stale project rules. Verified by lifecycle test L2. |
| F6 | System reboot | Units ordered `After=network-online.target docker.service`. ipsets are NOT persistent — they are rebuilt at boot by the service. First reconcile runs shortly after boot (`OnBootSec`). Residual boot gap is documented and bounded (see [STEP-10]). |
| F7 | Docker daemon absent/down at run time | Service waits (bounded retry with backoff, e.g. 30 s × 10) then exits `1` without touching rules. Existing policy remains as-is (fail-static). |
| F8 | Selected container temporarily absent (restart window) | Preserve last verified rules; log warning; retry next cycle. Do NOT delete protection during a restart. |
| F9 | Selected container permanently removed | Report it; require explicit confirmation before removing its protection (interactive), or keep it flagged stale in `status` for non-interactive runs. |
| F10 | Ambiguous discovery (multiple candidate matches) | Exit code `3`, change nothing, print candidates. `--yes` does NOT override ambiguity. |
| F11 | Unsupported topology (no DOCKER-USER, native nftables, macvlan/host network) | Exit code `2` at preflight; change nothing. |
| F12 | Disk full / read-only fs | Preflight checks writable paths and free space; atomic temp-file writes avoid truncated files. |
| F13 | Power loss between rule add and state log | `reconcile` is idempotent: on next run it re-scans `iptables-save` for project comments and deduplicates before adding. |
| F14 | Version upgrade over older install | `install` reads existing `state.json`, migrates owned resources from the old tag to the new tag, records backup. Never leaks rules tagged with an old version. |

**Error check (R2):** inject each of F1–F13 on a disposable VM and confirm the
"required behavior" column. F2 and F13 specifically reproduce the v0.1 bug
(`ipset swap` against a missing set crashed the updater) — the new code must
create the destination set first or handle its absence.

---

## 3. Feature list

### P0 — absolutely required for the program to function

No released build may exist without all of these. Implement in this order.

| ID | Feature | Why it is essential |
|----|---------|---------------------|
| P0-1 | CLI shell: `argparse` dispatch, global `--version`/`--help`, subcommand registry, exit-code constants (0/1/2/3/4) | Everything else hangs off this; defines the product surface |
| P0-2 | Config module: load, schema-validate, atomic save of `/etc/amnezia-egress-block/config` | Holds protocol selectors and list sources; validated before any action |
| P0-3 | Preflight/backend detection: root check, Ubuntu check, `docker` reachable, `iptables`+`ipset` present, `DOCKER-USER` exists, topology classification | Prevents writing into the wrong firewall; fails fast with code 2 |
| P0-4 | Docker discovery: `docker inspect` (JSON) → container ID/name/labels/networks/IPs/bridge, post-NAT source, classification (routed-vpn / proxy / unknown) | The whole point: dynamic paths instead of hardcoded IPs |
| P0-5 | ipset engine: create `aeb_v4`/`aeb_v6`, load entries from validated CIDRs, atomic `_new` + swap, orphan cleanup, destroy | Holds the blocklist in the kernel |
| P0-6 | iptables rule ownership: `has-rule` (parse `iptables-save`), `add` (idempotent), `remove-by-comment` (exact), never flush | The actual enforcement point + reversibility |
| P0-7 | List-source engine: source registry, static/file/url types, CIDR validation (`ipaddress`), min-size guard, ordered merge | Turns config into set contents; static test-set is the only default |
| P0-8 | `reconcile` command: orchestrate 3–7, journal every phase, idempotent | The core loop run manually, by timer, and at boot |
| P0-9 | State ledger (`state.json`): schema, phase journal, atomic write | Makes `remove`/`rollback` exact; enables F1/F14 |
| P0-10 | `install` command: preflight → backup → dry-run plan → confirm → apply → ledger; automatic rollback on failure | Delivers reversibility requirement 2.1 |
| P0-11 | `remove` command: ledger-driven inverse operations, `--purge` option | Delivers reversibility requirement 2.1 |
| P0-12 | systemd templates + `service enable/disable` (oneshot service, timer with boot + daily triggers, `After=` ordering) | Failsafe F6/F7; automation of the core loop |
| P0-13 | `status` command: read-only report of discovery, sets, rules, units, ledger, warnings | Verification surface; safe for scripting |

**Error check (P0):** a build containing only P0-1…P0-13 must be able to run,
on a clean VM: `--version` → `install --dry-run` → `install` → verify test-set
counter increments → `status` → `remove` → verify clean state. If any of those
six transitions cannot complete, a P0 item is incomplete.

### P1 — quality-of-life features (discussed so far)

These improve usability/safety but do not prevent the program from functioning.

| ID | Feature | Notes |
|----|---------|-------|
| P1-1 | `--dry-run` on every mutating command | Prints exact iptables/ipset/file operations |
| P1-2 | `doctor` diagnostics with actionable messages | Read-only; distinguishes F-conditions for the operator |
| P1-3 | `update` command: refetch enabled sources, verify pins, atomic swap, `--force` override | Split from `reconcile` so firewall sync and downloads are independent |
| P1-4 | `lists list/add/remove/test` | The user-defined list extension point |
| P1-5 | SHA-256 pinning per source, fail-closed on mismatch | Pinned digest stored in config; `update --force` overrides |
| P1-6 | Interactive manual wizard (`install --manual`) | Per-protocol selection: AmneziaWG / WireGuard / OpenVPN / exclude proxy containers |
| P1-7 | Automatic mode (`install --auto`) with `YES, INSTALL` confirmation gate | Classifies candidates; refuses if none unambiguous |
| P1-8 | `--yes` non-interactive flag with hard refusals (ambiguity, unsupported layout, source overlap) | For provisioning automation |
| P1-9 | Journald logging with structured phases (`StandardOutput=journal`) | No custom log files |
| P1-10 | `rollback` command (restore pre-install snapshot) | Complements `remove` for failed installs |
| P1-11 | Bootstrap `install.sh` (download tagged release, verify checksum, invoke `install`) | Reviewable download-first flow documented |
| P1-12 | IPv6 handling: separate `aeb_v6` set + rule only when protocol actually routes v6 | Default off; explicit opt-in |
| P1-13 | Hiddify/exclusion examples and overlap detection in config validation | Guards the original deployment scenario |
| P1-14 | Backup + config migration on upgrade (relates F14) | Timestamped backup dir, ledger migration |
| P1-15 | Exit-code documentation and stable machine-readable `status --json` | Enables external monitoring |

### P2 — secondary functions (discussed so far)

| ID | Feature | Notes |
|----|---------|-------|
| P2-1 | Docker event watcher (react instantly to container recreation) | Optional accelerator; timer remains the recovery mechanism |
| P2-2 | Multi-protocol coverage incl. OpenVPN and additional Amnezia protocols | Each path discovered and tested separately |
| P2-3 | Proxy-style protocol support (XRay/SS/SOCKS/TProxy) — container `OUTPUT` path | Different enforcement point; explicit opt-in only |
| P2-4 | `OnCalendar` cadence + near-real-time list refresh | Tunable refresh policy |
| P2-5 | Static Docker addresses option (compose `ipv4_address`) | Complementary, not a replacement for discovery |
| P2-6 | Bash/zsh completion, man page | Distribution polish |
| P2-7 | `.deb` package build + signed GitHub release with SHA-256 manifest | Packaging channel |
| P2-8 | Notification hooks (webhook/mail on reconcile failure) | Ops integration |
| P2-9 | Rule counter-based health checks in `doctor` (traffic actually hitting the rule) | Deeper verification |
| P2-10 | Containerized integration test harness (docker-compose lab, CI job) | Automated lifecycle tests |

---

## 4. Project structure (exact skeleton)

```text
amnezia-egress-block/
├── ALPHA.md                        # this document (or kept in docs/)
├── README.md                       # bilingual user documentation
├── LICENSE
├── pyproject.toml                  # metadata only: name, __version__, no deps
├── install.sh                      # thin bootstrap (P1-11)
├── bin/
│   └── amnezia-egress-block        # entry: #!/usr/bin/env python3 → cli.main()
├── amnezia_egress_block/
│   ├── __init__.py                 # __version__ = "0.2.2a1"
│   ├── cli.py                      # argparse tree, exit codes, dispatch  [P0-1]
│   ├── errors.py                   # AppError hierarchy + EXIT_* constants
│   ├── config.py                   # schema, load/save/validate           [P0-2]
│   ├── preflight.py                # backend + topology detection         [P0-3]
│   ├── discovery.py                # docker inspect → PathRecord objects  [P0-4]
│   ├── ipsets.py                   # create/load/swap/destroy/orphans     [P0-5]
│   ├── rules.py                    # iptables ownership operations       [P0-6]
│   ├── lists.py                    # source registry + validation/merge   [P0-7]
│   ├── reconcile.py                # orchestration + phase journal        [P0-8]
│   ├── ledger.py                   # state.json read/write (atomic)       [P0-9]
│   ├── installer.py                # install/remove/rollback flows        [P0-10/11]
│   ├── service.py                  # unit template render/install        [P0-12]
│   ├── status.py                   # read-only reporting (+ --json)       [P0-13]
│   └── util.py                     # run(), atomic_write(), logging setup
├── systemd/
│   ├── amnezia-egress-block.service.tmpl
│   └── amnezia-egress-block.timer.tmpl
├── config/
│   └── defaults.conf               # ships ONLY the static test-set source
├── tests/
│   ├── test_cli.py
│   ├── test_config.py
│   ├── test_lists.py
│   ├── test_ipsets.py              # uses mocked runner, no root
│   ├── test_rules.py               # golden iptables-save fixtures
│   └── fixtures/                   # recorded docker inspect JSON, iptables-save
└── docs/
    └── failure-matrix.md            # §2.2 table expanded with repro steps
```

Runtime layout on the target host:

```text
/usr/local/bin/amnezia-egress-block            # entry point
/usr/local/lib/amnezia-egress-block/           # package files
/etc/amnezia-egress-block/config               # user configuration
/var/lib/amnezia-egress-block/state.json       # ledger
/var/lib/amnezia-egress-block/backup-<utc>/    # config backups
/var/lib/amnezia-egress-block/lists/           # cached source contents
/etc/systemd/system/amnezia-egress-block.{service,timer}
```

**Error check (S1):** every name in the tree appears in exactly one owner
module; no circular imports (`cli` may import all; feature modules import only
`errors`, `util`, `config`). Enforce with `python -m compileall` and an import
linter or a simple `python -c "import amnezia_egress_block.cli"` smoke test.

---

## 5. Skeleton implementation — exactly what to build, with explanations

The skeleton = a runnable program that parses commands, loads config, reports
version/status, and does **nothing destructive yet**. It exists to lock the
interfaces before logic lands.

### [STEP-1] Repository bootstrap

Create the tree from §4 with empty/`pass` modules, `pyproject.toml`, `LICENSE`,
`.gitignore`. Initialize git, create tag `v0.2.2a1` skeleton milestone.

- **DoD:** `python3 -m compileall .` succeeds; tree matches §4.
- **Error check:** package directory uses underscores
  (`amnezia_egress_block`), CLI file uses hyphens — never mix them in import
  statements.

### [STEP-2] `errors.py` + `__init__.py`

Define `EXIT_OK=0, EXIT_FAILURE=1, EXIT_UNSUPPORTED=2, EXIT_AMBIGUOUS=3,
EXIT_VALIDATION=4` and an `AppError(message, exit_code, hint)` base with
subclasses `PreflightError`, `DiscoveryError`, `ListError`, `StateError`.

- **Why first:** every later module raises typed errors; `cli` is the single
  place that converts them to exit codes and messages. No `sys.exit()` scattered
  through the codebase.
- **DoD:** `python -c "from amnezia_egress_block.errors import AppError"` works.

### [STEP-3] `cli.py` skeleton

`argparse` with subparsers for all commands listed in §6 (even if handlers are
stubs printing "not implemented"). Global `-V/--version` prints
`f"{name} {__version__}"`. A `main(argv=None) -> int` function returns exit
codes; `bin/amnezia-egress-block` calls `sys.exit(main())`.

- **Why:** testable without subprocess; `--help` output becomes the contract
  for docs.
- **Error check (C1):** put `--version` on the *main* parser, not a subparser,
  so `amnezia-egress-block --version` works and `... status --version` fails
  predictably. Test both. Ensure unknown subcommand exits `2` (argparse
  default is `2` — align your constants to match, do not fight argparse).

### [STEP-4] `util.py`

Helpers: `run(cmd, timeout, check) -> CompletedProcess` (never uses
`shell=True`), `atomic_write(path, text, mode)` (write `path.tmp` → `fsync` →
`os.replace`), `require_root()`, structured logger to stdout (journald picks it
up).

- **Why:** atomic replace is what makes F1/F12 (power loss, disk full) safe;
  no-shell execution prevents quoting bugs with container names.
- **DoD:** unit test: `atomic_write` over an existing file never leaves a
  partially written file (simulate exception mid-write).

### [STEP-5] `config.py` skeleton

Use `configparser` with **flat section names**: `[source:my-list]`,
`[protocol:amneziawg]`, `[main]`. (See error check C2.) Provide
`load()` → dataclass-ish dict, `validate()` returning list of problems,
`save()` via `atomic_write`. Ship `config/defaults.conf` containing only the
static test-set source.

- **Error check (C2):** PLAN.md v0.2.2 sketched `[source "my-list"]` — quoted
  section names parse but are painful to key against
  (`cfg['source "my-list"']`) and invite typos. **Decision: use
  `[source:my-list]`.** Also set `configparser.ConfigParser(interpolation=None)`
  so URLs containing `%` do not raise.
- **DoD:** tests: missing file → defaults; bad CIDR → validation error code 4;
  unknown key → warning not crash; round-trip save/load equality.

### [STEP-6] `ledger.py`

`state.json` schema:

```json
{
  "version": "0.2.2a1",
  "status": "installed | partial | removing",
  "phase": "files | config | sets | rules | units | done",
  "phases_completed": ["files", "config"],
  "owned": {"files": [], "units": [], "sets": [], "rules": ["<rule spec>"]},
  "backup_dir": "/var/lib/...",
  "started_utc": "..."
}
```

All transitions via `update(**fields)` using atomic writes.

- **Why:** `status`, `remove`, `rollback`, and crash-recovery (F1) all read
  this single source of truth.
- **DoD:** test: kill the writer mid-update (exception injection) → file is
  either old or new JSON, never truncated; `load()` tolerates absence (fresh
  system) but raises `StateError` on corrupt content.

### [STEP-7] Stub handlers + first runnable build

Wire `status` to print ledger + config path; all other handlers raise
`AppError("not implemented", EXIT_FAILURE)`.

- **DoD:** the six-transition smoke test from §3 (except the parts needing
  P0-4…P0-12) behaves with clear messages and correct exit codes.
- **Error check (S2):** run `python -m unittest` (or pytest) in CI; zero
  third-party runtime imports (`grep -r "import requests\|import yaml"` must
  be empty).

**Skeleton complete = Steps 1–7.** At that point interfaces, error model,
config schema, ledger schema, and CLI contract are frozen; each remaining P0
feature then implements one module behind a tested interface.

---

## 6. Command contract (freeze this at skeleton time)

```bash
amnezia-egress-block --version
amnezia-egress-block --help
amnezia-egress-block install   [--auto|--manual] [--dry-run] [--yes]
amnezia-egress-block remove    [--purge] [--yes]
amnezia-egress-block reconcile [--dry-run] [--from-systemd]
amnezia-egress-block status    [--json]
amnezia-egress-block doctor
amnezia-egress-block update    [--force]
amnezia-egress-block lists     list|add|remove|test
amnezia-egress-block service   enable|disable|status
amnezia-egress-block config    show|path|validate
amnezia-egress-block rollback
```

Exit codes: `0` ok · `1` runtime failure · `2` unsupported topology (and
argparse usage errors) · `3` ambiguous discovery · `4` validation error.

Rules: mutating commands accept `--dry-run`; `status`, `doctor`,
`config show|path|validate`, `lists list` are strictly read-only; everything
is idempotent.

---

## 7. Secondary functions — what needs to be done and how (with explanations)

These build on the frozen P0 interfaces. Implement in the listed order; each
explains *why* it is safe to add after P0.

### [SEC-1] List sources beyond the test set (`lists add`, `update`) — P1-3/P1-4/P1-5

**How:**
1. Extend `lists.py` source types: `static` (inline entries), `file` (local
   path), `url` (https, timeout + `urllib` with TLS verification).
2. Validation pipeline per source: HTTP status → size sanity → line parse →
   every entry passes `ipaddress.ip_network(strict=False)` → `min_entries` →
   optional `sha256` pin match.
3. Merge enabled sources in config order into a temp restore file →
   `aeb_v4_new` → validate count → `ipset swap aeb_v4_new aeb_v4` → recreate
   `_new` as empty scratch or destroy.
4. `update --force` skips only the pin check, never CIDR validation.

**Why this order:** the swap is the atomic commit (F2); validation happens
before any kernel state changes, so a bad download can never degrade the active
policy. Pin mismatch fails closed with exit `4`.

### [SEC-2] Docker discovery depth (`reconcile` correctness) — P0-4 hardening → P2-1

**How:**
1. `docker inspect --format '{{json .}}'` per container (JSON, not
   human-format parsing) → labels, networks, IPs, endpoint settings.
2. `docker network inspect` → bridge name (`br-…` or user-defined name →
   `docker network inspect -f '{{.Id}}'` mapping to host interface via
   `/sys/class/net` or `ip -br link`).
3. `docker exec <c> ip route` + `ip -6 route` + `iptables -t nat -S
   POSTROUTING` to identify the post-NAT source and egress interface.
4. Produce `PathRecord(protocol, container_id, network, bridge,
   post_nat_source, ipv4, ipv6)`; rules are generated only from records that
   pass all checks.
5. P2-1: subscribe to `docker events --filter type=container` on a best-effort
   thread/process; on event → debounce → spawn `reconcile`. Timer stays the
   authority if the watcher dies.

**Why after skeleton:** discovery is pure functions over JSON → perfectly
unit-testable with fixtures (`tests/fixtures/docker-inspect-*.json`), no Docker
needed for CI. The event watcher is last because it's an optimization, and a
missed event must never be fatal (timer covers it).

### [SEC-3] Firewall rule engine correctness (idempotent, exact, never flush) — P0-6 details

**How:**
1. Parse `iptables-save` (not `iptables -L`) to find lines containing the
   exact owner comment → authoritative owned-rule list.
2. `add(spec)`: if identical spec exists → no-op; if a stale project rule with
   same comment but different spec exists → delete stale, add current.
3. `remove_by_comment()`: delete every owned line, re-read, repeat until none
   (bounded loop, max 10 iterations → otherwise `StateError`).
4. Never issue `-F`, `-X`, `-t nat` mutations, or `iptables-restore` of a full
   table.
5. Ordering: insert owned DROP rules at position 1 of `DOCKER-USER` (before
   Docker's ACCEPT rules) — verify with a counter test after every apply.

**Why:** exact-spec delete avoids removing someone else's identical-looking
rule; comment scan makes the engine self-healing after F13.

### [SEC-4] systemd service & boot hardening — P0-12 → F6/F7 refinement

**How:**
1. Service `Type=oneshot`, `ExecStart=/usr/local/bin/amnezia-egress-block
   reconcile --from-systemd`, `TimeoutStartSec=120`.
2. `After=network-online.target docker.service` +
   `Wants=network-online.target docker.service`.
3. Inside `reconcile`, a bounded wait loop for `docker info` success
   (handles ordering gaps that `After=` alone cannot guarantee).
4. Timer: `OnBootSec=90s` (Docker + containers usually up), then
   `OnUnitActiveSec=24h`; add `RandomizedDelaySec=5m` to avoid thundering
   herd on fleets.
5. Residual gap (packets forwarded before first successful reconcile) is
   documented in README; a true fail-closed boot requires an early
   `iptables-restore` drop or static addresses — explicitly out of ALPHA scope.

**Error check (C3):** unit files are rendered from templates with proper
quoting; `systemd-analyze verify <unit>` passes; `daemon-reload` is always
called after writing a unit; enable/disable manipulate only project units.

### [SEC-5] Interactive manual wizard and auto mode — P1-6/P1-7

**How:** `install --auto` runs discovery → filters `routed-vpn` &&
unambiguous → prints plan table → requires typed `YES, INSTALL`.
`install --manual` walks candidates one by one: show evidence commands
(`docker inspect`, routes, NAT), let the operator include/exclude, choose
families, then the same confirmation. Both write selectors into config before
creating rules, so the wizard's decisions persist across reconciles.

**Why safe:** it is a config-authoring layer over P0 — it cannot create a
rule the reconciler would not independently re-derive from config + discovery.

### [SEC-6] IPv6 as an explicit opt-in — P1-12

**How:** config `ipv6=true` per protocol; requires (a) the discovered path to
show a global v6 address/route, (b) `aeb_v6` built from v6 sources, (c) an
`ip6tables` rule mirroring the v4 rule. If the path lacks v6, `status` warns
"IPv6 configured but not routed — not enforced."

**Why:** never claim protection that the topology cannot deliver.

### [SEC-7] Bootstrap installer & release engineering — P1-11, P2-7

**How:** `install.sh` = `curl -fsSL` to a pinned tag URL, print SHA-256,
compare against release manifest, `sudo bash`. CI (GitHub Actions) runs
unit tests + `shellcheck install.sh` + `systemd-analyze verify` on templates,
then publishes tag + checksums. No moving-branch installs in docs.

### [SEC-8] Tests for secondary functions — continuous

- Unit (no root): CLI dispatch, config validation, list merge/pins, rule-spec
  generation, ledger round-trip, discovery-from-fixtures.
- Integration (root, disposable VM): §8 checklist.
- Regression: `grep -rniE '\bru\b|russia|ipdeny' --include='*.py'
  --include='*.conf'` returns nothing (see error check C4).

---

## 8. Verification checklist (run before calling anything releasable)

1. `python3 -m compileall .` and `python3 -m unittest` green; no third-party
   runtime imports.
2. `shellcheck install.sh` clean; `systemd-analyze verify` clean.
3. On a disposable VM: `install --dry-run` (no changes), then `install`.
   - `iptables -S DOCKER-USER` shows exactly the project rules and nothing
     else changed (`iptables-save` diff = project lines only).
   - Test-set traffic increments the rule counter; a control destination
     still returns HTTP 200.
4. Lifecycle: restart container → recreate container → recreate network →
   reboot host → `reconcile` restores correct rules every time (F5/F6).
5. Failure injection: pull network during `update` (active set intact, exit
   `1`); corrupt a source (exit `4`); fake two matching containers (exit `3`);
   remove `DOCKER-USER` (exit `2`).
6. `remove` → R1 byte-identical snapshot check; Docker/Fail2ban/SSH/Hiddify all
   still healthy; `ipset` package still installed.
7. Re-run `install` after `remove` — clean second install (idempotency).

---

## 9. Cross-review: errors found and decisions made

These are concrete defects/gaps identified while reviewing the existing plan
documents. Future implementers must follow the decisions, not the older text.

1. **C2 — quoted config section names.** PLAN.md v0.2.2 example
   `[source "my-list"]` is awkward to key against. → Use `[source:my-list]`,
   `interpolation=None`.
2. **C4 — the "grep no `ru`" regression test will false-positive** on
   legitimate words (`structure`, `secure`, `Russia` in historical docs). →
   Scope it: word-boundary `\\bru\\b` + `russia` + `ipdeny` limited to code,
   configs, and help text; exclude `docs/history/`.
3. **C5 — `After=docker.service` does not wait for Docker to be *ready*,** only
   for unit start ordering. → Keep `After=` *and* add the bounded `docker info`
   wait inside `reconcile` (SEC-4.3).
4. **C6 — v0.1 bug class must be explicitly regression-tested:** `ipset swap`
   against a missing destination set fails. → `ipsets.py` ensures destination
   set exists (create empty if absent) before swap; unit test simulates the
   missing-set condition.
5. **C7 — deleting an ipset that a rule references fails.** → Enforce ordering
   in `remove`: rules first (by comment), sets second; the ledger records the
   order and `remove` asserts it.
6. **C8 — argparse's usage-error exit code is 2,** colliding with
   "unsupported topology". → Document that `2` covers both usage and
   unsupported-topology (common convention), or move unsupported-topology to a
   distinct code before freezing the contract in §6. **Decide at STEP-3.**
7. **C9 — `docker ps`/`inspect` output drift across Docker versions.** → Only
   `--format '{{json …}}'` / full JSON output is parsed; fixtures for at least
   Docker 24/26/27 recorded in `tests/fixtures/`.
8. **C10 — race between discovery and apply (TOCTOU).** A container can be
   recreated between inspect and iptables write. → Re-verify the record's
   container ID immediately before adding its rule; if changed, abort the
   record and let the next reconcile converge (self-healing by design).
9. **C11 — `state.json` and rules can diverge** (external edit of iptables).
   → `reconcile` trusts the *kernel* (comment scan) over the ledger for rules,
   and repairs the ledger to match (ledger is a log, not the truth).
10. **C12 — bootstrap `install.sh` vs. application duplication.** The
    bootstrap must contain ZERO business logic — only download, verify,
    extract, exec. Anything else creates two codebases to maintain.
11. **C13 — test-set is documentation-only and unroutable,** so a "blocking
    works" test needs a counter check, not a reachability check (a
    non-existent host is unreachable anyway). Never treat "connection failed"
    as proof of blocking; treat "counter incremented" as proof.
12. **C14 — the boot gap is real and unavoidable in the current design.** It
    must be documented honestly in README rather than implied away by
    `OnBootSec`.

---

## 10. Suggested further improvements (my recommendations beyond the plan)

1. **Read-only `plan` command** — show the exact rule/restore-file diff that
   `reconcile` would apply, in unified-diff form. Great for code review of
   firewall changes and for AI-agent-driven operations.
2. **Simulation mode** — `--simulate` replays discovery against fixtures and
   outputs what *would* change; doubles as the CI harness.
3. **Health probe in `doctor`** — verify rule counters move during an active
   probe initiated through the VPN (when a client config is available), turning
   F-tests into one command.
4. **Declarative policy output** — emit `iptables-restore`-style fragment for
   the owned rules as an artifact, enabling manual audit and third-party
   verification.
5. **Docker labels contract** — if this project controls any deployment glue,
   label protected containers (`aeb.protect=true`) so discovery stops relying
   on heuristics; make labels the preferred selector, with names as fallback.
6. **Host-side allowlist guard** — an explicit `never_block=` config list
   (e.g. monitoring endpoints, DNS resolvers) applied as higher-priority ACCEPT
   rules for defense-in-depth against over-broad user lists.
7. **Rate-limited, structured reconcile reports** — one journald line per run:
   `ok paths=2 sets=4512 rules=2 dur=310ms` — trivially parseable for
   monitoring and for `last-run` display in `status`.
8. **Fuzz the parsers** — property-test CIDR/list parsing with random garbage
   inputs (list files are untrusted remote content).
9. **Consider nftables-native backend behind the same interface** —
   `rules.py` as a backend interface (`iptables-DOCKER-USER`,
   `nft-table`) selected by preflight; keeps v0.3+ from rewriting P0.
10. **Packaging as a `.deb`** with `postinst`/`prerm` running exactly
    `install`/`remove` — gives distro-grade reversibility semantics and an
    audit trail via dpkg.
11. **Design a policy test corpus** — a small set of real client configs
    (AWG, WG, OpenVPN) replayed in a CI lab to keep multi-protocol support
    honest as Amnezia versions move.
12. **Threat-model note in README** — GeoIP lists are approximate and
    evadable (CDNs, anycast); document what this tool does *not* guarantee so
    operators deploy it with correct expectations.

---

## 11. Implementation order summary (quick reference)

```text
Phase 0 (skeleton):  STEP-1 … STEP-7         → runnable, inert program
Phase 1 (P0 core):   P0-3 → P0-4 → P0-5 → P0-6 → P0-7 → P0-8 → P0-9
                     → P0-10 → P0-11 → P0-12 → P0-13
Phase 2 (safety net): failure-matrix tests F1–F14, §8 checklist
Phase 3 (P1):        P1-1 … P1-15 (see table)
Phase 4 (P2):        P2-1 … P2-10 (see table)
Phase 5 (release):   SEC-7 release engineering, README final pass
```

At every phase boundary: run §8 checklist. Never start a phase with failing
checks from the previous one.
