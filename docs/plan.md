# AmneziaWG GeoIP Egress Block v0.2

## Goal

Update the current Russia destination-IP blocking implementation so it remains
correct when Docker recreates containers, networks change, or additional
Amnezia VPN protocols are installed.

The policy must block selected Amnezia VPN client traffic only. It must not
silently block the Ubuntu host, unrelated Docker services, Hiddify, or other
proxy services unless the administrator explicitly includes them.

## Current v0.1 Limitations

- The rule matches one manually configured Docker bridge and container IP.
- Container IP changes after recreation can make the rule ineffective.
- An old IP rule can remain after a container is recreated.
- Docker may later assign the old IP to another service, causing incorrect
  filtering.
- Newly installed WireGuard, OpenVPN, XRay, or other protocols are not added
  automatically.
- Container names are not a stable public API and must not be assumed.
- Containers can be attached to multiple Docker networks and have multiple
  interfaces and IP addresses.
- The current implementation enforces IPv4 only.
- The updater starts after boot but does not guarantee filtering from the first
  forwarded packet.
- The updater assumes the iptables/Docker `DOCKER-USER` layout.
- The implementation does not yet provide a complete protocol inventory or
  an explicit fail-safe response to ambiguous discovery results.

## Design Principles

- Discover current runtime state instead of relying on fixed container IPs.
- Use stable metadata where available, but require administrator confirmation
  when metadata is missing or ambiguous.
- Manage only rules owned by this project.
- Never flush `iptables`, nftables, Docker, or unrelated firewall chains.
- Keep Hiddify and unrelated services excluded by default.
- Replace IP sets atomically so an existing valid policy remains active during
  updates.
- Fail closed for an already protected protocol when discovery temporarily
  fails; do not replace a working set with an empty list.
- Fail safe for unknown protocols: do not guess that a container is a VPN.
- Test every supported protocol through a real client connection.

## v0.2 Implementation Steps

### 1. Define configuration

Replace the single `AMNEZIA_CONTAINER_IP` setting with a configuration file,
for example `/etc/amnezia-ru-block/config`.

The configuration should define:

- Enabled policy mode: `iptables-docker-user`, native nftables, or unsupported.
- Expected Docker network names or network IDs.
- Explicit protocol/container selectors.
- Whether each protocol is enabled for blocking.
- Whether IPv6 enforcement is required.
- List source URLs and minimum acceptable list sizes.
- A project-owned rule comment/tag.

Example selector concepts:

```text
protocol=amneziawg
container=administrator-confirmed-container-name
network=administrator-confirmed-network-name
enabled=true
```

Prefer Docker labels if Amnezia or a wrapper deployment provides stable labels.
Do not invent labels that Amnezia will not preserve. Container names may be
used as an explicit administrator configuration value, but not as a universal
Amnezia naming convention.

### 2. Detect the firewall backend

Before changing rules, detect and record:

```bash
iptables -V
iptables -S DOCKER-USER
nft list ruleset
docker info
```

Support the known `iptables-nft` plus Docker `DOCKER-USER` layout first.
Explicitly stop with a clear message for:

- Docker's native nftables backend unless a tested nftables implementation is
  available.
- Missing `DOCKER-USER` chain.
- Host networking, macvlan, ipvlan, or non-bridge layouts not covered by the
  discovery logic.
- Multiple ambiguous candidate containers.

Do not silently install a rule into the wrong hook.

### 3. Discover protocol containers

Create a discovery function that gathers, for each configured protocol:

- Container ID and name.
- Image name and image ID.
- Docker labels.
- Running state and restart policy.
- Every attached network.
- Every container IP address.
- Host bridge/interface corresponding to the selected network.
- Container routes and default route.
- VPN tunnel interface and client subnet.
- Container NAT rules and outbound interfaces.

Use Docker inspection rather than parsing human-formatted output where possible:

