# 平台移植契约与 Canvas 适配

契约以交付的 `common/` 目录为准，作为 `-I` 根之一，**须连同其所有子目录一起加**。

集成新平台须提供以下全部实现：

1. C 平台契约（`common/platform_adapter.h`）—— 内存 / 日志 / task id。**缺任意一项链接失败**
2. C++ 适配类（`common/base/*Impl.h`）—— 线程 / 锁 / 信号量 / 事件 / 消息队列 / 定时器 / 时钟 / 文件。**缺必需项链接失败**
3. 平台 util 自由函数（`common/{base,device,compass,location}/*PlatformUtil.h`）。**缺任意一项链接失败**
4. 网络契约（`common/fetch/network_fetch.h`）—— `BNetwork_*`。**缺任意一项链接失败**
5. Canvas 契约（`common/canvas/common/CanvasContextCommonInterface.h`）。**不参与链接**：纯虚函数必须全部定义；全部定义后即使功能不对也能链接，缺陷表现为白屏 / 图形错乱
6. 图片契约（`common/image/ImageProviderCommonInterface.h`）。**不产生链接符号**，未注册时图片永久不加载

按 `.a` 包含的功能另需：含红绿灯功能时 `MapTimerImpl`（§ 2）；开启巡航长连接时 WebSocket 契约（§ 4.1）。是否包含见 § 7.2。**缺任意一项链接失败**。

**六项的可编译空骨架见 [adapter-skeleton.md](adapter-skeleton.md)**：先粘骨架、编译链接通过，再按本文各节的要求逐项换成真实实现。

另见 § 7：`.a` 与目标环境的匹配。

> **线程约定**：除 `MapViewApi::RequestRender` 可在独立渲染线程调用外，其他所有 SDK 接口调用都必须在 SDK 主线程执行。进入 SDK 的平台推送数据也须先切到该线程再交付——定位 / 罗盘（`subscribeLocation` / `subscribeCompass`、`CVLocation` / `CVCompass`）、`MapTimerImpl` 回调、`BNetwork_fetch` 回调、`BNetwork_websocket*` 回调。该线程同时是调用 `MapViewApi`、执行 Canvas 绘制的线程。SDK 内部按此约定不加锁。

---

## 1. C 平台契约（`common/platform_adapter.h`）

骨架见 [adapter-skeleton.md § `platform_adapter_impl.c`](adapter-skeleton.md)。

**5 个函数必须全部提供实现**，函数体可以只有一行转调。

| 函数 | 实现要求 |
|------|---------|
| `void* bd_map_malloc(unsigned int size)` | 转调平台 `malloc` |
| `void* bd_map_realloc(void* ptr, unsigned int size)` | 转调平台 `realloc`。实测未见任何符号引用它，漏了不会报错，但仍建议实现以防后续 SDK 版本使用 |
| `void bd_map_free(void* ptr)` | 转调平台 `free` |
| `unsigned int bd_map_get_current_task_id()` | 返回任务/线程 ID；取不到就 `return 0` |
| `void bd_map_log(BDLogLevel, const char* file, int line, const char* fmt, ...)` | 转到平台日志。不实现将无法排障 |

`BDLogLevel`：`BD_LOG_NONE/FATAL/ERROR/WARN/INFO/DEBUG/VERBOSE`。

- **禁止**指望这套接口接管 SDK 的全部内存：它只覆盖一部分分配。需要全局内存池或内存统计的平台，另外在链接期替换全局 `operator new/delete`。
- 落地：新建一个 `.c/.cpp` 实现这 5 个函数，加进构建即可，不改 `platform_adapter.h`。

---

## 2. C++ 适配类（`common/base/*Impl.h`）

骨架见 [adapter-skeleton.md § `base_impl.cpp`](adapter-skeleton.md)。

每个 `*Impl` 继承 `common/base/common/` 下对应的纯虚接口（pImpl 模式，头文件已给出声明），应用提供 `.cpp` 实现。方法签名与语义以头文件为准。

