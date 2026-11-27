---
title: Chromium media & Web Audio performance proposals
---

# Chromium media & Web Audio performance proposals

A list of places in Chromium's `media/` and Web Audio code that look like they do avoidable work on a hot path, with
the evidence and a self-contained prompt for each, so a coding agent with a full Chromium checkout can reproduce
it, measure it, and either drop it or carry it to a bug and a benchmarked patch.

**How these were found.** Read-only review of a sparse checkout of `chromium/src` at
[`0b6239bd`](https://chromium.googlesource.com/chromium/src/+/0b6239bd349f447a078bd9751c17672ecaf06eb6)
(2026-11-26): `media/`, `third_party/blink/renderer/modules/webaudio/` and `third_party/blink/renderer/platform/audio/`.
Nothing was compiled, run or profiled. **Every impact figure here is an estimate from reading the code**; the point of
each prompt is to replace the estimate with a measurement. Line numbers are as of that commit and will drift.

**Not covered:** `services/audio/` (SyncReader, the output controller), `media/audio`'s `AudioRendererMixer` users
outside `media/`, `media/webrtc` (only `BUILD.gn` was in the checkout), `third_party/webrtc`, and anything in `gpu/`,
`cc/` or `components/viz/` that these paths call into.

## Confidence levels

| Level | Meaning |
| :--- | :--- |
| **Verified** | The wasteful behaviour was re-read at the cited lines and is unambiguous. Whether it *matters* still needs a measurement. |
| **Likely** | Found by reading the code and its callers; the mechanism is clear but one link wasn't re-checked (often code outside the checkout, e.g. FFmpeg or a driver). |
| **Plausible** | The code reads that way, but the hot-path frequency or the impact depends on runtime behaviour that has to be observed. |

## Contents

Ranked within each section by expected value for effort. ⭐ marks the best starting points.

**Audio (`media/base`, `media/audio`, `media/filters`)**
- [A1. `SincResampler::SetRatio` rebuilds an unchanged kernel](#a1) ⭐
- [A2. Sinc convolve kernels are latency-bound on one accumulator](#a2) ⭐
- [A3. `AudioRendererImpl` holds `lock_` while resampling a whole buffer](#a3) ⭐
- [A4. `MultiChannelResampler` duplicates kernels and index math per channel](#a4)
- [A5. Interleave/deinterleave is strided scalar code, and volume is a separate pass](#a5)
- [A6. WSOLA allocates on the audio thread and blends with scalar loops](#a6)
- [A7. Extra copy and zero passes in `AudioConverter` and `ChannelMixer`](#a7)
- [A8. Real-time thread hygiene: AAudio's volume lock, device-stats histogram lookups](#a8)
- [A9. `AudioPullFifo` always renders through its own buffer](#a9)
- [A10. 16-byte `AudioBus` alignment forces branchy AVX paths](#a10)

**Web Audio (`blink/renderer/modules/webaudio`, `blink/renderer/platform/audio`)**
- [W1. HRTF panner cross-fades between identical kernels](#w1) ⭐
- [W2. `PannerHandler` computes 128 angles per quantum that HRTF discards](#w2) ⭐
- [W3. Per-node timing and UMA lookups on the render thread](#w3) ⭐
- [W4. `BiquadFilterHandler` recomputes identical coefficients per channel](#w4)
- [W5. `ConvolverNode`: a forward and inverse FFT per partition](#w5)
- [W6. AudioWorklet's per-quantum V8 overhead and param-object rebuilds](#w6)
- [W7. HRTF cross-fade runs two forward FFTs on the same input](#w7)
- [W8. `DynamicsCompressor` does several transcendentals per sample](#w8)
- [W9. Every active source node is checked every quantum](#w9)
- [W10. ARM falls back to scalar code (`Conv`, AudioParam ramps)](#w10)

**Playback pipeline (`media/filters`, `media/renderers`)**
- [P1. FFmpeg packets are copied twice before decode](#p1)
- [P2. HEVC Annex-B conversion makes about three extra copies per packet](#p2)
- [P3. `VideoRendererImpl::Render` posts a task and allocates every vsync](#p3)
- [P4. `FFmpegDemuxer` makes a thread round-trip per packet](#p4)
- [P5. `DecoderStream` reads one buffer at a time for MSE audio and software video](#p5)

**Video encode, decode and capture (`media/gpu`, `media/capture`, `media/muxers`)**
- [V1. Windows MF camera: shared-handle open and CPU wait on every frame](#v1) ⭐
- [V2. VA-API encoder: a multi-MB coded buffer created and shm mapped per frame](#v2) ⭐
- [V3. VA-API encoder: input dmabuf re-imported as a VASurface per frame](#v3)
- [V4. VideoToolbox decoder: a SharedImage created per decoded frame](#v4)
- [V5. Windows MF encoder: a new sample and frame-sized buffer per frame](#v5)
- [V6. V4L2 stateless H.264/H.265 decode copies every slice twice](#v6)
- [V7. MP4 muxer copies the payload about three times per fragment](#v7)
- [V8. Linux V4L2 capture GPU helper: SharedImage per frame and two-pass conversion](#v8)

## Benchmarking toolbox

What exists, so each prompt can point at it:

- **`media_perftests`** (`media/BUILD.gn`): `sinc_resampler_perftest`, `vector_math_perftest`, `audio_bus_perftest`,
  `audio_converter_perftest`, `audio_limiter_perftest`, `demuxer_perftest`, `pipeline_integration_perftest`. Add a
  case next to the existing ones when a proposal has no coverage; that new perftest is itself landable.
- **`OfflineAudioContext`** for Web Audio: rendering N seconds of a fixed graph offline is deterministic, runs as
  fast as the CPU allows, and goes through the same node code as a live context. Wall time to render 60 s of
  graph is a clean, repeatable number. `blink_perf.webaudio` (Telemetry, `tools/perf/run_benchmark`) does this for
  some graphs; new graphs can be added there, or as a local HTML page timed with `performance.now()`.
- **Perfetto / `chrome://tracing`** with the `audio`, `media` and `disabled-by-default-audio` categories for
  real-time paths, where the question is the worst case (callback duration, lock wait) rather than throughput.
- **Pinpoint** for A/B on real hardware and bots once a patch exists.
- **Platform profilers**: `perf` / `pprof` on Linux, Instruments on Mac, WPA/ETW on Windows, Perfetto CPU
  profiling on Android, `simpleperf` for ARM.

For real-time audio, report *both* throughput (perftest or offline render time) and tail latency (p99 / max
callback time from a trace), since a change can help one and not the other.

## Bug and CL conventions

Every prompt ends the same way. Before filing: reproduce the cost and quantify it. If it isn't reproducible, or the
measured gain is below noise, stop and write down why (that's a result too). A Buganizer issue gets: component
(`Internals>Media>Audio`, `Blink>WebAudio`, `Internals>Media>Video`, `Internals>Media>Capture`, ...), what happens now
with file and line, how it was measured (command, hardware, build args: `is_debug=false`, `is_official_build=true` or
at least `symbol_level=1` with `dcheck_always_on=false`), the numbers, and the proposed fix. A CL gets: the bug,
before/after numbers in the description, and a test or perftest that would catch a regression.

---

## Audio

<a id="a1"></a>
### A1. `SincResampler::SetRatio` rebuilds an unchanged kernel ⭐

**Confidence: Verified.** **Expected impact: medium** for callers that vary the ratio (AudioShifter, playback-rate
changes), **effort: small.**

`SetRatio` (`media/base/sinc_resampler.cc:248`) returns early only if the ratio is *exactly* unchanged, and otherwise
recomputes every kernel tap: `(kKernelOffsetCount + 1) × kernel_size` evaluations of `sin()` plus divides, per
`SincResampler` (so per channel inside `MultiChannelResampler::SetRatio`, `multi_channel_resampler.cc:116`). But the
kernel depends on the ratio only through `SincScaleFactor()` (`:108`), which is `1.0 × 0.92` (or `× 0.90` for the
small kernel) for **every ratio ≤ 1.0**. So any ratio change that stays at or below 1 rebuilds a kernel that comes out
bit-identical. `AudioShifter::Pull` (`audio_shifter.cc:227`) calls `SetRatio` on the audio thread as its drift
correction moves within 0.9–1.1, and `AudioRendererAlgorithm` calls it on playback-rate changes
(`media/filters/audio_renderer_algorithm.cc:218`).

The fix is to compare the new scale factor with the one the kernel was built for, and skip the rebuild if equal
(updating `io_sample_rate_ratio_` and `chunk_size_` regardless). A second step is to build the kernel once per
`MultiChannelResampler` instead of once per channel (see A4).

```text
Investigate and, if confirmed, fix a redundant kernel rebuild in Chromium's media::SincResampler.

Context: media/base/sinc_resampler.cc, SincResampler::SetRatio (~line 248 at chromium/src 0b6239bd). It
early-returns only when the io_sample_rate_ratio is unchanged, then recomputes every kernel tap with sin().
The kernel depends on the ratio only via SincScaleFactor() (~line 108), which is a constant (0.92 for
kMaxKernelSize, 0.90 for kMinKernelSize) for every ratio <= 1.0. So ratio changes within (0, 1] rebuild an
identical kernel. MultiChannelResampler::SetRatio (multi_channel_resampler.cc ~116) does this once per channel.
Callers that change the ratio repeatedly: media/base/audio_shifter.cc ~227 (AudioShifter::Pull, on the audio
thread, ratio 0.9-1.1) and media/filters/audio_renderer_algorithm.cc ~218 (playback rate). Confidence: the
redundant work is verified by reading; how often it happens in practice is not measured.

1. Confirm by reading the current code (line numbers may have moved). Find all SetRatio callers
   (codesearch) and note which run on a real-time thread and how often they change the ratio.
2. Measure: add a case to media/base/sinc_resampler_perftest.cc that calls SetRatio alternating between two
   ratios <= 1 (e.g. 0.99 and 1.0) and one that alternates across 1.0 (0.99 / 1.01), timing SetRatio alone.
   Build media_perftests (is_debug=false) and record ns per call. Also estimate calls per second in a real
   caller (AudioShifter with clock drift; a playbackRate change).
3. Fix: in SetRatio, compute the new sinc_scale_factor and skip the kernel loop when it equals the one the
   current kernel was built with (store it as a member). Still update io_sample_rate_ratio_ and chunk_size_.
   Consider having MultiChannelResampler share one kernel across channels (separate, larger change).
4. Verify: existing sinc_resampler_unittest and multi_channel_resampler_unittest pass unchanged (the output
   must be bit-identical, since the kernel is identical). Add a unit test asserting that SetRatio with a ratio
   giving the same scale factor leaves the kernel untouched.
5. Report before/after ns per SetRatio call for both cases, and the per-second saving for the AudioShifter case.

If the saving is real, file a Buganizer issue (component Internals>Media>Audio) with the numbers, then a CL
with the numbers in its description. If not reproducible or negligible, stop and write down why.
```

<a id="a2"></a>
### A2. Sinc convolve kernels are latency-bound on one accumulator ⭐

**Confidence: Verified** (code shape); gain **Plausible**. **Expected impact: medium-high** whenever audio is
resampled, **effort: small.**

`SincResampler::Convolve_AVX2` (`sinc_resampler.cc:445`) and `Convolve_NEON` (`:493`) each accumulate into
`m_sums1`/`m_sums2` with one dependent FMA per iteration: 8 iterations for the 64-tap kernel on AVX2, 16 on NEON. Each
FMA waits for the previous one (about 4 cycles latency on recent x86 and ARM cores), so the loop runs at latency, not
throughput. The code says as much: "Unrolling these loops has not been tested or benchmarked." On ARM, `vmlaq_f32` is
a non-fused multiply-accumulate; on AArch64 compilers emit it as separate `fmul` + `fadd`, where `vfmaq_f32` is one
instruction. `Convolve` runs once per output sample per channel, about 96k times a second for stereo at 48 kHz,
whenever content and device rates differ (44.1 kHz content on a 48 kHz device is very common) and in WebRTC and Web
Audio resampling.

Fix with 2–4 independent accumulators per sum and a final reduction, and `vfmaq_f32` on AArch64. Results change at
float-rounding level, so tests with exact expectations may need tolerances checked.

```text
Investigate and, if confirmed, speed up the SIMD convolve kernels in Chromium's media::SincResampler.

Context: media/base/sinc_resampler.cc (chromium/src 0b6239bd): Convolve_AVX2 (~line 445), Convolve_SSE, and
Convolve_NEON (~line 493). Each keeps two accumulators (m_sums1 for k1, m_sums2 for k2) updated by one
dependent FMA per iteration (8 iterations for the 64-tap kernel on AVX2, 16 on NEON), so the loop is bound by FMA
latency rather than throughput. A comment says unrolling was never benchmarked. NEON uses vmlaq_f32 (not
fused; on AArch64 it becomes fmul+fadd) rather than vfmaq_f32. Convolve runs once per output frame per channel
whenever audio is resampled. Confidence: code shape verified; speedup unmeasured (estimate 1.3-2x on the kernel).

1. Read the current kernels and SincResampler::Resample to confirm the call frequency and alignment handling.
2. Baseline: build media_perftests (is_debug=false) and run the SincResampler perftest
   (media/base/sinc_resampler_perftest.cc) on x86-64 with AVX2 and on an ARM64 device or Mac (Apple Silicon).
   Record per-kernel and full Resample() numbers, several runs, report median and spread.
3. Change: use 2 or 4 independent accumulators per sum (e.g. sums1a/sums1b), combine at the end; use
   vfmaq_f32 on AArch64 (keep vmlaq_f32 where FMA isn't available, e.g. 32-bit ARM without VFPv4). Check the
   SSE variant too. Keep the scalar reference unchanged.
4. Verify: sinc_resampler_unittest's comparisons against the scalar Convolve_C (they use a tolerance; make
   sure it still holds, and do not loosen it without understanding why). Run the media audio unit tests.
5. Measure again; report before/after for each architecture, plus an end-to-end number: e.g.
   audio_converter_perftest with a 44.1k->48k conversion, or a local profile of playback of 44.1k content on a
   48k device showing SincResampler's share of the audio thread.

If the gain is real (beyond run-to-run noise), file a Buganizer issue (Internals>Media>Audio) with numbers per
architecture, then land a CL with them. If not, write down the measured result and stop.
```

<a id="a3"></a>
### A3. `AudioRendererImpl` holds `lock_` while resampling a whole buffer ⭐

**Confidence: Verified** (lock scope); impact **Plausible**. **Expected impact: medium-high for glitch resistance**,
low for CPU. **Effort: small-medium.**

`AudioRendererImpl::DecodedAudioReady` (`media/renderers/audio_renderer_impl.cc:1022`) takes `lock_` at `:1026` and,
for non-bitstream audio, calls `buffer_converter_->AddInput()` at `:1159` while holding it. `AudioBufferConverter`
resamples and remixes the whole decoded buffer when the stream's format differs from the sink's (e.g. 44.1 kHz AAC
with a 48 kHz device in MSE playback). Meanwhile `Render()`, called on the real-time audio thread, takes the same lock
(about `:1418`) to run `algorithm_->FillBuffer` (WSOLA when the playback rate isn't 1). So the audio callback can wait
behind a full-buffer sinc resample on the media thread: a priority inversion. `GetWallClockTimes` (about `:434`), called
from video rendering every vsync, takes the lock too.

The converter is only touched on the media sequence, so the conversion can run before taking the lock, which is then
held only to hand the converted buffers to `HandleDecodedBuffer_Locked`. Care is needed for state changes that happen
while unlocked (Flush, config change): check `state_` again after taking the lock. A longer-term step is to snapshot
the `AudioClock` state for `GetWallClockTimes` so video rendering doesn't contend with the audio thread.

```text
Investigate and, if confirmed, shorten the lock hold in Chromium's media::AudioRendererImpl::DecodedAudioReady.

Context: media/renderers/audio_renderer_impl.cc (chromium/src 0b6239bd). DecodedAudioReady (~line 1022)
acquires lock_ (~1026) and, while holding it, calls buffer_converter_->AddInput() (~1159), which resamples and
remixes the whole decoded buffer when the stream format differs from the sink (e.g. 44.1k AAC to a 48k device;
see also the kMatchSourceAudioChannelLayout feature). AudioRendererImpl::Render (~1418), on the real-time
audio thread, takes the same lock_. GetWallClockTimes (~434), called per vsync by video rendering, also takes it.
Confidence: lock scope verified by reading; whether the audio thread actually waits measurably is unmeasured.

1. Confirm the lock scope and that buffer_converter_ is only used on the media task runner.
2. Measure contention: in a local build, add temporary TRACE_EVENTs (or use base::Lock tracing if available)
   around lock acquisition in Render() and around AddInput. Play 44.1k AAC MSE content (and progressive
   src= content) on a 48k output device, with playbackRate 1 and 1.5, and capture a Perfetto trace with the
   audio and media categories. Report: how long AddInput holds the lock per buffer (p50/p99/max), how long
   Render() waits on the lock (p50/p99/max), and any audio glitches (Media.AudioRendererImpl / glitch UMA, or
   AudioOutputDevice glitch counters in the trace). Repeat with CPU contention (e.g. a busy page) on a low-end
   device or Chromebook if available, since that's where it matters.
3. Fix: perform the AddInput/GetNextBuffer conversion outside lock_ (the converter is media-sequence-only),
   then take the lock to enqueue via HandleDecodedBuffer_Locked. Re-check state_ and pending flush/reset after
   acquiring the lock. Keep the bitstream path's behaviour.
4. Verify: audio_renderer_impl_unittest, pipeline integration tests; add a test that a config change / flush
   racing with conversion is handled.
5. Re-run the trace; report the lock-wait distribution in Render() before and after.

If Render() measurably waits today, file a Buganizer issue (Internals>Media>Audio) with the trace numbers, then
land the CL with before/after. Optionally follow up on GetWallClockTimes contention.
```

<a id="a4"></a>
### A4. `MultiChannelResampler` duplicates kernels and index math per channel

**Confidence: Likely.** **Expected impact: medium for stereo, high for 5.1/7.1. Effort: medium-large.**

`MultiChannelResampler` (`media/base/multi_channel_resampler.cc:25`) creates one independent `SincResampler` per
channel. Each owns identical kernel tables (about 25 KB each; the 8.4 KB `kernel_storage_` is read for every output
sample), recomputes the same per-sample offset/interpolation arithmetic, and reloads the same `k1`/`k2` kernel slices.
Channels after the first are also read into `resampler_audio_bus_` and copied again into each resampler's input
buffer (`:95`). At 6–8 channels the hot kernel tables alone (50–67 KB) exceed a typical L1D.

A planar multi-channel resampler that computes the index and kernel interpolation once per output frame, then
convolves every channel against `k1`/`k2` while they're in registers or L1, removes the duplication. Have `read_cb_`
write each channel straight into its input region.

```text
Investigate whether Chromium's media::MultiChannelResampler should share kernel and index work across channels.

Context: media/base/multi_channel_resampler.cc (chromium/src 0b6239bd) constructs one SincResampler per channel
(~line 25), each with its own identical kernel tables; resamples channel by channel (~66-74); and copies
channels 1..N-1 from resampler_audio_bus_ into each resampler's input (~95-98). Every channel redoes the same
per-output-frame index/offset/interpolation math and kernel loads. Confidence: likely (by reading); cache
effects and real gain unmeasured.

1. Read SincResampler::Resample and MultiChannelResampler to confirm what is duplicated.
2. Baseline: add a MultiChannelResampler case to media_perftests (2, 6 and 8 channels, 44.1k->48k and
   48k->44.1k, realistic block sizes like 480 and 512 frames). Record ns per output frame. Use perf stat
   (L1D misses) on Linux for the 8-channel case.
3. Prototype: a multi-channel path in SincResampler (or a new class) that computes the subsample offset and
   kernel interpolation once per output frame and runs the SIMD convolve for all channels with the same k1/k2;
   share one kernel table; let read_cb_ write directly into each channel's input region instead of via
   resampler_audio_bus_. Keep output bit-identical to the per-channel version if possible (same arithmetic per
   channel), so existing tests apply unchanged.
4. Verify with multi_channel_resampler_unittest and sinc_resampler_unittest; add a test comparing the new path
   with the old per channel.
5. Report before/after per channel count. If the stereo gain is marginal but 5.1/7.1 is large, say so.

If worthwhile, file a Buganizer issue (Internals>Media>Audio) with numbers and land behind the perftest. This is
a refactor of a core class: propose the design on the bug before a large CL.
```

<a id="a5"></a>
### A5. Interleave/deinterleave is strided scalar code, and volume is a separate pass

**Confidence: Likely.** **Expected impact: medium** (every output stream, every platform). **Effort: small-medium.**

`AudioBus::ToInterleaved` / `FromInterleaved` (`media/base/audio_bus.h:356-395`) loop channel-outer with strided
per-sample stores; the clipping sample-type traits add a NaN check and clamp per sample. Platform output backends then
apply volume as a separate full pass first: `AudioBus::Scale(volume_)` in Pulse (`pulse_output.cc:249`), WASAPI
(`win/audio_low_latency_output_win.cc:1199`), AAudio (`aaudio_output.cc:171,187`) and ALSA (`alsa_output.cc:422`),
followed by interleaving (`pulse_output.cc:261`, `win/...:1209`). ALSA has a TODO saying volume should be fused
(`alsa_output.cc:387`).

SIMD-specialised stereo and mono paths for float32 and int16, and a `ToInterleavedScaled(volume)` (skipping the scale
when volume is 1), would remove a pass and speed up the one that remains. `audio_bus_perftest` already measures
interleaving.

```text
Investigate and, if worthwhile, speed up AudioBus interleaving and fuse volume scaling into it.

Context (chromium/src 0b6239bd): media/base/audio_bus.h ~356-395 (ToInterleaved/FromInterleaved templates,
channel-outer strided loops; clipping traits in audio_sample_types.h add NaN/clamp per sample). Output
backends call AudioBus::Scale(volume_) as a separate pass before interleaving: pulse_output.cc ~249/261,
win/audio_low_latency_output_win.cc ~1199/1209, android/aaudio_output.cc ~171/187, alsa_output.cc ~422 (TODO
about fusing at ~387). Confidence: likely by reading; gain unmeasured.

1. Confirm the current templates and which backends use which sample-type traits.
2. Baseline with media_perftests' audio_bus_perftest (interleave/deinterleave, float32 and int16, stereo and
   mono, 480/512/1024 frames). Add a case for Scale+ToInterleaved together.
3. Implement: specialised stereo/mono paths (SSE2/AVX2/NEON or compiler-vectorisable frame-outer loops; check
   the generated code), and ToInterleavedScaled(volume) that applies volume while interleaving, skipping the
   multiply when volume == 1. Switch the backends that do Scale+interleave. Keep exact output for the clamp and
   NaN behaviour the traits define.
4. Verify audio_bus_unittest, audio_sample_types_unittest, backend unittests.
5. Report before/after per format and channel count, and per-callback savings at 48k/10ms.

If the gain is real, file a Buganizer issue (Internals>Media>Audio) with the numbers and land with the perftest.
```

<a id="a6"></a>
### A6. WSOLA allocates on the audio thread and blends with scalar loops

**Confidence: Verified** (allocations); **Plausible** (vectorisation). **Expected impact: low-medium** CPU; removes
mallocs from the real-time thread at playbackRate ≠ 1. **Effort: small.**

`OptimalIndex` and its helpers in `media/filters/wsola_internals.cc` allocate on every call:
`std::vector<float> dot_prod(channels)` in `DecimatedSearch` (`:302`) and `FullSearch` (`:383`), and the
`energy_candidate_blocks` buffer (`:427`, channels × candidate count, about 1,440 floats per channel at 48 kHz). These
run from `AudioRendererAlgorithm::FillBuffer`, i.e. on the audio thread under `AudioRendererImpl::Render`, once per
WSOLA hop (about every 10 ms) whenever playbackRate ≠ 1 (1.25×, 1.5× and 2× are common). The overlap-add and
transition-window blend loops (`audio_renderer_algorithm.cc:529`, `:645`) are hand-written span-indexed loops that may
not auto-vectorise with hardened bounds checks.

Preallocate the scratch buffers in `AudioRendererAlgorithm` and pass them in; use `vector_math::FMUL`/`FMAC` for the
blends. The dot products themselves already use SIMD.

```text
Investigate and remove per-hop heap allocations (and scalar blends) in Chromium's WSOLA time stretching.

Context (chromium/src 0b6239bd): media/filters/wsola_internals.cc allocates std::vector<float> dot_prod in
DecimatedSearch (~302) and FullSearch (~383), and energy_candidate_blocks in OptimalIndex (~427-428). These run
from AudioRendererAlgorithm::FillBuffer on the real-time audio thread once per WSOLA hop when playbackRate != 1.
Overlap-add / transition blends in media/filters/audio_renderer_algorithm.cc (~529-532, ~645-647) are scalar
span-indexed loops. Confidence: allocations verified; vectorisation of the blends unverified (check codegen).

1. Confirm the allocation sites and call path from AudioRendererImpl::Render.
2. Measure: a benchmark (add to media_perftests, or a gtest timing loop) that runs AudioRendererAlgorithm at
   rates 1.25, 1.5, 2.0 on stereo 48k for 60 s of audio; record total time and allocation count (heap
   profiler or a counting allocator shim). Also inspect the blend loops' disassembly for vectorisation.
3. Fix: keep scratch buffers as AudioRendererAlgorithm members sized at Initialize, pass spans into the
   wsola_internals functions; replace the blend loops with vector_math::FMUL/FMAC (or make them vectorise).
4. Verify: audio_renderer_algorithm_unittest and wsola_internals tests unchanged (output should be identical
   for the allocation change; check tolerance for the vector_math change).
5. Report before/after time per second of audio and allocations per second (target: zero on the audio
   thread).

File a Buganizer issue (Internals>Media>Audio) with the numbers; real-time-thread allocation is worth fixing
even if the CPU gain is small, so say which it is.
```

<a id="a7"></a>
### A7. Extra copy and zero passes in `AudioConverter` and `ChannelMixer`

**Confidence: Likely.** **Expected impact: low-medium** (one full-buffer pass per callback on mixing and up/downmix
paths). **Effort: small.**

With more than one input, `AudioConverter` (`media/base/audio_converter.cc:220-238`) renders the first input into
`mixer_input_audio_bus_` and then copies (or `FMUL`s) it into `temp_dest`, instead of rendering into `temp_dest`
directly and scaling in place. `ChannelMixer::Transform` (`media/base/channel_mixer.cc:55`, `:78-87`) zeroes the whole
output, then `FMAC`s every source into it, so each output channel is written and read an extra time. Using `FMUL` for
the first non-zero coefficient of each output channel, and zeroing only channels with no source, removes that pass.

```text
Investigate and remove redundant full-buffer passes in media::AudioConverter and media::ChannelMixer.

Context (chromium/src 0b6239bd): media/base/audio_converter.cc ~220-238 (with >1 input, the first input is
rendered into mixer_input_audio_bus_ then copied/scaled into temp_dest); media/base/channel_mixer.cc ~55 and
~78-87 (output zeroed, then FMAC per source). Confidence: likely by reading; savings unmeasured.

1. Confirm both behaviours in current code.
2. Baseline with media_perftests' audio_converter_perftest (add cases: 2+ mixer inputs; 5.1->stereo and
   stereo->5.1 channel mixing, 480/1024 frames).
3. Fix: render the first input directly into the destination and scale in place when volume != 1;
   in ChannelMixer, initialise each output channel with FMUL from its first non-zero coefficient and only
   zero channels with no contributing input. Keep output bit-identical where possible.
4. Verify audio_converter_unittest, channel_mixer_unittest.
5. Report before/after per case.

File a Buganizer issue (Internals>Media>Audio) only if the gain is measurable; otherwise record the result.
```

<a id="a8"></a>
### A8. Real-time thread hygiene: AAudio's volume lock, device-stats histogram lookups

**Confidence: Verified** (AAudio lock), **Likely** (histograms). **Expected impact: low** CPU, small tail-latency
risk. **Effort: small.** Worth doing as cleanups, not as headline wins.

`AAudioOutputStream::OnAudioDataRequested` (`media/audio/android/aaudio_output.cc:148`) takes `lock_` on the
real-time callback; `SetVolume`, `GetVolume` and `SetMute` (`:264-277`) take the same lock on a normal-priority
sequence. Those hold it only for a store, so contention is rare, but a preempted holder blocks the callback. Making
`volume_`/`muted_` atomics leaves `lock_` guarding only `callback_`, which changes on start/stop. (AAudio also uses
clipping float traits where Pulse and WASAPI use NoClip; check whether that's intentional.) Separately,
`AudioDeviceStatsReporter` (`media/audio/audio_device_stats_reporter.cc:115-145`) periodically calls
`UmaHistogramCustomCounts` by name from the audio thread, which looks the histogram up under the global
`StatisticsRecorder` lock. Fetching the `HistogramBase*` once at construction avoids that.

```text
Investigate two small real-time-safety issues in Chromium's audio output path.

Context (chromium/src 0b6239bd):
(a) media/audio/android/aaudio_output.cc: OnAudioDataRequested (~148) takes lock_ on AAudio's real-time
    callback; SetVolume/GetVolume/SetMute (~264-277) take the same lock on a normal-priority sequence.
    Verified by reading. Also note AAudio uses the clipping Float32SampleTypeTraits (~173, ~188) while Pulse
    and WASAPI use NoClip ("clipping occurs at the shared memory boundary"); determine whether the clip is
    needed.
(b) media/audio/audio_device_stats_reporter.cc ~59-66, ~115-145: per-callback histogram adds plus a periodic
    UploadStats that calls UmaHistogramCustomCounts by name on the audio thread (StatisticsRecorder lookup
    under a lock). Likely by reading.

1. Confirm both in current code.
2. Measure what's measurable: on Android, a Perfetto trace of AAudio callbacks while toggling volume/mute
   rapidly (e.g. a page changing media element volume in a loop) - record callback duration p99/max with and
   without the toggling. For (b), trace callback duration around the UploadStats call.
3. Fix: atomics for volume_/muted_ so lock_ only guards callback_; cache HistogramBase* via FactoryGet at
   construction or post the upload to another sequence. Drop the clamp in AAudio if it is redundant.
4. Verify existing unit tests; add tests where behaviour changes.
5. Report: these are likely to show only in tails; say if nothing measurable appears.

File one Buganizer issue (Internals>Media>Audio) for the pair if anything is measurable or if the change is a
clear real-time-safety improvement; keep CLs separate.
```

<a id="a9"></a>
### A9. `AudioPullFifo` always renders through its own buffer

**Confidence: Likely.** **Expected impact: low. Effort: small.**

`AudioPullFifo::Consume` (`media/base/audio_pull_fifo.cc:33-41`) always has `read_cb_` fill the internal `fifo_` and
then copies into the destination, even when the FIFO is empty and the request is a whole number of chunks. In that
case it could wrap the destination at the write position and render into it directly. Callers include the AUHAL
FIFO case on Mac, AAudio's `pull_fifo_` and `AudioConverter`.

```text
Investigate a direct-render fast path for media::AudioPullFifo.

Context (chromium/src 0b6239bd): media/base/audio_pull_fifo.cc ~33-41: Consume() always renders via read_cb_
into the internal fifo_ and then copies into the destination, even when the FIFO is empty and the remaining
request is >= one full chunk. Callers: AUHAL's FIFO path (mac), AAudio's pull_fifo_, AudioConverter.
Confidence: likely; impact expected low.

1. Confirm and list the callers and their typical chunk/request sizes (are requests usually whole chunks?).
2. Benchmark Consume with matched and mismatched sizes (add to media_perftests).
3. Fix: when the FIFO is empty and frames_to_consume - write_pos >= chunk size, render directly into a
   wrapped view of the destination (AudioBus::CreateWrapper / channel spans) for whole chunks.
4. Verify audio_pull_fifo_unittest; add cases for the direct path.
5. Report before/after. If callers rarely hit the direct case, record that and stop.
```

<a id="a10"></a>
### A10. 16-byte `AudioBus` alignment forces branchy AVX paths

**Confidence: Likely.** **Expected impact: low-medium. Effort: medium** (touches shared-memory layout).

`AudioBus::kChannelAlignment` is 16 (`media/base/audio_bus.h:43`). The AVX `FMUL`/`FMAC`/`FCLAMP` code in
`media/base/vector_math.cc` (about `:180-305`, `:352`) handles four alignment cases, with TODOs referencing
crbug.com/40756517; roughly half the 32-byte loads may split a cache line. Raising channel alignment to 32 (or 64)
would let the branches go, but changes `AudioBus::CalculateMemorySize` and `WrapMemory` layouts used for shared
memory across processes (both ends are the same build, but it needs checking).

```text
Evaluate raising media::AudioBus channel alignment from 16 to 32/64 bytes.

Context (chromium/src 0b6239bd): media/base/audio_bus.h ~43 kChannelAlignment = 16; media/base/vector_math.cc
AVX FMUL/FMAC/FCLAMP (~180-305, ~352) carry alignment branches with TODOs for crbug.com/40756517. Confidence:
likely; gain unmeasured and possibly small on modern cores.

1. Read crbug.com/40756517 and the vector_math AVX code; list every user of kChannelAlignment and of
   AudioBus::CalculateMemorySize / WrapMemory (shared memory between renderer, audio service and browser).
2. Benchmark vector_math_perftest with 16- vs 32-byte aligned inputs on AVX2 hardware.
3. If the aligned case is meaningfully faster, prototype alignment 32, simplify the AVX paths, and confirm
   all shared-memory users compute sizes from the same constant (no hard-coded 16).
4. Verify media_unittests and audio service tests.
5. Report the measured difference; if under noise, update the bug with the data and close it.
```

---

## Web Audio

<a id="w1"></a>
### W1. HRTF panner cross-fades between identical kernels ⭐

**Confidence: Verified.** **Expected impact: high** for moving HRTF sources (roughly half the HRTF cost while
moving). **Effort: small.**

`HRTFPanner::Pan` (`third_party/blink/renderer/platform/audio/hrtf_panner.cc:212`, `:220`) starts a cross-fade when
`desired_azimuth_index != azimuth_index1_ || elevation != elevation1_`. Azimuth is compared as a bin index, but
elevation is compared as the raw `double`. The kernels are looked up by elevation bin: `IndexFromElevationAngle`
(`hrtf_database.cc:59`) uses 15° spacing (`kRawElevationAngleSpacing = 15`, `kInterpolationFactor = 1`). So any
change in elevation, including tiny ones from a source or listener that moves every frame, starts a 2048-frame
(4096 above 48 kHz) cross-fade between kernels that are identical. During a fade the panner runs four convolutions
instead of two (`:303-316`), and a fade can start again as soon as one ends, so a moving source can spend most of its
time fading.

The fix is to compare elevation bin indices, the same way azimuth is handled (store the bin, or compute
`IndexFromElevationAngle` via the database). Output for moving sources changes only in that pointless fades no longer
happen; the kernels used are the same.

```text
Investigate and, if confirmed, fix needless cross-fades in Blink's HRTFPanner.

Context (chromium/src 0b6239bd): third_party/blink/renderer/platform/audio/hrtf_panner.cc, HRTFPanner::Pan
(~lines 205-225): a cross-fade starts when desired_azimuth_index != azimuth_index1_ OR elevation != elevation1_.
Azimuth is compared as a bin index; elevation as a raw double. But kernels are selected by elevation bin:
hrtf_database.cc IndexFromElevationAngle (~59), 15-degree spacing (kRawElevationAngleSpacing = 15,
kInterpolationFactor = 1). Any small elevation change therefore triggers a 2048/4096-frame cross-fade between
identical kernels, running 4 convolutions instead of 2 (~303-316). Confidence: verified by reading; frequency
in real content unmeasured (expected: nearly continuous for moving sources).

1. Confirm in current code, including how HRTFDatabase / HRTFDatabaseLoader map elevation to kernels and
   whether any interpolation between elevations exists that would make raw elevation meaningful.
2. Reproduce: an OfflineAudioContext page (or a blink unit test on HRTFPanner) rendering 60 s of a mono source
   through a PannerNode with panningModel "HRTF", with (a) static position, (b) a position moving slowly and
   continuously (e.g. setValueAtTime per quantum or linearRamp on positionY so elevation changes slightly),
   (c) azimuth-only movement. Count cross-fades (temporary counter or TRACE_EVENT) and measure render time.
3. Fix: compare elevation bins (store the bin index alongside elevation1_/elevation2_, or compare
   IndexFromElevationAngle results). Keep behaviour identical when the bin actually changes.
4. Verify: existing HRTF panner tests and web_tests under webaudio/Panner; add a unit test that a sub-bin
   elevation change does not start a cross-fade.
5. Report cross-fades per second and offline render time before/after for (a)-(c). Expect (b) to drop
   substantially and (a)/(c) to be unchanged.

File a Buganizer issue (component Blink>WebAudio) with the numbers and the repro page, then land the CL with
before/after in the description.
```

<a id="w2"></a>
### W2. `PannerHandler` computes 128 angles per quantum that HRTF discards ⭐

**Confidence: Verified.** **Expected impact: medium-high** for automated HRTF panners (games ramp
`positionX/Y/Z`). **Effort: small.**

When any position or orientation `AudioParam` of a `PannerNode` or the listener has sample-accurate values,
`PannerHandler` (`third_party/blink/renderer/modules/webaudio/panner_handler.cc:284-310`) loops over every frame
and calls `CalculateAzimuthElevation` (normalisations, `acos`, rebuilding the listener basis) and
`CalculateDistanceConeGain` per sample. `HRTFPanner::PanWithSampleAccurateValues` then uses only element `[0]` of the
azimuth and elevation arrays (`hrtf_panner.cc`, near the end: `Pan(desired_azimuth[0], elevation[0], ...)`). For
HRTF, 127 of 128 angle computations per quantum are thrown away. (The equal-power panner does use per-sample
angles.) The distance/cone gain is applied per sample, so it should stay.

For HRTF, compute angles for frame 0 only; when all inputs are constant over the quantum (`HasConstantValues`),
skip the per-frame loop entirely; and compute the listener basis once when the listener isn't sample-accurate.

```text
Investigate and, if confirmed, remove wasted per-sample angle math in Blink's PannerHandler for HRTF.

Context (chromium/src 0b6239bd): third_party/blink/renderer/modules/webaudio/panner_handler.cc ~280-312: with
sample-accurate position/orientation (panner or listener), the loop computes CalculateAzimuthElevation and
CalculateDistanceConeGain for all frames_to_process frames, then calls panner_->PanWithSampleAccurateValues.
HRTFPanner::PanWithSampleAccurateValues (platform/audio/hrtf_panner.cc, ~348-363) only uses desired_azimuth[0]
and elevation[0]. EqualPowerPanner does use per-sample values. Confidence: verified by reading.

1. Confirm in current code; check EqualPowerPanner's use of the arrays so its behaviour is preserved.
2. Reproduce: OfflineAudioContext rendering 60 s with N (e.g. 1, 16, 64) HRTF PannerNodes whose positionX/Y/Z
   have linearRampToValueAtTime automation; measure render time. Profile to get PannerHandler's share
   (CalculateAzimuthElevation vs convolution).
3. Fix: when the panning model is HRTF, compute azimuth/elevation for frame 0 only; keep per-frame distance/
   cone gain. When all position/orientation inputs are constant over the quantum, compute everything once.
   Build the listener basis once per quantum when listener params aren't sample-accurate.
4. Verify web_tests under webaudio/Panner (sample-accurate panner tests) and unit tests; outputs should be
   bit-identical for HRTF and equal-power.
5. Report render time before/after for each N, and the per-node per-quantum cost.

File a Buganizer issue (Blink>WebAudio) with numbers and repro; land with before/after. Pairs naturally with
the HRTF elevation cross-fade fix (W1): measure them separately.
```

<a id="w3"></a>
### W3. Per-node timing and UMA lookups on the render thread ⭐

**Confidence: Verified.** **Expected impact: medium** for large graphs (two clock reads per node per quantum plus
periodic global-lock lookups on the real-time thread). **Effort: small.**

`AudioHandler::ProcessIfNecessary` (`third_party/blink/renderer/modules/webaudio/audio_handler.cc:333-337`) calls
`base::TimeTicks::Now()` twice around every node's `Process()`, every quantum, and passes the duration to
`AudioHandlerUmaReporter`. The reporter (`audio_handler.h:35-67`) periodically calls
`base::UmaHistogramExactLinear(metric_name_, ...)` with a runtime string name, which looks the histogram up in the
global `StatisticsRecorder` under a lock, on the audio render thread. A graph of hundreds of nodes does hundreds of
clock reads per quantum (about 375 quanta per second at 48 kHz) and many name lookups per second. `PannerHandler` has
similar timing (`panner_handler.cc:144-149`).

Options: sample 1 in N quanta; cache the `HistogramBase*` at construction (`LinearHistogram::FactoryGet`); or
accumulate on the audio thread and report from the main thread.

```text
Investigate the cost of per-node timing/UMA in Blink Web Audio's render loop.

Context (chromium/src 0b6239bd): third_party/blink/renderer/modules/webaudio/audio_handler.cc ~333-337
(TimeTicks::Now() before/after every node's Process(), every render quantum) and audio_handler.h ~35-67
(AudioHandlerUmaReporter: periodically calls base::UmaHistogramExactLinear by string name on the render
thread, i.e. a StatisticsRecorder lookup under a lock). Also panner_handler.cc ~144-149. Confidence: verified by
reading; cost unmeasured.

1. Confirm in current code, and find the histograms' owners/purpose (histograms.xml, OWNERS) - they may be
   needed; the goal is to keep the data while reducing the cost.
2. Measure: OfflineAudioContext rendering 60 s of a graph with many cheap nodes (e.g. 500 GainNodes in a
   chain or fan-in) and with a realistic game-like graph; compare render time with the timing code compiled
   out (local hack) to bound its cost. On a realtime AudioContext, trace render-quantum duration p99/max to see
   whether the periodic UMA call produces spikes.
3. Fix (pick based on data): cache HistogramBase* at construction; sample timing 1-in-N quanta; and/or
   aggregate on the render thread and report from the main thread.
4. Verify the histograms still record (histogram_tester-based unit test).
5. Report render-time difference and any change in quantum-duration tails.

If measurable, file a Buganizer issue (Blink>WebAudio), cc the histogram owners, land with numbers.
```

<a id="w4"></a>
### W4. `BiquadFilterHandler` recomputes identical coefficients per channel

**Confidence: Verified.** **Expected impact: medium** for automated filters (synth filter sweeps; half the coefficient
cost for stereo). **Effort: small.**

With sample-accurate frequency/Q/gain/detune, `BiquadFilterHandler::Process`
(`third_party/blink/renderer/modules/webaudio/biquad_filter_handler.cc:276-288`) runs the coefficient loop inside
`for (const auto& biquad : biquads_)`, i.e. once per channel kernel, computing the same 128 coefficient sets with
`pow`, `sin` and `cos` in double (`platform/audio/biquad.cc:259-290`) for each channel. Computing them once and
sharing them across the channel kernels halves the work for stereo; also, `pow10(Q)` can be skipped when Q is
constant over the quantum.

```text
Investigate and, if confirmed, share BiquadFilterNode coefficient computation across channels.

Context (chromium/src 0b6239bd): third_party/blink/renderer/modules/webaudio/biquad_filter_handler.cc ~270-292:
with sample-accurate params, for each Biquad in biquads_ (one per channel) it computes up to 128 coefficient
sets via SetBiquadParams -> platform/audio/biquad.cc (~259-290: pow, sin, cos in double). The coefficients are
the same for every channel. Confidence: verified by reading.

1. Confirm; check how Biquad stores per-frame coefficients (so sharing can be done without changing the DSP).
2. Measure: OfflineAudioContext rendering 60 s of stereo (and mono, as control) noise through N BiquadFilters
   (lowpass and peaking) with an exponentialRamp on frequency and a ramp on Q; record render time; profile
   coefficient vs filtering cost.
3. Fix: compute coefficients once per quantum into a shared buffer (or into biquads_[0] and copy/point the
   others), skip recomputing pieces that depend only on constant params.
4. Verify web_tests under webaudio/BiquadFilter (automation tests compare against expected output) and unit
   tests; output must be identical.
5. Report before/after render time for mono and stereo.

File a Buganizer issue (Blink>WebAudio) with the numbers; land with before/after.
```

<a id="w5"></a>
### W5. `ConvolverNode`: a forward and inverse FFT per partition

**Confidence: Verified** (structure); gain **Plausible**. **Expected impact: high for long impulse responses**
(reverbs). **Effort: medium-large.**

`ReverbConvolver` (`third_party/blink/renderer/platform/audio/reverb_convolver.cc:83-122`) splits the impulse
response into stages whose FFT size doubles up to `kMaxFftSize = 8192` (`modules/webaudio/convolver_handler.cc:34`).
Every stage owns an `FFTConvolver` that runs its own forward and inverse FFT on its (delayed) copy of the input
(`reverb_convolver_stage.cc:196-201`, `fft_convolver.cc`). A 2 s impulse response at 48 kHz has about 22 stages at the
maximum size per channel, so roughly 44 FFTs of 8192 points per channel every 4096 frames, all on the audio thread
(there's no background thread in this code any more). Stages are staggered so their FFTs don't land in the same
quantum.

A frequency-domain delay line (uniformly partitioned convolution in the frequency domain) for the equal-size tail
partitions needs one forward and one inverse FFT per block plus a complex multiply-accumulate per partition over
4097 bins. Rough estimate: 5–10× less work for the tail. The accumulation should be spread across quanta to keep
the current staggering of worst-case cost.

```text
Investigate replacing per-partition FFTs in Blink's ReverbConvolver with a frequency-domain delay line.

Context (chromium/src 0b6239bd): third_party/blink/renderer/platform/audio/reverb_convolver.cc ~83-122 builds
stages with FFT size doubling up to kMaxFftSize = 8192 (modules/webaudio/convolver_handler.cc ~34); each
ReverbConvolverStage (~196-201) has its own FFTConvolver doing forward+inverse FFTs of its delayed input. All
on the render thread. Long IRs therefore run many 8192-point FFT pairs per block. Confidence: structure verified;
speedup is an estimate (5-10x on the tail) to be measured.

1. Confirm the stage layout, staggering (render_phase), and that no background thread exists.
2. Baseline: OfflineAudioContext rendering 60 s of stereo noise through a ConvolverNode with 0.5 s, 2 s and
   5 s stereo IRs at 48k; record render time. On a realtime context, trace per-quantum duration (p50/p99/max)
   to see the staggered worst case.
3. Prototype: keep the early, small stages; for the run of equal-size (max) partitions, do one forward FFT of
   each input block, keep a frequency-domain delay line of past input spectra, multiply-accumulate against
   each partition's kernel spectrum, one inverse FFT. Spread the multiply-accumulate across quanta to bound
   per-quantum work. Use the existing FFTFrame for each platform.
4. Verify: ConvolverNode web_tests and reverb_convolver_test; outputs within the existing tolerances.
5. Report render time and quantum-duration tails before/after for each IR length.

This is a substantial change: file a Buganizer issue (Blink>WebAudio) with the baseline numbers and a design
sketch first; land the prototype only with clear numbers.
```

<a id="w6"></a>
### W6. AudioWorklet's per-quantum V8 overhead and param-object rebuilds

**Confidence: Likely.** **Expected impact: medium-high** for apps with many worklet nodes; reduces GC risk on the
worklet thread. **Effort: medium.**

Every quantum, `AudioWorkletProcessor::Process` (`third_party/blink/renderer/modules/webaudio/audio_worklet_processor.cc`,
around `:445-580`) checks `PortTopologyMatches` for inputs and outputs (`:41`), walking the JS arrays element by
element through V8 `Get` calls; converts each param name to a V8 string and looks it up by name in
`ParamValueMapMatchesToParamsObject` (`:281`) and again when copying; and takes a `shared_ptr` reference per channel
via `GetBackingStore()`. When a param's array length flips between 1 (constant over the quantum) and 128, which
`audio_worklet_handler.cc:180-194` does whenever automation starts or stops (per note, for envelopes),
`CloneParamValueMapToObject` (`:322`) rebuilds the whole params object with new `ArrayBuffer`s for every param,
allocating on the worklet thread and inviting GC.

Ideas: cache data pointers and lengths when the frozen port arrays are created and check detachment on cached handles;
keep params as a vector in parameter order instead of a name-keyed map; keep both a length-1 and a length-128
`Float32Array` per param so a length change swaps one property.

```text
Investigate per-render-quantum overhead in Blink's AudioWorkletProcessor::Process.

Context (chromium/src 0b6239bd): third_party/blink/renderer/modules/webaudio/audio_worklet_processor.cc:
PortTopologyMatches (~41) walks inputs/outputs arrays via V8 Get each quantum; ParamValueMapMatchesToParamsObject
(~281) and the copy do per-param name conversion + lookup; GetBackingStore() per channel; when any param's
value length flips 1<->128 (audio_worklet_handler.cc ~180-194 sets length 1 when constant over the quantum),
CloneParamValueMapToObject (~322) rebuilds the params object with fresh ArrayBuffers for all params. Process is
~445-580. Confidence: likely by reading; cost unmeasured.

1. Confirm each per-quantum step and which allocate.
2. Measure: OfflineAudioContext with N (1, 32, 128) AudioWorkletNodes running a trivial processor
   (copy input to output) with (a) no params, (b) 4 params constant, (c) 4 params with automation starting
   and stopping every 50 ms (note envelopes). Record render time, and on a realtime context the quantum
   duration tail and GC events on the worklet thread (Perfetto with v8 and audio categories).
3. Fix in steps, measuring each: cache port array buffers/pointers at creation and check detachment
   cheaply; index params by position rather than name; keep both a length-1 and length-128 Float32Array per
   param and swap the property instead of rebuilding the object. Keep the spec's observable behaviour
   (frozen arrays, length-1 arrays for constant params, detachment handling).
4. Verify web_tests under webaudio/AudioWorklet and wpt webaudio tests.
5. Report per-step render time and allocations per second (target: none in steady state for case c).

File a Buganizer issue (Blink>WebAudio) with numbers per case; land incremental CLs with before/after.
```

<a id="w7"></a>
### W7. HRTF cross-fade runs two forward FFTs on the same input

**Confidence: Likely.** **Expected impact: medium** while cross-fading (about a quarter of the FFT work saved); stacks
with W1. **Effort: medium.**

During a cross-fade, `HRTFPanner` (`hrtf_panner.cc:303-316`) runs `convolver_l1_` and `convolver_l2_` (and the right
ear's pair) on the same input segment; each `FFTConvolver` does its own forward FFT of that input. One forward FFT per
ear, multiplied by both kernels' spectra, then two inverse FFTs (or blend in the frequency domain and one inverse FFT,
if the cross-fade can be expressed per block), would save work. Do W1 first: it removes most cross-fades, which
shrinks the payoff here.

```text
Investigate sharing the forward FFT between HRTFPanner's two cross-fade convolvers.

Context (chromium/src 0b6239bd): third_party/blink/renderer/platform/audio/hrtf_panner.cc ~303-316: while
cross-fading, convolver_l1_/convolver_l2_ (and r1/r2) each run an FFTConvolver on the same input segment, so the
forward FFT is computed twice per ear. Confidence: likely by reading. Do this after the elevation-bin cross-fade
fix (needless cross-fades), and measure on top of it.

1. Confirm the FFTConvolver structure (overlap-add/save, buffering) and whether two convolvers with the same
   input can share the input spectrum given their internal state.
2. Measure HRTF render time in OfflineAudioContext with a source whose azimuth changes bins frequently (so
   real cross-fades happen), before/after.
3. Implement a shared-input FFT path (e.g. an FFTConvolver variant taking a precomputed input spectrum).
4. Verify HRTF panner tests/web_tests; outputs within tolerance.
5. Report gain during cross-fades and overall for a moving source.

File a Buganizer issue (Blink>WebAudio) only if the gain is measurable after W1 lands.
```

<a id="w8"></a>
### W8. `DynamicsCompressor` does several transcendentals per sample

**Confidence: Likely.** **Expected impact: medium-low per node, but compressors on a master bus are common. Effort:
medium.**

The per-sample loop in `third_party/blink/renderer/platform/audio/dynamics_compressor.cc:296-336` calls `Saturate`
(an `exp`, or `log10` plus `pow`), `LinearToDecibels`, `DecibelsToLinear`, a double-precision `sin`, and
`LinearToDecibels` again only for the metering value. Above the knee the attenuation in dB is affine in the input's
dB level, so the linear→dB→linear round trip is avoidable, and the meter (read once per quantum as `reduction`) could
be updated once per 32-frame division. Small numeric drift is expected, so test expectations may need review.

```text
Investigate reducing per-sample transcendental math in Blink's DynamicsCompressor.

Context (chromium/src 0b6239bd): third_party/blink/renderer/platform/audio/dynamics_compressor.cc ~296-336:
per sample, Saturate (exp or log10+pow), LinearToDecibels, DecibelsToLinear, a double sin, and LinearToDecibels
again for metering. The `reduction` attribute is read once per quantum. Confidence: likely by reading.

1. Confirm the loop and how metering is consumed.
2. Measure: OfflineAudioContext, 60 s stereo music-like signal through 1 and 8 DynamicsCompressorNodes with
   default and aggressive settings; profile the loop.
3. Fix: compute gain in the dB domain (avoid round trips), update the meter per division, use float where
   double isn't needed; consider fast approximations only if accuracy tests allow.
4. Verify: DynamicsCompressor web_tests and unit tests (expect tolerance questions; document any change in
   output and get WebAudio owners' agreement).
5. Report before/after render time and max output difference.

File a Buganizer issue (Blink>WebAudio) if the gain is meaningful; numerical changes need owner sign-off.
```

<a id="w9"></a>
### W9. Every active source node is checked every quantum

**Confidence: Verified.** **Expected impact: low-medium** (games with many one-shot sources). **Effort: small.**

`BaseAudioContext::HandleStoppableSourceNodes` (`third_party/blink/renderer/modules/webaudio/base_audio_context.cc:818-842`)
iterates every active source handler every quantum under the graph lock to see whether it can stop. The comment there
says this "doesn't have to be done every render quantum, if this checking becomes too expensive". A min-heap by stop
time, or checking every N quanta, would cut it for pages with hundreds of active sources.

```text
Investigate the per-quantum scan in BaseAudioContext::HandleStoppableSourceNodes.

Context (chromium/src 0b6239bd): third_party/blink/renderer/modules/webaudio/base_audio_context.cc ~818-842
iterates all active source handlers every render quantum (under the graph lock) calling
HandleStoppableSourceNode; a comment says it needn't run every quantum. Confidence: verified by reading; cost
unmeasured.

1. Confirm and read HandleStoppableSourceNode to see what each check costs.
2. Measure: OfflineAudioContext with 100/1000 concurrent AudioBufferSourceNodes (short one-shots started
   continuously, like a game's sound effects); profile the share of render time in this scan.
3. Fix: check every N quanta (with the stop still taking effect within a bounded delay), or track stop times
   in a priority queue so only due nodes are visited.
4. Verify web_tests for source node lifetime/onended timing (onended must still fire promptly).
5. Report render time before/after.

File a Buganizer issue (Blink>WebAudio) only if measurable at realistic source counts.
```

<a id="w10"></a>
### W10. ARM falls back to scalar code (`Conv`, AudioParam ramps)

**Confidence: Verified** (`Conv`), **Likely** (AudioParam). **Expected impact: low-medium** on Android and ARM
ChromeOS. **Effort: small-medium.**

On NEON, `vector_math::Conv` is just the scalar version
(`third_party/blink/renderer/platform/audio/cpu/arm/vector_math_neon.h`: `using scalar::Conv;`), and the scalar
version carries a FIXME about pipeline stalls (`vector_math_scalar.h`, about `:33`). It's used by the convolver's
direct (first) stage and by WaveShaper oversampling (`down_sampler.cc`). AudioParam automation's fast paths for linear
ramps, `setTargetAtTime` and `setValueCurveAtTime` are SSE-only (`modules/webaudio/audio_param_handler.cc` about
`:1841-1880`, `:2023-2054`, `:2155`), and the scalar linear-ramp fallback does a double division per sample. There is
no FMA variant on x86 either.

```text
Investigate adding NEON paths for Blink Web Audio's vector_math::Conv and AudioParam automation fast paths.

Context (chromium/src 0b6239bd): third_party/blink/renderer/platform/audio/cpu/arm/vector_math_neon.h uses
scalar::Conv (vector_math_scalar.h has a FIXME about pipeline stalls ~33); used by ReverbConvolver's direct
stage and WaveShaper oversampling (down_sampler.cc). modules/webaudio/audio_param_handler.cc has SSE-only fast
paths for linear ramp (~1841-1880), setTarget (~2023-2054), setValueCurve (~2155+); scalar linear ramp does a
double divide per sample. Confidence: Conv verified, AudioParam likely.

1. Confirm in current code and check whether Mac/ARM builds use a different backend (Accelerate) for Conv.
2. Measure on an ARM64 device (Android or ARM ChromeOS): a micro-benchmark of vector_math::Conv (add to
   blink_platform_unittests as a timing test or a small benchmark binary) and OfflineAudioContext renders of
   (a) ConvolverNode with a short IR (direct path), (b) WaveShaper with oversample '4x', (c) many params with
   linear ramps.
3. Implement NEON Conv (and the AudioParam paths, mirroring the SSE ones); replace the per-sample double
   divide with an incremental step.
4. Verify vector_math tests (compare to scalar), webaudio web_tests.
5. Report before/after per case on ARM64; x86 should be unchanged.

File a Buganizer issue (Blink>WebAudio) with ARM numbers; land per path.
```

---

## Playback pipeline

<a id="p1"></a>
### P1. FFmpeg packets are copied twice before decode

**Confidence: Likely** (first copy verified; the second depends on FFmpeg's `avcodec_send_packet`, not in the
reviewed checkout). **Expected impact: medium** (two mallocs and memcpys per packet; keyframes reach MBs at 4K).
**Effort: medium.**

`FFmpegDemuxerStream::EnqueuePacket` (`media/filters/ffmpeg_demuxer.cc:494`) copies every packet with
`DecoderBuffer::CopyFrom`, because packets from `av_parser_parse2()` can point into parser-owned memory (the
comment at `:491`); packets from `av_read_frame` are already refcounted (`packet->buf` set) and could be wrapped
instead. Then `FFmpegVideoDecoder::FFmpegDecode` (`ffmpeg_video_decoder.cc:377`) and the audio decoder (about
`ffmpeg_audio_decoder.cc:245`) allocate a fresh `AVPacket` per decode and point it at the DecoderBuffer's memory with
`buf == nullptr`. FFmpeg's `avcodec_send_packet` copies non-refcounted packets internally (documented behaviour; to
confirm). `dav1d_video_decoder.cc:155-167` already avoids this with `dav1d_data_wrap`.

The catch: FFmpeg requires `AV_INPUT_BUFFER_PADDING_SIZE` zeroed bytes after the data. FFmpeg's internal copy
currently supplies them; `DecoderBuffer` doesn't guarantee it. Zero-copy is only safe for buffers known to be padded
(demuxer-originated ones) unless DecoderBuffer allocations gain padding.

```text
Investigate removing packet copies between FFmpegDemuxer and the FFmpeg decoders in Chromium media.

Context (chromium/src 0b6239bd): media/filters/ffmpeg_demuxer.cc ~494: EnqueuePacket copies every packet with
DecoderBuffer::CopyFrom (comment ~491: parser-returned packets reference FFmpeg-internal memory).
media/filters/ffmpeg_video_decoder.cc ~377-394 and ffmpeg_audio_decoder.cc ~245-256: av_packet_alloc per decode,
data pointed at the DecoderBuffer, buf == nullptr, so avcodec_send_packet likely copies it (confirm in
third_party/ffmpeg libavcodec/decode.c: av_packet_ref on non-refcounted packets). dav1d_video_decoder.cc ~155-167
wraps without copying. Confidence: first copy verified; second likely.

1. Confirm both copies (read avcodec_send_packet / av_packet_ref in third_party/ffmpeg). Check which packets
   come from av_parser_parse2 (need the copy) vs av_read_frame (refcounted, padded).
2. Measure: demuxer_perftest and pipeline_integration_perftest (media_perftests) on 1080p and 4K H.264/VP9
   (FFmpeg-decoded) and AAC/Opus audio; count allocations and bytes copied per second (heap profiler).
3. Fix in steps: (a) reuse one AVPacket member per decoder instead of alloc/free per decode; (b) in the demuxer,
   wrap refcounted packets (av_buffer_ref of packet->buf held by DecoderBuffer::FromExternalMemory or similar),
   copying only parser-owned ones; (c) in the decoders, set packet->buf via av_buffer_create holding a
   DecoderBuffer ref - only when the buffer is known to have AV_INPUT_BUFFER_PADDING_SIZE zeroed bytes.
4. Verify media_unittests (FFmpeg demuxer/decoder tests), pipeline integration tests, and fuzzers' corpus
   runs (padding mistakes show up as over-reads under ASan).
5. Report copies/allocations per second and CPU time per second of playback before/after.

File a Buganizer issue (Internals>Media) with the numbers; land each step separately. Padding is a
memory-safety concern: get ASan coverage on every zero-copy path.
```

<a id="p2"></a>
### P2. HEVC Annex-B conversion makes about three extra copies per packet

**Confidence: Verified** (TODO in code). **Expected impact: low-medium** (HEVC is usually hardware-decoded, but this
demux path runs for src= HEVC regardless). **Effort: small-medium.**

`FFmpegH265ToAnnexBBitstreamConverter::ConvertPacket`
(`media/filters/ffmpeg_h265_to_annex_b_bitstream_converter.cc:45-82`) copies the packet into a `std::vector`, converts
it (possibly via another temporary), copies the result into a new `AVPacket`, and then the demuxer copies it again
into a `DecoderBuffer` (P1). A TODO there cites crbug.com/455379. An in-place path for 4-byte length fields already
exists in `avc.cc` (about `:185`) for H.264. Converting directly into the output buffer, and with P1 straight into the
DecoderBuffer, removes most of it. Encrypted subsample bookkeeping is the complication.

```text
Investigate removing intermediate copies in FFmpegH265ToAnnexBBitstreamConverter.

Context (chromium/src 0b6239bd): media/filters/ffmpeg_h265_to_annex_b_bitstream_converter.cc ~45-82 copies the
packet into a std::vector, converts to Annex B, copies into a new AVPacket; the demuxer then copies again
(ffmpeg_demuxer.cc ~494). A TODO cites crbug.com/455379. media/formats/mp4/avc.cc ~185 has an in-place
conversion for 4-byte NAL length fields (H.264). Confidence: verified.

1. Read crbug.com/455379 and the current converter, plus the H.264 counterpart for comparison.
2. Measure demux throughput for a 4K HEVC MP4 (demuxer_perftest or a gtest loop over packets), bytes copied
   per packet.
3. Fix: when NAL length size is 4, convert in place (length -> start code) as avc.cc does; otherwise convert
   directly into a single pre-sized output. Handle encrypted subsamples (adjust clear bytes as the existing
   code does).
4. Verify media_unittests for the converter and HEVC demux tests, including encrypted content tests.
5. Report before/after per-packet time and copies.

File/update crbug.com/455379 (or a new Buganizer issue, Internals>Media) with the numbers.
```

<a id="p3"></a>
### P3. `VideoRendererImpl::Render` posts a task and allocates every vsync

**Confidence: Verified** (always posts; a comment justifies it). **Expected impact: low-medium**, mostly wakeups and
power on high-refresh displays. **Effort: small-medium.**

`VideoRendererImpl::Render` (`media/renderers/video_renderer_impl.cc:284-292`) posts
`AttemptReadAndCheckForMetadataChanges` to the media thread on every call, i.e. every vsync (60–240 times a second),
whatever the content frame rate; the comment says it's always posted so new frames get requested even if the queue
is full now. The task takes `lock_`. `VideoRendererAlgorithm::UpdateFrameStatistics`
(`media/filters/video_renderer_algorithm.cc:542-567`) builds two `std::vector`s and calls `wall_clock_time_cb_` (which
takes the audio renderer's lock, see A3) per call. At 24 fps on a 120 Hz display, most of those posts do nothing.
Posting only when a frame was consumed or expired, or when format or natural size changed, and reusing member vectors,
would cut this, as long as reads still get triggered after a frame expires.

```text
Investigate reducing per-vsync work in media::VideoRendererImpl::Render.

Context (chromium/src 0b6239bd): media/renderers/video_renderer_impl.cc ~284-292 always posts
AttemptReadAndCheckForMetadataChanges to the media task runner on every Render() (comment explains why);
media/filters/video_renderer_algorithm.cc ~542-567 UpdateFrameStatistics builds two std::vectors and calls
wall_clock_time_cb_ (which takes AudioRendererImpl's lock) per call. Confidence: verified; impact is mostly
wakeups/power, unmeasured.

1. Confirm, and understand why the post is unconditional (the comment) and what AttemptRead needs to see.
2. Measure: play 24/30 fps content on 60 and 120/144 Hz displays; Perfetto trace: media thread wakeups per
   second, task counts, CPU time on the media thread; power if a rig is available (Mac powermetrics, or a
   ChromeOS power test).
3. Fix: post only when Render() consumed/dropped a frame, the frame's format/natural size differs from the
   last posted, or the queue is below its target (with a fallback so reads aren't starved); reuse vectors
   (members or absl::InlinedVector); skip wall-clock conversion when inputs are unchanged.
4. Verify video_renderer_impl_unittest, video_renderer_algorithm_unittest, playback web_tests; check no
   increase in dropped frames (Media.DroppedFrameCount-style stats).
5. Report wakeups/s and media-thread CPU before/after per display rate.

File a Buganizer issue (Internals>Media) with numbers if wakeups drop meaningfully.
```

<a id="p4"></a>
### P4. `FFmpegDemuxer` makes a thread round-trip per packet

**Confidence: Plausible.** **Expected impact: low-medium** (scheduling overhead and wakeups). **Effort: medium.**

`FFmpegDemuxer::ReadFrameIfNeeded` (about `media/filters/ffmpeg_demuxer.cc:1877-1886`) allocates a
`ScopedAVPacket` and does a `PostTaskAndReplyWithResult` to the blocking task runner and back for every packet,
roughly 80–150 times a second for audio plus video. Reading several packets per hop while
`StreamsHaveAvailableCapacity()`, and reusing packets, would reduce hops. Seek and stop must stay responsive, since
reads must remain abortable.

```text
Investigate batching packet reads in media::FFmpegDemuxer.

Context (chromium/src 0b6239bd): media/filters/ffmpeg_demuxer.cc ~1877-1886: one ScopedAVPacket allocation and
one PostTaskAndReplyWithResult to the blocking runner and back per packet. Confidence: plausible; cost unmeasured.

1. Confirm the read loop and how StreamsHaveAvailableCapacity / pending seeks / Stop interact with it.
2. Measure: demuxer_perftest; Perfetto trace of a 1080p60 progressive playback counting hops and media-thread
   wakeups per second.
3. Prototype: read up to K packets per blocking-thread hop while capacity remains and no seek/stop is
   pending; reuse AVPackets.
4. Verify ffmpeg_demuxer_unittest (seek/stop/abort cases), pipeline integration tests.
5. Report hops/s, wakeups/s and demux CPU before/after; check seek latency is unchanged.

File a Buganizer issue (Internals>Media) only with a measurable gain.
```

<a id="p5"></a>
### P5. `DecoderStream` reads one buffer at a time for MSE audio and software video

**Confidence: Plausible.** **Expected impact: low. Effort: small-medium.**

`DecoderStream` (about `media/filters/decoder_stream.cc:793-797`) uses a read count of 1 unless the decoder is a
platform decoder with `kVideoDecodeBatching` enabled, so MSE audio and software video decode go through a callback
chain per buffer. Allowing batched reads where `GetMaxDecodeRequests() > 1` might help; fallback-buffer handling is the
complication.

```text
Investigate batched demuxer reads in media::DecoderStream for software and audio decoders.

Context (chromium/src 0b6239bd): media/filters/decoder_stream.cc ~793-797: buffer_read_count is 1 unless it is a
platform decoder with kVideoDecodeBatching. Confidence: plausible; gain expected small.

1. Read the batching logic, kVideoDecodeBatching's history (why it's limited), and fallback-buffer handling.
2. Measure task counts / media-thread CPU for MSE 1080p software VP9 and AAC playback.
3. Prototype batching for decoders with GetMaxDecodeRequests() > 1.
4. Verify decoder_stream_unittest, MSE web_tests.
5. Report; drop if the gain is in the noise.
```

---

## Video encode, decode and capture

<a id="v1"></a>
### V1. Windows MF camera: shared-handle open and CPU wait on every frame ⭐

**Confidence: Verified.** **Expected impact: high** on the default Windows webcam path. **Effort: medium.**

`VideoCaptureDeviceMFWin::CopyTextureToGpuMemoryBuffer`
(`media/capture/video/win/video_capture_device_mf_win.cc:698-746`) runs for every captured frame on the default path
(`kMediaFoundationD3D11VideoCaptureZeroCopy` is disabled by default, `media/base/media_switches.cc:1657`). Each time
it calls `OpenSharedResource1()` on the destination buffer's DXGI handle, issues `CopySubresourceRegion`, then
`EnqueueSetEvent` and blocks on `event.Wait()` on the capture sequence until the GPU finishes. The comment (about
`:724`) explains the wait is for D3D11/D3D12 interop because a D3D11 fence wouldn't work across devices.

The destination buffers come from a pool, so the opened `ID3D11Texture2D` can be cached per buffer id and dropped
when the buffer is retired. Replacing the CPU wait with a *shared* `ID3D11Fence` (`D3D11_FENCE_FLAG_SHARED`)
signalled after the copy and passed with the buffer, for the consumer to wait on in the GPU process, removes the stall;
failing that, moving the wait off the capture sequence still helps.

```text
Investigate per-frame overhead in Windows Media Foundation camera capture (CopyTextureToGpuMemoryBuffer).

Context (chromium/src 0b6239bd): media/capture/video/win/video_capture_device_mf_win.cc ~698-746, called per frame
(~2327) when kMediaFoundationD3D11VideoCaptureZeroCopy is off (the default, media/base/media_switches.cc ~1657):
OpenSharedResource1() on the pooled destination's DXGI handle, CopySubresourceRegion, then EnqueueSetEvent and
event.Wait() on the capture sequence. A comment (~724) explains the wait is needed for D3D11/D3D12 interop since an
(unshared) D3D11 fence won't work across devices. Confidence: verified by reading; cost unmeasured.

1. Confirm the path, the feature default, and why ZeroCopy is off (find its bug/rollout history).
2. Measure on Windows with a 1080p30 and a 4K/1080p60 webcam (or a virtual camera producing D3D textures):
   Perfetto/ETW trace of the capture thread: per-frame time in OpenSharedResource1 and in event.Wait(),
   capture-to-delivery latency, and CPU. Note GPU vendor (Intel/NVIDIA/AMD) since results will differ.
3. Fix in steps: (a) cache the opened ID3D11Texture2D per pooled buffer id, invalidated when the buffer is
   retired/reallocated; (b) replace the CPU wait with a shared ID3D11Fence signalled after the copy, its value
   carried with the buffer, waited on by the consumer in the GPU process (D3D11 and D3D12 consumers), or at
   minimum move the wait off the capture sequence.
4. Verify capture unit tests, and a manual check with getUserMedia + WebRTC and with the camera in a <video>.
5. Report per-frame capture-thread time, latency and CPU before/after per vendor.

File a Buganizer issue (Internals>Media>Capture) with ETW/Perfetto numbers; land (a) first since it's simple.
```

<a id="v2"></a>
### V2. VA-API encoder: a multi-MB coded buffer created and shm mapped per frame ⭐

**Confidence: Verified.** **Expected impact: medium-high** on ChromeOS/Linux VA-API encoding (Meet, WebCodecs).
**Effort: small-medium.**

`VaapiVideoEncodeAccelerator::CreateEncodeJob` (`media/gpu/vaapi/vaapi_video_encode_accelerator.cc:902-912`) calls
`vaapi_wrapper_->CreateVABuffer(VAEncCodedBufferType, output_buffer_byte_size_)` per frame (and per spatial layer);
the size is the max-bitstream estimate for the coded size, several MB at 1080p. Separately,
`ReturnBitstreamBuffer` (about `:542`) maps and unmaps the output `BitstreamBuffer`'s shared memory per output. The
V4L2 encoder already maps each output buffer once at `UseOutputBitstreamBuffer`. Pooling the coded buffers (returned
after `DownloadFromVABuffer`) and mapping each output buffer once would remove both.

```text
Investigate per-frame VA buffer creation and shm mapping in Chromium's VaapiVideoEncodeAccelerator.

Context (chromium/src 0b6239bd): media/gpu/vaapi/vaapi_video_encode_accelerator.cc ~902-912: CreateEncodeJob calls
CreateVABuffer(VAEncCodedBufferType, output_buffer_byte_size_) per frame (and per spatial layer);
output_buffer_byte_size_ is the max bitstream size for the coded size. ~542: ReturnBitstreamBuffer maps the output
shm region per output. V4L2VideoEncodeAccelerator maps output buffers once (UseOutputBitstreamBuffer).
Confidence: verified by reading; cost (driver-dependent) unmeasured.

1. Confirm both, and check the coded buffer's lifetime (when DownloadFromVABuffer finishes with it).
2. Measure on a ChromeOS device or Linux with Intel iHD (and AMD radeonsi if available): encode 720p30,
   1080p30 and 1080p60 (and L1T3/L3T3 SVC) with video_encode_accelerator_tests or a WebCodecs page; trace
   time in vaCreateBuffer/vaDestroyBuffer and Map per frame, encoder thread CPU, and encode latency.
3. Fix: a small pool of ScopedVABuffer coded buffers sized for the current config (reset on reconfigure),
   returned after download and never reused while an in-flight job references one; map each BitstreamBuffer
   once when it is provided.
4. Verify video_encode_accelerator_tests and vaapi unittests; SVC and resolution-change cases.
5. Report per-frame encoder CPU and latency before/after per resolution and driver.

File a Buganizer issue (Internals>Media>Video>Encode or the VA-API component) with numbers; land with them.
```

<a id="v3"></a>
### V3. VA-API encoder: input dmabuf re-imported as a VASurface per frame

**Confidence: Likely.** **Expected impact: medium. Effort: medium.**

For GPU-buffer input frames, the VA-API encoder (`vaapi_video_encode_accelerator.cc:641-649`) calls
`CreateNativePixmapDmaBuf` and `CreateVASurfaceForPixmap` (a PRIME import) for every frame, although camera frames
come from a recycled buffer pool. Caching the imported surface keyed on buffer identity, released by a destruction
observer, as `media/gpu/chromeos/mailbox_video_frame_converter.cc` already does for SharedImages, would avoid it. The
cache must be invalidated on resolution or modifier change.

```text
Investigate caching imported VASurfaces for GPU-buffer input frames in VaapiVideoEncodeAccelerator.

Context (chromium/src 0b6239bd): media/gpu/vaapi/vaapi_video_encode_accelerator.cc ~641-649:
CreateNativePixmapDmaBuf + CreateVASurfaceForPixmap per input frame, even for pooled camera buffers.
media/gpu/chromeos/mailbox_video_frame_converter.cc ~155-300 caches per-buffer SharedImages with a destruction
observer. Confidence: likely by reading.

1. Confirm and find a stable buffer identity for input frames (GpuMemoryBuffer id / frame unique id via the
   pool, or dmabuf inode).
2. Measure on ChromeOS: camera -> WebRTC 720p/1080p encode; time per frame in the import, encoder thread CPU.
3. Fix: cache VASurfaces keyed on buffer identity with a destruction observer; invalidate on size/format/
   modifier change; never keep a surface past its buffer's lifetime.
4. Verify encoder tests and a camera-to-WebRTC manual test, including resolution changes.
5. Report before/after.

File a Buganizer issue if measurable; this one is driver-dependent, so report per platform.
```

<a id="v4"></a>
### V4. VideoToolbox decoder: a SharedImage created per decoded frame

**Confidence: Likely** (creation per frame verified; reuse potential to confirm). **Expected impact: medium. Effort:
medium.**

`VideoToolboxFrameConverter` (`media/gpu/mac/video_toolbox_frame_converter.cc:186`) calls `CreateSharedImage` for
every decoded frame's IOSurface, and the image is destroyed on release, although VideoToolbox's pixel buffer pool
recycles a small set of IOSurfaces. Caching by IOSurfaceID together with format, size and colour space, and reusing
while the surface is alive, would avoid per-frame SharedImage creation (a GPU-process round trip). Colour space can
change mid-stream, so it must be part of the key.

```text
Investigate caching SharedImages for VideoToolbox output IOSurfaces on macOS.

Context (chromium/src 0b6239bd): media/gpu/mac/video_toolbox_frame_converter.cc ~186: CreateSharedImage per
decoded frame wrapping the CVPixelBuffer's IOSurface; destroyed on frame release. VT recycles IOSurfaces through
its pixel buffer pool. Confidence: per-frame creation verified; reuse feasibility to confirm.

1. Confirm, and check how many distinct IOSurfaces a typical decode session cycles through (log IOSurfaceIDs).
2. Measure on Mac (Apple Silicon and, if possible, Intel): 4K60 H.264/HEVC/VP9 playback; Perfetto/Instruments
   time per frame in the converter and in the GPU process for SharedImage creation/destruction, and total
   GPU-process CPU.
3. Fix: cache SharedImages keyed on IOSurfaceID + format + size + color space, release when the surface is no
   longer in the pool (or LRU-bounded), handle sync tokens correctly on reuse.
4. Verify media gpu mac unittests, playback web_tests, HDR content.
5. Report per-frame cost and GPU-process CPU before/after.

File a Buganizer issue (Internals>Media>Video>Decode, Mac) with numbers.
```

<a id="v5"></a>
### V5. Windows MF encoder: a new sample and frame-sized buffer per frame

**Confidence: Likely.** **Expected impact: medium. Effort: medium.**

For CPU-memory input, `MediaFoundationVideoEncodeAccelerator` creates a new `IMFSample` per frame (`MFCreateSample`,
`media/gpu/windows/media_foundation_video_encode_accelerator_win.cc:875`). Because the sample is new,
`GetBufferByIndex(0)` (about `:2185`) always fails, so it also calls `MFCreateAlignedMemoryBuffer` for a frame-sized
allocation, converts and scales into it, and zero-fills the padding. With `kMediaFoundationD3DVideoProcessing` on, it
then also creates a D3D texture with init data per frame (about `:2253-2300`): a second copy and a texture allocation.
Pooling samples and buffers (`IMFVideoSampleAllocatorEx`, or reuse once the MFT releases them), and a pool of NV12
textures written through a mapped staging texture, would remove these.

```text
Investigate per-frame allocations in Chromium's Windows MediaFoundationVideoEncodeAccelerator (CPU input).

Context (chromium/src 0b6239bd): media/gpu/windows/media_foundation_video_encode_accelerator_win.cc: MFCreateSample
per frame (~875); since the sample is new, GetBufferByIndex(0) (~2185) fails and MFCreateAlignedMemoryBuffer
allocates a frame-sized buffer each frame (~2190-2210), then convert + zero-fill padding. With
kMediaFoundationD3DVideoProcessing, CreateTexture2D with init data per frame (~2253-2300). Confidence: likely.

1. Confirm the flow and when the MFT releases input samples (some MFTs hold them; see the NVIDIA Flush quirk
   ~2282).
2. Measure on Windows (Intel, NVIDIA, AMD if possible): WebRTC/WebCodecs encode of CPU frames at 720p30 and
   1080p30; ETW/Perfetto time per frame in allocation and conversion, encoder thread CPU, private bytes churn.
3. Fix: pool samples+buffers (IMFVideoSampleAllocatorEx or a manual pool returned when the MFT releases them);
   with D3D processing, a pool of NV12 textures filled via a mapped staging texture, skipping the system-memory
   intermediate.
4. Verify video_encode_accelerator_tests on Windows, WebRTC encode tests.
5. Report per-frame CPU and allocations before/after per vendor.

File a Buganizer issue with numbers per GPU vendor.
```

<a id="v6"></a>
### V6. V4L2 stateless H.264/H.265 decode copies every slice twice

**Confidence: Verified** (TODO in code). **Expected impact: low-medium** (scales with bitrate; one malloc per slice).
**Effort: small-medium.**

`V4L2VideoDecoderDelegateH264::SubmitSlice` (`media/gpu/v4l2/v4l2_video_decoder_delegate_h264.cc:560-582`) allocates
`HeapArray::WithSize(size + 3)`, writes a 3-byte start code, copies the slice after it, then `SubmitSlice` copies the
whole thing again into the mmapped V4L2 input buffer (`v4l2_video_decoder_backend_stateless.cc`, about `:315`). The
H.265 delegate does the same (about `v4l2_video_decoder_delegate_h265.cc:557`). The TODO there says the start code
should come from the parser. A backend call that writes the start code and the slice directly into the mapping removes
an allocation and a copy per slice (ChromeOS ARM: MediaTek, Qualcomm, Rockchip).

```text
Investigate removing the intermediate slice copy in V4L2 stateless H.264/H.265 decoding.

Context (chromium/src 0b6239bd): media/gpu/v4l2/v4l2_video_decoder_delegate_h264.cc ~560-582: HeapArray of size+3,
start code written, slice memcpy'd, then surface_handler_->SubmitSlice copies it into the V4L2 input buffer
(v4l2_video_decoder_backend_stateless.cc ~315). Same in the H.265 delegate (~557). TODO in code. Confidence:
verified.

1. Confirm both delegates and the backend's SubmitSlice.
2. Measure on a ChromeOS ARM device with stateless V4L2 (e.g. MediaTek): high-bitrate 4K H.264/HEVC
   (40+ Mbps, many slices) via video_decode_accelerator_tests or playback; decoder thread CPU and allocations
   per second.
3. Fix: add a backend SubmitSlice variant taking (prefix, data) that writes the 3-byte start code and slice
   straight into the mapped buffer; remove the HeapArray.
4. Verify video_decode_accelerator_tests on the device, including encrypted content where applicable
   (encrypted_slice_header_offset_ bookkeeping must still be right).
5. Report CPU and allocations before/after.

File a Buganizer issue (ChromeOS video decode component) with numbers.
```

<a id="v7"></a>
### V7. MP4 muxer copies the payload about three times per fragment

**Confidence: Likely** (TODOs in code reference crbug.com/40273983). **Expected impact: low-medium** (MediaRecorder
and WebCodecs-to-MP4). **Effort: medium.**

The fragmented MP4 muxer (`media/muxers/mp4_muxer_delegate_fragment.cc:241-263`, `mp4_fragment_box_writer.cc:303`,
`box_byte_stream.cc:22,141`) appends each sample to a growing `std::vector`; at flush it copies the whole `mdat` into
a `BoxByteStream` that starts at 4 KB and grows by 1.5×, zero-filling and copying on each growth; then `WriteData`
hands that buffer on. Keeping the per-sample `DecoderBuffer`s, writing `moof` and the `mdat` header from a
pre-sized stream (the payload total is known), and passing each sample buffer to the write callback directly would
remove the copies.

```text
Investigate payload copies in Chromium's fragmented MP4 muxer.

Context (chromium/src 0b6239bd): media/muxers/mp4_muxer_delegate_fragment.cc ~241-263 (samples appended to a
growing std::vector), mp4_fragment_box_writer.cc ~303 and box_byte_stream.cc ~22, ~141 (BoxByteStream starts
at 4 KB and grows 1.5x with resize+copy; whole mdat copied in), then WriteData. TODOs reference
crbug.com/40273983. Confidence: likely.

1. Read crbug.com/40273983 and the current muxer flow.
2. Measure: a muxer unit test / benchmark writing 60 s of 1080p30 H.264 at 8 Mbps (and 4K at 40 Mbps) through
   Mp4Muxer; total time, bytes copied, peak memory.
3. Fix: keep scoped_refptr<DecoderBuffer> per sample, size the box stream up front, write moof + mdat header,
   then hand each sample buffer to the write callback without copying (check the callback's contract).
4. Verify mp4_muxer unittests (byte-exact output), MediaRecorder web_tests for mp4.
5. Report before/after time, copies and peak memory.

Update crbug.com/40273983 (or file new under Internals>Media) with numbers.
```

<a id="v8"></a>
### V8. Linux V4L2 capture GPU helper: SharedImage per frame and two-pass conversion

**Confidence: Likely.** **Expected impact: medium, but only on an opt-in path**
(`--video-capture-use-gpu-memory-buffer`). **Effort: small-medium.**

`V4L2CaptureDelegateGpuHelper` (`media/capture/video/linux/v4l2_capture_delegate_gpu_helper.cc:146-158`) creates a
SharedImage over the pooled buffer's handle and maps it for every frame, only to get a CPU pointer, then destroys it.
Formats other than NV12, YUY2 and MJPEG, and any rotation, go through `ConvertToI420` and then `I420ToNV12`
(`:234-258`): two passes through an intermediate buffer. Caching the SharedImage and mapping per buffer id, and using
direct `*ToNV12` libyuv conversions where they exist, would cut both. Low priority while the path is opt-in, but worth
measuring if it is meant to become the default.

```text
Investigate per-frame SharedImage creation and two-pass conversion in V4L2CaptureDelegateGpuHelper.

Context (chromium/src 0b6239bd): media/capture/video/linux/v4l2_capture_delegate_gpu_helper.cc ~146-158 creates
and maps a SharedImage over the pooled buffer per frame for CPU access; ~234-258 converts non-NV12/YUY2/MJPEG
formats and rotated frames via ConvertToI420 then I420ToNV12. Path is opt-in (--video-capture-use-gpu-memory-buffer,
media/capture/capture_switches.cc ~31). Confidence: likely.

1. Confirm, and check whether there are plans to make this path default (it determines priority).
2. Measure on Linux with a UVC camera in YUY2, MJPEG and a format that takes the I420 route, with and without
   rotation: per-frame time in SharedImage create/map and in conversion; capture thread CPU.
3. Fix: cache SharedImage + mapping per pooled buffer id; use direct libyuv XToNV12 where available.
4. Verify capture unittests and manual capture.
5. Report before/after per format.

File a Buganizer issue (Internals>Media>Capture) with numbers if the path matters.
```

---

*Generated from a static code review; corrections welcome. Line references are to chromium/src
`0b6239bd349f447a078bd9751c17672ecaf06eb6`.*
