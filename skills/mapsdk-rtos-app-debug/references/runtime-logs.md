# 运行日志与现象

日志经平台的 `bd_map_log` 输出，按下表关键字搜索。级别：E = ERROR，W = WARN，I = INFO，D = DEBUG；只放开 ERROR / WARN 时看不到 D 级行。规则细节见 skill `mapsdk-rtos-app-sdk` 的对应参考文档。

| 现象 | 日志 | 修改方式 |
|------|------|----------|
| `Create()` 返回 0，无法创建地图 | `map license is invalid, cannot create map view`（E） | 在 `RequestLicense` 回调后确认 `CheckPermission()` 通过再 `Create()`；已有本地有效 License 时离线也能打开地图（在线功能不可用）。本地无有效 License 且超过首次请求后 7 天宽限期时创建失败；确认 `MapClockImpl` 返回 UNIX 纪元毫秒、缓存目录可写且持久保留 |
| 白屏 | `[Painter] Render: currentCanvas is null, please call setCanvas first`（W） | 确认 `SetCanvas` 成功，且传入的是 `Create()` 返回的有效 handle |
| Marker 图标不显示 | `[Painter] drawMarker: markerData or image is null`（W） | 在创建第一个 `VImage` 前调用 `VImage::SetImageProvider`，并确认 `CreateImageFromPath` / `CreateImageFromData` 返回非空 |
| Marker 位于地图中心（正常调试日志） | `[Painter] drawMarker: pixel=(0.000000, 0.000000)`（D） | 无需处理 |
| 拖拽不跟手 | `[BMap] BMap::OnTouchDown(TouchEvent): x=..., y=...` / `OnTouchMove` / `OnTouchUp`（D） | 看 `OnTouchDown` / `OnTouchMove` 日志时间是否差距明显 |
| 怀疑离线 / 在线 / 本地落盘数据未使用 | `_state_cache req =` / `notify_data _state_offline req:` / `_state_remote req =`（D） | 查看对应的 `_state_*` 日志确认实际使用的数据来源 |
| 检索无结果，回调不触发 | `token is empty, cannot perform <接口名>`（E） | `Authenticate` 成功后再检索 |
| 鉴权 / 检索 / 离线版本请求失败或无回调 | `response is null`（I） | 平台 `BNetwork_fetch` 成功回调传了空 response；检查网络实现，成功回调须提供有效响应 |
| 检索等请求提交失败（检索回调以 `NETWORK_ERROR` 返回） | `request returned <n>`（I），`<n>` 非 0 | 平台 `BNetwork_fetch` 同步提交失败；查其返回非 0 的原因 |
| 导航不推进，每次 `UpdateLocation` 都出现该警告 | `NaviEngine not initialization finished.`（W） | 检查路线有效、导航类型非 `UNKNOWN`、`UpdateLocation` 的定位有效（`Location(纬度, 经度)` 非 0 且未写反） |
| 所有 `MapViewApi` 调用都没效果 | — | handle 无效时静默返回：确认用的是 `Create()` 的返回值且非 0、没有被 `Destroy` |
| 白屏，没有 `currentCanvas is null` | — | 依次查 License 回调、`InitMap`、`SetUIThreadFunc` 是否触发 `RequestRender`；以及 `setCenterPoint` 是否传了 `VDPOINT(0, 0)` 或经纬度写反 |
| 位置整体偏几百米 | — | 转 GCJ02 |
| 每帧画面越跑越偏 | — | Canvas `clear()` 没把变换矩阵复位 |
| 文字完全不显示 | — | 检查字体是否加载；`measureText` 没返回真实宽高 |
| 文字整体偏半个字高 | — | `fillText` 锚点与 SDK 约定不一致 |
| 该虚的线画成实线 / 实线带虚线相位 | — | 实现 `setLineDash`，空数组时复位为实线 |
| 折线断续 | — | Canvas 跨多次 `beginPath` / `stroke` 没保持样式 |
| 创建折线 / Marker 后不可见 | — | 折线设线宽与填充色；调 `updateLayer` |
| 图片显示异常 | — | `drawImage` 与 ImageProvider 的对象类型约定不一致，或图片没加载成功 |
| 表冠缩放过快 | — | `rotateAngle` 填了度，应为弧度 |
| 缓存 / 离线 / 路线文件读写全失败 | — | 检查 `MapFileImpl` / `MapFileUtilImpl` 文件接口实现，并确认已调用 `BaseApi::SetPackageName` |
| 网络回调后偶发崩溃 / 数据错乱 | — | `BNetwork_fetch` 三个回调没收敛到 SDK 主线程 |
| 在非渲染线程绘制时崩溃 | — | 所有绘制与 `RequestRender` 收敛到同一线程 |
| POI / 步行检索无结果 | — | 查 token、网络实现、坐标序（检索为 纬度, 经度）、坐标系 |
| 导航喂点不推进，也没有 `NaviEngine not initialization finished.` | D 日志可见 `NaviEngine navtype:-1` | `SetNaviType` 在 `Init` 之前，或 `ExitNavi` 后没重设，导航类型为 `UNKNOWN` |
| 定位蓝点不动（导航正常） | — | `subscribeLocation` 没有真正推数据 |
| 导航方向乱转 | — | `UpdateCompass` 传弧度 |
| 离线列表为空 | — | 先 `RequestVersion(cb)` 并判返回值，回调成功后再取列表 |
| `StartDownloadByCityName` 返回 `7`（`OfflinePackageNeedDelete`） | — | 已有包、残留文件或版本不一致：确认当前任务结束后 `DeleteDownloadedCityPackageFile` 再重试 |
| `CancelDownloadByCityName` 返回 `0`，文件仍在写入 | — | 它只清空进度回调，不中止下载 |
| 新下载的离线包不生效 | — | 下载完成后调 `refreshLocalOfflineData(h)` |
| 红绿灯图层不显示 | — | 导航全览（`InitNaviView` 后默认 OVERVIEW）时隐藏，切 `FOLLOW`；确认已 `StartNavi`；图标放在资源根目录的 `mapRes/traffic_light/` |
| `InitLampView` 返回 `false` | — | 须在 `Init` 成功或 `StartCruise` 成功之后调，每次导航 / 巡航重新调；`.a` 不含红绿灯功能时恒为 `false` |
| 灯态回调不来 | — | 仅导航触发：确认已 `StartNavi` 且路线有效；`.a` 不含红绿灯功能时注册返回 `true` 但不触发 |
| `StartCruise` 返回 `false` | — | 导航路线还在，先 `ExitNavi` |
| 巡航状态回调不来 | — | `.a` 未开启巡航长连接（只走 webapi），或巡航没调 `InitLampView`（不建连） |
| 巡航报 `FAILED` + `AUTH_FAILED` | — | 巡航 ak 未开通，或 `getDeviceId` 取不到；灯态继续由 webapi 驱动 |
| 巡航断网后一直不降级、不重连 | — | 平台 WebSocket 没做死链检测 |
| 巡航时没有车标、地图不跟车 | — | `StartCruise` 成功后调 `InitNaviView` |
| 巡航时路口没有倒计时气泡 | — | 预期：巡航只画灯标 |
