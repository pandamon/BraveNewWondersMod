---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 7132863172ab089064a045917be9e18a_9785497ce1b711f19919525400638852
    ReservedCode1: V83BL6dlhJeBSSWYk8xbljj0V9aCpmXlK9QZR4V0SbGOVMXcRyyY4CrkD3+oMvwc6JG/txWgqIWcrr+ClKlReGh/F6+N0n2LVdzxTBwuK4HNdWdND+1ECfGFOGarGWUJA9Qi0XY5qtOGK8Kyw1ozhE8JtrUBb7zZB/M8Shte60ZnuTIYOj5hsHayG+8=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 7132863172ab089064a045917be9e18a_9785497ce1b711f19919525400638852
    ReservedCode2: V83BL6dlhJeBSSWYk8xbljj0V9aCpmXlK9QZR4V0SbGOVMXcRyyY4CrkD3+oMvwc6JG/txWgqIWcrr+ClKlReGh/F6+N0n2LVdzxTBwuK4HNdWdND+1ECfGFOGarGWUJA9Qi0XY5qtOGK8Kyw1ozhE8JtrUBb7zZB/M8Shte60ZnuTIYOj5hsHayG+8=
---

# Brave New Wonders Mod 使用说明

适用游戏：Brave New Wonders Demo（Unity 6000.3.19f1 / Mono）
运行时：BepInEx 5.4.23.3 + HarmonyX

## 一、总览

| Mod | GUID | 版本 | 游戏内效果（一句话） |
|---|---|---|---|
| BackpackCapacityX10 | `marvis.bnw.backpackcapacityx10` | 0.3.1 | 背包容量放大 10 倍，显示上限与真实装载上限同步（如 300 → 3000，可实际装满） |
| BuildAnywhere | `marvis.bnw.buildanywhere` | 1.5.0 | 交互/建造半径与寻路距离视为无限，可远距离建造与拆除，读档不再闪退 |
| CameraMoveSpeed | `marvis.bnw.cameramovespeed` | 1.1.0 | WASD 镜头平移 ×5，LeftShift + WASD 快速平移 ×3 |
| FastShootCooldown | `marvis.bnw.fastshoot` | 1.2.0 | 玩家射击冷却压到 0.1 秒（v1.2.0 已移除机枪塔冷却缩短功能） |
| LavaSentryPlacement | `marvis.bnw.lavasentryplacement` | 1.0.1 | 允许在岩浆河等非法地形上放置/搬迁警哨（buildingType 38） |
| NoBuildSpacing | `marvis.bnw.nobuildspacing` | 1.0.0 | 取消建筑间"必须空一格"的限制，可紧贴摆放 |
| NoSteamDecay | `marvis.bnw.nosteamdecay` | 1.1.2 | 蒸汽不再随时间衰减，物品界面与普通物品视觉一致 |
| SnowPlacement | `marvis.bnw.snowplacement` | 1.2.0 | 允许在雪地放置建筑，水面与阻挡地形仍然禁止 |
| SolarNoOverlap | `marvis.bnw.solarnooverlap` | 1.0.0 | 取消太阳能收集器圆形覆盖范围不可重叠的限制 |
| TurretHealthX5 | `marvis.bnw.turrethealthx5` | 1.0.0 | 机枪塔生命值放大 5 倍（只作用于炮塔，玩家与敌人不受影响） |

## 二、各 Mod 效果

### 1. BackpackCapacityX10
双通道同步：每 0.5 秒扫描玩家背包实体（带 `SerializeCapacityTag` 的 `DOTS_Inventory`），把显示用容量写成 `原值 × Multiplier`；同时每帧抬升同一玩家实体上的真实装载组件 `AvailableCapacity`（总装载上限与每种物品额度都抬到放大后的容量），只抬不降、幂等，不会被游戏重算后叠乘。因此 v0.3.1 起 UI 显示的数值就是能实际装满的上限（如原版 300 → 3000，可装 3000 件）。游戏按科技档位重算容量时插件做差量回写，并把上次写入值记在配置里防止重复放大。不改存档，删掉插件即恢复原版。

### 2. BuildAnywhere
原版玩家交互半径与 `maxInteractPathDistance` 决定了"能建多远、能拆多远、工地能多远取料"。本 Mod 把这两个值放大到接近无限（半径 20000 米、路径距离 `float.MaxValue`），因此可在地图任意位置建造、拆除并从背包远程取料。额外放开"背包容量不足时仍可拆除"（材料按原逻辑掉在地上）。地面交互范围圈视觉保持原尺寸。

### 3. CameraMoveSpeed
只放大键盘平移速度，不改缩放与镜头聚焦：普通 WASD ×5，按住 LeftShift 的快速平移 ×3。鼠标贴屏幕边缘的平移默认不放大，保持原版手感。

