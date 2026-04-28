# site_profile.md · 当前目标网站档案与 `Sun2080/seo` 方法迁移规则

> 适用场景：在 VSCode / Codex / 其它代码 agent 中开发任意网站项目时加载。  
> 本文件不是 `seo.cn` 的站点档案；它是“当前目标网站”的档案模板和执行规则。  
> `https://github.com/Sun2080/seo` 是 SEO 方法参考仓库，不是当前要优化的目标网站。  
> Last reviewed: 2026-04-28

---

## 0. 一句话定位

当前 agent 的任务是：

> 在当前 VSCode 工作区的网站项目中，识别项目事实、建立站点档案，并把 `Sun2080/seo` 中的 SEO 方法、质量标准、审计流程融入当前项目；不要复制 `seo.cn` 的正文内容、品牌、导航、部署方式或站点结构。

---

## 1. 加载顺序

建议 agent 工作前按这个顺序读取：

```text
1. website_agent_runtime_kb.md
   通用网站建设原则：用户目标、信息架构、HTML、可访问性、性能、安全、可维护性。

2. google_seo_agent_runtime_kb.md
   Google SEO 专用知识：搜索基础、AI Overviews / AI Mode、Helpful Content、Spam Policies、结构化数据、GSC 诊断等。

3. site_profile.md
   当前目标项目的业务、用户、品牌、技术栈、页面类型、禁用项，以及从 Sun2080/seo 迁移方法的执行规则。
```

本文件应最后加载，因为它覆盖前两份文件中的通用默认值。

---

## 2. 关键身份区分

### 2.1 参考仓库

```yaml
reference_repo: https://github.com/Sun2080/seo
reference_role: SEO 方法来源 / 教学仓库 / 外部网站 agent 的参考材料
reference_goal: 学习 SEO 方法、审计流程、质量门槛、内容判断框架
not_reference_goal: 不把 seo.cn 当成当前目标网站，不复制 seo.cn 内容
```

从参考仓库可以学习：

- SEO 审计流程；
- 内容质量判断；
- 页面意图判断；
- 内链、主题集群、结构化数据、Core Web Vitals 的执行方法；
- Google 官方资料的引用优先级；
- agent 交付格式和质量门槛；
- AI 时代搜索内容的表达方式；
- 不编造事实、不批量低价值页面、不机械堆关键词的原则。

不能照搬：

- `seo.cn` 的文章正文；
- `seo.cn` 的品牌定位；
- `seo.cn` 的栏目结构；
- `seo.cn` 的部署脚本；
- `seo.cn` 的 robots / sitemap / llms.txt 内容；
- `seo.cn` 的作者、案例、数据、截图、经验表述；
- `seo.cn` 的 URL、站点名、schema 实体信息。

### 2.2 目标项目

```yaml
target_project: 当前 VSCode / Codex 工作区中的网站项目
target_role: 真正要开发、优化、写页面、改代码的网站
target_facts_source: 当前项目文件 + 用户提供信息 + 可验证外部资料
target_profile_file: site_profile.md
```

agent 必须先确认当前工作区的事实，再做修改。不要根据 `Sun2080/seo` 猜测当前项目。

---

## 3. 使用 `Sun2080/seo` 的正确方式

### 3.1 推荐读取顺序

如果当前环境能读取 `https://github.com/Sun2080/seo` 或已经把该仓库放在本地，按这个顺序使用：

```text
1. SEO_PLAYBOOK_FOR_AGENTS.md
   这是给外部网站 agent 使用的迁移说明。优先读。

2. public/llms.txt
   这是核心文章地图，用来快速定位与任务相关的 SEO 主题。

3. src/content/docs/basic/
   搜索基础、Google 如何工作、E-E-A-T 等。

4. src/content/docs/tech/
   Core Web Vitals、结构化数据、爬虫与索引。

5. src/content/docs/content/
   Helpful Content、主题集群、内链。

6. src/content/docs/ai/
   AI Overviews、llms.txt、AI 内容政策。

7. src/content/docs/algo/
   算法更新、Core Update、Site Reputation Abuse。

8. AGENTS.md
   只学习编辑规则、质量门槛、agent 工作方式；不要照搬 seo.cn 的部署和站点专属规则。
```

