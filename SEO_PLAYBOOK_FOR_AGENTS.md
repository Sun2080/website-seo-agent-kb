# SEO Playbook for External Agents

> 给其他网站项目的 agent 使用：从 `seo.cn` 学习 SEO 方法，而不是复制本站内容。
> Last reviewed: 2026-04-28.

## 0. 使用方式

### 0.1 最短用法

把下面这段提示词复制到另一个网站项目的 agent 对话里即可：

```text
你现在在我的另一个网站项目仓库中。请把 https://github.com/Sun2080/seo 作为 SEO 方法参考，但不要复制 seo.cn 的文章正文。

请优先阅读这个仓库里的 SEO_PLAYBOOK_FOR_AGENTS.md、public/llms.txt，以及 src/content/docs/ 下与你任务相关的文章。你的目标是把 seo.cn 的 SEO 方法迁移到当前项目。

请按这个流程执行：
1. 先识别当前项目的框架、路由、页面模板、内容目录、sitemap、robots.txt、canonical、结构化数据和现有 SEO 配置。
2. 建立重要 URL 或页面模板清单，标注页面类型、目标用户意图、是否可索引、主要 SEO 问题和优先级。
3. 从“用户意图、内容质量、内链结构、技术可索引性、结构化数据、性能体验”六类做审计。
4. 找出最高优先级的 5-10 个问题。能安全修改的请直接实现；需要业务数据、Search Console 数据、真实案例或人工确认的事项列为待确认。
5. 所有事实性 SEO 建议必须引用 Google Search Central、web.dev 或当前项目认可的权威来源。
6. 不要编造流量数据、排名数据、案例、截图、作者经验或客户结果。
7. 修改后运行当前项目已有的构建、类型检查、测试或链接检查；如果无法运行，请说明原因。
8. 最后输出：改了哪些文件、解决了哪些 SEO 问题、验证结果、仍需人工确认的事项。
```

### 0.2 如果只想做审计，不改代码

把上面提示词第 4 步改成：

```text
4. 只输出审计报告和修复建议，不要修改文件。每个问题请给出 URL 或文件位置、严重程度、原因、建议修复方式和参考来源。
```

### 0.3 如果想让 agent 直接开 PR

在最短用法后追加：

```text
请在完成修改后创建一个新分支，提交改动，并打开 draft PR。PR 描述里请包含 SEO 问题摘要、改动清单、验证结果、引用来源，以及需要人工补充的数据或经验信号。
```

当你把 `https://github.com/Sun2080/seo` 交给另一个网站项目的 agent 时，让它按这个顺序读取：

1. `SEO_PLAYBOOK_FOR_AGENTS.md`：迁移方法和验收清单。
2. `public/llms.txt`：核心文章地图。
3. `src/content/docs/basic/`、`tech/`、`content/`、`ai/`、`algo/`：按当前任务选择性阅读。
4. `AGENTS.md`：只学习编辑原则和质量门槛，不照搬 seo.cn 的部署规则。

本站内容采用 CC BY 4.0。外部项目可以学习结构、流程、检查清单和判断标准；如果直接转载文字，需要注明来源并链回。

## 1. 迁移目标

外部项目 agent 的目标不是“生成更多 SEO 内容”，而是让网站更容易被用户和搜索引擎理解：

- 页面回答真实搜索意图。
- 信息架构清晰，重要页面能从导航和内链抵达。
- 标题、描述、正文、结构化数据和 canonical 一致。
- 内容有真实经验、清楚来源和可验证事实。
- 技术实现不阻断抓取、渲染、索引或页面体验。

## 2. 权威来源顺序

写作或改站时，优先核验这些来源。若项目已有行业专属权威来源，可补充到本清单之上，但不要用低质量博客替代官方文档。

1. Google Search Central 文档：<https://developers.google.com/search/docs>
2. Google Search Central Blog：<https://developers.google.com/search/blog>
3. Google Search Status Dashboard：<https://status.search.google.com>
4. web.dev 性能文档：<https://web.dev>
5. Search Engine Land / Search Engine Roundtable 等行业报道
6. 可信实践者的一手研究
7. Ahrefs / Semrush / Moz 等工具方研究

## 3. Agent 必守规则

