# seo.md

版本：2026-04-28
职责：SEO 事实、红线、诊断流程。覆盖 Google Search、AI features、抓取索引、内容质量、结构化数据、GSC、Spam Policies、算法更新。
不负责：通用建站 UI 规则、具体网站业务事实、外部 agent 启动提示词、交付模板。

---

## 0. 使用边界

网站 agent 默认按本文判断基础 SEO，不临时搜索 Google 文档或行业资料。

允许外查：

- 用户明确要求最新资料。
- 需要当前站点数据：GSC、Analytics、日志、源码、sitemap、robots、SERP。
- 涉及法律、第三方平台政策、行业专门规则。
- 本文与项目事实冲突，且需要确认冲突来源。

怀疑本文过期：记录冲突点、链接、日期，回到本知识库集中更新。

维护本文时的权威顺序：

1. Google Search Central 文档
2. Google Search Central Blog
3. Google Search Status Dashboard
4. web.dev / Chrome 性能资料
5. 当前站点一手数据
6. 可靠行业媒体和工具方研究
7. 个人经验和社区讨论，仅辅助

---

## 1. 核心模型

Google Search 流程：发现 URL → 抓取 → 渲染 → 索引 → 展示。

排查顺序也按这个流程。不要一上来只改标题、关键词或字数。

页面最低要求：

- 可发现：HTML 内链、导航、主题入口、sitemap 或外部链接能发现 URL。
- 可抓取：Googlebot 不被 robots、CDN、防火墙、登录、错误状态码、JS 阻断。
- 可索引/理解：返回 200，有可索引文本，title、H1、正文、canonical、schema、内链语义一致。
- 有帮助：直接解决用户任务，有步骤、判断、经验、证据、数据、示例或结论。

Google 不保证抓取、索引、排名、AI Overview 或 Discover 展示。不要承诺。

---

## 2. AI Features

截至 2026-04-28：AI Overviews / AI Mode 没有额外 SEO 要求，也没有专用捷径。基础 SEO 仍适用。

必须知道：

- 支持链接通常需要页面可发现、可抓取、可索引，并允许 Search snippet 展示。
- 没有 AI 专用 schema、AI meta、AI sitemap。
- `llms.txt` 可给部分 AI 工具参考，不是 Google Search 必要文件。
- AI Mode / AI Overviews 可能 query fan-out；页面应覆盖主问题、子问题、比较、例外、限制、步骤、FAQ。
- GSC 中 AI 功能流量通常进入 Web search type。
- `noindex` 阻止进入搜索结果。
- `nosnippet`、`data-nosnippet`、`max-snippet` 会限制 Search 与 AI 功能预览。
- `Google-Extended` 与 Search 展示不是一回事。

---

## 3. 内容质量

People-first 判断：

- 有明确受众和主任务。
- 开头回答核心问题。
- 读者看完能做决定、执行步骤或理解限制。
- 有第一手经验、专业深度或可信来源。
- 标题、正文、结论一致。
- 读者不需要立刻回 Google 搜同一问题。

E-E-A-T 用作质量自查，不是单一排名分数。Trust 最重要。

- Who：谁写/审，是否需作者、组织、资质。
- How：内容来自实测、访谈、公开资料、数据分析、AI 辅助还是项目经验。
- Why：帮助用户，还是只为排名。

红线：

- 不编造实测、截图、案例、客户、作者经验、流量、排名、收益。
- 不只改年份或发布日期。
- 不批量发布低原创相似页面。
- 不按关键词列表机械扩写。
- 不写与网站主题无关的流量内容。

---

## 4. 搜索意图和页面结构

关键词是意图入口，不是密度任务。

流程：

1. 判断任务：学习、比较、购买、排错、找工具、找定义。
2. 判断页面类型：教程、产品、服务、案例、工具、文档、清单、对比。
3. 确定主问题和 3-8 个子问题。
4. 用自然语言覆盖同义表达。
5. 检查站内是否已有同意图页面。

页面标准：

- title：主题 + 独特价值，不堆词，不多页重复。
- H1：页面主标题，与 title 同意即可。
- description：自然摘要，写给用户。
- 开头 1-3 段回答核心问题。
- H2/H3 按用户问题组织。
- 正文包含定义、步骤、判断标准、限制、例子、FAQ、下一步。
- 关键事实有来源。
- 商业页给真实价格、范围、交付物、退款/售后边界。
- 旧文实质更新才更新日期；同时更新事实、截图、链接、结论和 schema。