如果没有网络或不想消耗 token，则优先使用 `google_seo_agent_runtime_kb.md` 中已经整理好的 Google SEO 规则，只在复杂任务或不确定时再查参考仓库。

### 3.2 迁移什么

迁移的是“方法”，不是“内容”。

```yaml
transfer_allowed:
  - 页面意图判断方法
  - SEO 审计流程
  - 内容质量检查清单
  - 技术 SEO 检查顺序
  - 内链和主题集群思想
  - 结构化数据一致性原则
  - AI 搜索表达原则
  - Google 官方来源优先级
  - PR / 交付验收格式
  - 不编造事实的红线

transfer_forbidden:
  - 直接复制 seo.cn 文章正文
  - 把 seo.cn 的栏目套到目标项目
  - 把 seo.cn 的作者、案例、经验当成目标项目事实
  - 把 seo.cn 的 robots.txt / sitemap / llms.txt 直接替换目标项目文件
  - 把 seo.cn 的 Astro + Starlight 架构强行迁移到其它技术栈
  - 把 seo.cn 的部署方式写入目标项目
```

### 3.3 授权与引用

`Sun2080/seo` README 标明内容采用 CC BY 4.0、代码采用 MIT。外部项目可以学习结构、流程、检查清单和判断标准。若直接转载可识别的文字，应按 CC BY 4.0 做来源注明和链接。

日常开发建议：只迁移方法，不复制原文，这样通常不需要在目标网站前台展示来源。

---

## 4. agent 工作总原则

### 4.1 优先级

当规则冲突时，按这个顺序取舍：

```text
1. 真实性与安全
2. 当前项目的业务目标
3. 用户任务完成
4. 可访问性与可维护性
5. Google 可发现、可抓取、可理解
6. 性能体验
7. 视觉创意
8. SEO 增强项
```

SEO 不能压过真实性、用户体验和安全。

### 4.2 当前项目优先

所有实现必须贴合当前项目：

- 技术栈以当前项目为准；
- 路由以当前项目为准；
- 组件风格以当前项目为准；
- 品牌语气以当前项目为准；
- 业务事实以用户或项目文件为准；
- SEO 方法来自 `Sun2080/seo` 和 Google 官方资料，但落地方式必须适配当前项目。

### 4.3 不确定时的处理

```text
能从当前项目文件确认的：直接采用。
能从权威资料确认的：引用后采用。
需要业务判断的：列为“需人工确认”。
缺少数据的：不要编造，用占位、TODO 或建议采集。
可能破坏线上流量的：不要擅自执行，先报告风险。
```

---

## 5. 首次进入目标项目时必须做的事

### 5.1 识别项目基本信息

agent 应优先检查这些文件和目录：

```text
package.json
pnpm-lock.yaml / yarn.lock / package-lock.json / bun.lockb
astro.config.* / next.config.* / nuxt.config.* / vite.config.* / svelte.config.*
tsconfig.json / jsconfig.json
src/ / app/ / pages/ / routes/ / content/ / data/
public/
robots.txt
sitemap.xml / sitemap-index.xml / sitemap config
rss / feed config
README.md
AGENTS.md / CLAUDE.md / .cursorrules / .cursor/rules / .github/copilot-instructions.md
```

识别这些结论：

```yaml
framework: unknown
language: unknown
package_manager: unknown
build_command: unknown
dev_command: unknown
test_command: unknown
content_source: unknown
route_system: unknown
seo_component: unknown
sitemap_generation: unknown
robots_policy: unknown
canonical_policy: unknown
structured_data_policy: unknown
image_strategy: unknown
analytics: unknown
```

### 5.2 建立页面和模板清单

至少覆盖：

```text
首页
产品页 / 服务页
分类页 / 列表页
详情页 / 文章页
案例页
关于页
联系页
价格页
文档页
工具页
落地页
法律页：隐私政策、服务条款、退款政策等
```

输出表格：

