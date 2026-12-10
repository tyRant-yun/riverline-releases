# Riverline：德州扑克单挑 Solver 与离线练习工作台

**Riverline** 是一个 Windows x64 上运行的 **Heads-Up No-Limit Hold’em（HU NLHE）** 研究工具。用两份手牌范围和一棵下注树，解算一个翻后局面，再逐节点查看策略频率、范围、权益与 EV。也可以和基础电脑对手打虚拟筹码牌局，把结束手牌中的翻后行动送入研究。

[查看发布版本](https://github.com/tyRant-yun/riverline-releases/releases) · [首次上手：一棵小河牌树](docs/quick-start.md) · [原生 Solver](https://github.com/tyRant-yun/riverline-solver) · [反馈问题](https://github.com/tyRant-yun/riverline-releases/issues)

> **发布状态：文档已公开，Windows 下载尚未公开。** 首个 CPU 候选已在一台 Windows x64 电脑完成本机验收。正式可下载时以 Releases 中的说明、校验值和对应源码入口为准；目前不用找第三方下载。

![Riverline HU 研究工作台：配置公共牌、底池和 13×13 起手牌范围矩阵](assets/riverline-hu-research.png)

## 能做什么

| 功能 | 首版 CPU 候选 |
| --- | --- |
| 翻后求解 | 自定义公共牌、底池、有效筹码和 OOP / IP 范围；设置下注尺度、加注与计算预算。大树先预检本机内存。 |
| 策略研究 | 从根节点沿行动或下一张公牌查看策略；用组合矩阵和手牌明细读行动频率、权益及 EV。 |
| 保存和重开 | 保存研究配置和已完成结果，重开已保存的结果无需重新求解。 |
| 单挑练习 | 与基础电脑对手用虚拟筹码训练；结束手牌的翻后行动可以送入研究。 |

## 从哪里开始

- **第一次解算**：跟着[河牌入门示例](docs/quick-start.md)做。公共牌、双方范围和两档预算都写好了，不需要先找翻前范围，也不需要下载牌谱。
- **已有本机试用包**：运行 EXE 后浏览器会打开本地工作台。点击「研究」进入配置；右下角托盘图标可重新打开或退出。
- **遇到问题**：在 [Issues](https://github.com/tyRant-yun/riverline-releases/issues) 写版本、Windows 版本、复现步骤与看到的报错。请勿上传私有范围、完整日志或整份本地研究库。

## 首版边界

只面向 **HU 单挑、离线研究和虚拟筹码练习**。不是多人桌求解器，不提供第三方翻前策略库、训练 Bot 或默认 GPU 加速。求解精度取决于输入树、范围、迭代预算和结果中的收敛指标；示例范围只是教学输入，不是 GTO 推荐。

## English

Riverline is a local **Windows heads-up poker solver workbench** for **HU NLHE postflop analysis**. Configure ranges, board cards, stack depth and bet sizes; inspect a strategy matrix, equity and expected value; save and reopen a study. Start with the [synthetic river example](docs/quick-start.md#english-quick-start). This repository hosts release information and user guides. No public executable is currently posted.
