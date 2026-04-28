# site_profile.md · 当前目标网站档案与 `Sun2080/seo` 方法迁移规则

> 适用场景：在 VSCode / Codex / 其它代码 agent 中开发任意网站项目时加载。
> 本文件不是 `seo.cn` 的站点档案；它是“当前目标网站”的档案模板和执行规则。
> `https://github.com/Sun2080/seo` 是 SEO 方法参考仓库，不是当前要优化的目标网站。
> Last reviewed: 2026-04-28

---

## 0. 定位和加载顺序

当前 agent 的任务：在当前工作区的网站项目中识别项目事实、建立站点档案，并把 `Sun2080/seo` 的 SEO 方法、质量标准和审计流程融入当前项目。迁移方法，不复制 `seo.cn` 的正文、品牌、导航、部署方式或站点结构。

加载顺序：

1. `website_agent_runtime_kb.md`：通用建站质量、信息架构、HTML、可访问性、性能、安全、维护。
2. `google_seo_agent_runtime_kb.md`：Google SEO、AI Overviews / AI Mode、内容质量、结构化数据、GSC、Spam Policies。
3. `site_profile.md`：当前项目事实、参考仓库边界、迁移流程和禁用项。本文件最后加载，可覆盖通用默认值。

---

## 1. 身份区分

参考仓库：

```yaml
reference_repo: https://github.com/Sun2080/seo
reference_role: SEO 方法来源 / 教学仓库 / 外部网站 agent 参考材料
reference_goal: 学习审计流程、内容质量、技术 SEO、内链、结构化数据、Google 来源优先级
not_reference_goal: 不把 seo.cn 当成当前项目，不复制 seo.cn 内容
```

目标项目：

```yaml
target_project: 当前 VSCode / Codex 工作区中的网站项目
target_role: 真正要开发、优化、写页面、改代码的网站
target_facts_source: 当前项目文件 + 用户提供信息 + 可验证外部资料
target_profile_file: site_profile.md
```

agent 必须先确认当前工作区事实，再做修改。不要根据 `Sun2080/seo` 猜当前项目。

---

## 2. 使用 `Sun2080/seo` 的边界

推荐读取顺序：

1. `SEO_PLAYBOOK_FOR_AGENTS.md`
2. `public/llms.txt`
3. `src/content/docs/basic/`
4. `src/content/docs/tech/`
5. `src/content/docs/content/`
6. `src/content/docs/ai/`
7. `src/content/docs/algo/`
8. `AGENTS.md`，只学编辑原则和质量门槛

可以迁移：

- 页面意图判断方法
- SEO 审计流程
- 内容质量检查清单
- 技术 SEO 检查顺序
- 内链和主题集群思想
- 结构化数据一致性原则
- AI 搜索表达原则
- Google 官方来源优先级
- 交付验收格式
- 不编造事实、不批量低价值页面、不堆关键词的红线

禁止迁移：

- `seo.cn` 文章正文、品牌定位、栏目结构、URL、站点名、schema 实体信息
- `seo.cn` 作者、案例、数据、截图、经验表述
- `seo.cn` robots / sitemap / llms.txt
- `seo.cn` 部署脚本和 Astro + Starlight 架构

授权提示：`Sun2080/seo` 内容采用 CC BY 4.0，代码采用 MIT。日常开发只迁移方法，通常不需要在目标网站前台署名；若直接转载可识别文字，应注明来源并链回。

---

## 3. 总原则

冲突时按顺序取舍：

1. 真实性与安全
2. 当前项目业务目标
3. 用户任务完成
4. 可访问性与可维护性
5. Google 可发现、可抓取、可理解
6. 性能体验
7. 视觉创意
8. SEO 增强项

当前项目优先：技术栈、路由、组件风格、品牌语气、业务事实以当前项目和用户资料为准。SEO 方法来自本知识库和参考仓库；Google 官方资料由本知识库集中定期校准，单个网站 agent 不为基础 SEO 临时外查。

不确定时：

- 能从项目文件确认：直接采用。
- 能从权威资料确认：引用后采用。
- 需要业务判断：列为需人工确认。
- 缺少数据：写 `unknown`、`needs_human_input`、占位或采集建议。
- 可能破坏线上流量：先报告风险，不擅自执行。
- 怀疑基础 SEO 规则过期：记录冲突点，回到本知识库集中更新。

---

## 4. 首次进入项目

先识别项目基本信息：

```text
package / lockfile / config
src / app / pages / routes / content / data / public
robots.txt / sitemap / feed / llms.txt
README / AGENTS / CLAUDE / cursor/copilot rules
SEO 组件、metadata、canonical、robots meta、schema、图片策略、analytics
build / dev / test / lint / typecheck 命令
```

建立页面和模板清单，至少覆盖：首页、产品/服务页、分类页、列表页、详情页、文章页、案例页、关于页、联系页、价格页、文档页、工具页、落地页、法律页。

页面清单格式：

