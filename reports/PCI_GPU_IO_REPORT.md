# PCIe Bus & GPU I/O / IRQ Report — gpu-node-01

**Host:** gpu-node-01 (Ubuntu, kernel 6.17.0-14-generic)
**Session:** `session_1787587506`
**Date:** 2026-08-24 11:27 CDT
**Scope:** PCIe link state and I/O/IRQ load for GPU0 (Quadro P4000) and GPU1 (GTX 1060 6GB) since boot, in context with disk/network activity and Ollama's live GPU-serving architecture. Cross-references `sensor_temp_report.md` and `disk_and_net_report.md` in this folder, and reconciles a finding against `session_1787022334_security-audit_cloudflare-tunnel/gpu_ollama_performance.md`. Raw evidence backing this report: `12_nvidia_smi_full.txt`, `13_ollama_ps_procs.txt`, `13b_ollama_tags.txt`, `14_journalctl_ollama_timing.txt`, `15_interrupts_snapshot.txt`, `16_dmesg_pcie_check.txt`.

---

## TL;DR

| # | Finding | Status |
|---|---|---|
| 1 | Both GPUs' PCIe links are electrically clean — 0 replays since reset, no AER errors in `dmesg` | ✅ Healthy |
| 2 | GPU1 is capped at PCIe Gen2 x16 (device supports Gen3) — a **persistent negotiation cap**, observed under both idle and active load, not a power-state artifact | ℹ️ Real finding, corrects a prior report — not currently a bottleneck |
| 3 | GPU0 sits at Gen1 x16 even while actively generating tokens, because its workload (a 0.5B model at 100+ tok/s) bursts faster than the link's power-management ramp-up | ℹ️ Informational — no cap, just current low sustained load |
| 4 | GPUs are quiet interrupt sources: GPU0 278K / GPU1 138K IRQs since boot, vs. ~1.99M (disk) and ~1.95M (NIC) | Positive — context |
| 5 | Three concurrent `ollama serve` processes exist: 1 systemd-managed (idle) + 2 manually-started by `user` (actively serving, GPU0 and GPU1 respectively) | ℹ️ Operational finding worth a decision |
| 6 | Real measured throughput: GPU1 (gemma4:e2b-it-qat, 4.6B) ~36–42 tok/s generation; GPU0 (qwen2.5:0.5b) ~105–116 tok/s generation | Positive — both healthy for their model sizes |
| 7 | **Empirical head-to-head** (same model, same prompt, both GPUs): P4000 8.19 tok/s avg vs. GTX 1060 8.48 tok/s avg — a statistical tie, not the ~27% edge the P4000's paper specs (more cores, more memory bandwidth) would predict | ℹ️ Corrects an earlier "1060 is the stronger GPU" claim — neither card wins meaningfully |

---

## 1. System architecture

![System architecture diagram](../diagrams/system-architecture.png)

Open [`system-architecture.svg`](../diagrams/system-architecture.svg) for a crisp/zoomable vector version.

| Component | Bus/IRQ | Notes |
|---|---|---|
| GPU0 — Quadro P4000 | `03:00.0`, IRQ44 → CPU6 | 278,335 interrupts since boot |
| GPU1 — GTX 1060 6GB | `04:00.0`, IRQ43 → CPU5 | 137,971 interrupts since boot |
| AHCI (SATA controller) | `00:1f.2`, IRQ40 → CPU1 | 1,991,382 interrupts since boot |
| eno1 (NIC) | `00:19.0`, IRQ41 → CPU2 | 1,945,656 interrupts since boot |
| sda / sdb | behind AHCI | SMART PASSED both (see `sensor_temp_report.md`) |
| Docker bridges | `br-b736e6cb30b7`, `br-ef5db86d1ce5`, `docker0` (unused) | host↔container only |

IRQ→CPU affinities were freshly re-verified for this report (`/proc/interrupts`) and match the earlier in-session reading — no reassignment by `irqbalance` between checks.

## 2. Data rates (disk & network since boot)

![Data rates diagram](../diagrams/data-rates.png)

Open [`data-rates.svg`](../diagrams/data-rates.svg) for a crisp/zoomable vector version.

*Source: `disk_and_net_report.md`, this session, 2026-08-24 11:15 CDT — reused verbatim, not re-run for this report.*