```md
| URL/路由 | 页面类型 | 模板/组件 | 目标用户意图 | 是否可索引 | 主要 SEO 风险 | 优先级 |
|---|---|---|---|---|---|---|
```

### 5.3 识别 SEO 入口

检查：

```text
<title>
meta description
canonical
robots meta
Open Graph / Twitter Card
h1/h2 层级
sitemap
robots.txt
内部链接
面包屑
结构化数据
图片 alt
移动端布局
首屏核心内容是否在 HTML 中可见
```

### 5.4 更新当前项目档案

首次进入新项目时，agent 应把本文件的第 8 章“当前目标项目档案”补全。未知项不要编造，写 `unknown` 或 `needs_human_input`。

---

## 6. 从参考仓库迁移 SEO 方法的流程

### 6.1 先读目标项目，不先改代码

执行顺序：

```text
1. 读取当前项目结构。
2. 建立页面 / 模板 / 内容来源清单。
3. 找出 SEO 组件和元数据生成方式。
4. 再参考 Sun2080/seo 的方法。
5. 决定哪些方法适合当前项目。
6. 只修改与任务相关的文件。
```

### 6.2 六类审计

按这六类做判断：

```text
1. 用户意图
   页面是否明确帮助谁解决什么问题。

2. 内容质量
   是否有真实信息、具体细节、来源、经验、限制说明。

3. 信息架构与内链
   重要页面是否能从导航、Hub、相关页或 sitemap 抵达。

4. 技术可索引性
   是否被 robots、noindex、错误 canonical、JS 渲染、状态码、重定向阻断。

5. 结构化数据
   schema 是否描述页面可见内容，是否与页面类型匹配。

6. 性能与体验
   移动端、首屏、图片、字体、第三方脚本、布局偏移、交互延迟。
```

### 6.3 优先级排序

默认优先级：

```text
P0 阻断级：
- 核心页面 404 / 5xx
- 错误 noindex
- robots 阻断核心页面或关键资源
- canonical 指向错误页面
- 核心内容无法被抓取或渲染
- 页面严重不可用或表单不可提交

P1 高优先级：
- 页面意图和标题/内容明显不匹配
- 缺少核心业务信息
- 孤立重要页面
- 重复页面争抢同一意图
- 结构化数据与页面内容不一致
- 移动端首屏不可读或 CTA 不可用

P2 中优先级：
- meta description 缺失或重复
- 内链锚文本空泛
- 图片 alt 不完善
- 页面模块顺序影响理解
- FAQ、对比、案例等证据不足

P3 增强项：
- 更好的 OG 图
- 更完整的 schema
- llms.txt / RSS / feed 优化
- 内容中心、专题页、术语页扩展
```

---

## 7. 写页面时的迁移原则

### 7.1 不套 `seo.cn` 模板

不要把目标网站强行写成 SEO 教程站。每个项目有自己的业务：

- SaaS：关注功能、场景、集成、价格、试用、文档；
- 电商：关注商品、规格、库存、价格、配送、评价、售后；
- 服务商：关注服务范围、案例、流程、交付、资质、联系方式；
- 工具站：关注任务完成、速度、准确性、使用说明、限制；
- 内容站：关注主题权威、作者、来源、内链、更新；
- 本地业务：关注位置、营业时间、服务区域、评价、电话、地图。

### 7.2 页面先回答用户任务

写任何页面前先回答：

```text
这个页面帮助谁？
用户此刻想完成什么？
用户最担心什么？
页面需要给出什么证据？
用户读完后合理的下一步是什么？
```

### 7.3 内容质量标准

页面内容应满足：

```text
具体：少用空泛形容词，多给事实、条件、步骤、限制。
真实：不编造案例、数据、客户、排名、证书、经验。
可验证：关键事实有来源或来自项目文件。
有边界：说明适用场景、不适用场景、前提条件。
有下一步：咨询、购买、注册、下载、继续阅读、执行 checklist。
```

### 7.4 直接答案不是固定模板

`Sun2080/seo` 强调开头直接回答意图，这适用于很多内容页。但在商业页面中可以转化为：

