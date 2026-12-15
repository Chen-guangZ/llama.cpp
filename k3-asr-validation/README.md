# SpacemiT validation record: Qwen3-ASR audio encoder on ggml-spacemit (PR-1 .. PR-8)

One record for the eight-patch stack. Each PR description cites the run labels below.
This branch contains selected score files, SHA-256 manifests, supported operator case results, CPU comparisons and job summaries. File paths below are original run labels. Logs are excerpted and machine paths removed. Local runners, individual transcripts, media and full build logs are excluded. Job 10 covers mtmd, job 11 the eight builds and job 12 the repeated failures.

[Full stack](https://github.com/Chen-guangZ/llama.cpp/commits/1cdda47cba38d20443bdfc49e6e9e1e7f4b91816) reconstructed from the board patches. The eight trees matched the corresponding build snapshots. The standalone mtmd submission uses the same file on the original base. Build and runtime results for stage 8 include the preceding seven changes.

- Patch 1 [ggml-spacemit: add an RVV GELU_ERF kernel](https://github.com/Chen-guangZ/llama.cpp/commit/cd32c64a21e2a42e29422b006537894e5cb74970)
- Patch 2 [ggml-spacemit: support 3x3 stride-2 F16 im2col](https://github.com/Chen-guangZ/llama.cpp/commit/56526c987d3b92e670f36c69408b7460276d2063)
- Patch 3 [ggml-spacemit: block dense F16 convolution products on IME2](https://github.com/Chen-guangZ/llama.cpp/commit/2a1d6e5cca7b92f74b40fdeb9c12d173d384863d)
- Patch 4 [ggml-spacemit: support strided F32 to F16 copies and row repeats](https://github.com/Chen-guangZ/llama.cpp/commit/8862f09e6b3756b8d5837f5997b2bd4ba5d2f986)
- Patch 5 [ggml-spacemit: pack F32 activations for F16 IME2 products](https://github.com/Chen-guangZ/llama.cpp/commit/d024274783cf5c2d9dbb2b7acd62eeba7ae97810)
- Patch 6 [ggml-spacemit: pack IME2 panels directly from convolution inputs](https://github.com/Chen-guangZ/llama.cpp/commit/103a0eadbd5b3456564cc29b27bad4c70a217686)
- Patch 7 [ggml-spacemit: fuse conv2d layout, bias and GELU_ERF](https://github.com/Chen-guangZ/llama.cpp/commit/d0f7d49417866a4718f3bdd83cf7c1ae95afc4e6)
- Patch 8 [mtmd: size the log-mel graph by clip length](https://github.com/Chen-guangZ/llama.cpp/commit/1cdda47cba38d20443bdfc49e6e9e1e7f4b91816)

## Change identity

- Change / issue: #117 (Qwen3-ASR audio encoder acceleration on K3).
- Source scope: `ggml/src/ggml-spacemit/{ggml-spacemit.cpp, ime.cpp, ime.h, ime2_kernels.cpp, ime_kernels.h, rvv_kernels.cpp, rvv_kernels.h, spacemit-opnode.h}`; `tools/mtmd/mtmd-subcontext.cpp` (PR-8 only).
- Paths outside the primary scope: none.
- Confirmation that no retired `ggml/src/ggml-cpu/spacemit/**` backend development was added: confirmed, no file under that path is touched.
- Scope-to-test rows selected: backend execution-path (PR-1..7); mtmd (PR-8).
- Base revision: `7b4c7fc` (mtmd-backend).
- Candidate revision / patch identity:
  - Clean stack: local branch `pr-stack`, 8 commits on 7b4c7fc, head `701c725`; patches in `patches/ggml-spacemit/pr-stack-v6/`.
  - Measurement build: the same code plus environment switches that disable individual paths, the `llama-k3-asr` runner, `convbench` and local test-backend-ops cases; local branch `k3-v4` at `dfdaedf`. Source hashes: `res7/src.sha256`.
- Affected behavior and expected result: the mmproj graph of Qwen3-ASR runs on SPACEMIT0 without CPU fallback, and its three conv blocks run as fused IME2 products.
- Impact classification: execution-path.
- Hardware paths in scope: K3 / IME2 (PR-3, 5, 6, 7 require IME2 and VLEN 1024); RVV or scalar code without IME dependency in PR-1, 2, 4. K1 was not available.

## Development-map impact

- Changed responsibilities: supported operations (IM2COL), tensor traits and operator routing (UNARY GELU_ERF, IM2COL, MUL_MAT F16 x F16 and F16 x F32, CPY, REPEAT), workspace sizing (dense F16 product), graph preparation (`graph_optimize` allocation dependency, opnode plan), fused opnode dispatch (`SPACEMIT_OP_MUL_MAT_IM2COL`), log-mel graph construction in mtmd.
- Affected callers and consumers: every mtmd model whose graph contains `ggml_conv_2d` with a 3x3 stride-2 F16 kernel, GELU_ERF, or an F16 weight multiplied by 16..1024 F32 rows. F16 text models take the PR-5 path during prefill.
- Models and inputs exercised: Qwen3-ASR-0.6B (official Q8_0 text + Q8_0 mmproj; locally requantized Q4_0 text models), AISHELL-1 (200 utterances, 959 s) and a synthetic multilingual set (176 utterances, 11 languages, clean and 10 dB SNR).
- Nearby paths expected to remain unaffected: quantized MUL_MAT (Q4, Q8) and their fusions; decode (fewer than 16 activation rows); every IM2COL other than 3x3 / stride 2 / padding 1; graphs evaluated without the scheduler keep the unfused conv path.
- Unresolved coverage: K1; F16 text-model prefill on the PR-5 path; other audio models for PR-8.

## Artifact identity

- Compiler and toolchain: GCC 15.2.0 (Bianbu 15.2.0-16ubuntu1bb5), CMake 4.2.3, native build on the board.
- CMake configuration: `-DCMAKE_BUILD_TYPE=Release -DGGML_SPACEMIT=ON -DGGML_RV_ZBA=ON -DLLAMA_CURL=OFF -DLLAMA_BUILD_TESTS=ON -DSPERT_DIR=<spine-runtime 0.7.2>`.
- Runtime package: spine-runtime riscv64 0.7.2 (`libspert.so` sha256 `34c85d4d...`).
- Executable and library hashes: `res7/identity.txt` (measurement build), `res8/pr_bin.sha256` (clean stack).
- Model hashes: `res7/identity.txt`. Official files: text `05c9e10c...`, mmproj `3b5e371a...`.
- Loaded-library / dispatch evidence: `LD_LIBRARY_PATH` lists the build's `bin` first; the runner log prints `ggml-spacemit: num_cores=8 ... use_ime2=1`; `res7/sched_S0.log` and `sched_S11.log` show 90 and 1 mmproj graph splits and `449 opnodes, 3 fused` for the fused build.
- Hardware: SpacemiT K3 Com260, Bianbu 4.0.4, kernel 6.18.3; A100 cores 8-15 at 1.8 GHz and X100 cores 0-7 at 2.2 GHz, both on the userspace governor; SoC temperature 52-56 C during the runs; no other compute job on the board.

## Plan

- Baseline: the measurement build with every new path disabled (label S0). It reproduces the earlier 96df162 baseline record (117.1 s encoder, RTF 0.2295, 55 character errors).
- Candidate cases and acceptance criteria, fixed before the runs:
  - Operator correctness: test-backend-ops passes for GELU_ERF, IM2COL, CPY, REPEAT, MUL_MAT F16 x F16 and F16 x F32 with the tool's built-in NMSE limits.
  - Fused conv correctness: `convbench` relative RMS error against the CPU backend below 2e-3 (observed about 2.5e-7) with no non-finite values, on 16 shapes.
  - End to end: no truncated transcript; character error count within the spread already seen between numerically equivalent paths (53 to 56 of 2837 on AISHELL-1).
  - Performance: encoder time and RTF of 200 utterances, stage by stage on one binary; key stages repeated in reverse order.
- Independent reference: the ggml CPU backend. For the conv graphs it computes im2col in scalar code and the product with `ggml_vec_dot_f16`; none of the changed files is used by it.
- Local test adaptations (not part of the PRs): `patches/ggml-spacemit/pr-stack-v6/local-tests-test-backend-ops.patch` (5 IM2COL cases, 16 + 3 MUL_MAT F16 x F16 cases, 9 `CONV_2D_IM2COL` graph cases, 2 GELU_ERF size cases); `k3/convbench.cpp`; `tools/mtmd/k3-asr.cpp`.
- Excluded checks: K1 (no board, NOT RUN); other mtmd audio models for PR-8 (NOT RUN).

## Execution records

| Run label | What | Where |
| --- | --- | --- |
| job3 | 40-utterance profile, log-mel block A/B, worker scaling, int8 comparison, operator tests, precision study | `res3/`, `prec/`, `job3.out` |
| job7 | 12-stage ablation (round 1), Q4 and multilingual base vs all, round 2 in reverse order, deployment configs, dispatch logs, operator tests, 1000-utterance stress, two concurrent processes | `res7/`, `job7.out`, 2026-12-15 00:41 to 02:05 +08:00 |
| job8 | pristine 7b4c7fc MUL_MAT test, clean-stack build and reruns alternating with the measurement build, per-commit build check, missing stages of the re-cut stack, long audio | `res8/`, `job8.out` |

Superseded or failed attempts kept in the tree:
- `eval/g97/res/` (job1, job2): earlier candidates V4 and V5. Two job1 runs failed because the runner script was replaced while the job was using it; they were rerun in job2.
- An unexplained outlier in job4: one `convbench` process measured the fused conv2 block at 22.6 ms where every other run of the same binary gave 29.5 to 30.5 ms. It could not be reproduced (environment variables, CPU reference run and transparent huge pages were ruled out). The later prefetch change brings the block to 24.3 ms reproducibly, which suggests that process had a favourable physical page layout.

## Results

### Stage table (measurement build, AISHELL-1 200, official Q8 GGUF)

| Label | Enabled | Encoder s (r1 / r2) | RTF (r1 / r2) | Character errors |
| --- | --- | --- | --- | --- |
| S0 | baseline | 117.1 / 117.5 | 0.2295 / 0.2300 | 55 |
| S1 | + GELU_ERF (PR-1) | 106.3 | 0.2183 | 55 |
| S2 | + IM2COL (PR-2) | 110.4 | 0.2224 | 55 |
| S3 | + product, single K block | 51.0 | 0.1608 | 52 |
| S4 | + CPY / REPEAT | 49.6 | 0.1590 | 52 |
| S5 | + F32 activations | 45.0 / 45.2 | 0.1542 / 0.1546 | 53 |
| S6 | + K blocks, TCM tiles | 36.9 | 0.1460 | 56 |
| S7 | + 64-bit row packer (= PR-1..5 of the re-cut stack) | 34.8 | 0.1457 | 56 |
| S8 | + conv fusion, no prefetch | 27.6 | 0.1358 | 56 |
| S9 | + conv block tail | 25.8 / 25.8 | 0.1336 / 0.1338 | 56 |
| S10 | + prefetch (= PR-1..7) | 24.7 | 0.1325 | 56 |
| S11 | + log-mel block (= PR-1..8) | 22.5 / 22.5 | 0.1301 / 0.1303 | 56 |

Stages of the re-cut stack not covered above (job8): T3 = PR-1..3, T4 = PR-1..4, T6 = PR-1..6.

| Label | Enabled | Encoder s | RTF | Character errors |
| --- | --- | --- | --- | --- |
| T3 | PR-1..3 | 41.9 | 0.1514 | 54 |
| T4 | PR-1..4 | 40.0 | 0.1490 | 54 |
| T6 | PR-1..6 | 26.7 | 0.1348 | 56 |

Clean stack (no measurement switches), alternating with the measurement build in job8:

| Label | Build | Model / input | Encoder s | RTF | Character errors | Transcripts vs measurement build |
| --- | --- | --- | --- | --- | --- | --- |
| M_all_q8_r3, r4 | measurement | Q8, AISHELL-1 | 22.6 / 22.6 | 0.1304 / 0.1306 | 56 | |
| PR_all_q8_r1, r2 | clean stack | same | 22.3 / 22.4 | 0.1291 / 0.1294 | 56 | 200/200 identical |
| M_all_q4_r3 | measurement | Q4_0 text, AISHELL-1 | 22.6 | 0.0953 | 55 | |
| PR_all_q4_r1 | clean stack | same | 22.3 | 0.0944 | 55 | 200/200 identical |
| PR_all_tts_r1 | clean stack | Q8, multilingual 176 | 18.0 | 0.1735 | 63 | 176/176 identical to S11_all_tts_r1 |

### Other models and inputs

| Label | Model / input | Encoder s | RTF | Errors / CER | Truncated |
| --- | --- | --- | --- | --- | --- |
| S0_base_q4 | Q4_0 text (Q8 head), AISHELL-1 | 117.7 / 117.2 | 0.1950 / 0.1946 | 54 / 1.90% | 0 |
| S11_all_q4 | same | 22.6 / 22.6 | 0.0955 / 0.0953 | 55 / 1.94% | 0 |
| S0_base_tts | official Q8, multilingual 176 | 92.7 | 0.2769 | 61 / 0.92% | 0 |
| S11_all_tts | same | 18.0 | 0.1747 | 63 / 0.96% | 0 |

### Checks

| Check or case / run label | Applicability and reason | Status | Command / input identity | Observed result / reason / limits | Evidence link |
| --- | --- | --- | --- | --- | --- |
| Build, measurement tree | required | PASS | `cmake --build ... --target llama-k3-asr test-backend-ops` | exit 0 | `build.build.log` |
| Build, clean stack head | required | PASS | full build of `llama-k3-asr`, `test-backend-ops` | exit 0; 153 `ggml-spacemit` warnings, the same count as pristine 7b4c7fc | `pr/build.log` |
| Build, clean stack, each of 8 commits | required | PASS | per-commit `ggml-spacemit` and `mtmd` targets | job11: exit 0 and 0 errors at each of the 8 commits; every commit recompiled all 10 backend sources and `mtmd-subcontext.cpp`; 153 `ggml-spacemit` warnings at every commit, the same count as pristine 7b4c7fc. (The first attempt in job8 is void: the sources were extracted with old mtimes and commits 2..8 were not recompiled.) | `res11/build_state*.log` |
| GELU_ERF | required (PR-1) | PASS | `test-backend-ops test -b SPACEMIT0 -o GELU_ERF` | 3/3 | `res7/tbo_GELU_ERF.txt` |
| IM2COL, 5 local cases | required (PR-2) | PASS | `-o IM2COL` | 5/5 | `res7/tbo_IM2COL.txt` |
| MUL_MAT F16 x F16 | required (PR-3) | PASS | `-o MUL_MAT -p "type_a=f16,type_b=f16"` | 18/18 | `res7/tbo_MUL_MAT_f16f16.txt` |
| MUL_MAT F16 x F32 | required (PR-5) | PASS | `-o MUL_MAT -p "type_a=f16,type_b=f32"` | 317/317 | `res7/tbo_MUL_MAT_f16f32.txt` |
| CPY / REPEAT | required (PR-4) | PASS | `-o CPY`, `-o REPEAT` | 77/77, 2/2 | `res7/tbo_CPY.txt`, `tbo_REPEAT.txt` |
| conv graphs, unfused, 9 local cases | required (PR-6, 7 fallback) | PASS | `-o CONV_2D_IM2COL` | 8/8 pass; the ninth (stride 1) is reported as not supported, as intended | `res7/tbo_CONV_2D_IM2COL.txt` |
| conv graphs, fused, 16 shapes | required (PR-6, 7) | PASS | `convbench block|convb|convg|conv|mm ...` | 16/16 OK, relative RMS error <= 2.6e-7, no non-finite | `res7/convbench_all.txt` |
| Same operator checks on the clean stack | required | PASS | as above with `pr/build` | CONV_2D_IM2COL 8/8, IM2COL 5/5, GELU_ERF 3/3, CPY 77/77, REPEAT 2/2, MUL_MAT F16 x F16 18/18, F16 x F32 317/317, convbench 16/16 | `res8/pr_tbo_*.txt`, `pr_convbench.txt` |
| Dispatch: mmproj graph splits | required | PASS | `GGML_SCHED_DEBUG=2 -v`, one utterance | S0: 90 splits; S11: 1 split, 3 fused opnodes | `res7/sched_S0.log`, `sched_S11.log` |
| End to end, AISHELL-1 200, Q8 | required | PASS | stage table | 55 -> 56 errors, 3 of 200 transcripts differ from S0 | `res7/S*_q8_r*.jsonl` |
| End to end, Q4 text model | additional | PASS | | 54 -> 55 errors, 2 of 200 differ | `res7/S*_q4_r*.jsonl` |
| End to end, multilingual 176 | required | PASS | | 61 -> 63 errors, 4 of 176 differ, 0 truncated | `res7/S*_tts_r1.jsonl` |
| Fused vs unfused transcripts | required (PR-6, 7, 8) | PASS | S6 .. S11 | 200/200 identical across the six stages | `res7/` |
| 1000 consecutive utterances | additional | PASS with a note | Q4 text model, one process | all complete, CER unchanged, max RSS 1.27 GB; RSS grows about 2.8 MB/min, as it does on the PR-1..5 build measured earlier; traced to spine-runtime 0.7.2 leaking about 1.07 kB per `spert::Stream` create/destroy (one per graph computation), larger on unmodified 7b4c7fc (62 kB vs 15 kB per utterance), see `issue-stream-leak.md` | `res7/stress1000.*`, `stress_rss.txt` |
| Two concurrent processes | additional | PASS | 2 x 4 threads, 100 utterances each | both complete, combined CER 1.94% | `res7/dual*.jsonl` |
| Full MUL_MAT test on the base revision | additional (known failure) | FAIL on the base | `test-backend-ops test -b SPACEMIT0 -o MUL_MAT` on pristine 7b4c7fc | aborts with exit 134 at `ggml-spacemit.cpp:781: GGML_ASSERT(size == ggml_nbytes(tensor))` after 545 OK and 117 FAIL lines (f8_e4m3, nvfp4, iq3_xxs, iq2_s, q5_K, q6_K and others; none with an F16 weight) | `res8/pristine_tbo_MUL_MAT.txt` |
| Full MUL_MAT test on the clean stack | additional | FAIL, same abort | same command with `pr/build` | exit 134 at the same assertion after 560 OK and 118 FAIL lines; no F16-weight case fails. The failing sets of the two runs are not identical. job12 repeated both builds three times: all six runs abort at the same assertion; FAIL lines 119/118/118 on pristine and 117/117/119 on the clean stack; 114 cases fail in all six runs and 5 fail only in some (2 of them vary between runs of the pristine build itself); 0 F16-weight failures in all six | `res8/pr_tbo_MUL_MAT_all.txt`, `res12/` |
| K1 / IME1 | affected by PR-1, 2, 4 in principle | NOT RUN | no K1 board | | |
| F16 text-model prefill (PR-5 path) | additional | NOT RUN | no F16 text model was run | | |
| `test-mtmd-c-api`, `test-mtmd-impl` | required for PR-8 by the scope table | PASS | built and run on the clean stack and on pristine 7b4c7fc (job10) | `test-mtmd-impl` exit 0, 24 tests, 0 failures on both, including the two log-mel cases; `test-mtmd-c-api` exit 0 on both | `res10/` |

Accuracy note. The character error count is not monotonic across stages (55, 52, 53, 56). `PRECISION_g97.md` shows that every flipped token has a small top-1/top-2 logit gap and that the audio embeddings of any two numerically equivalent paths differ by 2-3%, because the Q8_0 transformer layers quantize their activations to int8. These measurements cannot exclude small accuracy changes.


Two board hangs remain unexplained. No eight-hour stability claim is made. AI assistance included Claude and OpenAI Codex.
