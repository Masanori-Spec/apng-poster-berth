# ApngPosterBerth 1.0

[配布ZIPをダウンロード](./ApngPosterBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Separate a default still poster from an existing APNG and promote its first timed frame to ordinary IDAT, with zero compressed-image re-encoding.**

Some APNGs have a default still image that is not an animation frame.
Pillow exposes it as index 0, while FFmpeg's timed decode starts at
the first actual animation frame. A frame consumer that doesn't
distinguish the default can treat the still picture as an extra
animation frame. This tool extracts the existing poster unchanged
as a static PNG, and makes the first actual full-canvas SOURCE
frame the new APNG default. The animation frame data, sequence of
frames, delays, composition, disposal and play count remain intact.

**Static fallback intentionally changes:** viewers that show only an
APNG's default still now show the first animation image, not the old
poster. The extracted poster remains available separately. Do not
replace a poster-dependent asset blindly. This is not a compression,
retiming, frame merging, drawing or new-animation generator.

## Use

Python 3.10+ standard library core. The native proof uses installed
Pillow, FFmpeg and ffprobe (PATH). No installation, server, account,
paid API, or network needed. All examples are original silent
procedural raster swatches.

    python3 -B native.py examples/input/01-rgba-source.png my-proof --accept-static-change
    python3 -B apngposter.py restore my-proof/01-rgba-source/animation.png my-proof/01-rgba-source/poster.png my-proof/01-rgba-source/restore.json restored.png

Structure-only separation if explicitly desired:

    python3 -B apngposter.py separate examples/input/01-rgba-source.png my-structure --accept-static-change

Native output uses a new per-input subdirectory. A folder of PNGs
can be checked as a batch. Only NATIVE_APPROVED yields animation.png,
poster.png, restore.json and restored.png. The latter is a byte-identical
copy of the original APNG reconstructed from the pair. HOLD outputs a
receipt only. Structure-only generates the pair with a STRUCTURE_EXACT
receipt; it is not actual decoder approval. Use only new output paths.
Keep the source. Exit 0 success, 2 HOLD, 1 execution error.
A process interruption or incomplete output is not approved. The
static-change flag is mandatory.

## Exact supported subset

Valid separate-default APNG, IHDR canvas 1..512 each, 2..128 timed
frames, <=8M cumulative canvas pixels and <=32 MiB file. Native
proof <=250,000 cumulative canvas pixels. Noninterlaced RGBA8/RGB8
(with optional RGB tRNS) or indexed 1/2/4/8-bit with valid PLTE and
optional tRNS. The supported global metadata chunks before/after
acTL but strictly before image data are PLTE/tRNS, sRGB, gAMA, cHRM,
pHYs; they are copied byte-for-byte, with constrained lengths and
sRGB consistency. No unknown ancillary data or metadata between
frames/after image data; no iCCP or interlace. No color management
changes, palette remapping, deletion or inference.

Full-canvas first **animation** frame at (0,0), SOURCE blend and
NONE/BACKGROUND disposal only. First partial rectangle, first OVER
or PREVIOUS, already promoted first frame, missing poster, single
frame, invalid CRC/sequence/frame count/rectangles/filter byte/zlib
stream, zero/tiny (<1ms) duration and unsupported format are held.
Later valid frames may be partial; SOURCE/OVER and NONE/BACKGROUND/
PREVIOUS supported subject to native proof. Delay denominator zero
uses 100 by specification; the actual numerator/denominator bytes
are never changed. No fallback/time synthesis.

Every old poster IDAT compressed part, every animation fdAT compressed
part including the first full frame, and all frame-control values except
sequence numbers are kept byte-for-byte. Only first frame's fdAT
chunks become IDAT and the contiguous numbering/CRC changes accordingly.
All later frames and play count unchanged. The output image/metadata
pair + restore.json is SHA-256-bound; restore reverses the chunk order
and numbering and checks the original SHA-256. Both original compressed
streams, boundaries, original order and all supported metadata recovered.
Modified outputs cannot be used for byte-exact restore.

## Independent and actual proof

Independent scanner, unfilter and pixel expansion check the actual
emitted streams; exact rational premultiplied source-over canvas model
checks display and after-disposal state equality. The ideal canvas is
rounded half-up for 8-bit comparison. Hidden RGB in wholly transparent
pixels is canonicalized to zero **only for that independent visual
reference comparison**. The preserved original compressed data and
source/candidate raw native RGBA samples (including invisible exposed
RGB) are compared exactly. Native source/candidate equality alone
cannot prove that a decoder's compositing matches the model; strict gate
holds disagreement even when a decoder makes the same choice both times.
See docs/METHOD.md and per-case receipts. No general all-device rounded
composition or display-time guarantee.

Actual Pillow 13.0.0 and FFmpeg/ffprobe 7.1.6. Across 33 synthetic APNGs:
13 approvals, 16 structural holds, one palette-decode model hold, three
native model disagreement holds. Approved 41 animation frames, all 41
ending rational canvas states equal, 3,966 RGBA pixel positions per
native engine source vs candidate exact and independent visual reference
exact (7,932 combined sample positions). Animation compressed payload
3,405 bytes, poster compressed payload 1,662 bytes, restored source
12,065 bytes byte-identical. All approved extracted still posters decoded
to identical raw RGBA in Pillow and FFmpeg. Source-vs-promoted default
fallback differs at 949 visible sample positions, 1,045 raw positions:
10 visible-different cases, one hidden-RGB-only change, two unchanged.
Pillow separate-default n_frames is N+1 before and N after, loop
unchanged. FFprobe exact source/candidate timestamps and durations in a
single ignored-loop traversal, with maximum observed model-quantization
errors PTS 189/39100000 sec and duration 1/225000 sec. Stored rational
times exactly preserved, not a promise of physical playback timing.
Actual native source/candidate streams contain only video/image data;
no audio track. Loop count preserved and Pillow-reported; repeated
playback beyond one traversal not tested.

Three native holds recorded in examples/native-witnesses.json:
- First-background example, after a partially transparent OVER into
  cleared canvas: exact reference (77,91,51,192), Pillow shows
  (58,69,38,145) on both source and candidate.
- Partial-over example: exact rational equality of source/candidate,
  but rounded model (161,195,206,224) vs FFmpeg (160,194,205,224)
  and Pillow (168,173,186,176) at the recorded sample. No numerical
  tolerance was used for pixel approval.
- RGB+tRNS background-dispose example: model transparent at (3,1)
  in the third frame, Pillow displays opaque black there in both files.

Source/candidate raw frames agree on all three holds, but the independent
reference disagrees at 176 combined candidate pixel positions. No
native-approved animation/poster pair for those three. The invalid
palette-index example reaches structure-only compression checks but
is held by independent indexed decode. This distinction is deliberate.

Independent random verification: 820 synthetic APNGs, 3,288 frames/
end states, 100,299 displayed canvas pixel positions, 8,623 fractional
ideal output channels, 18,783 retained chunk parts, 132,956 animation
compressed bytes and 55,656 original poster compressed bytes preserved;
full original reconstruction and eight changed-input recovery holds.
The native samples include packed palette depths, transparency, partial
rectangles, BACKGROUND and PREVIOUS later frames, first disposal,
many chunk splits, fraction timings and metadata placement.
See examples/oracle.json, examples/native/summary.json, overview.png.

    bash tests/verify_release.sh replay-proof

Regenerates the input, independent oracle, both native decoders' approved
outputs/receipts, held witnesses and overview, and compares archive bytes
and CLI recovery/HOLD behavior. No network or external assets.
MIT; optional dependency notices in licenses and docs/SOURCES.md.