| 契约类 | 抽象接口 | 是否必需 |
|------|------|------|
| `MapMutexImpl` | `MutexCommonInterface` | **必需** |
| `MapThreadImpl` | `ThreadCommomInterface`（SDK 拼写为 "Commom"） | **必需**，含 `start/stop/resume/detach/exit/delay/yield/id` |
| `MapClockImpl` | `ClockCommonInterface` | **必需**；`getMillisecond()` 返回 **UNIX 纪元毫秒** |
| `MapFileImpl` | `FileCommonInterface` | **必需** |
| `MapFileUtilImpl` | `FileUtilCommonInterface` | **必需** |
| `MapMsgQueueImpl` | `MsgQueueCommonInterface` | **必需** |
| `MapSemaphoreImpl` | `SemaphoreCommonInterface` | 当前版本用不到，**不需要写** |
| `MapEventImpl` | `EventCommonInterface` | 当前版本用不到，**不需要写** |
| `MapTimerImpl` | `TimerCommonInterface` | `.a` 含红绿灯功能时**必需**；回调必须投递到 SDK 主线程执行（与 `BNetwork_fetch` 回调同一线程），`stop()` 或析构后不得再回调，包括已排队未执行的那次 |

- `MapMutexImpl` / `MapThreadImpl` / `MapFileImpl` / `MapMsgQueueImpl` 的头文件声明了嵌套 `class Impl;`，**必须给出定义**（`class MapMutexImpl::Impl {};` 这样一行）。`MapClockImpl` / `MapFileUtilImpl` 没有嵌套 `Impl`，**不要**为它们写这一行。
- `MapClockImpl::getMillisecond()` **必须定义在 `.cpp` 里**，不能写成 inline 或放在头文件里。
- `MapFileUtilImpl::readdir(dir_name, outNames)` 只返回文件名（不含路径、不递归），目录不存在时返回 `false`。
- `MapClockImpl::getMillisecond()` 返回开机 tick 时 License 离线宽限期判断不正确，见 [init-auth.md § License 离线宽限期](init-auth.md)。

---

## 3. 平台 util 自由函数

骨架见 [adapter-skeleton.md § `platform_util_impl.cpp`](adapter-skeleton.md)。

| 头文件 | 必须提供的函数 |
|--------|------|
| `common/base/ThreadPlatformUtil.h` | `thread_platform_util::delay(uint32_t ms)`、`yield()` |
| `common/device/DevicePlatformUtil.h` | `device_platform_util::getDeviceInfo/getDeviceId/getUserId/getAdvertisingId/getSerial/getMac/getDeviceICCID/getTotalStorage/getAvailableStorage/getCpuInfo`，返回 `DEVICE_CALL_SUCC(0)` / `DEVICE_CALL_FAIL(-1)` |
| `common/compass/CompassPlatformUtil.h` | `compass_platform_util::requestCompass/subscribeCompass/unsubscribeCompass`，回调 `void(double direction, int accuracy)`，**`direction` 按弧度** |
| `common/location/LocationPlatformUtil.h` | `location_platform_util::requestLocation/subscribeLocation/unsubscribeLocation`，回调 `void(const LocationData&)` |

`LocationData`：`{double longitude, latitude; float accuracy; double altitude; float speed, heading; uint64_t timestamp;}`。

- `getDeviceId` **必须返回有效值**：License 请求会用它。
- **要在地图上显示定位点，就必须让 `subscribeLocation` / `subscribeCompass` 真正把数据推给 SDK**；只做导航不显示定位点时，可以先给空实现。
- 导航推进**不依赖** subscribe，应用调 `NaviApi::UpdateLocation` / `UpdateCompass` 喂点即可。
- `StartNavi` / `StartCruise` 会自动订阅 `subscribeLocation` / `subscribeCompass`。平台已真实推数据时，不要再用 `UpdateLocation` / `UpdateCompass` 重复喂同一份数据。

---

## 4. 网络契约（`common/fetch/network_fetch.h`）

骨架见 [adapter-skeleton.md § `network_fetch_impl.cpp`](adapter-skeleton.md)。三个函数按头文件原样声明，**禁止**加 `extern "C"`，也不能放进 `.c` 文件。

必须实现的三个函数：

```cpp
int BNetwork_fetchCreateSession(void** session);
int BNetwork_fetchDestroySession(void* session);
int BNetwork_fetch(void* session, BNetwork_FetchConfig*, BNetwork_FetchCallbacks, void* user_data);
```

请求与回调结构：

- `BNetwork_FetchConfig { const char* url, header, method, data; int timeout; size_t data_size; bool is_large_file; }`（SDK 内部构造并释放，接入方只读）
- `BNetwork_FetchResponse { int http_code; uint8_t* header/data; size_t header_size/data_size; void* user_data; BNetwork_FetchConfig* config; bool is_file; const char* file_path; }`
- `BNetwork_FetchCallbacks { succeeded_cb; failed_cb; completed_cb; }`，签名分别为 `void(void* session, BNetwork_FetchResponse*)`、`void(void* session, int errCode, BNetwork_FetchResponse*)`、`void(void* session, int opCode, BNetwork_FetchResponse*)`

规则：

