# 检索、导航与离线地图

完整可运行代码见 [demo.md](demo.md)（`RunSearchAndRoutePlanDemo` / `RunNaviDemo` / `RunOfflineDemo`）。

## 检索（SearchApi）

入口 `search/search_api.h`；`SearchApi::GetInstance()` 返回**引用**，不是指针。回调线程规则见 [init-auth.md § 线程模型](init-auth.md)，满足该契约时回调里可直接调 `MapViewApi`。

| 必须 | 禁止 |
|------|------|
| 坐标写 `Coordinate(纬度, 经度)`，坐标系 GCJ02，见 [SKILL.md § 输入坐标系](../SKILL.md) | 按地图侧 `VDPOINT(经度, 纬度)` 的顺序填 |
| 判 `SEARCH_ERROR_CODE` | 判 `result` 是否为空（它永远非空） |
| 业务侧自加超时兜底 | 只等回调（token 为空时接口直接返回，回调不会来） |
| 忽略回调首参 `void* search` | 解引用它（已失效，且无可用信息） |
| `Authenticate` 成功后再发检索 | token 未就绪就发起 |

| 场景 | API |
|------|-----|
| 城市 POI | `PoiCitySearch(PoiCitySearchOption, callback)` |
| 周边 POI | `PoiNearbySearch(PoiNearbySearchOption, callback)` |
| 步行路线 | `RouteWalkingSearch(WalkingSearchOption, callback)` |
| 简化步行 | `RouteSimpleWalkingSearch(...)` |
| 逆地理 | `ReverseGeoCodeSearch(ReverseGeoCodeSearchOption, callback)` |
| 地理编码 | `GeoCodeSearch(...)`；`GeoCodeSearchResult::comprehension`（0 ~ 100）表示地址解析质量 |

`scope` 是**结果详细程度**、不是地理范围：`POI_SEARCH_SCOPE_TYPE::BASIC_INFORMATION`(1) / `DETAIL_INFORMATION`(2)，且只有取 `DETAIL_INFORMATION` 时 `filter` 才生效。`scope` / `filter` / `pageIndex` / `pageSize` 都在基类 `PoiSearchOptionCommon` 上，`PoiCitySearchOption` / `PoiNearbySearchOption` / `PoiBoundSearchOption` 都继承它；`PoiDetailSearchOption` 有自己独立的 `scope`。**这些字段在头文件里没有默认初值，必须逐个显式赋值**，不要依赖注释里写的默认值。

## 导航（NaviApi）

入口 `navi/navi_api.h`。路线瓦片预加载用 `MapViewApi::LoadRouteMapData`，见 [overlay-map-control.md § 路线瓦片预加载](overlay-map-control.md)。

```cpp
NaviApi* navi = NaviApi::GetInstance();
// 第一参：相对 GetAppCachePath() 的纯文件名，禁止传绝对路径。Init 不再带 handle 参数。
navi->Init("route.json", [](bool ok) { });
navi->SetNaviType(NaviType::WALKING);   // 必须在 Init 之后
navi->EnableTrackRecording(true);       // 需要轨迹记录时，必须在 StartNavi 之前

// 可视化 opt-in：创建导航覆盖物并拿到 id（不调则不显示任何导航覆盖物）。
// 须在 Init 成功、地图 h 就绪后调用；id 在 ExitNavi 后失效，勿跨会话缓存，勿据此销毁覆盖物。
NaviOverlayHandles overlays;
if (navi->InitNaviView(kDefaultMapViewHandle, overlays)) {
    // 自定义样式直接走 MapViewApi（导航前或导航中均可）：
    // 定位/车头标图标：接收 shared_ptr<VImage>
    auto icon = std::make_shared<baidu::rtos_map::image::VImage>(
        baidu::rtos_map::base::BaseApi::GetInstance()->GetAppCachePath() + "/nav_location.png", 74, 75);
    MapViewApi::setMarkerVImage(kDefaultMapViewHandle, overlays.locationMarkerId, icon);
    // 路线颜色：forward 前方（未行驶，同时用于 fill），backward 已行驶
    MapViewApi::setPolylineForwardColor(kDefaultMapViewHandle, overlays.polylineId,
                                        baidu::rtos_map::VColor::fromHex("#20D99C"));
    MapViewApi::setPolylineBackwardColor(kDefaultMapViewHandle, overlays.polylineId,
                                         baidu::rtos_map::VColor::fromHex("#c1c1c1"));
}

navi->StartNavi();
navi->ExitNavi();                       // 复位导航类型，下一段导航要重新 SetNaviType；overlays 内 id 随之失效
```

`InitNaviView` 返回 `NaviOverlayHandles{ layerId, locationMarkerId, startMarkerId, endMarkerId, polylineId }`（纯 int）。样式全部通过 `MapViewApi` 按这些 id 设置——SDK 不再提供 `SetNaviLocationIcon`/`SetNaviRouteColor` 之类的重复接口。已行驶/前方双色由 SDK 按导航进度自动分段（`polylineId` 上的 forward/backward 色）。`layerId` 是路线与起终点所在图层；车标在 SDK 内部的独立图层（位于红绿灯之上），由 SDK 随定位、罗盘刷新，改车标样式后不需要 `updateLayer`。巡航中只有 `locationMarkerId` 有效。

