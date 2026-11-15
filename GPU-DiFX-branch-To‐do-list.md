# gpudifx to-do

The shared backlog for the GPU correlator work on `gpudifx`. Keep it current: add items as
they come up, delete them when they land (the commit message and, for substantive changes,
the change log record what was done), and keep each entry short, with a pointer to where
the detail lives. Seeded on 2026-11-11 from the ADACS2023B plan (`docs/gpu-plan.md` on the
`adam-performance-gains` branch) and the open items in `mpifxcorr/GPU_MERGE_NOTES.md`.

## Minor improvements (not related to GPU per se)
- Add information into the difx log that tells about buffer utilisation, buffer sizes, read sizes, etc etc.
  And add a helper script that will run on the difx log and make a summary that also gives recommendations 
  (e.g., this read size is too small, you probably get bad performance, etc).

## Agreed order (next up)

1. **Autocorrelations into Core/XMAC.** Removes the autocorrelation atomics, the cross-pol
   traffic and a whole host-tail data path. Built and gated off (`DIFX_GPU_XMAC_AUTOCORR`,
   default 0): correct, but 7% slower on the RTX 2070, so the A100 measurement below decides
   whether it lands. Design and increments: ADACS `docs/gpu-autocorr-design.md`.
2. **FP16 spectra**, in three stages: (a) standalone `fftbench` accuracy/speed probe;
   (b) opt-in gated implementation; (c) **science-level accuracy gate (fringe-fit S/N and
   image S/N) is a prerequisite, not a follow-up**. diffDiFX cannot validate FP16 at any
   threshold. Start (c) alongside (a).

## Benchmark results on the wiki

- Keep the [benchmarks page](benchmarks) current: headline FakeData results per system,
  with a systems table and dated result rows (layout and rules on that page; how to run and
  record them is in the `benchmark` skill). Started 2026-11-12 with the RTX 2070 desktop
  (GPU and CPU). Still to add: the A100 (OzSTAR gina) GPU result and the EPYC 7543 CPU
  results at a current commit. The cluster numbers in `tests/FakeData/BENCHMARKS.md` are
  raw 20 s wall times from the sbatch scripts, not T5 - T1, so either measure T5 - T1 there
  too or give them their own clearly labelled rows.
- Add the first real-data result (ASKAP CODIF, `tests/ASKAP`): 10 s of 46-antenna 1-bit data in
  4.3 s on one A100 (2.3x real time), detail in `tests/FakeData/BENCHMARKS.md`, section "Real
  data". Wait until the CPU leg below is settled before quoting a speed-up.

## Pending measurements (cluster)

These use `tests/FakeData/*.sbatch`, which were not merged into gpudifx (run them from the
ADACS checkout, or bring site-neutral versions across first).
- A100 autocorrelation A/B: `DIFX_GPU_XMAC_AUTOCORR=0` vs `1` with `benchprof-profile-nsys-5s.sbatch`.
  Compare µs/call for `gpu_resultsrotatorMultiply` and `gpu_fuse_xmac_and_average`, and NVTX `host_finalize`.
- A 20 s wall-time run at the current commit (`benchprof-profile-nonsys-20s.sbatch`,
  `--cpus-per-task=5`). The published A100 figure (24.5 s) predates the last two speed-ups.
- ASKAP real-data CPU leg (`tests/ASKAP/askap-tests-ozstar.sbatch`, which is in gpudifx). The
  CPU job (46 DataStreams plus NTHREAD Core threads) was oversubscribed in every configuration
  tried, and its repeats spread by up to 60% (15-30 s per 10 s of data), so the speed-up is
  4-7x depending on the run. Try two Core processes of 16-20 threads, one per socket (needs an
  option for the number of Cores in `run-askap.sh`).

## Merge follow-ups (detail: `mpifxcorr/GPU_MERGE_NOTES.md` section 7)

- [ ] GPU pcal phase reference: move the GPU kernels to dev's `samplenrsincestart`, and build
      a test case where the old and new sample offsets give different bin positions (or use real pcal data).