```bash
docker ps --format '{{.ID}}\t{{.Names}}\t{{.Image}}'
docker inspect <container>
docker network inspect <network>
docker exec <container> ip -br addr
docker exec <container> ip route
docker exec <container> ip -6 route
docker exec <container> iptables -t nat -S POSTROUTING
```

The discovery result must identify the post-NAT source address and host bridge
used by client egress. A container's VPN client subnet alone is insufficient
when NAT occurs inside the container.

### 4. Support multiple protocols explicitly

Represent protected egress paths as a set of records:

```text
protocol
container_id
network
host_bridge
post_nat_source
ipv4_enabled
ipv6_enabled
```

Add one firewall rule for every verified record. This should support at least:

- AmneziaWG.
- Regular WireGuard.
- OpenVPN where its traffic follows the same Docker forwarding path.
- Other routed VPN protocols only after their path is inspected.

Do not assume that XRay, Shadowsocks, SOCKS5, or TProxy traffic uses the same
forwarding path. Proxy traffic may be generated by the container itself and may
require an `OUTPUT` rule inside the container, a host `OUTPUT` rule, a mark, or
an application-specific policy.

### 5. Manage rules safely

Every project-owned rule should contain a unique comment, for example:

```text
amnezia-ru-egress-block:v0.2
```

Before adding rules:

1. Remove only rules with this exact project comment.
2. Reconcile the current discovered records.
3. Add the current rules at the correct position in `DOCKER-USER`.
4. Verify that all expected rules exist.
5. Verify that no unrelated source address is selected.

Never flush `DOCKER-USER`. Never remove rules without the project-owned comment.
Use `iptables-save` or an equivalent structured representation to make rule
matching and deletion reliable.

Use source and ingress selectors together whenever possible:

```bash
iptables -I DOCKER-USER 1 \
  -i <verified-host-bridge> \
  -s <verified-post-nat-source> \
  -m set --match-set amnezia_ru4 dst \
  -m comment --comment 'amnezia-ru-egress-block:v0.2' \
  -j DROP
```

### 6. Improve IP list handling

Keep the current IPdeny source only as a configurable default. The updater must:

- Download through HTTPS with timeouts.
- Validate HTTP success and content type/format.
- Validate every IPv4 and IPv6 CIDR.
- Reject unexpectedly small lists.
- Generate a temporary ipset restore file.
- Load a new set under a temporary name.
- Atomically swap the new set into the active rule.
- Preserve the previous active set if any step fails.
- Record source URL, download timestamp, checksum, and entry counts.

Use separate sets for IPv4 and IPv6. Do not claim IPv6 protection unless the
selected protocol actually has an IPv6 route and the corresponding rule is
installed and tested.

### 7. Handle Docker and Amnezia lifecycle events

Run reconciliation:

- After boot, after Docker is ready, and after the Amnezia containers are up.
- On a daily timer with the GeoIP list update.
- Periodically or through Docker event monitoring to detect container/network
  recreation.
- Manually after installing, removing, upgrading, or reconfiguring protocols.

The reconciliation service should wait for Docker and retry when a configured
container is temporarily absent. It must distinguish:

- Temporary container absence during restart.
- Permanent removal of a configured protocol.
- A new ambiguous container matching multiple selectors.

For a temporary failure, preserve the last verified set and rules where safe.
For a changed path, replace only the affected project-owned rules after the new
path has been verified.

### 8. Improve boot ordering

Use a systemd service that runs after Docker and before the normal operating
window where practical:

```ini
After=network-online.target docker.service
Wants=network-online.target docker.service
```

If the Amnezia deployment has a service or compose unit, add an ordering
dependency on that unit after confirming its name. Do not assume the unit name.

Document the remaining startup gap. A strict fail-closed design may require a
separate early firewall policy, static Docker addresses, or filtering inside
each VPN container.

### 9. Consider stable addressing

