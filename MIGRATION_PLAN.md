# Command & Conquer Generals – Migration Plan

This document outlines the tasks required to modernize the Command & Conquer Generals and Zero Hour source code.

## 1. Project Foundations
1. Create a dedicated fork for active development.
2. Inventory directory structure and build targets.
3. Define minimum supported platforms and toolchains (e.g., Windows 10/11, MSVC 2022; optional Linux/macOS with clang/LLVM).

## 2. Dependency Replacement & Preparation
4. Replace DirectX9 dependency with current DirectX SDK and update include/lib paths.
5. Acquire STLport 4.5.3, apply provided patch, and plan migration to modern C++ standard library.
6. Replace obsolete 3DSMax 4 SDK asset pipeline with Assimp/Blender-based tooling.
7. Evaluate NVASM and BYTEmark; stub or replace with modern benchmarking frameworks.
8. Replace RAD Miles Sound System with OpenAL or SDL_mixer and provide compatibility layer.
9. Integrate FFmpeg (or similar) for video playback, replacing Bink and adding conversion scripts.
10. Remove SafeDisk API hooks and adjust build scripts.
11. Substitute Miles Sound System "AsiMp3" with an open MP3 decoder (mpg123/libmad).
12. Replace GameSpy networking SDK with modern sockets/HTTP library or stub for single-player.
13. Integrate modern compression libraries for ZLib and LZH-Light.

## 3. Build System Migration
14. Convert legacy `rts.dsw` workspace via VS 2003 to a modern `.sln`, then upgrade to VS 2022.
15. Introduce CMake build scripts mirroring legacy configurations.
16. Expose third-party library paths through CMake options or environment variables.
17. Establish CI pipelines (GitHub Actions or similar) for Windows and optional Linux/macOS builds.

## 4. Code Modernization
18. Perform baseline compilation to reveal deprecated constructs.
19. Refactor code for C++17/20 compliance.
20. Introduce RAII and smart pointers to improve memory safety.
21. Audit for 64-bit readiness (pointer sizes, structure padding, file I/O).
22. Enable high warning levels and treat warnings as errors.
23. Add a unit test framework (GoogleTest or Catch2) for core subsystems.

## 5. Subsystem Migrations
24. Graphics/Rendering
    - Abstract DirectX8 calls behind a rendering interface.
    - Port to DirectX11/Vulkan/OpenGL.
    - Validate rendering in both Generals and GeneralsMD.
25. Audio
    - Implement new audio manager.
    - Convert existing audio assets.
    - Preserve 3D positional audio features.
26. Video Playback
    - Integrate FFmpeg decoder.
    - Transcode Bink assets.
    - Hook playback into UI.
27. Networking
    - Replace GameSpy API with modern networking layer.
    - Implement LAN/online matchmaking.
    - Secure traffic with contemporary protocols.
28. Toolchain & Asset Pipeline
    - Rebuild exporters using Assimp or Blender scripts.
    - Automate conversion of legacy W3D assets.
    - Update WorldBuilder and related tools.

## 6. Testing & QA
29. Run functional smoke tests for base game and expansion.
30. Create automated regression suite using deterministic replays or scripted missions.
31. Replace BYTEmark with modern performance profiling.
32. Maintain compatibility matrix across OS, GPU, and sound hardware.

## 7. Packaging & Distribution
33. Ensure binaries copy to `/Run/` directories.
34. Preserve or update Steam Workshop integration.
35. Review licenses for all distributed components.
36. Automate release packaging for debug and release builds.
