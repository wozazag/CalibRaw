# LumiRoom2 Lightroom Feature-Parity Track

This branch develops LumiRoom2 as an independent Android photo editor inspired by Lightroom Mobile, targeting broad feature and workflow parity.

## Branch strategy

- Base: `lumiroom/android-branding`
- Keep the existing CalibRaw rendering and RAW-processing baseline intact.
- Develop new Android-facing library, editing workflow, and UI changes here.
- Do not merge into the branding branch until builds and device tests pass.
- Implement original code and UI; do not copy Adobe Lightroom source code, assets, trademarks, or proprietary services.

## Target capability roadmap

1. Photo library and import
   - Android Photo Picker / Storage Access Framework
   - Grid, albums/folders, metadata, thumbnails, recent imports
   - Non-destructive edit records per asset

2. Core Develop controls
   - Exposure, contrast, highlights, shadows, whites, blacks
   - White balance, tint, vibrance, saturation
   - Clarity/texture/dehaze where supported by the processing pipeline

3. Color and tone
   - HSL/color mixer
   - Tone curves
   - Color grading
   - Before/after comparison and reset per control

4. Geometry
   - Crop, rotate, straighten, aspect ratios
   - Perspective/transform corrections where supported

5. Detail and optics
   - Sharpening and noise reduction
   - Lens correction and chromatic aberration controls where metadata/lens profiles permit

6. Masking and local adjustments
   - Brush, linear and radial gradients
   - Subject/sky/object/depth selection where existing AI models and Android runtime permit
   - Per-mask adjustment stacks

7. Presets and workflow
   - Presets, favorites, copy/paste settings
   - Edit history, undo/redo, non-destructive sidecar/project data
   - Batch apply where safe

8. Export and sharing
   - JPEG/TIFF export where supported, original RAW preservation
   - Output size, quality, color space and metadata options
   - Android share sheet

## Engineering gates

For each milestone:
- Inspect the existing Rust/wgpu/egui and Android integration before changing architecture.
- Prefer reusing existing processing operations over duplicating image-processing code.
- Keep long-running rendering and AI work off the Android UI thread.
- Add tests for edit-state serialization and processing parameter mapping.
- Run the Android ARM64 build and verify installation/startup on a Vulkan-capable device.
- Record unsupported controls honestly rather than exposing nonfunctional UI.

## First implementation milestone

Implement a Lightroom-inspired Android phone library and editor workflow in LumiRoom2, using the existing Rust/egui editor and RAW pipeline. Match the reference interaction patterns with original UI code and assets; validate each screen on-device before claiming parity.
