---
title: Game Dev Vocabulary
publish_date: 2026-12-06
last_updated: 2026-12-06
description: A working vocabulary of game development, systems, and rendering concepts for prompting AI agents
status: draft
tags:
  - game-dev
  - reference
---
Learn new words. You can only ask for what you can imagine.

A vocabulary list shared by [Ziwen](https://x.com/ziwenxu_) (building on [Poteto's](https://x.com/poteto) "learn new words" post) for feeding AI agents when building games. Knowing the term is what lets you ask for the behaviour.

Source: https://x.com/i/status/2129676297951322265

## Game feel

- Coyote time
- Jump buffering
- Input buffering
- Hitstop
- Impact frame
- Screen shake / trauma
- Camera lead / look-ahead
- Camera damping / smoothing
- Acceleration curves
- Deceleration / friction curves
- Air control
- Variable jump height
- Apex hang / gravity modulation
- Fast fall
- Corner correction
- Ledge forgiveness
- Step-up / step offset
- Slope handling
- Animation cancelling
- Animation principles (anticipation, follow-through, overshoot)
- Squash and stretch
- Easing curves
- Root motion
- Motion matching
- Inverse kinematics (IK) / foot planting
- Procedural animation
- Ragdoll / active ragdoll
- Juice
- Feedback layering (sound + visual + haptic)
- Haptics / rumble
- Adaptive triggers
- Aim assist / magnetism
- Input dead zones / response curves
- Turn rate / sensitivity curves
- Readability / telegraphing
- Weight / heft
- Momentum preservation

## Fun and motivation

- Core loop
- Meta loop
- Flow
- Emergence
- Systemic design
- Affordance
- Signifiers
- Discoverability / secrets
- Variable reward
- Intrinsic vs extrinsic motivation
- Mastery curve
- Difficulty curve / pacing
- Rubber-banding (difficulty)
- Risk vs reward
- Meaningful choice
- Player agency
- Player expression
- Sandbox / toybox
- Environmental storytelling
- Ambient life
- Points of interest density
- Weenies / landmarks (navigation magnets)
- Golden path
- Breadcrumbing
- Onboarding / first-time user experience (FTUE)
- Teach by doing
- Diegetic UI
- Social presence
- Collections / completionism
- Daily rhythm / day-night routines
- Photo mode
- Replayability

## Responsiveness

- Perceived latency
- Optimistic UI
- Graceful degradation
- Progressive enhancement
- Skeleton screens / placeholders
- Instant feedback
- Debounce / throttle
- Prefetching
- Loading masking (corridors, elevators, fades)

## Interface

- Progressive disclosure
- Information scent
- Visual hierarchy
- Gestalt principles
- Fitts's law
- Hick's law
- Recognition over recall
- Consistency / standards
- Mental model
- Wayfinding
- Minimap / compass
- Waypoints / markers
- Contextual prompts
- Focus states / controller navigation
- Readable text at distance (legibility)
- Safe area / overscan
- Accessibility (remapping, subtitles, colour-blind modes, motion comfort)
- Localization

## Responsiveness and multiplayer

- Client-side prediction
- Server reconciliation
- Rubber-banding (network)
- Entity interpolation
- Extrapolation / dead reckoning
- Lag compensation / rewind
- Rollback netcode
- Authoritative server
- Tick rate
- Snapshot compression / delta encoding
- Interest management / relevancy
- Jitter buffer
- Clock synchronization
- Input-to-photon latency
- Bandwidth budget
- Cheat resistance
- Systems correctness
- Liveness
- Deadlock freedom
- Livelock
- Starvation
- Race conditions
- Linearizability
- Serializability
- Eventual consistency
- Idempotency
- Atomicity
- Determinism
- Fixed timestep
- Floating-point determinism
- Large-world coordinates / origin rebasing
- Invariants
- Vacuously true
- Fuzzing
- Property-based testing
- Golden / snapshot tests
- Regression gates

## Performance

- Frame budget
- Frame pacing
- Percentile frame times (p99 / 1% lows)
- Hitches / stutter
- CPU-bound vs GPU-bound
- Bandwidth-bound / fill-rate-bound
- Draw calls
- State changes
- Instancing / batching
- GPU-driven rendering
- Indirect draws
- LOD (level of detail)
- HLOD
- Impostors
- Culling (frustum, occlusion, distance, small-object)
- Hierarchical Z-buffer (HZB)
- Streaming
- Asset compression (texture, mesh)
- Shader precompilation / pipeline cache
- Shader permutations
- Register pressure / occupancy
- Async compute
- Time slicing / amortization
- Job system / multithreading
- Data-oriented design / cache locality
- Memory pools / allocation-free frames
- Dynamic resolution / upscaling
- Variable rate shading (VRS)
- Profiling / GPU timers
- Overdraw
- Thermal throttling

## Light

- PBR (physically based rendering)
- Linear colour space
- HDR rendering
- Global illumination (GI)
- Multi-bounce GI
- Path tracing
- Ray tracing (hardware ray queries)
- BVH / BLAS / TLAS
- Radiance cache / irradiance cache
- DDGI (dynamic diffuse GI probes)
- Surfels
- Voxel GI
- Screen-space GI (SSGI)
- ReSTIR (DI / GI)
- Importance sampling
- Next-event estimation
- Russian roulette
- Light probes / reflection probes
- Image-based lighting (IBL)
- Area lights
- Photometric lights / IES profiles
- Light clustering / tiled lighting
- Emissive surfaces
- Caustics
- Physically based sun and sky intensity

## Shadows and darkness

- Shadow maps
- Cascaded shadow maps
- Virtual shadow maps
- Ray-traced shadows
- PCF / PCSS soft shadows
- Contact shadows
- Shadow bias / acne / peter-panning
- Ambient occlusion (SSAO / GTAO / RTAO)
- Specular occlusion
- Bent normals
- Capsule shadows (characters)

## Materials and surfaces

- BRDF
- GGX / microfacet model
- Multi-scatter / energy compensation
- Clear coat
- Sheen
- Anisotropy
- Subsurface scattering (SSS)
- Translucency / transmission
- Thin-film interference
- Fresnel
- Roughness / metalness workflow
- Normal mapping
- Parallax occlusion mapping (POM)
- Displacement / tessellation
- Detail maps
- Triplanar mapping
- Texture bombing / anti-tiling
- Decals
- Weathering / wear masks
- Wetness / puddles
- Snow / dust accumulation
- Texel density
- Virtual texturing
- Scanned / photogrammetry materials
- Material layering / blending

## Reflections

- Screen-space reflections (SSR)
- Ray-traced reflections
- Planar reflections
- Reflection probes / box projection
- Glossy reflections
- Hybrid reflections (screen-space + ray traced + probe fallback)

## Sky, air and water

- Physically based sky / atmospheric scattering
- Aerial perspective
- Volumetric fog / froxels
- God rays / light shafts
- Volumetric clouds
- Participating media
- Height fog
- Rain / rain streaks / splashes
- FFT ocean
- Foam / whitecaps
- Shoreline wetness
- Underwater scattering / absorption
- Refraction

## Camera

- Tone mapping (ACES / AgX)
- Exposure / eye adaptation
- Colour grading / LUT
- White balance
- Physical camera (aperture, shutter, ISO)
- Depth of field / bokeh
- Motion blur
- Bloom / glare
- Lens flare
- Chromatic aberration
- Vignetting
- Film grain / sensor noise
- Lens distortion
- Halation
- Image stability
- TAA (temporal anti-aliasing)
- TAAU / temporal upscaling
- MSAA / FXAA / SMAA
- Ghosting
- Disocclusion
- Motion vectors
- Denoising (SVGF / a-trous)
- Specular aliasing
- Mip mapping
- Anisotropic filtering
- Temporal stability / flicker
- Blue noise / dithering

## Geometry and detail

- Virtualized geometry / meshlets
- Mesh shaders
- Alpha to coverage
- Alpha testing vs alpha blending
- Order-independent transparency
- Hair and fur strands
- Cloth simulation
- Skinning / blend shapes
- Silhouette detail
- Bevelled edges / edge wear

## Nature

- Foliage translucency
- Wind animation (trunk, branch, leaf)
- Grass blades
- Procedural scattering
- Biome / ecotope rules
- Tree growth models (space colonization, L-systems)
- Leaf litter
- Terrain blending (objects into ground)
- Erosion / hydrology

## Audio

- Spatial audio / HRTF
- Occlusion / obstruction
- Reverb zones / convolution reverb
- Doppler effect
- Ambience beds
- Randomized variation (pitch, volume)
- Audio LOD
- Adaptive / dynamic music
- Sound priority / voice limiting

## Production and quality

- Kill switches / feature flags
- A/B captures
- Blind review
- Reference matching (photo targets)
- Look development
- Telemetry / heatmaps
- Playtesting
- Crash reporting
- Bisecting regressions
- Visual regression testing
