A one file project simulating sandcastle against the sea.
What it does
A GPU-accelerated 3D sandcastle simulator running entirely in the browser via Three.js WebGL shaders.

Core simulation (GPGPU ping-pong render targets)

Heightmap stored in a 256×256 float texture, updated every frame on the GPU
Angle of repose — sand avalanches realistically across 8 neighbors (cardinal + diagonal)
Dynamic water — full pipe-model fluid simulation (flux between cells, 4 sub-steps per frame)
Wave/tide system — shoaling waves that grow in shallow water, break, and erode the sand
Erosion + sediment transport — detachment, suspension, and deposition with slope-facing logic

Building tools

Freehand paint (add/dig sand)
Tower stamp (truncated cone, single click)
Wall stamp (segment extrusion, click-drag)


Visual layer

Sand mesh with wet/dry coloring and normal-mapped lighting
Water mesh with transparency, fresnel, foam streaks, crest highlights
Sky gradient dome
Orbit camera (right-drag to rotate, scroll to zoom, left-click paints)

UI controls
Brush size/strength, cohesion (repose angle), tide level, erosion rate, wave amplitude, wave cadence, tide-rising mode, pause, reset.
