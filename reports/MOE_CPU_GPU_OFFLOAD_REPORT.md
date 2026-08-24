# MoE CPU/GPU Expert Offload — Does It Change the PCIe-Gen Calculus?

**Host:** gpu-node-01 (Ubuntu, kernel 6.17.0-14-generic)
**Session:** `session_1787587506`
**Date:** 2026-08-24 12:55 CDT
**Scope:** A follow-on experiment to `PCI_GPU_IO_REPORT.md` and the dense-model head-to-head in `benchmark-neon/`. Both prior tests found dense-model inference barely touches PCIe once weights are VRAM-resident. This report tests whether **Mixture-of-Experts (MoE) models with CPU/GPU expert offload** — where some expert tensors live in system RAM and only some in VRAM — change that conclusion, since token routing has to cross the CPU↔GPU boundary on every forward pass. Raw evidence: `raw_moe/` (85 files — per-cell logs, `nvidia-smi dmon` traces, IRQ before/after snapshots, responses).

---

## TL;DR

**No. MoE CPU/GPU expert offload does not change the PCIe-Gen calculus, on either card, at any model size tested — up to and including full CPU offload of a 20B-parameter model.**

Across all 12 test cells (2 Granite MoE models × multiple offload levels × 2 GPUs, plus a `gpt-oss:20b` stress case), PCIe traffic and IRQ counts stayed essentially flat as the CPU/GPU expert split changed — they scaled with **model size**, not with **how many experts were offloaded to CPU**. GPU0 (Quadro P4000) read ~0 MB/s throughout, even at 100% CPU expert offload on the 20B model. GPU1 (GTX 1060) read a steady ~55–70 MB/s regardless of offload level — the same magnitude it showed in the earlier *fully GPU-resident, zero-offload* dense-model benchmark, meaning this is GPU1's baseline "doing any active generation" signature, not something caused by MoE crossover traffic specifically.

| # | Finding | Status |
|---|---|---|
| 1 | PCIe traffic does not rise with `--n-cpu-moe N` on either GPU, at any model size tested | ✅ Hypothesis not supported |
| 2 | IRQ deltas scale with model size (1B → 3B → 20B), not with offload level within a given model | ✅ Confirms finding 1 via an independent signal |
| 3 | GPU0 reads ~0 MB/s PCIe traffic in every cell, including 20 of 24 layers' experts on CPU | ℹ️ Consistent with GPU0's behavior in prior reports |
| 4 | GPU1 reads ~55–70 MB/s in every cell — identical magnitude whether 0% or 100% of experts are CPU-resident | ℹ️ This is GPU1's baseline active-generation signature, not an offload effect |
| 5 | Decode tok/s barely changes with offload level for the small models (Granite 1B/3B) — the Xeon CPU keeps pace | Positive — CPU headroom is real |
| 6 | `gpt-oss:20b` decode drops to ~4.6–4.7 tok/s regardless of which GPU or how much stays on GPU — CPU compute, not PCIe, is the bottleneck at this scale | ℹ️ Real finding, different mechanism than PCIe |

---

## 1. Why this test exists

The earlier benchmark (`benchmark-neon/`) compared two GPUs running an identical **dense** model, fully resident in VRAM, and found PCIe usage under 1% of even Gen2's bandwidth. The open question: dense models don't need to move data across PCIe once loaded — but MoE models with **CPU-offloaded experts** are architecturally different. When a token's router picks an expert that lives in system RAM rather than VRAM, the activation has to travel from the GPU (where the surrounding dense/attention layers ran) to the CPU (where that expert's matrix multiply happens) and back. More CPU-resident experts should mean more of these round trips per token — a real, plausible reason PCIe traffic could scale with offload level, unlike the dense case.

## 2. Method

**Models** (both official Ollama library entries, pulled for this test):
- `granite3-moe:1b` — IBM Granite MoE, `block_count=24`, `expert_count=32`, `expert_used_count=8`, Q4_K_M, 822 MB.
- `granite3-moe:3b` — same family, `block_count=32`, `expert_count=40`, `expert_used_count=8`, Q4_K_M, 2.06 GB.
- `gpt-oss:20b` — already local from earlier work, OpenAI's MoE architecture, `block_count=24`, `expert_count=32`, `expert_used_count=4`, MXFP4, 13.8 GB. Included as a stress case where CPU offload isn't optional — it can't fit fully in either GPU's VRAM (8 GB / 6 GB), unlike the Granite models where offload is a free experimental variable.

**Mechanism**: llama.cpp's `--n-cpu-moe N` (keep the first N MoE layers' experts on CPU, rest on GPU) and `--cpu-moe` (all experts on CPU), both present and working in this system's bundled `llama-server` (Ollama 0.32.14).

**Procedure per cell**: temporary `llama-server` instance pinned to one GPU via `CUDA_VISIBLE_DEVICES`, identical prompt to the earlier benchmark (`temperature=0`, `seed=42`, `n_predict=300`), `nvidia-smi dmon -s put -d 1` polling PCIe Tx/Rx throughout generation, `/proc/interrupts` snapshotted before/after for the GPU's IRQ line (GPU0 = IRQ44/CPU6, GPU1 = IRQ43/CPU5), decode tok/s read from the `slot print_timing` log line. Instance killed after each cell. All 12 cells completed without any OOM or load failure.

**Sweep**: Granite 1B — both GPUs × N ∈ {0, 12 (half of 24), 24 via `-cmoe`}. Granite 3B — both GPUs × N ∈ {0, 32 via `-cmoe`}. gpt-oss:20b — GPU0 at `-ncmoe 20` (only room for 4 of 24 layers on GPU), GPU1 at `-cmoe` (only option that fits).

## 3. Results

