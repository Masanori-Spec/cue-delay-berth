# CueDelayBerth 1.0

[配布ZIPをダウンロード](./CueDelayBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Set exact animation cue times in an existing APNG. Keep its frames, offsets, transparency, disposal, blend, loop count, poster and compressed image bytes untouched. Instead of editing every frame delay by hand, specify the time at a few existing frame boundaries. The tool picks positive frame lengths on a shared tick grid, minimizes the maximum cumulative timing deviation within each anchored interval, and changes only frame-delay fields and their CRCs.

## Try it

Python 3.10+; no dependencies for the tool. The supplied synthetic swatches demonstrate both kinds of APNG default image.

    python cue_delay_berth.py inspect examples/case00/source.png
    python cue_delay_berth.py retime examples/case00/plan.json demo-output

The example has five animation frames. Boundaries 0, 2 and 5 are pinned to 0, 200 and 800 milliseconds; every original frame is retained. Open demo-output/retimed.png with an APNG-capable viewer. report.json lists actual and ideal start times, exact error fractions, and source/output SHA-256. The original stays untouched; choose a **new** output directory.

### Your own file

1. Use a trusted existing RGBA8 APNG and place a copy beside a JSON plan. Run inspect on the source. The inspection result contains a plan_template and the exact existing frame starts, delays, poster mode and rectangles. Copy the plan_template object into plan.json.
2. Set ticks_per_second to the intended common clock (1000 for millisecond ticks; 500 for 2-ms ticks). The one-based frame numbers in the inspection are for humans. Boundary 0 is immediately before frame 1; boundary 2 is immediately after frame 2; N is after the last animation frame. A separate default/poster image is **not** an animation frame and never consumes time.
3. Edit anchors as ordered [boundary, absolute_tick] pairs. Start with [0,0] and end at N. Example:

       {
         "file": "source.png",
         "source_sha256": "<exact inspected SHA-256>",
         "ticks_per_second": 1000,
         "anchors": [[0,0],[2,200],[5,800]]
       }

4. Run retime with the JSON and a new target directory. Exit 0 means candidate; exit 2 means held (with report.json only when a new output directory can be made). Source hash changes are held so an old plan cannot silently address a different animation. The inspector proposes a rounded, bounded template total, not a recommended artistic tempo. Review the requested total before use.

## Exact schedule and invariant

For each anchored interval, scale the original cumulative rational delays to the requested span T on the chosen clock. A positive new delay is an integer numerator 1–65535 over the common denominator (tick rate 1–65535). The new sum is exactly T. The optimized score is the largest absolute difference, in ticks, between new and ideal cumulative boundaries *within that interval*. A segment gap shorter than its frame count, or larger than 65535 times its frame count, cannot fit and is held.

The solver scales rational ideal boundaries to a common integer denominator. For an error threshold, each boundary is restricted to a feasible integer window; propagating intervals with 1–65535 tick increments tests feasibility. Binary search finds the exact minimum threshold, then deterministic backward reconstruction returns the lexicographically smallest frame-duration sequence among minimax solutions. The optimization is independent per anchored interval; it does not claim minimum individual delay error or a single best perceptual tempo.

The output has precisely the same byte count and same chunk structure. Only the two uint16 delay fields and corresponding CRC fields in fcTL chunks are eligible for modification, even when their new rational values happen to be equivalent to the old ones. IDAT/fdAT payloads and all other chunk bytes remain unchanged. The parser verifies applicable framing, CRC, sequence, dimensions, controls and the resulting delays. It does not inflate image data or establish complete PNG conformance.

## Evidence and differentiation

- W3C [PNG 3](https://www.w3.org/TR/2025/REC-png-3-20250624/) defines APNG's fcTL rational delays, default-image modes, sequence and disposal rules. The tool uses exact positive source delays, including denominator 0 interpreted as 100.
- [APNG Assembler](https://github.com/apngasm/apngasm/blob/master/docs/man/apngasm.1) assembles/disassembles animations and can specify delays, and [APNGb](https://github.com/shgodoroja/APNGb) offers selected-frame delay editing. The targeted workflow here is a source-hash-bound exact cumulative cue plan with a minimax timing objective and a byte-preservation check. This is not a claim that all other software lacks timing controls; these competing tools were inspected through their documentation rather than run.
- Independent enumeration: 1,600 seeded small problems, 65,675 feasible complete schedules. Every minimum score and deterministic same-score choice agreed. Additional checks exercised full uint16 duration limits.
- Actual CLI: twelve synthetic animations, sixty frames, three exact anchors per animation; independently parsed every chunk, checked all preserved data and CRCs. Twelve malformed inputs and one command-level impossible plan held.
- Pillow 13.0.0 opened both source/output for all twelve animations (60 animated + six separate poster images; 15,840 identical RGBA pixel positions). It matched requested frame delays, disposal, blend and loop metadata. All five animated images differed within each test sequence.
- FFmpeg 7.1.6 decoded six default-image-in-animation pairs (30 frames, 7,200 matching RGBA positions); ffprobe confirmed every output packet's exact start/duration. It refused all six separate-poster pairs with “Not yet implemented” during demuxing, on both originals and results. Pillow handled those cases. No browser, mobile device, broad production corpus, clock-accurate physical playback, viewer compatibility or market demand validation is claimed.

## Scope

Non-interlaced RGBA8 standalone PNG/APNG only; at most 32 MiB, 4096×4096, 256 named animation frames, 32,768 chunks. Positive delay source only (zero-delay frames are held, since consumers can interpret them differently). Trusted local inputs, not a PNG repair/sanitizer or a transcoder; unrecognized ancillary chunks are byte-preserved without interpreting their contents. Signed/custom timing metadata external to standard APNG is not interpreted. This tool neither adds, removes, merges nor creates frames. Real viewers may clamp short delays, quantize their own refresh clock, drop frames under load or interpret timing differently. File-level exact ticks do not guarantee wall-clock playback.

Tests: in a fresh directory, run the independent oracle (standard library) then the application checks (optional Pillow 13.0.0, FFmpeg & ffprobe 7.1.6 installed separately).

    python -B tests/test_oracle.py replay
    python -B tests/test_consumers.py replay

Actual machine-readable results are under verification/. MIT license for code, documentation and original synthetic fixtures; external test tools remain separately licensed.
