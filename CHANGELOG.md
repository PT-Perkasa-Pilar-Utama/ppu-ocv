# Changelog

## [4.0.1] - 2026-11-12

### Fixed

- **OpenCV memory leaks that fill the 1 GiB WASM heap in long-running
  processes.** The garbage collector never frees OpenCV objects, so each of
  these leaked memory on every call:
  - `getLargestContourArea()` kept every contour except the largest. It now
    frees each contour after reading its area. The returned contour is still
    the caller's to delete.
  - `DeskewService.calculateSkewAngle()` kept every contour it read. It now
    frees them, also when it throws.
  - The Hough step of `calculateSkewAngle()` kept its three Mats whenever it
    failed. It now frees them in every case.
  - `dilate()`, `erode()`, and `morphologicalGradient()` kept their kernel.
- **`DeskewService.calculateSkewAngle()` now uses its Hough line step.** The
  binary image was freed before the step read it, so the step failed on every
  call and the angle came from the minRect and baseline methods alone. The
  returned angle changed by up to 1.4 degrees. On four assets rotated by
  -10 to +10 degrees, the mean error stayed about the same (3.12 degrees
  before, 3.08 after, over 24 readings).
- OpenCV objects are freed when an OpenCV call throws. Before, every image
  operation leaked its output Mat, `rotate` and `warp` also leaked their
  transform matrices, `equalize` its CLAHE object, the `Contours` constructor
  its hierarchy and contour list, and `getCornerPoints()` and
  `getApproximateRectangleContour()` the contour they were given.
- `Contours.iterate()` and `getFromIndex()` now document that the caller owns
  each contour they return and must delete it. Their behaviour is unchanged.
  Reported in PT-Perkasa-Pilar-Utama/ppu-paddle-ocr#163.

## [4.0.0] — 2026-06-28

### Changed

- **Bumped `@techstark/opencv-js` from `4.10.0-release.1` to `5.0.0-release.1`**
  (OpenCV 5.0). v5 changed the Node default export from a module carrying an
  `onRuntimeInitialized` callback to a `Promise` that resolves to the ready
  module. `ImageProcessor.initRuntime()` now awaits this Promise before falling
  back to the legacy callback path, so existing `await ImageProcessor.initRuntime()`
  call sites keep working unchanged. Major version bump reflects the underlying
  OpenCV major upgrade.
- Bumped dev dependency `oxfmt` from `0.54.0` to `0.56.0`.

## [3.3.0] — 2026-06-22

### Added

- **`ppu-ocv/canvas-mobile` entry point (React Native, canvas-only).** A new
  fourth public entry point backed by `@shopify/react-native-skia` (≥ 1.0.0).
  Exports the same canvas-only surface as `ppu-ocv/canvas-web` — `CanvasProcessor`,
  `CanvasToolkitBase`, and canvas factory types — but registers the Skia-backed
  mobile platform instead of `HTMLCanvasElement`/`OffscreenCanvas`. OpenCV is
  never imported, keeping the bundle WASM-free on iOS and Android.

  ```ts
  import { CanvasProcessor } from "ppu-ocv/canvas-mobile";

  // Load from a URI (e.g. from expo-image-picker or Camera Roll)
  const canvas = await CanvasProcessor.prepareCanvas("file:///path/to/image.jpg");

  const regions = new CanvasProcessor(canvas)
    .grayscale()
    .threshold({ thresh: 127 })
    .findRegions({ foreground: "light", minArea: 20 });
  ```

  Requires `@shopify/react-native-skia` listed as a peer/optional dependency in
  the consuming project. Follow the `react-native-skia` setup guide to initialise
  Skia before calling any `ppu-ocv` APIs.

- **`prepareCanvas` / `bufferToCanvas` accept a URI string.** `CanvasProcessor.prepareCanvas`
  now accepts `ArrayBuffer | string | CanvasLike`, consistent with the pre-existing
  `CanvasPlatform.loadImage(source: ArrayBuffer | string)` contract. Passing a
  string routes the call through `platform.loadImage`, enabling URI-based loading
  (e.g. `"file:///…"` on mobile, `"https://…"` where the platform supports it)
  without a separate fetch step.

