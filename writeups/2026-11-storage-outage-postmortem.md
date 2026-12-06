# Postmortem: 31-hour agent outage from one storage host

**Date:** 2026-11-16 to 2026-11-17 · **Duration:** ~31.5 h · **Severity:** full outage of the lab's agent/task system · **Detection:** manual (nobody was alerted)

## Summary

The storage host hard-hung around 13:55 CT on a Monday. It didn't shut down
cleanly, and there was no kernel panic and no error in the logs. Logging simply
stopped. The agent service's task database lived on that host's NFS share, so
every database call started failing. The chat bot returned errors on every
message, scheduled jobs stopped, and the health check crashed before it could
send an alert. I noticed the next evening and brought the host back.

## Impact

- Every inbound chat message failed. The first thing the webhook does is a
  duplicate check against the database.
- The daily task picker and reminders never ran.
- The health watcher hit the same failing database and died before alerting.
- No data was lost. After recovery, SQLite `integrity_check` returned `ok`.

## Timeline (CT)

| When | What |
| --- | --- |
| Mon 13:55 | Storage host stops logging mid-stream. No shutdown, no panic. |
| Mon 13:55 → | The NFS mount is `soft`, so reads and writes return `EIO` instead of hanging. Every DB call fails. |
| Tue 21:22 | Host brought back by hand. ext4 recovers its journals on boot, which fits a hard hang or power loss. |
| Tue 21:25 | The mount recovered by itself without a remount. Integrity check ok, backup taken, no service restart needed. |
| +7 days | Fix deployed: the database moved to the agent host's local disk, the storage host became a mirror, and a mirror-age alert was added. |

## Root cause

**Design, not hardware.** I put a SQLite database on a network share and made
everything depend on it. The share was a single point of failure for a system
that didn't need to depend on it. The trigger, the hang itself, is still
unexplained.

Contributing factors:
- SQLite on NFS is a known bad pattern. File locking over the network is
  unreliable, and the network becomes a hard dependency.
- The health check depended on the thing it was checking.
- I had no out-of-band alert path, nothing outside the lab watching the lab.

## What I changed

1. **The hot database lives on local disk** on the agent host. The storage host
   is now a mirror, not the primary.
2. **Consistent mirror every 15 minutes:** SQLite's online backup API (safe
   while the service is writing), then `quick_check`, then an atomic rename.
   The mirror is never half-written. 14 daily copies are kept.
3. **Mirror-health alert:** every 5 minutes. Red if the share is unreachable,
   yellow if the mirror is older than 45 minutes (that means the timer broke).
   It alerts after 2 consecutive failures to cut noise.
4. **Sync tool excludes the live DB and its WAL/journal files**, so a file
   sync can never copy a database mid-write.
5. **Written runbooks** for restoring from the mirror and for rolling back.
   I took a full container snapshot and a DB backup before the cutover.

## What's still open

- **No external dead-man switch yet.** If the whole lab goes dark, nothing
  outside it notices. Next step: a heartbeat that an outside monitor expects,
  so the monitor alerts when the heartbeat stops.
- A few small state files (pending button/reply state) are still on the share.

## Lessons

- **Check the boot list before you name a start time.** My first read of the
  logs blamed a planned 1-minute reboot two days earlier, because I stopped at
  the first `EIO` line. `journalctl --list-boots` plus an hourly histogram of
  errors gave the real start time.
- **A monitor that shares a dependency with the thing it monitors isn't a
  monitor.**
- **Ask "what if this host is gone for a day?" for every shared dependency
  before it becomes load-bearing.**

## Enterprise equivalent

This is the same failure as an app whose database sits on a file server with
no HA, monitored by a check that runs on the same file server. The fix is the
same too: put state where the service lives, replicate it, alert from outside
the blast radius, and keep the restore runbook written down.