- [ ] GPU pcal bin count: take `N_bins` from the extractor; reject fractional tone spacing and
      the shifting extractors on the GPU.
- [ ] **Do a real pcal test** (real baseband data with an injected pcal comb, CPU vs GPU) before
      changing the GPU pcal accumulation. The Synthetic data has a single CW tone, not a comb, so
      its other "tones" are noise and overstate the error.
- [ ] GPU pcal precision. The GPU sums each bin over a whole subint into one float (`atomicAdd`);
      the CPU does the same per Core thread (so its pcal also depends slightly on the thread
      count). Measured on Synthetic TEST2 (strong on-grid tone): ~1e-3 on the tone. The summed
      values are a few fixed quantisation levels, so the rounding is a bias that grows with the
      accumulator, worst for long subints. Options, decide after the real-data test:
      (a) partial bins per group of consecutive FFT windows, folded once per subint (patch kept
      at `gpudifx-merge-test/tools/pcal-window-group-partials.patch`; ~1e-5 on a modelled comb,
      but not reliably better on a single strong tone);
      (b) exact integer counts per bin (net counts of the +-1 and +-HiMag levels, or of the code
      for >=4-bit), converted to float once per subint: exact, no double precision, order
      independent, so bit-reproducible.
- [ ] Commit `phaseCalInt > 0` Synthetic scenarios and a CPU-vs-GPU pcal comparison to
      `run-local.sh` / `run-slurm.sh` (the scenarios and `pcal_compare.py` exist locally in the merge-test area).
- [ ] Switch the GPU code from `getDPhaseCalIntervalMHz` to `getDPhaseCalIntervalHz` (8 calls).
- [ ] Commit `tests/Synthetic/threads`: every `.v2d` there names `threadsFile = threads`, but the
      file only exists in local checkouts.
- [ ] Remove leftover debug code: the `debug_dataweight_cpu_*`
      counters, `PCAL_FINAL_DEBUG_*`, debug blocks in `copyPCalTones`, commented-out printf.
- [ ] `GPUMode` leaks the host `unpackedarrays` allocated by `Mode::Mode`.
- [ ] Check whether `GPUCore` needs dev's "ignore negative pulsar bin weights" change.
- [ ] Source comments point to `docs/gpu-*.md`, which was not merged. Decide where the GPU
      design notes and change log live now, then fix the references. A new note,
      `docs/gpu-window-pipeline-design.md` (2026-11-13), is in the same position.

## Build and infrastructure

- [ ] **Make `install-difx` build out of tree by default, and clean it up.** Today an
      out-of-tree build means running it from a separate directory by path; run in the
      repository, it fills the tree with build products. Ideas: a `--builddir` option or
      `DIFX_BUILDDIR` (default outside the source tree) and a warning on in-tree builds;
      one component failing (e.g. a test program) should not stop that component's library
      from installing; `--noconf` should refuse components that have never been configured.
