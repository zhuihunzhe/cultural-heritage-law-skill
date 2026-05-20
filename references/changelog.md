# 变更日志

## v1.0.2 (2026-05-20)

### 新增功能 — 自动时效性检查

**新增内容：**

- **`intake_agent.md` 新增"知识库时效性检查"章节** — 每次调用时自动执行，检查 `SKILL.md` 的 `last_updated` 日期，按阈值分级响应（≤30天静默/31-90天提示/>90天警告+快速检查）
- **"快速更新检查"子流程** — WebSearch 并行检索 → 与现有知识库对比 → 输出结构化检查报告（🔴需立即更新/🟡建议关注/🟢未发现变化）→ 提供后续操作选项
- **手动触发** — 支持用户输入"立即检查"随时触发
- **边界情况处理** — 日期解析失败/WebSearch失败/24小时内重复检查去重
- **`legal_update_tracking_protocol.md` 新增第六节** — 自动时效性检查协议完整定义，含触发条件、时效性等级、检索关键词、对比检查清单、检查后操作规则
- **`SKILL.md` 更新** — 执行流程新增步骤0（时效性检查），Phase 0 描述更新，版本号升级

**修改文件：**
- `agents/intake_agent.md` — 新增"知识库时效性检查"章节（~100行）
- `references/legal_update_tracking_protocol.md` — 新增第六节"自动时效性检查"
- `SKILL.md` — 版本号/日期/执行流程/Phase 0/版本历史更新
- `changelog.md` — 本文件

---

## v1.0.1 (2026-05-20)

### P0紧急修复 — 真实性审查与合规性修正

**核心修复：**

- **修复《文物保护法》2024年修订版全部8章条款号范围** — 原版8章条款号系统性错误（如总则原标注为第1-12条，实际为第1-22条），已逐章修正为官方版本：
  - 第一章 总则：第1-22条
  - 第二章 不可移动文物：第23-40条
  - 第三章 考古发掘：第41-49条
  - 第四章 馆藏文物：第50-65条
  - 第五章 民间收藏文物：第66-76条
  - 第六章 文物出境进境：第77-86条
  - 第七章 法律责任：第87-97条
  - 第八章 附则：第98-101条
- **修正文物工作方针** — 从已废止的旧版"保护为主、抢救第一、合理利用、加强管理"更新为2024年修订版"保护第一、加强管理、挖掘价值、有效利用、让文物活起来"（第10条）
- **同步修正 utilization 文件中所有被引条款号** — 第4条→第10条、第12条→第19条、第34-35条→第35-37条、第58-60条→第62-65条、第62条→第67条

**P1更新 — 过期数据修正与缺失法规补录：**

- **世界遗产数量更新** — 59项→60项（西夏陵于2025年7月列入）；文化遗产40→41项；新增2026年景德镇申报信息
- **《博物馆馆藏文物定级通知》（2025-09-10）** — 全面启动国有博物馆馆藏文物定级与备案
- **《吉林省博物馆条例》（2026-01-01施行）** — 全国首部省级博物馆专项立法
- **《保定市博物馆条例》（2026-05-01施行）** — 市级博物馆专门立法
- **《博物馆藏品管理办法（征求意见稿）》（2026-05）** — 近40年首次重大调整
- **《地下文物埋藏区划定指南》（2026-02-06）** — 全国首个全国性技术规范
- **六部门联合学习宣传贯彻通知（2025-02-28）**
- **《关于加快推进文物行业职业技能培训与等级认定的实施意见》（2025-12-31）**
- **第一批"国保单位·古树名木"协同保护名录（2025-09-29）**
- **《关于开展第三批国家文物保护利用示范区创建工作的通知》（2025-12-26）**
- **地方性法规修订进展** — 海南/山西/江苏/山东4省已完成修订，25省列入立法计划
- **非遗法修订草案** — 更新结构（7章70条）、征求意见截止日期（2025-07-31）、当前状态（全国人大常委会审议中）
- **最高法/最高检案例更新** — 最高法5件典型案例（2025-11-07）；最高检公益诉讼典型案例（2025年6件+11件）；大运河公益诉讼1587件

