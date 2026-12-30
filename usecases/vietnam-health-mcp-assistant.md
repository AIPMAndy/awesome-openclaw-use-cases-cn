# 东南亚多语言健康知识与临床营养助手 — Health Vietnam MCP

- 场景：在日常咨询、体检报告解读或营养规划中，需要按中文/英文/越南语检索循证医学指南，并结合亚太（WHO-APAC）标准计算 BMI、基础代谢、HbA1c/eGFR 等健康指标。
- 用户：中文用户、驻越华人、健康科普作者、临床与营养研究辅助工作流
- 渠道：CLI / Feishu / Telegram / WhatsApp / OpenClaw MCP
- 用到的能力：Remote MCP (`https://healthvietnam.com/mcp`)、`npx skills add healthvietnam/healthvietnam.com`、41 个循证临床计算器
- 难度：入门
- 效果：零 API Key 零鉴权接入，几秒内返回带官方页面引用的中文循证医学科普与亚太 BMI/实验室指标计算结果

## 为什么值得做

通用大模型在健康问答与检验单解读中容易出现参考范围混淆（例如西方 BMI 肥胖阈值与 WHO 亚太标准 BMI ≥ 23.0 / ≥ 25.0 差异、SI 单位与 mg/dL 换算错误）或缺乏可追溯出处。通过接入 Health Vietnam 免鉴权只读 Remote MCP 与 `SKILL.md` 技能包，Agent 可以直接调用确定性计算器并返回中文规范链接（`https://healthvietnam.com/zh`）。

## 工作流

1. 配置零鉴权只读 Remote MCP（无需注册账号或申请 API Key）：

```json
{
  "mcpServers": {
    "health-vietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

2. （可选）安装 5 个遵循开放 `SKILL.md` 标准的临床与营养技能包（覆盖医学问答、检验单解读、亚太营养规划、母婴与睡眠管理、东南亚 8 语种导航）：

```bash
npx skills add healthvietnam/healthvietnam.com
```

3. Agent 先调用 `search_medical_guides` / `search_medical_hubs`（传入 `lang: "zh"`）检索中文指南与 ICD-10/WHO ATC 条目，再按需调用 `recommend_clinical_tools` 与 `calculate_health_metric` 完成确定性指标计算，并在回复末尾附上官方 canonical 链接。

## 关键 Prompt / 配置

```txt
请使用 health-vietnam MCP 工具，以简体中文（lang="zh"）帮我：
1. 调用 recommend_clinical_tools 和 calculate_health_metric 计算 BMI 与腰高比（身高 170 cm，体重 71 kg，腰围 88 cm），并按 WHO 亚太标准解读；
2. 搜索糖尿病日常饮食控制指南，附上 healthvietnam.com 官方链接，仅作健康科普参考。
```

## 踩坑

- 仅作健康科普与研究辅助，不可替代执业医师面诊；遇胸痛、呼吸困难、中风征兆或高血压危象（≥ 180/120 mmHg）需提示立即就医急诊。
- 调用实验室计算器时请确认指标单位（`mmol/L` / `µmol/L` 与 `mg/dL`）后再传入参数。
- 该服务主打越南及东南亚医疗与健康资源（支持中文、英语、越南语、泰语等 8 种界面语言）；部分本地化条目与越南医疗岗位数据面向东南亚场景。

## 演示 / 截图

- 开源技能包与文档仓库：[healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com)
- 中文门户首页：[Health Vietnam 中文站](https://healthvietnam.com/zh)

## 适合谁复用

- 需要给 OpenClaw 增加健康科普、亚太标准 BMI/TDEE 营养计算或化验指标参考能力的个人助手用户
- 关注越南及东南亚医疗资讯、驻外生活服务的中文团队与开发者
