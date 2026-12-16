# Improvement proposals — BINARIO

These proposals preserve the existing trilingual guide, Three.js scene and SVG fallback.

## High priority
- Reduce duplication across the Russian, English and Italian pages by extracting shared behavior and maintaining translations as separate data. Keep existing URLs and visual output.
- Extend the existing source checks with browser tests for language navigation, key controls and the WebGL fallback. The baseline checks do not replace visual or runtime testing.
- Profile initial load, frame rate and mobile GPU usage before adding effects; preserve reduced-motion support and keyboard access.
- Review train specifications and travel information against operator sources and label dates of verification.

## Next
- Improve the 3D station and train details in stages; add camera presets, explanatory labels and a lighter mobile mode.
- Add an interactive route map or train comparison only when reliable, licensed data are available. Distinguish reference data from live timetables.
- Add screenshots for representative desktop and mobile views to catch visual regressions.
- Evaluate Astro or another static build system only if shared templates justify the extra build step.

## Language exploration
Use TypeScript gradually for train data and scene logic. GLSL can support custom materials; Rust/WASM is optional only for a measured computation bottleneck.