- **必须**异步执行，先回 `succeeded_cb` 或 `failed_cb`，最后回 `completed_cb`。
- **必须**把三个回调全部投递到**同一个固定线程**，且该线程与调用 `MapViewApi`、执行 Canvas 绘制的线程一致。
- **禁止**在 HTTP worker 线程上直接回调进 SDK。
- 不实现即鉴权失败、地图/检索/导航全不可用。
- **必须**支持 `https://`。
- **必须**支持 HTTP Range 请求与 `206 Partial Content` 响应：正确透传 `Range` 请求头，并返回所请求字节区间的响应体。使用 SDK 离线地图下载功能时必须满足；SDK 按分片校验响应字节数，忽略 Range 或返回全量会导致下载失败。
- 同步返回非 0 表示提交失败，SDK 会立即释放该请求的上下文。**返回非 0 后禁止再触发该请求的任何回调**。

## 4.1 WebSocket 契约（`common/websocket/network_websocket.h`，仅开启巡航长连接时）

只有无路线巡航用长连接。平台做不了时索取不开启巡航长连接的 `.a`，巡航改用红绿灯 webapi，灯标图层照常可用；巡航不触发灯态回调，未开启长连接时巡航状态回调也不触发。骨架见 [adapter-skeleton.md § 4.1](adapter-skeleton.md)。五个函数按头文件原样声明，**禁止**加 `extern "C"`：

```cpp
int BNetwork_websocketCreateSession(void** session);
int BNetwork_websocketConnect(void* session, BNetwork_WebsocketConfig* config,
                              BNetwork_WebsocketCallbacks callbacks, void* user_data);
int BNetwork_websocketSend(void* session, const uint8_t* data, size_t size, bool is_binary);
int BNetwork_websocketClose(void* session);
int BNetwork_websocketDestroySession(void* session);
```

- `BNetwork_WebsocketConfig { const char* url; const char* header; int connect_timeout; }`：`url` 为 `ws://` 或 `wss://`；`header` 可为空，格式同 fetch（`"Key: Value\r\n"` 拼接）；`connect_timeout` 毫秒，覆盖 TCP 建连 + Upgrade 握手。`config` 在 `Connect` 返回后即可释放。
- 回调：`opened_cb(session, user_data)`、`message_cb(session, user_data, data, size, is_binary)`、`error_cb(session, user_data, err_code)`、`closed_cb(session, user_data, close_code)`。
- 返回值 `BNETWORK_WEBSOCKET_OK`(0) / `BNETWORK_WEBSOCKET_ERROR`(-1)；`Send` 在未连接时返回 `ERROR`。`error_cb` 错误码：`ERR_CONNECT`(1) DNS/TCP 失败或超时，`ERR_HANDSHAKE`(2) 非 101 或 `Sec-WebSocket-Accept` 校验失败，`ERR_IO`(3) 读写失败或对端异常断开，`ERR_PROTOCOL`(4) 帧格式错误或消息超长。

| 必须 | 禁止 |
|------|------|
| 四个回调都投递到 SDK 主线程（与 `BNetwork_fetch` 同一线程） | 在 socket 线程直接回调进 SDK |
| 回调异步触发 | 在 `Connect` / `Send` / `Close` 的调用栈里同步回调 |
| 每个 session 恰好一次终止回调：握手完成前失败 `error_cb(ERR_CONNECT / ERR_HANDSHAKE)`；本端 `Close` 或收到对端 close 帧 `closed_cb(close_code)`（对端未给出时 1005）；已连接后异常断开 `error_cb(ERR_IO)`；帧格式错误或超长 `error_cb(ERR_PROTOCOL)` | 终止回调之后还有回调；同一 session 既回 `error_cb` 又回 `closed_cb` |
| 平台负责帧重组和 ping/pong，`message_cb` 每次交付一条完整消息；`data` 只在回调期间有效 | 把分片逐片交给 SDK |
| `DestroySession` 之后丢弃所有回调，包括已排队未执行的 | 销毁后仍执行排队中的回调 |
| 允许在回调内调 `Close` / `DestroySession`；回调返回后不再访问已销毁的 session | 回调返回后继续读写该 session |
| 检测死链：已连接后长时间收不到任何数据（含 pong）时以 `error_cb(ERR_IO)` 结束，建议不超过 30 s | 只依赖 TCP 超时（断网后可能几分钟不报错，巡航迟迟不降级到 webapi） |
| 一个 session 只 `Connect` 一次 | 平台自动重连（SDK 重连时销毁旧 session 再新建） |
| 支持 `wss://` 时校验服务端证书 | 关闭证书校验 |

