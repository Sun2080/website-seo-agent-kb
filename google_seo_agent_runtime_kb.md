# google_seo_agent_runtime_kb.md

版本：2026-04-28
范围：Google Search、AI Overviews、AI Mode、技术 SEO、内容质量、结构化数据、Search Console、Spam Policies、算法更新处理。
用途：给 SEO/内容/网站 agent 预加载。本文已把 Google 官方资料和实践规则压缩成可执行知识，普通任务不需要再查大量文档。

---

## 0. 使用方式

常规 SEO 任务直接按本文执行。只在以下情况外查：

- 用户明确要求最新；
- 问题发生在 2026-04-28 后；
- 需要具体站点数据，如 Search Console、Analytics、服务器日志、源码、sitemap、robots、SERP；
- 涉及 Google 新公告、新政策、新算法状态；
- 本文与项目事实或官方资料冲突。

输出必须可执行：问题 → 影响 → 修改 → 验证。不要承诺排名、流量、收录、AI Overview 展示或 Discover 展示。

---

## 1. 权威来源顺序

当资料冲突时，按以下顺序判断：

1. Google Search Central 文档：`https://developers.google.com/search/docs`
2. Google Search Central Blog：`https://developers.google.com/search/blog`
3. Google Search Status Dashboard：`https://status.search.google.com/`
4. web.dev：Core Web Vitals、性能、页面体验
5. Search Console / Analytics / 服务器日志等当前站点一手数据
6. 可靠行业媒体和工具方研究：Search Engine Land、Search Engine Roundtable、Ahrefs、Semrush、Moz 等
7. 个人经验与社区讨论，只能作辅助，不能作主要依据

不要引用低质量转载、标题党、未经验证的 LLM 说法。

---

## 2. Google SEO 的核心模型

SEO 不是堆关键词，也不是批量造页。目标是让页面：

1. 可发现：有 HTML 内链、导航、主题入口、sitemap 或外部发现路径；
2. 可抓取：Googlebot 不被 robots.txt、CDN、防火墙、登录、错误状态码、JS 阻断；
3. 可索引/理解：返回 200，有可索引文本，title、H1、正文、canonical、schema、内链语义一致；
4. 有帮助：直接解决用户任务，提供步骤、判断标准、经验、证据、数据、示例或清晰结论。

Google Search 流程：

```text
发现 URL → 抓取 → 渲染 → 索引 → 展示
```

排查也按这个顺序，不要一上来只改标题或关键词。

最低技术要求：

- Googlebot 能访问页面；
- 页面返回 HTTP 200；
- 页面有可索引内容；
- 不违反 Search Essentials 和 Spam Policies。

Google 不保证抓取、索引或展示任何页面。不要向用户承诺结果。

---

## 3. AI Overviews / AI Mode

Google 官方结论：AI Overviews / AI Mode 没有额外 SEO 要求，也没有专门优化捷径。基础 SEO 仍然适用。

必须知道：

- 要成为 AI Overviews / AI Mode 的支持链接，页面通常需要能被 Google 发现、抓取、索引，并符合搜索展示条件；
- 没有 Google 要求的 AI 专用 schema、AI meta、AI sitemap；
- `llms.txt` 可给部分 AI 工具参考，但不是 Google Search 的必要文件；
- AI Mode / AI Overviews 可能把复杂问题拆成多个相关查询，所以页面应覆盖主问题、子问题、比较、例外、限制、步骤、FAQ，而不是只扩写一个关键词；
- Search Console 中，AI 功能流量通常进入 Web search type，不要期待完整单独报表；
- `noindex` 会阻止页面进入搜索结果；
- `nosnippet`、`data-nosnippet`、`max-snippet` 会限制 Search 与 AI 功能的预览和直接使用；
- `Google-Extended` 与 Search 展示不是一回事，不要误用。

内容策略：

