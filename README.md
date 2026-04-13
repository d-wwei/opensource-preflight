# opensource-preflight

开源发布前的综合飞行检查。一次扫描覆盖 6 个维度：密钥泄露、个人信息、内部引用、许可证合规、开源规范文件、Git 历史。

A comprehensive pre-open-source-release flight check. One scan covers 6 dimensions: secret leaks, PII, internal references, license compliance, standard files, and Git history.

## 安装 / Installation

```bash
npx skills add dragonking-T/opensource-preflight@opensource-preflight -g -y
```

## 使用 / Usage

在 Claude Code 中调用 / Invoke in Claude Code:

```
/opensource-preflight
/opensource-preflight --mode quick
/opensource-preflight --mode strict
```

## 扫描层 / Scan Layers

| 层 / Layer | 内容 / Content | quick | standard | strict |
|----|------|-------|----------|--------|
| 1 | 密钥与凭证 / Secrets & Credentials | ✓ | ✓ | ✓ |
| 2 | 个人信息 / PII | ✓ | ✓ | ✓ |
| 3 | 内部引用 / Internal References | ✓ | ✓ | ✓ |
| 4 | 许可证合规 / License Compliance | ✗ | ✓ | ✓ |
| 5 | 开源规范文件 / OSS Standard Files | ✗ | ✓ | ✓ |
| 6 | Git 历史 / Git History | ✗ | 最近50次 / Last 50 | 全部 / All |

## 扫描模式 / Scan Modes

- **quick** — 快速扫描，仅检测密钥、PII 和内部引用（第 1-3 层）。适合日常开发中的快速检查。
  Fast scan covering only secrets, PII, and internal references (layers 1-3). Suitable for quick checks during daily development.

- **standard**（默认 / default）— 标准扫描，覆盖全部 6 层，Git 历史扫描最近 50 次提交。
  Standard scan covering all 6 layers with Git history limited to the last 50 commits.

- **strict** — 严格扫描，覆盖全部 6 层，Git 历史扫描全部提交，规范文件要求更高。
  Strict scan covering all 6 layers with full Git history and stricter requirements for standard files.

## 工具集成 / Tool Integration

本工具采用混合扫描策略 / This tool uses a hybrid scanning strategy:

- **有外部工具时 / When external tools are available:** 优先使用 [gitleaks](https://github.com/gitleaks/gitleaks) 和 [trufflehog](https://github.com/trufflesecurity/trufflehog) 进行高精度扫描。
  Prioritizes gitleaks and trufflehog for high-accuracy scanning.

- **无外部工具时 / When no external tools are available:** 使用 Claude 原生 grep/glob 正则扫描 + AI 上下文分析，零依赖即可运行。
  Falls back to Claude's native grep/glob regex scanning + AI context analysis. Zero dependencies required.

## 配置 / Configuration

在项目根目录创建 `.opensource-preflight.yml` 进行自定义配置。
Create `.opensource-preflight.yml` in the project root for custom configuration.

参见 / See: [`.opensource-preflight.example.yml`](.opensource-preflight.example.yml)

```yaml
mode: standard          # quick / standard / strict
exclude:
  - node_modules
  - vendor
internal_domains:       # 你公司的内网域名 / Your company's internal domains
  - mycompany.internal
allowed_emails:         # 允许出现的邮箱 / Allowed emails
  - oss-team@mycompany.com
skip_layers:            # 跳过的扫描层 / Layers to skip
  # - history
scan_tests: false       # 是否扫描测试目录 / Whether to scan test directories
```

## 报告输出 / Report Output

扫描完成后将输出 / After scanning, the tool outputs:

1. **终端摘要 / Terminal Summary** — 按严重等级分类的问题列表和总体结论。
   A categorized issue list by severity and overall verdict.

2. **完整报告文件 / Full Report File** — 生成 `opensource-preflight-report.md`，包含每层的详细发现和修复建议。
   Generates `opensource-preflight-report.md` with detailed findings and fix suggestions per layer.

3. **自动修复建议 / Auto-fix Suggestions** — 对 CRITICAL/HIGH 问题提供修复方案，安全操作可自动执行。
   Provides fix plans for CRITICAL/HIGH issues. Safe operations can be auto-applied with user confirmation.

## 严重等级 / Severity Levels

| 等级 / Level | 含义 / Meaning | 结论影响 / Verdict Impact |
|------|------|----------|
| CRITICAL | 必须修复才能开源 / Must fix before open-sourcing | ✗ 未就绪 / Not ready |
| HIGH | 强烈建议修复 / Strongly recommended to fix | ⚠ 需审查 / Needs review |
| MEDIUM | 建议修复 / Recommended to fix | ✓ 就绪（附建议）/ Ready (with suggestions) |
| LOW | 可选优化 / Optional improvement | ✓ 就绪 / Ready |

## 免责声明 / Disclaimer

本工具仅作为辅助扫描工具，扫描结果不构成专业的法律或安全建议。详见 [DISCLAIMER.md](DISCLAIMER.md)。

This tool is provided as an assistive scanning tool only. Scan results do not constitute professional legal or security advice. See [DISCLAIMER.md](DISCLAIMER.md) for details.

## 贡献 / Contributing

欢迎贡献！请阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 了解如何参与。

Contributions welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## 许可证 / License

[MIT](LICENSE)
