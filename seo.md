# seo.md

版本：2026-12-23（重点复核 Googlebot、结构化数据、AI 搜索和数据诊断；其他基础原则延续原版）
职责：Google 搜索流量知识。提供 SEO 事实、红线、诊断流程。
不负责：通用 UI、项目事实、广告布局、执行提示词。

---

## 0. 使用边界

稳定基础知识优先使用本文；涉及当前功能、限制、政策、变更或事实判断时查最新官方原文，不把旧知识库当成实时事实。

需要外查：用户要求最新；需要 GSC/Analytics/日志/SERP/源码；涉及法律、平台政策、具体技术限制；本文与项目事实冲突。无真实站点数据时写 unknown，不猜搜索量、排名或流量。

怀疑本文过期：记录冲突点、链接、日期，回到本仓库集中更新。

维护本文时的权威顺序：

1. Google Search Central 文档
2. Google Search Central Blog
3. Google Search Status Dashboard
4. web.dev / Chrome 性能资料
5. 当前站点一手数据
6. 可靠行业媒体和工具方研究

---

## 1. 核心模型

Google Search 流程：发现 URL → 抓取 → 渲染 → 索引 → 展示。

页面最低要求：

- 可发现：HTML 内链、导航、主题入口、sitemap 或外部链接能发现 URL。
- 可抓取：Googlebot 不被 robots、CDN、防火墙、登录、错误状态码、JS 阻断。
- 可索引/理解：返回 200，有可索引文本，title、H1、正文、canonical、schema、内链语义一致。
- 有帮助：解决用户任务，有步骤、判断、经验、证据、数据、示例或结论。

Google 不保证抓取、索引、排名、AI Overview 或 Discover 展示。不要承诺。

---

## 2. 内容质量

People-first 判断：

- 有明确受众和主任务。
- 开头回答核心问题。
- 读者看完能做决定、执行步骤或理解限制。
- 有第一手经验、专业深度或可信来源。
- 标题、正文、结论一致。
- 读者不需要立刻回 Google 搜同一问题。

E-E-A-T 是质量自查，不是单一排名分数。Trust 最重要。

- Who：谁写/审，是否需作者、组织、资质。
- How：内容来自实测、访谈、公开资料、数据分析、AI 辅助还是项目经验。
- Why：帮助用户，还是只为排名或广告。

红线：

- 不编造实测、截图、案例、客户、作者经验、流量、排名、收益。
- 不只改年份或发布日期。
- 不批量发布低原创相似页面。
- 不按关键词列表机械扩写。
- 不写与网站主题无关的流量内容。
- 不做只为承载广告的低价值页面。

---

## 3. 搜索意图和页面结构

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

## 4. 内链

推荐结构：Hub → Cluster → Conversion / Reference。

- Hub 链核心 Cluster。
- Cluster 回链 Hub。
- Cluster 之间上下文互链。
- 锚文本说明目标页价值。
- 新内容发布时，从相关且适合的页面加自然入口；无硬性链接数量。
- 重要页面不要只靠 sitemap 被发现。
- 孤立页面补进导航、Hub、相关文章或 sitemap。
- 不堆无关“相关阅读”。

---

## 5. 抓取和索引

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

规则：

- robots.txt 控制抓取，不可靠阻止索引。
- 移除索引用 `noindex` 或访问控制。
- `noindex` 必须让 Googlebot 能抓取到才生效。
- 不阻止 Googlebot 抓取关键 CSS/JS。
- 链接用真实 `<a href>`。
- 初始 HTML / SSR 尽量包含核心标题、正文、主要链接。
- 交互后才出现的内容不承载核心 SEO 信息。

Googlebot 文件大小：

- Googlebot 用于 Google Search 时，常规资源上限为首 2 MB（包含 HTTP 响应头），PDF 为 64 MB；2026-10-29 官方澄清响应头口径。超过限制不等于整页拒绝，后续字节可能未被处理。
- CSS/JS 分别抓取，不计入父 HTML 的 2MB，但每个资源本身也受限制。
- 不要靠传输压缩绕过抓取预算；区分未压缩内容和网络传输大小，参考官方说明。
- 关键元素尽早出现：title、meta、canonical、主内容、主要内链、结构化数据。

---

## 6. Canonical / Sitemap / Robots

Canonical：

- 每个可索引页面指向首选 URL。
- canonical 目标应 200、可索引、有内容。
- 不要全站 canonical 到首页。
- 多语言/多地区按真实等价关系设计 canonical 和互相对应的 hreflang；不能把不同语言页面一概 canonical 到默认语言。Google 最终可能选择不同 canonical，声明不等于实际索引选择。
- 分页、筛选、排序、站内搜索先判断是否有独立用户任务、内容和需求；不把每种参数组合自动放入索引。

Sitemap：

- 放希望索引的重要 canonical URL。
- 不放 noindex、重定向、404、参数噪声页面。
- sitemap 是发现辅助，不保证索引。

Robots：

- 不轻易改 robots.txt。
- 不阻断核心页面、CSS、JS、关键图片。
- 不用 robots 隐藏敏感信息。
- 移除索引不要只 robots block。

状态码：200 正常；301/308 永久迁移；302/307 临时；404/410 不存在；5xx 服务器问题；软 404 是返回 200 但内容无价值或缺失。

---