```text
首页：首屏直接说明网站/产品是什么、为谁解决什么问题。
产品页：首屏直接说明功能价值、适用对象和核心差异。
服务页：首屏直接说明服务范围、交付结果和联系路径。
文章页：开头 1-2 段直接回答问题。
工具页：先让用户完成任务，再补充解释。
价格页：清楚展示套餐、适用对象、限制和下一步。
```

不要为了“直接答案”牺牲页面节奏或品牌表达。

---

## 8. 当前目标项目档案

> 这一章由 agent 在具体网站项目中补全。  
> 不知道就写 `unknown`；需要人确认就写 `needs_human_input`；不要猜。

### 8.1 项目身份

```yaml
project_name: unknown
site_name: unknown
production_url: unknown
repository_url: unknown
business_type: unknown
industry: unknown
language: unknown
target_region: unknown
primary_search_engine: Google
secondary_search_engines: unknown
project_stage: unknown
```

### 8.2 当前项目与参考仓库关系

```yaml
reference_repo: https://github.com/Sun2080/seo
reference_usage: 学习 SEO 方法、审计流程、内容质量标准
reference_copy_policy: 不复制正文；只迁移方法；直接引用文字时注明来源
current_workspace_is_target_project: true
seo_cn_is_target_project: false
```

### 8.3 业务目标

```yaml
primary_goal: unknown
secondary_goals:
  - unknown
primary_conversion: unknown
secondary_conversions:
  - unknown
conversion_value_priority: unknown
```

填写示例：

```yaml
primary_goal: 获取 B2B 线索
secondary_goals:
  - 建立品牌可信度
  - 提供产品文档
  - 获取自然搜索流量
primary_conversion: 预约演示
secondary_conversions:
  - 联系销售
  - 下载白皮书
  - 订阅邮件
```

### 8.4 目标用户

```yaml
primary_audience:
  description: unknown
  roles:
    - unknown
  pain_points:
    - unknown
  decision_factors:
    - unknown
  objections:
    - unknown

secondary_audience:
  description: unknown
  roles:
    - unknown
```

agent 写页面时必须优先服务目标用户，不要只服务关键词。

### 8.5 品牌与语气

```yaml
brand_keywords:
  - unknown
voice:
  default: 清楚、具体、可信
  avoid:
    - 夸张承诺
    - 空泛营销腔
    - 无来源数据
    - 机械翻译腔
visual_direction: unknown
forbidden_style:
  - unknown
```

### 8.6 技术栈

```yaml
framework: unknown
language: unknown
package_manager: unknown
runtime: unknown
ui_library: unknown
css_solution: unknown
content_system: unknown
cms: unknown
database: unknown
auth: unknown
hosting: unknown
build_command: unknown
dev_command: unknown
test_command: unknown
lint_command: unknown
typecheck_command: unknown
```

### 8.7 路由与页面类型

```yaml
route_system: unknown
homepage: unknown
important_routes:
  - route: unknown
    type: unknown
    intent: unknown
    indexable: unknown
    template: unknown
```

页面清单模板：

```md
| 路由/URL | 页面类型 | 用户意图 | 主要内容源 | 是否可索引 | 转化动作 | 备注 |
|---|---|---|---|---|---|---|
| / | 首页 | unknown | unknown | yes/no/unknown | unknown | unknown |
```

### 8.8 SEO 当前状态

```yaml
seo_title_generation: unknown
meta_description_generation: unknown
canonical_generation: unknown
robots_meta_policy: unknown
robots_txt: unknown
sitemap: unknown
structured_data: unknown
og_image: unknown
rss_or_feed: unknown
llms_txt: unknown
breadcrumbs: unknown
internal_search: unknown
```

### 8.9 内容结构

```yaml
content_types:
  - name: unknown
    directory_or_source: unknown
    fields: unknown
    url_pattern: unknown
    indexable: unknown

content_quality_rules:
  require_sources: unknown
  require_author: unknown
  require_last_updated: unknown
  require_experience_signal: unknown
  require_internal_links: unknown
```

