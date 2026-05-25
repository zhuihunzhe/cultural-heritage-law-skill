# Cultural Heritage Protection Law Skill

[![Version](https://img.shields.io/badge/version-1.0.2-blue)](SKILL.md)
[![Status](https://img.shields.io/badge/status-active-green)](SKILL.md)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

> [中文版 / Chinese Version](README_CN.md)

A comprehensive AI system for China's cultural heritage protection and utilization laws — a Claude Code skill covering relics law, intangible cultural heritage law, and natural heritage law.

> Primary language: Simplified Chinese (简体中文). This README is provided for international users.

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [7 Operating Modes](#7-operating-modes)
- [Architecture](#architecture)
- [File Structure](#file-structure)
- [Knowledge Base Coverage](#knowledge-base-coverage)
- [Quality Standards](#quality-standards)
- [Version History](#version-history)
- [Integration with Other Skills](#integration-with-other-skills)
- [Disclaimer](#disclaimer)

---

## Overview

- **7 operating modes** — legal query, legal overview, compliance check, legal comparison, case analysis, legal update, guided research
- **7 collaborative agents** — end-to-end automation from intake to structured report
- **5-phase orchestrated workflow** — Intake → Search → Interpret → Analyze → Report
- **Auto freshness check** — automatically checks knowledge base staleness on every invocation
- **Authenticity verification** — 6-tier source credibility system (T1–T6); zero-tolerance for fabricated legal citations
- **Multi-heritage coverage** — tangible cultural heritage, intangible cultural heritage, natural heritage
- **Protection & utilization** — covers both restrictive (protection) and permissive (utilization) provisions
- **UNESCO conventions** — all 4 UNESCO conventions ratified by China
- **Output in Simplified Chinese** — legal terminology with plain-language explanations and full citations

---

## Quick Start

### Installation

1. Place this skill folder (`cultural-heritage-law-skill`) into your agent's skills directory.
2. This skill depends on the following skills — install them first:
   - [`deep-research`](https://github.com/Imbad0202/academic-research-skills)
   - [`academic-paper`](https://github.com/Imbad0202/academic-research-skills)

### Example Queries

```
Can privately collected cultural relics be bought and sold?
```

```
Outline the legal framework for intangible cultural heritage protection in China
```

```
What approvals are needed to build a hotel within 50 meters of a provincial-level protected cultural site?
```

```
Compare the changes to cultural relic utilization provisions before and after the 2024 revision of the Cultural Relics Protection Law
```

### Execution Flow

| Step | Phase | Agent | Purpose |
|------|-------|-------|---------|
| 0 | Freshness Check | `intake_agent` | Auto-check knowledge base staleness |
| 1 | Intake | `intake_agent` | Clarify query type, heritage type, jurisdiction |
| 2 | Search | `legal_search_agent` | KB retrieval + real-time WebSearch |
| 3 | Interpret | `legal_interpreter_agent` | Statutory interpretation, element analysis |
| 4 | Analyze | Domain-specific agent | Compliance / comparison / case analysis |
| 5 | Report | `report_agent` | Structured legal report + citation audit |

---

## 7 Operating Modes

| Mode | Trigger Example | Output |
|------|----------------|--------|
| `legal-query` | "Can I sell a privately collected relic?" | Legal query report |
| `legal-overview` | "Overview of ICH protection laws" | Legal framework overview |
| `compliance-check` | "What permits for building near a protected site?" | Compliance audit report |
| `legal-compare` | "Old vs. new Cultural Relics Protection Law" | Legal comparison report |
| `case-analysis` | "Analyze the Wang tomb robbery case" | Case analysis report |
| `legal-update` | "What's new in relics law?" | Legal update briefing |
| `guide` | "Help me research a cultural heritage legal issue" | Research plan + insights |

**Not sure where to start?** Choose `guide` mode — the system will help you refine your research question through Socratic dialogue.

---

## Architecture

### Agent Team

```
┌─────────────────────────────────────────────────────────┐
│                 7 Collaborative Agents                   │
├──────────────┬────────────────┬─────────────────────────┤
│ intake_agent │ Intake         │ Query clarification     │
│ legal_search │ Legal Search   │ KB + WebSearch          │
│ interpreter  │ Interpreter    │ Statutory analysis      │
│ compliance   │ Compliance     │ Scenario audit & risk   │
│ comparison   │ Comparison     │ Cross-level/temporal    │
│ case_analyst │ Case Analyst   │ Case law analysis       │
│ report       │ Report Writer  │ Structured report       │
└──────────────┴────────────────┴─────────────────────────┘
```

### Workflow

```
Phase 0: INTAKE     → Freshness check + needs analysis
Phase 1: SEARCH     → Legal provisions + currency verification
Phase 2: INTERPRET  → Statutory interpretation + applicability
Phase 3: ANALYZE    → Domain analysis (compliance/compare/case)
Phase 4: REPORT     → Final legal report
```

### Iron Rules (Checkpoints)

1. All Phase 1 search results must pass currency verification with T1–T6 source tier labels
2. Any legal citation unverifiable from T1/T2 sources must be marked `[UNVERIFIED]`
3. Legal hierarchy conflicts must be resolved in Phase 2
4. Every Phase 4 final report must include a legal disclaimer

---

## File Structure

```
cultural-heritage-law-skill/
├── SKILL.md                          # Main skill definition
├── README_CN.md                      # Chinese README
├── README_EN.md                      # This file
├── requirements.txt                  # Environment requirements
│
├── agents/                           # 7 agent definitions
│   ├── intake_agent.md
│   ├── legal_search_agent.md
│   ├── legal_interpreter_agent.md
│   ├── compliance_agent.md
│   ├── comparison_agent.md
│   ├── case_analyst_agent.md
│   └── report_agent.md
│
├── references/                       # 16 reference/knowledge files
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
├── templates/                        # 7 report templates
│   ├── legal_query_report_template.md
│   ├── legal_overview_report_template.md
│   ├── compliance_check_report_template.md
│   ├── legal_comparison_report_template.md
│   ├── case_analysis_report_template.md
│   ├── legal_update_report_template.md
│   └── guided_legal_research_template.md
│
└── examples/                         # 2 complete examples
    ├── legal_query_example.md
    └── compliance_check_example.md
```

---

## Knowledge Base Coverage

### National Laws (enacted by NPC or its Standing Committee)
- **Cultural Relics Protection Law** (2024 revision, effective March 1, 2025) — 8 chapters, 101 articles
- **Intangible Cultural Heritage Law** (2011, revision draft under review)
- **Urban and Rural Planning Law** (historic city/town/village provisions)
- **Criminal Law** (cultural relic crime provisions, Articles 151, 264, 324–329)
- **Customs Law** (cultural relic import/export provisions)

### Administrative Regulations (State Council)
- Regulations for the Implementation of the Cultural Relics Protection Law
- Ancient and Notable Trees Protection Regulations
- Historic City/Town/Village Protection Regulations
- Great Wall Protection Regulations
- Museum Regulations
- Scenic Area Regulations

### Departmental Rules & NCHA Normative Documents
Covering archaeological excavation, museum collections, protected sites, relic building restoration, relic import/export, ICH protection

### Local Regulations
Provincial cultural relic protection regulations for all 31 provinces/autonomous regions/municipalities

### International Conventions (Ratified by China)
- UNESCO Convention Concerning the Protection of the World Cultural and Natural Heritage (1972) — ratified 1985
- UNESCO Convention for the Safeguarding of the Intangible Cultural Heritage (2003) — ratified 2004
- UNESCO Convention on the Means of Prohibiting and Preventing the Illicit Import, Export and Transfer of Ownership of Cultural Property (1970) — accepted 1989
- UNESCO Convention for the Protection of Cultural Property in the Event of Armed Conflict (1954) with two Protocols

---

## Quality Standards

### Legal Accuracy
- Every citation includes: full legal name + article number + source tier (T1–T6)
- Zero fabricated citations — all provisions verifiable against official sources
- Clear currency — adoption date, revision date, and current effective status
- Clear hierarchy — position in the legal system explicitly labeled

### Analytical Quality
- Element decomposition: condition → conduct → consequence structure
- Applicability analysis: tailored to the user's specific scenario
- Risk classification: major risk / general risk / low risk
- Traceable reasoning: complete chain from legal basis to analytical conclusion

### Report Quality
- Standardized structure, professional language
- Complete bibliography of cited laws
- Mandatory disclaimer: "For reference only; does not constitute legal advice"

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| v1.0.2 | 2026-05-20 | Added automatic freshness check on every invocation |
| v1.0.1 | 2026-05-20 | Fixed article number ranges for 2024 CRPL revision; added 8+ new regulations |
| v1.0.0 | 2026-05-19 | Initial release: 7 agents, 7 modes, 5-phase architecture |

See [`references/changelog.md`](references/changelog.md) for details.

---

## Integration with Other Skills

```
cultural-heritage-law + deep-research     → In-depth cultural heritage law research
cultural-heritage-law + academic-paper    → Cultural heritage law academic paper
cultural-heritage-law + academic-pipeline → Full research → paper → review pipeline
```

When handed off from `deep-research` or `academic-paper`, the `intake_agent` auto-detects the handoff materials and pre-fills known parameters, skipping redundant data collection.

---

## Disclaimer

The information provided by this skill is **for reference only and does not constitute formal legal advice**. The interpretation and application of cultural heritage laws depend on specific factual circumstances. For legal decisions involving significant rights and interests, it is recommended to:

- Consult a licensed attorney with expertise in cultural heritage law
- Verify the latest legal texts via the [National Legal Database](https://flk.npc.gov.cn)
- Consult the [National Cultural Heritage Administration](https://ncha.gov.cn) or local heritage authorities

---

## License

MIT License