| 必须 | 禁止 |
|------|------|
| `SetNaviType` 在 `Init` 之后 | 放在 `Init` 之前（等于没设，推进不起来） |
| `EnableTrackRecording(true)` 在 `StartNavi` 之前 | `StartNavi` 之后再开（对本段导航无效） |
| 换路线用 `UpdateRoute(file 或 files, cb)`，或 `ExitNavi` 后重新 `Init`；返回 `true` 只表示已提交，成败看回调 | 把 `UpdateRoute` 返回 `true` 当成更新成功 |
| 切换路线前先 `ExitNavi` | 不退出就二次 `Init`（失败，且上次的覆盖物遗留在地图上） |
| 退出导航时重新注册空回调，或在捕获里加会话标识做失效判断 | 依赖 `ExitNavi` 清回调（它不清），并在回调里捕获会被销毁的 `this` |
| 每种回调只注册一次 | 重复注册（是覆盖，不是追加） |
| 回调里只做轻活 | 在回调里做重活（都在调 `UpdateLocation` 的线程上同步触发） |
| 同一时刻只有一个地图实例显示导航 | 让多个实例同时显示导航覆盖物 |
| 平台定位已真实推数据时只靠它推进 | 再用 `UpdateLocation` / `UpdateCompass` 重复喂同一份数据（`StartNavi` / `StartCruise` 已自动订阅平台定位与罗盘） |

单位：`UpdateCompass(float)` 是**弧度**（45° 写 `45.0f * M_PI / 180.0f`）；`Location::setDirection(double)` 是**度**（0.0–359.9）；`Location::setTime(uint64_t)` 是**毫秒**，`setSpeed(double)` 是**米/秒**。`Location(纬度, 经度)`，坐标系 GCJ02；`location.h` 里经纬度的注释是对调的，按形参名传值。

**导航中心偏移**：`SetNaviCenterOffset(x, y)` 设 FOLLOW / NORMAL 下自车相对画布中心的像素偏移，OVERVIEW 下不生效，`ExitNavi` 后恢复居中。导航中不要直接用 `MapViewApi::setCenterOffset`，会被导航复位。

`Init` 的静默失败：路线文件缺失或非法时 `Init` 仍返回 `true`、回调永不触发。可视化改为 opt-in：不调 `InitNaviView` 就没有任何导航覆盖物；`InitNaviView` 在地图 `h` 未就绪/路线未加载时返回 `false`（不会崩），需先 `Init` 成功、地图就绪再调。五种回调的完整签名与"在 `Init` 回调里注册"的写法见 [demo.md § RunNaviDemo](demo.md)；`RegisterGuideInfoCallback` 的第二参是 JSON 字符串，需自行解析。

路线有效、导航类型不为 `UNKNOWN`、`UpdateLocation` 喂进的定位有效，三项都满足才推进。`StartNavi` 返回 `true` 不代表能推进。

## 红绿灯与无路线巡航（NaviApi）

需 `.a` 含红绿灯功能，平台必须实现 `MapTimerImpl`（回调投递到 SDK 主线程）；巡航长连接另需 `.a` 开启巡航长连接并实现 `common/websocket/network_websocket.h`（两项都在索取 `.a` 时向 SDK 方说明，见 [adapter-build.md § 7.2](adapter-build.md)），见 [adapter-build.md § 4.1](adapter-build.md)。全部接口在 SDK 主线程调用，完整代码见 [demo.md § 红绿灯与无路线巡航](demo.md)。

```cpp
auto* navi = baidu::rtos_map::navi::NaviApi::GetInstance();
// 导航：Init 成功、InitNaviView 之后
navi->RegisterTrafficLightCallback(onLights);   // 灯态，仅导航；每秒推下一个命中的灯；可以只要回调不要图层
navi->InitLampView(mapHandle);                  // 路口灯标 + 最近路口倒计时气泡
navi->StartNavi();                              // 从这里开始请求红绿灯
navi->ExitNavi();                               // 停止请求、推一次空列表、移除图层
// 无路线巡航：与导航互斥
if (navi->StartCruise()) {
    baidu::rtos_map::navi::NaviOverlayHandles overlays;
    navi->InitNaviView(mapHandle, overlays);    // 车标，默认 FOLLOW
    navi->InitLampView(mapHandle);              // 巡航只画灯标
}
navi->StopCruise();
```