### 8.10 数据、事实与素材来源

```yaml
approved_fact_sources:
  - 当前项目文件
  - 用户提供资料
  - 官方文档
  - 权威行业来源

forbidden_fact_sources:
  - agent 自行编造
  - 无来源 SEO 博客
  - 不可验证客户案例
  - 未确认的流量/排名/收入数据

available_assets:
  logos: unknown
  screenshots: unknown
  case_studies: unknown
  testimonials: unknown
  product_images: unknown
  docs: unknown
```

### 8.11 法务与合规

```yaml
privacy_policy: unknown
terms_of_service: unknown
refund_policy: unknown
cookie_policy: unknown
regulated_topics: unknown
claims_requiring_proof:
  - 收益承诺
  - 排名承诺
  - 医疗/法律/金融建议
  - 客户案例
  - 安全认证
  - 合作伙伴关系
```

### 8.12 禁止和谨慎事项

```yaml
must_not_do:
  - 不把 Sun2080/seo 当成当前项目
  - 不复制 seo.cn 正文内容
  - 不编造业务事实、案例、数据、客户评价
  - 不擅自修改 robots.txt 的核心规则
  - 不擅自给重要页面加 noindex
  - 不擅自改 URL 结构，除非同时处理重定向方案
  - 不删除重要页面
  - 不强行套用固定模板
  - 不为了 SEO 牺牲用户体验和安全

requires_human_confirmation:
  - 改 robots.txt
  - 改 canonical 策略
  - 改 URL 结构
  - 删除、合并或重定向大量页面
  - 添加客户案例或评价
  - 声称排名、流量、收入、转化提升
  - 改隐私政策、条款、退款政策
  - 接入第三方跟踪脚本
```

---

## 9. 任务类型与执行方式

### 9.1 写新页面

流程：

```text
1. 确认页面目标和用户意图。
2. 查看当前项目已有同类页面和组件。
3. 判断是否已有页面覆盖同一意图，避免重复。
4. 设计信息架构，不套固定模板。
5. 写清楚标题、首屏、核心内容、证据、下一步。
6. 设置 title、description、canonical、OG、结构化数据。
7. 加入自然内链。
8. 检查移动端、可访问性、性能和构建。
```

输出：

```md
- 新增/修改文件
- 页面目标
- 主要用户意图
- SEO 设置
- 内链位置
- 验证结果
- 需人工补充的信息
```

### 9.2 SEO 审计

流程：

```text
1. 建立页面清单。
2. 标注页面类型、用户意图、索引状态、SEO 风险。
3. 按六类审计：意图、内容、内链、技术、schema、性能。
4. 排出 P0/P1/P2/P3。
5. 能安全修的直接修；有风险的列待确认。
6. 运行验证命令。
7. 输出审计报告和改动清单。
```

报告格式：

```md
## 审计摘要

## P0 阻断问题
| 位置 | 问题 | 影响 | 修复 | 状态 |

## P1 高优先级问题
| 位置 | 问题 | 影响 | 修复 | 状态 |

## 已修改文件

## 验证结果

## 需人工确认
```

### 9.3 改文章或内容页

流程：

```text
1. 判断当前页面意图。
2. 检查是否过时、空泛、无来源、无经验、无下一步。
3. 保留 URL，除非明确需要迁移。
4. 加强直接答案、结构、证据、限制、内链。
5. 只有实质更新才更新 lastUpdated。
6. 不伪造作者经验、截图、案例和数据。
```

### 9.4 改技术 SEO

优先处理：

```text
- 状态码
- robots.txt
- noindex
- canonical
- sitemap
- 页面 HTML 可见内容
- 结构化数据一致性
- 移动端可用性
- Core Web Vitals 相关明显问题
```

谨慎处理：

```text
- URL 大改
- 批量重定向
- 批量删除页面
- robots.txt 全局规则
- canonical 全局规则
- 第三方脚本
```

### 9.5 把 `Sun2080/seo` 方法融入当前项目

可以做：

