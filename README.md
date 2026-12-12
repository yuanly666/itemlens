<img width="1280" height="340" alt="banner" src="https://github.com/user-attachments/assets/cc5c8143-643b-4f5c-a2fc-4a913009d29f" />
<div align="center">


<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 340" width="1280" height="340">
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#0B0F19"/>
      <stop offset="55%" stop-color="#0F172A"/>
      <stop offset="100%" stop-color="#0B1320"/>
    </linearGradient>
    <radialGradient id="glowLeft" cx="22%" cy="50%" r="42%">
      <stop offset="0%" stop-color="#10B981" stop-opacity="0.22"/>
      <stop offset="60%" stop-color="#0EA5E9" stop-opacity="0.06"/>
      <stop offset="100%" stop-color="#0B0F19" stop-opacity="0"/>
    </radialGradient>
    <linearGradient id="accentLine" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#10B981" stop-opacity="0"/>
      <stop offset="25%" stop-color="#34D399" stop-opacity="0.95"/>
      <stop offset="75%" stop-color="#38BDF8" stop-opacity="0.95"/>
      <stop offset="100%" stop-color="#38BDF8" stop-opacity="0"/>
    </linearGradient>
    <linearGradient id="lensGrad" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#34D399"/>
      <stop offset="100%" stop-color="#0EA5E9"/>
    </linearGradient>
    <pattern id="dotGrid" width="28" height="28" patternUnits="userSpaceOnUse">
      <circle cx="2" cy="2" r="1.1" fill="#334155" fill-opacity="0.45"/>
    </pattern>
  </defs>

  <!-- Rounded dark container -->
  <rect x="0" y="0" width="1280" height="340" rx="18" fill="url(#bg)"/>
  <rect x="0" y="0" width="1280" height="340" rx="18" fill="url(#dotGrid)"/>
  <rect x="0" y="0" width="1280" height="340" rx="18" fill="url(#glowLeft)"/>
  <rect x="1" y="1" width="1278" height="338" rx="17" fill="none" stroke="#1E293B" stroke-width="2"/>
  <rect x="180" y="0" width="920" height="3" fill="url(#accentLine)"/>

  <!-- Minimalist geometric vector emblem (Minecraft block + lens) -->
  <g transform="translate(155, 170)">
    <!-- Subtle outer ring -->
    <circle cx="0" cy="0" r="78" fill="#0F172A" fill-opacity="0.85" stroke="#1E293B" stroke-width="2"/>
    <circle cx="0" cy="0" r="66" fill="none" stroke="url(#lensGrad)" stroke-width="3.5" stroke-dasharray="8 6" opacity="0.55"/>

    <!-- Isometric minimalist chest/cube inside lens -->
    <polygon points="0,-32 28,-16 0,0 -28,-16" fill="#34D399" fill-opacity="0.28" stroke="#34D399" stroke-width="2.2" stroke-linejoin="round"/>
    <polygon points="-28,-16 0,0 0,32 -28,16" fill="#10B981" fill-opacity="0.18" stroke="#34D399" stroke-width="2.2" stroke-linejoin="round"/>
    <polygon points="28,-16 0,0 0,32 28,16" fill="#38BDF8" fill-opacity="0.16" stroke="#38BDF8" stroke-width="2.2" stroke-linejoin="round"/>

    <!-- Crisp magnifying lens rim & handle -->
    <circle cx="0" cy="0" r="52" fill="none" stroke="url(#lensGrad)" stroke-width="5.5"/>
    <line x1="37" y1="37" x2="66" y2="66" stroke="url(#lensGrad)" stroke-width="8" stroke-linecap="round"/>

    <!-- Corner target brackets -->
    <path d="M-44,-34 L-44,-44 L-34,-44" fill="none" stroke="#6EE7B7" stroke-width="2.5" stroke-linecap="round"/>
    <path d="M44,-34 L44,-44 L34,-44" fill="none" stroke="#6EE7B7" stroke-width="2.5" stroke-linecap="round"/>
    <path d="M-44,34 L-44,44 L-34,44" fill="none" stroke="#6EE7B7" stroke-width="2.5" stroke-linecap="round"/>
  </g>

  <!-- Crisp Typography -->
  <g transform="translate(285, 138)">
    <text x="0" y="0" font-family="'Segoe UI', -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Microsoft YaHei', sans-serif" font-size="64" font-weight="800" fill="#F8FAFC" letter-spacing="-1">ItemLens</text>
    <rect x="292" y="-44" width="84" height="36" rx="8" fill="#12382B" stroke="#1F5E49" stroke-width="1.5"/>
    <text x="334" y="-19" text-anchor="middle" font-family="'PingFang SC', 'Microsoft YaHei', sans-serif" font-size="20" font-weight="700" fill="#34D399">灵镜</text>

    <text x="2" y="42" font-family="'Segoe UI', -apple-system, 'PingFang SC', 'Microsoft YaHei', sans-serif" font-size="22" font-weight="400" fill="#94A3B8">Smart Storage Search, X-Ray Highlight &amp; Inventory Companion for Minecraft</text>

    <!-- Clean feature pills -->
    <g transform="translate(0, 72)" font-family="'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif" font-size="14" font-weight="600">
      <rect x="0" y="0" width="142" height="30" rx="7" fill="#162033" stroke="#273349" stroke-width="1.2"/>
      <circle cx="16" cy="15" r="3.5" fill="#34D399"/>
      <text x="28" y="20" fill="#E2E8F0">Fabric 1.20.1–26.3</text>

      <rect x="154" y="0" width="128" height="30" rx="7" fill="#162033" stroke="#273349" stroke-width="1.2"/>
      <circle cx="170" cy="15" r="3.5" fill="#38BDF8"/>
      <text x="182" y="20" fill="#E2E8F0">Shulker Unpack</text>

      <rect x="294" y="0" width="124" height="30" rx="7" fill="#162033" stroke="#273349" stroke-width="1.2"/>
      <circle cx="310" cy="15" r="3.5" fill="#FBBF24"/>
      <text x="322" y="20" fill="#E2E8F0">100% Client-Side</text>

      <rect x="430" y="0" width="112" height="30" rx="7" fill="#162033" stroke="#273349" stroke-width="1.2"/>
      <circle cx="446" cy="15" r="3.5" fill="#C084FC"/>
      <text x="458" y="20" fill="#E2E8F0">MIT Open Source</text>
    </g>
  </g>
</svg>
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