---

## 5. 内链

推荐结构：Hub → Cluster → Conversion / Reference。

规则：

- Hub 链核心 Cluster。
- Cluster 回链 Hub。
- Cluster 之间上下文互链。
- 锚文本说明目标页价值。
- 新内容发布时，从至少 2 个相关旧页面加入口。
- 重要页面不要只靠 sitemap 被发现。
- 孤立页面补进导航、Hub、相关文章或 sitemap。
- 不堆无关“相关阅读”。

---

## 6. 抓取和索引

排查顺序：

1. URL 是否存在并返回 200。
2. 是否被 robots.txt 阻止抓取。
3. 是否有 `noindex`。
4. canonical 是否指向别处。
5. 是否有可索引文本。
6. 核心内容是否依赖登录、地区、cookie、交互或 JS。
7. 是否有内链入口。
8. sitemap 是否包含需要索引的 URL。
9. GSC URL Inspection 状态。

关键规则：

- robots.txt 控制抓取，不可靠阻止索引。
- 要移除索引，用 `noindex` 或访问控制。
- `noindex` 必须让 Googlebot 能抓取到才生效。
- 不阻止 Googlebot 抓取关键 CSS/JS。
- 链接用真实 `<a href>`。
- 初始 HTML / SSR 尽量包含核心标题、正文、主要链接。
- 交互后才出现的内容不承载核心 SEO 信息。

Googlebot 文件大小：

- 截至 2026-04-28，Googlebot 为 Google Search 抓取支持文件类型时，抓取每个文件前 2MB；PDF 为前 64MB。
- CSS/JS 分别抓取，不计入父 HTML 的 2MB，但每个资源本身也受限制。
- 文件大小按未压缩数据判断。
- 关键元素尽早出现：title、meta、canonical、主内容、主要内链、结构化数据。

---

## 7. Canonical / Sitemap / Robots / 状态码

Canonical：

- 每个可索引页面指向首选 URL。
- canonical 目标应 200、可索引、有内容。
- 不要全站 canonical 到首页。
- 多语言/多地区不要用 canonical 混掉不同语言意图。
- 分页、筛选、排序、标签页判断是否有独立搜索价值。

Sitemap：

- 放希望索引的重要 canonical URL。
- 不放 noindex、重定向、404、参数噪声页面。
- 大站按类型拆分。
- sitemap 是发现辅助，不保证索引。

Robots：

- 不轻易改 robots.txt。
- 不阻断核心页面、CSS、JS、关键图片。
- 不用 robots 隐藏敏感信息。
- 移除索引不要只 robots block。

状态码：200 正常；301/308 永久迁移；302/307 临时；404/410 不存在；5xx 服务器问题；软 404 是返回 200 但内容无价值或缺失。

---

## 8. 结构化数据 / 媒体 / 页面体验

Schema：

- 优先 JSON-LD。
- 只标记页面可见、真实、相关内容。
- 使用 Google 支持的富结果类型。
- 不标记虚假评价、不可见 FAQ、无关实体、过期信息。
- 图片 URL 可抓取、可索引。
- 用 Rich Results Test、Schema Markup Validator、GSC 验证。

常见类型：`Article` / `TechArticle`、`BreadcrumbList`、`FAQPage`、`Product`、`Organization` / `WebSite`、`Person`、`VideoObject`、`SoftwareApplication`。

图片/视频：

- 重要图片用 `<img>` 或 `<picture>`。
- 文件名、alt、caption、上下文说明意义。
- 设置尺寸，压缩，响应式资源。
- 关键图片可允许 `max-image-preview:large`。
- 教学视频配文字摘要或步骤；真实可见视频可用 `VideoObject`。

CWV：关注真实用户 75 分位。LCP ≤ 2.5s，INP ≤ 200ms，CLS ≤ 0.1。性能不能替代内容质量，也不能成为删除必要内容的理由。

---

## 9. Spam Policies / AI 内容

P0/P1 风险：

