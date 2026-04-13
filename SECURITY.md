# 安全政策 / Security Policy

## 报告安全漏洞 / Reporting Security Vulnerabilities

如果你发现本项目的安全漏洞，请**不要**通过公开 Issue 提交。
If you discover a security vulnerability, please **do NOT** report it via a public issue.

请通过以下方式私密报告 / Please report privately via:

1. 在 GitHub 仓库的 **Security** 标签页中点击 **Report a vulnerability**。
   Click **Report a vulnerability** under the **Security** tab of this repository.
2. 或发送邮件至项目维护者（见 GitHub 个人资料）。
   Or email the project maintainer (see GitHub profile).

我们会在 72 小时内确认收到报告，并在 7 个工作日内提供初步评估。
We will acknowledge receipt within 72 hours and provide an initial assessment within 7 business days.

## 范围 / Scope

本项目是一个静态扫描 skill，本身不处理或存储敏感数据。安全关注重点：
This project is a static scanning skill that does not process or store sensitive data. Security focus areas:

- 扫描规则的正则模式是否存在 ReDoS 风险。
  Whether regex patterns in scan rules are susceptible to ReDoS attacks.
- 误报过滤规则是否可能导致真实泄露被忽略。
  Whether false-positive filters could cause real leaks to be missed.
- 修复建议中的命令是否存在注入风险。
  Whether suggested fix commands could introduce injection risks.

## 支持版本 / Supported Versions

我们仅对最新发布版本提供安全更新。
We only provide security updates for the latest released version.
