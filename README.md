# 百度地图 RTOS Skills

[English](README_EN.md)

本仓库提供面向 **百度地图 RTOS SDK（mapsdk-rtos）** 的 AI Coding Agent Skills。原先由 `mapsdk-rtos-app-sdk` 同时覆盖接入开发和问题排查；现拆分为两个职责清晰、可配合使用的 Skill。

## Skills 概览

| Skill | 适用场景 |
| --- | --- |
| [mapsdk-rtos-app-sdk](skills/mapsdk-rtos-app-sdk/) | RTOS 地图应用接入、平台移植与业务 API 开发 |
| [mapsdk-rtos-app-debug](skills/mapsdk-rtos-app-debug/) | 编译、链接、运行日志及地图运行异常排查 |

### mapsdk-rtos-app-sdk：应用集成与平台移植

帮助应用开发者使用 SDK 交付物开发地图应用并完成平台适配，涵盖：

- `includes/` 公开 API、`common/` 平台移植契约与 `libmapsdk.a` 的配套使用
- License 鉴权、初始化顺序、线程模型及最小可编译适配骨架
- Canvas、图片、网络及平台接口适配
- 地图控制、多实例、覆盖物、检索、路线规划、离线地图和导航
- 场景识别 mecp，以及红绿灯和无路线巡航等能力

集成规范和 API 用法以该 Skill 为准；涉及具体编译、链接或运行故障时，转用 `mapsdk-rtos-app-debug`。

### mapsdk-rtos-app-debug：接入问题排查

面向已经接入 SDK 的应用工程，按阶段定位问题：

- **编译与链接**：工具链及 `.a` 匹配、头文件搜索路径、未定义符号、重复定义等
- **运行问题**：结合 SDK 日志排查白屏、Marker 或文字不显示、位置偏移、检索回调缺失、导航不推进、离线包不生效及崩溃等现象

排查时先提供第一条报错、编译器与架构参数；运行问题需提供从 `BaseApi::SetPackageName` 开始且未截断的 DEBUG 日志。

## 适用环境

- **平台**：RTOS / 桌面模拟器（rtos-map-simulator）
- **开发语言**：C / C++
- **SDK**：mapsdk-rtos
- **核心能力**：地图、检索、导航、离线地图及 mecp 场景识别

适用于使用 `includes/` 下公开 API、实现 `common/` 平台移植契约的 RTOS 地图应用开发。**输入坐标系必须为 GCJ02**；WGS84 等其它坐标系须由应用侧先转换。

## 目录结构

```
rtos-skills/
├── README.md
├── README_EN.md
├── CHANGELOG.md
└── skills/
    ├── mapsdk-rtos-app-sdk/
    │   ├── SKILL.md
    │   └── references/       # 接入、移植、API 与示例
    └── mapsdk-rtos-app-debug/
        ├── SKILL.md
        └── references/       # 编译/链接报错与运行日志排查
```

## 使用方式

克隆仓库后，将需要的 Skill 目录分别链接或复制到 AI 助手的 Skills 目录。建议两个 Skill 都注册，以覆盖接入和后续排障：

```bash
git clone https://github.com/baidu-maps/rtos-sdk-skills.git
cd rtos-sdk-skills
```

**Claude Code（本地）**

```bash
ln -sfn "$(pwd)/skills/mapsdk-rtos-app-sdk" ~/.claude/skills/mapsdk-rtos-app-sdk
ln -sfn "$(pwd)/skills/mapsdk-rtos-app-debug" ~/.claude/skills/mapsdk-rtos-app-debug
```

**Cursor**

```bash
ln -sfn "$(pwd)/skills/mapsdk-rtos-app-sdk" ~/.cursor/skills-cursor/mapsdk-rtos-app-sdk
ln -sfn "$(pwd)/skills/mapsdk-rtos-app-debug" ~/.cursor/skills-cursor/mapsdk-rtos-app-debug
```

在对话中，集成、移植或 API 开发问题使用 `mapsdk-rtos-app-sdk`；编译、链接和运行故障使用 `mapsdk-rtos-app-debug`。

## 参考文档

- [mapsdk-rtos-app-sdk/SKILL.md](skills/mapsdk-rtos-app-sdk/SKILL.md) — 接入前确认项、交付物、编译规则、坐标系与全局硬规则
- [adapter-skeleton.md](skills/mapsdk-rtos-app-sdk/references/adapter-skeleton.md) — 最小可编译适配骨架
- [adapter-build.md](skills/mapsdk-rtos-app-sdk/references/adapter-build.md) — 平台移植契约与 Canvas 适配
- [init-auth.md](skills/mapsdk-rtos-app-sdk/references/init-auth.md) — 初始化、鉴权与线程模型
- [overlay-map-control.md](skills/mapsdk-rtos-app-sdk/references/overlay-map-control.md) — 地图状态、覆盖物、触摸与多实例
- [search-navi-offline.md](skills/mapsdk-rtos-app-sdk/references/search-navi-offline.md) — 检索、导航与离线地图
- [mecp.md](skills/mapsdk-rtos-app-sdk/references/mecp.md) — 场景识别
- [demo.md](skills/mapsdk-rtos-app-sdk/references/demo.md) — 可运行示例
- [mapsdk-rtos-app-debug/SKILL.md](skills/mapsdk-rtos-app-debug/SKILL.md) — 排障入口与信息收集要求
- [build-errors.md](skills/mapsdk-rtos-app-debug/references/build-errors.md) — 编译与链接报错
- [runtime-logs.md](skills/mapsdk-rtos-app-debug/references/runtime-logs.md) — 运行日志与现象

## 许可证

本项目为百度内部项目，仅供授权使用。
