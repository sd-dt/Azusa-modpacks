# Azusa 整合包

[简体中文](README.md) | [English](README_EN.md)

![icon](icon.png)

> **sd_dt** 的 Minecraft 客户端整合包发布仓库。
> 当前主线：**1.21.11 / Fabric 0.20.1**；历史线见下方「26.2 / 26.3 归档」。

---

## 版本说明

| 版本 | 定位 | 说明 |
|---|---|---|
| **Azusa-v3.0.0-1.21.11-via** | **主要维护版本** | 基于 **Minecraft 1.21.11 + Fabric 0.20.1**，内置 ViaFabricPlus 跨版本支持。**可直接进入 26.3 TSL 服务器。** 后续更新都在此线。 |
| **26.3 系列**（v2.0.5test / superfps-vulkan） | 测试版本 | 基于 Minecraft 26.3。**仍在测试阶段，稳定性无法确定**，可能出现模组崩溃或功能异常。 |
| **26.2 系列**（v2.1.3 及更早） | 稳定归档 | 基于 Minecraft 26.2 + Fabric 0.19.5，已停止更新，保留供存档与回滚使用。 |

### 关于 v2.0.5-superfps-vulkan-26.3

这是 **Vulkan 加载器**（Vitrail）版本，与常规 OpenGL 后端不同：

- HUD 渲染链路走 Vulkan，部分依赖 OpenGL 立即模式的模组**无法正常工作**
- 光影与区块渲染的兼容性问题较多，**模组兼容性有待提升**
- 仅建议在对 Vulkan 有明确需求、且接受功能缺失时使用

**日常使用请选择 `Azusa-v3.0.0-1.21.11-via`。**

> ⚠️ **26.2 已停止更新**
>
> 26.2 线因不可名状的模组冲突（多方依赖同一 API 的不同实现，无法在包内共存）**不再更新**。
> 由于上游模组持续变化，**先前发布的 26.2 版本也可能无法启动** —— 若遇到启动失败，请改用
> `Azusa-v3.0.0-1.21.11-via`。26.2 的 Release 仅作存档保留，不再提供修复。

---

## 下载

| 版本 | Minecraft | 加载器 | 说明 |
|---|---|---|---|
| **v3.0.0-1.21.11-via** | 1.21.11 | Fabric 0.20.1 | **最新** · 当前主线 |
| v2.0.5-superfps-vulkan-26.3 | 26.3 | Fabric 0.20.1 | 26.3 测试线 |
| v2.0.5test-26.3 | 26.3 | Fabric 0.20.1 | 26.3 测试线 |
| v2.1.3-26.2 | 26.2 | Fabric 0.19.5 | 26.2 稳定线（最终版）|
| v2.1.2-26.2 | 26.2 | Fabric 0.19.5 | 历史 |
| v2.1.1-26.2 | 26.2 | Fabric 0.19.5 | 历史 |
| v2.1-26.2 | 26.2 | Fabric 0.19.5 | 历史 |
| v2.0-26.2 | 26.2 | Fabric 0.19.5 | 历史 |
| v2.0-test-26.2 | 26.2 | Fabric 0.19.5 | 历史 |