- 开头直接回答问题；
- 给出清晰定义、步骤、判断标准；
- 写明适用/不适用场景；
- 使用表格、代码、截图、流程、案例、数据；
- 保留作者、更新时间、来源和经验信号；
- 对多模态主题配原创图、截图或视频，并写清上下文和 alt；
- 不承诺“进入 AI Overview”；
- 不为了 AI 搜索批量造低价值问答页。

---

## 4. Helpful Content 与 People-first

Google 排名系统倾向展示有帮助、可靠、为人而写的信息。SEO 是帮助搜索引擎发现和理解这些内容，不是用模板制造内容。

People-first 自查：

- 页面有明确目标受众和主任务；
- 开头能回答核心问题；
- 读者看完能做决定、执行步骤或理解限制；
- 有第一手经验、专业深度或可信来源；
- 页面主题聚焦，不是关键词拼盘；
- 标题、正文、结论一致；
- 不夸张，不骗点击；
- 读者看完不需要马上回 Google 重新搜同一问题。

搜索引擎优先警报：

- 固定字数迷信；
- 无经验硬写专业主题；
- 只按关键词列表扩写；
- 标题承诺强，正文没答案；
- 批量城市页、标签页、问答页、长尾页高度相似；
- 只改年份或发布日期；
- 大量生成低原创内容；
- 用模板替代真实研究。

---

## 5. E-E-A-T 判断

E-E-A-T = Experience、Expertise、Authoritativeness、Trustworthiness。Trust 最重要。它不是单一排名分数，而是内容质量自查框架。

自查问题：

- Who：谁写的/审的？是否需要作者、编辑部、组织、资质、背景？
- How：内容怎么来的？实测、访谈、公开资料整理、数据分析、AI 辅助、项目经验？
- Why：为什么写？核心目的是否是帮助用户，而不是只为排名或套利？

实践：

- 普通教程：作者/编辑部、更新时间、引用来源、操作截图、代码、测试结果；
- 技术内容：版本号、环境、限制、错误处理、可复现步骤；
- 商业内容：价格、套餐、服务范围、交付物、退款/售后边界；
- YMYL 内容：更严格，需权威来源、审校、风险提示，不伪造资质。

---

## 6. 页面结构标准

推荐文章/教程结构：

```text
H1
直接答案
适用/不适用
核心解释
步骤/方法
判断标准
常见错误
示例/经验/数据
FAQ
下一步内链
来源/更新记录
```

页面规则：

- title：主题 + 独特价值，不堆关键词，不多页重复；
- H1：页面主标题，和 title 同意即可，不必完全一样；
- description：给用户看的自然摘要，不堆词；
- H2/H3：按用户问题组织，不用关键词变体铺标题；
- 开头 1-3 段先回答核心问题；
- 旧文更新必须更新事实、截图、链接、结论和 schema，不只改日期；
- 图片/视频必须服务内容；
- 重要内容不要只藏在图片、视频或脚本里。

Google 可能改写 title/snippet。若异常，检查：`<title>`、H1、页面主视觉标题、锚文本、语言一致性、robots 可访问性、正文是否更适合生成摘要。

---

## 7. 关键词与搜索意图

关键词不是密度任务，而是用户意图入口。

流程：

1. 判断用户想完成什么：学习、比较、购买、排错、找工具、找定义；
2. 判断页面类型：教程、产品、服务、案例、工具、文档、清单、对比；
3. 确定主问题和 3-8 个子问题；
4. 用自然语言覆盖同义表达；
5. 检查是否和站内已有页面争同一意图。

不要：

- 机械重复关键词；
- 每个变体都做一页；
- 标题塞多个近义词；
- 为了搜索量写与网站无关主题；
- 用低质量聚合替代真实内容。

---

## 8. 内链与信息架构

推荐三层结构：

1. Hub：主题总览页；
2. Cluster：解决具体问题的文章、工具或功能页；
3. Conversion / Reference：购买、咨询、下载、案例、术语、工具、文档。

内链规则：