- [ ] difxlog can record nothing without any error: if another process holds the message port,
      its socket fails to open and it waits forever. On OzSTAR every ASKAP test log was empty.
      `tests/ASKAP/run-askap.sh` now sends to 127.0.0.1 on a free port and reports an empty log
      (`a20cbddd9`); do the same in `tests/Synthetic/run-local.sh` and `gen-sbatch.sh`
      (`hostname -i` plus the setup script's port), and make difxlog exit with an error when
      `difxMessageReceiveOpen` fails (a dev fix).
- [ ] Continuous integration: a self-hosted runner on the GPU desktop running
      `tests/Synthetic/run-local.sh` (correctness) and `run-bench.sh` (benchmark ledger).
- [ ] Widen the test matrix beyond CPU vs GPU per scenario: (a) 1 thread vs N threads per
      Core (with 1 thread the CPU output is byte-identical run to run, so it can be checked
      exactly; N threads can expose ordering and race bugs); (b) several subintegration sizes;
      (c) other job parameters that change how data is split (e.g. integration time, guard
      samples). Wire them into `run-local.sh` / `run-slurm.sh` as optional axes.

## GPU feature queue

- [ ] Update architecture.h.in to use RADIOBLOCKS cudawrappers to permit AMD GPU usage.
- [ ] `perbandweights` on the GPU path (interlaced VDIF, as in `Mk5_CPUMode`).
- [ ] Phase cal on LSB, DSB and VGOS-flipped bands: the GPU refuses it (`NOT_SUPPORTED`) until the
      pcal phase convention on decode-time-transformed bands has been checked against the CPU.
- [ ] `SYMMETRIC_8_BIT_VDIF` is ignored by the GPU decoder.
- [ ] Optional bit-identical VDIF 4- and 8-bit decoding. The GPU values differ from mark5access by
      up to 1 ulp (`mpifxcorr/src/test/gpudecode_test.cu` allows that, agreed 2026-11-13). Exact
      would need IEEE division for 4-bit and a lookup table built as mark5access builds it for 8-bit.
- [ ] Multiple phase centres and pulsar binning: unsupported on the GPU without warning. Add a
      `NOT_SUPPORTED` guard at startup, then implement.
- [ ] STA dumps when autocorrelations move into the XMAC: refuse explicitly (decided 2026-08-28).
- [ ] Per-sample precision drop in fringe rotation (made moot if FP16 lands).

## CODIF follow-ups

GPU CODIF decoding landed in `e2e1e58ab` (1/2/4/8/16-bit, decoded as mark5access does).
- 4-bit CODIF is tested CPU vs GPU on real data (ASKAP FRB 20240310, `tests/ASKAP/askap0407-lsb-4bit`,
  `5f2704ef5`), and every bit depth is checked against mark5access by `gpudecode_test`.
- [ ] Synthetic CODIF test data at every bit depth, CPU vs GPU. Needs generateVDIF's CODIF writer
      fixed (2-bit `-codif` bug; 1- and 4-bit packers).
- [ ] CODIF channel counts that are not a power of 2. mark5access's odd-channel CODIF decoders
      assumed VDIF-style padding (CODIF packs channels densely), so the CPU reference is wrong there;
      the GPU already decodes densely. Expected to come from Chris's `cjp_vdif_testing` branch
      (`410bd6e69`, with `523facf99` for VDIF channel counts) once it reaches dev; not urgent.
      Then add odd channel counts to `gpudecode_test`, whose three KNOWN cases (CODIF complex
      1-bit 1/2 channels, real 16-bit 2 channels) are mark5access bugs fixed on that branch.
- [ ] Get a definitive CODIF standard document. There is none published, only informal documents,
      so "what mark5access does" is the only reference today.
- [ ] The header's `representation` field (offset binary or two's complement) is ignored by
      mark5access and by the GPU. Decide whether to read it, and check whether multi-bit CODIF is
      recorded as two's complement shifted by half a step (decoded without the half step, it would
      give a half-step DC offset, mostly in channel 0). 1- and 2-bit CODIF is symmetric about zero
      in every known implementation. ASKAP 4-bit CODIF (CRAFTConverter) is plain two's complement
      centred on zero, as mark5access decodes it: values k and -k occur equally often in the 0407
      data, so there is no half-step offset there.

## Sideband follow-ups

LSB, DSB and the VGOS flip landed in `e2e1e58ab`: every band is made USB while decoding. The
analysis of what differs from the CPU, and why, is in the sideband report (PDF; ask the GPU team).
- [ ] Move the CPU path to unpack-time sideband handling, as on the GPU, keeping the current
      behaviour as a compatibility option: `CPUMode` as a virtual base with
      `CPUModeModernSideband` and `CPUModeCompatibilitySideband`. Then drop `SIDEBAND_INFO_ONLY`
      and the channel-0 exclusion in `run-local.sh`.
- [ ] Guard: the GPU's `(-1)^n` counts samples from the start of each second, so with an odd
      number of samples per second (real bandwidth 7.8125 kHz or less, complex 15.625 kHz or less)
      the sign would step by pi each second. Refuse such bands in the `GPUMode` constructor.