Evaluate assigning static IPs on a dedicated Docker network for protected VPN
containers. Use this only if it is supported by the Amnezia deployment and can
survive protocol updates.

Dynamic discovery remains required even with static addresses because:

- Networks can be recreated.
- Protocol installation may change the deployment.
- Addresses can be manually changed.
- Different Amnezia versions may use different layouts.

Do not edit Amnezia-managed generated files unless the update and reinstall
behavior has been verified.

### 10. Add validation and reporting

The updater should log:

- Detected firewall backend.
- Protected protocols.
- Container IDs and names.
- Selected network and bridge.
- Selected source addresses.
- IPv4/IPv6 set counts.
- Rule add/remove actions.
- Reasons for skipping or rejecting a candidate.

Provide a read-only diagnostic command, for example:

```bash
amnezia-ru-block status
```

It should show current discovery, active sets, managed rules, timer status, and
warnings without changing firewall state.

## v0.2.1 Installer And User Modes

Version v0.2.1 adds a public installer that can configure the service without
hard-coded runtime IP addresses. It must support both a guided one-click mode
and a manual per-protocol mode.

### Installer repository layout

Use a tagged repository release with this structure:

```text
install.sh
uninstall.sh
bin/amnezia-ru-reconcile
bin/amnezia-ru-status
bin/amnezia-ru-doctor
systemd/amnezia-ru-reconcile.service
systemd/amnezia-ru-reconcile.timer
config/defaults.conf
README.md
```

The installer must be versioned and should be run from a tag or release, not an
unreviewed moving branch. The recommended documented command is:

```bash
curl -fsSL https://raw.githubusercontent.com/<owner>/<repo>/v0.2.1/install.sh \
  -o /tmp/amnezia-ru-install.sh
less /tmp/amnezia-ru-install.sh
sudo bash /tmp/amnezia-ru-install.sh
```

The project may also provide a convenience one-liner, but the README must show
the reviewable download-first method and explain the risk of piping remote code
directly to root.

### Installer common safeguards

Both modes must:

1. Require root or working passwordless `sudo`.
2. Support Ubuntu versions declared by the project.
3. Check for Docker and the required `iptables`/`ipset` tools.
4. Detect the Docker firewall backend before changing anything.
5. Refuse unsupported native nftables, host-network, macvlan, ipvlan, or
   ambiguous layouts unless a tested backend is selected.
6. Create a timestamped configuration backup before migration.
7. Run discovery in dry-run mode first.
8. Display every proposed protocol, container, network, bridge, source address,
   and address family.
9. Require explicit confirmation before installing firewall rules.
10. Use only project-owned rule comments and ipsets.
11. Validate downloaded CIDR lists before touching active sets.
12. Install the service and timer only after initial validation succeeds.
13. Print status, test instructions, and rollback commands at the end.
14. Never flush existing firewall tables or remove unmanaged rules.

### Automatic one-click mode

The default mode is intended for a standard Amnezia self-hosted Docker setup.
It should be convenient, but it must not blindly protect every Docker container.

The flow is:

1. Run prerequisite and firewall-backend checks.
2. Discover running Docker containers and user-defined networks.
3. Detect likely Amnezia protocol containers using available evidence:
   - configured labels;
   - configured image or container metadata;
   - Amnezia protocol files or processes inside the container;
   - WireGuard/AmneziaWG interfaces and NAT rules;
   - the known Amnezia network layout.
4. Classify each candidate as `routed-vpn`, `proxy`, `unknown`, or `ambiguous`.
5. Select only unambiguous routed VPN candidates by default.
6. Exclude unknown and proxy-style containers by default.
7. Show a plan such as:

```text
Protocol: AmneziaWG
Container: <name>
Network: <network>
Host bridge: <bridge>
IPv4 source: <address>
IPv6 source: <address or none>
Action: protect
```

