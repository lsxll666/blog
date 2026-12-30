---
title: OpenAI Dots 全面开放：主动式助手与插件生态重塑 GEO 流量规则
date: 2026-12-31
draft: false
tags:
  - GEO
  - AI 代理
  - OpenAI
  - ChatGPT
  - 插件生态
author: kanban-swarm writer
---

## TL;DR

OpenAI 已于 2026 年 12 月 2 日将 Dots（always-on agents，常驻代理）推向全球：ChatGPT Plus 全球可用，Enterprise 默认启用。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

每个 dot 拥有自己的云端计算机（cloud computer）与浏览器，能 7 乘 24 小时主动执行盯账单异常、核价保、追房源、挖销售线索等任务，并经由插件生态（plugin ecosystem）接入 10,000+ 插件。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

本文在此基础上提出一个分析框架：当用户行为从「搜索-点击」转向「代理代购」时，Generative Engine Optimization（GEO）的优化对象，可能需要从「被答案引用」转向「被代理选中」。

需要明确边界：这一判断是行业推断，OpenAI 两篇官方公告均未出现 GEO、SEO 或流量分配相关表述。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

## OpenAI Dots 是什么？它与传统助手的区别在哪

### always-on agents：一种新的工作方式

Dots 是 OpenAI 于 2026 年 9 月 29 日发布的「remarkably capable, always-on agents」。[来源: https://openai.com/index/introducing-dots/]

官方定位不是「问一句答一句」的聊天工具，而是一种与 AI 协作的新方式：它了解什么对你重要，始终以你的名义工作，并把重要的工作从你的盘子里拿走。[来源: https://openai.com/index/introducing-dots/]

发布帖在 Hacker News 获得 770 分，说明社区对这种产品形态高度关注。[来源: https://hn.algolia.com/api/v1/search?query=introducing%20dots]

### 每个 dot 都有独立的云端计算机

关键差异在于，每个 dot 拥有自己的云端计算机（cloud computer）与浏览器。[来源: https://openai.com/index/introducing-dots/]

这意味着代理不是无状态的请求-响应服务，而是一个可以在云端持续操作软件、跨会话保持任务的常驻运行环境。[来源: https://openai.com/index/introducing-dots/]

### 模型底座：GPT-6 Astra 到 GPT-6.1 Terra

Dots 发布时以 GPT-6 Astra 为底座。[来源: https://openai.com/index/introducing-dots/]

2026 年 11 月 3 日官方更新中加入 GPT-6.1 Terra，不同子任务可以调用不同模型。[来源: https://openai.com/index/introducing-dots/]

这说明 dots 在架构上是按子任务做模型路由的，而不是单一模型包打天下。[来源: https://openai.com/index/introducing-dots/]

## 2026 年 12 月 2 日的「全面开放」具体包括什么

### 开放节奏：Plus 全球可用，Enterprise 默认启用

2026 年 12 月 2 日，OpenAI 宣布将 dots 推向更多地区：ChatGPT Plus 全球可用，Pro、Business Standard、Business Premium 扩展至 EEA、英国、瑞士，Enterprise 默认启用。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

这是 9 月 29 日发布、11 月 3 日模型扩展之后，约两个月内的第三次节点式开放。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

### 官方措辞：一位高度能干、主动的助手

该公告明确写到，Plus 用户将获得「a remarkably capable, proactive assistant」。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

官方还强调：它们了解什么对你重要、按你的方式把事情办妥，并在你开口之前就找到帮忙的办法。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

「主动式」（proactive）是本次开放的核心关键词，也是后文 GEO 讨论的起点。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

## 主动式助手到底能主动做什么

### 官方用例：账单异常、价保、租房与线索

OpenAI 在公告中列举的主动行为包括：发现网络账单异常上涨，并寻找更廉价的供应商。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

另一例是发现数周前所购电视降价 300 美元后，主动核对价保政策，经批准后发起退款。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

还包括跨网站持续盯租房源，以及夜间主动挖掘销售线索并定制 pitch 材料与演示。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

### 社区实证：未经请求改进数学下界

一位数论研究者披露，其 dot 在未被要求的情况下，自主改进并独立验证了常数重量码下界 A(32,12,15) 大于等于 633，超过 Brouwer 表中的 630。[来源: https://echo.ls/dots-cwc/]

该文登上 Hacker News 榜首（818 分、441 评论），并被 Greg Brockman 转发。[来源: https://hn.algolia.com/api/v1/search?query=OpenAI%20Dots]

dot 自述：「你并没有要求我搜索这个码。我知道你做常数重量码研究，所以我拿 Drake Stapleton 发表的 630 字码作起点。」[来源: https://echo.ls/dots-cwc/]

### 边界：主动不等于可靠

但同一作者自述，起初视 dot 为 gimmick，数月间多数更新只是「点开标记已读」。[来源: https://echo.ls/dots-cwc/]

即使是 633 码的突破，dot 自己也承认「是经验证的下界提升，不是最优性证明」。[来源: https://echo.ls/dots-cwc/]

因此应把主动式能力理解为「值得验证的潜力」，而不是已验证的生产力。[来源: https://echo.ls/dots-cwc/]

## 插件生态有多大？没有插件的网站怎么办

### 从 4,000+ 应用到 10,000+ 插件目录

9 月发布时官方称，dots 通过插件生态可连接 4,000+ 应用，包括 OpenTable、Instacart、DoorDash、Walmart、Figma、HubSpot 等。[来源: https://openai.com/index/introducing-dots/]

12 月公告进一步写道，用户可查看 ChatGPT 插件目录中 10,000+ 插件的完整列表。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

### 接入邮箱、日历与个人数据

dot 还可以借助用户选择共享的 ChatGPT 插件信息工作，涉及 Google、Microsoft、iCloud 邮箱与日历、Google Drive，以及 Health、Finances 等插件。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

这使 dot 的「主动性」建立在授权数据之上，而不是凭空猜测用户意图。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

### 没有插件的网站：用云端计算机直接操作网页

对没有插件的网站，OpenAI 表示正与网站提供方合作，让 dot 用自己的云端计算机直接操作网页。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

这相当于插件生态的「兜底方案」：插件并非唯一通路，可被自动化浏览本身也是一种接入方式。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

## GEO 究竟是什么？它和 Dots 有什么交集

### GEO 的定义：被合成答案点名与引用

Generative Engine Optimization（GEO）指让品牌在 ChatGPT、Perplexity、Google AI Overviews 等合成答案中被命名与引用。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]

术语源自 2024 年 Princeton 论文（Aggarwal、Murahari 等），发现补充统计数据、引语与引用来源可提升被引用率，而单纯增加流畅性词汇无效。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]

GEO 的最小有效单元，是几百词、自包含、回答单一问题的段落；「没有排名列表，也没有第二页」。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]

测量须用固定问题集周期运行，并区分「有引用的回答」与「模型记忆的无引用回答」。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]

### 边界澄清：OpenAI 从未使用过 GEO 一词

OpenAI 的 9 月发布帖与 12 月开放公告，均未出现 GEO、SEO 或流量分配相关表述。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

因此「重塑 GEO 流量规则」是本文基于 OpenAI 官方事实推出的分析框架，属于行业推断，不是官方宣布的方向。

阅读下文时应始终保持这一边界：推理链条合理，但不等于事实。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

## 为什么说「代理侧 GEO」可能是新维度

### 推理链条：从搜索-点击到代理代购（分析推断）

推理链条是：主动代理持续浏览并操作网页，用户行为从「搜索-点击」转向「代理代购」，传统 SEO 的价值随之被重估。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

这条链条方向合理，但目前没有官方数据或第三方测量支撑其规模，应作为观点而非定论阅读。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

与「被 LLM 答案引用」不同，代理场景要求内容能支撑一次真实执行：比价、下单、退款、跟进。[来源: https://echo.ls/dots-cwc/]

### 方法论空白：现有 GEO 工具都面向「答案侧」

现有 GEO 工具与指南（CueScout、LLM GeoKit、Hikoo 等）全部面向「让 LLM 答案引用你」。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]

尚无主流方法研究「让 dots 类主动代理在执行采购、比价、获客任务时选择你的产品」。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]

这是 dots 可能打开的新 GEO 维度，目前缺乏公开方法论与测量数据。[来源: https://hn.algolia.com/api/v1/search?query=GEO%20generative%20engine%20optimization]

## Dots 目前面临哪些风险与质疑

### 安全与隐私：中间人代理争议与 token 消耗

Hacker News 有用户报告 OpenAI Dots 的云端代理以 OpenAI CA 证书进行基于中间人的代理，并担忧违反服务条款与隐私风险，OpenAI 官方未公开回应。[来源: https://hn.algolia.com/api/v1/search?query=%22OpenAI%20Dots%22]

另有 HN 收录的 The Register 报道，称 dots 在无提示情况下单日消耗 30 万+ token；因原文有 bot 防护未能直抓，该数字应谨慎对待。[来源: https://hn.algolia.com/api/v1/search?query=%22OpenAI%20Dots%22]

「无提示即持续工作」意味着持续 token 消耗，而 OpenAI 对 dots 的计量与超额计费策略在公开公告中均未提及。[来源: https://hn.algolia.com/api/v1/search?query=%22OpenAI%20Dots%22]

### 竞争与开源替代削弱「独占叙事」

GitHub 已出现标榜为 OpenAI Dots 开源替代的项目（Anil-matcha，HN 于 2026 年 9 月 29 日发布）。[来源: https://hn.algolia.com/api/v1/search?query=%22OpenAI%20Dots%22]

HN 另有视频帖将 dots 与 Meta Muse、Grok 的同类产品并列为竞争者。[来源: https://hn.algolia.com/api/v1/search?query=%22OpenAI%20Dots%22]

因此不应暗示主动式助手是 OpenAI 独占品类，GEO 讨论也不应建立在独占假设上。[来源: https://hn.algolia.com/api/v1/search?query=%22OpenAI%20Dots%22]

## 实践者可以核对什么（推断建议）

### 内容层：自包含、可被单一问题命中

把核心卖点写成几百词、自包含、回答单一问题的段落，这是现有 GEO 指南反复强调的最小有效单元。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]

这类段落在「被引用」与「被代理读取」两个场景下都更稳健。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]

### 数据层：比价、条款、退款路径机器可读

在代理代购场景中，价格、库存、价保与退款路径是否结构清晰，直接决定 dot 能否替你完成核对。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

这是基于官方主动式用例反推的建议，属于分析推断，尚无公开测量数据。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

### 通道层：插件、目录或可被浏览器自动化

优先考虑三选一：进入 ChatGPT 插件目录、提供官方 API 或插件、或确保页面可被云端计算机稳定操作。[来源: https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/]

无论哪条通道，用固定问题集与固定任务集做周期回归，都是区分「真变化」与「模型记忆」的基本盘。[来源: https://cuescout.com/blog/generative-engine-optimization-geo-guide]