- [ ] Add the other eight 3200 km sideband pairings (T2 complex DSB-U/DSB-L; T1 LSB against every
      T2 recording) to `run-local.sh` as invariance pairs. They are built by `run-extra.sh` in the
      report's directory, and all pass on the GPU.
- [ ] `run-slurm.sh` has none of the new legs (`gpucompat`, INFO, sideband invariance).
- [ ] Possibly send `diffDiFX.py --excludechannels` to dev.

## Test data

- [ ] generateVDIF quantises with thresholds from each buffer's own mean, after conjugating, so its
      LSB files are not exact transforms of its USB files (about one 2-bit value per record differs).
      Symmetric thresholds would make them exact.
- [ ] Use vdifsim instead of generateVDIF where possible. Limits: one channel per VDIF thread
      (`test-multi` and `test-dualpol` would change format), no CODIF, one scan.
- [ ] Build vdifsim in `install-difx` (today: autoreconf, configure with `CC=mpicc`, make install).
- [ ] vdifsim with a `--config` file builds the sky signal from the config's spectral shaping, which
      is zero unless `FluxDensity` is given, and that `FluxDensity` is not on the scale of the
      built-in 100 Jy default. `createLongBaseline.sh` therefore sets the level by measured
      correlation coefficient. Fix or document in vdifsim.

## Refactor (before gpudifx merges into dev)

- [ ] `Core` becomes a virtual base with `CPUCore`/`GPUCore`; `Mode` becomes a virtual base, with
      `Mk5Mode` as the frame-based branch and `CPUMk5Mode`/`GPUMk5Mode` under it.
- [ ] Rename and probably restructure `mk5mode` / `mk5mode_gpu`: at minimum `cpumk5mode` /
      `gpumk5mode`. More importantly, the GPU class is a misnomer: it does its own unpacking,
      does not link against mark5access, and can only handle frame-based formats, so its name
      and place in the hierarchy should say "GPU, frame-based" rather than "Mark5". Settle
      this together with the `Mode` hierarchy item above.
- [ ] Decide keep/remove for the WDEBUG/HDRDEBUG/SPECDEBUG and NVTX scaffolding.
- [ ] PCal: a first-class "ingest folded bins" interface and one reset/finalise path for CPU
      and GPU (today the GPU path half-uses the extractor via `config->get_use_gpu()`).
- [ ] Latent issues: XMAC plans assume all datastreams are configured alike; the CUDA stream
      is created and destroyed on every `processgpudata` call; the `set_weights` edge case
      `nearestSamples==0` reads a stale weight.

## Longer term

- [ ] Route the GPU code through the `architecture.h` abstraction (`ARCH == CUDA` and
      `DIFX_USE_CUFFTW` exist in `architecture.h.in` but nothing sets or tests them yet), so the
      GPU code path could also be built without CUDA.
- [ ] **Interlaced-VDIF demux on the DataStream: the real production bottleneck** (~1.7 Gbps/core).
      Reorder per-thread frames by memcpy, then de-interleave channels on the GPU.
- [ ] Subints larger than GPU memory: process a subint in chunks of FFT windows.
- [ ] Tensor cores for the XMAC (needs an accuracy assessment).
- [ ] cufftdx to fuse the FFT with the fractional-sample correction: the first step towards one
      fused per-window kernel (decode, sideband transform and fringe rotation, WOLA, cuFFTDx,
      fractional correction). Decided 2026-11-13 to keep per-FFT-window processing rather than
      decode and rotate the whole subint contiguously (no traffic saving, and worse for WOLA);
      reasoning in `docs/gpu-window-pipeline-design.md`.
- [ ] Overlap input H2D with compute across datastreams (worth <1% today).
- [ ] Add a window overlap option (simple: 50% overlap Hanning window, more optimal: 25% overlap Tukey window). Implement with an optional overlap line in input file (defaults to 0), and optional window function line in the input file (defaults to top hat). Would allow zero padding (by 50% overlap, half-top-hat; but that would then really want ability to drop channels before averaging).
