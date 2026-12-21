# LM-harness-pool

自用维护副本，基于 [XDTrees/dsh-xdpool](https://github.com/XDTrees/dsh-xdpool) v2.6.5，并回移了上游 2.7.0–2.7.3 的豆包渠道模块。

- 显示名：`LM-harness-pool`；安装源：`github:Burning-Light/LM-harness-pool`。
- 相对上游 v2.6.5 的改动：豆包渠道（浏览器登录、会话/额度、模型选择器适配、自动化面板）+ `2.6.5-lm.3` 的 WorkBuddy 指纹补丁 + 原有包元数据与 locale 定制。
- 未升级到上游 3.x，不包含 2.6.6/2.6.7 之后的其他渠道与架构改动。
- 定制补丁与版本更迭见 [Releases](https://github.com/Burning-Light/LM-harness-pool/releases)。

> 注意：`package.json` 的 `name` 必须保持 `dsh-xdpool`，DSH 按此包名加载插件；仓库前缀 LM 仅用于 GitHub 命名，不能作为运行时包名。