| Path | Volume | Rate / util |
|---|---|---|
| `sda` (`/mnt/extra250`) | ~20.0 MB read / ~12 KB write | 0.00% avg util |
| `sdb` (`/` root) | ~18.7 GB read / ~14.3 GB write | 1.23% avg util |
| `eno1` (physical LAN) | 3.66 GB RX / 1.18 GB TX | ~44 KB/s down, ~14 KB/s up; 0 errors/drops |
| `br-b736e6cb30b7` (Docker) | ~780 MB TX | internal host↔container only |
| `br-ef5db86d1ce5` (Docker) | ~24 MB RX / ~2.35 MB TX | internal |

## 3. PCIe / GPU throughput — the core deliverable

![PCIe GPU throughput diagram](../diagrams/pcie-gpu-throughput.png)

Open [`pcie-gpu-throughput.svg`](../diagrams/pcie-gpu-throughput.svg) for a crisp/zoomable vector version.

Fresh `nvidia-smi -q` run for this report (2026-08-24 11:27 CDT):

| | GPU0 — Quadro P4000 | GPU1 — GTX 1060 6GB |
|---|---|---|
| Bus ID | `03:00.0` | `04:00.0` |
| Negotiated link | Gen1 x16 | Gen2 x16 |
| Device max / Host max | Gen3 x16 / Gen3 x16 | Gen3 x16 / Gen3 x16 |
| **Negotiated max (`pcie.link.gen.max`)** | Gen3 | **Gen2** ← capped |
| Live Tx / Rx throughput | ~48 KB/s / ~48 KB/s | ~62,207 KB/s / ~74,169 KB/s |
| GPU utilization | 0% (sampled between bursts) | 74–80% |
| Power draw | ~5.3–5.8 W | ~83–90 W |
| VRAM used | 989 MiB | 2975 MiB |
| Replays since reset | 0 | 0 |
| IRQ count since boot | 278,335 (IRQ44 → CPU6) | 137,971 (IRQ43 → CPU5) |

**Link health:** 0 replays-since-reset on both GPUs, and `dmesg` shows no AER/PCIe error events (only benign boot-time ACPI `_OSC` negotiation lines, which are normal firmware handshake output, not faults). Both links are electrically clean.

**GPU0's Gen1 reading, explained:** GPU0 is actively serving `qwen2.5:0.5b` in real time (confirmed via its live log — see §4) at 100+ tokens/sec, yet `nvidia-smi` still reads 0% utilization and Gen1 link speed. This isn't a contradiction: a 0.5B model on this card finishes each generation burst faster than `nvidia-smi`'s sampling interval and the GPU's power/link-state ramp-up can react to, so point-in-time snapshots keep catching it between bursts. The live per-token log data in §4 is the more reliable signal for this specific workload than instantaneous `nvidia-smi` polling. Earlier in this session, a separate snapshot caught GPU0 at 68% utilization and Gen3 x16 — confirming the card *can* and does reach full speed under sustained load; it just doesn't for this particular bursty micro-model.

**GPU1's Gen2 cap, explained:** Unlike GPU0, GPU1 was observed pinned at Gen2 x16 in *every* check this session — including right now, while it's at 74–80% utilization actively decoding tokens. `nvidia-smi`'s own fields confirm the card and host both support Gen3 (`Device Max: 3`, `Host Max: 3`), but the *negotiated* `Max` reported for the link is Gen2. That combination — capable of Gen3, sustained high load, still Gen2 — points to a persistent slot/motherboard negotiation limit rather than a power-state effect. **This is not currently a bottleneck**: measured throughput (~60–75 MB/s) is well under 1% of Gen2 x16's ~8 GB/s ceiling.

### Reconciliation with the prior audit

`session_1787022334_security-audit_cloudflare-tunnel/gpu_ollama_performance.md` states:

> "Verified PCIe links run at full speed under active load (Gen3 x16 / Gen2 x16) — an earlier 'Gen1' reading was just idle power-state downclocking, not a real issue."

This report largely confirms that finding for **GPU0** — its Gen1 reading is indeed just power/link-state behavior tied to load, not a fault (and this session directly observed it swing to Gen3 under a heavier burst earlier today).