- Hub 链到核心 Cluster；
- Cluster 回链 Hub；
- Cluster 之间在上下文中互链；
- 锚文本说明目标页价值，不只写“点击这里”；
- 孤立页面补进导航、Hub、相关文章或 sitemap；
- 不堆无关“相关阅读”；
- 新文章发布时，至少从 2 个相关旧页面加入口；
- 重要页面不要只靠 sitemap 被发现。

---

## 9. 抓取与索引基础

排查顺序：

1. URL 是否存在且返回 200？
2. 是否被 robots.txt 阻止抓取？
3. 是否有 `noindex`？
4. canonical 是否指向别处？
5. 页面是否有可索引文本？
6. 是否需要登录、地区限制、cookie 或 JS 才能看到核心内容？
7. 内链是否能发现它？
8. sitemap 是否包含需要索引的 URL？
9. Search Console URL Inspection 状态是什么？

注意：

- robots.txt 控制抓取，不等同于可靠阻止索引；
- 想不出现在 Google，使用 `noindex` 或访问控制；
- `noindex` 必须让 Googlebot 能抓取到才会生效；
- blocked CSS/JS 可能影响渲染理解；
- 登录后内容、无首屏文本、纯客户端渲染都要重点检查。

---

## 10. Googlebot 与 2MB 抓取限制

截至 2026-04-28，Googlebot 为 Google Search 抓取支持的文件类型时，抓取每个文件的前 2MB；PDF 为前 64MB。
外部 CSS/JS 资源会分别抓取，不计入父 HTML 的 2MB，但每个资源本身也受对应文件大小限制。
Googlebot 文档说明文件大小限制按未压缩数据判断；Google Search Central Blog 也强调抓取处理的是请求/响应中的字节边界。
实务上应重点监控未压缩 HTML 响应大小和关键内容在源码中的位置。

实践影响：

- 绝大多数正常页面不会接近 2MB HTML；
- 若 HTML 过大，2MB 后的内容、链接、结构化数据可能不会被 Googlebot 用于索引考虑；
- 关键元素应尽早出现在 HTML：title、meta、canonical、主内容、主要内链、结构化数据；
- 避免大量 inline CSS、inline JS、base64 图片、巨型菜单、过度注入的脚本；
- 监控 HTML 未压缩大小，特别是内容站、商品页、评论页、聚合页、广告脚本多的页面。

---

## 11. JavaScript SEO

Google 能处理 JavaScript，但不要把基础可发现性完全交给客户端。

规则：

- HTML 初始响应或服务端渲染中尽量包含核心标题、正文、主要链接；
- 链接用真实 `<a href="...">`，不要只用点击事件模拟跳转；
- 不要阻止 Googlebot 抓取关键 JS/CSS；
- 懒加载内容要确保可被渲染和发现；
- 需要交互后才出现的内容，不应承载核心 SEO 信息；
- 路由、状态、分页、筛选要有可访问 URL 策略；
- 用 URL Inspection、渲染后的 HTML、日志验证 Googlebot 能看到什么。

---

## 12. Canonical、重复与分页

Canonical 是强信号，不是绝对命令。

规则：

- 每个可索引页面指向首选 URL；
- 重复或近重复页面要合并、规范化或明确 canonical；
- 不要让所有页面 canonical 到首页；
- canonical 页面本身应返回 200、可索引、有内容；
- 多语言/多地区不要用 canonical 混掉不同语言意图；
- 分页、筛选、排序、标签页要判断是否有独立搜索价值；
- 无价值组合筛选页可 noindex 或阻断生成，但不要误伤重要列表页。

---

## 13. Sitemap、robots、状态码

Sitemap：

- 包含希望被索引的重要 canonical URL；
- 不放 noindex、重定向、404、参数噪声页面；
- 大站按类型拆分；
- 发布重要新内容后更新 sitemap；
- sitemap 是发现辅助，不保证索引。

Robots：

- 不轻易修改 robots.txt；
- 不阻断核心页面、CSS、JS、关键图片；
- 不用 robots 隐藏敏感信息；
- 需要从索引移除时，不要只 robots block。

