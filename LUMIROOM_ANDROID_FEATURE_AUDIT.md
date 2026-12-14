# LumiRoom Mobile Feature-Parity Audit

Branch: `lumiroom/lightroom-feature-parity`
Base: `lumiroom/android-branding`
Scope: Android / ARM64 / Lightroom Mobile-inspired feature parity.
Status: source audit only; no Adobe code, assets, trademarks, or proprietary services are copied.

## Executive finding

The fork is substantially more capable than a blank RAW-editor starter. It already contains a cross-platform Rust + wgpu + egui editor, an Android NativeActivity bridge, Android photo-library/storage support, non-destructive sidecars, edit history, crop/geometry, presets, masks, AI tools, and export. The main gap is therefore not the RAW engine; it is the Android-first product experience, feature coverage validation, workflow polish, and device-level parity testing.

The current Android UI is rendered by the shared Rust/egui application rather than a conventional Kotlin/Compose screen. A major rewrite into Compose would risk duplicating the existing editor and native rendering stack. Prefer evolving the shared editor with Android-specific responsive layouts and adding Kotlin/Java platform services only where Android APIs are needed.

## Verified source map

### Android application shell and platform services

- `android/app/src/main/AndroidManifest.xml`: application and NativeActivity declaration, permissions and Android integration.
- `android/app/src/main/java/de/duecki/calibraw/CalibRawActivity.java`: NativeActivity host, Android lifecycle, document-picker integration, UI/system integration, and calls into platform helpers.
- `android/app/src/main/java/de/duecki/calibraw/LibraryStore.java`: contract for the managed or user-linked photo library.
- `android/app/src/main/java/de/duecki/calibraw/FileLibraryStore.java`, `TreeLibraryStore.java`, `LinkedFolders.java`: photo library storage backends and linked folders.
- `StagedFileImporter.java`, `StorageManager.java`, `AndroidStorageContract.java`: import and storage operations.
- `ThumbnailCache.java`: Android thumbnail caching.
- `ExportPublisher.java`: publishing exported images to Android storage.
- `NumericInputView.java`: numeric editing input support.

### Native bridge

- `crates/calibraw-ffi/src/android.rs`: Android JNI/NativeActivity bridge and Android-specific exports.
- `crates/calibraw-ffi/src/android/library.rs`: library bridge implementation.
- `crates/calibraw-ffi/src/android/export.rs`: export bridge.
- `crates/calibraw-ffi/src/android/sidecars.rs` and `xmp.rs`: edit metadata persistence and XMP integration.
- `crates/calibraw-ffi/src/android/thumbnail_cache.rs`: native thumbnail-cache bridge.

### Shared editor and editing workflow

- `crates/calibraw-ui/src/app.rs` and `crates/calibraw-ui/src/app/eframe_impl.rs`: application shell and frame/layout rendering.
- `crates/calibraw-ui/src/app/develop_state.rs`: develop/editor state and editing navigation.
- `crates/calibraw-ui/src/app/develop_cards.rs`: editing control cards.
- `crates/calibraw-ui/src/app/geometry_edit.rs`, `area_tool.rs`, `brush_adjust.rs`: crop/geometry and local adjustment interactions.
- `crates/calibraw-ui/src/app/mask_state.rs`, `mask_tool.rs`, `mask_properties.rs`, `mask_strip.rs`: masking state and UI.
- `crates/calibraw-ui/src/app/edit_history.rs`: edit history/undo workflow.
- `crates/calibraw-ui/src/app/presets.rs`: preset workflow.
- `crates/calibraw-ui/src/app/persistence_state.rs`, `sidecar_persistence.rs`, `saved_edits.rs`: non-destructive save/persistence.
- `crates/calibraw-ui/src/app/export_state.rs` and `processing_export/`: export workflow.
- `crates/calibraw-ui/src/app/compare.rs`: before/after comparison.
- `crates/calibraw-ui/src/app/ai_denoise.rs`, `inpainting.rs`, and `ai/`: AI-assisted editing.

### Processing and rendering

- `crates/calibraw-core`: RAW/image domain, metadata, file and edit-state logic.
- `crates/calibraw-gpu`: wgpu pipelines and WGSL shaders.
- `crates/calibraw-ai`: on-device AI operations.
- `Cargo.toml`: workspace crates and pinned native dependencies.

## Capability baseline (from source structure and project documentation)

