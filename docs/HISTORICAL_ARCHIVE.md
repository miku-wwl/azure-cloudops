# 历史工程归档

精简前的 466 个跟踪文件已在 GitHub 按原始 Blob 逐一恢复并校验。

- [带注释标签 `archive/pre-learning-slim-2026-12-05`](https://github.com/miku-wwl/azure-cloudops/tree/archive/pre-learning-slim-2026-12-05)
- [固定源码 `800998362d1957ed2fb5378295cd43d2c3fe18e5`](https://github.com/miku-wwl/azure-cloudops/tree/800998362d1957ed2fb5378295cd43d2c3fe18e5)
- [归档 Release 与逐文件 SHA-256 清单](https://github.com/miku-wwl/azure-cloudops/releases/tag/archive/pre-learning-slim-2026-12-05)

## 现行教材与学习入口

- [23 讲 PDF](../textbook/dist/pdf/)与[PDF 合集](<../textbook/dist/Azure-CloudOps-PDF.zip>)。

## 历史材料

- [归档完整教材源稿 ZIP](https://github.com/miku-wwl/azure-cloudops/blob/800998362d1957ed2fb5378295cd43d2c3fe18e5/textbook/dist/Azure-CloudOps-Sources.zip)来自 `800998362d1957ed2fb5378295cd43d2c3fe18e5`。它包含已归档的实验内容。
- [历史章节实验与原始材料](https://github.com/miku-wwl/azure-cloudops/tree/800998362d1957ed2fb5378295cd43d2c3fe18e5/textbook/chapters)及[完整出版与验收工具](https://github.com/miku-wwl/azure-cloudops/tree/800998362d1957ed2fb5378295cd43d2c3fe18e5/textbook/tools)。
- [Stage 3 现场状态](https://github.com/miku-wwl/azure-cloudops/blob/800998362d1957ed2fb5378295cd43d2c3fe18e5/textbook/maintainer/LIVE_LAB_CATALOGUE.md)， [事故记录](https://github.com/miku-wwl/azure-cloudops/tree/800998362d1957ed2fb5378295cd43d2c3fe18e5/textbook/incidents)与[架构实验环境](https://github.com/miku-wwl/azure-cloudops/tree/800998362d1957ed2fb5378295cd43d2c3fe18e5/textbook/terraform)。

在现有仓库中建立单独的历史检出后，可以按原版文档读取源码及实验材料。需要核对原始 Git 字节时，可用文件清单中的 Blob ID 执行 `git cat-file blob <id>`。

```sh
git fetch origin tag archive/pre-learning-slim-2026-12-05
git worktree add --detach ../azure-cloudops-history 800998362d1957ed2fb5378295cd43d2c3fe18e5
```

## 历史离线检查

历史检出提供 `python textbook/tools/verify_repository.py`、`python textbook/tools/test_python.py`、`python textbook/tools/package.py --verify`、`python textbook/tools/verify_terraform.py` 和 Pester。原始依赖清单中的 cryptography 50.0.2 随工具保留。
v1.0.1 编辑版共 199 页。完整 Stage 3 仍未完成，七条 KQL 尚无真实 Workspace 运行证据，Web App 完整发布与回滚尚未验收。账单状态为 `BILLING_PENDING`。

本轮状态为 `HISTORICAL_EVIDENCE_PRESERVED` 和 `HISTORICAL_EXPERIMENTS_NOT_RERUN`。已归档的历史安全发现以原报告为准。
