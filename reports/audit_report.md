# System Audit — gpu-node-01 (journalctl follow-up)

**Host:** gpu-node-01 (Ubuntu, kernel 6.17.0-14-generic)
**Session:** `session_1787587506`
**Date:** 2026-08-24 11:05 CDT
**Scope:** Started from `journalctl -n 100`, expanded to auth logs, sudo history, firewall, listening ports, Docker, patch status, and the host's own automated Lynis scan. Local inspection only — no external reachability probing.

Raw command output backing every finding below lives alongside this file: `01_journalctl_last100.txt` through `11_apt_upgradable.txt`.

This is a **follow-up** to the deeper audit in `session_1787022334_security-audit_cloudflare-tunnel/security_audit_report.md` (2026-08-17), which fixed several issues (Docker port exposure, nginx hardening, SSH `X11Forwarding`, secret hygiene). Nothing below contradicts that report; this pass re-verifies the current state and covers what's changed since.

---

## TL;DR

| # | Finding | Severity | Status |
|---|---|---|---|
| 1 | `postfix@-.service` failed on every boot (unconfigured MTA, no `/etc/postfix/main.cf`) | Low | ✅ **Fixed** — masked (`systemctl mask`), 2026-08-24 |
| 2 | One invalid-username SSH attempt (`jeb`) from the user's own LAN IP | Info | Not an attack — same source as legitimate logins |
| 3 | 10 explicit `DENY IN` firewall rules for specific WAN IPs | Info | Pre-existing hardening residue, consistent with prior audit |
| 4 | Lynis automated scan ran clean: 0 warnings, hardening index 69/100, 48 low-priority suggestions | Positive | Healthy — scan itself running via cron is good practice |
| 5 | Docker containers (Open WebUI, Neo4j) still bind loopback/LAN explicitly, not wildcard | Positive | Aug 17 fix holds |
| 6 | Ollama (`11434`) and CosmosGL (`8686`) processes bind `0.0.0.0` but are firewall-restricted to LAN via ufw | Low | Accepted trade-off (Ollama noted in prior audit); same pattern now applied consistently |
| 7 | 2 packages pending upgrade, `unattended-upgrades` enabled, no reboot required | Positive | Patch posture healthy |
| 8 | No signs of compromise, brute force, unauthorized sudo, or unexpected listeners | Positive | Clean |

**Bottom line: no active security incident.** The `journalctl -n 100` window was entirely routine (cron jobs, sysstat, UFW dropping benign IGMP multicast from the LAN gateway, one legitimate SSH login). The only action item worth doing is silencing the Postfix boot failure.

---

## 1. journalctl -n 100 — what was in the window

The 100-entry window (10:35–11:05) contained only:
- Routine cron activity: `sysstat-collect`, `pmlogger_check`, `debian-sa1`, the user's own `gpu_temp_check.sh` and `duck.sh` (DuckDNS updater) firing every 5 minutes as expected.
- Repeated `[UFW BLOCK]` lines for `PROTO=2` (IGMP) traffic from `192.0.2.1` (the LAN gateway) to the multicast address `224.0.0.1` — this is the router's normal IGMP membership query traffic; ufw blocking it is expected and harmless (not an attack, no impact on service).
- One SSH session: `user` from `192.0.2.20` (LAN), authenticated via ED25519 public key, no password auth involved. Fully legitimate.
- `fwupd-refresh.service` doing its scheduled firmware-metadata check.

Nothing in this window warranted concern on its own — the audit was expanded per your instruction to get real coverage.

## 2. SSH / auth

- `PubkeyAuthentication`-only login from `192.0.2.20` — consistent with every other session in `last -n 20` (see `07_last_logins.txt`), all from the same LAN host, going back to Nov 2025 (`wtmp` start).
- One failure in the last 7 days: `Invalid user jeb from 192.0.2.20` (Aug 17 21:23). Same source IP as all legitimate logins — reads as a local typo/test, not an external actor. No repeat, no escalation.
- ufw restricts port 22 to `192.0.2.0/24` — SSH is not internet-facing, matching the prior audit's corrected finding.

## 3. sudo usage

7 days of sudo activity (`03_sudo_usage.txt`) is entirely explainable:
- Your own `motd` script installs/permission fixes for `paper_proc` (Aug 23).
- Lynis's own scheduled run (Aug 24 00:16, via cron/systemd timer) reading `/etc/sudoers*` as part of its scan — expected, not anomalous.

No unexpected `USER=root` commands, no unfamiliar binaries, no privilege-escalation patterns.

## 4. Firewall (ufw)

