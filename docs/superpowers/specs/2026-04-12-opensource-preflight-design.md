# Opensource Preflight — 设计规格

## 概述

一个综合性的 Claude Code skill，用于开源发布前的全面扫描。一次调用即可检测密钥泄露、个人信息、内部引用、许可证问题、缺失的规范文件以及 git 历史泄露。

**名称**：`opensource-preflight`  
**触发方式**：`/opensource-preflight` 或在准备开源发布时手动调用  
**目标用户**：准备将代码公开发布的个人开发者和团队  
**发布方式**：发布到 skills.sh 生态  

## 参数

| 参数 | 可选值 | 默认值 | 说明 |
|------|--------|--------|------|
| `mode` | `quick` / `standard` / `strict` | `standard` | 扫描深度 |
| `path` | 目录路径 | `.`（当前工作目录） | 扫描目标 |
| `exclude` | glob 列表 | `[node_modules, vendor, *.min.js]` | 排除路径 |

## 执行流程

```
输入 → 确定模式 → 并行执行 6 层扫描 → 汇总去重 → 按严重等级排序 → 终端摘要 + 文件报告 → 针对每个问题给出修复建议
```

最后一步「修复建议」的内容包括：
- 具体的修复命令或代码改动示例
- 对于 CRITICAL/HIGH 问题，提供可直接执行的修复方案（如删除文件、替换为环境变量、添加 .gitignore 条目）
- 对于历史泄露，给出完整的清理命令（`git-filter-repo` / `BFG`）
- 询问用户是否要自动执行修复（仅限安全的、可逆的操作）

## 严重等级

| 等级 | 含义 | 对结论的影响 |
|------|------|--------------|
| CRITICAL | 必须修复才能开源 | 阻断：`✗ 未就绪` |
| HIGH | 强烈建议修复 | 警告：`⚠ 需审查` |
| MEDIUM | 建议修复 | 通过：`✓ 就绪（附建议）` |
| LOW | 可选优化 | 通过 |

---

## 第 1 层：密钥与凭证扫描

**目标**：检测代码中硬编码的密钥、令牌、密码和证书。

**工具优先级**：
1. 有 `gitleaks` → 优先使用（150+ 内置规则）
2. 有 `trufflehog` → 作为补充（700+ 检测器，可验证密钥是否有效）
3. 都没有 → Claude 原生扫描（grep 正则 + 上下文智能分析）

**原生扫描模式**：

| 类别 | 匹配模式 |
|------|----------|
| AWS | `AKIA[0-9A-Z]{16}`、`aws_secret_access_key` |
| GCP | `AIza[0-9A-Za-z-_]{35}`、service account JSON |
| Azure | `DefaultEndpointsProtocol=`、`AccountKey=` |
| GitHub | `ghp_`、`gho_`、`ghs_`、`github_pat_` |
| 通用 API Key | `sk-`、`sk_live_`、`pk_live_`（Stripe）、`xoxb-`（Slack） |
| 私钥文件 | `-----BEGIN (RSA\|EC\|DSA\|OPENSSH) PRIVATE KEY-----` |
| 数据库连接串 | `mysql://`、`postgres://`、`mongodb+srv://`（含密码） |
| 高熵字符串 | 赋值上下文中 40+ 字符的 Base64/Hex 串 |
| 通用密码 | `password\s*=\s*['"][^'"]+`、`passwd`、`secret` 赋值语句 |

**误报抑制**：
- 排除明显占位符：`xxx`、`your-key-here`、`<placeholder>`、`example`
- 排除测试 fixture 中的 mock 值（可配置）
- 排除已知公开密钥（如 Stripe 测试密钥 `sk_test_`）

**严重等级**：全部为 CRITICAL

---

## 第 2 层：个人信息（PII）扫描

**目标**：检测代码、配置、注释、测试数据中的个人可识别信息，防止真实用户数据泄露。

| 类别 | 检测模式 | 等级 |
|------|----------|------|
| 邮箱地址 | 真实邮箱模式（排除 `example.com`、`test.com`） | HIGH |
| 中国手机号 | `1[3-9]\d{9}` | HIGH |
| 国际电话 | `+\d{7,15}` | HIGH |
| 中国身份证号 | 18 位 `\d{17}[\dXx]` | CRITICAL |
| 美国 SSN | `\d{3}-\d{2}-\d{4}` | CRITICAL |
| 银行卡号 | 通过 Luhn 校验的 13-19 位数字 | CRITICAL |
| 物理地址 | 含省市区/街道/门牌号的中文地址模式 | MEDIUM |
| 真实姓名 | 代码注释中硬编码的姓名（非 git 配置） | MEDIUM |
| 公网 IP | 非保留段 IPv4（排除 `127.x`、`10.x`、`192.168.x`） | HIGH |