```md
| 路由/URL | 页面类型 | 模板/组件 | 用户意图 | 是否可索引 | 主要风险 | 优先级 |
|---|---|---|---|---|---|---|
```

识别 SEO 入口：

```text
title / meta description / canonical / robots meta
Open Graph / Twitter Card
h1-h3 层级 / 内部链接 / 面包屑
sitemap / robots.txt / feed / llms.txt
结构化数据 / 图片 alt / 移动端布局
首屏核心内容是否在 HTML 中可见
```

---

## 5. 当前目标项目档案

这一章由 agent 在具体项目中补全。未知写 `unknown`，需人确认写 `needs_human_input`，不要猜。

```yaml
project:
  project_name: unknown
  site_name: unknown
  production_url: unknown
  repository_url: unknown
  business_type: unknown
  industry: unknown
  language: unknown
  target_region: unknown
  primary_search_engine: Google
  project_stage: unknown

reference:
  reference_repo: https://github.com/Sun2080/seo
  reference_usage: 学习 SEO 方法、审计流程、内容质量标准
  reference_copy_policy: 不复制正文；只迁移方法；直接引用文字时注明来源
  current_workspace_is_target_project: true
  seo_cn_is_target_project: false

business:
  primary_goal: unknown
  secondary_goals: [unknown]
  primary_conversion: unknown
  secondary_conversions: [unknown]

audience:
  primary_audience: unknown
  roles: [unknown]
  pain_points: [unknown]
  decision_factors: [unknown]
  objections: [unknown]

brand:
  voice: 清楚、具体、可信
  avoid: [夸张承诺, 空泛营销腔, 无来源数据, 机械翻译腔]
  visual_direction: unknown

tech:
  framework: unknown
  language: unknown
  package_manager: unknown
  runtime: unknown
  ui_library: unknown
  css_solution: unknown
  content_system: unknown
  cms: unknown
  hosting: unknown
  build_command: unknown
  dev_command: unknown
  test_command: unknown
  lint_command: unknown
  typecheck_command: unknown

seo:
  route_system: unknown
  homepage: unknown
  title_generation: unknown
  meta_description_generation: unknown
  canonical_generation: unknown
  robots_meta_policy: unknown
  robots_txt: unknown
  sitemap: unknown
  structured_data: unknown
  og_image: unknown
  breadcrumbs: unknown
  internal_search: unknown

content:
  content_types: [unknown]
  require_sources: unknown
  require_author: unknown
  require_last_updated: unknown
  require_experience_signal: unknown
  require_internal_links: unknown

facts_and_assets:
  approved_fact_sources: [当前项目文件, 用户提供资料, 官方文档, 权威行业来源]
  forbidden_fact_sources: [agent 自行编造, 无来源 SEO 博客, 未确认案例, 未确认流量/排名/收入]
  available_assets: unknown

legal:
  privacy_policy: unknown
  terms_of_service: unknown
  refund_policy: unknown
  cookie_policy: unknown
  regulated_topics: unknown
  claims_requiring_proof: [收益承诺, 排名承诺, 医疗/法律/金融建议, 客户案例, 安全认证, 合作伙伴关系]
```

---

## 6. 迁移和审计流程

执行顺序：

1. 读取当前项目结构。
2. 建立页面、模板、内容来源清单。
3. 找出 SEO 组件和元数据生成方式。
4. 再参考 `Sun2080/seo` 的方法。
5. 判断哪些方法适合当前项目。
6. 只修改与任务相关的文件。

六类审计：

1. 用户意图：页面是否明确帮助谁解决什么问题。
2. 内容质量：是否有真实信息、细节、来源、经验、限制。
3. 信息架构与内链：重要页面是否能从导航、Hub、相关页或 sitemap 抵达。
4. 技术可索引性：robots、noindex、canonical、JS、状态码、重定向是否阻断。
5. 结构化数据：schema 是否描述页面可见内容并匹配页面类型。
6. 性能与体验：移动端、首屏、图片、字体、第三方脚本、CLS、INP。

优先级：

- P0：核心页面 404/5xx、错误 noindex、robots 阻断、canonical 错、核心内容不可抓取/渲染、页面严重不可用、表单不可提交。
- P1：意图和标题/内容不匹配、缺核心业务信息、重要页面孤立、重复意图竞争、schema 不一致、移动端首屏不可读或 CTA 不可用。
- P2：description 缺失或重复、锚文本空泛、图片 alt 不完善、模块顺序影响理解、FAQ/对比/案例证据不足。
- P3：OG 图、schema 增强、llms.txt/feed、内容中心、专题页、术语页扩展。

---

## 7. 写页面和改内容

不要把目标网站写成 SEO 教程站。项目类型决定页面结构：

- SaaS：功能、场景、集成、价格、试用、文档。
- 电商：商品、规格、库存、价格、配送、评价、售后。
- 服务商：范围、案例、流程、交付、资质、联系方式。
- 工具站：任务完成、速度、准确性、说明、限制。
- 内容站：主题权威、作者、来源、内链、更新。
- 本地业务：位置、营业时间、区域、评价、电话、地图。

