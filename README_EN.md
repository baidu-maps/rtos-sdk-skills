# Baidu Map RTOS Skills

[中文](README.md)

This repository provides AI Coding Agent Skills for the **Baidu Map RTOS SDK (mapsdk-rtos)**. The original `mapsdk-rtos-app-sdk` covered both integration development and troubleshooting; these responsibilities are now split into two focused Skills that can be used together.

## Skills

| Skill | Use case |
| --- | --- |
| [mapsdk-rtos-app-sdk](skills/mapsdk-rtos-app-sdk/) | RTOS map application integration, platform porting, and API development |
| [mapsdk-rtos-app-debug](skills/mapsdk-rtos-app-debug/) | Build, link, runtime-log, and map behavior troubleshooting |

### mapsdk-rtos-app-sdk: application integration and platform porting

Helps application developers use the SDK deliverables to build map applications and adapt them to their platform. It covers:

- Coordinated use of the public APIs under `includes/`, platform porting contracts under `common/`, and `libmapsdk.a`
- License authentication, initialization order, threading model, and a minimal compilable adapter skeleton
- Canvas, image, network, and platform-interface adapters
- Map control, multiple instances, overlays, search, route planning, offline maps, and navigation
- Scene recognition (mecp), traffic lights, and route-free cruise capabilities

Use this Skill for integration rules and API usage. For specific build, link, or runtime failures, use `mapsdk-rtos-app-debug`.

### mapsdk-rtos-app-debug: SDK integration troubleshooting

Helps diagnose issues in applications that have already integrated the SDK:

- **Compile and link** — toolchain and `.a` compatibility, header search paths, undefined symbols, duplicate definitions, and related errors
- **Runtime** — use SDK logs to investigate blank maps, missing markers or text, shifted coordinates, missing search callbacks, navigation that does not advance, offline packages not taking effect, crashes, and other symptoms

For build issues, provide the first error and the compiler and architecture flags. For runtime issues, provide complete, untruncated DEBUG logs starting from `BaseApi::SetPackageName`.

## Requirements

- **Platform**: RTOS / desktop simulator (rtos-map-simulator)
- **Language**: C / C++
- **SDK**: mapsdk-rtos
- **Core capabilities**: maps, search, navigation, offline maps, and mecp scene recognition

These Skills are intended for RTOS map application development using the public APIs under `includes/` and implementing the platform porting contracts under `common/`. **Input coordinates must be GCJ02**; convert WGS84 and other coordinate systems in the application first.

## Directory structure

```
rtos-skills/
├── README.md
├── README_EN.md
├── CHANGELOG.md
└── skills/
    ├── mapsdk-rtos-app-sdk/
    │   ├── SKILL.md
    │   └── references/       # Integration, porting, APIs, and examples
    └── mapsdk-rtos-app-debug/
        ├── SKILL.md
        └── references/       # Compile/link errors and runtime-log troubleshooting
```

## How to use

After cloning the repository, link or copy each Skill directory to your AI assistant's Skills directory. Registering both is recommended to cover integration and subsequent troubleshooting:

```bash
git clone https://github.com/baidu-maps/rtos-sdk-skills.git
cd rtos-sdk-skills
```

**Claude Code (local)**

```bash
ln -sfn "$(pwd)/skills/mapsdk-rtos-app-sdk" ~/.claude/skills/mapsdk-rtos-app-sdk
ln -sfn "$(pwd)/skills/mapsdk-rtos-app-debug" ~/.claude/skills/mapsdk-rtos-app-debug
```

**Cursor**

```bash
ln -sfn "$(pwd)/skills/mapsdk-rtos-app-sdk" ~/.cursor/skills-cursor/mapsdk-rtos-app-sdk
ln -sfn "$(pwd)/skills/mapsdk-rtos-app-debug" ~/.cursor/skills-cursor/mapsdk-rtos-app-debug
```

Use `mapsdk-rtos-app-sdk` for integration, porting, and API-development questions; use `mapsdk-rtos-app-debug` for compile, link, and runtime failures.

## References

- [mapsdk-rtos-app-sdk/SKILL.md](skills/mapsdk-rtos-app-sdk/SKILL.md) — Prerequisites, deliverables, build rules, coordinate system, and global requirements
- [adapter-skeleton.md](skills/mapsdk-rtos-app-sdk/references/adapter-skeleton.md) — Minimal compilable adapter skeleton
- [adapter-build.md](skills/mapsdk-rtos-app-sdk/references/adapter-build.md) — Platform porting contracts and Canvas adapter
- [init-auth.md](skills/mapsdk-rtos-app-sdk/references/init-auth.md) — Initialization, authentication, and threading model
- [overlay-map-control.md](skills/mapsdk-rtos-app-sdk/references/overlay-map-control.md) — Map state, overlays, touch, and multiple instances
- [search-navi-offline.md](skills/mapsdk-rtos-app-sdk/references/search-navi-offline.md) — Search, navigation, and offline maps
- [mecp.md](skills/mapsdk-rtos-app-sdk/references/mecp.md) — Scene recognition
- [demo.md](skills/mapsdk-rtos-app-sdk/references/demo.md) — Runnable examples
- [mapsdk-rtos-app-debug/SKILL.md](skills/mapsdk-rtos-app-debug/SKILL.md) — Troubleshooting entry point and required diagnostic information
- [build-errors.md](skills/mapsdk-rtos-app-debug/references/build-errors.md) — Compile and link errors
- [runtime-logs.md](skills/mapsdk-rtos-app-debug/references/runtime-logs.md) — Runtime logs and symptoms

## License

This is an internal Baidu project for authorized use only.