### Changed

- **Deskew baseline heuristic uses spatial x-thirds.** `calculateBaselineAngles`
  now buckets each region's contour points into three equal-width `x` segments
  (left/center/right thirds) and fits the max-`y` point of each, replacing the
  prior sort-and-split-by-count approach. This is faster on large contours but
  is a behavior change: on non-uniform point distributions the selected baseline
  points — and therefore the estimated skew angle — can differ slightly, and
  sparse or near-vertical contours that collapse into a single bucket now
  contribute no baseline vote. Direct unit tests pin the new behavior.

### Internal Changes

- **Faster deskew angle estimation.** `calculateLineAngle` and
  `calculateConsensusAngle` accumulate their sums in a single pass instead of
  multiple `reduce` passes (no behavior change), and `calculateBaselineAngles`
  scans contours linearly instead of sorting. Largest gains are on dense
  contours (~3–6× on 10k–100k-point inputs); see `bench/deskew-angles.bench.ts`.

## [3.2.2] — 2026-05-24

### Added

- **Signed release artifacts.** The publish workflow now packs the published
  tarball, signs it keyless with cosign (Sigstore/Fulcio, via OIDC — no
  long-lived keys), and attaches the `.tgz` + `.sig` + `.pem` to the GitHub
  release. This satisfies OpenSSF Scorecard's Signed-Releases check, which reads
  release assets and does not see npm provenance.

### Fixed

- **Demo (`index.html`) loads a version with `equalize`.** The CDN import was
  pinned to the `ppu-ocv@3` range, which jsdelivr's edge cache could resolve to
  a pre-`equalize` 3.1.x build, causing `Operation "equalize" not found in
  registry`. Pinned to an exact version and updated the version badge.

## [3.2.1] — 2026-05-24

### Added

- **300-line-of-code cap, enforced.** The `max-lines` oxlint rule now fails the
  build on any source or test file over 300 lines of code (blank lines and
  comments excluded). `CONTRIBUTING.md` documents the cap and the splitting
  conventions under "Code Quality → File size".

### Changed

- **`consistent-type-definitions` set to `type`.** `type` aliases are now
  required over `interface` across the codebase; existing `interface`
  declarations were converted.
- **`deskew.ts` split.** The skew-angle estimators (`minAreaRect`, baseline,
  Hough, and the consensus reducer) moved into `src/deskew-angles.ts` as pure
  functions, bringing `deskew.ts` under the line cap.
- **`canvas-processor.ts` split.** The flood-fill region detector moved to
  `src/canvas-regions.ts` (`detectRegions`) and the canvas/buffer conversions to
  `src/canvas-io.ts`; `CanvasProcessor` is now a thin wrapper over both.
- **Comparison and canvas-processor test suites modularized.**
  `tests/comparison.test.ts` split into `tests/comparison/` (`helpers.ts` plus
  `pixel`, `geometry`, and `regions` test files) and
  `tests/canvas-processor.test.ts` into `tests/canvas-processor/` (`ops` and
  `shapes`), each within the 300-line limit.

### Fixed

- **Pre-commit no longer reformats the whole repository.** The hook ran
  `oxfmt .` and `git add -u`, sweeping every modified file into a commit that
  staged only a few. Formatting now runs through lint-staged, scoped to the
  staged files only.
- **Vanilla-HTML demo loads OpenCV correctly.** `index.html` and the README's
  vanilla example now load `opencv.js` via a script tag before calling
  `ImageProcessor.initRuntime()`, fixing the "OpenCV is not loaded" error.
- **`canvasToBuffer` serialization across runtimes.** The browser path now uses
  the native async `canvas.toBlob()` (`HTMLCanvasElement`) and
  `convertToBlob()` (`OffscreenCanvas`, used in workers and browser extensions)
  instead of the synchronous `toDataURL` → `atob` → byte-copy loop. This removes
  the base64 CPU/memory spike on large images and fixes `OffscreenCanvas`, which
  has no `toDataURL` and previously fell through to a raw-RGBA buffer.

