# 个人游戏攻略 SPA 库

基于 **GitHub Pages** 的完全免费、零绑卡手机端互动游戏攻略集合站（Unified Antigravity 浅色书架 × 各游戏独立主题皮肤）。

- **攻略库首页（Antigravity 浅色）**：[https://cyrilkong.github.io/game-guides/](https://cyrilkong.github.io/game-guides/)
- **《空洞骑士》112%（圣巢深蓝皮肤）**：[https://cyrilkong.github.io/game-guides/hollow-knight/](https://cyrilkong.github.io/game-guides/hollow-knight/)（离线版：`hollow-knight/hollow-knight-guide-offline.html`）
- **《空洞骑士：丝之歌》107%（羊皮绯红皮肤 + 悲恸之海 DLC）**：[https://cyrilkong.github.io/game-guides/silksong/](https://cyrilkong.github.io/game-guides/silksong/)（离线版：`silksong/silksong-guide-offline.html`）
- **《秘奥：秘宇奥忆》（轨道机舱皮肤）**：[https://cyrilkong.github.io/game-guides/mio/](https://cyrilkong.github.io/game-guides/mio/)（离线版：`mio/mio-guide-offline.html`）

## 功能
1. **统一浅色书架**：动态「上次游玩」英雄卡片、实时收集进度条、⋮ 原生抽屉管理、圆形 + FAB 一键导入本地临时 `.html` 攻略 SPA。
2. **数据同步**：支持直连开放 CORS 的游戏地图 / 标点 API（雪球 MIO / 丝之歌、原生正交地图数据），缓存到 IndexedDB 并可下载 JSON。
3. **空间管理**：可视化空间占比条，一键导出、恢复或删除 `localStorage` 游戏存档及各游戏 `IndexedDB` 自定义底图 / API 缓存。
