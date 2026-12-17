# 编译与链接报错

报错原文按 GCC（arm-none-eabi-g++）给出，Clang 写法附在括号里。契约要求见 skill `mapsdk-rtos-app-sdk` 的 `references/adapter-build.md`，可编译骨架见同目录 `adapter-skeleton.md`。

## 1. `.a` 与工具链是否匹配

链接报 `file format not recognized`、大量 SDK 符号未定义、链接通过但 `std::string` 参数错乱或运行期诡异崩溃时，先核对。不匹配时向 SDK 方要按你的工具链构建的库，**禁止**打补丁绕过。

| 检查 | 命令 | 应当看到 |
|------|------|------|
| 格式与架构 | `ar x libmapsdk.a auth_license_api.o && file auth_license_api.o` | 与目标一致，如 `ELF 32-bit LSB relocatable, ARM`；`Mach-O` / `x86-64` 是主机（模拟器）库 |
| C++ 标准库 | `nm -C libmapsdk.a \| grep -m3 'std::__'` | `std::__cxx11::` 为 libstdc++，`std::__1::` 为 libc++，须与应用一致 |

`nm` 用目标工具链自带的；主机 Mach-O 库用 `llvm-nm`。索取 `.a` 时提供编译器与版本、完整架构参数、C++ 标准库和需要的功能。

## 2. 编译期

| 报错 | 原因与修改 |
|------|------|
| `fatal error: ../base/v_point.h: No such file or directory`（Clang：`file not found`） | 只加了 `-Iincludes -Icommon`。两个目录都要连同所有子目录加 `-I`，见 skill `mapsdk-rtos-app-sdk` 的 `SKILL.md § 编译` |
| `expected class-name before '{' token`（Clang：`unknown class name 'CanvasContextCommonInterface'`） | Canvas 基类没写命名空间，改为 `baidu::rtos_map::view::CanvasContextCommonInterface` |
| `invalid new-expression of abstract class type 'X'`，后跟 `because the following virtual functions are pure within 'X':` | 纯虚函数没写全，按 `note:` 列出的名字补；Canvas 最常漏 `setCanvas(void*)` |
| `invalid application of 'sizeof' to incomplete type 'MapMutexImpl::Impl'` | 少写了 `class MapMutexImpl::Impl {};`（Thread / File / MsgQueue 同理） |
| `qualified name does not name a class before '{' token` | 给没有嵌套 `Impl` 的 `MapClockImpl` / `MapFileUtilImpl` 写了 `class X::Impl {};`，删掉 |
| `conflicting declaration of '...' with 'C' linkage` | 给 `BNetwork_*` 加了 `extern "C"`，去掉 |

## 3. 链接期

未定义的符号先看属于谁：

| 符号 | 原因与修改 |
|------|------|
| 平台契约：`bd_map_*`、`Map*Impl`、`*_platform_util::*`、`BNetwork_*`（在 `common/` 里能找到声明） | 没实现，或实现文件没加进构建。按头文件实现，清单见 `adapter-skeleton.md`。`MapTimerImpl` 只在 `.a` 含红绿灯功能时要求，`BNetwork_websocket*` 只在开启巡航长连接时要求 |
| SDK 公开 API：`baidu::rtos_map::...`、`baidu_search::...` | `.a` 没链上（或排在引用它的 `.o` 之前），或 `.a` 不匹配，见 § 1 |

三种特殊写法：

- **`vtable for MapClockImpl` 未定义**：`getMillisecond()` 写成了 inline 或写在头文件里，挪到 `.cpp`。
- **`multiple definition of 'bd_map_xxx'`（Apple ld：`duplicate symbol`）同时一批其它平台前缀的函数未定义**：5 个 `bd_map_*` 少实现了一个，链接器从 `.a` 里拉进了内置平台的转发实现。常漏 `bd_map_log`、`bd_map_malloc`、`bd_map_free`。5 个都实现后仍报，说明 `.a` 是给别的平台构建的。
- **自己实现了仍报未定义**：`nm -C 你的.o | grep <函数名>` 对比报错里的签名。你的 `.o` 里没有，说明实现文件没参与链接；名字一样而参数类型不同，说明工具链不匹配，见 § 1；`BNetwork_*` 等 C++ 契约被写成了 C 名字（加了 `extern "C"` 或放在 `.c` 里）也会这样。