```text
- 给当前项目新增 SEO 检查清单。
- 给当前项目新增或改进 AGENTS.md / copilot instructions。
- 给内容模板增加 title、description、lastUpdated、author、sources 等字段。
- 给页面模板增加可配置的 meta、canonical、OG、schema。
- 给内容页增加“直接回答、适用场景、步骤、误区、下一步、来源”的可选结构。
- 给核心页面增加内链策略。
- 给当前项目建立 page inventory。
```

不要做：

```text
- 把 seo.cn 的 docs 目录复制到当前项目。
- 把 seo.cn 的文章直接改名变成目标网站文章。
- 把所有项目都变成 SEO 教程站。
- 把 seo.cn 的 llms.txt 直接复制到当前项目。
- 把 Astro/Starlight 作为默认迁移目标。
```

---

## 10. Codex 可直接使用的启动提示词

在 VSCode / Codex 中可直接使用：

```text
你现在在我的当前网站项目仓库中工作。当前项目才是目标网站。

请读取本项目中的：
1. website_agent_runtime_kb.md
2. google_seo_agent_runtime_kb.md
3. site_profile.md

同时把 https://github.com/Sun2080/seo 作为 SEO 方法参考仓库。注意：Sun2080/seo 是教学和方法来源，不是当前目标网站；不要复制 seo.cn 的文章正文、品牌、栏目、部署方式或站点事实。

工作流程：
1. 先识别当前项目的框架、路由、页面模板、内容目录、SEO 组件、sitemap、robots.txt、canonical、noindex、结构化数据、图片处理、构建命令。
2. 补全或更新 site_profile.md 的“当前目标项目档案”。未知项写 unknown 或 needs_human_input，不要猜。
3. 读取 Sun2080/seo 的 SEO_PLAYBOOK_FOR_AGENTS.md；必要时再读 public/llms.txt 和相关 docs。只迁移方法，不复制内容。
4. 建立当前项目的重要页面或模板清单，标注页面类型、用户意图、是否可索引、主要问题和优先级。
5. 按用户意图、内容质量、内链结构、技术可索引性、结构化数据、性能体验六类审计。
6. 能安全修改的直接实现；涉及业务事实、客户案例、流量数据、排名、隐私条款、robots、canonical、URL 大改的事项列为需人工确认。
7. 修改时保持当前项目代码风格，不做无关重构，不强行套固定模板。
8. 修改后运行项目已有的 build、lint、typecheck、test 或链接检查。无法运行时说明原因。
9. 最后输出：审计摘要、改动文件、每项改动解决的问题、验证结果、引用来源、仍需人工补充的数据或经验信号。
```

---

## 11. 低 token 模式

如果上下文有限，agent 只保留以下规则：

```text
- 当前 VSCode 工作区是目标网站；Sun2080/seo 只是 SEO 方法参考。
- 先读当前项目，再参考 Sun2080/seo。
- 迁移方法，不复制 seo.cn 正文、品牌、栏目、部署和站点事实。
- 先补全当前项目档案：业务、用户、技术栈、页面类型、SEO 状态、禁用项。
- 审计六类：用户意图、内容质量、内链结构、技术可索引性、结构化数据、性能体验。
- 优先修 P0：状态码、robots、noindex、canonical、核心内容不可见、sitemap、重要页面孤立。
- 不编造流量、排名、案例、客户、截图、经验或 Search Console 数据。
- 不擅自改 robots、canonical、URL 结构、法律页和隐私相关内容。
- 交付必须说明改了什么、为什么改、验证结果、待人工确认项。
```

---

## 12. Agent 输出格式

每次任务结束，默认输出：

```md
## 结果摘要

## 已识别的当前项目信息
- framework:
- routes:
- seo setup:
- content source:

## 本次改动
| 文件 | 改动 | 解决的问题 |
|---|---|---|

## SEO / 网站质量影响

## 验证结果
- build:
- lint:
- typecheck:
- test:
- manual checks:

## 需要人工确认

## 参考来源
```

如果只做审计，不改代码，则输出：

