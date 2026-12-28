# 个人游戏攻略 SPA 库

基于 **GitHub Pages** 的完全免费、零绑卡手机端互动游戏攻略集合站。

- **攻略库首页**：[https://cyrilkong.github.io/game-guides/](https://cyrilkong.github.io/game-guides/)
- **《秘奥：秘宇奥忆》互动攻略**：[https://cyrilkong.github.io/game-guides/mio/](https://cyrilkong.github.io/game-guides/mio/)（离线版：`mio/mio-guide-offline.html`）
- **《空洞骑士》112% 全结局全收集攻略**：[https://cyrilkong.github.io/game-guides/hollow-knight/](https://cyrilkong.github.io/game-guides/hollow-knight/)（离线版：`hollow-knight/hollow-knight-guide-offline.html`）
- **《空洞骑士：丝之歌》107% 全结局全收集攻略（含悲恸之海 DLC）**：[https://cyrilkong.github.io/game-guides/silksong/](https://cyrilkong.github.io/game-guides/silksong/)（离线版：`silksong/silksong-guide-offline.html`）

## 功能
1. **攻略库**：统一入口查看各游戏收集进度、一键导出存档、导入本地临时 `.html` 攻略 SPA（存入浏览器 IndexedDB，随时一键删除）。
2. **API 拉取**：支持直连开放 CORS 的游戏地图 / 标点 API（如雪球 MIO / 丝之歌公开接口、原生正交地图数据），缓存到 IndexedDB 并可下载 JSON。
3. **数据清理**：一键查看、导出、恢复或删除 `localStorage` 游戏存档及 `IndexedDB` 自定义底图 / API 缓存。

## 如何删除过期攻略或新增攻略
- **删除过期攻略**：在 GitHub 网页/App 删除对应子目录（例如 `expired-game/`），并从 `guides.json` 中移除该条目，约 1 分钟后自动生效。
- **新增攻略**：上传 `<game>/index.html`（及可选瓦片目录）并在 `guides.json` 追加一条记录即可。
