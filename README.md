# CFO Global Super Expert System | CFO 全球超级专家系统

> **Author:** WANG DONG JIE (@yjkj999999)
> **Version:** 2.0.0
> **License:** MIT

An integrated CFO-level expert system combining **26+ professional sub-skills** across seven domains, designed for OpenClaw / WorkBuddy / QClaw ecosystems.

整合 **26+ 专业子技能** 的 CFO 级全能专家系统，覆盖七大领域，适用于 OpenClaw / WorkBuddy / QClaw 生态。

---

## Seven Core Domains | 七大核心领域

| Domain | Skills | Highlights |
|--------|--------|------------|
| Investment Analysis | 2 | AI Stock Master Hunter, MS Research Report |
| Financial Management | 6 | CGMA, CAS, CPA, Financial Statement Reading |
| Capital Operations | 4 | IPO, Valuation, MS Financial Model, MS Investment Deck |
| Governance & Compliance | 4 | Board Secretary, SSE Rules, Legal Risk, SASAC |
| Audit & Risk | 2 | Internal Audit (IIA), Fraud Examination (ACFE) |
| Strategy | 6 | CEO Mastery, McKinsey KB, IB Advisor, DBS, Midea |
| Presentation Output | 2 | MS-PPT-Style, Digital Finance Presentation |

## Quick Start | 快速开始

### Install | 安装

```bash
# Clone the repository
git clone https://github.com/yjkj999999/cfo-super-expert.git

# Chinese version | 中文版
cd cfo-super-expert/cfo-super-expert-chs

# English version | 英文版
cd cfo-super-expert/cfo-super-expert-en
```

### Usage | 使用

```bash
# List all sub-skills
python3 scripts/cfo_router.py list

# Search by keyword
python3 scripts/cfo_router.py search "IPO"

# View collaboration scenarios
python3 scripts/cfo_router.py scenarios
```

## Architecture | 架构

```
cfo-super-expert/
├── cfo-super-expert-chs/        # Chinese version
│   ├── SKILL.md                 # Main skill definition
│   └── scripts/
│       └── cfo_router.py        # Intelligent router
├── cfo-super-expert-en/         # English version
│   ├── SKILL.md                 # Main skill definition
│   └── scripts/
│       └── cfo_router.py        # Intelligent router
├── LICENSE                      # MIT License
├── .gitignore
└── README.md                    # This file
```

## Key Features | 核心特性

- **One Entry Point**: Unified interface routing to 26+ specialized sub-skills
- **Intelligent Routing**: Keyword-based automatic skill selection
- **Multi-Skill Collaboration**: 8 pre-configured collaboration scenarios
- **Bilingual Support**: Full Chinese and English versions
- **Professional Frameworks**: CGMA, Morgan Stanley IB, McKinsey, ACFE, IIA

## Collaboration Scenarios | 协同场景

| Scenario | Skills Combined |
|----------|----------------|
| Investment Decision | Stock Master + Valuation + MS Model |
| IPO Full Process | CFO + Valuation + Model + Deck + Secretary + SSE |
| M&A Restructuring | IB Advisor + Valuation + Model + Legal |
| Annual Report Analysis | Statement Reading + Stock Master + Research Report |
| Internal Control | Internal Audit + Fraud + Legal |
| Digital Transformation | CGMA + Digital Presentation + DBS + Midea |
| CEO Strategy | CEO Mastery + McKinsey KB + IB Advisor |
| SOE Performance | SASAC + CGMA + Internal Audit |

## Sub-Skills | 子技能列表

See [SKILL.md](cfo-super-expert-chs/SKILL.md) for the complete list of 26+ integrated sub-skills.

## Acknowledgments | 致谢

This system integrates skills from:
- **AI Stock Master (Stock Master Hunter)** by @hengruiyun
- **CGMA Finance, Valuation Mastery, MS Toolchain** by @yjkj999999 (WANG DONG JIE)

## License | 许可证

MIT License - Copyright (c) 2026 WANG DONG JIE

## Disclaimer | 免责声明

All analysis and outputs are for research reference only and do not constitute investment advice, legal opinion, or audit opinion. Stock market involves risks; invest with caution.

本系统提供的所有分析仅供研究参考，不构成投资建议、法律意见或审计意见。股市有风险，入市需谨慎。
