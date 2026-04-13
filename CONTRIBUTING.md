# 贡献指南

感谢你对 opensource-preflight 的关注！

## 报告问题

- 在 [Issues](../../issues) 中搜索是否已有相关问题
- 提交新 Issue 时请包含：问题描述、复现步骤、期望行为

## 提交 PR

1. Fork 本仓库
2. 创建特性分支：`git checkout -b feat/your-feature`
3. 提交更改并附上清晰的 commit message
4. 推送到你的 Fork：`git push origin feat/your-feature`
5. 创建 Pull Request

## 开发说明

本项目是一个 Claude Code skill，核心文件为 `skills/opensource-preflight/SKILL.md`。修改时请注意：

- 保持 6 层扫描结构的一致性
- 新增正则模式需附带误报过滤规则
- 严重等级定义需与模式对比表一致

## 许可证

提交贡献即表示你同意以 MIT 许可证授权你的贡献。