页面先回答：

```text
这个页面帮助谁？
用户此刻想完成什么？
用户最担心什么？
页面需要什么证据？
读完后合理下一步是什么？
```

内容标准：具体、真实、可验证、有边界、有下一步。`Sun2080/seo` 的“开头直接回答意图”不是固定模板，商业页可转成首屏清楚说明产品/服务是什么、为谁解决什么、下一步怎么做。

改文章或内容页：判断意图；检查过时、空泛、无来源、无经验、无下一步；保留 URL；加强答案、结构、证据、限制、内链；只有实质更新才更新 `lastUpdated`。

改技术 SEO：优先状态码、robots、noindex、canonical、sitemap、HTML 可见内容、schema 一致性、移动端、CWV。URL 大改、批量重定向、批量删除、robots/canonical 全局规则和第三方脚本需谨慎。

---

## 8. 禁止和需确认

禁止：

- 把 `Sun2080/seo` 当成当前项目。
- 复制 `seo.cn` 正文、品牌、栏目、部署和站点事实。
- 编造业务事实、案例、数据、客户评价。
- 擅自修改 robots.txt 核心规则。
- 擅自给重要页面加 noindex。
- 擅自改 URL 结构而不处理重定向。
- 删除重要页面。
- 强行套固定模板。
- 为 SEO 牺牲用户体验和安全。

需人工确认：

- robots.txt、canonical 策略、URL 结构。
- 删除、合并、重定向大量页面。
- 添加客户案例或评价。
- 声称排名、流量、收入、转化提升。
- 改隐私政策、条款、退款政策。
- 接入第三方跟踪脚本。

常见错误：把参考仓库当目标项目；SEO 变成关键词堆叠；复制教程站结构到商业网站；编造经验信号；为 SEO 大改 URL。

---

## 9. 可直接使用的启动提示词

```text
你现在在我的当前网站项目仓库中工作。当前项目才是目标网站。
请读取 website_agent_runtime_kb.md、google_seo_agent_runtime_kb.md、site_profile.md。
把 https://github.com/Sun2080/seo 作为 SEO 方法参考仓库。
不要为基础 SEO 临时搜索资料；这些知识由共享知识库集中维护。

注意：Sun2080/seo 是教学和方法来源，不是当前目标网站；不要复制 seo.cn 的文章正文、品牌、栏目、部署方式或站点事实。

请先识别当前项目的框架、路由、页面模板、内容目录、SEO 组件、sitemap、robots.txt、canonical、noindex、结构化数据、图片处理和构建命令；补全 site_profile.md 的当前项目档案；建立页面或模板清单；按用户意图、内容质量、内链结构、技术可索引性、结构化数据、性能体验六类审计。

能安全修改的直接实现；涉及业务事实、客户案例、流量数据、排名、隐私条款、robots、canonical、URL 大改的事项列为需人工确认。
修改后运行已有 build、lint、typecheck、test 或链接检查。
最后输出审计摘要、改动文件、解决的问题、验证结果、引用来源和仍需补充的数据。
```

低 token 版：

```text
当前工作区是目标网站；Sun2080/seo 只是 SEO 方法参考。
先读当前项目，再参考方法。迁移方法，不复制 seo.cn 内容、品牌、栏目、部署和事实。
先补全业务、用户、技术栈、页面类型、SEO 状态和禁用项。
审计六类：意图、内容、内链、技术可索引性、schema、体验。
优先修 P0：状态码、robots、noindex、canonical、核心内容不可见、sitemap、重要页面孤立。
不编造流量、排名、案例、客户、截图、经验或 GSC 数据。
不擅自改 robots、canonical、URL、法律页和隐私内容。
交付说明改了什么、为什么、验证结果和待确认项。
```

---

## 10. 输出格式

默认输出：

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
- build/lint/typecheck/test:
- manual checks:

## 需要人工确认

## 参考来源
```

只审计不改：

```md
## 审计摘要

## 页面清单
| URL/路由 | 页面类型 | 用户意图 | 是否可索引 | 问题 | 优先级 |
|---|---|---|---|---|---|

## 问题详情
| 优先级 | 位置 | 问题 | 原因 | 建议 | 参考 |
|---|---|---|---|---|---|

## 建议执行顺序

## 需要人工提供的数据
```

---

## 11. 来源与参考

- Reference repo: `https://github.com/Sun2080/seo`
- External agent playbook: `https://github.com/Sun2080/seo/blob/main/SEO_PLAYBOOK_FOR_AGENTS.md`
- Machine-facing repo rules: `https://github.com/Sun2080/seo/blob/main/AGENTS.md`
- Google Search Central: `https://developers.google.com/search/docs`
- web.dev Core Web Vitals: `https://web.dev/articles/vitals`
