# TikTok 运营技能包

> 面向 TikTok 达人和商家的 AI 辅助运营技能集合

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![TikTok](https://img.shields.io/badge/TikTok-Operations-orange.svg)](https://www.tiktok.com)

## 📖 项目简介

本项目是一套专为 TikTok 达人和商家设计的 AI 辅助运营技能包，包含 17 个覆盖运营全流程的专业技能模块。每个 skill 都是独立的、可复用的知识包，能将 AI 从通用助手转变为专业的 TikTok 运营专家。

### 核心价值

- **专业知识沉淀**: 将 TikTok 运营专业知识结构化、可复用化
- **AI 能力增强**: 让 AI 掌握 TikTok 运营领域的专业知识和工作流程
- **运营效率提升**: 标准化运营流程，减少重复性工作
- **决策支持**: 提供数据分析和策略建议支持

## 🎯 适用人群

| 角色 | 适用技能 |
|------|---------|
| **TikTok 达人** | account-growth, content-creation, influencer-marketing, pricing-strategy, revenue-tracking |
| **TikTok 商家** | shop-setup, shop-management, product-selection, logistics, customer-service, ads-campaign |
| **直播带货** | live-streaming, video-scripts |
| **数据分析师** | data-analytics, revenue-tracking, competitor-monitor |
| **运营管理者** | 全部技能 |

## 📦 技能模块概览

### 核心运营技能 (4个新增)

| 技能 | 功能描述 | 核心能力 |
|------|---------|---------|
| **[tiktok-pricing-strategy](skills/tiktok-pricing-strategy)** | 定价策略优化 | 达人报价计算、商品定价、促销方案生成、利润率模拟 |
| **[tiktok-customer-service](skills/tiktok-customer-service)** | 智能客服助手 | 自动回复生成、评价处理、FAQ 管理、售后话术 |
| **[tiktok-revenue-tracking](skills/tiktok-revenue-tracking)** | 收入追踪分析 | 多渠道收入汇总、ROI 分析、趋势预测、可视化报表 |
| **[tiktok-competitor-monitor](skills/tiktok-competitor-monitor)** | 竞品监控分析 | 账号追踪、价格监控、爆款捕捉、策略研究 |

### 账号与内容技能 (3个)

| 技能 | 功能描述 |
|------|---------|
| **[tiktok-account-growth](skills/tiktok-account-growth)** | 账号增长运营，包括定位、冷启动、粉丝增长、权重提升 |
| **[tiktok-content-creation](skills/tiktok-content-creation)** | 内容创作指导，包括视频结构、拍摄技巧、剪辑方法 |
| **[tiktok-video-scripts](skills/tiktok-video-scripts)** | 视频脚本模板，包括爆款文案公式、分镜脚本、拍摄清单 |

### 营销与变现技能 (4个)

| 技能 | 功能描述 |
|------|---------|
| **[tiktok-influencer-marketing](skills/tiktok-influencer-marketing)** | 达人营销，包括达人分级、筛选标准、合作流程 |
| **[tiktok-live-streaming](skills/tiktok-live-streaming)** | 直播带货，包括流程脚本、话术模板、氛围营造 |
| **[tiktok-ads-campaign](skills/tiktok-ads-campaign)** | 广告投放，包括账户设置、广告类型、定向策略 |
| **[tiktok-data-analytics](skills/tiktok-data-analytics)** | 数据分析，包括核心指标、分析方法、优化建议 |

### 店铺运营技能 (4个)

| 技能 | 功能描述 |
|------|---------|
| **[tiktok-shop-setup](skills/tiktok-shop-setup)** | 店铺搭建，包括类型选择、开店流程、基础设置 |
| **[tiktok-shop-management](skills/tiktok-shop-management)** | 店铺运营，包括商品优化、装修指南、促销活动 |
| **[tiktok-product-selection](skills/tiktok-product-selection)** | 选品策略，包括选品原则、品类特征、供应商管理 |
| **[tiktok-logistics](skills/tiktok-logistics)** | 物流发货，包括时效标准、包装规范、异常处理 |

### 基础支撑技能 (2个)

| 技能 | 功能描述 |
|------|---------|
| **[tiktok-compliance](skills/tiktok-compliance)** | 合规规范，包括内容红线、平台规则、检查清单 |
| **[tiktok-short-video](skills/tiktok-short-video)** | 短视频制作，包括拍摄基础、剪辑技巧、BGM 选择 |

## 🚀 快速开始

### 使用方式

这些 skills 需要与支持技能加载的 AI 工具配合使用（如 Claude Code + SuperClaude 框架）。

### 示例场景

```
用户: 我有50万粉丝的美妆达人账号，想接一个商单，应该报多少钱？

AI 加载 tiktok-pricing-strategy skill 后:

1. 分析粉丝量级 (中腰部达人)
2. 计算互动量 (50万 × 8% = 4万互动)
3. 应用行业 CPM 基准 (美妆 ¥300-600)
4. 生成报价建议

输出:
- 建议报价: ¥22,000
- 报价区间: ¥20,000 - ¥25,000
- CPM: ¥550
- 理由: 互动率优秀，位于报价区间中上水平
```

## 📂 项目结构

```
tiktok/
├── skills/                      # 技能模块目录
│   ├── tiktok-account-growth/   # 账号增长
│   ├── tiktok-ads-campaign/     # 广告投放
│   ├── tiktok-competitor-monitor/  # 竞品监控
│   ├── tiktok-compliance/       # 合规规范
│   ├── tiktok-content-creation/ # 内容创作
│   ├── tiktok-customer-service/ # 智能客服
│   ├── tiktok-data-analytics/  # 数据分析
│   ├── tiktok-influencer-marketing/ # 达人营销
│   ├── tiktok-live-streaming/  # 直播带货
│   ├── tiktok-logistics/        # 物流发货
│   ├── tiktok-pricing-strategy/ # 定价策略
│   ├── tiktok-product-selection/ # 选品策略
│   ├── tiktok-revenue-tracking/  # 收入追踪
│   ├── tiktok-shop-management/  # 店铺运营
│   ├── tiktok-shop-setup/       # 店铺搭建
│   ├── tiktok-short-video/      # 短视频制作
│   └── tiktok-video-scripts/    # 视频脚本
│
└── README.md                    # 本文件
```

### Skill 目录结构

每个 skill 遵循统一的结构：

```
skill-name/
├── SKILL.md              # 技能主文件 (必需)
├── scripts/              # 可执行脚本 (可选)
│   └── *.py
└── references/           # 参考文档 (可选)
    └── *.md
```

## 🛠️ 技能开发规范

### 创建新技能

1. **需求分析**: 明确技能解决的问题和适用场景
2. **知识提取**: 整理专业知识和最佳实践
3. **内容编写**: 编写 SKILL.md 和配套文档
4. **脚本开发**: 如需自动化功能，开发 Python 脚本
5. **测试验证**: 在实际场景中测试效果

### 技能文件规范

- **SKILL.md**: 技能主文件，包含 YAML frontmatter 和使用说明
- **scripts/**: 可执行脚本，优先 Python，需有 main() 函数
- **references/**: 详细参考文档，用于深度知识加载

## 📊 使用统计

| 技能类别 | 数量 | 文件数 |
|---------|------|--------|
| 核心运营技能 | 4 | 15 |
| 账号与内容 | 3 | 7 |
| 营销变现 | 4 | 4 |
| 店铺运营 | 4 | 4 |
| 基础支撑 | 2 | 2 |
| **总计** | **17** | **32** |

## 🤝 贡献指南

欢迎贡献新的技能模块或改进现有技能！

### 贡献流程

1. Fork 本仓库
2. 创建技能分支 (`git checkout -b skill/new-skill`)
3. 编写技能内容
4. 测试验证
5. 提交 Pull Request

### 技能命名规范

- 格式: `tiktok-{领域}-{功能}`
- 示例: `tiktok-live-operation`, `tiktok-ad-creative`

### 内容规范

- 使用中文编写
- 提供具体示例和数据
- 注重实用性而非理论
- 保持与现有技能风格一致

## 📄 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。

## 🔗 相关链接

- [TikTok 官方](https://www.tiktok.com)
- [TikTok Shop](https://shop.tiktok.com)
- [TikTok Ads](https://ads.tiktok.com)
- [TikTok Creative Center](https://www.tiktok.com/creators)

## 📞 联系方式

如有问题或建议，欢迎通过以下方式联系：

- 提交 Issue
- 发起 Discussion
- Pull Request

---

<div align="center">

**让 AI 成为你的 TikTok 运营专家助手**

Made with ❤️ for TikTok Community

</div>
