# Kimi K3 in C ? Phase 0 Local Evaluation

**Evaluation date:** 2026-08-03
**Evaluator:** Ivan Silva
**Status:** `PASS_PHASE0_WEIGHTLESS_FIXTURE_AND_BUILD`

## 1. Scope

This Phase 0 evaluation covers:

- repository custody and fork provenance;
- native Linux/WSL compilation;
- shipped weightless and fixture-based tests;
- real-dimension synthetic scale testing;
- local CPU and storage benchmarking;
- build-artifact fingerprinting.

This evaluation does **not** establish successful inference from the complete Kimi K3 checkpoint. The full checkpoint and tokenizer assets were not locally available.

## 2. Repository custody

- Upstream: `https://github.com/FareedKhan-dev/kimi-k3-in-c.git`
- Fork: `https://github.com/ivan33609/kimi-k3-in-c.git`
- Baseline commit: `85ab2cd901aa81b70caac7711f06864d594b8ff3`
- Baseline tag: `baseline-2026-08-03-85ab2cd`
- Tag object: `4dbf2c084b1e29acf51332b5456706c331e0607a`
- Evaluation branch: `kimi-k3-vs-colibri-glm52-phase0`
- Local repository: `S:\kimi-k3-in-c`

At evaluation time, `HEAD`, `origin/main`, and `upstream/main` matched the baseline commit.

## 3. Host environment

- Host operating system: Windows 11
- Execution environment: WSL2, Ubuntu 24.04.1 LTS
- CPU threads visible to WSL: 24
- CPU instruction support: AVX2 present; AVX-512 absent
- WSL memory: approximately 47 GiB
- WSL swap: 8 GiB
- C compiler: GCC 13.3.0
- GNU Make: 4.3
- Python: 3.12.3
- NumPy: 1.26.4

A persistent but nonblocking WSL startup warning was observed:

`UtilTranslatePathList:2866: Failed to translate L:\tools\python\python.exe`

The warning is caused by a stale or inaccessible Windows PATH entry and did not prevent compilation or testing.

## 4. Build and validation results

### Configuration

- Fixture configuration: PASS
- Real checkpoint configuration: skipped because `~/k3model` was unavailable

### Safetensors

- C reader self-check: PASS
- Tensor metadata comparison: 13/13 matched
- Dumped tensor comparison: 6/6 bit-exact
- Tolerance required: zero

### Operator kernels

- Passed: 22
- Failed: 0
- Skipped: 0

Coverage included RMSNorm, SiTU GLU, ShortConv, KDA, router logic, MLA, MoE, MXFP4 decoding, BF16 matmul, recurrent layers, and attention residual behavior.

### Cache subsystem

- Cache tests: PASS
- Undersized-cache rejection: PASS
- Serial and prefetched output comparison: byte-exact

### Tokenizer

- Tokenizer binary compiled successfully
- Real tokenizer validation skipped because `tiktoken.model` was unavailable

### Full-model fixture oracle

- Teacher forcing: 32/32
- Generated span: 20/20
- Greedy decode: 20/20
- Incremental decode: 20/20
- Verdict reported by test harness: engine matches the reference exactly

### Real-dimension synthetic scale test

Test dimensions:

- Hidden dimension: 7168
- Layers: 93
- Attention heads: 96
- Experts: 896
- Active experts: 16
- Latent dimension: 3584
- KDA layers: 69
- MLA layers: 24

Results:

- One full-width FP32 KDA layer allocated: approximately 1.77 GB
- Four synthetic tokens completed
- Approximately 53?55 ms per synthetic token
- Output remained finite
- Recurrent state was nonzero
- Scale test: PASS

The synthetic scale test validates dimensional handling and execution, not complete checkpoint inference performance.

### Official test target

`make test CC=gcc` completed with:

`ALL WEIGHTLESS TESTS PASSED`

### Main executable

- `bin/k3` built successfully
- Format: ELF 64-bit x86-64 PIE
- Reported version: 0.1.0
- ELF Build ID: `59738e11701be42d683416681c37e99513c079ff`

## 5. Local hardware assessment

The project environment checker reported:

- Total WSL memory: 47 GB
- Available WSL memory: 46 GB
- Recommended preset: `desktop`
- Estimated complete-model performance: approximately 28?31 seconds/token
- Sequential storage read: 508 MB/s
- Estimated streamed data: approximately 135 GB/token

The checker concluded that the machine can execute Kimi K3 when the required model assets and storage are available.

## 6. Kernel benchmark

### BF16 trunk matmul

- Matrix dimensions: 12288 ? 7168
- Execution time: 5.56 ms
- Throughput: 31.7 GFLOP/s
- Output FNV-1a: `b3af972bac503561`
- Projected trunk compute: approximately 3.58 seconds/token

### MXFP4 expert matmul

- Matrix dimensions: 3072 ? 3584
- Execution time: 0.87 ms
- Throughput: 25.3 GFLOP/s
- Output FNV-1a: `a231061237b5579d`
- Projected expert compute: approximately 3.85 seconds/token

The benchmark estimated a local compute floor of approximately 10 seconds/token. Complete-model performance is expected to be dominated by storage traffic.

## 7. Storage constraint

- Free space on the evaluated `S:` volume: approximately 611 GB
- Estimated complete checkpoint requirement: approximately 1.56 TB
- Estimated packed-trunk requirement: approximately 109 GB
- Combined requirement: approximately 1.67 TB

The current free space is insufficient for complete checkpoint plus packed-trunk execution.

## 8. Build artifact SHA-256 fingerprints

- `bin/k3`
  `7437a8f7df6bcc80c66c0e3a66afdf29b5065ece742593aade8c90d0d4c42eb6`

- `bin/k3_model`
  `bef4a74e38319dddcd991b7e5473b9fd3ea93d99e70a70631b328b8b446005b3`

- `bin/scale_test`
  `ed9804d6113e62b64fcc5b1f96990792ace9aadfa505b6876265059e1f15883c`

- `bin/test_cache`
  `da73492b9c359b0fce31a6830379a63c95d1d7dd5fb0f9c148652abe475457d1`

- `bin/test_cfg`
  `ea50674dadabeb6621bb2d3efe8a1da4ecac7fc861bd19ea6f279c16c9b02238`

- `bin/test_ops`
  `d55604b639227f782fcf59b29c340550a7dafd8bb03fe6a2dd40f5e5f2db7cfd`

- `bin/test_st`
  `a7c8c0d19b834b5a3faa7616e07c95c0dcba985a385739547ce3b647ea6dc8e0`

- `bin/test_tok`
  `da07049cbbf39054bf0811da3dd230cf21a3cd335499ed3fdcc0ae1c18defec1`

- `bin/bench_kernels`
  `2f4381552ee7dae276ad113adfc2e0e6e2ed60ca18bf47b6f433dfc81fd5aa43`

## 9. Phase 0 verdict

`PASS_PHASE0_WEIGHTLESS_FIXTURE_AND_BUILD`

The fork has a verified baseline, compiles successfully under WSL2, passes the repository's shipped weightless and fixture-oracle tests, executes real-dimension synthetic workloads, and produces reproducibly fingerprinted binaries.

This verdict must not be interpreted as validation of complete Kimi K3 checkpoint inference, output quality, tokenizer fidelity against the real model, or the projected 28?31 seconds/token end-to-end rate. Those require the actual checkpoint, tokenizer assets, sufficient storage, and a separate controlled evaluation.
