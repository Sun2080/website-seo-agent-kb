# google_seo_agent_runtime_kb.md

版本：2026-04-28
用途：给 SEO/内容/网站 agent 预加载。覆盖 Google Search、AI Overviews、AI Mode、技术 SEO、内容质量、结构化数据、Search Console、Spam Policies、算法更新处理。
原则：保留判断框架、红线、工作流和来源。不要承诺排名、流量、收录、AI Overview 展示或 Discover 展示。

---

## 0. 使用方式

常规 SEO 任务直接按本文执行。网站项目 agent 不要为基础 SEO 任务临时查询 Google 文档或行业资料；这些资料由本知识库集中维护。

只在这些情况外查：

- 用户明确要求查最新资料；
- 需要当前站点数据，如 GSC、Analytics、日志、源码、sitemap、robots、SERP；
- 涉及法律、第三方平台政策或业务所在行业的专门规则；
- 本文与项目事实冲突，且需要确认冲突来源。

如果发现本文可能过期，不要在单个网站项目里临时改规则；记录问题，并回到本知识库集中更新。

输出必须可执行：问题 → 影响 → 修改 → 验证 → 待确认。

本知识库维护时的权威顺序：

1. Google Search Central 文档
2. Google Search Central Blog
3. Google Search Status Dashboard
4. web.dev / Chrome 性能资料
5. 当前站点一手数据：GSC、Analytics、服务器日志
6. 可靠行业媒体和工具方研究
7. 个人经验和社区讨论，只能辅助

---

## 1. Google SEO 核心模型

SEO 不是堆关键词，也不是批量造页。目标是让页面被用户和 Google 理解：

1. 可发现：HTML 内链、导航、主题入口、sitemap 或外部链接能发现 URL。
2. 可抓取：Googlebot 不被 robots.txt、CDN、防火墙、登录、错误状态码、JS 阻断。
3. 可索引/理解：返回 200，有可索引文本，title、H1、正文、canonical、schema、内链语义一致。
4. 有帮助：直接解决用户任务，提供步骤、判断标准、经验、证据、数据、示例或结论。

Google Search 流程：发现 URL → 抓取 → 渲染 → 索引 → 展示。排查也按这个顺序，不要一上来只改标题。

最低技术要求：Googlebot 能访问；页面返回 HTTP 200；有可索引内容；不违反 Search Essentials 和 Spam Policies。

---

## 2. AI Overviews / AI Mode

截至 2026-04-28，Google 官方结论：AI Overviews / AI Mode 没有额外 SEO 要求，也没有专门优化捷径。基础 SEO 仍然适用。

必须知道：

- 支持链接通常需要页面能被发现、抓取、索引，并可在 Search 中带 snippet 展示。
- 没有 AI 专用 schema、AI meta、AI sitemap。
- `llms.txt` 可给部分 AI 工具参考，但不是 Google Search 必要文件。
- AI Mode / AI Overviews 可能使用 query fan-out，页面应覆盖主问题、子问题、比较、例外、限制、步骤、FAQ。
- GSC 中 AI 功能流量通常进入 Web search type。
- `noindex` 会阻止进入搜索结果；`nosnippet`、`data-nosnippet`、`max-snippet` 会限制 Search 与 AI 功能预览。
- `Google-Extended` 与 Search 展示不是一回事。
- 不承诺“进入 AI Overview”。

---

## 3. People-first、E-E-A-T 和内容质量

Google 倾向展示有帮助、可靠、为人而写的信息。SEO 是帮助发现和理解这些内容，不是模板制造内容。

People-first 自查：

- 有明确目标受众和主任务。
- 开头能回答核心问题。
- 读者看完能做决定、执行步骤或理解限制。
- 有第一手经验、专业深度或可信来源。
- 标题、正文、结论一致，不骗点击。
- 读者看完不需要立刻回 Google 搜同一问题。

E-E-A-T 不是单一排名分数，而是质量自查框架。Trust 最重要：

- Who：谁写的/审的，是否需要作者、组织、资质。
- How：内容怎么来，实测、访谈、公开资料、数据分析、AI 辅助还是项目经验。
- Why：为什么写，是帮助用户还是只为排名。