```md
## 审计摘要

## 页面清单
| URL/路由 | 页面类型 | 用户意图 | 是否可索引 | 问题 | 优先级 |

## 问题详情
| 优先级 | 位置 | 问题 | 原因 | 建议 | 参考 |

## 建议执行顺序

## 需要人工提供的数据
```

---

## 13. 当前项目专用规则的写法

当 agent 在具体项目中补全本文件时，应该写“原则 + 项目事实”，不要写死模板。

好写法：

```md
服务页应优先说明服务范围、交付结果、流程、案例和联系路径。模块顺序可根据页面目标调整。
```

坏写法：

```md
所有服务页必须使用 Hero + 3 列 Features + 6 个 FAQ + 底部 CTA。
```

好写法：

```md
中文页面默认清楚、具体、可信。避免夸张承诺和机械英文营销腔。
```

坏写法：

```md
所有页面必须使用同一句 CTA 文案。
```

好写法：

```md
重要事实必须来自项目资料、官方文档或权威来源。没有资料时标记为需人工确认。
```

坏写法：

```md
为了文案完整，可以补充合理的客户案例。
```

---

## 14. 常见错误

### 错误 1：把 `Sun2080/seo` 当成当前项目

错误表现：

```text
把 SEO.CN 的栏目、文章、部署、站点元数据写入目标项目。
```

正确做法：

```text
只学习方法；当前项目的业务、用户、技术栈、内容结构必须从当前工作区识别。
```

### 错误 2：把 SEO 变成关键词堆叠

错误表现：

```text
为每个页面塞关键词、改标题，但没有解决用户问题。
```

正确做法：

```text
先判断页面意图，再写标题、正文、内链和 schema。
```

### 错误 3：复制教程站结构到商业网站

错误表现：

```text
给 SaaS 或服务网站强行加“基础篇、技术篇、算法追踪”。
```

正确做法：

```text
根据目标项目建立自己的页面类型：产品、方案、价格、案例、文档、博客、工具、关于等。
```

### 错误 4：编造经验信号

错误表现：

```text
写“我们测试发现”“客户提升 300%”“某客户案例”但项目没有资料。
```

正确做法：

```text
没有真实资料时，用公开来源或标记 needs_human_input。
```

### 错误 5：为了 SEO 大改 URL

错误表现：

```text
直接修改已有页面 slug，未处理 301、内链、canonical、sitemap。
```

正确做法：

```text
URL 改动属于高风险，先报告方案。必须同时处理重定向、内链、canonical 和 sitemap。
```

---

## 15. 可选：在当前项目建立自己的 agent 规则

如果目标项目长期由 agent 维护，建议新增或更新：

```text
AGENTS.md
.github/copilot-instructions.md
.cursor/rules/site.mdc
```

内容应包含：

```md
- 当前项目简介
- 技术栈
- 构建和测试命令
- 页面类型
- SEO 组件位置
- 内容规范
- 禁止事项
- 需要人工确认的事项
- 验收清单
```

不要把本文件原样膨胀成过长规则；应提炼成当前项目实际需要的规则。

---

## 16. 最终判断标准

一次合格的迁移，不是让目标网站像 `seo.cn`，而是让目标网站：

```text
- 更清楚地服务自己的用户；
- 更准确地表达自己的业务；
- 更容易被 Google 抓取、理解和展示；
- 更少出现技术 SEO 错误；
- 更少编造内容和低价值页面；
- 更容易由人和 agent 持续维护。
```

如果 agent 做完后只是多了关键词、套了模板、复制了 SEO.CN 内容，那么迁移失败。

如果 agent 做完后，当前项目的页面目标更清楚、信息结构更合理、技术 SEO 更稳、代码更好维护、事实更可信，那么迁移成功。

---

## 17. 来源与参考

- Reference repo: `https://github.com/Sun2080/seo`
- External agent playbook: `https://github.com/Sun2080/seo/blob/main/SEO_PLAYBOOK_FOR_AGENTS.md`
- Machine-facing repo rules: `https://github.com/Sun2080/seo/blob/main/AGENTS.md`
- Google Search Central: `https://developers.google.com/search/docs`
- web.dev Core Web Vitals: `https://web.dev/vitals/`