### 4. FastShootCooldown
把玩家武器的射击冷却压到 `CooldownSeconds`（默认 0.1 秒 / 100ms）。射速唯一来源是弹药配置里的冷却字段，插件直接改写该字段并把残留冷却压到目标值，因此切枪/换弹后立刻生效。v1.2.0 起移除了机枪塔冷却缩短功能，炮塔、敌人武器及其他单位的射速一律保持原版，只有显式打开 `AffectAllWeapons` 才会一并改写。注意开火逻辑是 Burst job、每帧最多执行一次，实际两发最小间隔 = 一帧时间（60fps 约 0.0167s），0.1s 在正常帧率下可完整兑现。`InfiniteAmmo` 可补满玩家弹药，避免打空进入换弹。

### 5. LavaSentryPlacement
把放置/搬迁判定中的指定失败码强制改写为"可放置"，从而把警哨放到岩浆河上游探测温度。默认只对 buildingType 38（警哨）生效，并保留 2（撞到其他建筑）不放行，避免建筑互相重叠。失败码含义：0=合法 1=不在导航网格 2=撞到其他建筑 3=不可建地表 4=钻井/水泵无落脚 5=钻井/水泵无资源 6=雪地禁建 9=火山灰禁建。

### 6. NoBuildSpacing
原版放置检测会在建筑碰撞盒外再加一圈「裙边」，导致建筑之间必须空一格。本 Mod 把裙边尺寸替换为可配置值（默认 -0.1，即每边内缩 0.05 米），紧贴摆放时检测盒之间仍有空隙，从而通过检测。作用于常规放置、空中建筑放置、钻井/水泵放置等 4 个判定方法。

### 7. SnowPlacement
放行雪地禁建码（6），但在此之前补做原版被跳过的导航网格校验：落点必须在陆地行走图上存在可行走节点，否则保持拒绝。因此雪原可建，水面与陡坡/岩石等阻挡地形仍不可建。若雪地仍被拦，先调大 `ProbeRadius`。

### 8. SolarNoOverlap
拦截太阳能收集器的范围重叠判定，直接返回"合法"，让多个太阳能收集器的圆形覆盖范围可以互相重叠。只短路这一条校验，地形碰撞、信标间距等其他判定保持原版；覆盖圈视觉与发电逻辑不受影响。

### 9. TurretHealthX5
机枪塔的血量来自标准 `Health` 组件（`maxValue` / `Value`），由 `HealthBaker` 用 `maxHealth` 初始化，炮塔实体的 `GunTurretConfig` + `GunTurretState` 与它挂在同一个实体上。插件每 0.5 秒扫描带 `GunTurretState` 的实体，只处理同时也带 `Health` 的实体，把 `maxValue` 写成 `原始 maxValue × HealthMultiplier`，并把当前 `Value` 按原血量百分比等比折算（满血仍满血、掉一半血仍是掉一半）。`PlayerTag` / `EnemyTag` 实体直接跳过，因此玩家角色与敌方单位的血量不受影响；玩家手持武器的血量机制也不在扫描范围内。

原始值是按实体缓存的，游戏因升级/修复/重建重写 `maxValue` 时插件会以新值作为原值基准重算，不会出现反复叠乘变成天文数字。关闭 `Enabled` 后下一次轮询把血量按原值还原（血条比例不变）。不改存档，删掉插件即回原版。

### 10. NoSteamDecay

蒸汽（`ItemType.Steam` = 57）的半衰期来自 `DecayConfigParsed.Configs`（`NativeHashMap<int, DecayConfig>`）。插件每 `PollInterval` 秒（默认 1 秒）在 `CompleteAllTrackedJobs` 之后把 key 57 从这张表里 `Remove` 掉，蒸汽因此不再随时间扣减；读档时游戏会重建配置表，插件自动复查并重新移除，无需手动干预。

`HideDecayUi` 开启时同时修正界面：蒸汽条目的 `topColor` 由 `green` 改写为 `lime`（游戏 USS 里只有 `.text-lime`、没有 `.text-green`，原版写 `green` 会让核反应堆产出的蒸汽格 `+1` 显示为暗色），半衰期说明文案与橙色半衰期背景不再出现，蒸汽在物品界面与普通物品视觉一致。不改存档结构，删掉插件即回原版。

## 三、安装方法