SDK 当前连接 `ws://api.map.baidu.com/websocket`。参考实现：模拟器 `src/adapter_impl/mapsdk_websocket_stub.cpp`（POSIX socket，每个 session 一个工作线程，只支持 `ws://`；15 s 没收到数据发 ping，30 s 仍没收到报 `ERR_IO`）。

---

## 5. Canvas 适配层

67 个方法的空骨架见 [adapter-skeleton.md § `canvas_impl.h`](adapter-skeleton.md)（已按下面三张清单分好组，直接粘）。

提供一个实现 `CanvasContextCommonInterface` 的类。两条硬性前提：

```cpp
#include "CanvasContextCommonInterface.h"

class MyCanvasContext : public baidu::rtos_map::view::CanvasContextCommonInterface {
    // 67 个纯虚函数必须全部定义
};
```

- **基类写全命名空间**：`baidu::rtos_map::view::CanvasContextCommonInterface`。
- **67 个纯虚函数必须全部定义**，最易漏 `setCanvas(void*)`。
- **数值参数一律 `float`**，签名以头文件为准。

### 必须写真实逻辑（26 项）

| 方法 | 要求 |
|------|------|
| `clear()` | 清屏，**并把变换矩阵复位为单位矩阵、清空当前路径** |
| `save()` / `restore()` | 状态栈 |
| `rotate(angle)` | **单位是弧度** |
| `translate(x, y)` | |
| `setFillStyle` / `setStrokeStyle` / `setLineWidth` | |
| `setLineCap` / `setLineJoin` | 折线绘制与每帧渲染开头会设置（如 `bevel`） |
| `setLineDash` | **收到空数组时必须复位为实线** |
| `beginPath` / `closePath` / `moveTo` / `lineTo` / `fill` / `stroke` | 须能跨多次 `beginPath`/`stroke` 保持样式 |
| `fillRect` | |
| `setFont` / `getFont` | **必须按 `"<字号>px <字体族>"` 格式 round-trip** |
| `setTextAlign` / `setTextBaseline` | 绘制比例尺、矢量文字等时调用 |
| `fillText` | 锚点见下方"文字锚点" |
| `measureText` | **必须返回真实宽高**，返回 0 会导致所有文字不显示 |
| `drawImage(image, dx, dy, dw, dh)` | 5 形参的那个重载。`image` 就是你的 `ImageProvider` 返回的对象，两边类型约定必须一致 |
| `setCanvas(void*)` | **必须能安全接受 `nullptr`** |

### 按用到的特性决定（3 项）

| 方法 | 何时需要 |
|------|---------|
| `scale` / `getImageData` | 开启快照渲染（`SNAPSHOT_RENDER`）时手势缩放、平移会调用；未开启时可空实现 |
| `isCanvasValid() const` | 建议按真实状态返回 |

### 可空实现（38 项）

`getFillStyle`、`getStrokeStyle`、`getLineWidth`、`getLineCap`、`getLineJoin`、`setGlobalAlpha`/`getGlobalAlpha`、`getTextAlign`、`getTextBaseline`、`transform`、`setTransform`、`rect`、`strokeRect`、`clearRect`、`quadraticCurveTo`、`bezierCurveTo`、`arcTo`、`arc`、`clip`、`isPointInPath`、`strokeText`、`drawImage`（3 形参与 9 形参重载）、`createLinearGradient`、`createRadialGradient`、`createPattern`、`putImageData`（两个重载）、`setShadowOffsetX/Y`、`getShadowOffsetX/Y`、`setShadowBlur`/`getShadowBlur`、`setShadowColor`/`getShadowColor`、`setGlobalCompositeOperation`/`getGlobalCompositeOperation`。

26 + 3 + 38 = 67。

> 分类对应当前 SDK 版本。升级 SDK 后重新核对。

### 文字锚点

普通文字由 SDK 按固定锚点计算位置，**当前设定为左上**（部分平台构建为左下）；比例尺等图层会显式调用 `setTextAlign` / `setTextBaseline`，实现须支持并正确生效。

- 目标平台 `fillText` 的原生锚点与此一致 → 直接实现。
- 不一致但平台锚点可调 → 在你的 `fillText` 实现里换算。
- 不一致且无法调整 → 联系 SDK 方按你的平台锚点提供构建。

### 绑定渲染目标

开始渲染前，实现类内部必须已持有可用的渲染目标。两种方式任选一种。

方式一：注入。

```cpp
auto canvas = std::make_shared<MyCanvasContext>();
canvas->setCanvas(platformCanvasContext);
MapViewApi::SetCanvas(h, canvas);
```

