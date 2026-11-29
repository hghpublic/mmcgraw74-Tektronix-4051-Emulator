# Session History - 2026-11-27

## Starting release WASM with Extended WebGPU

- Rebuilt the release `wasm32-unknown-unknown` library and regenerated web bindings with `wasm-bindgen` 0.2.130.
- Started the local static server on port 8000 and opened `http://127.0.0.1:8000/dev/src/4051-Emulator/rs/4051-Emulator-rs/platforms/wasm/browser/?renderer=extended&build=20261127-1933`.
- Started the emulator and verified Extended WebGPU is active and the BASIC prompt is detected.
- Generated WASM and binding files are Git-ignored under `target/`; no application source changed.

## Investigating slow Flash Drive imports

- The live Flash Drive directory has 91 files totaling 1,940,296 bytes, matching the repository's 91-file `web/FlashDrive/Battlestar` fixture folder.
- Reproduced that exact batch in three fresh headless Chromium pages with release WASM. After Playwright file selection completed, imports reached the final success status in 32, 34, and 35 ms; worker time was 27, 26, and 26 ms. This excludes real browser file-picker navigation/selection and does not reproduce the reported delay.
- Traced the import flow: one processing status, a newly created module worker with its own WASM initialization, sequential `await file.arrayBuffer()` reads, selection preparation, return to the main thread, storage import, and directory render. No per-file progress is displayed. Multiple byte copies add scaling cost for larger payloads, though the observed 1.94 MB set is fast locally.
- Exact cause remains unestablished. Distinguish picker time from post-picker processing at the next occurrence; record the `Processing ...` status, duration, count/total bytes, ZIP presence, and storage location. No code changed.
