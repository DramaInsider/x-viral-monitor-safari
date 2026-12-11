# X Viral Monitor Safari（补丁版，非官方）

Unofficial patched build of the X Viral Monitor userscript, synced with extension v1.18.19, for Safari via the free Userscripts app.

非官方补丁版：官方油猴脚本已停滞，X 更新后徽章不显示，本补丁按扩展最新版的逻辑修复，Safari + 免费 Userscripts App 即可使用。

## 为什么需要这个补丁

- X Viral Monitor 没有原生 Safari 版，Safari 只能用油猴脚本。
- 官方脚本已停滞：桌面版 `x-viral-monitor.user.js` v0.1.23 最后更新 2026-08-10，手机版 v0.1.15 最后更新 2026-05-29。
- X 更新后，旧脚本装上也不显示流速徽章（桌面版、手机版实测均不显示）。
- 本补丁按扩展 v1.18.19（2026-12-10 发布）的逻辑同步修复，版本号 v0.1.24（2026-12-11）。

## 修复了什么

1. 抓数据的地址补全：旧脚本只认 `/i/api/graphql/`，X 新的裸 `/graphql/` 请求也能截到。
2. 加了页面读数兜底：拦截不到数据时，直接从页面读浏览量（analytics 链接的 aria-label、操作按钮、时间标签）。
3. 推文定位放宽：除 `article[data-testid="tweet"]` 外，也认没有该标记的 `<article>`（带推文特征才算）。
4. 徽章锚点兜底：`[data-testid="caret"]` 找不到时，改用 `button[data-slot="xds-menu-trigger"]`，并以 `User-Name` / `.x-middot-group` 定位表头行。
5. 转发修了：以前拿原推文的数据往转发上贴，现在用转发自己的数据。

## 安装（Safari on Mac）

1. App Store 搜索安装免费的 Userscripts App（作者 Justin Wasack）。
2. 在 Userscripts 里添加远程脚本，粘贴本仓库文件的 Raw 地址：
   `https://raw.githubusercontent.com/DramaInsider/x-viral-monitor-safari/main/x-viral-monitor-safari.user.js`
3. Safari → 设置 → 扩展，启用 Userscripts，并允许访问 x.com。
4. 打开 x.com 刷新，推文旁出现 🌱 / 🚀 / 🔥 流速徽章即成功。

> 也可以直接下载 `x-viral-monitor-safari.user.js`，放进 Userscripts 的脚本目录后刷新。

## 说明

- 本项目是社区补丁，**不是官方发布**。原项目：[Icy-Cat/x-viral-monitor](https://github.com/Icy-Cat/x-viral-monitor)，MIT 开源。
- 原作者更新官方脚本后，请优先用官方版本。
- 补丁只改免费的精简版脚本（徽章 + 排行榜），不含 Pro / 付费功能，也不发推文、不替你点发送——它只是个看爆款的工具。
- 文件头保留了原作者版权与 MIT 协议文本，LICENSE 文件与原仓库一致。

## License

MIT License — see [LICENSE](./LICENSE). Copyright (c) 2026 IcyCat.