## 7. 结构化数据 / 媒体 / 页面体验

Schema：

- 优先 JSON-LD。
- 只标记页面可见、真实、相关内容。
- 使用 Google 支持的富结果类型。
- 不标记虚假评价、不可见 FAQ、无关实体、过期信息。
- 用 Rich Results Test、Schema Markup Validator、GSC 验证。

按当前 Google 搜索呈现文档选择确实适用的类型，如 `Article`、`BreadcrumbList`、`Product`、`VideoObject`、`SoftwareApplication`。schema.org 合法类型不等于 Google 富结果资格。2026-05-07 起 Google 不再展示 FAQ 富结果，随后删除相关文档；保留对用户有用的 FAQ，不为这个富结果新加 `FAQPage`。

图片/视频：重要图片用 `<img>` 或 `<picture>`；文件名、alt、caption、上下文说明意义；设置尺寸；关键图片可允许 `max-image-preview:large`；真实可见视频可用 `VideoObject`。

CWV：关注真实用户 75 分位。LCP ≤ 2.5s，INP ≤ 200ms，CLS ≤ 0.1。性能不能替代内容质量，也不能成为删除必要内容的理由。

---

## 8. AI Features

截至 2026-12-23 查阅 Google 12 月版 AI 搜索优化指南：

- 基础 SEO 与独特、实用、准确的非同质化内容仍是核心。AI 展示需要可索引、有摘要资格；当前指南还列出 Search Console 的生成式 AI 功能纳入设置，是否可见以实际账号为准。控制展示属于业务策略，不擅自切换。
- Google Search 不使用 `llms.txt` 作为特殊优化信号；其他服务是否用它需单独查证。没有专用 AI schema、AI sitemap；不为了所谓 GEO 强拆内容或大量生成同义关键词页。
- 让页面提供真实工具、来源、例子、独有数据或经验。能用现有页面完整回答的意图不拆成多个薄页。
- 若 Search Console 提供生成式 AI 性能报告和 Insights，核对实际报告维度、覆盖范围和日期再分析；不可用即 unknown，不能用 Web 总点击推算 AI 专属流量，也不跨报表重复相加。
- `noindex`、摘要控制、AI 功能控制及 Google-Extended 的适用范围不同；按最新官方说明核对具体效果，不用单一开关代替全部控制。

---

## 9. Spam Policies / AI 内容

P0/P1 风险：

- scaled content abuse / site reputation abuse / expired domain abuse
- doorway pages / link spam / cloaking / sneaky redirects
- hidden text / keyword stuffing / scraped content
- machine-generated traffic / misleading functionality / back button hijacking / thin affiliate

处理：停止生成；合并、重写、删除、noindex 或停止发布；列历史问题清单；不建议灰色短测。

AI 内容：AI 可辅助研究、提纲、初稿、代码示例、翻译、检查遗漏；必须人工编辑、核查来源、补项目事实和经验；禁止批量无审查发布、编造经验、隐瞒不确定性、旧资料包装成最新事实。

---

## 10. GSC 和算法更新

流量下降诊断：

1. 定日期、幅度、页面、查询、国家、设备。
2. 判断 clicks、impressions、CTR、position 哪个变。
3. 对照 Google 更新、站点发布、迁移、模板改动。
4. 查技术：noindex、robots、canonical、状态码、渲染、sitemap。
5. 查内容：过期、意图不匹配、竞争内容更好、标题摘要异常。
6. 查需求：Google Trends、季节性、品牌热度。
7. rollout 期间避免无证据的大规模优化；明确的生产问题、安全或可访问性问题仍应处理。
8. 输出诊断，不急于一次改全站。

算法更新日期以 [Google Search Status Dashboard](https://status.search.google.com/) 当期记录为准。Core update 不等于站点被处罚。完成后通常先观察至少一周，再结合相同时间范围、查询、页面、地区和设备分段判断；不要把相关性说成因果。报表缺失、数据延迟、未披露查询都不是零流量。站点改版应记录真实上线时间，验证旧 URL 与内容等价的目标和 HTTP 跳转链，拒绝无关批量跳转。

业务衡量：搜索展示、点击、真实用户完成任务、购买或询盘分别记录；不能用排名、点击或点击率代替收入。

---

## 11. 中央更新

固定：每月一次，建议每月第一个周一。

事件触发：Google Core/Spam update 开始或完成；Search Central 更新 AI features、Spam Policies、Googlebot、robots、结构化数据、Search Console、Core Web Vitals。

不建议周更：基础变化不高，易产生无意义 diff 和上下文噪音。


## 12. 官方依据与验收入口

- [Google 文档变更记录](https://developers.google.com/search/updates)
- [AI 搜索优化指南](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [Googlebot](https://developers.google.com/search/docs/crawling-indexing/googlebot) / [字节限制的说明及 10 月更正](https://developers.google.com/search/blog/2026/03/crawler-blog-post)
- [Google Search Essentials](https://developers.google.com/search/docs/essentials) / [Spam Policies](https://developers.google.com/search/docs/essentials/spam-policies)
- [指定 canonical](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls) / [URL 迁移](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- [Search Console 搜索效果](https://support.google.com/webmasters/answer/7042828)
- 交付门槛见 [可复用 Skill 的检查规范](.agents/skills/website-seo/references/acceptance.md)。