- scaled content abuse
- site reputation abuse
- expired domain abuse
- doorway pages
- link spam
- cloaking / sneaky redirects
- hidden text / keyword stuffing
- scraped content
- machine-generated traffic
- misleading functionality
- back button hijacking
- thin affiliate

处理：停止生成；合并、重写、删除、noindex 或停止发布；列历史问题清单；不建议灰色短测。

AI 内容：

- Google 不按“是否 AI 生成”一刀切，判断是否有帮助、可靠、原创、为用户服务。
- AI 可辅助研究、提纲、初稿、代码示例、翻译、检查遗漏。
- 必须人工编辑、核查来源、补项目事实和经验。
- 禁止批量无审查发布、编造经验、隐瞒不确定性、旧资料包装成最新事实。

---

## 10. GSC 和算法更新

流量下降诊断：

1. 定日期、幅度、页面、查询、国家、设备。
2. 判断 clicks、impressions、CTR、position 哪个变。
3. 对照 Google 更新、站点发布、迁移、模板改动。
4. 查技术：noindex、robots、canonical、状态码、渲染、sitemap。
5. 查内容：过期、意图不匹配、竞争内容更好、标题摘要异常。
6. 查需求：Google Trends、季节性、品牌热度。
7. rollout 期间不大规模改动。
8. 输出诊断，不急于一次改全站。

截至 2026-04-28，时间以 Google Search Status Dashboard 的 US/Pacific 为准：

- March 2026 spam update：2026-03-24 开始，2026-03-25 完成。
- March 2026 core update：2026-03-27 开始，2026-04-08 完成。
- February 2026 Discover update：2026-02-05 开始，2026-02-27 完成，美国英语用户先行。
- Googlebot 2MB 抓取说明：官方文档 2026-02-03 更新，2026-03-31 Blog 进一步解释。

Core update：不是站点惩罚。完成后至少观察 7 天，结合 GSC 判断。不要找“一个修复按钮”，审视内容质量、意图匹配、体验和信任。

---

## 11. SEO 工作流

新内容：

1. 确认属于站点主题。
2. 查站内同意图页面。
3. 明确意图和页面类型。
4. 收集权威来源和一手经验。
5. 写 title、description、H1、直接答案。
6. 写定义、步骤、判断、例子、误区、FAQ、下一步。
7. 加至少 2 条自然内链。
8. 加来源、更新时间、schema、canonical、sitemap。
9. 运行构建或链接检查。

内容重写：

1. 用 GSC 找下降页面、查询、国家、设备。
2. 判断下降类型：需求、排名、CTR、索引、技术。
3. 对照 SERP 和用户意图。
4. 找缺口：答案、时效、步骤、证据、经验、标题、内链。
5. 保留 URL，除非必须迁移。
6. 实质更新，不只改日期。
7. 更新 title、description、H1、FAQ、schema、内链。
8. 记录原因，观察 2-6 周。

技术审计：

- P0：核心页面不可访问、误 noindex、robots 阻断、canonical 错、大量 5xx、sitemap 大量无效、迁移缺 301、核心内容无法渲染/索引、schema 严重误导、Spam Policies。
- P1：标题/描述重复、多页面争同一意图、重要页面孤立、内容薄弱/过期、移动端不可用、CWV 差、图片缺上下文/alt、schema 缺字段、锚文本含糊。
- P2：FAQ 可读性、图片压缩、面包屑、作者页和 Person schema、更新记录、主题 Hub、术语表、参考页、工具页。

---

## 12. 中央更新

本文件是共享 SEO 运行时知识，不是单站点临时查询清单。

更新节奏：

- 固定：每月一次，建议每月第一个周一。
- 事件触发：Google Core/Spam update 开始或完成；Search Central 更新 AI features、Spam Policies、Googlebot、robots、结构化数据、Search Console、Core Web Vitals。
- 不建议周更：基础变化不高，易产生无意义 diff 和上下文噪音。

更新任务：

1. 检查 Google Search Central 文档、Blog、Status Dashboard、web.dev。
2. 只更新影响 agent 决策的内容。
3. 保留“问题 → 影响 → 行动 → 验证”表达。
4. 更新 `版本` 日期，提交信息写来源和影响范围。
5. 无实质变化则只记录检查完成，不改正文。
