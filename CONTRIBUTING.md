# 贡献指南 / Contributing Guide

感谢你对 opensource-preflight 的关注！
Thank you for your interest in opensource-preflight!

## 报告问题 / Reporting Issues

- 在 [Issues](../../issues) 中搜索是否已有相关问题。
  Search [Issues](../../issues) to check if a similar issue already exists.
- 提交新 Issue 时请包含：问题描述、复现步骤、期望行为。
  When submitting a new issue, please include: description, steps to reproduce, and expected behavior.

## 提交 PR / Submitting Pull Requests

1. Fork 本仓库 / Fork this repository
2. 创建特性分支 / Create a feature branch: `git checkout -b feat/your-feature`
3. 提交更改并附上清晰的 commit message / Commit with a clear message
4. 推送到你的 Fork / Push to your fork: `git push origin feat/your-feature`
5. 创建 Pull Request / Create a Pull Request

## 开发说明 / Development Notes

本项目是一个 Claude Code skill，核心文件为 `skills/opensource-preflight/SKILL.md`。
This project is a Claude Code skill. The core file is `skills/opensource-preflight/SKILL.md`.

修改时请注意 / When making changes, please ensure:

- 保持 6 层扫描结构的一致性。
  Maintain consistency across the 6-layer scanning structure.
- 新增正则模式需附带误报过滤规则。
  New regex patterns must include false-positive filtering rules.
- 严重等级定义需与模式对比表一致。
  Severity level definitions must align with the mode comparison table.
- 文档保持中英双语。
  Documentation should remain bilingual (Chinese and English).

## 许可证 / License

提交贡献即表示你同意以 MIT 许可证授权你的贡献。
By submitting a contribution, you agree to license it under the MIT License.
