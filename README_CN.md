# 文化遗产保护法规技能 (Cultural Heritage Law Skill)

[![Version](https://img.shields.io/badge/version-1.0.2-blue)](SKILL.md)
[![Status](https://img.shields.io/badge/status-active-green)](SKILL.md)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

> [English Version / 英文版](README.md)
中国文化遗产保护与利用法律法规综合智能系统 —— 一个面向文物法、非遗法、自然遗产法的 Claude Code 技能。

---

## 目录

- [功能概览](#功能概览)
- [快速开始](#快速开始)
- [7种操作模式](#7种操作模式)
- [架构设计](#架构设计)
- [文件结构](#文件结构)
- [知识库覆盖范围](#知识库覆盖范围)
- [质量标准](#质量标准)
- [版本历史](#版本历史)
- [与其他技能集成](#与其他技能集成)
- [免责声明](#免责声明)

---

## 功能概览

- **7种操作模式** — 法律查询、体系综述、合规审查、法律比较、案例分析、法规更新、引导研究
- **7个协作智能体** — 从需求澄清到结构化报告全流程自动化
- **5阶段编排工作流** — Intake → Search → Interpret → Analyze → Report
- **实时时效性检查** — 每次调用自动检查知识库是否过期，支持快速在线更新
- **真实性验证** — 6级来源可信度体系（T1~T6），铁律禁止编造法律条文
- **多遗产类型覆盖** — 物质文化遗产、非物质文化遗产、自然遗产
- **保护与利用并重** — 同时覆盖文物保护性规定与文物利用性规定
- **完整国际公约** — 涵盖中国已批准的4项 UNESCO 公约
- **输出规范简体中文** — 法律术语 + 通俗解释 + 完整引用

---

## 快速开始

### 安装

1. 将本技能文件夹放入对应 agent 的 skills 目录中。
2. 本技能依赖以下技能，请先安装：
   - [`deep-research`](https://github.com/Imbad0202/academic-research-skills)
   - [`academic-paper`](https://github.com/Imbad0202/academic-research-skills)

### 最小命令示例

```
私人收藏的文物可以买卖吗？
```

```
梳理中国非物质文化遗产保护的法律体系
```

```
在省级文物保护单位周边50米内建民宿需要什么审批手续？
```

```
对比2024年修订前后的《文物保护法》对文物利用规定的变化
```

### 执行流程

| 步骤 | 阶段 | 智能体 | 做什么 |
|------|------|--------|--------|
| 0 | 时效性检查 | `intake_agent` | 自动检查知识库是否过期 |
| 1 | 需求澄清 | `intake_agent` | 识别查询类型、遗产类型、地域范围 |
| 2 | 法律检索 | `legal_search_agent` | 知识库检索 + WebSearch 实时检索 |
| 3 | 法律释义 | `legal_interpreter_agent` | 法条解读、要件分解、适用性分析 |
| 4 | 专题分析 | 对应分析智能体 | 合规审查 / 法律比较 / 案例分析 |
| 5 | 报告输出 | `report_agent` | 结构化法律报告 + 引用校验 + 免责声明 |

---

## 7种操作模式

| 模式 | 触发示例 | 输出 |
|------|----------|------|
| `legal-query` | "私人收藏的文物能买卖吗？" | 法律查询报告 |
| `legal-overview` | "梳理非遗保护法律体系" | 法律体系综述报告 |
| `compliance-check` | "在文保单位旁边建楼需要什么审批？" | 合规审查报告 |
| `legal-compare` | "新旧《文物保护法》有什么不同？" | 法律比较报告 |
| `case-analysis` | "分析王某盗掘古墓葬案的判决" | 案例分析报告 |
| `legal-update` | "最近文物法有什么修改？" | 法规更新简报 |
| `guide` | "帮我研究文化遗产法律问题" | 研究计划 + 洞察集合 |

### 不知道选哪个？

选择 `guide` 模式 —— 系统会通过苏格拉底式提问帮你逐步明确研究方向。

---

## 架构设计

### 智能体团队

```
┌─────────────────────────────────────────────────────────┐
│                  7个协作智能体                            │
├──────────────┬────────────────┬─────────────────────────┤
│ intake_agent │ 接案智能体      │ 需求澄清、模式选择       │
│ legal_search │ 法律检索智能体   │ 知识库+WebSearch检索     │
│ interpreter  │ 法律释义智能体   │ 法条解读、要件分解       │
│ compliance   │ 合规审查智能体   │ 场景合规检查、风险评级   │
│ comparison   │ 法律比较智能体   │ 跨层级/跨时期法律比较    │
│ case_analyst │ 案例分析智能体   │ 案件梳理、裁判分析       │
│ report       │ 报告生成智能体   │ 结构化报告、质量检查     │
└──────────────┴────────────────┴─────────────────────────┘
```

### 工作流编排

```
Phase 0: INTAKE     → 时效性检查 + 需求分析记录
Phase 1: SEARCH     → 法律条文集合 + 时效性验证报告
Phase 2: INTERPRET  → 法律释义 + 要件分解 + 适用性分析
Phase 3: ANALYZE    → 专题分析（合规/比较/案例）
Phase 4: REPORT     → 最终法律报告
```

### 检查点铁律

1. Phase 1 检索结果必须经过时效性验证，标注 T1~T6 来源层级
2. 无法从 T1/T2 来源验证的法律引用必须标记 `[待核实]`
3. Phase 2 中必须判定法律位阶冲突
4. Phase 4 最终报告必须包含免责声明

---

## 文件结构

```
文化遗产保护法规skills/
├── SKILL.md                          # 主定义文件
├── README_CN.md                      # 本文件
├── README_EN.md                      # 英文版 README
├── requirements.txt                  # 环境要求
│
├── agents/                           # 7个智能体定义
│   ├── intake_agent.md
│   ├── legal_search_agent.md
│   ├── legal_interpreter_agent.md
│   ├── compliance_agent.md
│   ├── comparison_agent.md
│   ├── case_analyst_agent.md
│   └── report_agent.md
│
├── references/                       # 16个知识库参考文件
│   ├── legal_hierarchy_system.md
│   ├── material_cultural_heritage_laws.md
│   ├── intangible_cultural_heritage_laws.md
│   ├── natural_heritage_laws.md
│   ├── cultural_heritage_utilization_laws.md
│   ├── unesco_conventions_china.md
│   ├── authenticity_verification_protocol.md
│   ├── legal_citation_standards.md
│   ├── heritage_domain_glossary.md
│   ├── mode_selection_guide.md
│   ├── workflow_phase_details.md
│   ├── failure_paths.md
│   ├── plan_mode_protocol.md
│   ├── compliance_check_decision_trees.md
│   ├── legal_update_tracking_protocol.md
│   └── changelog.md
│
├── templates/                        # 7个报告模板
│   ├── legal_query_report_template.md
│   ├── legal_overview_report_template.md
│   ├── compliance_check_report_template.md
│   ├── legal_comparison_report_template.md
│   ├── case_analysis_report_template.md
│   ├── legal_update_report_template.md
│   └── guided_legal_research_template.md
│
└── examples/                         # 2个完整示例
    ├── legal_query_example.md
    └── compliance_check_example.md
```

---

## 知识库覆盖范围

### 法律（全国人大及其常委会制定）
- 《中华人民共和国文物保护法》（2024年修订，2025年3月1日施行）
- 《中华人民共和国非物质文化遗产法》（修订草案审议中）
- 《中华人民共和国城乡规划法》
- 《中华人民共和国刑法》（文物犯罪相关条款）
- 《中华人民共和国海关法》（文物进出境相关条款）

### 行政法规（国务院制定）
- 《文物保护法实施条例》
- 《古树名木保护条例》
- 《历史文化名城名镇名村保护条例》
- 《长城保护条例》
- 《博物馆条例》
- 《风景名胜区条例》

### 部门规章与国家文物局规范性文件
涵盖考古发掘、馆藏文物、文保单位、文物修缮、文物进出境、非遗保护等领域

### 地方性法规
31个省/自治区/直辖市的省级文物保护条例

### 国际公约
- UNESCO《保护世界文化和自然遗产公约》（1972年）
- UNESCO《保护非物质文化遗产公约》（2003年）
- UNESCO《关于禁止和防止非法进出口文化财产和非法转让其所有权的方法的公约》（1970年）
- UNESCO《关于武装冲突情况下保护文化财产的公约》（1954年）

---

## 质量标准

### 法律准确性
- 每条引用包含：法律全称 + 条款号 + 来源层级标注
- 零虚构引用 — 所有法律条文真实可验证
- 时效性清晰 — 标注通过/修订时间和现行有效状态
- 位阶明确 — 标注在法律体系中的层级

### 分析质量
- 要件分解：条件→行为→后果三元结构
- 适用性分析：针对用户具体场景
- 风险分级：重大风险 / 一般风险 / 低风险
- 逻辑清晰：从依据到结论的完整推理链

### 报告质量
- 结构规范、语言规范
- 完整法律文献列表
- 包含免责声明："仅供参考，不构成法律意见"

---

## 版本历史

| 版本 | 日期 | 更新内容 |
|------|------|----------|
| v1.0.2 | 2026-05-20 | 新增自动时效性检查功能，每次调用自动检查知识库新鲜度 |
| v1.0.1 | 2026-05-20 | 修正《文物保护法》2024修订版条款号，补录8+项重要法规 |
| v1.0.0 | 2026-05-19 | 初始版本，7智能体/7模式/5阶段架构 |

详见 [`references/changelog.md`](references/changelog.md)

---

## 与其他技能集成

```
cultural-heritage-law + deep-research     → 文化遗产法律深度研究
cultural-heritage-law + academic-paper    → 文化遗产法律学术论文
cultural-heritage-law + academic-pipeline → 完整研究→论文→评审流程
```

当从 `deep-research` 或 `academic-paper` 交接时，`intake_agent` 会自动检测并填充已知参数，跳过重复的需求收集步骤。

---

## 免责声明

本技能提供的信息仅供参考，**不构成正式法律意见**。文化遗产法律法规的解释和适用需要结合具体事实情境。对于涉及重大权益的法律决策，建议：

- 咨询具有文化遗产法专业经验的执业律师
- 通过 [国家法律法规数据库](https://flk.npc.gov.cn) 核实最新法律文本
- 向 [国家文物局](https://ncha.gov.cn) 或地方文物主管部门咨询具体政策

---

## 许可证

MIT License
