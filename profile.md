# profile.md · 当前项目边界和共享知识库加载规则

版本：2026-04-28
职责：区分共享知识库与当前目标网站，定义项目档案字段、加载顺序、禁用项和需确认项。
不负责：通用建站细则、SEO 知识正文、外部 agent 执行手册。

---

## 0. 身份

共享知识库：

```yaml
knowledge_base_repo: https://github.com/Sun2080/website-seo-agent-kb
role: 多网站 agent 共享的建站与 SEO 运行时知识
contains: 判断框架、质量底线、审计流程、集中更新策略
does_not_contain: 具体网站业务事实、客户案例、GSC 数据、站点专属配置
```

目标网站：

```yaml
target_project: 当前 VSCode / Codex 工作区中的网站项目
role: 真正要开发、优化、写页面、改代码的网站
fact_sources: 当前项目文件 + 用户资料 + 当前站点一手数据 + 可验证外部资料
```

规则：不要把知识库当目标网站；不要根据知识库猜业务事实。目标网站应在自己的仓库维护本地 `profile.md`；本文件只提供字段和边界模板。

---

## 1. 加载顺序

1. `website.md`：通用建站质量底线。
2. `seo.md`：SEO 事实、红线、诊断流程；仅 SEO 任务或 SEO 相关风险时加载。
3. 目标项目本地 `profile.md`：当前项目事实和边界；最后加载，可覆盖默认值。若目标项目没有，按本文件模板创建。
4. `playbook.md`：只在需要复制给外部 agent 时读取。

---

## 2. 当前项目优先

所有实现以当前项目为准：

- 技术栈
- 路由
- 组件和样式系统
- 品牌语气
- 内容来源
- 业务事实
- SEO 组件和元数据策略
- 构建、测试、部署方式

共享知识库只提供通用方法。单个网站 agent 不为基础 SEO 临时外查；怀疑知识库过期时，记录冲突点并回到知识库集中更新。

---

## 3. 首次进入项目

先识别：

```text
package / lockfile / config
src / app / pages / routes / content / data / public
robots.txt / sitemap / feed / llms.txt
README / AGENTS / CLAUDE / cursor/copilot rules
SEO 组件、metadata、canonical、robots meta、schema、图片策略、analytics
build / dev / test / lint / typecheck 命令
```

建立页面/模板清单：

```md
| 路由/URL | 页面类型 | 模板/组件 | 用户意图 | 是否可索引 | 主要风险 | 优先级 |
|---|---|---|---|---|---|---|
```

至少覆盖：首页、产品/服务页、分类/列表页、详情/文章页、案例页、关于页、联系页、价格页、文档页、工具页、落地页、法律页。

识别 SEO 入口：

```text
title / meta description / canonical / robots meta
Open Graph / Twitter Card
h1-h3 / 内部链接 / 面包屑
sitemap / robots.txt / feed / llms.txt
结构化数据 / 图片 alt / 移动端布局
首屏核心内容是否在 HTML 中可见
```

---

## 4. 项目档案模板

未知写 `unknown`；需人确认写 `needs_human_input`；不要猜。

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

knowledge_base:
  repository: https://github.com/Sun2080/website-seo-agent-kb
  policy: shared_rules_only

business:
  primary_goal: unknown
  primary_conversion: unknown
  secondary_goals: [unknown]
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
  approved_fact_sources: [当前项目文件, 用户提供资料, 官方文档, 权威行业来源, 当前站点一手数据]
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

## 5. 禁止项

- 把知识库当成目标网站。
- 编造业务事实、案例、数据、客户评价。
- 擅自修改 robots.txt 核心规则。
- 擅自给重要页面加 noindex。
- 擅自改 URL 结构而不处理重定向。
- 删除重要页面。
- 强行套固定模板。
- 为 SEO 牺牲用户体验和安全。

---

## 6. 需人工确认

- robots.txt、canonical 策略、URL 结构。
- 删除、合并、重定向大量页面。
- 添加客户案例或评价。
- 声称排名、流量、收入、转化提升。
- 改隐私政策、条款、退款政策。
- 接入第三方跟踪脚本。
- 高风险行业结论：医疗、金融、法律、安全、投资。

---