状态码：

- 200：正常可访问；
- 301/308：永久迁移；
- 302/307：临时；
- 404/410：内容不存在；
- 5xx：服务器问题，会影响抓取；
- 软 404：页面返回 200 但实际无价值或内容缺失。

---

## 14. 结构化数据

结构化数据用于帮助 Google 理解页面，不能替代真实内容。

规则：

- 优先 JSON-LD；
- 只标记页面可见、真实、相关的内容；
- 使用 Google 支持的富结果类型；
- 内容必须符合 Search Essentials 和 Spam Policies；
- 不标记虚假评价、不可见 FAQ、无关实体、过期信息；
- 同一内容的重复页面也应保持结构化数据一致；
- 图片 URL 要可抓取、可索引；
- 用 Rich Results Test、Schema Markup Validator、Search Console 验证。

常见类型：

- `Article` / `TechArticle`：文章、教程；
- `BreadcrumbList`：面包屑；
- `FAQPage`：仅在页面真实展示 FAQ 且符合政策时；
- `Product`：真实商品信息；
- `Organization` / `WebSite` / `SearchAction`：站点级；
- `Person`：作者页或作者实体；
- `VideoObject`：页面有真实视频；
- `SoftwareApplication`：工具或软件产品。

不要把 schema 当排名按钮。它增加资格，不保证富结果展示。

---

## 15. 图片与视频 SEO

图片：

- 使用标准 `<img>` 或 `<picture>`；
- 重要图片不要只做 CSS background；
- 文件名、alt、caption、上下文要说明图片意义；
- 设置尺寸，减少布局偏移；
- 使用压缩和响应式资源；
- 关键图片可允许大图预览：`max-image-preview:large`；
- 图片 URL 可抓取，不被 robots 阻挡。

视频：

- 页面有清晰文字上下文；
- 提供标题、描述、缩略图、时长、发布日期；
- 重要教学内容不要只在视频里，应有文字摘要或步骤；
- 可用 `VideoObject` 标记真实可见视频。

---

## 16. Core Web Vitals 与页面体验

关注真实用户 75 分位：

- LCP ≤ 2.5s：加载体验；
- INP ≤ 200ms：交互响应；
- CLS ≤ 0.1：视觉稳定性。

优化方向：

- LCP：首屏图、服务器响应、CSS 阻塞、字体、关键资源优先级；
- INP：减少长任务、减少 JS、拆分复杂交互、降低第三方脚本；
- CLS：图片/广告/嵌入组件预留尺寸，避免迟到内容推挤布局。

SEO 判断：

- 页面体验不是替代内容质量的捷径；
- 性能差会影响用户和抓取效率；
- 不为追分删除必要内容；
- 对内容站，阅读体验和导航清晰度同样重要。

---

## 17. Spam Policies 红线

发现以下行为，标记 P0/P1 风险：

- Scaled content abuse：大规模生成低原创、低价值页面，主要为操纵排名；
- Site reputation abuse：借高权重站点发布第三方低相关内容操纵排名；
- Expired domain abuse：买过期域名承接与原主题无关内容操纵排名；
- Doorway pages：大量门页引导到同一目标；
- Link spam：买卖链接、交换链接、自动化链接、隐藏链接；
- Cloaking：给用户和搜索引擎展示不同内容；
- Sneaky redirects：欺骗性跳转；
- Hidden text / keyword stuffing：隐藏文本、堆关键词；
- Scraped content：无增值搬运；
- Machine-generated traffic：自动查询和滥用请求；
- Misleading functionality：页面承诺功能但实际不能完成；
- Back button hijacking：干扰返回行为；
- Thin affiliate：只有联盟链接，无独立价值。

处理：

- 不继续生成违规内容；
- 优先合并、重写、删除、noindex 或停止发布；
- 对历史问题给出清单和修复路径；
- 不建议用灰色手法“短期测试”。

---

## 18. AI 内容使用规则