方式二：构造时绑定（`setCanvas` 仍须定义，函数体可空）。

```cpp
auto canvas = std::make_shared<MyCanvasContext>(/* 平台渲染适配器等 */);
MapViewApi::SetCanvas(h, canvas);
```

### 线程

`RequestRender` 与所有 Canvas 绘制**必须**在同一个固定线程。数据更新时 SDK 通过 `SetUIThreadFunc` 注册的回调通知需要重绘，应在该回调里把渲染请求 post 到渲染线程。

---

## 6. 图片契约（`common/image/ImageProviderCommonInterface.h`）

骨架见 [adapter-skeleton.md § `image_provider_impl.h`](adapter-skeleton.md)。

实现两个方法并用 `VImage::SetImageProvider(...)` 注册一次（进程级全局）：

```cpp
std::shared_ptr<void> CreateImageFromPath(const std::string& path, int width, int height) override;
std::shared_ptr<void> CreateImageFromData(const char* data, unsigned int dataSize, int width, int height) override;
```

- **必须在第一个 `VImage` 被创建之前注册**，实践上放在 `InitMap` 之前。未注册时图片永久处于未加载状态、不会重试。
- 返回的对象由 Canvas 侧 `drawImage` 消费，两边类型约定必须一致。

---

## 移植落地清单

| 契约 | 目标平台需要提供 |
|------|---------|
| `bd_map_*` | 内存、日志、task id，5 个全实现 |
| `*Impl` | 锁 / 线程 / 时钟 / 文件 / 文件工具 / 消息队列六个必需，其余不需要写 |
| Canvas 实现类 | 目标 2D 后端，命名空间 `baidu::rtos_map::view`，67 项全定义 |
| `BNetwork_fetch*` | 目标 HTTP/TLS 栈，三个回调收敛到同一固定线程 |
| `MapTimerImpl` | `.a` 含红绿灯功能时：回调投递到 SDK 主线程，`stop()` / 析构后不再回调 |
| `BNetwork_websocket*` | `.a` 开启巡航长连接时：目标 WebSocket 栈，回调投递到 SDK 主线程，平台检测死链 |
| `compass`/`location_platform_util` | 显示定位点时必须真正推数据 |
| `ImageProviderCommonInterface` | 图片解码，早于第一个 `VImage` |
| 资源 | 字体文件按 Canvas 实现约定落位；缓存目录先 `SetPackageName` |
| 输入坐标系 | 非 GCJ02 时应用侧先转换 |

---

## 7. `.a` 与目标环境的匹配

### 7.1 先核实

`.a` 的格式与架构、C++ 标准库（libc++ 还是 libstdc++）必须与应用一致，链接通过不代表一致。核对命令见 skill `mapsdk-rtos-app-debug` 的 `references/build-errors.md § 1`。

不匹配时向 SDK 方索取按你的 toolchain 构建的库，**禁止**打补丁绕过。

### 7.2 与构建绑定的参数

| 项 | 默认值 | 应用侧能否改 |
|----|--------|-----------|
| 缩放级别范围 | 10 ~ 19 | **不能**，需要其它范围时联系 SDK 方 |
| 数据根目录、缓存目录 | 与构建绑定 | 不能直接指定；完整缓存路径含 `SetPackageName` 设的包名那一段 |
| 视口与画布尺寸 | 600×600（部分平台 512×512） | **能**，运行期 `MapViewApi::SetSize` 覆盖 |
| 红绿灯功能 | 包含 | **不能**；不需要时向 SDK 方索取不含红绿灯的 `.a`（可省约 94 KB 代码和图标资源，也不用实现 `MapTimerImpl`） |
| 巡航长连接 | 不开启 | **不能**；平台实现了 WebSocket（§ 4.1）时向 SDK 方索取开启巡航长连接的 `.a`，依赖红绿灯功能 |
| 比例尺 | 不包含 | **不能**；不含时 `showScaleControl` 等为空操作 |

- 索取 `.a` 时须提供：toolchain 与 ABI 参数、目标数据/缓存目录、需要的缩放级别范围、是否需要红绿灯与比例尺、平台是否实现 WebSocket。
- `BaseApi` 对外只有 `SetPackageName` / `GetPackageName` / `GetAppCachePath` / `GetMapVersion` / `ConvertCoord`，**没有路径 setter**。未调 `SetPackageName` 时 `GetAppCachePath()` 返回空串，所有依赖它的读写都会失败。
- 字体文件不在交付物内，由 Canvas 实现决定从哪加载，**必须随包落位**。
