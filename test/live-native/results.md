# Native dictation: reference-host result

See the [replay procedure](README.md) and the [gate definitions](../../docs/specs/local-dictation-hardening.md#proof).

## Issue #164: same-host CPU comparison

**The delivered CPU worker used less ASR time and committed text sooner for both English models at both widths.** All four cells met the five-metric target in the delivery run; an independent replay met it in three. It uses less padded encoder work in drafts and light-model rollover, avoids an extra speculative decode just before rollover, and recovers the deliberately repeated “but now, but now” with a compact, timestamped endpoint decode on the deeper model. The existing English live and clip defaults are unchanged.

### Build and inputs

Measured 2026-11-29 using the [paced replay recipe](README.md#run-and-replay). A direct [GitHub main-ref lookup](https://api.github.com/repos/senad-d/micme/git/ref/heads/main) returned `refs/heads/main` at `d7db22a12992e0cd2f579e966d85b92e6ac567fc` at 17:38:11 UTC, matching clean local HEAD before the build. The original runner stopped all 41 live takes before capture: its mock Pi context lacked `sessionManager.getEntries()`. Both measured arms and all trials use the same empty-history stub. Corpus, pace, references, scorer, thresholds and matrix are unchanged.

Same Ubuntu 24.04.5 LTS / Linux 7.0.0-44-generic x86_64 host throughout: Intel Core i5-7500 @ 3.40 GHz (AVX2/FMA/F16C), four physical/logical cores available, no CPU quota, 14.7 GiB RAM. Node 24.22.3, npm 11.19.1, FFmpeg 6.1.1, GCC/G++ 13.3.0, CMake 3.31.10. Separate static `-O3 -DNDEBUG` Release builds from whisper.cpp `96ec4d9823e9d0211944172da35f9f29134af990` (archive SHA-256 `4d46e659151f31535b3947e322a58b0c604d3cbe93dfb284294e989a19d25ad7`), native CPU/OpenMP enabled, BLAS/Metal/CUDA/Vulkan/SYCL/RPC off. Both compared workers returned exactly `1` and LF for the protocol probe.

The worker uses four ASR threads with the extension's passive OpenMP wait policy and one Silero thread, greedy best-of-one, no temperature fallback or residual Whisper context, 512-sample VAD windows (two-frame onset, 0.5/0.35 thresholds, 500 ms release), and a 20 s rollover. Clip runs four CPU threads, no VAD, on the same WAV and language. English is `en`, multilingual control `fr`, translation off. Each take loads a new worker; the OS file cache was not flushed. Refinement is off except the two separately recorded JFK arms. The source is fixed public WAV replay, not a physical mic.

| Binary or input | SHA-256 |
| --- | --- |
| Baseline worker (17:53 UTC), current-main source | `afc845cf4b40fee4b81969b0d9062f2eb74d77efb99264daa115e728cb0c33a7` |
| Delivered worker (trial 6, 21:31 UTC), same source revision plus the `native/live/decoder.cpp` changes in this delivery | `4111b1464e79a5611d2e336977fc13031d781e9200c524f52f3782c00abacbbf` |
| `whisper-cli` (1.9.6-dev), shared | `e55d6a2c84f66f9203de8e7d4492da2762da564e1f5ce6458c9a26f80931cf13` |
| `ggml-base.en.bin` | `a03779c86df3323075f5e796cb2ce5029f00ec8869eee3fdfb897afe36c6d002` |
| `ggml-small.en.bin` | `c6138d6d58ecc8322097e0f987c32f1be8bb0a18532a3f88f734d1bbf9c41e5d` |
| `ggml-base.bin` (French) | `60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe` |
| `ggml-silero-v5.1.2.bin` | `29940d98d42b91fbd05ce489f3ecf7c72f0a42f027e4875919a28fb4c04ea2cf` |
| Continuous PCM (580,640 samples, 36.29 s; WAV header excluded) | `ff58760aeeeb52e6a61a850e9934207a7a4b4667f1a4e7255ad773efd8978bc7` |

### Paced outcomes

Cells are **main baseline → delivered worker**. ASR/audio is total paced `done.asrMs` divided by total audio time across five takes. Draft is onset to first correct visible pair (nearest-rank median / p95); commit is the mean time from capture start to the first actual editor write. WER is total edits / total reference words; passing runs use the unchanged visible-relevance gate. Decisions use stored precision before rounding.

| Model | Columns | ASR s/audio s | First correct draft, median / p95 (s) | First commit (s) | Continuous WER | Passing runs out of 5 |
| --- | ---: | --- | --- | --- | --- | --- |
| `base.en` | 80 | 0.514 → 0.428 | 1.456 / 1.570 → 1.341 / 1.455 | 21.962 → 21.398 | 8.93% → 8.93% | 5 → 5 |
| `base.en` | 40 | 0.499 → 0.429 | 1.454 / 1.457 → 1.447 / 1.452 | 21.823 → 21.381 | 8.93% → 8.93% | 5 → 5 |
| `small.en` | 80 | 1.065 → 1.024 | 2.173 / 2.175 → 1.813 / 1.818 | 24.411 → 23.978 | 6.25% → 6.25% | 2 → 5 |
| `small.en` | 40 | 1.076 → 1.030 | 2.173 / 2.173 → 1.720 / 1.844 | 24.537 → 23.952 | 6.25% → 6.25% | 3 → 5 |

In the delivery run, ASR/audio, both draft quantiles and time to first commit improved in all four cells. `base.en` stayed at 5/5 at both widths; at 40 columns, each delivered take missed the isolated 16 s checkpoint (a clipped draft ending in “way-release visit to Donald”), versus one missed checkpoint across all baseline takes. `small.en` improved from 2/5 and 3/5 to 5/5, with fewer misses at both widths. Passing counts do not imply every checkpoint passed.

An independent full matrix on the same host used the same delivered binary and frozen baseline. At 40 columns, the `base.en` first correct draft took **1,453.746 → 1,454.495 ms** at the median and **1,456.788 → 1,461.165 ms** at p95. Both still passed the responsiveness gate, but both increased under the predeclared comparison. The other three cells met the full target again. All four used less ASR time, committed sooner, kept their baseline continuous WER and passed 5/5 runs. The repeat and PCM controls passed again. These measurements do not distinguish a systematic draft delay from run-to-run variation.

<details>
<summary>Five continuous takes per cell, in run order</summary>

| Arm | Model / columns | ASR s/audio s | Correct draft (s) | Commit (s) | Hits out of 16 |
| --- | --- | --- | --- | --- | --- |
| Baseline | `base.en` / 80 | .510, .496, .501, .513, .552 | 1.456, 1.570, 1.455, 1.460, 1.450 | 21.937, 22.014, 21.748, 21.955, 22.159 | 16, 16, 16, 16, 16 |
| Baseline | `base.en` / 40 | .520, .497, .488, .503, .487 | 1.450, 1.447, 1.455, 1.454, 1.457 | 21.816, 21.770, 22.106, 21.739, 21.686 | 16, 15, 16, 16, 16 |
| Baseline | `small.en` / 80 | 1.060, 1.071, 1.054, 1.057, 1.081 | 2.174, 2.060, 2.175, 2.173, 2.171 | 24.585, 24.121, 24.601, 24.480, 24.268 | 13, 11, 12, 14, 13 |
| Baseline | `small.en` / 40 | 1.073, 1.073, 1.082, 1.076, 1.075 | 2.173, 2.057, 2.173, 2.171, 2.173 | 24.494, 24.208, 24.707, 24.702, 24.573 | 12, 13, 15, 14, 14 |
| Delivered | `base.en` / 80 | .429, .435, .420, .429, .426 | 1.342, 1.455, 1.335, 1.334, 1.341 | 21.371, 21.553, 21.357, 21.349, 21.357 | 16, 16, 16, 16, 16 |
| Delivered | `base.en` / 40 | .448, .448, .407, .412, .427 | 1.447, 1.451, 1.333, 1.452, 1.342 | 21.385, 21.454, 21.343, 21.327, 21.397 | 15, 15, 15, 15, 15 |
| Delivered | `small.en` / 80 | 1.044, 1.011, 1.045, 1.003, 1.015 | 1.817, 1.813, 1.693, 1.818, 1.697 | 24.079, 24.041, 24.012, 23.853, 23.903 | 14, 15, 15, 15, 14 |
| Delivered | `small.en` / 40 | 1.044, 1.042, 1.018, 1.028, 1.018 | 1.692, 1.697, 1.720, 1.820, 1.844 | 23.892, 23.939, 24.027, 23.979, 23.925 | 15, 15, 15, 15, 14 |

</details>

Across widths, `base.en` ASR/audio ranged 0.487–0.552 → 0.407–0.448; `small.en` ranged 1.054–1.082 → 1.003–1.045. Peak PCM lag ranges in samples were 24,000–29,120 → 19,200–23,040 and 58,240–66,240 → 59,200–62,400, respectively. `base.en` made 34–35 → 33–34 ASR calls per take; `small.en` made 27–28 in both arms. Each continuous take processed all 580,640 input samples and 1,135 VAD frames.

### Isolated trials and controls

Each trial ran the full matrix (41 live takes, 21 matched clip decodes). `base.en` and French passed the runner in every complete arm; the delivered worker also passes the independent `small.en` gate. The runner's overall exit alone is not the stricter issue comparison.

| Trial | Worker change | Decision |
| --- | --- | --- |
| 1 | Size short draft context to available PCM | At 40 columns, `base.en` draft p95 rose 2.3 ms and mean first commit 94.9 ms; `small.en` mean first commit rose 82.7 ms. |
| 2 | Use one shortened context margin for drafts and rollover | `small.en` continuous WER rose from 6.25% to 12.50% at both widths. Both first commits also regressed. |
| 3 | Restore heavy rollover padding, also use it for the light model | Restored `small.en` WER, but `base.en` WER rose from 8.93% to 9.82% at both widths; `small.en` first commit regressed at 40 columns. |
| 4 | Keep heavy rollover padding and reduce light rollover padding | Restored both WERs; `small.en` first commit at 80 columns rose from 24.411 s to 24.701 s. |
| 5 | On trial 4's budget, skip an extra speculative decode within one preview interval of rollover | Improved the five-metric comparison at all four cells, but `small.en` still omitted one spoken repeat. Not deliverable on its own. |
| 6 | On trial 5, use a 4.48 s encoder context and segment timestamps for isolated 2–4 s endpoints on deeper models | Kept: all four continuous cells met the comparison, both live repeats were exact, and all other controls passed. |

- **Recognition:** JFK, short, quiet, paused speech and overload had 0% live WER for both weights in all complete arms. On the 112-word continuous reference, each baseline and delivered take scored `base.en` 8 substitutions + 2 deletions, `small.en` 5 substitutions + 2 deletions, no insertions. Matched clip scored 5 substitutions + 55 deletions (53.57%) and 4 substitutions + 54 deletions (51.79%). Both models captured the final year and no continuous seam added an unspoken repeat. Both separate JFK refinements scored 0%; French `base` returned “Paris.”
- **Deliberate repeat:** `base.en` clip and live retained both occurrences throughout. `small.en` clip and baseline live each omitted one (2/11 words). Two baseline raw previews contained both before a later preview and endpoint omitted one; no rollover or editor reconciliation was involved. Timestamping alone, alternate search and leading silence did not recover it. The delivered `small.en` raw final and editor both returned “But now, but now it doesn't seem to matter very much.” with no extra words. The compact endpoint decodes the full voiced span; it never inserts old draft text.
- **Bytes and delivery:** Every complete arm matched prepared PCM through `done` on 41/41 live takes, with exact ACKs, one feed in flight, correct editor/replay delivery and no auto-send. Delayed-feed catch-up occurred in both, with 3/10 → 3/8 catch-up frames for `base.en`/`small.en`. Silence, rain and immediate stop produced no visible, committed, replayed or sent words and made zero ASR calls in both weights.

<details>
<summary>Continuous final text (ten identical takes per model per arm)</summary>

`base.en`, delivered:

> But now it doesn't seem to matter very much. My uncle was delighted. For myself, Moody and dissatisfied, I appeared almost to expect a glimpse of the ghost of Hamlet. Mr. Morton seemed particularly struck with the account of Waverly's visit to Donald Bean-Lean. Give me my horse and arms, and wait for me here. I will go in quest of this night and dead or alive, I will make him keep his word plited to so great beauty." It was written in the upper Rangatata district of the Canterbury Province as it then was of New Zealand, an appeared at Christchurch in the press newspaper June 13, 1863.

The `base.en` baseline differed in four places: “Donald B. Lean” instead of “Donald Bean-Lean”, “plated” instead of “plited”, lowercase “province”, and “and appeared” instead of “an appeared”. The edit count did not change.

`small.en`, baseline and delivered:

> But now it doesn't seem to matter very much. My uncle was delighted. For myself, moody and dissatisfied, I appeared almost to expect a glimpse of the ghost of Hamlet. Mr. Morton seemed particularly struck with the account of Waverly's visit to Donald Bean Lean. Give me my horse and arms, and wait for me here. I will go in quest of this night and dead or alive I will make him keep his word plighted to so great beauty." It was written in the Upper Rangitata district of the Canterbury Province as it then was of New Zealand and appeared at Christchurch in the press newspaper June 13, 1863.

</details>

### Where the time went

Milliseconds per continuous take, averages over each five-take cell, **baseline → delivered worker**. Native load (including VAD startup probes) and first nonempty final to first actual editor write use paced timing. VAD, encoder, decoder graph, full ASR and rollover use a separate instrumented replay of *each take's own accepted feed ledger*: same frame types, sample ranges and PCM digest, ordered ACKs and exact finish cursor. These replays matched raw paced text and ranges on 41/41 takes in each arm. Decoder graph sums Whisper's decode, batch and prompt counters; it and encoder are inside ASR. Rollover is inclusive; its ASR is also inside full ASR, so these columns must not be added.

| Model / columns | Load | VAD | Encoder | Decoder graph | ASR | Rollover (of which ASR) | Final → editor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `base.en` / 80 | 111 → 107 | 256 → 261 | 8,036 → 6,897 | 6,145 → 5,979 | 15,394 → 14,049 | 1,585 (1,585) → 1,216 (1,215) | 0.26 → 0.29 |
| `base.en` / 40 | 111 → 109 | 256 → 260 | 8,022 → 6,767 | 6,199 → 5,957 | 15,445 → 13,891 | 1,530 (1,530) → 1,250 (1,250) | 0.25 → 0.21 |
| `small.en` / 80 | 264 → 265 | 234 → 240 | 25,536 → 23,018 | 11,318 → 12,376 | 37,797 → 36,389 | 3,656 (3,656) → 3,738 (3,738) | 0.23 → 0.21 |
| `small.en` / 40 | 264 → 269 | 234 → 238 | 25,514 → 23,163 | 11,661 → 12,441 | 38,138 → 36,605 | 3,684 (3,684) → 3,689 (3,689) | 0.23 → 0.29 |

Waiting to reach the 20 s audio boundary and running the rollover decode account for the long wait for the first editor commit; delivery after the native final took less than a millisecond on average. From last PCM to last worker final, the continuous baseline → delivered range was 0.863–1.473 → 0.917–1.095 s for `base.en`, and 3.925–4.943 → 4.023–4.659 s for `small.en`. Last PCM to `done` was 0.869–1.479 → 0.926–1.100 s and 3.932–4.945 → 4.028–4.661 s, respectively. Stop to command return was 0.903–1.507 → 0.959–1.131 s and 3.986–5.002 → 4.074–4.715 s. Peak worker RSS ranged 249,152–250,508 KiB (`base.en`) and 653,400–654,520 KiB (`small.en`) across the two arms.

On the same first 80-column baseline ledger for each weight, the delivered **diagnostic** build reduced encoder time from 7.702 to 6.788 s and full ASR from 15.175 to 14.023 s for `base.en` (34 → 33 ASR calls); for `small.en`, from 25.148 to 21.655 s and 37.322 to 34.485 s (27 → 26 calls). The `small.en` same-ledger repeat endpoint re-decoded the full span in the compact mode and recovered both occurrences. These are workload-controlled replays, not paced acceptance numbers. The instrumented worker hashes (`ba1f47bd6a961096d738b01d8ef65ec1badc0bbd7749d0d3dc611536ddb4e8a6` for stock, `b12f114f7687ebc049ef6069364e88e8484e5a5754783585153a6259ed9da325` for delivery) are separate from the binaries in the timed comparison.

**Default decision:** Keep the existing split. Unconfigured English **live** already uses `base.en`, the only weight whose ASR/audio was below 1 in every continuous take. English **clip** still defaults to `small.en`; it is not constrained by a live preview deadline. Live `small.en` now keeps the repeat and still has lower continuous WER, but did not keep up with continuous speech on this host. No model default or explicit override changed.

## Independent rerun: `base.en` passes during continuous speech

On the four-core i5-7500, `base.en` passed every timed checkpoint while speech was still in progress, with refinement off. Two separate Release builds produced the same worker (SHA-256 `e624c8d1c4594b61367afa30ac8ef60a2c2a89433af38c6bb2a386b9a65a10fe`); both full matrices passed with `base.en`. The decoder now reuses an acoustic boundary for lighter-model draft windows and waits for more speech or agreement before displaying an uncertain suffix. The audio, references, timed scorer and thresholds did not change. The separate final-year check rejects “eighteen sixty four. Three.”

The table and [all 320 visible checkpoints](reference-checkpoints.tsv) are from the independent rerun. The latency is from speech onset to the first correct pair of visible words, not to an endpoint or editor write.

| Model | Columns | Hits out of 16, in run order | Passing runs | First correct draft, median / p95 |
| --- | ---: | --- | ---: | ---: |
| `base.en` | 80 | 16, 16, 16, 16, 16 | 5/5 | 1.459 / 1.480 s |
| `base.en` | 40 | 16, 16, 16, 16, 16 | 5/5 | 1.455 / 1.568 s |
| `small.en` | 80 | 14, 11, 12, 14, 13 | 3/5 | 2.182 / 2.902 s |
| `small.en` | 40 | 13, 13, 13, 14, 12 | 3/5 | 2.172 / 2.293 s |

- **While speaking:** `base.en` spent 0.45–0.61 seconds on ASR per second of continuous audio. The first editor commit came at 21.65–22.64 seconds from capture, well after the first visible draft. `small.en` took 1.07–1.15 seconds of ASR per second of audio and missed 31 checkpoints. Use `base.en` for English feedback on a similar CPU; the `small.en` default has not changed.
- **At stop:** continuous clip → live word error rate was 53.57% → 8.93% for `base.en` and 51.79% → 6.25% for `small.en`. Both captured the final year without a duplicated rollover phrase. JFK, short, quiet and paused speech had 0% live WER for both. Only `base.en` kept the deliberate “but now, but now” repeat. The French control with multilingual `base` returned “Paris.”
- **Audio and delivery:** all 41 live runs matched the input PCM byte for byte and passed the editor delivery checks. Silence, rain and immediate stop produced no visible or committed words and made no ASR calls. These are comparisons against matched clip decoding on recorded speech, not measurements of a physical mic, legacy SDL capture or an accelerator.

The merged-checkout verification (`e7d80a3`, same worker SHA-256) also passed with `base.en`: 159/160 relevant checkpoints, with one isolated miss at 40 columns and no consecutive misses. All ten runs passed. Median/p95 latency to the first correct visible pair was 1.457/1.467 s at 80 columns and 1.455/1.460 s at 40. `small.en` passed only 4/5 and 2/5 runs respectively. This confirms the run-level result, not that every displayed word or every checkpoint was correct.

## Before the acoustic-window correction: live drafts still failed during speech

The earlier merged worker (`437fb87`, worker SHA-256 `32293e554d87e53a4622435e7e4e282d83238d00149a0917a8f79bea90b378ef`) was tested on the same four-core i5-7500 with the unchanged corpus and thresholds. No model passed all five sustained-draft runs at both widths. With `base.en`, 5/5 passed at 80 columns and 3/5 at 40; with `small.en`, 3/5 and 2/5 passed. In the first narrow `base.en` run the visible endings “way-release visit to Donald” and “Give me my horse an arm.” both scored 0.67 tail precision, at 16.27 and 18.27 seconds. In the second wide `small.en` run, the drafts were stale at 24.27 and 26.27 seconds. These failures start in decoder output, not in audio capture or editor delivery.

First-correct-draft median/p95 stayed below 3/5 seconds at both widths. Continuous clip → live final WER was 53.57% → 8.93% (`base.en`) and 51.79% → 6.25% (`small.en`). Both now transcribe the JFK and mid-phrase pause controls with 0% final WER; no rollover duplicated a boundary phrase. The smaller weight preserved the deliberate repetition; `small.en` omitted it in both clip and live. All 41 live runs preserved the matched PCM and met the delivery checks; silence and recorded noise produced no words or ASR calls. These improvements do not fix sustained draft relevance. This was paced public audio, not a microphone or matched legacy SDL run.

## Earlier merged-checkout recheck: final year formatting

Rebuilt the CPU worker from `57178a0` and reran the full matrix with the fixture accepting either `1863` or `eighteen sixty three` **only** for the continuous final keyword check. Both forms require the same ordered onset `but now it`. The scorer regression rejects a missing, wrong or out-of-order year and a missing onset. The PCM, timed word reference, visible-relevance scorer and WER calculation and thresholds are unchanged.

All 20 continuous finals passed the corrected keyword check, ending in `June 13, 1863`. Continuous final WER was 8.93% for `base.en` and 6.25% for `small.en`, and both had 0% JFK live WER. Neither passed the combined gate. At 80/40 columns, visible relevance passed 3/5 and 4/5 for `base.en` and 0/5 and 0/5 for `small.en` on this rerun; the four-CPU host was contended (load average 12.60 during the matrix). Both still failed the independent mid-phrase pause keyword check (`seem` became `Seemed`/`seemed`). Accepting equivalent final-year formatting does not fix those recognition or freshness failures.

## Original reference run: host and build

The historical results below were measured 2026-11-25 at Micme `561701a`, before the decoder repairs and the final-year check correction. The archived [runs.jsonl](runs.jsonl) is unchanged.

Linux x86_64 `7.0.0-44-generic`, Intel Core i5-7500 at 3.40 GHz, four logical/available CPUs, 14.7 GiB RAM, no cgroup CPU quota, Node v24.22.3, FFmpeg 6.1.1. Both Release binaries use whisper.cpp `96ec4d9823e9d0211944172da35f9f29134af990` (v1.9.6 pin), CMake 3.31.10 and GCC 13.3.0. Native ggml CPU and OpenMP enabled; BLAS, CUDA, Vulkan and Metal disabled. Clip explicitly uses four CPU threads; the worker uses four for Whisper and one for Silero. The worker uses greedy `best_of=1`, no temperature fallback, no ASR context carry, an audio-dependent encoder window, 512-sample Silero frames, two-frame onset, 0.5/0.35 VAD thresholds, 500 ms release and 20 s rollover. Translation off in every run (`en` for English, `fr` for French).

| Input | Bytes | SHA-256 |
| --- | ---: | --- |
| `micme-live` | 2,569,296 | `3e7bba0fd12801fff3b31062effac9a3c62289c9a51c009e4fcc2c9d19543446` |
| `whisper-cli` | 3,297,536 | `c0736c2b453f0c060b4f635fa7684e6bbe7ffaa8693ff65b4670fbabe4cca7a0` |
| `ggml-base.en.bin` | 147,964,211 | `a03779c86df3323075f5e796cb2ce5029f00ec8869eee3fdfb897afe36c6d002` |
| `ggml-small.en.bin` | 487,614,201 | `c6138d6d58ecc8322097e0f987c32f1be8bb0a18532a3f88f734d1bbf9c41e5d` |
| `ggml-base.bin` (French control only) | 147,951,465 | `60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe` |
| `ggml-silero-v5.1.2.bin` | 885,098 | `29940d98d42b91fbd05ce489f3ecf7c72f0a42f027e4875919a28fb4c04ea2cf` |

The input is a paced, growing WAV from fixed public audio, not a physical microphone. For the continuous case, the clip receives the exact same 580,640 samples as the worker; the timed speech has a 270 ms onset and lasts 35.000 s. The corpus provenance, edit operations, and how to recreate it are in the [recipe](README.md#corpus-attribution-and-frozen-reference). Each activation loads a new worker/model. The kernel page cache was not cleared; `loadMs` measures the native load, not a cold-disk benchmark.

## Original measured outcome: neither English configuration passed

The reference run exited **1**, with 20 timed continuous runs, 18 other English runs, two separate refinement runs, and one French run. Neither model met the combined native gates. Both passed first-correct-preview latency and showed multiple changing, relevant prefixes before any final. Neither passed the independent sustained visible-relevance gate. There was no capture/ACK, editor delivery, silence or synthetic-overload coverage failure. A second full matrix reproduced the pilot's decisive `base.en` JFK failure and `small.en` freshness failure without changing the corpus or numeric gates. Rollover ownership was checked on the recorded raw finals.

### Visible relevance and responsiveness (separate gates)

Each run has 16 checkpoints. A run with 13/16 hits can still fail if two misses are consecutive. In [runs.jsonl](runs.jsonl) each run records all displayed lines actually sampled, their reference boundary and the full/tail precision and freshness scores (320 checkpoints in all), alongside the actual first two-word latency and timestamped raw worker events.

| Weight / width | Hits out of 16 in run order | Runs passing relevance (need 5/5) | First correct preview, seconds in run order | Median / p95 (need ≤3 / ≤5 s) |
| --- | --- | ---: | --- | ---: |
| `base.en`, 80 | 16, 10, 15, 15, 10 | 3/5 | 1.349, 1.458, 1.451, 1.332, 1.332 | 1.349 / 1.458 |
| `base.en`, 40 | 13, 8, 14, 15, 14 | 3/5 | 1.583, 1.452, 1.945, 1.331, 1.688 | 1.583 / 1.945 |
| `small.en`, 80 | 10, 10, 11, 8, 6 | 0/5 | 1.838, 1.818, 1.820, 1.808, 1.925 | 1.820 / 1.925 |
| `small.en`, 40 | 13, 8, 11, 11, 9 | 0/5 | 1.809, 2.774, 1.807, 1.814, 1.817 | 1.814 / 2.774 |

Example checkpoint output (full timeline in the record):

```bash
jq -r 'select(.kind=="live" and .model=="small.en" and .case=="continuous" and .width==80 and .repeat==1) |
  .visibleRelevance.checkpoints[] | [.atMs, .lastSpoken.word, .visible, .precision, .tailPrecision, .recentTailMatch, .pass] | @tsv' test/live-native/runs.jsonl
```

### Final recognition and controls

Numbers are WER in percent, **clip → live**, unless marked as words/presence. The raw text, reference and edit counts are saved, not inferred from draft scores. The matched clip baseline is useful, not an oracle: it dropped a long stretch of the stitched continuous source with both weights.

| Case | `base.en` | `small.en` |
| --- | --- | --- |
| JFK | 0 → **331.82** (2 substitutions, 71 insertions) | 0 → 0 |
| Continuous | 53.57 → 9.82, identical final WER across 10 runs | 51.79 → 10.71, identical final WER across 10 runs; all 10 repeat a phrase at rollover |
| Real “Thank you”; −18 dB speech | 0 → 0 on both | 0 → 0 on both |
| Mid-phrase pause | 0 → 11.11 (`seem` → `Seemed`, continuation and tail present) | 0 → 0 |
| Real words repeated by editing the source | 0 → 0; both “but now” pairs kept | 18.18 → 18.18; both modes omit the first pair |
| 10 s digital silence | Clip `you`; live no visible, committed, replayed or sent words; 0 ASR calls | Same |
| 10 s recorded rain/transient | Clip `(water splashing) (water splashing)`; live no words or ASR calls | Clip `[applause]`; live no words or ASR calls |
| Immediate stop (320 samples) | Neither writes words; 0 live ASR calls | Same |
| Delayed first feed (JFK) | 0 → 331.82; all PCM preserved | 0 → 0; all PCM preserved |

Both live continuous transcripts reached the date at the end (rendered `June 13, 1863`); digit rendering differs from the predeclared literal keyword sequence `eighteen sixty three` and is not evidence of a lost tail. The historical record retains the original literal keyword gate; the merged-checkout recheck above isolates the equivalent numeric form. Supplemental French with multilingual `base` and `fr` gave clip `Marie.` (100% WER), live `Paris` (0%); this is one same-language control, not general multilingual evidence. Optional JFK refinement reached 0% WER for both, with 3.25 s (`base.en`) or 6.52 s (`small.en`) stop-to-return wall time. It does not repair text already shown or committed during streaming.

### Coverage, load and stop latency

Every run matched the baseline PCM SHA-256 and exact sample count, including the partial last block. `ready` reported one ASR and one VAD load; the wire ledger never had more than one unacknowledged request. The continuous case scanned 1,135 VAD frames per run. The 2.4 s artificially delayed first feed provoked 4/3 catch-up feeds (`base.en`/`small.en`) and peak sample lag of 38,400/38,720, yet both cleanly acknowledged and finalized all 176,000 samples. Continuous recorder pacing delay never exceeded 33.3 ms in the reference runs.

| Continuous, both widths | `base.en` | `small.en` |
| --- | ---: | ---: |
| Native model load (ms); command to activation (ms) | 109.6–130.0; 300.2–365.9 | 265.6–303.2; 453.0–557.3 |
| First editor commit after capture start | 21.82–29.02 s | 24.48–29.51 s |
| Last PCM → worker done; stop → command return | 0.62–2.68 s; 0.65–2.74 s | 2.95–21.70 s; 2.99–21.76 s |
| ASR calls; ASR wall time / audio time (aim <1) | 14–35; 0.70–0.98 | 12–19; 1.01–1.52 |
| Peak coverage lag; peak observed worker RSS | 142,080 samples (8.88 s); 236 MiB | 147,840 samples (9.24 s); 627 MiB |
| Matched clip wall time including load, continuous / JFK | 4.24 / 1.51 s | 12.56 / 4.82 s |

### First divergences and repair owner

1. **`base.en` JFK changes valid speech to repeated nonsense inside the native decoder.** In the reference run the first irrevocable divergence was a raw Worker v1 `final` at 6,202.59 ms for samples `[49248, 72320)`: 73 standalone `S` tokens in place of “ask not.” The matched clip transcript is exact. The final sample count and payload digest match, and those tokens were present before the UI or editor handled the text. This also reproduces under synthetic overload. Task 2 (the resident decoder in `native/live/decoder.cpp`) owns endpoint recognition/selection; inspect the gated span and decoding parameters rather than changing clipping or treating its final as acceptable. The measurements do not isolate which parameter causes the degeneration.
2. **`small.en` gets behind the speaker despite a good first draft.** In continuous 80-column run 1, the 18,927.88 ms preview-enabled feed was not acknowledged until 22,834.57 ms. The raw result covered samples only through 302,592 (18.912 s audio), and the widget showed that result at 22,930.07 ms. At the 22,270 and 24,270 ms checkpoints the visible tail had no recent match, even with ordered precision around 0.91 and 1.00. This puts the first sustained freshness failure before rendering, in Worker v1 decode scheduling/cost. Task 2 owns bounding preview latency while keeping complete PCM; do not remove the post-clipping freshness gate or count first latency/final WER as a substitute.
3. **`small.en` also repeats text across the continuous rollover.** The first final ends “wait for me here. I will go in”; the next one starts “here, I will go in quest…”. That five-word sequence occurs once in the reference, yet the adjacent raw worker finals both own it in 10/10 runs. Task 2 owns the rollover/timestamp repair; do not remove genuine spoken repetitions such as the separate “but now, but now” control.

`base.en` is faster and uses less memory, but its endpoint failure rules out a default switch. `small.en` gives an exact JFK final but cannot keep the draft on recent speech on this CPU. Keep the model default unchanged, repair native recognition, preview pacing and rollover ownership, and repeat the same matrices and thresholds before claiming usable streaming. Clip mode is an interim option if live feedback is not needed; these results do not make its output uniformly reliable either.

## Executed legacy regressions (stdout replay, not matched SDL audio)

Ran [legacy-replay.mjs](legacy-replay.mjs) against baseline `f31e3680215b1f10fd262f1ed4db58324b866404` using the real legacy extension, parser, owned-process stop, and `/micme last`. The fake `whisper-stream` emits exact upstream-style line clears (`ESC[2K CR`, 100 spaces, `ESC[2K CR`), with no ASR. [Raw frames and outcomes](legacy-runs.jsonl) record the bytes, classifications, editor writes and replay. The expected baseline observations were confirmed in all five cases; two violate the desired behavior.

| Fixture | Legacy behavior before stop | Legacy editor and saved result at stop |
| --- | --- | --- |
| One group: “The ocean is blue” → “Please open system settings” | Disjoint revision classified as `incremental`; the discarded first guess is already in the editor | `The ocean is blue Please open system settings` — four inserted words vs the intended final |
| ANSI-only silence on an empty stream | Cleared terminal line classified as `ignored` | Empty; nothing saved or sent |
| Literal `[BLANK_AUDIO]` on an empty stream | Classified as `reset` | Empty; nothing saved or sent |
| “The ocean is blue” then ANSI-only silence | Empty redraw is `ignored`; the four-word candidate survives without an editor write | `The ocean is blue`; stop promotes the guess and `/micme last` pastes it |
| “The ocean is blue” then literal `[BLANK_AUDIO]` | Literal sentinel resets the pending candidate | Empty; nothing saved or sent |

This confirms the difference between an empty ANSI redraw and a literal sentinel at the parser/lifecycle boundary. It does not reproduce model output on the original SDL audio path. The current Worker v1 path does not parse either legacy frame; its silence, short-speech and during-speech controls are measured separately above.

## Boundaries of the evidence

- Deterministic scorer tests check a growing correct prefix with eleven unrelated trailing words (fails despite 2 s first preview and perfect final), a tolerated isolated correction, no look-ahead, optimal-tail freshness, visible progress through clipping, and word error accounting. These are not recognition measurements.
- The timed matrix drives Micme lifecycle, POSIX verified live capture, resolver, real worker, and post-clipping Pi view. The widget observer does not replace ASR or use screen scrape timing.
- Journey: `pi -e .` (Pi 1.6.0) — with an existing editor prompt, started a public WAV replay with Alt+M and saw `Live: But now it doesn't…` grow before a pause. Resized from 80 to 40 columns, saw narrower drafts and resumed JFK words, stopped and saw the draft clear, then cleared the editor and recovered the saved text with `/micme last` (visible on the next cursor movement). The replay also showed the repeated JFK tokens; no provider login or submission was required. This is an interaction check, not another timing sample.
- No physical mic was available to this process (Pulse could not list sources; ALSA exposed no capture source and `hw:0,0` failed to open). No private audio was recorded. No matched legacy SDL/loopback run, native Windows run or hardware-accelerated benchmark. The legacy parser replay measures text handling, not recognition on the original SDL audio. These numbers are matched **current live vs current clip**, not before/after legacy benchmarks.
