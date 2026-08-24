<p align="center">
  <img src="logo.svg" alt="gpu-node-01 system diagnostics" width="640">
</p>

<h1 align="center">gpu-node-01 — System Diagnostics Report</h1>

<p align="center">
  A point-in-time systems audit of a home GPU-serving Linux box: PCIe link state, GPU I/O and IRQ load, disk/network throughput, security posture, service topology, and live Ollama token-generation performance — captured as Graphviz diagrams and markdown reports.
</p>

<p align="center">
  <img alt="Diagrams" src="https://img.shields.io/badge/diagrams-18-informational">
  <img alt="Made with Graphviz" src="https://img.shields.io/badge/made%20with-graphviz-blue">
  <img alt="Shell" src="https://img.shields.io/badge/shell-bash-yellow">
  <img alt="Platform" src="https://img.shields.io/badge/platform-linux-lightgrey">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="Status" src="https://img.shields.io/badge/status-point--in--time%20snapshot-orange">
</p>

<p align="center">
  <img alt="GPU0" src="https://img.shields.io/badge/GPU0-Quadro%20P4000-76B900?logo=nvidia&logoColor=white">
  <img alt="GPU1" src="https://img.shields.io/badge/GPU1-GTX%201060%206GB-76B900?logo=nvidia&logoColor=white">
  <img alt="PCIe" src="https://img.shields.io/badge/PCIe-Gen1%2FGen2%2FGen3%20x16-76B900?logo=nvidia&logoColor=white">
  <img alt="CPU" src="https://img.shields.io/badge/CPU-Intel%20Xeon%20E5--1660-0071C5?logo=intel&logoColor=white">
  <img alt="Cores" src="https://img.shields.io/badge/cores-6c%2F12t-0071C5?logo=intel&logoColor=white">
  <img alt="Disk" src="https://img.shields.io/badge/disk-SMART%20passed-4B0082">
  <img alt="Storage" src="https://img.shields.io/badge/storage-2x%20SATA%20SSD-4B0082">
</p>

---

## Table of contents

