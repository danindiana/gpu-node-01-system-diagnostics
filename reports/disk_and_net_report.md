# Disk & Network I/O Since Boot — gpu-node-01

**Date:** 2026-08-24 11:15 CDT
**Uptime:** 22h 55m (booted 2026-08-23 12:16:39 CDT)

## Disk I/O (cumulative since boot, `vmstat -d` / `iostat -x`)

| Device | Mount | Read total | Write total | Read busy time | Write busy time | Avg %util |
|---|---|---|---|---|---|---|
| `sda` | `/mnt/extra250` | ~20.0 MB | ~12 KB | 0.37s | 0.005s | 0.00% |
| `sdb` | `/` (root) | ~18.7 GB | ~14.3 GB | 141s (2.3 min) | 1261s (21 min) | 1.23% |

- `sda` (the secondary/extra drive) is essentially idle — a handful of reads, negligible writes. Nothing is actively using it right now.
- `sdb` (the root/system drive) did ~33 GB of total traffic over 22.9 hours, busy only ~1.2% of the time on average. `iostat` shows an average write rate of ~181 KB/s and ~16 writes/sec, ~238 KB/s / ~2.5 reads/sec — light, steady background load consistent with journald, sysstat/pmlogger collection, Docker containers (Neo4j, Open WebUI), and Ollama activity. Nothing resembling a runaway write loop or disk saturation (`%util` would be pinned near 100% if there were).

## Network I/O (cumulative since boot, `ip -s link`)

| Interface | Role | RX | TX | Errors/Drops |
|---|---|---|---|---|
| `eno1` | Physical LAN (192.0.2.10) | 3.66 GB | 1.18 GB | 0 / 0 — clean |
| `lo` | Loopback | 2.18 GB | 2.18 GB | 0 / 0 |
| `br-b736e6cb30b7` + `veth7ce5e4c` | Docker custom network (172.19.0.0/16) | ~180–195 MB | ~780 MB | 0 errors, 2 dropped (negligible) |
| `br-ef5db86d1ce5` + `vethedfb737` | Docker custom network (172.18.0.0/16) | ~24 MB | ~2.35 MB | 0 / 0 |
| `docker0` | Default bridge (unused — no containers attached) | 0 | 0 | 0 / 2 dropped (negligible, stale) |

- `eno1` averages roughly **44 KB/s down / 14 KB/s up** over the uptime window — light, steady, nothing resembling a bulk transfer, exfiltration pattern, or DDoS traffic. Zero errors or drops on the physical link.
- The largest single number (`br-b736e6cb30b7` TX ≈ 780 MB) is **container-to-host bridge traffic**, not internet egress — it doesn't show up in `eno1`'s totals, confirming it stays internal (host↔container communication, e.g. Neo4j bolt/HTTP, Ollama, or the CosmosGL dashboard polling a container repeatedly). This is normal for a Docker host running multiple services.
- `docker0` (Docker's default bridge) carries zero traffic — expected, since containers here use the custom networks (`br-ef5db86d1ce5`, `br-b736e6cb30b7`) instead.
- The handful of "2 dropped" counts on `docker0`/`br-b736e6cb30b7` TX are negligible (2 packets against millions sent) and not indicative of a problem.

## Bottom line

No disk or network anomalies. Both drives are lightly loaded with no signs of saturation; the network interface is clean (zero errors/drops) with modest, steady throughput consistent with normal home-server activity (Ollama, Open WebUI, Neo4j, monitoring).
