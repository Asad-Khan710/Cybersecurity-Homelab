# Time Synchronization

**Date:** December 11, 2026  
**Status:** Verified; no changes required.

## Objective

Validate host time before enrolling time-based multi-factor authentication and deploying workloads that depend on reliable event timestamps. Network Time Protocol (NTP) helps maintain consistent timestamps for security logs, backups and incident investigations.

## Commands executed

```bash
timedatectl
chronyc tracking
chronyc sources -v
```

| Command | Name / arguments | Purpose |
| --- | --- | --- |
| timedatectl | systemd time and date control utility; default status invocation | Report system clock, time zone, hardware clock and synchronization |
| chronyc tracking | Chrony command-line client; tracking reports clock tracking statistics | Verify synchronization, reference stratum, clock offset and leap status |
| chronyc sources -v | Chrony client; sources lists time sources; -v adds detailed explanatory headings | Inspect source selection, reachability and recent samples |

**Impact:** All three invocations are read-only. No clock or NTP settings were changed.

## Results

| Metric | Observed |
| --- | --- |
| Local time zone | Matches installation choice (location withheld) |
| System clock synchronized | yes |
| NTP service | active |
| RTC in local TZ | no (RTC uses UTC) |
| Stratum | 2 |
| System time | 0.000076190 seconds fast of NTP time |
| Last offset | +0.000123775 seconds |
| RMS offset | 0.000099845 seconds |
| Leap status | Normal |
| Sources | Four, one selected and three combined |
| Reach | 377 (octal) for all four sources |
| Poll | 6 (2^6 seconds, nominal 64 seconds) |

The system time offset corresponds to 76.19 microseconds, and RMS offset to 99.845 microseconds. These are point-in-time estimates, not guarantees of sustained clock accuracy. In the sources report, ^ identifies an NTP server, * the selected source and + a source combined with the selected one. Reach 377 indicates successful responses in the last eight polling attempts.

## Decision

Retain Chrony and the existing sources because synchronization is working. Switching NTP clients, setting the clock manually or changing time sources would add unnecessary configuration risk. The hardware clock remains in UTC. Accurate time supports TOTP and future log correlation; the authenticator device must also have accurate time.

## Evidence

![Time synchronization](screenshots/36-time-synchronization.webp)

*Combined time synchronization checks with local time, time zone, reference ID and source names redacted.*

## References

- Local manual pages: `man timedatectl`, `man chronyc`.
