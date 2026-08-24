# System Hardware, Sensor, GPU & Disk Health Report — gpu-node-01

**Date:** 2026-08-24 11:10 CDT

## System hardware (`dmidecode`)

| Component | Detail |
|---|---|
| System | Dell Inc. **Precision T3600** workstation chassis |
| Motherboard | Dell Inc. proprietary board, model **0PTTT9** (rev A01) |
| BIOS | Dell A18, released 2019-06-25 |
| RAM | 62 GiB usable (64 GB physical capacity), **fully populated**: 4× 16 GB DDR3-1600 dual-rank DIMMs (part `ACT16GHR72U4J1866C`), **Multi-bit ECC** active |

All 4 of the board's memory slots are occupied — no headroom to add capacity without replacing existing DIMMs. ECC being active explains the clean, error-free memory behavior seen throughout this session's benchmarking under sustained load.

## CPU / chassis (`sensors`)

| Sensor | Reading | Threshold | Status |
|---|---|---|---|
| CPU package (coretemp) | 66°C | high 81°C / crit 91°C | Normal |
| CPU cores (coretemp) | 63–66°C | high 81°C / crit 91°C | Normal |
| CPU (dell_smm) | 73°C / 45°C (two zones) | — | Normal |
| SODIMM | 39–48°C | — | Normal |
| Ambient | 29–31°C | — | Normal |
| Processor fan | 1197 RPM | — | Spinning normally |
| Other fans (×3) | 1749–1911 RPM | — | Spinning normally |

15°C+ of headroom to the coretemp critical threshold. Nothing throttling, nothing near limits.

## GPU (`nvidia-smi`)

| GPU | Temp | Util | Power | VRAM | Status |
|---|---|---|---|---|---|
| 0 — Quadro P4000 | 54°C | 0% (P8, idle) | 6W / 105W | 989 MiB / 8192 MiB | Normal — idle |
| 1 — GTX 1060 6GB | 61°C | 62% (P2, active) | 83W / 120W | 2975 MiB / 6144 MiB | Normal — actively serving |

Both GPUs are running `ollama`'s `llama-server` processes (PID 210214 on GPU0, PID 57495 on GPU1). GTX 1060 is under active inference load at 61°C, well below thermal throttle range for that card. Quadro P4000 is idle/resident-only.

## Disk SMART health

No NVMe present — both drives are SATA SSDs.

| Device | Model | Mount | Power-on | Health | Reallocated/Pending Sectors | Lifetime Used | Temp |
|---|---|---|---|---|---|---|---|
| `/dev/sda` | Crucial BX100 250GB | `/mnt/extra250` | 487 hrs / 119 cycles | **PASSED** | 0 / 0 | ~10% (90% remaining) | 31°C |
| `/dev/sdb` | Crucial MX500 500GB | `/` (root) | 7104 hrs / 4436 cycles | **PASSED** | 0 / 0 | ~10% (90% remaining) | 29°C |

- Both drives: 0 reallocated sectors, 0 pending sectors, 0 uncorrectable errors, no failed self-tests, SMART overall-health self-assessment **PASSED**.
- `sdb` (root drive, ~296 days powered-on) has written ~17.4 TB host-side over its life — well under the MX500 500GB's typical 180 TBW endurance rating, consistent with the reported 90% lifetime remaining.
- `sdb` shows `UDMA_CRC_Error_Count = 3` (raw) — trivially low over 7104 hours, most likely historical/one-off, not indicative of an active cabling or interface problem.
- `sdb` attribute 180 (`Unused_Reserve_NAND_Blk`) reports a normalized value of 0 with a threshold of 0 — this is a known reporting quirk on Crucial/Micron drives (the attribute isn't meaningfully normalized) rather than a failure signal; overall-health PASSED and every other wear/error attribute confirms the drive is fine.

## Bottom line

No thermal, GPU, or disk health concerns. CPU and both GPUs are operating well within safe margins, and both SSDs report clean SMART health with ~90% rated lifetime remaining.