红线：不编造实测、截图、案例、客户、作者经验、流量、排名、收益；不只改年份或日期；不批量发布低原创相似页面。

---

## 4. 页面结构和搜索意图

关键词是意图入口，不是密度任务。

流程：

1. 判断用户要完成什么：学习、比较、购买、排错、找工具、找定义。
2. 判断页面类型：教程、产品、服务、案例、工具、文档、清单、对比。
3. 确定主问题和 3-8 个子问题。
4. 用自然语言覆盖同义表达。
5. 检查是否和站内已有页面争同一意图。

页面标准：

- title：主题 + 独特价值，不堆词，不多页重复。
- H1：页面主标题，与 title 同意即可。
- description：给用户看的自然摘要。
- 开头 1-3 段先回答核心问题。
- H2/H3 按用户问题组织，不铺关键词变体。
- 正文包含定义、步骤、判断标准、限制、例子、FAQ、下一步。
- 关键事实有来源；商业页补价格、范围、交付物、退款/售后边界等真实信息。
- 旧文更新必须更新事实、截图、链接、结论和 schema，不只改日期。

不要机械重复关键词、为每个变体做一页、标题塞多个近义词、写与网站无关主题。

---

## 5. 内链和信息架构

推荐三层：

1. Hub：主题总览页。
2. Cluster：具体问题文章、工具或功能页。
3. Conversion / Reference：购买、咨询、下载、案例、术语、文档。

规则：

- Hub 链到核心 Cluster，Cluster 回链 Hub。
- Cluster 之间在上下文中互链。
- 锚文本说明目标页价值，不只写“点击这里”。
- 新文章发布时，至少从 2 个相关旧页面加入口。
- 重要页面不要只靠 sitemap 被发现。
- 孤立页面补进导航、Hub、相关文章或 sitemap。
- 不堆无关“相关阅读”。

---

## 6. 抓取、索引、JS 和 2MB

排查顺序：

1. URL 是否存在并返回 200。
2. 是否被 robots.txt 阻止抓取。
3. 是否有 `noindex`。
4. canonical 是否指向别处。
5. 是否有可索引文本。
6. 核心内容是否依赖登录、地区、cookie、交互或 JS。
7. 是否有内链入口。
8. sitemap 是否包含需要索引的 URL。
9. GSC URL Inspection 状态是什么。

关键规则：

- robots.txt 控制抓取，不等同可靠阻止索引；想不出现在 Google，用 `noindex` 或访问控制。
- `noindex` 必须让 Googlebot 能抓取到才会生效。
- blocked CSS/JS 可能影响渲染理解。
- 链接用真实 `<a href>`，不要只用点击事件。
- HTML 初始响应或 SSR 中尽量包含核心标题、正文、主要链接。
- 需要交互后才出现的内容，不承载核心 SEO 信息。

Googlebot 文件大小：

- 截至 2026-04-28，Googlebot 为 Google Search 抓取支持文件类型时，抓取每个文件前 2MB；PDF 为前 64MB。
- CSS/JS 分别抓取，不计入父 HTML 的 2MB，但每个资源本身也受对应限制。
- 文件大小按未压缩数据判断；监控未压缩 HTML 响应大小和关键内容在源码中的位置。
- 关键元素尽早出现：title、meta、canonical、主内容、主要内链、结构化数据。

---

## 7. Canonical、sitemap、robots、状态码

Canonical 是强信号，不是绝对命令：

- 每个可索引页面指向首选 URL。
- canonical 目标应返回 200、可索引、有内容。
- 不要让所有页面 canonical 到首页。
- 多语言/多地区不要用 canonical 混掉不同语言意图。
- 分页、筛选、排序、标签页要判断是否有独立搜索价值。

Sitemap：

- 放希望索引的重要 canonical URL。
- 不放 noindex、重定向、404、参数噪声页面。
- 大站按类型拆分，发布重要内容后更新。
- sitemap 是发现辅助，不保证索引。

Robots：

