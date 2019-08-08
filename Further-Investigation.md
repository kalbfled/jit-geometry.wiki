These are avenues to investigate the commercial viability of visibility precomputation.  I hope to find game engine and plug-in developers who would like to collaborate.

# Reduction of Overdraw

If visibility precomputation reduces overdraw, it would be useful even when on-demand delivery of geometry is not the objective.  It could become part of the game asset creation pipeline to speed up rasterization whether the game engine runs locally/offline or on a remote server streaming video.

## How to Test

Most mesh data structures support associating arbitrary data with vertices, edges, and faces.  Create view cell volumes or surfaces in the test scene, and compute the visible faces.  In the mesh data structure, for each face, store the indices of view cells from which the face is visible.  During rendering, the engine checks if a face is visible from the view cell in which the camera resides.  If not, no additional consideration is needed for that face.

Benchmark the frame rate and resource consumption for this process versus the same scene with no visibility precomputation.

# Dynamic Server

glTF is great for speed, but the specification explicitly states that it is not a streaming format, and I don't see an obvious way to create glTF files dynamically.  Creating a static glTF file for every combination of ways to traverse the view cells will not scale.

A format like OBJ could be stored in database rows and queried on demand, but would it be fast enough?

## How to Test

Implement a dynamic server with sufficiently low latency.