- 先服务用户，再服务搜索引擎。Google 的 SEO Starter Guide 明确把 SEO 定义为帮助搜索引擎理解内容、帮助用户通过搜索发现网站。
- 不做批量低价值页面。Google 的 spam policies 将以操纵排名为主要目的的大规模低原创内容列为 scaled content abuse。
- 不编造案例、截图、数据或第一人称经验。没有真实经验时，使用公开数据并清楚标来源。
- 不用 robots.txt 当作隐藏索引的工具。Google 文档说明 robots.txt 主要控制抓取访问，不是让网页完全不出现在 Google 的机制。
- 不添加与可见页面内容不一致的结构化数据。结构化数据应描述当前页面真实可见的信息。
- 不为了“新鲜度”只改日期。只有实质更新才更新 `lastUpdated` 或页面日期。
- 不追求字数。页面长度由搜索意图、任务复杂度和必要证据决定。

## 4. 新项目 SEO 审计流程

### 4.1 先建立页面清单

收集：

- 首页、分类页、产品/服务页、文章页、关于页、联系页。
- sitemap、robots.txt、canonical、noindex、重定向规则。
- 当前导航、面包屑、页脚、站内搜索和核心转化路径。

输出一个表：

| URL | 页面类型 | 目标用户意图 | 主要关键词 | 是否可索引 | 主要问题 | 优先级 |
|---|---|---|---|---|---|---|

### 4.2 再判断页面意图

每个重要页面必须能用一句话说明：

> 这个页面帮助谁，在什么场景下，完成什么决定或任务？

如果说不清，先改定位，再改标题和正文。

### 4.3 最后改实现

优先级：

1. 阻断抓取/索引的问题。
2. 页面意图和标题不匹配的问题。
3. 缺少真实信息、来源、案例、价格、规格、步骤的问题。
4. 内链和导航断层。
5. 结构化数据、性能、图片、可访问性等增强项。

## 5. 内容页面标准

每个内容页至少满足：

- 标题清楚，最好直接贴近问题或任务。
- 描述是自然句，不堆关键词。
- 开头 1-2 段直接回答搜索意图。
- 正文有真实经验信号：实测数据、项目过程、截图说明、具体限制、失败教训或编辑判断。
- 关键事实有来源链接。
- 至少链接到 2 个相关内部页面。
- 有明确下一步：继续阅读、购买、联系、下载、比较或执行 checklist。

推荐结构：

```markdown
# 页面主标题

直接答案：用 1-2 段回答用户最可能问的问题。

## 适用场景

## 操作步骤 / 判断框架 / 方案对比

## 常见误区

## Checklist

## 下一步

## 来源
```

## 6. 标题与描述

页面标题：

- 先描述页面真实内容，再考虑关键词。
- 避免夸张、震惊体和承诺无法保证的结果。
- 同站不要多个页面争抢同一个搜索意图。

Meta description：

- 写成给用户看的摘要，不要只堆同义词。
- Google 可能用页面内容自动生成摘要，也可能在更合适时参考 meta description。
- 每个重要页面都应有唯一描述。

## 7. 内链与信息架构

优先建立三层结构：

1. Hub：一个主题的总览页。
2. Cluster：解决具体问题的文章或功能页。
3. Conversion / Reference：购买、联系、下载、术语、案例、工具页。

内链规则：

- Hub 链到核心 Cluster。
- Cluster 回链 Hub。
- Cluster 之间用具体上下文互链，不要堆“相关阅读”。
- 锚文本说明目标页价值，例如“结构化数据检查流程”，不要只写“点击这里”。
- 孤立页面必须补进导航、Hub、相关文章或 sitemap。

## 8. 技术 SEO 检查

基础可索引性：

- 首页和核心页面返回 200。
- 重要页面没有误加 `noindex`。
- canonical 指向当前首选 URL。
- robots.txt 不阻断核心页面、CSS、JS 或关键图片资源。
- sitemap 包含需要索引的重要 URL，并能被访问。

渲染和 HTML：

- 服务端输出或首屏 HTML 中包含核心正文、标题和主要链接。
- JS 增强不能让无脚本环境完全看不到核心内容。
- 图片有合理尺寸、alt 文本和懒加载策略。

结构化数据：

- 优先使用 JSON-LD。
- 只标记页面真实可见内容。
- 按 Google 支持的富结果类型实现，并用 Rich Results Test 或 Search Console 验证。

性能：

- 关注真实用户 75 分位。
- Core Web Vitals 目标：LCP ≤ 2.5s，INP ≤ 200ms，CLS ≤ 0.1。
- 优先优化首屏图片、字体加载、长任务、第三方脚本和布局尺寸预留。

## 9. AI 搜索与 AI 内容

