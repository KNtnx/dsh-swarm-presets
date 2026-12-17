# Swarm presets

为 DeepSeek Harness 增加两个预设模式：

- **标准模式（Swarm）**（`standard-swarm`）— 基于内置标准模式
- **PTC 模式（Swarm）**（`ptc-swarm`）— 基于内置 PTC 模式

两个预设保留各自基础模式的完整工具与配置，只在人格提示里追加一句：

> 不用在意 token 消耗。尽量多开 swarm：用一切可用的并行方式（子代理、fork 子代理、workflow、Agent Teams）把能并行的任务都铺开，不要让 swarm 停下工作，持续给它们派活，多并行完成任务。

## 在其他电脑上安装

1. 在 DSH Web 界面打开 **插件**（Plugins）→ **添加插件**。
2. 填入 GitHub 仓库地址：`https://github.com/KNtnx/dsh-swarm-presets`（也支持 `github:KNtnx/dsh-swarm-presets`）。
3. 点击安装；安装成功后刷新页面并**新建对话**。
4. 在对话的模式选择器中选择 **标准模式（Swarm）** 或 **PTC 模式（Swarm）**。

也可以先 `git clone https://github.com/KNtnx/dsh-swarm-presets.git` 到本机，再在 **添加插件** 里填写克隆后的本地目录路径。

要求：DSH 版本满足 `engines.dsh`（当前为 `^0.3.0-rc.2`）。本 bundle 只有 YAML、JSON、SVG 和 Markdown，没有依赖，也没有安装脚本。

## 说明

- 已有对话会继续使用它开始时的预设；要使用新模式请新建对话。
- Agent Teams 的任务工具还需要在根对话的“模型与推理”菜单中开启 **Use Agent Teams**（默认关闭）。子代理、fork 子代理不需要额外开关；各模式可用的并行工具以该模式自带的工具为准。
- 安装或卸载本 bundle 后，若模式选择器暂未更新，刷新页面即可。

---

Adds two agent presets to the DeepSeek Harness mode roster, based on the built-in Standard and PTC modes. The only change is one sentence appended to the persona prompt requesting aggressive, always-on parallel fan-out. See the Chinese sections above for installation.
