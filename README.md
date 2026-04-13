# opensource-preflight

开源发布前的综合飞行检查。一次扫描覆盖 6 个维度：密钥泄露、个人信息、内部引用、许可证合规、开源规范文件、Git 历史。

## 安装

```bash
npx skills add <owner>/opensource-preflight@opensource-preflight -g -y
```

## 使用

在 Claude Code 中调用：

```
/opensource-preflight
/opensource-preflight --mode quick
/opensource-preflight --mode strict
```

## 扫描层

| 层 | 内容 | quick | standard | strict |
|----|------|-------|----------|--------|
| 1 | 密钥与凭证 | ✓ | ✓ | ✓ |
| 2 | 个人信息（PII） | ✓ | ✓ | ✓ |
| 3 | 内部引用 | ✓ | ✓ | ✓ |
| 4 | 许可证合规 | ✗ | ✓ | ✓ |
| 5 | 开源规范文件 | ✗ | ✓ | ✓ |
| 6 | Git 历史 | ✗ | 最近50次 | 全部 |

## 配置

在项目根目录创建 `.opensource-preflight.yml`，参见 `.opensource-preflight.example.yml`。

## 许可证

MIT
