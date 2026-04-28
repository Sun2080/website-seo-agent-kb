# playbook.md

用途：给新网站项目的 agent 读取本仓库、吸收通用知识，并固化到目标项目记忆。
知识库：`https://github.com/Sun2080/website-seo-agent-kb`
版本：2026-04-28

---

## 0. 三文件职责

| 文件 | 职责 | 不负责 |
|---|---|---|
| `website.md` | 通用建站质量：用户任务、信息架构、文案、组件、浏览器观察、移动端、性能、安全、广告体验。 | Google SEO 细节、项目事实。 |
| `seo.md` | Google 搜索知识：SEO 事实、红线、抓取索引、内容质量、结构化数据、GSC 诊断、算法更新。 | UI 设计、项目事实、执行提示词。 |
| `playbook.md` | 新项目接入流程：如何读取共享知识、生成目标项目记忆、执行审计和交付。 | 不重复 `website.md` / `seo.md` 的正文。 |

原则：共享库是通用知识源；目标项目自己的 `AGENTS.md` / `profile.md` / 规则文件才是日常记忆。

---

## 1. 新项目接入流程

1. 读取本仓库三个文件：`website.md`、`seo.md`、`playbook.md`。
2. 回到目标项目，确认当前工作区才是目标网站。
3. 识别项目事实：技术栈、路由、内容源、构建命令、SEO 组件、页面类型、广告/变现状态。
4. 在目标项目创建或更新本地记忆文件，优先 `AGENTS.md`；也可用 `profile.md`、`.cursor/rules/site.mdc`。
5. 只把适合当前项目的规则固化进去，不整篇复制共享知识库。
6. 日常任务优先读取目标项目本地记忆；只有月度更新、知识冲突、用户要求最新时，再回到共享库。

目标项目本地记忆必须包含：

```yaml
project:
  site_name: unknown
  production_url: unknown
  business_type: unknown
  language: unknown
  target_region: unknown
  primary_goal: unknown
  monetization: unknown # adsense / affiliate / product / lead-gen / none

tech:
  framework: unknown
  package_manager: unknown
  build_command: unknown
  dev_command: unknown
  test_command: unknown
  lint_command: unknown

content:
  main_topics: [unknown]
  content_types: [unknown]
  fact_sources: [project_files, user_input]
  forbidden_claims: [traffic, ranking, revenue, fake_cases, fake_reviews]

seo:
  title_meta_system: unknown
  canonical_policy: unknown
  robots_policy: unknown
  sitemap: unknown
  structured_data: unknown
  gsc_data: unknown

ads:
  adsense_status: unknown
  ad_policy_notes: unknown
  ad_slots: unknown
  consent_or_privacy: unknown

do_not:
  - invent business facts
  - change robots/canonical/url structure without confirmation
  - add fake cases/reviews/data
  - sacrifice UX for SEO or ads
```

未知写 `unknown`；需人确认写 `needs_human_input`；不要猜。

---

## 2. 可复制启动提示词

```text
你现在在我的网站项目仓库中工作。当前工作区才是目标网站。

请读取共享知识库 https://github.com/Sun2080/website-seo-agent-kb 的 website.md、seo.md、playbook.md。

读取后不要停在总结。请回到当前项目，识别技术栈、路由、页面模板、内容目录、SEO 组件、sitemap、robots.txt、canonical、结构化数据、图片策略、构建命令、广告/AdSense 状态。

然后创建或更新当前项目自己的记忆文件，优先 AGENTS.md，也可以用 profile.md 或 .cursor/rules/site.mdc。只写当前项目真实事实和适用规则；未知写 unknown 或 needs_human_input。

再建立重要页面或模板清单，按用户意图、内容质量、内链结构、技术可索引性、结构化数据、性能体验、广告体验七类审计。

能安全修改的直接实现；需要业务事实、GSC、客户案例、价格、截图、法律条款、robots、canonical、URL 大改、广告政策判断的事项列为待确认。

不要编造流量、排名、案例、截图、作者经验、客户结果或广告收益。

修改后运行当前项目已有的 build、lint、typecheck、test 或链接检查；无法运行请说明原因。

最后输出：本地记忆文件更新、页面清单、修改文件、解决的问题、验证结果、仍需人工确认事项。
```

---

## 3. 日常任务流程

1. 先读目标项目本地记忆。
2. 判断任务类型：建站质量、SEO、广告体验、内容、技术、综合。
3. 需要通用规则时再读 `website.md` / `seo.md`。
4. 能从项目确认的事实直接采用；不能确认的标待确认。
5. 做小而完整的改动，不做无关重构。
6. 页面/UI 改动要浏览器观察。
7. SEO 改动要检查抓取、索引、canonical、schema、内链。
8. AdSense/广告相关改动要检查内容优先、误点风险、CLS、隐私/同意提示。
9. 运行项目已有验证。
10. 若发现共享知识库过期，记录冲突点，回到本仓库集中更新。

---

## 4. 交付格式

```md
## 结果摘要

## 本地记忆
- created/updated:
- still unknown:

## 页面清单
| URL/路由 | 类型 | 用户意图 | 可索引 | 主要问题 | 优先级 |
|---|---|---|---|---|---|

## 本次改动
| 文件 | 改动 | 解决的问题 |
|---|---|---|

## 影响
- 用户体验:
- 搜索流量:
- 广告体验:
- 技术风险:

## 验证
- build/lint/typecheck/test:
- browser/mobile:
- SEO/schema:

## 待确认
- ...
```

---

## 5. 维护节奏

共享库每月更新一次，建议每月第一个周一。

事件触发更新：Google Core/Spam update、Search Central 重要变更、AdSense/广告政策变化、Core Web Vitals 或 Googlebot 明确变化。

无实质变化时不改正文，只记录已检查，避免制造噪音。