Active, default-deny incoming, default-allow outgoing. Rule set (`05_ufw_status.txt`) matches the hardened state from the prior audit:
- SSH (`22/tcp`) and internal dashboards (`8080` Open WebUI, `8686` CosmosGL, `11434` Ollama) all scoped to `192.0.2.0/24` only.
- `80/tcp` and `443/tcp` open to the world (nginx, intentional — this is the public web path).
- `631` (CUPS) explicitly denied both directions — good, closes a common default-exposure gap.
- 10 explicit `DENY IN` rules for individual WAN IP addresses (`2.148.140.233`, `200.98.196.212`, etc.) — these are manually-added blocks, not fail2ban-managed. They're pre-existing (not something that appeared in this session) and align with the prior audit's note that historical attack residue exists but is dormant. Worth a periodic prune if you ever want to confirm they're still relevant, but they're not causing any problem by staying.
- Docker bridge networks (`172.17.0.0/16`, `172.18.0.0/16`) allowed in — required for container-to-host communication, standard for a Docker host with ufw.

## 5. Listening ports & processes

Cross-referenced every listener against its owning process (`06_listening_ports_with_procs.txt`) and Docker's own port mappings (`10_docker_ps.txt`):

| Port(s) | Process | Bind | Exposure |
|---|---|---|---|
| 22 | sshd | wildcard | ufw-restricted to LAN |
| 80, 443 | nginx | wildcard | Public (intentional) |
| 8080 | openwebui (Docker) | `127.0.0.1` + `192.0.2.10` explicitly | LAN-only, correctly scoped (Aug 17 fix) |
| 7474, 7687 | neo4j (Docker) | `127.0.0.1` only | Not exposed |
| 11434 | ollama | wildcard | ufw-restricted to LAN (known accepted trade-off) |
| 11435, 11436 | ollama | `127.0.0.1` | Not exposed |
| 8686 | python (CosmosGL/Lobster Graph) | wildcard | ufw-restricted to LAN |
| 44321–44323, 4330 | `pmcd`/`pmproxy`/`pmlogger` (Performance Co-Pilot) | wildcard | No explicit ufw allow → blocked by default-deny, not reachable from anywhere |
| 20241 | cloudflared | `127.0.0.1` | Not exposed (local metrics endpoint) |
| 42537 | llama-server | `127.0.0.1` | Not exposed |

No unexplained or unexpected listeners. Everything wildcard-bound is either intentionally public (nginx) or covered by an explicit LAN-only ufw rule, and the PCP monitoring ports, despite binding `0.0.0.0`, have no matching ufw allow rule at all — so they're fully blocked by the default-deny policy rather than actually reachable.

## 6. Lynis automated scan (ran 2026-08-24 00:16, via cron)

- **0 warnings.** Hardening index **69/100**.
- 48 suggestions, all low-priority polish, e.g.: SSH config tightening (`AllowTcpForwarding no`, `MaxSessions 2`, `ClientAliveCountMax 2`, `AllowAgentForwarding no`), password-aging policy in `/etc/login.defs`, a GRUB bootloader password, `/etc/issue` legal banner, `auditd`/process accounting, a file-integrity tool (AIDE/Tripwire-class), and `freshclam` config check (full list in `08_lynis_suggestions.txt`).
- None of these are urgent; they're the kind of incremental hardening worth batching into a future session if you want to push the hardening index up, not signs of a problem.
- The fact that Lynis is running on its own schedule and logging to `/var/log/lynis-report.dat` is itself a positive — you already have a recurring automated audit in place.

## 7. Failed systemd units — resolved

Only one was found: **`postfix@-.service`**, failing on every boot since at least Aug 17 (`04_failed_units.txt`, journalctl history). Cause: `/etc/postfix/main.cf` doesn't exist — Postfix is installed but was never configured. This was pure log noise, not a security exposure (nothing was listening on port 25, `ss` confirmed no SMTP listener).

**Fixed 2026-08-24:** ran `sudo systemctl mask postfix@-.service` — the unit is now symlinked to `/dev/null` and will no longer attempt to start on boot. If local mail delivery (e.g. cron failure emails) is ever wanted, unmask it (`systemctl unmask postfix@-.service`) and run `dpkg-reconfigure postfix` to set it up as a "Local only" / satellite system first.

## 8. Patch status

- 2 packages pending upgrade (`11_apt_upgradable.txt`), none in the kernel/openssh/nginx/docker critical-path set.
- `unattended-upgrades` is enabled.
- No pending reboot.

Patch posture is healthy; nothing urgent to apply by hand.

---

## What changed vs. the Aug 17 audit

Nothing regressed. The Open WebUI Docker binding fix, CUPS block, and LAN-only scoping all still hold under direct re-verification today. The only new item surfaced by widening scope is the cosmetic Postfix boot failure (§7), which predates this session and wasn't in scope of the original audit.

## Recommended next action (optional, low urgency)

The only action item (§7, Postfix) is done. Everything else is either already fine or a batch of nice-to-have hardening (§6) for whenever you want to spend a session on it.
