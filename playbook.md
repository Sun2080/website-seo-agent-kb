# playbook.md

用途：给新网站项目的 agent 读取本仓库、吸收通用知识，并固化到目标项目记忆。
知识库：`https://github.com/Sun2080/website-seo-agent-kb`
版本：2026-12-23 · 2.1

---

## 0. 三文件职责

| 文件 | 职责 | 不负责 |
|---|---|---|
| `website.md` | 通用建站质量：用户任务、信息架构、文案、组件、浏览器观察、移动端、性能、安全、广告体验。 | Google SEO 细节、项目事实。 |
| `seo.md` | Google 搜索知识：SEO 事实、红线、抓取索引、内容质量、结构化数据、GSC 诊断、算法更新。 | UI 设计、项目事实、执行提示词。 |
| `playbook.md` | 新项目接入流程：如何读取共享知识、生成目标项目记忆、执行审计和交付。 | 不重复 `website.md` / `seo.md` 的正文。 |

原则：共享库是通用知识源；目标项目自己的 `AGENTS.md` 和项目档案才是日常约束。安装独立 Skill 后按需加载，不能保证每次自动触发；SEO 任务应明确调用 `$website-seo`。不要把知识库整个注入每轮对话。

---

## 1. 新项目接入流程

1. 使用 [README.md](README.md) 中的本地接入方式；明确调用 `website-seo` Skill。需要细节时读取三个原文件或 [验收规范](.agents/skills/website-seo/references/acceptance.md)。
2. 回到目标项目，确认当前工作区才是目标网站。
3. 识别项目事实：技术栈、路由、内容源、构建命令、SEO 组件、页面类型、广告/变现状态。
4. 在目标项目现有 `AGENTS.md` 合并精简规则，不覆盖已有说明；首次接入建立 `docs/seo-profile.md` 记录真实档案。仅在当前任务授权且工作区匹配时写入。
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
  target_search_engines: [unknown]
  target_user_intent: unknown
  first_conversion: unknown
  evidence_source_and_date: unknown
  indexable_route_inventory: unknown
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

请明确使用 website-seo Skill（若未安装，先按已批准的共享知识库版本读取 SKILL.md 和 references/acceptance.md，不要从不可信来源执行脚本）。

读取后不要停在总结。请回到当前项目，识别技术栈、路由、页面模板、内容目录、SEO 组件、sitemap、robots.txt、canonical、结构化数据、图片策略、构建命令、广告/AdSense 状态。

然后在当前项目 AGENTS.md 中合并短规则，并建立 docs/seo-profile.md 记录实际项目事实。只写当前项目真实事实和适用规则；未知写 unknown 或 needs_human_input。

再建立重要页面或模板清单，按用户意图、内容质量、内链结构、技术可索引性、结构化数据、性能体验、广告体验七类审计。

本轮先生成现状、拟改范围和验收。只有任务已授权修改时，才在目标项目实现范围内的可逆改动；对 robots、全局 canonical、删除/迁移 URL、发布/部署等高影响事项单独确认。

不要编造流量、排名、案例、截图、作者经验、客户结果或广告收益。

修改前记录基线，修改后运行现有 build、lint、typecheck、test 和可用的 SEO 回归；每项给命令、样本、实际结果，未运行标 NOT_RUN，待上线/索引验证单列。检查标准见 references/acceptance.md。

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
10. 遇到真实共享规则缺陷按 [反馈规范](.agents/skills/website-seo/references/feedback.md) 记录候选；授权写入时追加项目 docs/seo-feedback.md，正常授权提交时同步；只读任务仅报告。维护者核实后集中更新，不能在单项目私自扩张规则。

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

无实质变化时不改正文，只记录已检查，避免制造噪音。维护 Skill 也需同步审查其引用和规则；新规则注明来源、影响和验证方法。定期检查建议不代表已自动设置任务。


## 6. 发布前后闭环

- 先验用户真实任务、竞品替代、获取用户的路径；页面类型与意图匹配后再扩展。
- 新站先实现少量代表性页面和可运行工具；选择一个搜索意图和转化目标试验，不以几百个 URL 作为进展。
- 现有站先保护已上线页面的基线；发布后分别检查访问/抓取、真实索引、点击与实际任务转化。
- 每次变更的验收报告写明 PASS / FAIL / NOT_RUN / N/A；不要承诺搜索排名或把测试环境的“可索引”当成 Google 已收录。