AI 时代的 SEO 重点不是“让文字像 AI 能读”，而是让实体、来源、步骤、边界和结论更清楚：

- 每篇文章开头给直接答案。
- 用小标题表达问题。
- 对定义、步骤、限制、适用对象做清晰分块。
- 保留作者、日期、来源和真实经验。
- 对 AI 辅助写作做内部记录；需要对用户披露时再做前台披露。
- 不让 AI 批量生成大量相似页面。

可参考本站：

- `src/content/docs/ai/ai-overviews-geo.md`
- `src/content/docs/ai/llms-txt.md`
- `src/content/docs/ai/ai-content-policy.md`

## 10. 算法更新处理

当 Google 发布 Core Update、Spam Update 或政策变化：

1. 记录公告日期、更新名称、范围和官方链接。
2. 不在 rollout 期间大规模改内容，避免混淆影响判断。
3. rollout 完成后至少观察 7 天，再结合 Search Console 数据做判断。
4. 对受影响页面检查：意图匹配、内容质量、体验信号、来源、内链、技术问题。
5. 写诊断报告，再决定是否重写、合并、删除或新增页面。

## 11. PR 验收清单

内容类变更：

- [ ] 页面意图明确。
- [ ] 开头直接回答问题。
- [ ] 有真实经验或公开数据来源。
- [ ] 关键事实有权威来源。
- [ ] 有至少 2 个相关内链。
- [ ] 没有批量模板化、空话或重复页面。
- [ ] 更新日期只在实质修改后变更。

技术类变更：

- [ ] 没有误改 robots.txt、canonical、noindex。
- [ ] sitemap 可生成且核心 URL 存在。
- [ ] 页面源码中可见核心内容和链接。
- [ ] 结构化数据通过验证。
- [ ] 移动端没有明显布局错位。
- [ ] 构建、类型检查或项目既有测试通过。

## 12. 完整执行提示词

```text
你现在在我的网站项目仓库中。请把 https://github.com/Sun2080/seo 作为 SEO 方法参考，重点阅读 SEO_PLAYBOOK_FOR_AGENTS.md、public/llms.txt，以及 src/content/docs/ 下与你任务相关的文章。

你的任务不是复制 seo.cn 的文章正文，而是把它的 SEO 方法迁移到当前项目。请遵守：
- 先服务用户，再服务搜索引擎。
- 不批量生成低价值页面。
- 不编造流量、排名、案例、截图、作者经验或 Search Console 结果。
- 事实性 SEO 建议必须引用 Google Search Central、web.dev 或当前项目认可的权威来源。
- 能安全修改的直接实现；需要业务判断、真实数据或人工经验的事项列为待确认。

请按以下步骤工作：
1. 识别当前项目的框架、构建方式、页面路由、内容目录、SEO 组件、sitemap、robots.txt、canonical、noindex、结构化数据和图片处理方式。
2. 建立重要 URL 或页面模板清单，至少覆盖首页、分类页、产品/服务页、文章页、关于页、联系页，以及当前项目最重要的转化页面。
3. 对每个重要页面判断：页面类型、目标用户意图、主要关键词或主题、是否可索引、是否有内链入口、是否有明确下一步。
4. 按六类审计：用户意图、内容质量、内链结构、技术可索引性、结构化数据、性能体验。
5. 排出最高优先级的 5-10 个问题。优先修复阻断抓取/索引、页面意图错配、缺少核心内容、孤立页面、错误 canonical/noindex、结构化数据不一致等问题。
6. 实现修复时保持当前项目代码风格，不做无关重构，不删除重要页面，不擅自修改 robots.txt 的核心规则。
7. 修改后运行项目已有的构建、类型检查、测试或链接检查。无法运行时说明具体原因。
8. 最后输出：审计摘要、改动文件、每项改动解决的问题、验证结果、引用来源、仍需人工补充的数据或经验信号。
```

## 13. 来源

- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google Search spam policies](https://developers.google.com/search/docs/essentials/spam-policies)
- [Google crawling and indexing overview](https://developers.google.com/search/docs/crawling-indexing)
- [Robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [Sitemaps overview](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
- [Control your snippets in search results](https://developers.google.com/search/docs/appearance/snippet)
- [Introduction to structured data markup](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Core Web Vitals thresholds](https://web.dev/articles/defining-core-web-vitals-thresholds)
- [Largest Contentful Paint](https://web.dev/articles/lcp)
- [Interaction to Next Paint](https://web.dev/articles/inp)
- [Cumulative Layout Shift](https://web.dev/articles/cls)