- [About](#about)
- [What's inside](#whats-inside)
  - [PCIe / GPU I/O set](#pcie--gpu-io-set)
  - [System / security set](#system--security-set)
  - [Benchmark set (dark/neon)](#benchmark-set-darkneon)
  - [MoE CPU/GPU offload set (dark/neon)](#moe-cpugpu-offload-set-darkneon)
- [Reports](#reports)
- [Toolchain](#toolchain)
- [Redaction policy](#redaction-policy)
- [License](#license)

---

## About

This repo is a snapshot from an AI-assisted (Claude Code) audit session of a personal Linux GPU-serving host — two consumer/workstation NVIDIA GPUs (a Quadro P4000 and a GTX 1060) doing local LLM inference via Ollama, alongside the usual home-server stack (nginx, Docker, fail2ban, PCP monitoring). The session started from a routine `journalctl -n 100` check and expanded from there into a full systems and security pass, then a dedicated PCIe/GPU I/O deep dive, then five more diagrams covering the rest of the system.

**This is a redacted copy.** The original session data lives privately; every file here has had the real hostname, LAN IPs, a global IPv6 pair, an SSH key fingerprint, and a GPU hardware serial number replaced with placeholders before publishing. See [Redaction policy](#redaction-policy) below — if you see `192.0.2.x` or `2001:db8::x` addresses, those are intentional RFC 5737 / RFC 3849 documentation-range placeholders, not broken data.

Everything here is a **point-in-time snapshot**, not continuous monitoring — repeat commands run minutes apart in the same session sometimes show different numbers (e.g. a GPU swinging between PCIe Gen1 and Gen3 depending on instantaneous load). The reports call this out explicitly wherever it matters.

## What's inside

18 diagrams total, each as a Graphviz `.dot` source plus rendered `.png` and `.svg`. Click through to the full-size `.svg` for a crisp/zoomable version.

### PCIe / GPU I/O set

The original five, from the dedicated `PCI_GPU_IO_REPORT.md` deep dive.

| Diagram | What it shows |
|---|---|
| [![](diagrams/system-architecture.png)](diagrams/system-architecture.svg) **[system-architecture](diagrams/system-architecture.svg)** | Full topology: CPU, PCIe root complex, both GPUs, disk controller, NIC, Docker bridges, with IRQ→CPU-core affinities |
| [![](diagrams/data-rates.png)](diagrams/data-rates.svg) **[data-rates](diagrams/data-rates.svg)** | Disk and network I/O volumes/rates since boot |
| [![](diagrams/pcie-gpu-throughput.png)](diagrams/pcie-gpu-throughput.svg) **[pcie-gpu-throughput](diagrams/pcie-gpu-throughput.svg)** | The core deliverable: PCIe link generation/width, live Tx/Rx, replay counts, and IRQ load per GPU |
| [![](diagrams/ollama-tokens-generation.png)](diagrams/ollama-tokens-generation.svg) **[ollama-tokens-generation](diagrams/ollama-tokens-generation.svg)** | All 3 concurrent Ollama instances, their GPU mapping, and real measured prompt-eval / generation-eval token rates |
| [![](diagrams/future-directions-diagnostics.png)](diagrams/future-directions-diagnostics.svg) **[future-directions-diagnostics](diagrams/future-directions-diagnostics.svg)** | A 6-step roadmap for turning point-in-time snapshots into continuous telemetry |

### System / security set

Five more, added to cover resource, storage, service, security, and interrupt dimensions the PCIe report didn't touch.

| Diagram | What it shows |
|---|---|
| [![](diagrams/cpu-memory-overview.png)](diagrams/cpu-memory-overview.svg) **[cpu-memory-overview](diagrams/cpu-memory-overview.svg)** | CPU (6c/12t), load average, and memory/swap breakdown |
| [![](diagrams/storage-filesystem-layout.png)](diagrams/storage-filesystem-layout.svg) **[storage-filesystem-layout](diagrams/storage-filesystem-layout.svg)** | Partition/mount structure across both physical SSDs, cross-referenced against SMART health |
| [![](diagrams/service-dependency-map.png)](diagrams/service-dependency-map.svg) **[service-dependency-map](diagrams/service-dependency-map.svg)** | ~19 running services grouped by role: security, web/ingress, containers, AI serving, monitoring |
| [![](diagrams/security-posture-overview.png)](diagrams/security-posture-overview.svg) **[security-posture-overview](diagrams/security-posture-overview.svg)** | ufw, fail2ban, SSH hardening, and the automated Lynis audit score, in one picture |
| [![](diagrams/interrupt-landscape.png)](diagrams/interrupt-landscape.svg) **[interrupt-landscape](diagrams/interrupt-landscape.svg)** | All major interrupt sources side by side — disk and network dwarf either GPU by 7–14x |

### Benchmark set (dark/neon)

Four more, in their own [`benchmark-neon/`](benchmark-neon/) subfolder with a distinct dark-background, neon color scheme — visualizing a controlled head-to-head experiment that grew out of a question about the two GPUs: *"if the GTX 1060 were moved into the P4000's PCIe Gen3 slot, would it outperform it?"* Short answer: no — see the diagrams (and the `PCI_GPU_IO_REPORT.md` correction section) for why.

| Diagram | What it shows |
|---|---|
| [![](benchmark-neon/benchmark-methodology.png)](benchmark-neon/benchmark-methodology.svg) **[benchmark-methodology](benchmark-neon/benchmark-methodology.svg)** | The controlled test setup: identical model + prompt, GPUs pinned via `CUDA_VISIBLE_DEVICES`, 3 runs each, clean teardown |
| [![](benchmark-neon/benchmark-results-comparison.png)](benchmark-neon/benchmark-results-comparison.svg) **[benchmark-results-comparison](benchmark-neon/benchmark-results-comparison.svg)** | Real per-run decode throughput, both cards, rendered as neon bars — P4000 8.19 tok/s avg vs. GTX 1060 8.48 tok/s avg |
| [![](benchmark-neon/spec-vs-reality.png)](benchmark-neon/spec-vs-reality.svg) **[spec-vs-reality](benchmark-neon/spec-vs-reality.svg)** | Paper specs predicted the P4000 ~27% faster (more cores, more memory bandwidth) — measured reality was a statistical tie |
| [![](benchmark-neon/verdict-slot-swap.png)](benchmark-neon/verdict-slot-swap.svg) **[verdict-slot-swap](benchmark-neon/verdict-slot-swap.svg)** | The final verdict, combining this benchmark with the PCIe-throughput finding: swapping slots would change nothing |

### MoE CPU/GPU offload set (dark/neon)

Four more, in [`benchmark-neon-moe/`](benchmark-neon-moe/), answering a follow-up question: does a **Mixture-of-Experts** model with some experts kept on CPU and others on GPU change the PCIe picture? Two small MoE models were pulled specifically for this test (`granite3-moe:1b`, `granite3-moe:3b` — IBM's official Granite MoE architecture) plus a bonus stress pass on the already-local 20B `gpt-oss` MoE model, swept across `llama.cpp`'s `--n-cpu-moe`/`--cpu-moe` CPU-offload flags on both GPUs — 12 test cells total. Short answer: no, it doesn't — see [`MOE_CPU_GPU_OFFLOAD_REPORT.md`](reports/MOE_CPU_GPU_OFFLOAD_REPORT.md) for the full breakdown, including a real (different) bottleneck the test did surface.

| Diagram | What it shows |
|---|---|
| [![](benchmark-neon-moe/moe-methodology.png)](benchmark-neon-moe/moe-methodology.svg) **[moe-methodology](benchmark-neon-moe/moe-methodology.svg)** | The 12-cell test matrix: 2 Granite MoE models + gpt-oss:20b, swept across CPU-offload levels, on both GPUs |
| [![](benchmark-neon-moe/moe-pcie-traffic-vs-n.png)](benchmark-neon-moe/moe-pcie-traffic-vs-n.svg) **[moe-pcie-traffic-vs-n](benchmark-neon-moe/moe-pcie-traffic-vs-n.svg)** | The core result: PCIe Rx/Tx stays flat across every offload level, on both GPUs, at every model size — including a 20B model with every expert forced onto CPU |
| [![](benchmark-neon-moe/moe-spec-vs-reality.png)](benchmark-neon-moe/moe-spec-vs-reality.svg) **[moe-spec-vs-reality](benchmark-neon-moe/moe-spec-vs-reality.svg)** | Why: expert weights never move across PCIe, only small per-token activation vectors — the hypothesis didn't hold |
| [![](benchmark-neon-moe/moe-verdict.png)](benchmark-neon-moe/moe-verdict.svg) **[moe-verdict](benchmark-neon-moe/moe-verdict.svg)** | The final verdict, plus the real bottleneck the test surfaced instead: CPU compute caps large-MoE decode speed, not PCIe or GPU choice |

## Reports

The markdown reports these diagrams were built for, in chronological order:

1. **[audit_report.md](reports/audit_report.md)** — the original `journalctl`-triggered systems/security audit (firewall, SSH, sudo history, Lynis, failed units, patch status).
2. **[sensor_temp_report.md](reports/sensor_temp_report.md)** — CPU/GPU temperatures and SMART disk health.
3. **[disk_and_net_report.md](reports/disk_and_net_report.md)** — disk and network I/O since boot.
4. **[PCI_GPU_IO_REPORT.md](reports/PCI_GPU_IO_REPORT.md)** — the verbose PCIe/GPU deep dive: link state, IRQ load, real Ollama token-generation throughput, and a factual correction to an earlier "PCIe runs at full speed" claim (one GPU turned out to have a persistent Gen2 negotiation cap, not a power-state artifact).
5. **[MOE_CPU_GPU_OFFLOAD_REPORT.md](reports/MOE_CPU_GPU_OFFLOAD_REPORT.md)** — does Mixture-of-Experts CPU/GPU expert offload change the PCIe picture? A 12-cell controlled test (2 small MoE models pulled specifically for this, plus a 20B bonus case) says no — and surfaces a different real bottleneck (CPU compute) instead.

Raw command output backing every finding is in [`evidence/`](evidence/) — numbered `.txt` files from `journalctl`, `nvidia-smi`, `ss`, `ufw status`, `lynis`, and more. The MoE experiment's 85 raw per-cell files (llama-server logs, `nvidia-smi dmon` traces, IRQ snapshots, responses) are in [`evidence-moe/`](evidence-moe/).

## Toolchain

- `journalctl`, `nvidia-smi`, `ss`, `ufw`, `iostat`/`vmstat`, `ip -s link`, `/proc/interrupts`, `dmesg`, `curl` against the Ollama API, `lynis` — for data gathering
- [Graphviz](https://graphviz.org/) (`dot`) — all 10 diagrams, `.dot` source rendered to `.png`/`.svg`
- Bash — orchestration and the redaction pass described below

## Redaction policy

Applied uniformly across every file before publishing:

| Category | Treatment |
|---|---|
| Real hostname | Replaced with the alias `gpu-node-01` everywhere, including inside diagram titles/labels |
| Username | Replaced with `user`, including in file paths (`/home/user/...`) |
| LAN IPv4 addresses | Replaced with RFC 5737 `192.0.2.0/24` (TEST-NET-1) placeholders |
| Global IPv6 addresses | Replaced with RFC 3849 `2001:db8::/32` documentation-prefix placeholders |
| SSH key fingerprint | Redacted |
| GPU hardware serial number | Redacted |
| Internal nginx vhost name (tied to a real public hostname) | Genericized |
| **Kept as-is** | The firewall's WAN attacker-IP denylist (other people's IPs, not the host's own identity — useful threat-intel), the full Ollama model roster, hardware model names, fail2ban jail names, and port numbers |

Diagrams were redacted at the `.dot` **source** level and re-rendered — not pixel-edited — so the published `.png`/`.svg` files never contained the real values in the first place.

## License

[MIT](LICENSE)
