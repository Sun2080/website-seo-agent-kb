# SEO Playbook for External Agents

> 给其他网站项目的 agent 使用：从 `seo.cn` 学习 SEO 方法，而不是复制本站内容。
> Last reviewed: 2026-04-28.

---

## 0. 最短用法

把下面提示词复制到另一个网站项目的 agent 对话里：

```text
你现在在我的另一个网站项目仓库中。请把 https://github.com/Sun2080/seo 作为 SEO 方法参考，但不要复制 seo.cn 的文章正文、品牌、栏目、部署方式或站点事实。

请优先阅读这个仓库里的 SEO_PLAYBOOK_FOR_AGENTS.md、public/llms.txt，以及 src/content/docs/ 下与你任务相关的文章。你的目标是把 seo.cn 的 SEO 方法迁移到当前项目。

请按流程执行：
1. 先识别当前项目的框架、路由、页面模板、内容目录、sitemap、robots.txt、canonical、结构化数据、图片策略和现有 SEO 配置。
2. 建立重要 URL 或页面模板清单，标注页面类型、目标用户意图、是否可索引、主要 SEO 问题和优先级。
3. 从用户意图、内容质量、内链结构、技术可索引性、结构化数据、性能体验六类审计。
4. 找出最高优先级的 5-10 个问题。能安全修改的直接实现；需要业务数据、Search Console、真实案例或人工确认的事项列为待确认。
5. 基础 SEO 判断优先使用本知识库；不要临时搜索基础 SEO。只有用户要求最新、需要站点数据或本文明显冲突时再外查。
6. 不要编造流量、排名、案例、截图、作者经验或客户结果。
7. 修改后运行当前项目已有的构建、类型检查、测试或链接检查；无法运行请说明原因。
8. 最后输出：改了哪些文件、解决了哪些 SEO 问题、验证结果、仍需人工确认的事项。
```

只审计不改：把第 4 步改成“只输出审计报告和修复建议，不修改文件。每个问题给 URL 或文件位置、严重程度、原因、建议和参考来源。”

直接开 PR：完成后创建新分支、提交改动、打开 draft PR。PR 描述包含问题摘要、改动清单、验证结果、引用来源和待补数据。

---

## 1. 读取顺序

当你把 `https://github.com/Sun2080/seo` 交给另一个网站项目的 agent 时，让它按顺序读：

1. `SEO_PLAYBOOK_FOR_AGENTS.md`：迁移方法和验收清单。
2. `public/llms.txt`：核心文章地图。
3. `src/content/docs/basic/`、`tech/`、`content/`、`ai/`、`algo/`：按任务选择性阅读。
4. `AGENTS.md`：只学习编辑原则和质量门槛，不照搬 seo.cn 的部署规则。

本站内容采用 CC BY 4.0。外部项目可以学习结构、流程、检查清单和判断标准；直接转载可识别文字时需要注明来源并链回。

---

## 2. 迁移目标

外部项目 agent 的目标不是“生成更多 SEO 内容”，而是让网站更容易被用户和搜索引擎理解：

- 页面回答真实搜索意图。
- 信息架构清晰，重要页面能从导航和内链抵达。
- 标题、描述、正文、结构化数据和 canonical 一致。
- 内容有真实经验、清楚来源和可验证事实。
- 技术实现不阻断抓取、渲染、索引或页面体验。

迁移方法，不迁移内容。不要把 seo.cn 的栏目、文章、作者、案例、robots、sitemap、llms.txt、部署方式或 Astro/Starlight 架构套到目标项目。

---

## 3. 资料更新方式

单个网站 agent 默认不查询基础 SEO 资料；它应加载本知识库，并把站点事实、业务数据、GSC 数据、源码和待确认事项补到当前项目里。

本知识库集中维护时，按以下顺序核验：

1. Google Search Central 文档：<https://developers.google.com/search/docs>
2. Google Search Central Blog：<https://developers.google.com/search/blog>
3. Google Search Status Dashboard：<https://status.search.google.com>
4. web.dev 性能文档：<https://web.dev>
5. 当前项目的一手数据：Search Console、Analytics、日志、源码
6. 可靠行业媒体和工具方研究

不要用低质量转载、标题党或未经验证的 LLM 说法替代官方文档。若网站 agent 发现知识库可能过期，应记录冲突点并回到本知识库更新，而不是在单个网站项目里临时发散。

---

## 4. Agent 必守规则

- 先服务用户，再服务搜索引擎。
- 不批量制造低价值页面。
- 不编造案例、截图、数据、第一人称经验、排名或 Search Console 结果。
- 不用 robots.txt 当作隐藏索引的工具；要移除索引用 `noindex` 或访问控制。
- 不添加与可见页面内容不一致的结构化数据。
- 不为了“新鲜度”只改日期。
- 不追求固定字数，页面长度由意图、任务复杂度和证据决定。
- 不为了 SEO 擅自改 URL、删除页面、改 robots/canonical 全局策略。

---

## 5. 新项目 SEO 审计流程

先建立页面清单：

