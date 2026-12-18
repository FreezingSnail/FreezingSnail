<div align="center">
  <img src="assets/hero.svg" alt="FreezingSnail terminal card with the Snailware logo" width="900">
</div>

I build games for tiny computers and the tools to make them.

### `$ ls ~/work/lowpoly-modler`

<div align="center">
  <img src="assets/lowpoly-modler.gif" alt="Turntable of a retro-lit low-poly space station built in Lowpoly Modler" width="360">
</div>

I built Lowpoly Modler as a sketchbook for retro-styled 3D: editable low-poly meshes, pixel textures painted directly on the surface, automatic UV packing, normal-map relief and rigid keyframe animation, ending in a clean GLB export. The same Vite, React and Three.js build runs in the browser and as a Tauri desktop app with native file dialogs, a live Aseprite link and an MCP scene bridge.

**[Open the browser demo](https://freezingsnail.github.io/lowpoly-modler/)** · [Source](https://github.com/FreezingSnail/lowpoly-modler)

### `$ ls ~/work/creaturegatherer`

| CreatureGathererFX | CreatureGathererTools |
| :---: | :---: |
| <img src="assets/creaturegatherer-battle.png" alt="CreatureGathererFX battle screen in 1-bit monochrome with two snail creatures and a move menu" width="360"> | <img src="assets/creaturegatherer-map-editor.png" alt="CreatureGathererTools desktop map editor with a tile map, tool palette and tabs for Blocks, Creature, Move, Layout and WFC" width="520"> |
| Creature-collecting game for the 128×64 Arduboy FX | Authoring workbench: map editor, script pane and WFC authoring |

CreatureGathererFX is a creature-collecting demake for Arduboy FX, and CreatureGathererTools is the desktop workbench behind it. In the tools I paint maps, write scripts and author Wave Function Collapse pieces and recipes. The Rust compiler and packer turn that content into C headers and packed bytecode, then lay out the FX image; on the Arduboy FX, a small C++ VM runs the bytecode from SPI flash. The toolchain keeps deterministic builds and byte-parity tests against the original Go reference implementation.

[CreatureGathererFX](https://github.com/FreezingSnail/CreatureGathererFX) · [CreatureGathererTools](https://github.com/FreezingSnail/CreatureGathererTools)

#### `$ cat notes/save-devlog.md`

**[How do you save 128 creatures with 2.5 KB of RAM?](https://github.com/FreezingSnail/CreatureGathererFX/blob/main/docs/save-devlog.md)** — The game keeps 128 individual creature records in the cartridge's save flash: two alternating 4 KB checkpoint sectors, a third journal sector for append-only changes, and a 32-byte RAM index that still resolves a creature in one flash read.

### `$ ls ~/work/sub-hauler`

<div align="center">
  <img src="assets/sub-hauler-title.png" alt="Sub-hauler title screen with a small submarine and the words press any button" width="384">
</div>

I made Sub-hauler for Arduboy FX and Mini: pilot a sub through flooded caves, dock gently at undersea stations, haul freight, recover four salvaged tools and bring the Deep Relay back online. The game targets 60 FPS, with rules kept as host-tested C++ and a native 1-bit renderer for the 128×64 screen.

On **Nov 12, 2026**, the build measured **28,804 B program flash** and **1,623 B static RAM**. A **938-frame** complete-flight probe (94 cold, 844 warm) across all four areas peaked at **12,468 µs** with **zero 16 ms deadline misses**, as recorded in the platform notes.

[Source](https://github.com/FreezingSnail/sub-hauler) · [Release v1.0.1](https://github.com/FreezingSnail/sub-hauler/releases/tag/v1.0.1) · [Platform notes](https://github.com/FreezingSnail/sub-hauler/blob/main/docs/platform.md)

### `$ cat specialties.txt`

- **Embedded systems** — Arduboy FX/Mini firmware in C++ with SPI-flash paging, 1-bit rendering and budgets measured in bytes.
- **Compilers & runtimes** — Rust authoring/compiler pipeline and FX packer feeding a C++ bytecode VM, plus a deterministic Wave Function Collapse solver.
- **Graphics & creative tools** — browser and desktop 3D modeling, pixel texturing, UV atlases, normal maps, animation and GLB export in TypeScript and Three.js; native 1-bit game rendering.
- **Testing** — host rule tests, headless device suites, deterministic generation checks and byte-parity tests.
- **Performance** — frame-deadline probes and hard flash/RAM limits on tiny hardware.

<sub>Antarctica · [wobpager](https://freezingsnail.github.io/) · [github.com/FreezingSnail](https://github.com/FreezingSnail)</sub>