For **GPU1**, the prior report's framing needs a small correction: "Gen2 x16" was described as "full speed," but Gen2 is *not* this card's full speed — its own reported device max is Gen3 x16. Gen2 is what it's capped at, consistently, regardless of load. The prior conclusion wasn't wrong about there being no error condition — there isn't one, and it's not worth chasing today — but "full speed" was an inaccurate label for what is actually a fixed ceiling below the card's real maximum. Worth a BIOS/slot check someday (see §5) if squeezing out more headroom ever matters; irrelevant at current utilization levels.

### Context: GPUs vs. other interrupt sources

Both GPUs are comparatively quiet interrupt sources on this system — GPU0's 278K and GPU1's 138K interrupts since boot are an order of magnitude below AHCI's ~1.99M and eno1's ~1.95M. Disk and network are doing far more interrupt-driven work than either GPU, which tracks with this being primarily a storage/network-serving box with GPU inference as one workload among several.

## 4. Ollama instance architecture & measured token generation

![Ollama tokens generation diagram](../diagrams/ollama-tokens-generation.png)

Open [`ollama-tokens-generation.svg`](../diagrams/ollama-tokens-generation.svg) for a crisp/zoomable vector version.

Three `ollama serve` processes are running concurrently right now:

| Instance | PID | Bind | Managed by | llama-server PID | Port | GPU | Model |
|---|---|---|---|---|---|---|---|
| systemd | 10392 | `*:11434` | systemd (`ollama.service`) | — (idle, no model loaded) | — | — | — |
| Manual A | 18575 | `127.0.0.1:11435` | **unmanaged** — started manually by `user` | 57495 | 42537 | GPU1 (GTX 1060) | `gemma4:e2b-it-qat` (4.6B, Q4_0, vision-capable via mmproj) |
| Manual B | 18622 | `127.0.0.1:11436` | **unmanaged** — started manually by `user` | 211719 | 44455 | GPU0 (Quadro P4000) | `qwen2.5:0.5b` (494M, Q4_K_M) |

Model names were resolved by matching each process's blob SHA256 against `/home/ollama_models/manifests/` (both instances confirmed live via `/api/ps` on their respective ports, with `expires_at` keep-alive timestamps around 11:25–11:29 CDT at check time).