**上下文感知**：
- 出现在 `test/`/`mock/`/`fixture/` 路径中 → 降一级但仍标记
- 出现在注释中（`// TODO: contact xxx@company.com`）→ HIGH
- 出现在 `package.json` 的 `author` 字段 → 标记但不阻断（预期行为）
- 出现在日志语句（`console.log`、`logger.info`）→ 额外提示运行时泄露风险

**误报抑制**：
- 排除 RFC 5321 示例域名（`example.com`、`test.org`）
- 排除格式说明文本（如"格式为：xxx-xxxx-xxxx"）
- 排除明显假数据（`John Doe`、`13800138000`、`000-00-0000`）

---

## 第 3 层：内部引用扫描

**目标**：检测泄露公司内部基础设施信息的引用，防止攻击面暴露。

| 类别 | 检测模式 | 等级 |
|------|----------|------|
| 内网域名 | `*.internal`、`*.local`、`*.corp`、`*.intranet` | HIGH |
| 内网 URL | `http(s)://10.x`、`172.16-31.x`、`192.168.x` | HIGH |
| 内部服务地址 | `localhost:非标准端口`、`*.svc.cluster.local`（K8s） | MEDIUM |
| 内部 API 端点 | `/api/internal/`、`/admin/` + 内网域名 | HIGH |
| 内部工具链接 | `jira.company.com`、`confluence.*`、`gitlab.internal` | MEDIUM |
| 网络拓扑注释 | 注释中描述内部基础设施结构的内容 | MEDIUM |
| 内部邮件组 | `team-xxx@company.com`、`dev@internal.org` | MEDIUM |
| 硬编码主机名 | `prod-db-01`、`staging-redis` | HIGH |

**智能判断**：
- 区分"配置示例"和"真实地址"：检查是否在 `.example` 文件或 README 中
- `localhost:3000` 出现在开发文档中 → 仅标记为 LOW
- K8s service 名称在 Helm chart/manifests 中是预期行为 → 根据文件类型调整等级

**可配置项**：
- `internal_domains`：用户声明自己公司的内网域名后缀列表（如 `["mycompany.internal", "mc.local"]`）
- 有配置 → 精确匹配；无配置 → 通用模式扫描

---

## 第 4 层：许可证与法律合规

**目标**：确保项目有正确的开源许可证，依赖的 license 兼容，无版权冲突。

| 检查项 | 说明 | 等级 |
|--------|------|------|
| LICENSE 文件存在 | 根目录有 `LICENSE`/`LICENSE.md`/`COPYING` | CRITICAL（strict）/ MEDIUM（standard） |
| LICENSE 内容有效 | 能识别为标准开源许可证（MIT、Apache-2.0、GPL 等） | MEDIUM |
| 包声明一致性 | manifest 文件中的 license 字段与 LICENSE 文件一致 | MEDIUM |
| 依赖 license 兼容性 | 依赖树中的 license 是否与项目 license 兼容 | HIGH |
| 版权年份 | LICENSE 中版权年份过期超过 2 年 | LOW |
| 第三方代码标注 | 复制粘贴的代码是否保留了原始 license 头 | HIGH |
| NOTICE 文件 | Apache-2.0 项目是否有 NOTICE 文件（strict 模式） | MEDIUM |

**兼容性矩阵**：

```
MIT 项目：
  ✓ MIT, BSD-2, BSD-3, ISC, Apache-2.0, Unlicense, CC0
  ✗ GPL-2.0, GPL-3.0, AGPL（传染性，不兼容）
  ⚠ LGPL（动态链接可以，静态链接需注意）

Apache-2.0 项目：
  ✓ MIT, BSD, ISC, Apache-2.0, Unlicense
  ✗ GPL-2.0（单向不兼容）、AGPL
  ⚠ GPL-3.0（兼容但需关注）

GPL-3.0 项目：
  ✓ 几乎所有开源 license
  ✗ 专有许可、GPL-2.0-only
```

**依赖扫描策略**：
- Node：解析 `node_modules/*/package.json` 的 `license` 字段
- Python：解析 `requirements.txt` + `pip-licenses`（如有）
- Rust：解析 `Cargo.lock` + `cargo-license`（如有）
- 兜底：Claude 读取 lock 文件 + 已知 license 数据库推断

---

## 第 5 层：开源规范文件

**目标**：确保项目具备开源社区期望的标准文件和结构。

| 检查项 | 说明 | 等级 |
|--------|------|------|
| README.md | 存在且非空，包含项目描述、安装/使用说明 | MEDIUM |
| README 质量 | 有项目简介、安装步骤、使用示例、license 徽章 | LOW |
| .gitignore | 存在且覆盖语言/框架常见产物 | MEDIUM |
| CONTRIBUTING.md | 贡献指南（strict 模式必须） | LOW（standard）/ MEDIUM（strict） |
| CODE_OF_CONDUCT.md | 行为准则（strict 模式检查） | LOW |
| CHANGELOG.md | 变更日志（strict 模式检查） | LOW |
| SECURITY.md | 安全漏洞报告流程（strict 模式检查） | LOW（standard）/ MEDIUM（strict） |
| .github/ 模板 | Issue/PR 模板（strict 模式检查） | LOW |

