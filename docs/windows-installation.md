# Riverline Windows x64 安装、保存与排错

[返回发布首页](../README.md) · [跑通第一份研究](quick-start.md)

## 获取文件

公开安装包尚未发布。如果你是本机候选测试者，可以使用维护者交给你的 EXE。公开后，唯一推荐入口是 [GitHub Releases](https://github.com/tyRant-yun/riverline-releases/releases)，文件旁会有 SHA-256。版本说明会注明已验收的 Windows 系统；目前本机验收是在 Windows 11 x64，不代表已验证所有 Windows 版本。

在 PowerShell 中，可以用下面这条命令检查 EXE；将示例文件名换成实际名称，把输出与同版本的校验文件对照：

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Riverline-0.1.0-rc.3-win-x64.exe'
```

哈希不同就不要运行。哈希相同也不代表文件有 Windows 签名；未签名的候选可能被提示为未知发布者。不要为运行来源不明的包而关闭系统保护。

## 第一次打开和日常使用

双击 EXE 后，它会为当前账户解包并启动本地工作台，随后用默认浏览器打开。地址为 `127.0.0.1`，端口可能每次不同；不用注册账户，也不用另装 Python、Node 或 CUDA。关闭浏览器标签不等于退出，使用 Windows 托盘里的 Riverline 图标选择「退出 Riverline」。

| 看到的情况 | 怎么处理 |
| --- | --- |
| 提示 Riverline 已运行 | 用托盘图标重新打开工作台，不要依赖上次收藏的随机端口。 |
| 预检提示内存不足 | 先关闭占内存的程序，再减少下注或加注分支；程序不会悄悄删掉你设置的行动。 |
| 预算用尽但求解结果仍能打开 | 看结果标注的收敛状态。需要更精确时再提高时间或迭代上限；没达标不等于策略是精确均衡。 |
| 练习进行中，研究被限制 | 先完成当前整手牌，再回到研究，或从已结束牌局选取翻后节点。 |
| 关闭页面后不知道去哪找结果 | 在托盘重开，进入「打开研究」。这只会显示已保存到当前账户的数据。 |
| 启动后一直没有浏览器页面 | 查看系统托盘；若程序已退出，记录版本和报错，按下方反馈。 |

## 数据、备份和隐私

试用包把研究和牌局保存在当前 Windows 用户的 `%LOCALAPPDATA%\Riverline\data` 中，而不是 EXE 同目录。换电脑、清理账户或卸载前，先正常退出，再备份该数据目录。旧开发工作区和候选包的数据不会自动合并。反馈时不要附整份数据目录、私有范围或完整日志。

[报告问题](https://github.com/tyRant-yun/riverline-releases/issues/new/choose)时请注明 Riverline 版本、Windows 版本、步骤、实际结果和预期结果；如果能用[合成河牌示例](quick-start.md)复现，优先使用它。