Existing or strongly indicated:
- RAW/JPEG-oriented photo development workflow.
- Light/tone, tone curves, color mixer, color grading, detail, optics, effects.
- Masks including brush and AI subject/sky/depth/object selection paths.
- AI remove/inpainting and RAW denoise.
- Crop/geometry, before/after, presets, edit history.
- Android photo library, linked folders, thumbnails, import and export publishing.
- Sidecar/XMP persistence and metadata/review support.

Must still be verified on Android before marking complete:
- Every control is available and usable on phone portrait layout.
- Exact support and output behavior for each RAW camera format.
- Android Photo Picker / SAF flows, scoped storage and external SD/USB media.
- Full-resolution export, color profiles, metadata retention and memory limits.
- Every AI model's Android availability, download, storage footprint, latency and thermal behavior.
- Gesture behavior, accessibility, localization and lifecycle recovery on real devices.

Not assumed to exist at Lightroom parity:
- Cloud sync, Adobe account/catalog sync, Adobe cloud storage, Adobe-specific camera capture pipeline, subscription services, or proprietary Adobe AI models.
- These would require independent product/service designs and must not be represented as implemented.

## Recommended Android-first product design

Implement an original LumiRoom interface inspired by common mobile photo-editor interaction patterns, without copying Adobe artwork or proprietary assets:

1. Library tab: top app bar, Albums / All Photos / Imports views, compact grid, selection mode, sort/filter, import action.
2. Editor canvas: edge-to-edge image preview, top navigation/back, undo/redo, before-after, overflow and export.
3. Bottom tool rail: Edit, Presets, Crop, Masking, Retouch; horizontally scrollable on narrow screens.
4. Edit panel: grouped Light, Color, Effects, Detail, Optics sections; large touch targets, labeled sliders, numeric values, reset controls.
5. Crop workspace: aspect-ratio choices, rotate/straighten, gesture handles and confirm/cancel.
6. Mask workspace: mask list, add-mask affordance, brush/linear/radial/AI selections, per-mask adjustments.
7. Presets and history: preview/apply, favorites, amount where supported, revert and per-step history.
8. Export sheet: format, dimensions, quality, color space, metadata and Android share target.

## Implementation sequence and acceptance gates

### Milestone 0 — audit (this document)
- Map Android host, Rust UI, FFI, library, persistence, editing and export.
- Keep this branch isolated from `lumiroom/android-branding`.

### Milestone 1 — Android UX and feature inventory
- Inspect the current Android-specific layout decisions in `develop_state.rs`, `eframe_impl.rs`, `library_review.rs`, and related UI modules.
- Produce a screen-by-screen gap list against the product design above.
- Identify existing Android-only constraints and the smallest safe UI changes.
- Acceptance: no duplicate editor engine or broad UI rewrite; every gap is tied to a source file and test.

### Milestone 2 — Library and navigation polish
- Make Library / Editor navigation predictable and touch-first.
- Verify import, album/folder browsing, thumbnails, sorting, selection, rating/flag, and return-to-library behavior.
- Acceptance: import and reopen a mix of RAW/JPEG files without losing edits.

### Milestone 3 — Develop controls and interaction parity
- Verify Light, Color, HSL, curves, grading, effects, detail, optics and geometry control mappings.
- Improve phone slider interaction, direct numeric entry, reset, and touch hit areas.
- Acceptance: every visible control changes the rendered image and persists after app restart.

### Milestone 4 — Masks and AI
- Verify brush/linear/radial masks and AI selections on ARM64.
- Show availability/model-download state clearly; never show disabled functionality as active.
- Acceptance: masks survive reopen and remain responsive without UI-thread blocking.

### Milestone 5 — Presets, history, batch and export
- Verify presets, favorites, copy/paste, undo/redo, non-destructive sidecars, batch application and export.
- Acceptance: edit state round-trips and export output can be opened in other apps.

### Milestone 6 — device QA and release
- Build ARM64 APK in CI, test install/update/signing, memory, GPU recovery, background/foreground and rotation.
- Test with representative DNG/CR3/NEF/ARW/RAF files where available.
- Acceptance: attach CI run, APK artifact, test matrix and known limitations.

## Tooling note

GitHub MCP is connected and has been used to inspect this fork and commit this audit. A separate REA MCP endpoint was not exposed among the currently available connected tools in this session, so no claim is made that REA MCP executed. Continue source inspection and repository changes through the available GitHub MCP unless REA becomes available.

## Immediate next action

Inspect the Android-specific layout branches and existing feature gates in `develop_state.rs`, `eframe_impl.rs`, `library_review.rs`, `ui_state.rs`, and `AndroidManifest.xml`; then commit a screen-by-screen gap analysis before implementing the first UI change.
