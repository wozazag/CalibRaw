# LumiRoom Android Screen-by-Screen Gap Analysis

Branch: `lumiroom/lightroom-feature-parity`
Audit commit: `be53b637a76d27ab0b879717fbdd279511fb9387`
Scope: Android phone portrait first; tablet/desktop remain supported.

## Key architecture decision

Keep the current Rust/egui editor as the single editing surface. The source already contains explicit Portrait navigation/state, Android system-bar safe areas, a docked editing tool rail, Android library workflows and constrained-memory limits. Replacing this with a separate Compose editor would split state and risk breaking the native RAW/GPU pipeline. Kotlin/Java should remain the Android platform integration layer.

## Screen gap matrix

| Screen / workflow | Verified source evidence | Current assessment | Next work |
|---|---|---|---|
| App launch / system UI | `CalibRawActivity.java`, `eframe_impl.rs`, `AndroidManifest.xml` | NativeActivity and Android safe-area handling exist. | Verify LumiRoom branding, edge-to-edge behavior, back handling, rotation and lifecycle on phone. |
| Library / photo grid | `LibraryStore.java`, `FileLibraryStore.java`, `TreeLibraryStore.java`, `ThumbnailCache.java`, UI library modules | Android-backed library, linked folders and thumbnail infrastructure exist. | Compare phone screen to reference: album entry, All Photos, grid density, sorting/filtering, selection toolbar, empty/loading/error states. |
| Import | `CalibRawActivity.java`, `StagedFileImporter.java`, `StorageManager.java`, FFI `android/library.rs` | Android document and library import infrastructure exists. | Test Photo Picker/SAF, multi-select, large RAW files, duplicate handling, permission revocation and interrupted imports. |
| Editor canvas | `develop_state.rs`, `eframe_impl.rs`, `preview_*.rs`, `canvas_gesture.rs` | Shared GPU preview/editor and portrait-specific state exist. | Verify preview fills the phone canvas, image fit/fill, pinch zoom, pan, compare gesture and top-bar reachability. |
| Edit tools | `develop_cards.rs`, `develop_state.rs`, pipeline modules | Tool groups and compact navigation exist. | Audit every visible adjustment against processing parameters; ensure touch slider, numeric entry, reset and value labels are usable at 360–440 dp widths. |
| Crop / geometry | `geometry.rs`, `geometry_edit.rs`, `area_tool.rs` | Geometry editing code exists. | Validate aspect ratios, rotate, straighten, grid overlays, touch handles and commit/cancel flow. |
| Masks / local edits | `mask_state.rs`, `mask_tool.rs`, `mask_properties.rs`, `brush_adjust.rs` | Mask editing infrastructure exists. | Verify brush, linear/radial gradients, mask list, per-mask adjustments, invert/delete and AI-selection availability on Android. |
| Retouch / AI | `inpainting.rs`, `ai_denoise.rs`, `crates/calibraw-ai` | AI tools are present in the shared codebase. | Verify model install/download UX, offline behavior, progress, cancellation, memory/thermal behavior and failure messaging on ARM64. |
| Presets | `presets.rs`, `luts.rs` | Preset workflow exists. | Verify browse/apply/favorite/intensity where supported, import/export, and persistence. |
| History / persistence | `edit_history.rs`, `persistence_state.rs`, `sidecar_persistence.rs`, FFI sidecars/XMP | Undo/history and non-destructive sidecar paths exist. | Test every adjustment after app kill/restart, undo/redo boundaries, external file changes and sidecar recovery. |
| Export | `export_state.rs`, `processing_export/`, Java `ExportPublisher.java`, FFI `android/export.rs` | Export pipeline and Android publishing bridge exist. | Verify JPEG/TIFF availability, dimensions, quality, color profile, metadata, file naming, share sheet and full-resolution memory use. |
| Settings / account / cloud | `ui_state.rs` and platform settings | Local editor settings exist; Adobe cloud/account parity is not part of this codebase. | Do not imply cloud sync or Adobe services. Define a separate optional LumiRoom sync architecture only if desired later. |

## First implementation priority

Do not add duplicate features just because Lightroom has them: first validate the existing Android implementation. The highest-value first code change is a phone-portrait UX pass across the Library and Editor navigation, followed by adjustment-panel touch ergonomics.

### Acceptance checklist for the first UI pass

- [ ] Main app label and in-app branding consistently say LumiRoom.
- [ ] Library and Editor have an obvious, reversible navigation path.
- [ ] Main controls are reachable one-handed in portrait.
- [ ] Tool rail and panel do not obscure the photo preview unnecessarily.
- [ ] Sliders have large touch targets and clear current values.
- [ ] System bars, gesture navigation and keyboard do not cover controls.
- [ ] Back button returns to the expected screen without discarding edits.
- [ ] Existing edit engine, sidecar format and desktop layouts remain intact.

## Evidence and limitations

The audit is based on the repository source and project documentation. Source presence does not prove runtime correctness or Lightroom-equivalent behavior. Device tests and side-by-side comparison with the user's installed Lightroom app are required before any feature is marked parity-complete.