1. 游戏根目录已装好 BepInEx 5.4.23.3（含 `winhttp.dll`、`doorstop_config.ini`、`BepInEx\` 文件夹）。本机游戏路径示例：`D:\SteamLibrary\steamapps\common\Brave New Wonders Demo`。
2. 每个 Mod 建一个独立子目录，把对应 DLL 放进去（不要直接堆在 plugins 根目录）：

```
BepInEx\plugins\NoSteamDecay\NoSteamDecay.dll
BepInEx\plugins\BackpackCapacityX10\BackpackCapacityX10.dll
BepInEx\plugins\BuildAnywhere\BuildAnywhere.dll
BepInEx\plugins\CameraMoveSpeed\CameraMoveSpeed.dll
BepInEx\plugins\FastShootCooldown\FastShootCooldown.dll
BepInEx\plugins\LavaSentryPlacement\LavaSentryPlacement.dll
BepInEx\plugins\NoBuildSpacing\NoBuildSpacing.dll
BepInEx\plugins\SnowPlacement\SnowPlacement.dll
BepInEx\plugins\SolarNoOverlap\SolarNoOverlap.dll
BepInEx\plugins\TurretHealthX5\TurretHealthX5.dll
```

3. 启动游戏。首次加载时各 Mod 自动生成配置文件：

```
BepInEx\config\<GUID>.cfg          例如 BepInEx\config\marvis.bnw.nobuildspacing.cfg
```

4. 改配置后需重启游戏生效；**覆盖/更新 DLL 前必须先退出游戏**（运行时 DLL 被映射占用，复制会失败）。
5. 卸载：删除对应 `BepInEx\plugins\<ModName>\` 目录即可，11 个 Mod 之间互不影响（GUID 与配置节均独立，可任意组合启用）。

## 四、配置参数

### BackpackCapacityX10（`marvis.bnw.backpackcapacityx10.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.Multiplier` | 10 | 背包容量放大倍数 |
| `General.WriteEnabled` | true | false = 只读观察，不写数据 |
| `General.TagOnly` | true | 只处理带 `SerializeCapacityTag` 的实体（即玩家背包） |
| `General.VerboseLog` | true | 输出周期心跳日志 |
| `General.PollInterval` | 0.5 | 轮询间隔（秒） |
| `State.LastApplied` | 空 | 上次写入值台账，跨重启防重复放大，**勿手改** |
| `General.SyncAvailableCapacity` | true | 同时同步真实装载容量 `AvailableCapacity`（关掉 = 只改显示数字，退回旧行为） |

### BuildAnywhere（`marvis.bnw.buildanywhere.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.Enabled` | true | 总开关，关闭后恢复原始交互半径与路径距离 |
| `General.InteractRadius` | 20000 | 生效的交互半径（米），只需大于地图尺寸即等同无限 |
| `General.MaxInteractPathDistance` | float.MaxValue | 生效的寻路距离上限（米），控制远程取料/拆除距离 |
| `General.AllowDismantleWhenBagFull` | true | 背包容量不足时仍允许拆除（材料按原逻辑掉落） |
| `General.KeepInteractRingVisual` | true | 地面交互范围圈保持原尺寸（仅视觉） |
| `Diagnostics.VerboseLog` | true | 输出诊断日志（实体数量变化、值写入、当前半径） |

### CameraMoveSpeed（`marvis.bnw.cameramovespeed.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.Enabled` | true | 总开关，关闭后保持原版速度 |
| `Speed.Multiplier` | 5 | 普通 WASD 平移倍率（1 = 原版） |
| `Speed.ShiftMultiplier` | 3 | LeftShift + WASD 快速平移倍率（1 = 原版快速平移） |
| `Speed.ApplyToEdgePan` | false | 是否也放大鼠标贴屏幕边缘的平移（用 Multiplier） |
| `Debug.TranspilerDiagnostics` | false | 输出 Transpiler 匹配过程，仅排查用 |

### FastShootCooldown（`marvis.bnw.fastshoot.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.Enabled` | true | 总开关，关闭后把冷却还原为首次观察到的原始值 |
| `General.CooldownSeconds` | 0.1 | 玩家武器目标射击冷却（秒），取值范围 0.001–5；实际射速仍受帧率限制 |
| `General.AffectAllWeapons` | false | 同时把玩家以外的所有武器（含敌人）压到 CooldownSeconds；默认为 false，只改玩家武器 |
| `General.InfiniteAmmo` | false | 把玩家武器弹药补满，避免高射速瞬间打空进入换弹 |
| `Diagnostics.VerboseLog` | true | 输出武器实体摘要、玩家武器明细、写值统计 |

### LavaSentryPlacement（`marvis.bnw.lavasentryplacement.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.Enabled` | true | 总开关，关闭后不做任何干预 |
| `General.OverrideCodes` | `1,3,4,5,6,9` | 允许强制改为"可放置"的失败码（逗号分隔）；默认保留 2，避免建筑互相重叠 |
| `General.AllowRects` | 空 = 全地图 | 生效区域，世界坐标 XZ 矩形，格式 `x1,z1,x2,z2`，多个用 `;` 分隔 |
| `General.AllowBuildingTypes` | `38` | 只对这些 buildingType 生效；留空 = 全部建筑。已知：37=信标 38=警哨 16=太阳能板 51=莱维矿采集器 |
| `Diagnostics.VerboseLog` | false | 输出放置/搬迁判定失败码、位置、建筑类型 |
| `Diagnostics.LogThrottleSeconds` | 0.5 | 同一位置日志最短间隔（秒） |

### NoBuildSpacing（`marvis.bnw.nobuildspacing.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.SkirtSize` | -0.1 | 建筑放置检测盒的额外外扩量（米）。原版约 0.4~0.5；负值 = 内缩，`-0.1` 即每边内缩 0.05 米。建议范围 -1 ~ 0.5，改回 `0.4` 恢复原版 |
| `General.VerboseLog` | true | 放置时输出检测盒尺寸诊断日志 |

### SnowPlacement（`marvis.bnw.snowplacement.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.Enabled` | true | 总开关，关闭后不做任何干预 |
| `General.AllowOnSnow` | true | 放行 `InvalidSurfaceSnow(6)`，允许在雪地建 |
| `General.ExtraCodes` | 空 | 额外放行的失败码（逗号分隔）；填 3 会放开不可建地表，一般别填 |
| `General.OnlyBuildingTypes` | 空 | 只对指定 buildingType 生效；留空 = 所有建筑 |
| `Walk.RequireWalkableGround` | true | 核心拦截项：放行前补做导航网格校验，落点须有可行走节点；关掉即回到"水面也能建"的旧行为 |
| `Walk.LandGraphIndex` | 0 | 陆地行走图索引（与原版普通建筑一致） |
| `Walk.WaterGraphIndex` | 1 | 水/船行走图索引 |
| `Walk.WaterBuildType` | 2003 | 该 buildingType 改用 `WaterGraphIndex` 校验 |
| `Walk.ProbeRadius` | 0.5 | 二段容差（米）。先用严格容差 0.01 米判定，失败后按该半径找最近可走节点兜底；雪地仍被拦时先调大 |
| `Walk.SkipWalkCheckTypes` | 空 | 不做导航校验的 buildingType（逗号分隔） |
| `Debug.GroundCastDebugLog` | false | 日志附带 GroundCast 采样高度，仅诊断，不参与判定 |
| `Debug.VerboseLog` | true | 输出每次放行/拒绝的判定日志 |
| `Debug.LogThrottleSeconds` | 0.4 | 同一位置日志最短间隔（秒） |

### SolarNoOverlap（`marvis.bnw.solarnooverlap.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.AllowOverlappingRanges` | true | true = 取消太阳能收集器圆形范围不可重叠的限制；false = 恢复原版校验 |
| `General.VerboseLog` | true | 放行时输出诊断日志（1 秒限流并累计次数） |

### TurretHealthX5（`marvis.bnw.turrethealthx5.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.Enabled` | true | 总开关；false = 下一次轮询把机枪塔血量还原为原始值 |
| `General.HealthMultiplier` | 5 | 血量倍率，范围 1–50，5 = 原始血量 × 5 |
| `Diagnostics.VerboseLog` | true | 输出诊断日志（炮塔数量、原始值记录、每次写值、被排除的实体） |

### NoSteamDecay（`marvis.bnw.nosteamdecay.cfg`）

| 参数 | 默认值 | 含义 |
|---|---|---|
| `General.Enabled` | true | 总开关；false = 恢复原版蒸汽半衰期 |
| `General.PollInterval` | 1 | 复查间隔（秒），蒸汽条目移除后无需高频复查 |
| `General.SteamItemTypeKey` | 57 | 蒸汽在 `DecayConfigs` 中的键值（`ItemType.Steam` = 57），一般不需要改 |
| `General.Verbose` | true | 输出详细日志 |
| `General.HideDecayUi` | true | 让蒸汽在物品界面与普通物品视觉一致：去掉半衰期说明文案与橙色背景；false = 只关界面美化、保留功能 |

## 五、常见排查

- 全部 Mod 日志统一写在 `BepInEx\LogOutput.log`，搜索 `[SnowBuild]`、`[LavaSentry]`、`[CamSpeed]`、`[SolarNoOverlap]`、`[FastShoot]`、`[TurretHP]`、`[NoSteamDecay]` 等前缀定位。
- 日志出现"未找到目标方法"或"共挂钩 0 个方法"，说明游戏版本变更导致方法签名变化，对应功能不生效。
- 放行非法地形后建筑可能出现贴地高度异常，或后续被区域规则清除，属预期风险。
*（内容由AI生成，仅供参考）*