**同步更新文件：**
- `material_cultural_heritage_laws.md` — 完整重写
- `cultural_heritage_utilization_laws.md` — 条款号修正
- `intangible_cultural_heritage_laws.md` — 修订草案状态更新
- `unesco_conventions_china.md` — 世界遗产数量更新
- `natural_heritage_laws.md` — 日期更新
- `legal_hierarchy_system.md` — 时效性表更新
- `heritage_domain_glossary.md` — 数据更新
- `authenticity_verification_protocol.md` — 验证日期更新
- `legal_citation_standards.md` — 验证日期更新
- `legal_update_tracking_protocol.md` — 验证日期更新
- `SKILL.md` — 版本号/日期/版本历史更新
- `changelog.md` — 本文件

### 已知待办事项（持续跟踪）
- 《非物质文化遗产法》修订草案的正式通过和发布（全国人大常委会审议中）
- 《文物保护法实施条例》的配套修订进展（国家层面推进中）
- 《博物馆藏品管理办法》正式版本的发布（征求意见截止2026-05-30）
- 2026年7月第48届世界遗产大会景德镇申报结果
- 31省最新地方性文物保护法规的详细内容（当前已有概况+4省完成修订）

---

## v1.0.0 (2026-05-19)

### 初始版本发布

**新增文件（33个）**：

**根目录：**
- `SKILL.md` — 主定义文件，7智能体/7模式/5阶段架构

**智能体定义（agents/）：**
- `intake_agent.md` — 接案智能体
- `legal_search_agent.md` — 法律检索智能体
- `legal_interpreter_agent.md` — 法律释义智能体
- `compliance_agent.md` — 合规审查智能体
- `comparison_agent.md` — 法律比较智能体
- `case_analyst_agent.md` — 案例分析智能体
- `report_agent.md` — 报告生成智能体

**参考文件（references/）：**
- `legal_hierarchy_system.md` — 中国法律位阶体系
- `material_cultural_heritage_laws.md` — 物质文化遗产法律法规（基于2024年修订版《文物保护法》）
- `intangible_cultural_heritage_laws.md` — 非物质文化遗产法律法规
- `natural_heritage_laws.md` — 自然遗产与风景名胜区法律
- `cultural_heritage_utilization_laws.md` — 文化遗产利用与开发法律
- `unesco_conventions_china.md` — 中国批准的UNESCO公约
- `authenticity_verification_protocol.md` — 真实性验证协议
- `legal_citation_standards.md` — 法律引用标准
- `heritage_domain_glossary.md` — 文化遗产术语表
- `mode_selection_guide.md` — 模式选择指南
- `workflow_phase_details.md` — 工作流阶段详解
- `failure_paths.md` — 失效路径与处理
- `plan_mode_protocol.md` — 引导模式协议
- `compliance_check_decision_trees.md` — 合规检查决策树
- `legal_update_tracking_protocol.md` — 法规更新追踪协议
- `changelog.md` — 本文件

**模板（templates/）：**
- `legal_query_report_template.md` — 法律查询报告模板
- `legal_overview_report_template.md` — 法律体系综述报告模板
- `compliance_check_report_template.md` — 合规审查报告模板
- `legal_comparison_report_template.md` — 法律比较报告模板
- `case_analysis_report_template.md` — 案例分析报告模板
- `legal_update_report_template.md` — 法规更新简报模板
- `guided_legal_research_template.md` — 引导式研究记录模板

**示例（examples/）：**
- `legal_query_example.md` — 法律查询完整示例
- `compliance_check_example.md` — 合规审查完整示例

### 知识库基准日期
- 基准日期：2026-05-19
- 核心法律基准：《文物保护法》（2024年修订版，2025年3月1日施行）
- 《非物质文化遗产法》2011年版（修订草案征求意见中）
- 收录了2025年至2026年5月期间国家文物局等部门发布的最新规范性文件

### 已知待办事项
- 《非物质文化遗产法》修订草案的正式通过和发布（跟踪中）
- 《文物保护法实施条例》的配套修订进展（跟踪中）
- 31省最新地方性文物保护法规的详细内容（当前仅有概况）
- 典型案例库的扩展

---

## 验证块

- **来源层级**：T2（内部文档）
- **最后验证日期**：2026-05-20