所有版本在 [Releases](https://github.com/sd-dt/Azusa-modpacks/releases) 页面下载。

---

## v3.0.0-1.21.11-via

**Minecraft 1.21.11 + Fabric 0.20.1**，ViaFabricPlus 跨版本支持。

| 项 | 内容 |
|---|---|
| 文件 | `Azusa-v3.0.0-1.21.11-via.mrpack` |
| 大小 | 597.2 MB |
| SHA256 | `F3A5103DDB7CE09F3ADDDB9A18561C096A9D042A14BC7755A683CF01D501B214` |
| 模组 | 138 个（含 2 个 `.disabled`）|
| 配置 | 461 个文件 |
| 光影 | Complementary Reimagined / Unbound + Euphoria Patches 等 |
| 材质包 | 7 个 |

**内含：**

```
overrides/
├── mods/               138 文件  (含 2 个 .disabled)
├── config/             461 文件  (含 MuoniumPlayer 的 Skija 原生库)
├── shaderpacks/      3,297 文件
├── resourcepacks/        7 文件
├── CustomSkinLoader/   486 文件
├── options.txt
└── servers.dat
```

**导入：**

- **PCL**：版本管理 → 导入整合包
- **Modrinth App**：拖入窗口，或 Add instance → From file
- **手动**：解开 .mrpack，把 `overrides/` 内容复制到实例根目录

**注意：**

- 整合包不含游戏本体和 Fabric Loader，启动器会自动下载
- `config/muonium/qishui-backend/` 已排除（音乐流缓存，运行时会自动重建）
- 两个 `.disabled` 后缀的模组保持禁用状态，需要时去掉后缀即可启用

---

# 26.2 / 26.3 归档

以下为早期 26.2 / 26.3 线的技术文档，保留备查。

﻿# Azusa 26.2 / 26.3

**简体中文** | [English](README_EN.md)

![icon](icon.png)

> Minecraft **26.2**（Fabric **0.19.5**，稳定线）/ **26.3**（Fabric **0.20.1**，测试线）客户端整合包 · 作者 **sd_dt**

安装：用 Modrinth App / PCL / HMCL 等启动器导入 Releases 里的 `.mrpack`：
**26.3 测试版** `Azusa-v2.0.5test-26.3.mrpack`（Pre-release），**26.2 稳定版** `Azusa-v2.1.3-26.2.mrpack`；
历史版本见 <https://github.com/sd-dt/Azusa-v2.0-26.2/releases>。

26.2 线：**126 个模组来自 Modrinth**，其余 **24 个**无法在 Modrinth 上找到（自制、社区改版或非 Modrinth 发布），下面逐个说明。
26.3 测试线：**123 个来自 Modrinth**，**21 个随包提供**（清单见该版本 Release 说明）。

配方查看器使用 **REI（Roughly Enough Items）**；26.2 附带自制补丁 `azusa_rei_noflash` 修复打开配方 / 在配方界面按 ESC 返回时的「黑闪一下」，26.3 暂未移植该补丁。

---

## 🧪 26.3 测试线（`v2.0.5test-26.3`）

**Minecraft 26.3 + Fabric 0.20.1**，Pre-release，与 26.2 稳定线并行发布。26.2 下还没有 26.3 构建的模组，本线暂不包含：
`Fuzz`、`MasaGadget`、`screenshot_viewer`、`rtssfix`、`syncmatica`、`gugle-carpet-addition`、`auto-clicker`、
`BridgingMod`、`main-menu-credits`、`azusa-safeshutdown`、`azusa_rei_noflash`。

| 变更 | 内容 |
|---|---|
| **`azusa_patches`**（新增，取代 26.2 的 `azusa_keyguard` / `bf1-nametag-hider` / 退出崩溃修复） | ① 26.3 的 `InputConstants` 直接读 SDL 键盘状态，非法键值会在进入世界时抛 `IndexOutOfBoundsException` → 越界键值一律判为未按下；② BetterF1 第二档（隐藏 HUD + 手）时同步隐藏玩家名牌；③ `TextureManager.close()` 改为先快照再遍历，消除退出时的 `ConcurrentModificationException`。 |
| 类名重命名 | 26.3 把 `EnderMan` 改成 `Enderman`，`carpet-ams-addition` 必须用 26.3 版，否则 mixin target 缺失会直接拒绝启动。 |
| 渲染 | Iris 1.11.7 + Sodium 0.9.3-beta.1 + Voxy 0.2.20，统一走 **OpenGL** 后端；26.3 的 Vulkan 路径（Vitrail）实测光影与区块兼容性问题过多，本线不启用。 |
| 新增模组 | `zoomify`、`UniversalEnchantmentInfo`、`malilibime`，以及包内各模组的 26.3 版本。 |
| 汉化 | CozyBA 的 12 个语言 JSON 含 `//` 注释与尾逗号，会让整条语言加载失败并把游戏退回英文，已全部修正后再入包。 |

`litematica-printer-EMT-Azusa`、`chunkyfly`、`chord`、`instance-mover`、`mcedia`、`satella`、`TSL-Web` 等自制/改版模组均已提供 26.3 构建。

---

## 📌 不在 Modrinth 上的模组（26.2 线随包提供，共 24 个）

### 自制

| 模组 | 功能 |
|---|---|
| **`azusa-safeshutdown`** | **修复退出游戏必崩的问题**。两处根因：① `TextureManager.close()` 关闭纹理时若有其它线程/模组同时改动纹理表，会抛 `ConcurrentModificationException` → 改为**先快照再逐个关闭**；② GL 上下文已销毁后仍执行 `TextureManager.tick()`，触发 native 层 `No context is current` 崩溃 → 现在**检测到上下文消失就跳过 tick**。 |
| **`litematica-printer-EMT-Azusa`** | **投影打印机改版**（基于 [MoMortis/litematica-printer-EMT](https://github.com/MoMortis/litematica-printer-EMT)，AGPL-3.0，附完整源码）。新增/修复：球形放置与球形挖掘、**平面无边界挖掘**（不受投影选区限制）、破基岩分页与自研基岩破坏、**更好的排流体**（简单模式自动扫描附近水源 → 铺填充方块 → 整片盖住后自动切镐逐格挖掉）、**自动工具切换**（含耐久保护、可用完从**潜影盒取工具**）、数据包限流（自动上限/重置）、告示牌放置朝向修正、HUD 工作状态、冰水转换优化、副手放置、玻璃等额外方块保护。源码仓库：<https://github.com/sd-dt/litematica-printer-EMT-Azusa> |
| **`bf1-nametag-hider`** | **让玩家名牌跟着「更好的F1重制版」一起隐藏**。按 F1 循环到**第二次**（隐藏 HUD + 隐藏手部物品）时，玩家名牌同步消失；第一次（只隐藏 HUD）名牌仍在，第三次恢复。注入点是 `AvatarRenderer.submitNameDisplay` —— 26.2 里玩家渲染器**自己 override 了**这个方法且不调 `super`，所以打在父类 `EntityRenderer` 上的注入会被**静默绕过**（日志里一句报错都没有），这也是同类「切不掉玩家名牌」模组失效的根因。本实现只作用于玩家，不影响生物与其它实体名牌。 |
| **`azusa_rei_noflash`** | **修掉 REI 打开配方 / 按 ESC 返回时的「黑闪一下」**。REI 切界面走 `Minecraft.setScreenAndShow()`，该方法在切换后会**立刻强制多渲染一帧**，此时界面背景还没铺满 → 半透明黑底闪一下。本模组把该方法退回普通 `setScreen`（`@Inject` HEAD + cancel），下一帧正常呈现；26.2 里其它界面本来不走这个方法，行为不变。 |

### 自制资源包

| 资源包 | 功能 |
|---|---|
| **`Azusa 汉化补充&三叉戟修复`** | ① **按键设置汉化**：补齐各模组缺失的按键名，包含 26.2 的 `key.category.<命名空间>.<路径>` **派生键**、`tab.*` 前缀键，并把只存在于 `zh_tw` 的条目搬进 `zh_cn`（共 1300+ 条）；② **模组菜单汉化**：为没有中文的模组补 `modmenu.summaryTranslation.*`；③ **三叉戟模型翻转修复**。 |

### 社区改版 / 非 Modrinth 发布

| 模组 | 功能 |
|---|---|
| **`ModernUI`**（自编译版 3.13.7.13） | Modern UI 的 26.2 非官方移植（自编译）。修复内容包括：**"模糊只允许一次/帧"崩溃**、**`§` 颜色代码解析失效**（字母色码如 `§c` 被丢弃导致本该红色的字显示为白色）、**世界内文字（告示牌/名牌）渲染管线**等。 |
| **`tweakermore`**（社区修复版） | masa 的 TweakerMore：海量客户端微调（信息栏、经验条定位点、附魔等级显示、穿透交互、飞行速度增量、乐魂骑乘等），并提供投影材料收集等工具。 |
| **`screenshot_viewer`**（修复版） | 游戏内浏览/管理截图（不必退出游戏翻文件夹），修复版可在 26.2 正常使用。 |
| **`rtssfix`** | 修复 **RTSS / MSI Afterburner 注入**导致的 OpenGL 时间查询崩溃，并稳住帧率与帧时间显示。 |
| **`yuimorph`**（0.3.0，26.3→26.2 移植） | 客户端**自身伪装渲染**：把自己伪装成任意实体、伪装选择界面、快捷键与状态 HUD。**第一人称手臂子系统在 26.2 不可用**（26.3 专用渲染类在 26.2 不存在，已移除），其余功能正常。 |
| **`chunkyfly`** | 类 Chunky 的客户端模组：用**鞘翅自动飞行**来加载/生成区块，自动从背包与快捷栏取用非爆炸烟花，按最快方式飞行，左上角显示进度。 |
| **`chord`** | **手持乐器实时演奏**，服务端插件负责广播，聆听者零安装。 |
| **`satella`** | **村民交易自动化**（自动交易），本包内为 `dt` 构建。 |
| **`FriendWineSpin`**（朋友的酒） | 酒类玩法的封装模组（`fwspin-wrapper`）。 |
| **`halfmasa`** | 客户端实用工具：**Xaero 存档绑定、路径点、创造模式工具、背包界面、JEI/REI 查询历史**。 |
| **`configured`** | 为几乎所有模组**自动生成图形化配置界面**，免去手改配置文件。 |
| **`commandtiles`** | **指令快捷块**：把常用指令做成可点的方块/面板。 |
| **`disc_jockey`** | **唱片机自动化**：自动播放、自动切换唱片，可设定曲目。 |
| **`gugle-carpet-addition`** | Carpet 扩展模组，提供一批实用规则。 |
| **`gpumemleakfix`** | 修复 GPU **显存泄漏**（长时间游戏后显存持续增长的问题）。 |
| **`instance_mover`** | **游戏实例迁移**工具：把整个实例（存档/配置/模组）搬到别处。 |
| **`litematicapass`** | 把投影（Litematica）渲染到**独立 render target**，光影（Iris）不再影响或扭曲投影线框。 |
| **`mapmipmapmod`** | 修复**地图纹理的 mipmap**（远处地图不再闪烁/糊成一片）。 |
| **`mcedia-irispass`** | 把 Mcedia 的**游戏内屏幕**渲染到独立 render target，光影不再扭曲视频画面。 |
| **`TSL-Web`** | 在游戏内浏览 **TSL 社区**：动态流、评论、发帖、每日小事与多账号切换。 |

---

## 💡 小提示：双层快捷栏（不喜欢可以关掉）

如果你在 HUD 上发现**有两条快捷栏**，那是模组 **`double_hotbar`** 的功能 —— 它把**背包第 3 行**当成第二条快捷栏显示，
长按/双击按键可在两条栏之间切换。**如果你不喜欢它**：

* 在 `mods` 文件夹里找到 **`double_hotbar-*.jar`**，改名加 `.disabled` 即可（或直接删除）；
* 或者改 `config/double_hotbar.json5`：把 `"disableMod"` 设为 `true`；
* 也可以在游戏内的模组配置界面里关掉它。

---

## 📄 许可与致谢

* 自制模组与资源包：**sd_dt** 制作，可随整合包分发，转载请注明。
* `litematica-printer-EMT-Azusa` 基于 **MoMortis** 的 `litematica-printer-EMT`（AGPL-3.0），本改版同样以 **AGPL-3.0** 发布并附带完整源码。
* 包内各模组版权归**各自作者**所有；特别感谢 masa 系列、Sodium/Iris 生态与所有上游作者。
* 资源包 `CozyUI`、`Neko language pack` 等按其原始许可使用（本包**不含**禁止外传的 CozyBA 内容）。
