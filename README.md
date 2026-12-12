<div align="center">

<img width="1280" height="340" alt="ItemLens Banner" src="https://github.com/user-attachments/assets/cc5c8143-643b-4f5c-a2fc-4a913009d29f" />

<br />
<br />

<a href="https://github.com/Yuanly666/ItemLens/releases/latest">
  <img src="https://img.shields.io/github/v/release/Yuanly666/ItemLens?style=for-the-badge&color=10b981&label=Release" alt="Latest Release" />
</a>
<a href="https://github.com/Yuanly666/ItemLens/releases">
  <img src="https://img.shields.io/github/downloads/Yuanly666/ItemLens/total?style=for-the-badge&color=38bdf8&label=Downloads" alt="Downloads" />
</a>
<a href="https://github.com/Yuanly666/ItemLens/actions">
  <img src="https://img.shields.io/github/actions/workflow/status/Yuanly666/ItemLens/main.yml?style=for-the-badge&label=Build" alt="Build Status" />
</a>
<a href="https://github.com/Yuanly666/ItemLens/releases">
  <img src="https://img.shields.io/badge/Minecraft-1.20.1%20--%2026.3-22c55e?style=for-the-badge" alt="Minecraft Versions" />
</a>
<a href="https://fabricmc.net/">
  <img src="https://img.shields.io/badge/Loader-Fabric-dbd0b4?style=for-the-badge" alt="Fabric" />
</a>
<a href="LICENSE">
  <img src="https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge" alt="MIT License" />
</a>

<p>
  <a href="https://github.com/Yuanly666/ItemLens/releases/latest"><b>一键下载最新版本</b></a> ·
  <a href="#-核心特性"><b>核心特性</b></a> ·
  <a href="#-操作指南"><b>操作指南</b></a> ·
  <a href="#-版本支持矩阵"><b>支持版本</b></a>
</p>

</div>
## 📸 实机效果

**按 `K` 一键搜索全仓库，查看总库存与所在箱子**
<img width="1920" height="1001" alt="image" src="https://github.com/user-attachments/assets/55cf49bf-eea6-4b1a-872b-976e1a185185" />


**点击箱子隔墙高亮 + 顶部罗盘导航指路**
<img width="1920" height="1001" alt="image" src="https://github.com/user-attachments/assets/126a1577-2308-4318-97c9-d01950e5f786" />


**打开箱子自动绿框标出目标格子（潜影盒也能直接定位）**
<img width="794" height="857" alt="image" src="https://github.com/user-attachments/assets/89c2e675-a653-45bf-b052-40034d8cbf01" />

**支持在容器中直接搜索，支持搜索附魔书的词条**

<img width="585" height="784" alt="image" src="https://github.com/user-attachments/assets/41fbc679-8c86-4cbf-bb3b-5cd3c203cceb" />


https://github.com/user-attachments/assets/8d0facfd-e933-4544-9c38-c2ae31aa7fba




## ✨ 核心特性

- **现代暗色毛玻璃控制台**：Spotlight 风格四标签面板（**搜索 / 清单 / 体检 / 设置**），自定义扁平圆角控件、悬停完整详情卡、千分位数量徽章与细滚动条。
- **深度模糊检索与潜影盒递归展开**：支持中英文名、物品 ID、附魔属性（附魔书/装备）、药水效果与自定义重命名独立区分，自动拆解箱子与背包内潜影盒的全部物品并精确统计总数。
- **穿墙透视 + 通天光柱 + 顶部罗盘 HUD**：选中容器后隔墙高亮翡翠绿边框与光柱，屏幕顶部悬浮 8 方向实时罗盘箭头与距离；支持**一键「✦亮全部」**同时照亮所有同物箱子。
- **箱内呼吸聚光灯搜索**：打开任意容器自带顶部搜索条，匹配槽位呈现通透翡翠呼吸光框与四角锁定角标，无关物品柔和压暗，装有目标物品的潜影盒自动亮灯。
- **备料清单 & 仓库体检**：实时对照全图库存计算建筑/合成材料缺口；自动揪出散落在 3 个以上箱子里的零散物品并支持一键清理空箱记录。
- **纯客户端高性能存储**：`128×128` 区域分片 GZIP 压缩 + 有界 LRU 内存缓存 + 异步原子落盘，严格按「账号 / 服务器 / 子服指纹 / 维度」四级隔离，多人服完全安全。

## ⌨️ 操作指南

| 快捷键 / 指令 | 说明 |
| :--- | :--- |
| **`K`** | 打开 / 呼出灵镜控制台（可在按键设置修改） |
| **`G`** | 鼠标指着背包/箱内物品，或准星对准世界方块/手持物品，一键秒搜全图库存 |
| **`Backspace`** | 清除当前所有透视高亮与导航 HUD |
| **`右键` 物品行** | 收藏 / 取消收藏物品（金色 `★` 自动置顶） |
| **`中键` 容器行** | 一键复制 `容器名 (x, y, z) [维度]` 到剪贴板 |
| **`/il note <名称>`** | 为刚打开或正在追踪的容器设置自定义备注名（`/il note clear` 清除） |
| **`/il stats`** | 查看当前隔离空间、已索引容器总数与内存缓存状态 |
| **`/il subserver <名称>`** | 在代理群组服下手动指定当前子服分组名 |

## 📦 版本支持矩阵

前往右侧 <a href="https://github.com/Yuanly666/ItemLens/releases/latest"><b>Releases</b></a> 页面，下载对应游戏版本的 `.jar` 并与对应版本的 **Fabric API** 一同放入 `mods` 文件夹即可：

| Minecraft 版本 | 加载器 | Java 要求 | 构建状态 |
| :---: | :---: | :---: | :---: |
| **26.3** | Fabric | Java 25 | ✅ 自动同步发布 |
| **26.1** | Fabric | Java 25 | ✅ 自动同步发布 |
| **1.21.11** | Fabric | Java 21 | ✅ 自动同步发布 |
| **1.21.4** | Fabric | Java 21 | ✅ 自动同步发布 |
| **1.21.1** | Fabric | Java 21 | ✅ 自动同步发布 |
| **1.20.1** | Fabric | Java 17 | ✅ 自动同步发布 |

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源，欢迎提交 Issue 与 Pull Request。