**智能检查**：

README 内容分析：
- 是否仍包含脚手架模板的占位内容？
- 是否有内部引用（内网 wiki 链接）？
- 是否遗漏了 license 声明段？

.gitignore 覆盖度：
- 检测项目语言 → 推断应该忽略什么
- 检查是否遗漏：`.env*`、`*.log`、IDE 配置（`.idea/`、`.vscode/`）、系统文件（`.DS_Store`、`Thumbs.db`）
- 检查是否过度忽略（源码目录被加入了 gitignore）

包元数据：
- `package.json` / `pyproject.toml` / `Cargo.toml` 是否有：`description`、`repository`、`homepage`、`keywords`
- `private: true` 标记是否需要移除

---

## 第 6 层：Git 历史扫描

**目标**：检测 git 历史中曾提交但后来删除的敏感信息——通过 `git log` 仍可恢复。

**工具优先级**：
1. `trufflehog git file://. --only-verified`（如有）
2. `gitleaks detect --source . --log-opts="--all"`（如有）
3. Claude 原生：扫描最近 50 次 commit 的 diff，匹配第 1 层的正则

**原生扫描命令**：
```bash
git log --all --diff-filter=D -p -- '*.env*' '*.pem' '*.key'
git log --all -p -S "password" --since="1 year ago"
git log --all -p -S "AKIA"
```

| 检查项 | 说明 | 等级 |
|--------|------|------|
| 历史中的密钥 | 曾提交后删除的 API key / secret | CRITICAL |
| 删除的敏感文件 | `.env`、`*.pem`、`credentials.json` 曾存在于历史 | CRITICAL |
| 大文件历史 | 曾提交的大二进制文件（>10MB）仍占用 repo 体积 | LOW |
| 作者信息 | `git log` 中的 author email 是内部邮箱 | MEDIUM |

**修复建议**：
- 发现历史泄露 → 建议使用 `git-filter-repo` 或 `BFG Repo-Cleaner` 清理
- 全新开源（从内部 repo 迁移）→ 建议 squash 成干净的 initial commit
- author 邮箱为内部邮箱 → 建议用 `git filter-repo --mailmap` 重写

**模式限制**：
- `quick`：跳过此层（历史扫描耗时较长）
- `standard`：扫描最近 50 次 commit
- `strict`：扫描全部历史（`--all`）

---

## 输出

### 终端摘要

```
═══════════════════════════════════════════════
  Opensource Preflight 扫描报告 — 模式: standard
═══════════════════════════════════════════════

  CRITICAL  3 个问题（必须修复才能开源）
  HIGH      7 个问题
  MEDIUM    4 个问题
  LOW       2 个问题

─── CRITICAL ───────────────────────────────────
  [密钥]    src/config/db.ts:14 — 硬编码 PostgreSQL 密码
  [密钥]    .env.production — 此文件不应存在于仓库中
  [历史]    commit a3f2c1d — AWS 密钥曾暴露后删除

─── HIGH ───────────────────────────────────────
  [PII]     tests/fixtures/users.json:3 — 真实手机号
  [内部引用] src/api/client.ts:42 — 内网 URL api.corp.internal
  ...

═══════════════════════════════════════════════
  结论: ✗ 未就绪 — 不可开源发布
  完整报告: ./opensource-preflight-report.md
═══════════════════════════════════════════════
```

### 结论判定逻辑

- 存在任何 CRITICAL → `✗ 未就绪`
- 无 CRITICAL 但有 HIGH → `⚠ 需审查`
- 仅 MEDIUM/LOW → `✓ 就绪（附建议）`

### 完整报告文件（`opensource-preflight-report.md`）

```markdown
# Opensource Preflight 扫描报告
- 日期 / 模式 / 路径 / 结论

## 摘要表格

## 第 1 层：密钥与凭证
### 发现（每条含：文件:行号、内容摘要、修复建议）

## 第 2-6 层 ...（同上结构）

## 推荐操作（按优先级排序的修复步骤）
```

---

## 配置文件（`.opensource-preflight.yml`）

可选的项目级配置：

```yaml
mode: standard
exclude:
  - node_modules
  - vendor
  - "*.min.js"
internal_domains:
  - mycompany.internal
  - mc.local
allowed_emails:
  - oss-team@mycompany.com
skip_layers:
  - history
scan_tests: false
```

---

## 模式对比

| 扫描层 | quick | standard | strict |
|--------|-------|----------|--------|
| 1. 密钥与凭证 | ✓ | ✓ | ✓ |
| 2. 个人信息 | ✓ | ✓ | ✓ |
| 3. 内部引用 | ✓ | ✓ | ✓ |
| 4. 许可证合规 | ✗ | ✓ | ✓ + 兼容性矩阵 |
| 5. 开源规范 | ✗ | ✓ | ✓ + 全部可选文件 |
| 6. Git 历史 | ✗ | 最近 50 次 commit | 全部历史 |
