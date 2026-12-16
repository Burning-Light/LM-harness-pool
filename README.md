# LM-harness-pool

个人私有维护副本。

## 上游来源

- 上游项目：[XDTrees/dsh-xdpool](https://github.com/XDTrees/dsh-xdpool)
- **取自版本：v2.6.5**（package.json `2.6.5`）

## 本仓库的定制化改动

基于上游 v2.6.5 维护的补丁，主要改动：

1. **路由前缀调整**：把插件 HTTP 路由从 `/plugins/dsh-xdpool` 改为 `/dsh-xdpool`，规避 DSH 0.2.x 为客户端模块静态资源保留 `/plugins/` 前缀导致的冲突。
2. **积分明细拆分**：重写 `channelsOf()`，新增 `splitCreditPackages()`——把每个账号的积分拆成「临期(expiring) / 永久(permanent)」两部分，并计算最近到期时间 `nearestExpiryMs`（临期包按 `expiresAtMs`/`remain`，过期包忽略）。
3. **时间格式化**：新增 `formatExpiryShort()`（显示 `M月D日 N小时/天后`）与 `formatClock()`（`M月D日 HH:MM`）。
4. **双区账号合并**：`load()` 同时请求 `?region=cn` 与 `?region=global` 两个状态源，按 `id` 去重合并账号，确保国内/国际两个渠道的积分都被统计。
5. **快照时间戳**：`setSnapshot()` 增加 `updatedAt: Date.now()`，用于面板显示更新时间。
6. **面板打开即刷新**：新增 effect —— 面板 `open` 时立即调用 `load()`，不必等轮询。
7. **渲染增强**：积分面板渲染改用新的 `expiring/permanent/nearestExpiryMs/updatedAt` 字段，展示临期/永久积分、最近到期时间与刷新时刻，并补充相关 CSS。
8. **账号来源与登录**：保留 WorkBuddy 桌面端凭据读取，同时支持点击「添加账号」直接打开浏览器登录后获取凭证；修复图片请求预算校验（`maxImageBytes`）。
9. **其他厂家卡片补齐**：CodeArts、Qoder、TRAE、ZCode 等登录渠道卡片补齐「添加账号、重新检测账号、清除所有冷却、重新获取模型、账号使用方式、积分自动化」等完整操作，并与 WorkBuddy 卡片统一 `.dsm-xdpool-region` UI 结构。
10. **实时积分面板优化**：弹层通过 `react-dom.createPortal` 挂载到 `document.body`，按视口坐标定位并去掉位移动画，弹出时不再抖动/位移；支持按区域独立设置优先账号（`preferred.json` 的 `byRegion`），初始化无 pin 区域并显示「当前优先 / 设为优先」；实时积分标识与弹层随当前厂家模型切换，按当前厂家过滤今日已用。
11. **今日已用台账**：WorkBuddy 池消耗写入 `.dsh/.xdpool/pool-usage-ledger.json`，读取 `credits/spend` 时合并台账，修复今日已用一直显示为 0。
12. **渠道调度策略**：`vendor/channel-pack/pack.js` 增加按使用量排序候选账号（`orderCandidatesByUsage`）及 `getAvailableAccount` 的 ordered 策略补丁。

其余文件保持上游 v2.6.5 原样；`lib/client.js`、`lib/index.js`、`vendor/channel-pack/pack.js` 为上述补丁的构建产物。本仓库只记录个人定制，不作为独立发布。

> 注意：`package.json` 的 `name` 必须保持 `dsh-xdpool`，DSH 按此包名加载插件；仓库前缀 LM 仅用于 GitHub 命名，不能作为运行时包名。