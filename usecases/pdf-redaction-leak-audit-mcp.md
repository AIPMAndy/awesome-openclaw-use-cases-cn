# 外发前零上传离线检测 PDF 涂黑漏字与隐藏元数据 — Sophon MCP

## 场景
在合同外发、法务脱敏、HR 报表共享，或把敏感 PDF 灌入本地 RAG 知识库前，很多人习惯直接在 PDF 阅读器里画一个黑框盖住敏感词——但底层文本层、Author/Producer 元数据和增量保存（`%%EOF`）往往仍完整保留，一复制或进向量库就会直接泄密。

## 用户对象
需要处理脱敏 PDF 的职场办公人群、法务/合规人员、安全工程师，以及搭建本地 RAG / OpenClaw 知识库的开发者。

## 使用渠道
OpenClaw 命令行 / 桌面工作流 / GitHub Actions PR 门禁 / `pre-commit` 本地拦截

## 用到的 OpenClaw 能力
- 本地 stdio MCP：`npx -y @sophon-llc/sophon-mcp`（零外部依赖、MIT 开源，已在 [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=sophon-mcp) 发布）
- 随仓 Agent Skill：`npx -y skills add Sophon-LLC/sophon-mcp`（`skills/pdf-redaction-audit/SKILL.md`）
- 独立 CLI 与 CI 门禁：`sophon-pdf-audit`（支持 `--fail-on high|medium` 与 `--json`，配套 `action.yml` 和 `.pre-commit-hooks.yaml`）
- 互补开源修复工具：`qpdf` / `mat2` / `Dangerzone`（用于发现问题后真正剥离元数据与修订历史）

## 工作流步骤
1. 注册本地只读 MCP：`openclaw mcp add sophon-mcp --command npx --args "-y,@sophon-llc/sophon-mcp"`（无需账号或 API Key，文件不离开本机）。
2. 在外发或 RAG 入库前，让 OpenClaw 调用 `audit_pdf_bytes_locally` 检查目标 PDF（也可直接跑命令行 `npx --yes --package=@sophon-llc/sophon-mcp sophon-pdf-audit --fail-on medium ./docs/`）。
3. 若返回 `high`（黑框覆盖下仍检测到文本操作符或金丝雀词残留）或 `medium`（残留 `/Info`、XMP 元数据、未扁平化 `/AcroForm` 或多段 `%%EOF` 增量修订），立即阻断外发/入库。
4. 用真正支持删层脱敏的工具或 `mat2` + `qpdf --linearize` 重新生成干净副本，再复跑一次 `sophon-pdf-audit` + `pdftotext` 确认清零。

## Prompt / 配置
```text
请使用本地 sophon-mcp 的 audit_pdf_bytes_locally 工具对 ./draft-redacted.pdf 做离线脱敏审计（禁止上传到外部服务）：
1. 检查是否存在黑框遮盖但底层文本未删除的高危风险；
2. 列出残留的 Author/Creator/Producer/XMP 元数据及多段 %%EOF 增量更新；
3. 如果存在加密流或未解码流，明确标出需要人工复核；
4. 输出「允许外发 / 禁止外发」结论及下一步修复命令（mat2 / qpdf）。
```

也可以在仓库 `.github/workflows/pdf-gate.yml` 中直接复用为 PR 门禁：
```yaml
- uses: Sophon-LLC/sophon-mcp@main
  with:
    paths: 'docs/'
    fail-on: 'high'
```

## 结果 / 效果
- 实测针对 [office-pdf-local-fidelity-benchmark](https://github.com/Sophon-LLC/office-pdf-local-fidelity-benchmark) 的 25 组合成样本（含 `SYNTH-CANARY-OVERLAY-9942` 金丝雀样本），能在毫秒级离线检出伪涂黑漏字、`/FlateDecode` 压缩流中的隐藏文本以及增量保存历史，并返回非零退出码阻断流水线。

## 踩坑
- **只读检测不做 OCR**：本工具是纯静态只读审计器，不会改写 PDF，也不对纯扫描图片 PDF 做 OCR；扫描件仍需视觉复核。
- **加密或多级过滤流**：若 PDF 启用了 `/Encrypt` 或多级压缩过滤器，工具会显式报 `MEDIUM/INFO` 告警而不是静默放行，需先 `qpdf --decrypt` 后再复检。

## 参考链接
- GitHub 仓库与集成示例（含 RAG 预检与 `qpdf`/`mat2` 闭环指南）：https://github.com/Sophon-LLC/sophon-mcp
- 浏览器零上传离线检测器（MIT）：https://sophon-llc.github.io/office-pdf-local-fidelity-benchmark/