| 必须 | 禁止 |
|------|------|
| `InitLampView` 在 `Init` 成功或 `StartCruise` 成功之后调 | 在 `Init` 之前、`ExitNavi` 之后调（返回 `false`） |
| 每次导航 / 巡航都重新 `InitLampView` | 以为图层跨会话保留（随 `ExitNavi` / `StopCruise` 移除） |
| `MapViewApi::Destroy` 之前先 `ExitNavi` / `StopCruise` | 先销毁地图（之后的 `ExitNavi` / `StopCruise` 会对已销毁的地图移除覆盖物） |
| 从导航切巡航：先 `ExitNavi` 再 `StartCruise` | 导航中直接 `StartCruise`；巡航中调 `Init` / `UpdateRoute` / `StartNavi` / `ExitNavi`（都返回 `false`） |
| 巡航要车标：`StartCruise` 成功后 `InitNaviView` | 巡航中自己再画一个车标（与 SDK 车标重叠）；巡航中 `setNaviViewMode(OVERVIEW)`（无效） |
| 灯态 UI 用 `NextTrafficLight` 的 `color` / `distance` / `remainSeconds`（SDK 每秒已只推一个命中灯） | 把同一路口的几个方向灯都当成当前灯 |
| `remainSeconds == -1` 时显示文案或只显示灯色 | 把 `-1` 当秒数显示 |

- 显隐由 SDK 控制：导航全览（OVERVIEW，`InitNaviView` 后默认）隐藏，切 `FOLLOW` / `NORMAL` 显示；巡航始终显示，只画灯标、不画气泡，也不回调应用。没有业务显隐开关，不要图层就不调 `InitLampView`。
- 只有导航中（已 `StartNavi`，有图层或灯态回调）或巡航中（有 `InitLampView` 图层）时才请求红绿灯服务，`Init` 到 `StartNavi` 之间没有灯。
- 巡航灯标：开启巡航长连接时，长连接 `RUNNING` 且收到快照后由快照刷新，连接中、断线、`FAILED` 期间改用 webapi 刷新；未开启时全程 webapi，状态回调不触发。
- `.a` 不含红绿灯功能时 `InitLampView` / `StartCruise` 返回 `false`，两个 `Register*` 返回 `true` 但不触发。
- 图标资源随 SDK 交付，放在资源根目录的 `mapRes/traffic_light/` 下：资源根目录为 `GetAppCachePath() + "/"`。缺图时平台层画不出来，SDK 不报错。

## 离线地图（MapOfflineApi）

入口 `offline/map_offline_api.h`。顺序：`BaseApi::SetPackageName` → `RequestVersion(cb)` 并判返回值 → 回调成功后才用列表类接口 → `StartDownloadByCityName`。代码见 [demo.md § RunOfflineDemo](demo.md)。

| 必须 | 禁止 |
|------|------|
| 先 `BaseApi::SetPackageName` | 不设包名就下载（`StartDownloadByCityName` 仍返回 `0`，但写盘失败，只能从进度回调的 `Failed` 看出来） |
| 判 `RequestVersion` 返回值：`0 Ok` / `1 TokenEmpty` / `3 HttpFailed` | 只看回调（`1` 与 `3` 不会经回调给出，回调压根不来） |
| 城市名照抄 `GetDownloadableCityList` 的 `.name`（如 `"北京市"`） | 传 `"北京"`（按字节精确相等匹配，不做后缀归一化） |
| 用 `RegisterDownloadProgressCallback` 的回调确认下载在跑 | 把 `StartDownloadByCityName` 返回 `0` 当成"正在下载" |
| 恢复中断的下载：重新 `StartDownloadByCityName`（同版本从已下字节续传） | 用 `CancelDownloadByCityName` 停下载（它只清空进度回调，不中止下载） |
| 与返回码比较写全作用域并显式转换：`code == static_cast<int>(MapOfflineStartDownloadCode::OfflinePackageNeedDelete)` | 把 `enum class` 直接与裸数字比较 |
| 用 `MapOfflineRemoveFileStatus` 解读 `DeleteDownloadedCityPackageFile`：`Ok(0)` / `CityNotExist(1)` / `FileNotExist(2)` / `TypeNotExist(3)` | 拿 `MapOfflineStartDownloadCode` 解读它（同一数字含义完全不同） |

`StartDownloadByCityName` 可达返回码：`Ok(0)`、`InvalidCityId(1)`（城市名为空或不在可下载列表）、`OfflinePackageNeedDelete(7)`（本地包已存在/版本不符，先删再重试）、`CityPkgDownloading(8)`（已有任务在下）、`NoDownloadableCityList(9)`（先 `RequestVersion`）。遇 `9` 按 `RequestVersion` → `DeleteDownloadedCityPackageFile` → `StartDownloadByCityName` 的顺序处理。

`GetOfflineCityInfo(cityNameVec, cityRecords)`：先清空 `cityRecords`，输出与 `cityNameVec` 顺序一致，匹配不到的城市跳过，须先 `RequestVersion`。没有 `RegisterRequestVersionCallback` 这个接口，版本回调是 `RequestVersion` 的参数。

离线包生效：下载完成后调 `MapViewApi::refreshLocalOfflineData(h)`；zoom < 10 只查全国基础包。

`HasOfflineDataInBounds(VRect bound)`：经纬度四至（GCJ02）是否被已下载完成的城市包完全覆盖，可跨城市，不计全国包。

**mecp**：场景识别（给定坐标判断是否处于机场/地铁站/水域等场景内），与地图渲染/检索/导航互相独立，见 [mecp.md](mecp.md)。
