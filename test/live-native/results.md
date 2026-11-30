# Native dictation: reference-host result

See the [replay procedure](README.md) and the [gate definitions](../../docs/specs/local-dictation-hardening.md#proof).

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

## Issue #168: same-host CPU comparison (2026-11-30)

Both English live models used less ASR time and delivered the first correct draft and first confirmed edit sooner in all four model/width cells. Final continuous WER was unchanged. The [H2 follow-up](#earlier-confirmation-follow-up-h2) evaluated three earlier-confirmation policies against the same frozen main; none preserved both the paced results and the native contracts. The original scored worker below remains the shipped policy.

### Host, build and input identities

Both legs ran the [pinned CPU build and paced public-audio replay](README.md#run-and-replay) on Ubuntu Linux x86-64 (`7.0.0-44-generic`), Intel Core i5-7500 @ 3.40 GHz (four physical cores, four threads available, affinity `0–3`, no CPU quota), Intel `powersave`, no accelerator. Node v24.22.3, FFmpeg 6.1.1-3ubuntu5, GCC/G++ 13.3.0 and CMake 3.31.10. Both the worker and the shared `whisper-cli` used Release `-O3 -DNDEBUG`, native CPU instructions and OpenMP; CUDA, Metal, HIP and BLAS were off. whisper.cpp was pinned to `96ec4d9823e9d0211944172da35f9f29134af990` (archive SHA-256 `4d46e659151f31535b3947e322a58b0c604d3cbe93dfb284294e989a19d25ad7`). Both worker protocol probes returned `1` plus newline.

| Leg | Scored window (UTC) | Micme product source | One-minute load before / peak sampled during |
| --- | --- | --- | ---: |
| Frozen current main | 08:33–08:51 | `5cd6d4289e9b522859b007cdc2e5f1d1a56dec55` (workflow `origin/main`) | 1.30 / 5.23 |
| Independent final rebuild and rerun | 12:32–12:49 | Same main plus the retained decoder change, subsequently recorded in `860de04f513e6a38ef02d6e49cae59d91af74de3` | 2.11 / 3.89 |

Each run launched a fresh worker, with no forced cold page-cache flush; hashing and clip replay could warm file pages. The matrices ran serially, with ordinary host processes left running and no competing build or inference observed in the occupancy samples. Scored runs used the same empty-session adapter (`sessionManager.getEntries() → []`) in the evaluator's Pi context double so device-panel restore could read session history. Capture, worker inference, widget clipping and delivery used the actual product path in each leg. The adapter does not change the product, corpus, references, scorer or thresholds.

Both legs pinned explicit model paths. Live input was mono 16 kHz signed 16-bit PCM; Whisper used four CPU threads, greedy `best_of=1`, no temperature fallback, and passive OpenMP waits. Silero v5.1.2 used one CPU thread and 512-sample frames, with two onset frames at ≥0.50, sustain at ≥0.35, 250 ms preroll, 500 ms release and 200 ms tail. English was same-language `en`, with a separate same-language `fr` control and no translation. Refinement was off except for the two separately reported JFK checks. Matched clip used the same weights/audio and four CPU threads, no VAD, and was not substituted for live output.

| Identity | Leg | SHA-256 |
| --- | --- | --- |
| Scored `micme-live` | Baseline | `dc3370c0535ded04612da5c08895a7a373a4a71d979da40a619f3979c01b003c` |
| Scored `micme-live` | Final (byte-identical to trial 10) | `587e581e6da4d6155be1f025974559567bc0d1ddc66c5da9b980405021f8c608` |
| `native/live/decoder.cpp` | Baseline | `a0cf0b44141875257abeb491bfda2201c655ba6ac1773cf78cf4904376d7ee3e` |
| `native/live/decoder.cpp` | Final | `a8f88bda55cefa2a4ae8d42f04dcb2bf0a954b248ec84dfff00e2a727cbfe86e` |
| `whisper-cli` | Both | `f210b9e8450c90e901add2a44d227151e15b482717e397bf14a4b20530b2b4fe` |
| `ggml-base.en.bin` | Both | `a03779c86df3323075f5e796cb2ce5029f00ec8869eee3fdfb897afe36c6d002` |
| `ggml-small.en.bin` | Both | `c6138d6d58ecc8322097e0f987c32f1be8bb0a18532a3f88f734d1bbf9c41e5d` |
| `ggml-base.bin` (French) | Both | `60ed5bc3dd14eea856493d334349b405782ddcaf0028d4b5df4088345fba2efe` |
| `ggml-silero-v5.1.2.bin` | Both | `29940d98d42b91fbd05ce489f3ecf7c72f0a42f027e4875919a28fb4c04ea2cf` |
| Prepared continuous PCM (580,640 samples) | Both | `ff58760aeeeb52e6a61a850e9934207a7a4b4667f1a4e7255ad773efd8978bc7` |
| Scored `results.json` | Baseline | `7183d7fb9512639edc55f3cb2bb604c4da4f14cd246649c1d3211d889715ce35` |
| Scored `results.json` | Final | `5103977fe7cc6458cd01693530953edbb9d61b02bfa152c36fe8640cc70b5234` |

### Continuous speech: all five runs per cell

Each row compares all five unrefined runs of the 36.29 s continuous case for that model and terminal width. ASR/audio is the mean of native ASR time divided by input duration, not elapsed dictation time. Draft latency runs from speech onset to the first correct visible pair; p50 and p95 use nearest ranks 3 and 5. First edit is the mean from capture start to the first nonempty confirmed editor write. Final WER pools substitutions, deletions and insertions over 560 reference words per cell. Deltas are final minus baseline at stored precision, then rounded for display (WER delta in percentage points).

| Model | Columns | Mean ASR s/audio s | Draft p50 (ms) | Draft p95 (ms) | Mean first edit (ms) | Final WER (%) | Relevance runs / 5 | Misses / 80 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `base.en` | 80 | 0.490531 → 0.415876 (−0.074656) | 1458.281 → 1343.998 (−114.282) | 1567.805 → 1454.017 (−113.788) | 21825.520 → 21365.804 (−459.716) | 8.929 → 8.929 (0) | 5 → 5 (0) | 0 → 0 (0) |
| `base.en` | 40 | 0.488753 → 0.423659 (−0.065094) | 1455.086 → 1338.580 (−116.506) | 1580.317 → 1449.801 (−130.516) | 21993.978 → 21357.558 (−636.420) | 8.929 → 8.929 (0) | 5 → 5 (0) | 0 → 5 (+5) |
| `small.en` | 80 | 1.061053 → 0.987741 (−0.073312) | 2171.154 → 1809.635 (−361.519) | 2178.642 → 1820.132 (−358.510) | 24276.296 → 23918.148 (−358.148) | 6.250 → 6.250 (0) | 1 → 5 (+4) | 16 → 8 (−8) |
| `small.en` | 40 | 1.073521 → 0.983608 (−0.089912) | 2177.153 → 1695.448 (−481.705) | 2416.798 → 1813.903 (−602.895) | 24385.496 → 24019.658 (−365.838) | 6.250 → 6.250 (0) | 3 → 5 (+2) | 14 → 10 (−4) |

The issue's floor passes without rounding or tolerance: at least one strict gain per model, no worse declared metric in any cell, and no loss of a previously passing gate. Miss counts diagnose the run-level relevance gate; they are not a separate floor metric. In particular, the five new `base.en`/40 misses are one isolated miss per take, not five failed runs. `base.en` is below 1 ASR s/audio s in all ten takes; `small.en` improves from zero to nine of ten. Its final 80-column range is 0.977624–1.004980 and 40-column range is 0.971988–0.995284.

A separate same-host rerun of both legs also met the four-cell floor, but not every `small.en` result repeated: relevance improved from 3/5 to 4/5 at 80 columns and from 1/5 to 5/5 at 40, and seven of ten final takes used less than one ASR second per audio second. Both models retained the spoken repeat. The rerun is not pooled with the scored comparison.

Below, values are in recorded run order. Each take had 16 checkpoints and 112 reference words. Per-take final substitutions/deletions/insertions in both legs and both widths were 8/2/0 for `base.en` (50/560 edits per cell) and 5/2/0 for `small.en` (35/560). Asterisks mark takes that failed relevance.

| Model | Columns | Leg | ASR s/audio s | First correct draft (ms) | First edit (ms) | Misses / 16 |
| --- | ---: | --- | --- | --- | --- | --- |
| `base.en` | 80 | Baseline | 0.492133, 0.465951, 0.482903, 0.511301, 0.500368 | 1471.42, 1453.09, 1458.28, 1446.40, 1567.80 | 21758.64, 21805.85, 21665.35, 21940.06, 21957.70 | 0, 0, 0, 0, 0 |
| `base.en` | 80 | Final | 0.409115, 0.411884, 0.416457, 0.424068, 0.417854 | 1344.00, 1333.37, 1454.02, 1336.98, 1452.98 | 21354.35, 21386.55, 21328.10, 21358.58, 21401.44 | 0, 0, 0, 0, 0 |
| `base.en` | 40 | Baseline | 0.487198, 0.494938, 0.496822, 0.470330, 0.494475 | 1459.68, 1455.09, 1453.33, 1580.32, 1448.50 | 21781.86, 21869.51, 22489.19, 22058.21, 21771.12 | 0, 0, 0, 0, 0 |
| `base.en` | 40 | Final | 0.426450, 0.412734, 0.423185, 0.412392, 0.443533 | 1449.55, 1449.80, 1337.81, 1328.47, 1338.58 | 21322.49, 21314.20, 21369.41, 21358.71, 21422.98 | 1, 1, 1, 1, 1 |
| `small.en` | 80 | Baseline | 1.058599, 1.051939, 1.081549, 1.059446, 1.053733 | 2171.15, 2175.75, 2178.64, 2051.68, 2169.99 | 24332.97, 23863.90, 23959.03, 24485.26, 24740.32 | 2, 3\*, 3\*, 5\*, 3\* |
| `small.en` | 80 | Final | 1.004980, 0.981769, 0.992948, 0.977624, 0.981387 | 1706.48, 1820.13, 1809.64, 1696.67, 1817.95 | 23912.95, 23852.34, 23945.43, 23977.85, 23902.17 | 1, 1, 3, 2, 1 |
| `small.en` | 40 | Baseline | 1.069841, 1.060366, 1.090109, 1.081066, 1.066222 | 2416.80, 2171.62, 2175.99, 2294.79, 2177.15 | 24741.11, 24579.38, 24037.62, 24616.41, 23952.96 | 3, 3\*, 5\*, 2, 1 |
| `small.en` | 40 | Final | 0.982698, 0.995284, 0.971988, 0.984281, 0.983790 | 1695.68, 1695.28, 1687.30, 1695.45, 1813.90 | 23983.18, 23942.52, 23841.15, 24516.96, 23814.48 | 1, 3, 2, 2, 2 |

### Recognition and delivery controls

| Check | Baseline → final |
| --- | --- |
| Unrefined JFK, short, quiet and pause | 0% live WER in all eight controls in each leg. |
| Silence, rain and immediate stop | All six controls in each leg produced zero words and zero live ASR calls: no visible draft, editor commit, replay or send. |
| Overload | Both English overloads caught up with exact PCM and 0% live WER in both legs. |
| Refinement and French | Both refined JFK controls remained at 0% WER; multilingual `base` returned “Paris” in same-language French. None enters the four-cell comparison. |
| Continuous recognition | All 20 runs in each leg kept the ordered onset and exact terminal year, with no extra boundary repetition. All had multiple advancing correct drafts. |
| Audio and delivery | 41/41 live operations in each leg: capture started and closed, worker ready with one ASR and one VAD load, one feed in flight with exact ACKs, matching captured/fed/done sample counts and byte-identical PCM, clean done/exit, confirmed editor writes and `/micme last` replay for speech, no sends. |
| Combined English gate | `base.en` only → both English weights. Both invocations exited 0; baseline `small.en` misses were not failed activations. All 21 matched clip transcripts and word-error counts were unchanged, not their timings. |

On the repeat control, `base.en` had 0/11 edits in both legs. On the same `[1120, 60544)` sample span, `small.en`'s only raw final changed from “But now, it doesn't seem to matter very much.” (2 deletions/11) to “But now, but now it doesn't seem to matter very much.” (0/11). The omission was already present in baseline inference, before ownership, editor delivery or replay. The final worker, editor and replay preserve both pairs; no draft was promoted to fix the text. The matched `small.en` clip still loses one pair (2/11).

Continuous WER did not improve: the first word edit (`mister` → `Mr.`) and a later `knight` → `night` occur in raw inference before delivery. The first base rollover changed `Donald B. Lean` to `Donald Bean-Lean`, but other substitutions changed too (including `and` → `an`); the net edit count stayed at 10/112 for base and 7/112 for small. The independent year keyword check still passes; its allowed renderings do not change WER scoring.

### Where the time went

A separate instrumented CPU build replayed each scored run's exact PCM and ordered feed/finish ledger (including catch-up frames). For both legs, all 41 replays matched event order, sample spans, emitted text, ACKs and ASR/VAD call counts. The scored capture, widget and editor clocks were not replaced with probe timings. The diagnostic worker SHA-256 was `60ec740eb7b0db8f2e4ea3607c7934749c325834142ab9e9b7b1ed9350dedfa7` for baseline and `e146b38f492ad80733dbc5c78a76d01ca8ee306c0d57e840888e35103cdc1a71` for final.

| Stage | Baseline → final, summed across the matrix | Measured interval |
| --- | ---: | --- |
| Model load | 7.428 → 7.372 s | Scored worker setup through `ready`, including startup probes, not command activation. |
| VAD | 13.872 → 15.073 s | Silero graph on captured PCM only; setup/framing separately 1.512 → 1.828 s. |
| Encoder | 428.428 → 360.889 s | Native encoder wall time across Whisper calls. |
| Decoder | 183.533 → 177.548 s | Native single-token, batched and prompt decode intervals; mel, sampling and other ASR separately 31.005 → 31.246 s. |
| Rollover | 52.727 → 49.923 s | Inclusive `cut_span` time; only 2.446 → 3.376 ms outside ASR. |
| Editor delivery | 9.020 → 8.770 ms | First nonempty wire final → matching first editor mutation; 35 measured rows, six no-write controls not applicable. |

These are sums of measured wall intervals, not CPU-seconds or a single critical path. Excluding overlap, the total was 665.789 → 593.969 s; do not add inclusive rollover to ASR or treat the 20 s audio horizon as compute. Preview ASR fell from 454.948 s/604 calls to 400.264 s/633 calls, led by preview encoding (286.034 → 236.378 s) even with more calls. Rollover ASR fell from 52.725 to 49.919 s (20 calls in each leg); endpoint ASR fell from 135.293 to 119.500 s (55 calls in each leg). On the same repeat PCM, the isolated `small.en` endpoint dropped from 3.469 to 0.626 s in the diagnostic replay. Stock ASR residual, Silero graph, load and VAD framing/setup were only 4.66%, 2.08%, 1.12% and 0.23% of exclusive measured time respectively; the VAD and activation policies were left alone.

- **First draft:** the first preview feed still arrived about 1.384–1.427 s from capture start. Its native inference fell from 234–368 to 159–207 ms for base and from 894–1007 to 509–618 ms for small. In the final scored runs, correct raw partial → matching widget write took 3.381–116.169 ms; the existing 120 ms widget update path was not changed.
- **First confirmed edit:** the rollover still became eligible at sample 321,536 (20.096 s nominal audio). The feed triggering the first nonempty final arrived at 20.104–20.125 s for base and 20.110–20.137 s for small, versus baseline maxima of 20.444 and 20.914 s. Feed → native final took 1.195–1.306 s (base) and 3.678–4.407 s (small); final → editor took 0.179–0.422 ms and 0.197–0.267 ms. For example, the slowest final `small.en`/40 take fed through sample 321,600 at 20.110 s, emitted `[1120, 303520)` at 24.517 s, and wrote it 0.233 ms later. All final base edits came at 21.314–21.423 s, below the historical 21.65 s lower edge. The small means improved at both widths, but those measurements did not move the confirmation horizon. The dominant wait is for audio and native confirmation, not editor delivery; see the [earlier-cut follow-up](#earlier-confirmation-follow-up-h2).

### Isolated trials and remaining gaps

The worker scored above fits encoder context to the PCM in rolling windows. It uses a bounded 5 s preview window for deeper encoders and keeps the established 8 s acoustic lookback and anchor for lighter ones. It skips an ordinary speculative pass in the final preview interval before rollover, which can supply its own next draft. For unprompted, untranslated, nonoverlapping 2–4 s endpoints on deeper encoders, it enables segment timestamps with a compact context (224 encoder positions) while decoding the entire original span. It does not change capture, seam ownership, or the widget/editor path.

Each numbered trial ran the full paced matrix; failed variants were discarded before the next retained change. The prefix identifies the scored worker within this trial series.

| Trial / worker SHA-256 prefix | Isolated change | Result |
| --- | --- | --- |
| 1 / `1ddb20fe768d` | Reduce padding only in previews | Rejected: both base ASR/audio means and first edits worsened. Small relevance was 5/5 at 80 and 4/5 at 40, but all ten small takes still exceeded 1. |
| 2 / `126878d79c64` | More aggressive PCM-sized rolling context, stock lookback | Rejected: earlier drafts but late previews delayed the small/80 confirmed feed; mean first edit 24.589 s vs 24.276 s frozen. |
| 3 / `255b7a9e9fdb` | Prioritize rollover over the last ordinary preview on stock | Rejected: first edit improved in all four cells, but small/80 ASR/audio and both first-draft ranks worsened. |
| 4 / `5aa300ba3b0c` | Fit bounded 5 s/6 s speculative PCM plus padding | Rejected: earlier drafts, but base/80 mean first edit worsened by 22 ms. |
| 5 / `3afc5b866897` | Size both draft and confirmed rolling contexts to PCM | Rejected despite clearing the four-cell metric floor: the shortened light-model lookback failed the unchanged stable acoustic-anchor contract. |
| 6 / `e81ee5a77ac6` | Restore the 8 s light-model lookback in the sizing policy | Retained: floor and acoustic-anchor contract pass; four small takes still exceeded 1 and small still lost the repeat. |
| 7 / `caa693b06019` | Shorter right context for timed, overlapping endpoints on trial 6 | Rejected: all ten small takes under 1, but `Rangitata` → `Rangitada` added one error per take (6.25% → 7.14% at both widths) and did not fix the targeted base errors. |
| 8 / `e4241d98f37c` | Compact timestamped isolated endpoints on trial 6 | Reverted even though both live repeats were correct: small/80 mean first edit was 54 ms above the freeze. |
| 9 / `4675af6add7d` | Reserve the final ordinary preview interval for rollover on trial 6 | Retained: 20/20 below 1 and four-cell floor held; small still lost the repeat. |
| 10 / `587e581e6da4` | Reapply trial 8's endpoint fix on trial 9 | Both repeats correct, floor and controls pass; small/80 relevance was 4/5 and one take was ≥1. The independently rebuilt identical worker was rerun in full for the final rows above, not scored with trial 10's data. |
| 11 / `1a1ef51eb730` | Try a 12 s first rollover on the retained worker; otherwise use the ordinary rollover policy | Rejected: reduced the mean draft-to-edit gap by 8.2–9.0 s vs retained, but WER rose in every cell and `small.en`/40 relevance fell from 5/5 to 4/5. |
| 12 / `7fc74e120a6d` | Confirm a timed prefix at roughly 8 s without moving the ordinary rollover or trimming its input | Rejected: an early final in 10/10 base but only 3/10 small takes; those three lost words at the new seam, and `small.en`/40 relevance fell to 3/5. |
| 13 / `438c21a2d17f` | Use a sentence-ending cut anchor and reserve the preview interval before the first confirmation | Rejected: all 20 first finals moved earlier with unchanged WER and 5/5 relevance per cell, but the unchanged native brief-pause/acoustic-anchor contract failed. |

The final `small.en`/80 run at 1.004980 still misses the every-take compute aim; trial 7 shows why the faster endpoint alternative was not retained. Small missed 18 of 160 checkpoints vs 30 of 160 on the freeze. For example, at 8.270 s in final small/80 take 3, captured PCM was ACKed through sample 124,160 but the most recent native partial only reached 108,032. Other misses fall around rollover and late previews. In final base/40, all five misses were at 16.270 s: the raw partial already said `way-release` and the clipped line had 4/6 precision despite a recent match. These are native draft availability and lexical errors, not an editor regression or a claim that every relevant run has perfect drafts. Continuous WER remains a separate recognition gap; the faster trial 7 endpoint traded away accuracy, and no text or scoring was rewritten to compensate.

For audit, identify a take by model, case, columns, repeat ordinal within that width and refinement setting. The scored JSONs identified above carry exact scores, clip results and capture/wire trace references. The six timings per run in `stages.tsv` and the native replay ledgers support the stage totals; `continuous-causes.jsonl` pairs each first draft, miss, first nonempty final and first edit. The numbered trial records retain their build, full JSON, traces and rejection/retention decision. The older `runs.jsonl` and `reference-checkpoints.tsv` are historical, not raw data for this comparison.

### Earlier confirmation follow-up (H2)

The target is to shorten the wait **after the first correct visible draft** in each model/width cell, without regressing continuous WER, relevance, or the controls, and without slowing drafts versus frozen main. The historical 21.65 s capture-to-commit threshold does not measure that wait. For each take, subtract the capture-relative first correct widget-write time (`firstCorrectMs` + 270 ms speech onset) from the first nonempty confirmed editor-write time (`firstCommitMs`). Take the mean and range of those five paired differences per cell, not the difference between independently ranked latencies. Keep the original capture-to-commit statistic and the four-cell floor as separate checks.

| Model | Columns | Frozen gap (s) | Original retained gap (s) | Trial 11 gap (s) | Trial 12 gap (s) | Trial 13 gap (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `base.en` | 80 | 20.076 (19.937–20.224) | 19.712 (19.604–19.783) | 11.517 (11.396–11.634) | 6.978 (6.914–7.062) | 6.989 (6.860–7.063) |
| `base.en` | 40 | 20.245 (20.052–20.766) | 19.707 (19.594–19.814) | 11.422 (11.271–11.541) | 7.035 (6.931–7.149) | 6.914 (6.807–6.992) |
| `small.en` | 80 | 21.857 (21.418–22.300) | 21.878 (21.762–22.011) | 12.867 (12.257–13.348) | 19.216 (8.181–22.099) | 7.667 (7.622–7.721) |
| `small.en` | 40 | 21.868 (21.506–22.138) | 22.032 (21.731–22.552) | 13.312 (13.201–13.526) | 16.499 (8.217–22.200) | 7.694 (7.595–7.849) |

The retained worker lowered capture-to-commit in every cell. `small.en`'s first correct drafts moved earlier by more than its first edits did, so its user-visible wait after the draft actually grew by 21 ms at 80 columns and 164 ms at 40.

The follow-up ran the same full paced matrix serially on the same host against the frozen `7183d7fb9512…` report above, without changing its runner, scorer, reference, configuration, or gates. All variants are compared with worker `587e581e6da4…` as the retained product. They test an earlier *owned* final from fresh timed inference on English-only weights, not promotion of a draft. Trial 11 uses the existing overlap and re-anchors the following acoustic window at the earlier cut. Trial 12 only advances text ownership: it attempts the first cut at around 8 s in a preview-enabled feed, holds about 2 s of right context, and leaves the PCM and timing of the ordinary 20 s decode intact. Both fall back to the ordinary limit if they cannot place owned words.

| Trial | Model | Columns | Mean ASR s/audio s | Draft p50 / p95 (ms) | Mean first edit (ms) | Final WER | Relevance runs / 5 | Misses / 80 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 11 | `base.en` | 80 | 0.442735 | 1336.96 / 1462.91 | 13170.15 | 55/560 (9.821%) | 5 | 5 |
| 11 | `base.en` | 40 | 0.447302 | 1340.64 / 1457.94 | 13074.15 | 55/560 (9.821%) | 5 | 9 |
| 11 | `small.en` | 80 | 0.970737 | 1697.06 / 1813.28 | 14859.55 | 50/560 (8.929%) | 5 | 9 |
| 11 | `small.en` | 40 | 0.965233 | 1813.55 / 1933.02 | 15396.82 | 50/560 (8.929%) | 4 | 13 |
| 12 | `base.en` | 80 | 0.436648 | 1455.18 / 1456.93 | 8678.67 | 50/560 (8.929%) | 5 | 0 |
| 12 | `base.en` | 40 | 0.428272 | 1339.66 / 1454.76 | 8686.94 | 50/560 (8.929%) | 5 | 4 |
| 12 | `small.en` | 80 | 0.980199 | 1720.25 / 1818.61 | 21231.51 | 38/560 (6.786%) | 5 | 7 |
| 12 | `small.en` | 40 | 0.987362 | 1813.85 / 1817.19 | 18559.50 | 41/560 (7.321%) | 3 | 14 |
| 13 | `base.en` | 80 | 0.440630 | 1338.68 / 1445.80 | 8620.16 | 50/560 (8.929%) | 5 | 0 |
| 13 | `base.en` | 40 | 0.427485 | 1449.37 / 1483.62 | 8617.94 | 50/560 (8.929%) | 5 | 5 |
| 13 | `small.en` | 80 | 0.988887 | 1814.06 / 1932.68 | 9749.50 | 35/560 (6.250%) | 5 | 7 |
| 13 | `small.en` | 40 | 0.990283 | 1813.10 / 1826.40 | 9754.89 | 35/560 (6.250%) | 5 | 8 |

Trial 11 moved the first native final from the 20 s rollover to the earlier cut in all 20 continuous runs. It confirmed `[1120, 175040)` for `base.en` and `[1120, 177120)` for `small.en`. The containing feeds arrived at 12.322–12.490 s and 12.148–13.450 s, respectively; the editor followed the nonempty final within 1.2 ms. Changing the later inference windows also changed raw recognition: for example, `base.en` read “dead or alive” as “deader alive.” Compared with frozen main, it added one edit per base take and three per small take. Runner exit 0 did not waive the stricter four-cell comparison.

Trial 12 hit the earlier cut in all base takes and three small takes (one at 80 columns, two at 40). It confirmed `[1120, 97120)` for base after a feed at 8.169–8.293 s, and `[1120, 96800)` in the three small takes after a feed at 8.734–8.806 s. The other seven small takes kept the ordinary cut. In its three early takes, small's first final ended “delighted. For” and its next final began “dissatisfied”; neither owned “myself, moody and.” The missing words are already absent from the native finals. They are not dropped by the editor or a new draft-scoring rule.

Trial 13 keeps the original acoustic window and only advances ownership at a timed sentence-ending word, with approximately 2 s of right context. It skips starting a competing preview just before the early decode. When there is no eligible boundary, during catch-up-only feeds, or after an ordinary endpoint, the original confirmation path remains available. The first nonempty finals covered `[1120, 70240)` for base and `[1120, 74720)` for small in every continuous take. Their feeds arrived at 8.104–8.135 s and 8.102–8.144 s, respectively. Feed to native final took 456–578 ms for base and 1547–1741 ms for small. All four cells meet the unrounded floor against frozen main. The extra decode costs some ASR time versus the original retained build, and its draft p50 or p95 is slightly slower in some cells than on that build, but both draft ranks and mean ASR/audio still improve on frozen main in every cell.

Each trial covered 41 live operations with byte-identical PCM, one feed in flight, exact ACKs, and correct delivery/replay; all 21 matched clip transcriptions were unchanged. Each retained the ordered onset and terminal year, the voiced repeat, the short and quiet controls, the paced pause, JFK unrefined/refined, overload catch-up, and same-language French. Silence, rain and immediate stop stayed word-free with zero ASR calls. The scored report SHA-256s start `e281f9f162ee` (11, 15:01–15:18 UTC), `7cc7ca3f6138` (12, 15:19–15:36 UTC), and `3d24ed558545` (13, 15:36–15:53 UTC).

#### Accepted

- **H2 — delay from first correct draft to first confirmed edit.** Trial 11 shortened the mean wait by 8.2–9.0 s versus the retained worker but worsened final WER in all four cells. Trial 12 reached the early cut in only three small-model takes, losing three words in each. Trial 13 lowered the mean gap to 6.9–7.7 s with unchanged WER and 5/5 relevance in every paced cell. However, reserving the preview interval also changed draft timing when no early sentence could be confirmed: the existing brief-pause fixture no longer produced the anchored draft containing both recent words. The retained worker starts that draft at sample 81,152 inside the pause; the trial does not display the pair until a draft starting at 87,936, after the pause. The earlier policy was not shipped. No thresholds or fixtures were changed.

#### Not done

- **Earlier ownership without losing a control:** the original rollover remains. The mean draft-to-edit gap is 19.7 s for `base.en` and 21.9–22.0 s for `small.en`; a faster capture-to-edit number does not close H2.
- **Every small-model take faster than real time:** in the scored matrix, 9/10 retained `small.en` takes were below 1 ASR s/audio s; the remaining take reached 1.004980 at 80 columns. All ten passed relevance despite individual checkpoint misses.
- **Continuous recognition accuracy:** final WER remains 8.929% for `base.en` and 6.250% for `small.en`.

### Model defaults

No model default or saved selection changes. With neither an explicit path nor a configured model name, the whisper.cpp resolver already uses `base.en` for English live dictation. Keep it: on this CPU it is still the only English weight below 1 ASR s/audio s on every continuous take, with earlier drafts and first confirmed edits than `small.en`. Live auto-detect, non-English and translation use multilingual `base` by default. The separate English clip default stays `small.en` (`small` for clip translation): the change and timing comparison are live-only, and matched clip recognition was unchanged. There is no evidence here for a clip speed gain or a clip-default migration. Explicit local model paths and configured names still resolve as before.