## [3.2.0] — 2026-05-24

### Added

- **Reproducible-build verification.** CI now builds twice and fails if the
  output is not byte-identical; `docs/REPRODUCIBLE_BUILD.md` documents the
  deterministic build and how to verify it (OpenSSF Best Practices Gold).
- **Fuzz testing (dynamic analysis).** `tests/fuzz.test.ts` uses `fast-check` to
  feed many random inputs to the image decoder on every CI run, asserting it
  never crashes on malformed input — exercising the untrusted-input boundary
  from the threat model (OpenSSF Best Practices Gold dynamic_analysis).
- **`equalize` test suite modularized into `tests/equalize/`.** The 558-line
  `tests/equalize.test.ts` has been split into focused files under a dedicated
  subfolder, each within the 300-line limit:
  - `tests/equalize/helpers.ts` — shared `makeMono`, `pixels`, `loadDibco`, and
    `initRuntime` utilities (no test code).
  - `tests/equalize/unit.test.ts` — operation registration, global mode, CLAHE
    mode, options defaults, and `ImageProcessor` integration (sections 1–5).
  - `tests/equalize/realimage.test.ts` — real-image integration against
    `dibco_cropped.png` and Wasm memory-management assertions (sections 6–7).
  - `package.json` test script updated to use `find tests -name '*.test.ts'`
    so `--parallel` stays accurate as more subfolders are added.

### Fixed