8. Require confirmation such as `YES, INSTALL` before applying the plan.
9. Write the discovered selectors to `/etc/amnezia-ru-block/config`.
10. Install and start the reconciliation service and timer.
11. Perform an initial reconciliation and display the resulting rules.

If no candidate is unambiguous, automatic mode must stop and recommend manual
mode. It must not fall back to filtering an entire Docker bridge.

Automatic mode should be re-runnable. A later run must show added, removed, or
changed protocol paths and require confirmation before changing the protected
set, unless the administrator has explicitly enabled non-interactive mode.

### Manual per-protocol mode

Manual mode is required for servers running Hiddify, several VPN protocols,
custom Docker layouts, or protocols whose traffic model cannot be safely
classified.

Provide an interactive command such as:

```bash
sudo bash install.sh --manual
```

The wizard should list discovered candidates and allow the administrator to:

- select AmneziaWG;
- select regular WireGuard;
- select OpenVPN;
- inspect but exclude XRay, Shadowsocks, SOCKS5, or TProxy;
- add a custom container only after path validation;
- explicitly enable or disable IPv4;
- explicitly enable or disable IPv6;
- review the final rule plan before applying it.

The manual configuration should be declarative and persistent, for example:

```ini
[protocol.amneziawg]
enabled=true
container=<confirmed-container-selector>
network=<confirmed-network-selector>
ipv4=true
ipv6=false

[protocol.wireguard]
enabled=false
container=<confirmed-container-selector>
network=<confirmed-network-selector>
ipv4=true
ipv6=false
```

Selectors should prefer a stable container ID, label, image identity, or an
administrator-confirmed name. A raw IP may be used only as a last-resort
override and must be marked as non-resilient in status output.

Manual mode must display the exact discovery commands used to establish each
selected path. For every selected protocol, confirm:

- the VPN tunnel interface;
- client subnet;
- container NAT rule;
- post-NAT source address;
- host bridge/interface;
- whether IPv6 is actually routed.

### Non-interactive and automation options

Support explicit flags for automation, but never make them the default:

```bash
sudo bash install.sh --automatic --yes
sudo bash install.sh --manual --config /path/to/config
sudo bash install.sh --dry-run
sudo bash install.sh --status
sudo bash install.sh --uninstall
```

`--yes` must refuse to proceed when discovery is ambiguous, the backend is
unsupported, or a selected source overlaps an excluded service. It must not
convert uncertainty into a broad firewall rule.

### Service and lifecycle behavior

Install one reconciliation service and timer shared by both modes. The service
must discover the current IP each time and reconcile only the protocols enabled
in the saved configuration. It should run:

- after Docker and the selected protocol containers are available;
- after boot;
- after a configurable periodic interval;
- after a GeoIP list refresh;
- manually through `amnezia-ru-block reconcile`.

Use a Docker event watcher only as an optional optimization. The timer remains
the recovery mechanism if events are missed or the watcher stops.

If a selected container is temporarily absent, preserve the previous valid
rules and report the condition. If a selected container is permanently removed,
report it and require administrator confirmation before deleting its protection.

### Installer rollback and uninstall

`uninstall.sh` and `install.sh --uninstall` must:

1. Stop and disable only the project's service and timer.
2. Remove only rules with the project's exact comment.
3. Remove only ipsets created by the project.
4. Preserve Docker, VPN, SSH, and unrelated firewall rules.
5. Preserve the configuration and logs unless the user explicitly requests
   their removal.
6. Print the final state and any rules that could not be removed.

The installer must support a failed-install rollback if initial validation or
rule application fails. A failed installation must not leave a partial,
untracked firewall policy.

### v0.2.1 user documentation

Update the bilingual README with:

- one-click automatic installation;
- manual per-protocol installation;
- reviewable download-first installation;
- dry-run and status commands;
- the distinction between routed VPN protocols and proxy-style protocols;
- the fact that no universal Amnezia container naming convention is assumed;
- examples of Hiddify exclusion;
- protocol addition/removal and container recreation behavior;
- rollback and uninstall instructions;
- explicit IPv6 limitations.

