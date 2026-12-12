<div align="center">

<img width="1280" height="340" alt="ItemLens Banner" src="https://github.com/user-attachments/assets/cc5c8143-643b-4f5c-a2fc-4a913009d29f" />

<h1>灵镜 · ItemLens (IL)</h1>

<p>
  <strong>箱子太多找不到东西？按一下 <code>K</code> 搜名字，直接告诉你它在哪个箱子、哪个潜影盒里，还能隔墙高亮指路！</strong>
</p>

<p>
  <sub>纯客户端模组 · 服务器无需安装 · 仅记录你亲眼打开过的容器 · 支持 Fabric 1.20.1 ~ 26.3</sub>
</p>

<p>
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
</p>

<p>
  <a href="https://github.com/Yuanly666/ItemLens/releases/latest"><b>一键下载最新版本</b></a> ·
  <a href="#-怎么用3-步就懂"><b>3 步上手</b></a> ·
  <a href="#-实机效果"><b>实机效果</b></a> ·
  <a href="#-快捷键与指令"><b>快捷键</b></a> ·
  <a href="#-常见问题"><b>常见问题</b></a>
</p>

</div>

## 💡 这是干嘛用的？

玩生存、生电或多人服到了中后期，家里几十上百个箱子、潜影盒堆在一起，想找一把附魔镐或几组材料，往往要翻半天。

**ItemLens（灵镜）就是你的「仓库记忆助手」**：它会悄悄记住你打开过的每一个箱子，需要用东西时，像电脑搜文件一样一键搜出来，并直接把你带到箱子面前。

## 🚀 怎么用？（3 步就懂）

1. **正常开箱子**：装好模组后什么都不用管，你平时打开过的箱子、木桶、末影箱、潜影盒，模组会自动在本地帮你记账。
2. **按 `K` 键搜索**：想找东西时按 `K`，输入中文名、英文名、附魔（如“时运”）或铁砧改的名字，立刻列出**总库存**和**所有存放位置**。
3. **点击追踪指路**：点一下搜索结果中的箱子：
   - 目标箱子会**隔墙高亮**（还能一键亮全部存放该物品的箱子）；
   - 屏幕上方出现**方向罗盘和距离提示**，跟着走就行；
   - 打开箱子后，**目标格子会自动绿框标出**（装有该物品的潜影盒也会一起亮起来），其他格子自动变暗，一眼锁定！

## 📸 实机效果

**按 `K` 一键搜索全仓库，查看总库存与所在箱子**

<img width="1920" height="1001" alt="image" src="https://github.com/user-attachments/assets/55cf49bf-eea6-4b1a-872b-976e1a185185" />

**点击箱子隔墙高亮 + 顶部罗盘导航指路**

<img width="1920" height="1001" alt="image" src="https://github.com/user-attachments/assets/126a1577-2308-4318-97c9-d01950e5f786" />

**打开箱子自动绿框标出目标格子（潜影盒也能直接定位）**

<img width="794" height="857" alt="image" src="https://github.com/user-attachments/assets/89c2e675-a653-45bf-b052-40034d8cbf01" />

**支持在容器中直接搜索，支持搜索附魔书的词条**

<img width="585" height="784" alt="image" src="https://github.com/user-attachments/assets/41fbc679-8c86-4cbf-bb3b-5cd3c203cceb" />

**实机操作演示视频**

https://github.com/user-attachments/assets/8d0facfd-e933-4544-9c38-c2ae31aa7fba

## ✨ 还有哪些实用功能？

