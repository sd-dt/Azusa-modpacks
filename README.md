# Azusa Modpacks

Azusa 整合包发布仓库。

## 当前版本

| 版本 | Minecraft | 加载器 | 文件 |
|---|---|---|---|
| **v2.1.2** | 1.21.11 | Fabric 0.20.1 | `Azusa-v2.1.2-1.21.11-via.mrpack` (597.2 MB) |

## 下载

前往 [Releases](https://github.com/sd-dt/Azusa-modpacks/releases) 页面下载 `.mrpack` 文件。

**SHA256 校验：**

```
F3A5103DDB7CE09F3ADDDB9A18561C096A9D042A14BC7755A683CF01D501B214
```

```powershell
Get-FileHash "Azusa-v2.1.2-1.21.11-via.mrpack" -Algorithm SHA256
```

## 依赖

整合包**不含** Minecraft 本体和 Fabric Loader，导入时启动器会自动下载：

- Minecraft **1.21.11**
- Fabric Loader **0.20.1**

## 导入方式

### 方式一：PCL

版本管理 → 导入整合包 → 选择 `.mrpack` 文件

### 方式二：Modrinth App

把 `.mrpack` 拖进窗口，或 Add instance → From file

### 方式三：手动还原

```
1. 新建实例（MC 1.21.11 + Fabric 0.20.1）
2. 把 .mrpack 当 zip 解开
3. 将 overrides/ 里的全部内容复制到实例根目录
4. 启动
```

## 内含内容

```
overrides/
├── mods/               138 文件  (含 2 个 .disabled)
├── config/             461 文件  (含 MuoniumPlayer 的 skija 原生库)
├── shaderpacks/      3,297 文件  (Complementary / Euphoria Patches 等)
├── resourcepacks/        7 文件
├── CustomSkinLoader/   486 文件
├── options.txt
└── servers.dat
```

## 说明

- 服务器列表已内置，首次进游戏可以直接看到
- 皮肤缓存已带，不需要重新下载
- `config/muonium/qishui-backend/` 已排除（音乐流缓存，运行时会自动重建）
- 两个 `.disabled` 后缀的模组保持禁用状态，需要时去掉后缀即可启用

## 版本历史

| 版本 | 日期 | 变更 |
|---|---|---|
| v2.1.2 | 2026-12-07 | 首个发布版本 |
