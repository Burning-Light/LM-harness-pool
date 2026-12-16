# LM-harness-pool

个人私有维护副本。

## 上游来源

- 上游项目：[XDTrees/dsh-xdpool](https://github.com/XDTrees/dsh-xdpool)
- **取自版本：v2.6.5**（package.json `2.6.5`）

## 本仓库的定制化改动

基于 `apply-patch-xdpool-265.mjs` 对 `lib/client.js` / `lib/index.js` 打的补丁：

1. **路由前缀调整**：把插件 HTTP 路由从 `/plugins/dsh-xdpool` 改为 `/dsh-xdpool`，规避 DSH 0.2.x 为客户端模块静态资源保留 `/plugins/` 前缀导致的冲突。
2. **积分明细拆分**：重写 `channelsOf()`，新增 `splitCreditPackages()`——把每个账号的积分拆成「临期(expiring) / 永久(permanent)」两部分，并计算最近到期时间 `nearestExpiryMs`（临期包按 `expiresAtMs`/`remain`，过期包忽略）。
3. **时间格式化**：新增 `formatExpiryShort()`（显示 `M月D日 N小时/天后`）与 `formatClock()`（`M月D日 HH:MM`）。
4. **双区账号合并**：`load()` 同时请求 `?region=cn` 与 `?region=global` 两个状态源，按 `id` 去重合并账号，确保国内/国际两个渠道的积分都被统计。
5. **快照时间戳**：`setSnapshot()` 增加 `updatedAt: Date.now()`，用于面板显示更新时间。
6. **面板打开即刷新**：新增 effect —— 面板 `open` 时立即调用 `load()`，不必等轮询。
7. **渲染增强**：积分面板渲染改用新的 `expiring/permanent/nearestExpiryMs/updatedAt` 字段，展示临期/永久积分、最近到期时间与刷新时刻，并补充相关 CSS。

其余文件保持上游 v2.6.5 原样。本仓库只记录个人定制，不作为独立发布。

> 注意：`package.json` 的 `name` 必须保持 `dsh-xdpool`，DSH 按此包名加载插件；仓库前缀 LM 仅用于 GitHub 命名，不能作为运行时包名。