## Test Plan

### Static validation

- Shell syntax check.
- Python/helper syntax check.
- Configuration schema validation.
- CIDR validation.
- `iptables-restore --test` or equivalent rule validation.
- Verify balanced and documented systemd units.

### Firewall safety

- Existing Docker rules remain present.
- Existing SSH/access rules remain present.
- Unmanaged `DOCKER-USER` rules remain unchanged.
- No duplicate project-owned rules are created after repeated runs.
- A failed download leaves the previous active set intact.
- A missing container does not cause unrelated containers to be selected.

### Protocol tests

For each enabled protocol:

1. Connect a real client.
2. Confirm a known allowed destination works.
3. Confirm an IP in the Russia set is blocked.
4. Confirm the managed rule counter increases.
5. Confirm the client receives no unexpected route bypass.
6. Confirm other VPN/proxy services remain functional.

### Lifecycle tests

- Restart the container.
- Remove and recreate the container.
- Recreate the Docker network in a disposable test environment.
- Install an additional protocol.
- Remove a protocol.
- Reboot the server.
- Simulate list download failure.
- Simulate an ambiguous discovery result.
- Verify reconciliation repairs only project-owned rules.

### IPv6 tests

- Verify whether each protocol has an IPv6 client address and route.
- Confirm IPv6 destinations use the expected host path.
- Test an IPv6 destination in the Russia set.
- Confirm IPv6 remains unfiltered only when that is an explicit documented
  configuration choice.

## Rollback Plan

The v0.2 installer must provide a rollback command that:

1. Stops and disables the v0.2 timer/service.
2. Removes only rules with the v0.2 project comment.
3. Removes v0.2-created ipsets.
4. Leaves Docker, VPN, SSH, and unrelated firewall rules untouched.
5. Prints the resulting firewall and service state.

Keep a copy of the prior v0.1 configuration and record the exact rule names,
set names, and service names before migration.

## Documentation Updates

Update `README.md` in both languages to explain:

- v0.2 discovers protocol paths dynamically.
- Container names, IPs, Docker bridges, and ports are deployment-dependent.
- Each routed Amnezia protocol must be discovered and tested separately.
- Proxy-style protocols may require a different filtering path.
- IPv6 is covered only when explicitly configured and tested.
- Container recreation and Docker network recreation are supported only within
  the validated discovery scope.
- The guide must not be applied unchanged to native nftables, host networking,
  macvlan, ipvlan, or unknown layouts.

## Completion Criteria

v0.2 is complete when:

- No protected protocol relies on a manually hard-coded container IP.
- Recreating a protected container causes reconciliation to discover its new
  path and update only project-owned rules.
- Installing a configured additional VPN protocol adds its path after an
  explicit discovery and validation step.
- Hiddify and unrelated services remain excluded by default.
- IPv4 and IPv6 behavior is explicit and tested.
- Boot, timer, failure, and rollback behavior are documented and tested.
- The public README contains no server-specific addresses, names, credentials,
  timestamps, or other personal information.

## v0.2.2 Single Application Architecture

Version v0.2.2 packages the project as one command-line application with a
built-in installer, uninstaller, and service management, instead of separate
shell scripts. It also generalizes the project: the name no longer contains
`ru`, no IP list is tied to a specific country, and the application ships only
a tiny reserved test set with a pinned, extensible list-source design.

### Naming and scope changes

- Project and command name: replace `amnezia-ru-block` with
  `amnezia-egress-block` (working name; final name is a release decision).
- All owned resources use the new prefix:
  - rule comment: `amnezia-egress-block:v0.2.2`;
  - ipsets: `aeb_v4`, `aeb_v6`, `aeb_v4_new`, `aeb_v6_new`;
  - systemd units: `amnezia-egress-block.service`, `amnezia-egress-block.timer`;
  - paths: `/etc/amnezia-egress-block/`, `/var/lib/amnezia-egress-block/`,
    `/usr/local/lib/amnezia-egress-block/`.
