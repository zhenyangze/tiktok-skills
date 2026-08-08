

# TikTok Operations Skill Pack

> AI-Assisted Operations Skill Collection for TikTok Creators and Merchants

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![TikTok](https://img.shields.io/badge/TikTok-Operations-orange.svg)](https://www.tiktok.com)

## 📖 Project Overview

This project is a set of AI-assisted operations skills specifically designed for TikTok creators and merchants, containing 17 professional skill modules covering the entire operations workflow. Each skill is an independent, reusable knowledge pack that transforms AI from a general assistant into a professional TikTok operations expert.

### Core Value

- **Professional Knowledge Accumulation**: Structure and make TikTok operations knowledge reusable
- **AI Capability Enhancement**: Enable AI to master professional knowledge and workflows in the TikTok operations domain
- **Improved Operations Efficiency**: Standardize operations workflows to reduce repetitive tasks
- **Decision Support**: Provide data analysis and strategic recommendation support

## 🎯 Target Audience

| Role | Applicable Skills |
|------|-----------------|
| **TikTok Creator** | account-growth, content-creation, influencer-marketing, pricing-strategy, revenue-tracking |
| **TikTok Merchant** | shop-setup, shop-management, product-selection, logistics, customer-service, ads-campaign |
| Live Streaming | live-streaming, video-scripts |
| Data Analyst | data-analytics, revenue-tracking, competitor-monitor |
| Operations Manager | All Skills |

## 📦 Skill Modules Overview

### Core Operations Skills (4 New)

| Skill | Function Description | Core Capabilities |
|-------|----------------------|-------------------|
| **[tiktok-pricing-strategy](skills/tiktok-pricing-strategy)** | Pricing Strategy Optimization | Influencer quote calculation, product pricing, promo plan generation, profit margin simulation |
| **[tiktok-customer-service](skills/tiktok-customer-service)** | Intelligent Customer Service Assistant | Automated reply generation, review handling, FAQ management, post-sales scripts |
| **[tiktok-revenue-tracking](skills/tiktok-revenue-tracking)** | Revenue Tracking & Analysis | Multi-channel revenue aggregation, ROI analysis, trend forecasting, visual reports |
| **[tiktok-competitor-monitor](skills/tiktok-competitor-monitor)** | Competitor Monitoring & Analysis | Account tracking, price monitoring, viral product detection, strategy research |

### Account & Content Skills (3)

| Skill | Function Description |
|-------|----------------------|
| **[tiktok-account-growth](skills/tiktok-account-growth)** | Account Growth Operations, including positioning, cold start, follower growth, weight enhancement |
| **[tiktok-content-creation](skills/tiktok-content-creation)** | Content Creation Guidance, including video structure, shooting techniques, editing methods |
| **[tiktok-video-scripts](skills/tiktok-video-scripts)** | Video Script Templates, including viral copy formulas, storyboard scripts, shooting checklists |

### Marketing & Monetization Skills (4)

| Skill | Function Description |
|-------|----------------------|
| **[tiktok-influencer-marketing](skills/tiktok-influencer-marketing)** | Influencer Marketing, including influencer tiering, screening criteria, collaboration workflows |
| **[tiktok-live-streaming](skills/tiktok-live-streaming)** | Live Stream E-commerce, including process scripts, pitch templates, atmosphere creation |
| **[tiktok-ads-campaign](skills/tiktok-ads-campaign)** | Ad Campaign Management, including account setup, ad types, targeting strategies |
| **[tiktok-data-analytics](skills/tiktok-data-analytics)** | Data Analytics, including core metrics, analysis methods, optimization recommendations |

### Store Operations Skills (4)

| Skill | Function Description |
|-------|----------------------|
| **[tiktok-shop-setup](skills/tiktok-shop-setup)** | Store Setup, including type selection, store opening workflow, basic configuration |
| **[tiktok-shop-management](skills/tiktok-shop-management)** | Store Management, including product optimization, decoration guides, promotional campaigns |
| **[tiktok-product-selection](skills/tiktok-product-selection)** | Product Selection Strategy, including selection principles, category characteristics, supplier management |
| **[tiktok-logistics](skills/tiktok-logistics)** | Logistics & Shipping, including delivery time standards, packaging specifications, exception handling |

### Foundational Support Skills (2)

| Skill | Function Description |
|-------|----------------------|
| **[tiktok-compliance](skills/tiktok-compliance)** | Compliance Guidelines, including content boundaries, platform rules, checklists |
| **[tiktok-short-video](skills/tiktok-short-video)** | Short Video Production, including shooting basics, editing techniques, BGM selection |

## 🚀 Quick Start

### Usage

These skills require pairing with AI tools that support skill loading (e.g., Claude Code + SuperClaude framework).

### Example Scenario

```
User: I have a beauty creator account with 500k followers and want to take a sponsored post. How much should I quote?

After AI loads the tiktok-pricing-strategy skill:

1. Analyze follower tier (mid-to-upper tier creator)
2. Calculate engagement volume (500k × 8% = 40k engagements)
3. Apply industry CPM benchmark (Beauty ¥300-600)
4. Generate quote recommendation

Output:
- Recommended Quote: ¥22,000
- Quote Range: ¥20,000 - ¥25,000
- CPM: ¥550
- Rationale: Excellent engagement rate, positioned in the upper-middle range of the quote bracket
```

## 📂 Project Structure

```
tiktok/
├── skills/                      # Skill modules directory
│   ├── tiktok-account-growth/   # Account growth
│   ├── tiktok-ads-campaign/     # Ad campaigns
│   ├── tiktok-competitor-monitor/  # Competitor monitoring
│   ├── tiktok-compliance/       # Compliance guidelines
│   ├── tiktok-content-creation/ # Content creation
│   ├── tiktok-customer-service/ # Intelligent customer service
│   ├── tiktok-data-analytics/   # Data analytics
│   ├── tiktok-influencer-marketing/ # Influencer marketing
│   ├── tiktok-live-streaming/   # Live streaming
│   ├── tiktok-logistics/        # Logistics & shipping
│   ├── tiktok-pricing-strategy/ # Pricing strategy
│   ├── tiktok-product-selection/ # Product selection
│   ├── tiktok-revenue-tracking/  # Revenue tracking
│   ├── tiktok-shop-management/  # Store management
│   ├── tiktok-shop-setup/       # Store setup
│   ├── tiktok-short-video/      # Short video production
│   └── tiktok-video-scripts/    # Video scripts
│
└── README.md                    # This file
```

### Skill Directory Structure

Each skill follows a unified structure:

```
skill-name/
├── SKILL.md              # Main skill file (required)
├── scripts/              # Executable scripts (optional)
│   └── *.py
└── references/           # Reference documentation (optional)
    └── *.md
```

## 🛠️ Skill Development Guidelines

### Creating a New Skill

1. **Requirements Analysis**: Define the problem the skill solves and its applicable scenarios
2. **Knowledge Extraction**: Organize professional knowledge and best practices
3. **Content Writing**: Draft SKILL.md and supporting documentation
4. **Script Development**: Develop Python scripts for automation features, if needed
5. **Testing & Validation**: Test effectiveness in real-world scenarios

### Skill File Specifications

- **SKILL.md**: Main skill file, containing YAML frontmatter and usage instructions
- **scripts/**: Executable scripts, preferably Python, must include a main() function
- **references/**: Detailed reference documentation for in-depth knowledge loading

## 📊 Usage Statistics

| Skill Category | Count | Files |
|----------------|-------|-------|
| Core Operations Skills | 4 | 15 |
| Account & Content | 3 | 7 |
| Marketing & Monetization | 4 | 4 |
| Store Operations | 4 | 4 |
| Foundational Support | 2 | 2 |
| **Total** | **17** | **32** |

## 🤝 Contribution Guidelines

We welcome contributions for new skill modules or improvements to existing skills!

### Contribution Workflow

1. Fork this repository
2. Create a skill branch (`git checkout -b skill/new-skill`)
3. Draft skill content
4. Test & validate
5. Submit Pull Request

### Skill Naming Convention

- Format: `tiktok-{domain}-{function}`
- Example: `tiktok-live-operation`, `tiktok-ad-creative`

### Content Specifications

- Write in Chinese
- Provide specific examples and data
- Focus on practicality over theory
- Maintain consistency with existing skill styles

## 📄 Open Source License

This project is open-sourced under the [MIT License](LICENSE).

## 🔗 Related Links

- [TikTok Official](https://www.tiktok.com)
- [TikTok Shop](https://shop.tiktok.com)
- [TikTok Ads](https://ads.tiktok.com)
- [TikTok Creative Center](https://www.tiktok.com/creators)

## 📞 Contact

For questions or suggestions, feel free to reach out via:

- Open an Issue
- Start a Discussion
- Submit a Pull Request

---

<div align="center">

**Let AI be your TikTok Operations Expert Assistant**

Made with ❤️ for TikTok Community

</div>
