# Read-only audit of my own homelab, and what it found

**Date:** 2026-11-14 · **Scope:** hypervisor containers and the separate storage host · **Method:** read-only audit first, then fixes in batches I approved one at a time, with a backup before each batch

## Why

I'd been building fast for months: agents, automations, storage, sync. I had
never stopped to look at the whole thing the way an attacker on my own network
would. So I ran a read-only pass first and changed nothing until I'd seen
everything.

## Findings and fixes

| # | Finding | Risk | Fix |
| --- | --- | --- | --- |
| 1 | A code-sandbox API was listening **without authentication**, with the **Docker socket mounted**. | Anyone on the network could run code and, through the socket, control the host. That's effectively root. | Stopped and removed. It wasn't in use. |
| 2 | A Samba share over the agent memory store was **guest-writable**. | Anyone on the LAN could rewrite the agent's identity/memory files, which is prompt injection through the filesystem. | Share removed, Samba disabled, config backed up. |
| 3 | The vector DB, object storage and an internal API were reachable from every peer on the mesh network. | Lateral movement: one compromised device can reach every data service. | Host firewall: the vector DB is reachable only from the one agent host, and object storage plus the internal API only from localhost. Rules cover IPv4 **and** IPv6. |
| 4 | Three unused NFS exports. | Unneeded attack surface. | Removed. One export is left, scoped to the single hypervisor. |
| 5 | File sync had no ignore list and was syncing the live database and its WAL files. | Corrupted DB copies, plus state leaking to other devices. | Ignore list for DB, WAL, journal, backup and trace files. |
| 6 | The sync tool's admin GUI was listening on all interfaces. | Admin panel exposed on the network. | Bound to localhost. Reached through an SSH tunnel when needed. |
| 7 | Containers had fallen behind on patches, and NFS client packages were installed where they weren't needed. | Known-vulnerable libraries. | Caught up, removed unused packages, turned on unattended **security-only** upgrades (no auto-reboot), then rebooted on my own schedule. |
| 8 | journald on the storage host had grown to 1.8 GB. | Disk pressure, and logs nobody can search. | Capped at 500 MB / 3 months. Now 104 MB. |

## The interesting technical bit: the firewall was being bypassed

My first instinct was to put the rules in Docker's `DOCKER-USER` chain, which is
the documented place to filter container traffic. That alone doesn't work on
a host that also runs **Tailscale**. Tailscale inserts its own chains
(`ts-input`, `ts-forward`) that **ACCEPT everything arriving on the
tailscale0 interface**, and they're evaluated *before* Docker's chain. Any
peer on the mesh would have walked straight past the rules.

The fix:
- Put my own chains at **position 1** of `INPUT` and `FORWARD`, above
  Tailscale's hooks, as well as in `DOCKER-USER`.
- **Manage only my own chains.** No `iptables-persistent`, which would freeze a
  stale copy of Docker's and Tailscale's rules and restore it at boot.
- **Re-apply automatically** whenever Docker or Tailscale restarts (systemd
  `PartOf=`), at boot, and every 10 minutes as a backstop. Both services
  rewrite their own rules on restart, so a one-time apply silently decays.
- A one-command `off` for rollback, and a check command that confirms my
  chains sit above Tailscale's.

**Lesson:** a firewall rule you haven't tested from the network it's meant to
block is a guess. Look at the *evaluated order* of chains (`iptables -S`), not
just the rule you added.

## Accepted risk (documented, not fixed)

- The one remaining NFS export uses `no_root_squash`. It's scoped to a single
  client, the hypervisor, which needs root ownership on the files. I accepted
  this deliberately and wrote it down. The condition for revisiting it is a
  second client ever being added to the export.

## Still open

- The password vault shares a container with the reverse proxy. It should get
  its own container so that a compromised proxy doesn't put the vault in reach.
- Confirm the container-management UI isn't exposed through the reverse proxy.
- The edge container still has mounts to storage paths it doesn't need.
- The agent service runs as root, and its secrets file is readable by more
  than root. See [the access model status](../homelab-access-model.md#where-the-lab-actually-stands).

## Enterprise equivalent

| Lab | Enterprise |
| --- | --- |
| Read-only pass before any change | Discovery / assessment phase |
| Approved batches with backups first | Change management with rollback plans |
| Per-service source allow-lists | Network segmentation / micro-segmentation |
| Accepted risk with a revisit trigger | Risk register / exception process |
| Security-only auto-patching, manual reboots | Patch policy with maintenance windows |