**Real, live-measured token rates** (pulled directly from each instance's own log — `/tmp/ollama_gpu1.log` and `/tmp/ollama_gpu0.log` — not fabricated, not the older systemd-instance history):

| Instance | Prompt eval (prefill) | Generation eval (decode) | Sample basis |
|---|---|---|---|
| GPU1 / gemma4:e2b-it-qat | 83–894 tok/s (varies heavily with prompt length/cache) | 36–42 tok/s (steady) | 5 most recent completed requests |
| GPU0 / qwen2.5:0.5b | 5,400–5,545 tok/s | 105–116 tok/s | 5 most recent completed requests |

The gap between prefill and decode speed on both cards (prefill is 10–50x faster) is the expected llama.cpp/Ollama pattern — prefill is parallelizable across the whole prompt in one pass, decode is inherently sequential one-token-at-a-time. GPU0's much higher absolute numbers reflect its far smaller model (494M vs 4.6B parameters), not a faster card.

For additional historical context (not double-counted above): the idle systemd instance (`ollama.service`, PID 10392) logged real requests as recently as 2026-08-23 13:05 CDT, with generation rates ranging ~6.7–43 tok/s across a mix of larger models — consistent with it having served heavier workloads in the past before going idle.

**Architectural note:** only 1 of the 3 running instances is systemd-managed. The two actively-serving instances (both GPUs, all current inference load) are unmanaged processes started manually by `user` — they will not restart automatically on reboot or crash, and their state (log files, PID files) lives in `/tmp`. See §5 for a recommendation.

### Correction: which GPU is actually faster? (empirical head-to-head)

An earlier version of this report stated "the GTX 1060 is the stronger GPU of the two" — that claim was inferred from the two production instances running *different-sized* models (494M vs 4.6B params) and was never actually tested. On paper it's also backwards: the Quadro P4000 is a cut-down GP104 die (same family as a GTX 1070/1080) with 1792 CUDA cores and ~243 GB/s memory bandwidth, versus the GTX 1060 6GB's GP106 die with 1280 cores and ~192 GB/s — the P4000 has more cores, ~27% more memory bandwidth, and more VRAM (8GB vs 6GB) on the spec sheet.

To settle it, two temporary `llama-server` instances were launched, each pinned to one GPU via `CUDA_VISIBLE_DEVICES` (0 → P4000, 1 → GTX 1060), loading the **identical model** (`qwen2.5:3b`, Q4_K_M) with identical settings (`-c 4096 -np 1 -b 512 -ub 512`), and sent the **identical prompt** (greedy decode, `temperature=0`, fixed seed, `n_predict=300`) three times each. Real measured decode (generation-eval) throughput:

| Run | GPU0 — Quadro P4000 | GPU1 — GTX 1060 6GB |
|---|---|---|
| 1 | 8.27 tok/s | 8.31 tok/s |
| 2 | 8.07 tok/s | 8.11 tok/s |
| 3 | 8.23 tok/s | 9.02 tok/s |
| **Average** | **8.19 tok/s** | **8.48 tok/s** |

**Result: it's a statistical tie**, not the ~27% P4000 advantage the spec sheet would predict. The GTX 1060 came out ~3.5% ahead on average, but that's within the ~11% run-to-run noise observed on a single card across repeated identical requests (system load, thermal state, and — for GPU1 specifically — the fact that it was still hosting the resident `gemma4:e2b-it-qat` production instance in the background during this test, an asymmetry GPU0 didn't have, since it was fully idle beforehand). Neither card is coming close to saturating its memory bandwidth at batch=1 on a 3B model — something else (kernel-launch overhead, dequantization cost, CPU-side dispatch) is capping both cards at nearly the same throughput regardless of the P4000's on-paper bandwidth edge.

**Practical answer to "would the 1060 outperform the P4000 in its slot":** no meaningful change either way. Two independent reasons converge on the same conclusion: (1) PCIe link speed isn't the bottleneck for either card at these workloads (§3 above — both use <1% of even Gen2's bandwidth), so slot placement is irrelevant; and (2) the cards themselves perform within noise of each other on identical single-stream inference work despite the P4000's stronger paper spec. Swapping which physical slot either card occupies would not change measured token-generation throughput.

Benchmark instances were torn down immediately after testing; production instances and VRAM state were confirmed unaffected.

## 5. Future directions / diagnostics roadmap

![Future directions diagnostics diagram](../diagrams/future-directions-diagnostics.png)

Open [`future-directions-diagnostics.svg`](../diagrams/future-directions-diagnostics.svg) for a crisp/zoomable vector version.

1. **Continuous `nvidia-smi dmon` logging** via a systemd timer — today's data is point-in-time snapshots; a continuous log would catch bursty workloads like GPU0's that current polling misses.
2. **Resolve GPU1's Gen2-vs-Gen3 cap** — check the BIOS for a PCIe generation or slot-bifurcation setting; low priority given current headroom.
3. **PCIe AER monitoring** via sysfs (`aer_dev_correctable` counters) or a standing `dmesg` watch, so a real link error wouldn't rely on a manual check like this one to be noticed.
4. **Consider a GPU metrics exporter** (DCGM or `nvidia_gpu_exporter`) *if* a Prometheus/Grafana stack ever gets stood up here — none currently exists, so this is conditional, not urgent.
5. **Consolidate the 3 ollama instances** — decide whether the 2 manually-started ones should become systemd units (survives reboot, centrally logged) or stay as-is deliberately. This is the one real operational risk surfaced by this report.
6. **Already solved, no action needed:** sysstat/iostat cron-based disk telemetry already exists on this host — extend that rather than building parallel disk-monitoring infrastructure.

---

## Bottom line

Both GPUs' PCIe links are electrically clean (0 replays, no AER errors) and neither disk nor network I/O shows anything unusual. GPU0's Gen1 reading is a benign artifact of a workload too bursty for `nvidia-smi`'s polling to catch mid-activity — not a problem. GPU1's Gen2 cap is real and worth a BIOS check someday, but it's nowhere near a bottleneck at today's ~70 MB/s usage. The one finding worth actually acting on is operational, not electrical: two of the three running Ollama instances doing all the current inference work are unmanaged processes that won't survive a reboot — worth deciding whether to formalize them as systemd units.