| 功能 | 玩家实际体验 |
| :--- | :--- |
| **潜影盒穿透搜索** | 不用把潜影盒放下来翻！箱子里的、背包里的潜影盒装了什么，都能直接搜到。 |
| **一键找同类 (`G` 键)** | 鼠标指着背包里的物品，或准星对着面前的方块按 `G`，直接查仓库里还剩多少。 |
| **分类筛选 & 排序** | 支持按「全部 / ★收藏 / 附魔 / 重命名 / 潜影盒 / 药水」筛选，按数量、距离或名称排序。 |
| **跨维度查找** | 可一键切换「本维度 / 全维度」，在主世界也能查下界和末地的箱子库存。 |
| **材料清单** | 盖建筑、做红石机器前把需要的材料加进清单，实时显示“已有 / 目标”进度条。 |
| **仓库体检** | 自动揪出散落在 3 个以上箱子里的杂物，以及早已搬空的旧箱子记录，支持一键清理。 |
| **箱子自定义备注** | 对着箱子输入 `/il note 红石零件`，以后在搜索列表里直接显示你的备注名。 |
| **多服自动隔离** | 自动按「账号 / 服务器 / 子服 / 维度」分开保存数据，换服玩绝不串档。 |

## 📦 下载与安装

本模组为 **100% 客户端模组**，只需要装在**你自己的游戏客户端**里，单人存档和任意多人服务器均可直接使用。

1. 前置依赖：先安装对应 MC 版本的 [Fabric Loader](https://fabricmc.net/) 和 [Fabric API](https://modrinth.com/mod/fabric-api)。
2. 下载模组：前往右侧 [**Releases 页面**](https://github.com/Yuanly666/ItemLens/releases/latest)，下载与你游戏版本对应的 `.jar` 文件。
3. 放入文件夹：将 `.jar` 文件放进 `.minecraft/mods` 目录，启动游戏即可。

### 支持的 Minecraft 版本

| Minecraft 版本 | 加载器 | Java 要求 | 构建状态 |
| :---: | :---: | :---: | :---: |
| **26.3** | Fabric | Java 25 | ✅ 自动同步发布 |
| **26.1** | Fabric | Java 25 | ✅ 自动同步发布 |
| **1.21.11** | Fabric | Java 21 | ✅ 自动同步发布 |
| **1.21.4** | Fabric | Java 21 | ✅ 自动同步发布 |
| **1.21.1** | Fabric | Java 21 | ✅ 自动同步发布 |
| **1.20.1** | Fabric | Java 17 | ✅ 自动同步发布 |

## ⌨️ 快捷键与指令

| 按键 / 操作 | 作用 |
| :--- | :--- |
| **`K`** | 打开 / 关闭 ItemLens 搜索面板（可在按键设置修改） |
| **`G`** | 快速查找鼠标悬停的物品，或准星指向的方块 / 手持物品 |
| **`Backspace`** | 清除当前的隔墙高亮与导航提示 |
| **`鼠标右键`**（物品列表） | 收藏 / 取消收藏该物品（金色 `★` 置顶） |
| **`鼠标中键`**（容器列表） | 一键复制 `容器名 (x, y, z) [维度]` 到剪贴板 |

| 指令 | 作用 |
| :--- | :--- |
| `/il` | 打开搜索面板 |
| `/il clear` | 清除高亮标记 |
| `/il note <名称>` | 给刚打开或正在追踪的容器添加自定义备注（`/il note clear` 清除） |
| `/il stats` | 查看当前已记录的容器与物品统计 |
| `/il subserver <名称>` | 在群组服中手动指定当前子服名称（防跨子服串数据） |

## ❓ 常见问题

**Q：为什么我刚装完按 `K`，里面是空的 / 搜不到箱子里的东西？**
A：为了完全合规且不依赖服务端插件，本模组**不会透视未打开过的箱子**。你只需要正常打开一次箱子，模组就会立刻记住里面的东西，之后随时都能搜到。

**Q：多人服务器能用吗？算不算作弊？**
A：纯客户端记录你自己看过的箱子内容，相当于自带一本“自动更新的记事本”，服务器无需安装。不过不同服务器规则不同，使用前建议确认所在服的客户端模组规定。

**Q：数据存在哪里？换服务器会混在一起吗？**
A：所有记录都以压缩文件保存在本地 `.minecraft/itemlens_data/` 目录中，会自动按账号、服务器、子服和维度严格隔离，不会混淆，也不影响游戏帧率。

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源，欢迎提交 Issue 与 Pull Request。
