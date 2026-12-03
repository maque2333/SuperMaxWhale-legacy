# dsh-supermaxwhale-router

SuperMaxWhale（超级大肥鱼）的 **Router 集成 bundle**：一次安装 Router 模式、侧栏入口、侧栏模型、独立 Router 窗口和 Worker 计划看板。5 个插件作为这一个 bundle 的 rows 一起安装，不需要分别安装。

## 在 DSH 中安装

1. 打开 **插件 → 添加插件**。
2. 粘贴本仓库地址：

   ```text
   https://github.com/maque2333/dsh-supermaxwhale-router
   ```

3. 安装后启用；如提示需要重启 DSH，重启即可。
4. 插件页会出现一个 `dsh-supermaxwhale-router` bundle，展开后能看到 5 个 row。

## 运行前提

- DSH `>=0.2.1 <0.3.0`（在 DSH 0.2.2-rc.5、macOS 实测）。
- 需要 profile 里已有可用的 `dsh-superagent`（或对应 fork）；这个 bundle 只提供 Router UI，不包含 `dsh-superagent` 本身。
- `dsh-ui-superagent-window` 需要本机 Electron 45.3.2 运行时；bundle 不带 273 MB 的 Electron 二进制。

## 许可

MIT。详见 [LICENSE](LICENSE)。