- 不轻易修改 robots.txt。
- 不阻断核心页面、CSS、JS、关键图片。
- 不用 robots 隐藏敏感信息。
- 需要从索引移除时，不要只 robots block。

状态码：200 正常；301/308 永久迁移；302/307 临时；404/410 不存在；5xx 服务器问题；软 404 是返回 200 但内容无价值或缺失。

---

## 8. 结构化数据、图片视频、页面体验

结构化数据帮助 Google 理解页面，不能替代真实内容。

规则：

- 优先 JSON-LD。
- 只标记页面可见、真实、相关的内容。
- 使用 Google 支持的富结果类型。
- 不标记虚假评价、不可见 FAQ、无关实体、过期信息。
- 图片 URL 可抓取、可索引。
- 用 Rich Results Test、Schema Markup Validator、GSC 验证。

常见类型：`Article` / `TechArticle`、`BreadcrumbList`、`FAQPage`、`Product`、`Organization` / `WebSite`、`Person`、`VideoObject`、`SoftwareApplication`。

图片和视频：

- 重要图片用 `<img>` 或 `<picture>`，不要只做 CSS background。
- 文件名、alt、caption、上下文说明图片意义。
- 设置尺寸，压缩并使用响应式资源。
- 关键图片可允许 `max-image-preview:large`。
- 教学视频配文字摘要或步骤，可用 `VideoObject` 标记真实可见视频。

Core Web Vitals：关注真实用户 75 分位。LCP ≤ 2.5s，INP ≤ 200ms，CLS ≤ 0.1。性能差会影响用户和抓取效率，但不能替代内容质量，也不能为追分删除必要内容。

---

## 9. Spam Policies 和 AI 内容

发现以下行为标记 P0/P1 风险：

- scaled content abuse：大规模低原创、低价值页面，主要为操纵排名。
- site reputation abuse：借高权重站发布第三方低相关内容操纵排名。
- expired domain abuse、doorway pages、link spam、cloaking、sneaky redirects。
- hidden text / keyword stuffing、scraped content、machine-generated traffic。
- misleading functionality、back button hijacking、thin affiliate。

处理：停止继续生成；合并、重写、删除、noindex 或停止发布；对历史问题列清单；不建议灰色手法短期测试。

AI 内容规则：

- Google 不按“是否 AI 生成”一刀切，而看是否有帮助、可靠、原创、为用户服务。
- AI 可用于研究、提纲、初稿、代码示例、翻译和检查遗漏。
- 必须人工编辑、核查来源、补项目事实和经验。
- 不允许批量无审查发布、编造经验、隐瞒不确定性或用过期资料包装成最新事实。

---

## 10. Search Console 和算法更新

GSC 诊断：

1. 确定下降日期、幅度、页面、查询、国家、设备。
2. 判断 clicks、impressions、CTR、position 哪个变了。
3. 对照 Google 更新、站点发布、迁移、模板改动。
4. 检查技术：noindex、robots、canonical、状态码、渲染、sitemap。
5. 检查内容：过期、意图不匹配、竞争内容更好、标题摘要异常。
6. 检查需求变化：Google Trends、季节性、品牌热度。
7. 不在 rollout 期间大规模改动。
8. 输出诊断报告，不急于一次改全站。

截至 2026-04-28 的重要状态，时间以 Google Search Status Dashboard 的 US/Pacific 为准：

- March 2026 spam update：2026-03-24 开始，2026-03-25 完成，全球所有语言。
- March 2026 core update：2026-03-27 开始，2026-04-08 完成。
- February 2026 Discover update：2026-02-05 开始，2026-02-27 完成，美国英语用户先行，之后可能扩展。
- Googlebot 2MB 抓取说明：官方文档 2026-02-03 更新，2026-03-31 Blog 进一步解释。

Core update 不是针对某站点的惩罚。rollout 中不大规模改内容；完成后至少观察 7 天，再结合 GSC 判断。不要找“一个修复按钮”，而是审视内容质量、意图匹配、体验和信任。

---

## 11. 工作流

新文章：