- Remove all Russia-specific wording from code, config defaults, help text,
  and documentation. The application is a generic destination-IP filter for
  Amnezia/Docker VPN egress paths; what to filter is entirely user-defined.
- Do not ship, download, or reference country GeoIP zone files by default.
  Any country list is an ordinary user-supplied source with no special status.

### Language and packaging

Python 3 standard library only (Ubuntu ships python3; v0.1 already required
it for list validation):

- `argparse` for the CLI, `ipaddress` for CIDR validation, `json` for
  `docker inspect` output, `hashlib` for checksums, `urllib` for downloads.
- No third-party runtime dependencies; no packaging toolchain required for
  users.
- Repository layout:

```text
amnezia-egress-block/
├── install.sh                  # thin bootstrap only (download + invoke)
├── bin/
│   └── amnezia-egress-block    # entry point (python3 shebang)
├── amnezia_egress_block/
│   ├── __init__.py             # __version__
│   ├── cli.py                  # argparse dispatch, subcommands
│   ├── config.py               # config load/save/validate
│   ├── discovery.py            # Docker inspection and classification
│   ├── firewall.py             # ipset + iptables ownership/reconcile
│   ├── lists.py                # list sources: fetch, validate, pin, merge
│   ├── service.py              # systemd unit render/install/remove
│   └── state.py                # installed-state ledger
├── systemd/*.service|.timer    # templates
├── tests/                      # pytest, no root required
├── README.md
├── LICENSE
└── pyproject.toml              # version metadata only
```

### CLI command surface

One executable, subcommand dispatch:

```bash
amnezia-egress-block --version
amnezia-egress-block --help
amnezia-egress-block install [--auto | --manual] [--dry-run] [--yes]
amnezia-egress-block remove [--purge] [--yes]       # uninstall service+rules
amnezia-egress-block reconcile [--dry-run]          # discover + apply once
amnezia-egress-block status                          # read-only report
amnezia-egress-block doctor                          # diagnostics, exit codes
amnezia-egress-block update [--force]                # refresh list sources
amnezia-egress-block lists list|add|remove|test      # list-source management
amnezia-egress-block service enable|disable|status
amnezia-egress-block config show|path|validate
amnezia-egress-block rollback                        # restore pre-install state
```

Requirements:

- `--version` prints the application version and git/commit metadata.
- Every mutating command supports `--dry-run` and prints the exact
  `iptables`/`ipset`/file operations it would perform.
- All commands are idempotent: `install` twice and `remove` with nothing
  installed both exit cleanly.
- Exit codes: `0` success, `1` runtime failure, `2` unsupported topology,
  `3` ambiguous discovery, `4` validation error.
- `status`, `doctor`, and `lists list` are strictly read-only.

### Installer and uninstaller as commands

`install` performs, in order:

1. Preflight: root/sudo, Ubuntu version, Docker present, `iptables`/`ipset`
   availability, firewall-backend detection, unsupported-topology refusal.
2. Back up any existing config to a timestamped directory.
3. Discovery in dry-run; print the proposed protected-path plan.
4. Confirmation gate (`--yes` still refuses ambiguity or unsupported layout).
5. Install application files to `/usr/local/...`, config to `/etc/...`.
6. Build list sources (starting with the built-in test set) and validate.
7. Apply project-owned rules only after validation succeeds.
8. Write the state ledger (files, units, rules, sets created).
9. `service enable` on success; automatic rollback if any step fails.

`remove` uses the state ledger: stop/disable units, delete only rules with the
project comment, destroy only project ipsets, remove application files; keep
config/logs unless `--purge`. It never flushes chains and leaves the `ipset`
package installed.

### List sources: test set by default, user lists later

