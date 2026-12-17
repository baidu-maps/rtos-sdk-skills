---
name: mapsdk-rtos-app-debug
description: 百度地图 RTOS SDK（mapsdk-rtos）接入排障。接入方集成 mapsdk-rtos 时出现编译报错、链接报错（undefined reference、multiple definition、file format not recognized、Undefined symbols for architecture）、运行日志里的 SDK 报错，或出现白屏、Marker 图标不显示、文字不显示、位置偏移、Create 返回 0、检索回调不来、导航不推进、红绿灯 / 巡航不工作、离线包不生效、偶发崩溃等现象时，必须使用本 skill。
---

# mapsdk-rtos 接入排障

**适用**：接入方拿着交付的 `includes/`、`common/`、`libmapsdk.a`，遇到编译、链接或运行问题。
**不适用**：写接入代码（用 skill `mapsdk-rtos-app-sdk`，接入规则以它为准）；mecp（见该 skill 的 `references/mecp.md`）；修改 SDK 内部实现。

## 先要到这些信息

1. **第一条**报错原文。编译看第一个 `error:`，链接看第一个 `undefined reference` / `multiple definition` / `file format`。
2. 编译器与版本、架构参数（`-mcpu` / `-march` / `-mfloat-abi` / `-mfpu`）、C++ 标准库、`-std=`。
3. 运行问题：`bd_map_log` 已接到平台日志并放开 DEBUG 级，日志从 `BaseApi::SetPackageName` 开始、不截断。很多关键日志只有 DEBUG 级。

## 按阶段定位

| 阶段 | 查 |
|------|------|
| 编译、链接 | [build-errors.md](references/build-errors.md) |
| 运行 | [runtime-logs.md](references/runtime-logs.md)：先按日志关键字找，没有相关日志时看"没有日志的现象" |

## 排障规则

| 必须 | 禁止 |
|------|------|
| 链接问题先核对 `.a` 与工具链是否匹配 | `.a` 不匹配时用弱符号、空实现、改头文件绕过 |
| 编译报错按第一条修，修完重新编译再看 | 一次看几十条报错逐条猜 |
| 编译器提示 `did you mean` 时先核对本 skill | 照搬提示（`LicenseErrorCode::ERROR` 会被提示成 `NO_ERROR`，含义相反） |
| 结论给出依据：哪条报错、哪行日志、哪个命令的输出 | 没有日志就推断原因 |

`MapViewApi` 收到无效 handle 时静默返回，不打日志。所有地图调用都没效果时，先确认用的是 `Create()` 的返回值且非 0。