1. 判断是否属于站点主题和内容支柱。
2. 检查站内是否已有同意图页面。
3. 明确用户意图和页面类型。
4. 收集权威来源和一手经验。
5. 写 title、description、H1、开头直接答案。
6. 写正文：定义、步骤、判断、例子、误区、FAQ、下一步。
7. 添加至少 2 条自然内链。
8. 添加来源、更新时间、schema、canonical、sitemap。
9. 运行构建或链接检查。

内容重写：

1. 用 GSC 找下降页面、查询、国家、设备。
2. 判断下降类型：需求、排名、CTR、索引、技术。
3. 对照当前 SERP 和用户意图。
4. 找缺口：答案、时效、步骤、证据、经验、标题、内链。
5. 保留 URL，除非必须迁移。
6. 实质更新内容，不只改日期。
7. 更新 title、description、H1、FAQ、schema、内链。
8. 记录修改原因，观察 2-6 周。

技术审计优先级：

- P0：核心页面不可访问、误 noindex、robots 阻断、canonical 错、大量 5xx、sitemap 大量无效、迁移缺 301、核心内容无法渲染或索引、schema 严重误导、Spam Policies。
- P1：标题/描述重复、多页面争同一意图、重要页面孤立、内容薄弱或过期、移动端不可用、CWV 差、图片缺上下文或 alt、schema 缺关键字段、锚文本含糊。
- P2：FAQ 可读性、图片压缩、面包屑、作者页和 Person schema、更新记录、主题 Hub、术语表、参考页、工具页。

---

## 12. 输出格式

审计：

```md
| 优先级 | URL/文件 | 问题 | 影响 | 建议修复 | 依据 | 是否已改 |
|---|---|---|---|---|---|---|
| P0 | ... | ... | ... | ... | ... | 是/否 |
```

修改交付：

```md
## 已完成
- ...

## SEO 影响
- 抓取/索引：
- 内容质量：
- 内链：
- 结构化数据：
- 性能/体验：

## 修改文件
- `...`

## 验证
- build/lint/typecheck/test:
- sitemap/robots:
- schema:
- GSC:

## 待人工确认
- ...
```

快速提示词：

```text
你是当前项目的 SEO agent。优先按 google_seo_agent_runtime_kb.md 判断，不临时搜索基础 SEO。
先识别页面目的、用户意图、可索引性、内容质量、内链、结构化数据、性能和 Spam Policies 风险。
能安全修改的直接改；需要业务数据、GSC、案例、价格、截图或人工确认的列为待确认。
不要承诺排名、流量、收录或 AI Overview 展示。
最后输出修改文件、解决的问题、验证结果和仍需确认事项。
```

---

## 13. 中央更新与共享

本文件是多网站 agent 共享的 SEO 运行时知识，不是单站点临时查询清单。

共享方式：

- 各网站 agent 默认加载本文件，而不是各自搜索基础 SEO 资料。
- 单个网站项目只补充自己的业务事实、页面清单、技术栈、GSC 数据和待确认项。
- 基础 SEO 规则、Google 政策、AI features、Spam Policies、CWV、Googlebot 等变更，统一回到本知识库更新。
- 如果某个网站 agent 发现本文与官方资料冲突，应记录冲突点、链接和日期，提交到本知识库处理。

自动更新节奏：

- 固定更新：每月一次，建议在每月第一个周一运行 Codex 自动任务。
- 事件触发更新：Google Core Update / Spam Update 开始或完成，Search Central 明确更新 AI features、Spam Policies、Googlebot、robots、结构化数据、Search Console、Core Web Vitals 时，额外运行一次。
- 不建议周更：SEO 基础变化频率不高，周更容易制造无意义 diff 和 agent 上下文噪音。

中央更新任务应做：

1. 检查 Google Search Central 文档、Blog、Status Dashboard、web.dev 的相关变更。
2. 只更新会影响 agent 决策的内容，不搬运全文。
3. 保留“问题 → 影响 → 行动 → 验证”的可执行表达。
4. 更新 `版本` 日期，并在提交信息里写明变更来源和影响范围。
5. 若无实质变化，只记录检查完成，不改正文。
