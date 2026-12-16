# LM-harness-pool

个人私有维护副本，基于 [XDTrees/dsh-xdpool](https://github.com/XDTrees/dsh-xdpool) v2.6.5 定制。

## 版本与补丁

- 当前基线：上游 v2.6.5（`package.json` 版本 `2.6.5`）
- 各版本补丁说明与更迭记录统一维护在 [Releases](https://github.com/Burning-Light/LM-harness-pool/releases)
- 本仓库直接保存定制后的构建产物（`lib/`、`vendor/channel-pack/` 等），便于 DSH 以 GitHub 依赖方式安装

## 运行时说明

> 注意：`package.json` 的 `name` 必须保持 `dsh-xdpool`，DSH 按此包名加载插件；仓库前缀 LM 仅用于 GitHub 命名，不能作为运行时包名。