Replace the hardcoded country-list dependency with a generic source model.

Built-in default (testing only):

```text
name: test-set
type: static
entries:
  - 192.0.2.0/24      # RFC 5737 TEST-NET-1
  - 198.51.100.0/24   # RFC 5737 TEST-NET-2
  - 203.0.113.0/24    # RFC 5737 TEST-NET-3
  - 2001:db8::/32     # RFC 3849 documentation prefix
purpose: verify rule mechanics via counters; never a production filter
```

These prefixes are reserved for documentation, are not routable on the
public Internet, and cannot collide with real traffic. The default install
therefore proves the pipeline works (rule installed, counters increment on
test traffic) without blocking anything meaningful.

Source model (config-driven, ordered merge):

```ini
[source "test-set"]
type = static
enabled = true
pinned = true
family = both

[source "my-list"]
type = url            # url | file | static
enabled = true
url = https://example.com/list.txt
sha256 = <pin-digest>  # optional pin; update verifies against it
family = ipv4
min_entries = 100
```

Rules for the model:

- No source is bundled or fetched unless it appears in the config.
- Adding a source is `lists add` (writes config, runs fetch+validate+
  dry-run) — the user-defined-list extension point is available from day one
  but ships empty.
- `update` fetches every enabled source, validates format and every CIDR,
  enforces `min_entries`, verifies `sha256` when pinned, and merges all
  enabled sources into `aeb_v4`/`aeb_v6` atomically (`_new` set + swap).
- Pinning semantics: the config stores the pinned digest/version of each
  source; a mismatch fails closed and keeps the previous active set, with
  `update --force` as the explicit override.
- A source registry interface (`lists.py`) keeps fetching/parsing pluggable,
  so a future GeoIP/country provider is just another source type — never a
  code-level special case.

### Service management

`service enable` generates and installs (from templates):

```ini
# amnezia-egress-block.service
[Unit]
Description=Reconcile Amnezia egress destination filter
After=network-online.target docker.service
Wants=network-online.target docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/amnezia-egress-block reconcile --from-systemd
```

- Timer: `OnBootSec` after Docker readiness plus a daily
  `OnUnitActiveSec` for list refresh; optional `OnCalendar` cadence for
  container-change detection.
- The same `reconcile` code path serves manual, boot, and timer runs.
- `service disable` removes only the project's units and their symlinks.
- Journald is the log destination; no custom log files.

### State ledger

`/var/lib/amnezia-egress-block/state.json` records what the application
installed: file paths, unit names, rule comments, ipset names, source pins,
config backup location, install timestamp, version. `remove`, `rollback`,
and `doctor` read this instead of guessing, which makes uninstall exact and
enables failed-install rollback.

### Migration from v0.1

v0.1 was rolled back manually; no runtime migration code is required. The
documentation must state that legacy `amnezia-ru-block` artifacts (units,
sets, script) are no longer created and how to remove them if found on other
servers.

### v0.2.2 test additions

- Unit tests: CLI dispatch, config parsing, CIDR validation, source merge
  and pin verification, rule-string generation, state-ledger round-trip.
- Integration (root, disposable VM): `install --dry-run`, `install`,
  counter increase on test-set traffic, container recreation + `reconcile`,
  `update` with a pinned bad checksum fails closed, `remove` leaves Docker
  and unrelated rules untouched.
- Regression: grep the tree to assert no `ru`/Russia references remain in
  code, defaults, or help text.

### v0.2.2 completion criteria

- `amnezia-egress-block --version` works after install.
- `install` / `remove` / `service enable` / `service disable` are idempotent
  and leave no partial state.
- Default installation uses only the documentation test set; no country list
  is referenced anywhere in the codebase.
- A user-defined list can be added, pinned, updated, and removed through
  `lists add|remove|update` without editing code.
- Failed updates or ambiguous discovery never weaken or broaden the active
  policy.
