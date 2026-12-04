# builda-games-archive

创游世界 / Builda H5 游戏构建归档（私有备份）。

- 游戏总数：3217 局
- 归档格式：每局一个原始构建包 `bundles/<hash>.zip`，作为 Release 附件保存
- 命名：`GD_<游戏ID>__<标题>.zip`
- 索引：[`index/games.json`](index/games.json)（含游戏 ID、标题、作者、引擎、包大小、MD5、构建地址、试玩地址）
- 原始构建总量：约 51.5 GB

## 目录结构

```
index/games.json        全站索引（3217 条）
releases: archive-001 … 每批 200 个构建包
```

## 说明

构建包为平台原始 `bundle.zip`，含 `index.html` / js / css / 内嵌资源；外置资源（`assetsBaseUrl` 下的大音频等）未包含，需要时按 `index/games.json` 里的 `play` 地址单独取。