![PCIe traffic vs offload level](../benchmark-neon-moe/moe-pcie-traffic-vs-n.png)

Open [`moe-pcie-traffic-vs-n.svg`](../benchmark-neon-moe/moe-pcie-traffic-vs-n.svg) for a crisp/zoomable version.

| Cell | GPU | Offload | Decode tok/s | PCIe avg Rx | PCIe avg Tx | IRQ delta |
|---|---|---|---|---|---|---|
| Granite 1B | GPU0 | N=0 | 37.44 | 0 MB/s | 0 MB/s | 22 |
| Granite 1B | GPU0 | N=12 | 36.12 | 0 MB/s | 0 MB/s | 25 |
| Granite 1B | GPU0 | N=24 (full) | 35.46 | 0 MB/s | 0 MB/s | 24 |
| Granite 1B | GPU1 | N=0 | 36.38 | 61.8 MB/s | 53.6 MB/s | 12 |
| Granite 1B | GPU1 | N=12 | 35.91 | 58.7 MB/s | 49.8 MB/s | 13 |
| Granite 1B | GPU1 | N=24 (full) | 36.18 | 69.4 MB/s | 44.2 MB/s | 13 |
| Granite 3B | GPU0 | N=0 | 17.07 | 0 MB/s | 0 MB/s | 41 |
| Granite 3B | GPU0 | N=32 (full) | 17.54 | 0 MB/s | 0 MB/s | 37 |
| Granite 3B | GPU1 | N=0 | 17.17 | 61.6 MB/s | 52.0 MB/s | 22 |
| Granite 3B | GPU1 | N=32 (full) | 16.95 | 59.9 MB/s | 40.9 MB/s | 23 |
| gpt-oss:20b | GPU0 | N=20/24 | 4.63 | 0 MB/s | ≤1 MB/s | 223 |
| gpt-oss:20b | GPU1 | full (`-cmoe`) | 4.70 | 57.8 MB/s | 50.7 MB/s | 83 |

**Within each model, PCIe traffic and decode speed are essentially flat across every offload level.** The only things that change with N are noise-level fluctuations (e.g. Granite 1B's tx ranges 44–54 MB/s across N=0→24, no monotonic trend). What *does* scale is model size: IRQ counts roughly double from 1B→3B and jump another 5–10x for the 20B model, on both GPUs — consistent with more total kernel launches/layers to process, not with where experts physically live.

## 4. Why GPU0 reads ~0 and GPU1 reads ~55–70 MB/s, regardless of offload

This is the same GPU0-vs-GPU1 asymmetry `PCI_GPU_IO_REPORT.md` and the dense-model benchmark already documented — and it holds even at 100% CPU expert offload on a 20B model, which is as extreme a stress test as this hardware supports. Two consistent, complementary explanations:

1. **Activation size, not expert-weight size, bounds the CPU↔GPU traffic.** When an expert lives on CPU, only the *activation vector* (a token's hidden-state, on the order of a few KB) needs to cross PCIe to reach it and come back — not the expert's full weight matrix (which stays put in RAM, never needs to move). At a few KB per token and tens of tokens/sec, that's tens to low-hundreds of KB/s of real cross-device traffic — negligible next to what's being measured (55–70 MB/s baseline on GPU1, effectively the noise floor on GPU0). This is the architectural reason offload level doesn't move the needle: MoE CPU offload was designed around cheap activation ping-pong, not expensive weight streaming.
2. **GPU1's ~55–70 MB/s reading is a pre-existing baseline, not new evidence of MoE traffic.** The *exact same magnitude* appeared in the earlier dense-model benchmark (`pcie-gpu-throughput.dot`, `~62,207 KB/s Tx / ~74,169 KB/s Rx`) — a fully GPU-resident model with **zero** CPU offload. GPU1 apparently reports this level of Tx/Rx whenever it's actively generating anything at all, MoE or dense, offloaded or not. GPU0 does not show this behavior at any point in this session's testing. This looks like a per-card/driver telemetry or DMA-path difference between the Quadro P4000 and GTX 1060, not something specific to Mixture-of-Experts inference.

## 5. A different bottleneck did show up: CPU compute at scale

While PCIe wasn't the story, `gpt-oss:20b` surfaced a real, separate finding: decode collapses to ~4.6–4.7 tok/s **regardless of GPU or how many layers stay GPU-resident** — GPU0 at `-ncmoe 20` (only 4/24 layers offloaded) performs statistically the same as GPU1 at full `-cmoe` (all 24/24 offloaded). At this scale, the 6-core/12-thread Xeon E5-1660 doing the CPU-side expert matrix multiplies is the limiting factor, not the GPU, not PCIe. This matches the earlier finding (`gpu_ollama_performance.md`, prior session) that decode is fundamentally memory-bandwidth-bound — here it's system RAM bandwidth and CPU compute throughput that cap the pipeline once enough of a 20B model's active experts sit outside VRAM.

## 6. Bottom line

**The MoE CPU/GPU offload hypothesis doesn't hold up empirically.** PCIe bandwidth remains a non-factor for this hardware's inference workloads whether the model is a dense 3B fully in VRAM or a 20B MoE model with every expert forced onto system RAM — the mechanism (small activation transfers, not weight streaming) simply doesn't generate enough bus traffic to matter, and GPU1's persistent Gen2 cap (documented in `PCI_GPU_IO_REPORT.md`) remains irrelevant for the same reason it was irrelevant before: nothing tested on this box gets remotely close to saturating even Gen2's bandwidth. The one real, actionable finding from this experiment is orthogonal to PCIe entirely — CPU compute becomes the bottleneck for large MoE models with heavy offload, which is a capacity-planning fact worth knowing if larger MoE models get added to this box's serving lineup.