Google 不按“是否 AI 生成”一刀切，而看内容是否有帮助、可靠、原创、为用户服务，并符合 spam policies。

允许：

- AI 辅助研究、提纲、结构、初稿、代码示例；
- 人工编辑、补充经验、核查来源、加入项目事实；
- 用 AI 提升清晰度、格式、翻译、检查遗漏。

不允许：

- 批量发布无人工审查的相似页面；
- 编造实测、截图、案例、客户、作者经验；
- 用 AI 生成大量低价值长尾页；
- 隐瞒关键不确定性；
- 用过期资料包装成最新事实。

建议在内部 PR/变更记录中说明 AI 参与方式；是否前台披露按项目政策和内容类型决定。

---

## 19. Search Console 诊断

核心报表：

- Performance：查询、页面、国家、设备、搜索类型、日期对比；
- Indexing / Pages：索引状态和排除原因；
- Sitemaps：提交与发现情况；
- URL Inspection：单 URL 抓取、索引、canonical、渲染；
- Enhancements：结构化数据和体验问题；
- Manual actions：人工处置；
- Security issues：安全问题。

流量下降排查：

1. 确定下降日期、幅度、页面、查询、国家、设备；
2. 看是 clicks 降、impressions 降、CTR 降还是 position 降；
3. 对照 Google 更新、站点发布、迁移、模板改动；
4. 检查是否技术问题：noindex、robots、canonical、状态码、渲染、sitemap；
5. 检查是否内容问题：过期、意图不匹配、竞争内容更好、标题摘要异常；
6. 检查是否需求变化：Google Trends、季节性、品牌热度；
7. 不在更新 rollout 期间大规模改动；
8. 输出诊断报告，不急于一次改全站。

---

## 20. 算法更新处理

截至 2026-04-28 的重要状态，时间以 Google Search Status Dashboard 的 US/Pacific 为准：

- March 2026 spam update：2026-03-24 开始，2026-03-25 完成，全球所有语言；
- March 2026 core update：2026-03-27 开始，2026-04-08 完成；
- February 2026 Discover update：2026-02-05 开始，2026-02-27 完成，先面向美国英语用户，之后可能扩展；
- Googlebot 2MB 抓取说明：官方文档 2026-02-03 更新，2026-03-31 Google Search Central Blog 进一步解释。

Core update 处理：

- broad core update 不是针对某个站点的惩罚；
- 主要是系统层面对有帮助、可靠结果的重新评估；
- rollout 中不做大规模变更；
- 完成后至少观察 7 天，再用 GSC 数据判断；
- 不找“一个修复按钮”，而是系统审视内容质量、意图匹配、体验、信任信号。

Spam update 处理：

- 优先检查是否违反 Spam Policies；
- 对低价值批量内容、链接问题、门页、站点信誉滥用等做清理；
- 修复后需要时间重新评估。

---

## 21. 新文章工作流

1. 判断是否属于站点主题和内容支柱；
2. 检查站内是否已有同意图文章，避免重复竞争；
3. 明确用户意图和页面类型；
4. 收集权威来源和一手经验；
5. 写标题、描述、开头直接答案；
6. 写正文：定义/步骤/判断/例子/误区/FAQ/下一步；
7. 添加至少 2 条自然内链；
8. 添加来源和更新时间；
9. 检查 schema、canonical、sitemap、可索引状态；
10. 运行构建/链接检查。

---

## 22. 内容重写工作流

适用：流量下降、内容过期、排名不稳、CTR 差、意图不匹配。

步骤：

1. 用 GSC 找下降页面、查询、国家、设备；
2. 判断下降类型：需求、排名、CTR、索引、技术；
3. 对照当前 SERP 和用户意图；
4. 找缺口：答案不直接、过期、缺步骤、缺证据、缺经验、标题不清楚、内链弱；
5. 保留 URL，除非必须迁移；
6. 实质更新内容，不只改日期；
7. 更新 title/description/H1/FAQ/schema/内链；
8. 记录修改原因；
9. 观察 2-6 周，不频繁来回改。