- **Node and web entry points can now be used in the same process.** Canvas
  detection (`ImageProcessor` constructor, `CanvasProcessor.prepareCanvas`) used
  the globally-registered platform's `isCanvas`, so once `ppu-ocv/web` was
  loaded a Node-created canvas was rejected with "Invalid source type. Must be
  either Canvas or cv.Mat." Detection is now structural (a new exported
  `isCanvasLike`) and platform-independent, unblocking dual-target consumers and
  test suites. ([#16](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/issues/16))

### New Features

#### `equalize` — histogram contrast-equalisation operation

A new chainable `equalize` operation normalises pixel intensity on a
single-channel (grayscale) `cv.Mat` using one of two algorithms:

- **`"clahe"`** (default) — Contrast Limited Adaptive Histogram Equalization.
  Spreads intensity locally without over-amplifying bright regions; the
  standard pre-processing step for document OCR pipelines.
- **`"global"`** — Whole-image histogram spreading (`cv.equalizeHist`); faster
  but may blow out highlights on high-contrast images.

Run `.grayscale()` before `.equalize()` — input must be single-channel.

```ts
new ImageProcessor(canvas)
  .grayscale()
  .equalize() // CLAHE defaults: clipLimit=2.0, tileGridSize=8
  .threshold()
  .toCanvas();

// Or with explicit options:
new ImageProcessor(canvas)
  .grayscale()
  .equalize({ method: "clahe", clipLimit: 4.0, tileGridSize: 16 })
  .threshold()
  .toCanvas();
```

Closes [#13](https://github.com/PT-Perkasa-Pilar-Utama/ppu-ocv/issues/13).

### Security

- **Supply-chain hardening.** All GitHub Actions are now pinned to commit SHAs
  (Dependabot keeps them current), `npm publish` passes `--provenance` so each
  release carries a signed SLSA attestation, and a new OpenSSF Scorecard
  workflow publishes a supply-chain health score.
- **Published package runs no install scripts.** The publish manifest is now
  sanitized — `scripts` (including `prepare`) and `devDependencies` are stripped
  before publishing, so an installed copy can execute no lifecycle code.
- **`SECURITY.md`** documents the Socket "obfuscated code" alerts on
  `@techstark/opencv-js` / `@napi-rs/canvas` as false positives on minified and
  prebuilt-native upstream artifacts.
- **LICENSE now ships in the npm tarball** (previously only the SPDX field
  traveled).
- **OpenSSF Security Baseline.** Added CodeQL on every push/PR, an osv-scanner
  SCA gate (CI and pre-release), a CycloneDX SBOM attached to each release, and
  the supporting docs: `GOVERNANCE.md`, `docs/DESIGN.md`,
  `docs/THREAT_MODEL.md`, a release-verification / dependency / remediation /
  VEX policy in `SECURITY.md`, and a DCO sign-off requirement in
  `CONTRIBUTING.md`.
- **`ROADMAP.md`** added, and CI now enforces a 90% line/function coverage
  floor (`bunfig.toml`).

## [3.1.5] — 2026-05-14

### Dependencies

- **`@napi-rs/canvas` 0.1.100 → 1.0.0.** Upstream marked the API stable after ~11M weekly downloads. The maintainer explicitly notes no breaking changes, so this is a drop-in upgrade for everyone using the Node entry points (`ppu-ocv`, `ppu-ocv/canvas`).

### Infrastructure

- Added `.github/dependabot.yml` so npm dependencies and GitHub Actions stay current automatically (weekly schedule).
- Tightened `permissions:` on the CI quality-check workflow.
- Bumped publish workflow Node runtime 20 → 22 (Node 20 reaches EOL April 2026).
- Bumped CI actions to current majors: `actions/checkout` v4 → v6, `actions/setup-node` v4 → v6, `oven-sh/setup-bun` v1 → v2.
- Bumped dev tooling: `lint-staged` 16.4.0 → 17.0.4 (now requires Node ≥22.22.1, matches the new CI baseline), `oxfmt` 0.48.0 → 0.49.0.

### Documentation

- Added launch article and SVG illustrations under `docs/`.
- Added `skill-ppu-ocv/` at the repo root with usage guidance for AI coding assistants.

No public API changes. Drop-in upgrade from 3.1.4.

## [3.1.4] — 2026-05-14

### Documentation

- **JSR symbol-doc coverage** raised from 38% to a much higher score by
  documenting every previously bare interface member. Newly documented:
  all fields of `CanvasLike`, `Context2DLike`, and `CanvasPlatform` in
  `canvas-factory.ts`; `ContourLike.data32S`; every key of
  `RegisteredOperations` in `pipeline/types.ts`; the public `img` /
  `width` / `height` fields on `ImageProcessor`; the `getInstance`
  override on `CanvasToolkit`; the `DeskewService` constructor; and the
  `cv` namespace itself in `cv-provider.ts`.

No public API changes. Drop-in upgrade from 3.1.3.

## [3.1.3] — 2026-05-14

### Documentation

- **JSR documentation coverage** raised from 70% to over 80%. Module-level docs added to all four entrypoints (`ppu-ocv`, `ppu-ocv/web`, `ppu-ocv/canvas`, `ppu-ocv/canvas-web`) and JSDoc added to every exported symbol across the public surface: `index.interface.ts` types, `cv-provider.ts` namespace and proxy, `pipeline/registry.ts` class and helpers, `pipeline/types.ts` types, `Contours`, `ImageProcessor`, and every operation file's options interface and function.

### Internal

- `ImageProcessor.initRuntime` reverted to its original simple form (resolves on `cv.Mat` truthiness or `onRuntimeInitialized`), removing the dynamic-import + race-detection scaffolding that was added in 3.1.2's bundled commit and produced inconsistent behaviour under Bun's worker model.
- Test script switched to `bun test --parallel=N` (N = number of test files). Each test file runs in its own worker process so Emscripten/embind state from `@techstark/opencv-js` is not shared across files — that was the source of `BindingError: Cannot register public name ... twice` when the suite ran sequentially in a single process.
- CI test step now runs in roughly 1 second (was hanging past 20 minutes before this change).

No public API changes. Drop-in upgrade from 3.1.2.

## [3.1.2] — 2026-05-14

### Infrastructure

- **JSR publish is unblocked.** The operations pipeline switched from `declare module` augmentation to a concrete `RegisteredOperations` interface in `pipeline/types.ts`. JSR rejected the augmentation pattern as "modifying global types"; the new layout publishes cleanly. Consumer-side `declare module "ppu-ocv"` augmentation for custom operations continues to work unchanged.
- **Tooling parity with ppu-paddle-ocr.** Replaces prettier with oxlint + oxfmt. Adds husky pre-commit and commit-msg hooks (Conventional Commits, 80-char subject cap) and lint-staged. New scripts: `type-check`, `test`, `lint`, `lint:fix`, `fmt`, `fmt:fix`.
- **CI workflow.** `.github/workflows/ci.yml` runs fmt, lint, type-check, tests, and build on push and PR.
- **Release-triggered publish.** `.github/workflows/publish.yml` now fires on `release: published` and ships to both jsr and npm.
- **Community docs.** Adds `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, three issue templates, and a PR template.
- **`jsr.json` exports** gain the `./canvas` and `./canvas-web` entries that were already in `package.json`, so the JSR publish matches what npm ships.
- **README + index.html** refreshed with the current version and the new doc structure.

No public API changes. v3.1.1's `findRegions` `thresh` option (added 2026-04-06) ships in this version as part of the first jsr/npm publish since the registry rewrite.

## [3.1.1] — 2026-04-06

### Improvements

#### `findRegions()` — new `thresh` option for resized binary images

The default `thresh: 127` caused accuracy loss when `findRegions` was called on a
**resized** binary image. Resizing introduces anti-aliased border pixels with
grayscale values in the 1–127 range that the old threshold ignored, while
OpenCV's `findContours` treats any non-zero pixel as foreground. The new `thresh`
option lets you match that behaviour:

```ts
// Use thresh: 0 so any non-zero pixel is treated as foreground,
// matching OpenCV findContours on resized binary images.
const regions = new CanvasProcessor(resizedBinaryCanvas).findRegions({
  foreground: "light",
  thresh: 0,
  minArea: 20,
  padding: { vertical: 0.4, horizontal: 0.6 },
  scale: 1 / resizeRatio,
});
```

With `thresh: 0`, `padding`, and `scale`, the full pipeline matches the
production `extractBoxesFromContours()` output at **mean IoU 98.4%**
(all 21/21 boxes matched).

#### Example script

`examples/find-region-vs-get-contours.ts` — side-by-side comparison of
`CanvasProcessor.findRegions` vs OpenCV contours on a real receipt image,
producing annotated PNG output files.

---

## [3.1.0] — 2026-04-06

### New Features

#### `CanvasProcessor` — canvas-native operations and region detection

All operations are available without any OpenCV dependency via `ppu-ocv/canvas` / `ppu-ocv/canvas-web`.

**Four new pixel-level operations** (matching `ImageProcessor`/OpenCV equivalents):

| Method                | Fidelity vs OpenCV         | Notes                                                                                      |
| --------------------- | -------------------------- | ------------------------------------------------------------------------------------------ |
| `invert()`            | **1:1** (on opaque images) | `255 - channel`; OpenCV also inverts alpha — compare after grayscale for exact match       |
| `threshold(options?)` | **1:1**                    | `THRESH_BINARY` at a fixed value; Otsu automatic threshold not supported canvas-natively   |
| `border(options?)`    | **1:1**                    | Uniform `BORDER_CONSTANT`; color as CSS string instead of `[B,G,R,A]` array                |
| `rotate(options)`     | **≈** (max ±6 at 15°)      | Canvas uses anti-aliased bilinear; OpenCV uses plain bilinear — visually indistinguishable |

**New `findRegions()` — canvas-native bbox detection on binary images:**

```ts
const regions = new CanvasProcessor(binaryCanvas).findRegions({
  foreground: "light", // detect white regions (default)
  minArea: 20, // ignore regions smaller than N pixels
});
// regions: DetectedRegion[] → { bbox: { x0, y0, x1, y1 }, area }
```

Uses 8-connected DFS flood-fill. No OpenCV required. Comparable to:

```ts
const contours = new Contours(mat, { mode: cv.RETR_EXTERNAL, method: cv.CHAIN_APPROX_SIMPLE });
contours.iterate((c) => {
  const r = contours.getRect(c); /* r.x, r.y, r.width, r.height */
});
```

On `binary-text-detection.png`: 21 of 23 OpenCV contours matched, mean IoU 88.7%.

#### `Context2DLike` interface extended

Added `save`, `restore`, `translate`, `rotate`, `fillStyle`, `fillRect` to the
`Context2DLike` structural interface in `canvas-factory.ts`. These are standard
Canvas2D API methods used by the new operations. No consumer code changes needed.

### Comparison test results (v3.1.0)

| Operation                     | Exact match   | Max diff  |
| ----------------------------- | ------------- | --------- |
| grayscale                     | 100.00%       | 0         |
| invert (after grayscale)      | 100.00%       | 0         |
| threshold (THRESH_BINARY=127) | 100.00%       | 0         |
| border (size=10, white)       | 100.00%       | 0         |
| resize downscale 2×           | 100.00%       | 0         |
| resize upscale 2×             | 89.98%        | ±1        |
| rotate 0°                     | 100.00%       | 0         |
| rotate 15° (inner region)     | 36.76%        | ±6        |
| findRegions (binary image)    | 21/23 matched | IoU 88.7% |

---

## [3.0.0] — 2026-04-05

### Breaking Changes

- **`ImageProcessor.prepareCanvas()` removed** — use `CanvasProcessor.prepareCanvas()` instead.
- **`ImageProcessor.prepareBuffer()` removed** — use `CanvasProcessor.prepareBuffer()` instead.
- **`CanvasToolkitBase.drawContour()` parameter type changed** — the `contour` option now accepts `ContourLike` (`{ data32S: Int32Array | number[] }`) instead of `cv.Mat`. Existing code passing a `cv.Mat` continues to work at runtime since `cv.Mat` satisfies the duck type.

### New Features

#### `CanvasProcessor` class

A new class that groups canvas I/O utilities with **zero dependency on OpenCV**. Safe to use in constrained environments (Browser Extensions, Service Workers, etc.) where OpenCV cannot be initialised.

```typescript
import { CanvasProcessor } from "ppu-ocv";

const canvas = await CanvasProcessor.prepareCanvas(arrayBuffer);
const buffer = await CanvasProcessor.prepareBuffer(canvas);
```

#### `ppu-ocv/canvas` entry point (Node.js, canvas-only)

Imports the Node.js canvas platform and exposes `CanvasProcessor`, `CanvasToolkit`, and `CanvasToolkitBase` **without touching OpenCV**. Importing this entry point will never throw due to a missing or un-initialised OpenCV runtime.

```typescript
import { CanvasProcessor, CanvasToolkit } from "ppu-ocv/canvas";
```

Exports: `CanvasProcessor`, `CanvasToolkit`, `CanvasToolkitBase`, `ContourLike`, canvas factory types, and `@napi-rs/canvas` re-exports (`Canvas`, `createCanvas`, `ImageData`, `loadImage`).

#### `ppu-ocv/canvas-web` entry point (Browser, canvas-only)

Browser counterpart of `ppu-ocv/canvas`. Uses `HTMLCanvasElement` / `OffscreenCanvas` and exports the same canvas-only surface (`CanvasToolkitBase` aliased as `CanvasToolkit`).

```typescript
import { CanvasProcessor, CanvasToolkit } from "ppu-ocv/canvas-web";
```

#### `ContourLike` interface

Exported from all entry points. Describes the structural shape expected by `CanvasToolkitBase.drawContour()`:

```typescript
interface ContourLike {
  data32S: Int32Array | number[];
}
```

### Internal Changes

- `CanvasToolkitBase` no longer imports `cv-provider` — it is now truly OpenCV-free.
- `CanvasProcessor` is a pure leaf module that only depends on `canvas-factory`.

---

## [2.0.0] — previous

Web / browser support via `ppu-ocv/web` entry point. Lazy OpenCV loading via Proxy pattern.

## [1.x] — previous

Initial release with Node.js-only support.
