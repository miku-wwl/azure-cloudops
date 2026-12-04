# Azure CloudOps 工程教材

Azure CloudOps 的 23 讲以云运维故障为线索，结合机制图、配置和诊断演算。先阅读对应章节与正式 PDF，再用隔离环境中的代表性配置检查假设。

## 学习入口

- [PDF 合集](<textbook/dist/Azure-CloudOps-PDF.zip>)与[各讲 PDF](textbook/dist/pdf/)。
- [可编辑章节与图稿说明](textbook/README.md)。
- [归档 Release、恢复命令及历史离线验证](docs/HISTORICAL_ARCHIVE.md)。

章节与 SVG 原理图保留在 `textbook/chapters/`。现场材料及工具可由固定归档恢复。

## 课程目录

[23 讲课程目录](textbook/CURRICULUM.md) · [架构决策与企业参考](textbook/architecture/README.md)

## 当前离线验证

[Terraform 示例](<textbook/chapters/AZ07-01/labs/terraform-core/>)保留基于内置 `terraform_data` 的 plan 契约测试。CI 还核对正式 PDF、合集、课程引用与远端归档标签，并扫描凭据。

## 状态与许可

v1.0.1 编辑版共 199 页。完整 Stage 3 仍未完成，七条 KQL 尚无真实 Workspace 运行证据，Web App 完整发布与回滚尚未验收。账单状态为 `BILLING_PENDING`。

教材与示例采用 [Apache 2.0](LICENSE)。
