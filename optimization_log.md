# Optimization Log

## Week 0 Environment Snapshot
- **GPU:** NVIDIA GeForce RTX 3060 Ti (`sm_86`, 38 SMs, 8192 MiB GDDR6, 448 GB/s theoretical)
- **Driver:** `620.73.04` (Persistence mode enabled)
- **Clock Control:** `-lgc 1665,1665` verified under load (`1665 MHz`, `6801 MHz` P2); `-lmc` supported
- **Profiler Gate:** `RmProfilingAdminOnly: 0`; `ncu --clock-control base` verified non-root
- **CUDA Toolkit (`nvcc`):** `13.5` (`V13.5.79`)
- **Host Compiler / Build:** `g++ 15.2.0`, `ninja 1.13.2`
- **Python Stack:** PyTorch `2.16.0+cu132` (CUDA `13.2`), Triton `3.9.0`
- **OS & Kernel:** Ubuntu Server 26.04.1 LTS (`7.0.0-48-generic`)

---

## Entry Template
### [YYYY-MM-DD] Kernel Name — Version / Change
- **Commit:** `<git-sha>`
- **Exact Change:**
- **Pre-Run Hypothesis:**
- **Correctness (`pytest`):** PASS/FAIL | dtype | `atol`/`rtol` | max abs error | rel L2/Frobenius error | shapes tested
- **Timing (CUDA Events):** warm-up runs | median of >= 20 runs | locked clocks & observed SM/mem clocks
- **Execution Unit (SASS verified via `cuobjdump`/`ncu`):** CUDA Cores / Tensor Cores
- **Performance:** achieved TFLOP/s or GB/s | % of matching measured Roofline ceiling | % of baseline
- **Key `ncu` Metrics:** Memory Throughput % | Compute (SM) Throughput % | Achieved Occupancy % | Shared Mem Bank Conflicts | Top Warp Stall Reason
- **Causal Takeaway:**