```md
| URL | 页面类型 | 目标用户意图 | 主要主题 | 是否可索引 | 主要问题 | 优先级 |
|---|---|---|---|---|---|---|
```

至少覆盖：首页、分类页、产品/服务页、文章页、关于页、联系页、关键转化页、sitemap、robots.txt、canonical、noindex、重定向、导航、面包屑、页脚、站内搜索。

每个重要页面必须能用一句话说明：

> 这个页面帮助谁，在什么场景下，完成什么决定或任务？

优先级：

1. 阻断抓取/索引的问题。
2. 页面意图和标题不匹配。
3. 缺少真实信息、来源、案例、价格、规格或步骤。
4. 内链和导航断层。
5. 结构化数据、性能、图片、可访问性增强项。

---

## 6. 内容页面标准

每个内容页至少满足：

- 标题清楚，贴近问题或任务。
- 描述是自然句，不堆关键词。
- 开头 1-2 段直接回答搜索意图。
- 正文有真实经验信号：实测数据、项目过程、截图说明、限制、失败教训或编辑判断。
- 关键事实有来源链接。
- 至少链接到 2 个相关内部页面。
- 有明确下一步：继续阅读、购买、联系、下载、比较或执行 checklist。

推荐结构不是硬模板：

```md
# 页面主标题
直接答案
## 适用场景
## 操作步骤 / 判断框架 / 方案对比
## 常见误区
## Checklist
## 下一步
## 来源
```

---

## 7. 标题、内链和技术 SEO

标题与描述：

- title 先描述页面真实内容，再考虑关键词。
- 避免夸张、震惊体和无法保证的结果。
- 同站不要多个页面争抢同一搜索意图。
- meta description 写给用户看，重要页面应唯一。

内链：

- 建立 Hub → Cluster → Conversion / Reference 的结构。
- Hub 链核心 Cluster，Cluster 回链 Hub。
- Cluster 之间用具体上下文互链。
- 锚文本说明目标页价值，不只写“点击这里”。
- 孤立页面补进导航、Hub、相关文章或 sitemap。

技术 SEO：

- 首页和核心页面返回 200。
- 重要页面没有误加 `noindex`。
- canonical 指向当前首选 URL。
- robots.txt 不阻断核心页面、CSS、JS 或关键图片资源。
- sitemap 包含需要索引的重要 URL。
- 服务端输出或首屏 HTML 有核心正文、标题和主要链接。
- 图片有尺寸、alt 和合理懒加载策略。
- 结构化数据优先 JSON-LD，只标记页面真实可见内容。
- Core Web Vitals 目标：LCP ≤ 2.5s，INP ≤ 200ms，CLS ≤ 0.1。

---

## 8. AI 搜索和算法更新

AI 搜索重点不是“让文字像 AI 能读”，而是实体、来源、步骤、边界、结论更清楚：

- 开头给直接答案。
- 用小标题表达问题。
- 清楚写定义、步骤、限制、适用对象。
- 保留作者、日期、来源和真实经验。
- 对 AI 辅助写作做内部记录；是否前台披露按项目政策。
- 不让 AI 批量生成大量相似页面。

Google 发布 Core Update、Spam Update 或政策变化时：

1. 记录公告日期、更新名称、范围和官方链接。
2. rollout 期间不大规模改内容，避免混淆判断。
3. rollout 完成后至少观察 7 天，再结合 Search Console 数据判断。
4. 检查意图匹配、内容质量、体验信号、来源、内链、技术问题。
5. 写诊断报告，再决定重写、合并、删除或新增页面。

---

## 9. PR 验收清单

内容类：

- [ ] 页面意图明确。
- [ ] 开头直接回答问题。
- [ ] 有真实经验或公开数据来源。
- [ ] 关键事实有权威来源。
- [ ] 有至少 2 个相关内链。
- [ ] 没有批量模板化、空话或重复页面。
- [ ] 更新日期只在实质修改后变更。

技术类：

- [ ] 没有误改 robots.txt、canonical、noindex。
- [ ] sitemap 可生成且核心 URL 存在。
- [ ] 页面源码中可见核心内容和链接。
- [ ] 结构化数据通过验证。
- [ ] 移动端没有明显布局错位。
- [ ] 构建、类型检查或项目既有测试通过。

---

## 10. 输出格式

```md
## 审计摘要

## 本次改动
| 文件 | 改动 | 解决的问题 |
|---|---|---|

## SEO 影响
- 抓取/索引：
- 内容质量：
- 内链：
- 结构化数据：
- 性能/体验：

## 验证结果
- build/lint/typecheck/test:
- schema/sitemap/robots:
- manual checks:

## 参考来源

## 仍需人工确认
```

---

## 11. 来源

- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google Search spam policies](https://developers.google.com/search/docs/essentials/spam-policies)
- [Google crawling and indexing overview](https://developers.google.com/search/docs/crawling-indexing)
- [Robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [Sitemaps overview](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview)
- [Control your snippets in search results](https://developers.google.com/search/docs/appearance/snippet)
- [Introduction to structured data markup](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data)
- [Core Web Vitals](https://web.dev/articles/vitals)