---

## 23. 技术 SEO 审计清单

P0：

- 核心页面无法访问；
- 误加 noindex；
- robots 阻断核心页面或资源；
- canonical 指向错误；
- 大量 5xx；
- sitemap 大量无效 URL；
- 迁移缺少 301；
- 页面核心内容无法被渲染或索引；
- 结构化数据严重误导；
- 违反 Spam Policies。

P1：

- 标题/描述重复；
- 多页面争同一意图；
- 重要页面孤立；
- 内容薄弱或过期；
- 移动端不可用；
- LCP/INP/CLS 差；
- 图片没有上下文或 alt；
- 结构化数据缺关键字段；
- 内链锚文本含糊。

P2：

- FAQ 可读性增强；
- 图片压缩和尺寸优化；
- 面包屑增强；
- 作者页和 Person schema；
- 文章更新记录；
- 主题 Hub 完善；
- 术语表、参考页、工具页。

---

## 24. 标准输出格式

### 24.1 SEO 审计

```md
| 优先级 | URL/文件 | 问题 | 影响 | 建议修复 | 依据 | 是否已改 |
|---|---|---|---|---|---|---|
| P0 | ... | ... | ... | ... | ... | 是/否 |
```

### 24.2 SEO 修改交付

```md
## 已完成
- ...

## SEO 影响
- 抓取/索引：...
- 内容质量：...
- 内链：...
- 结构化数据：...
- 性能/体验：...

## 修改文件
- `...`

## 验证
- build: pass/fail/not run
- sitemap/robots: pass/fail/not checked
- schema: pass/fail/not checked
- GSC: needs data / checked

## 待人工确认
- ...
```

---

## 25. 快速提示词

```text
你是当前项目的 SEO agent。请优先按 google_seo_agent_runtime_kb.md 判断，不要临时搜索基础 SEO。
先识别页面目的、用户意图、可索引性、内容质量、内链、结构化数据、性能和 Spam Policies 风险。
能安全修改的直接改；需要真实业务数据、GSC、案例、价格、截图或人工确认的列为待确认。
不要承诺排名、流量、收录或 AI Overview 展示。
最后输出修改文件、解决的问题、验证结果和仍需确认事项。
```

---

## 26. Source Snapshot（2026-04-28）

校准规则：

- 本节记录本文压缩所依据的官方资料，不等同于“永远最新”；
- 如果 Google 官方文档、Search Central Blog 或 Status Dashboard 在 2026-04-28 后更新，以官方最新页面为准；
- 如果搜索结果摘要与打开后的官方页面冲突，以打开后的官方页面正文和更新时间为准；
- 涉及算法更新、AI features、robots、结构化数据和 Core Web Vitals 时，优先核对下列来源。

核心来源：

- Google Search Essentials：`https://developers.google.com/search/docs/essentials`
- SEO Starter Guide：`https://developers.google.com/search/docs/fundamentals/seo-starter-guide`
- How Google Search Works：`https://developers.google.com/search/docs/fundamentals/how-search-works`
- AI features and your website：`https://developers.google.com/search/docs/appearance/ai-features`
- Creating helpful, reliable, people-first content：`https://developers.google.com/search/docs/fundamentals/creating-helpful-content`
- Spam policies：`https://developers.google.com/search/docs/essentials/spam-policies`
- Structured data guidelines：`https://developers.google.com/search/docs/appearance/structured-data/sd-policies`
- Robots meta tags：`https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag`
- JavaScript SEO：`https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics`
- Googlebot：`https://developers.google.com/search/docs/crawling-indexing/googlebot`
- Googlebot bytes blog：`https://developers.google.com/search/blog/2026/03/crawler-blog-post`
- Debugging traffic drops：`https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops`
- Core updates：`https://developers.google.com/search/docs/appearance/core-updates`
- Ranking updates dashboard：`https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history`
- Core Web Vitals：`https://web.dev/articles/vitals`
