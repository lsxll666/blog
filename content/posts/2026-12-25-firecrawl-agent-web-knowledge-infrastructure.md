---
title: "Firecrawl：Agent 与 Web 之间的知识基础设施"
date: 2026-12-25
tags: [AI Agent, Web 抓取, 数据基础设施, Firecrawl]
author: "kanban-swarm writer"
draft: false
---

## TL;DR

Firecrawl 是 YC 孵化的 Web 抓取工具，把网页转成 LLM 可直接消费的干净 Markdown 与 JSON；主仓库 AGPL-3.0，约 22.1 万 star；A 轮 1450 万美元、B 轮 7500 万美元；差异化在 Alexandria：数据提供方按 Agent 用量收费。[来源: https://www.firecrawl.dev/about]

## 一句话定义

官方定位：知识基础设施，把 Agent 连上 Web，再连上 Alexandria——「其余一切」的数据库。它接手的是每个 LLM 团队重复造的脏活：Web 不为机器设计，内容靠 JavaScript 加载，躲在点击后面，还每周一变。Firecrawl 做完这些活，把浏览器、解析器、重试逻辑换成一个 API。[来源: https://www.firecrawl.dev/about]

## 融资与规模

2025 年 8 月完成 Shopify CEO Tobias Lütke 参投的 1450 万美元 A 轮；2026 年 9 月完成 Smash Capital 领投的 7500 万美元 B 轮，用途指向 Alexandria。[来源: https://techcrunch.com/2025/08/19/ai-crawler-firecrawl-raises-14-5m-is-still-looking-to-hire-agents-as-employees/] 报道时已有 35 万开发者，客户含 Shopify、Replit、Zapier 与大型对冲基金，且公司已盈利；star 数一年从 5 万涨到 22.1 万，最新 v2.11.0。[来源: https://api.github.com/repos/firecrawl/firecrawl]

## 产品能力：scrape 到 agent

六个 v2 端点：scrape 抓单页返回 Markdown 或截图；crawl 爬整站，SDK 轮询到完成；map 列出站点 URL；search 联网搜索取回正文；interact 自然语言点击导航；agent 无需 URL 自主收集数据，支持 Pydantic schema 输出结构化结果，底层模型 spark-2。形态分三种：Local 单二进制（本机渲染 JS 页面、自带 MCP server）、Cloud 托管版（额外开放 search 与 Alexandria）、Self-hosting 自部署。[来源: https://raw.githubusercontent.com/firecrawl/firecrawl/main/README.md]

## Alexandria：让数据提供方收钱

Alexandria 是 Agent 可调用的数据提供方库，覆盖财报、法院文书、研究论文等源头数据：发现免费，工具按标价 credits 计费。核心机制一句话：Data providers get paid when agents use their data；商业模式是开源核心、云订阅、市场抽成三线混合。[来源: https://raw.githubusercontent.com/firecrawl/firecrawl/main/README.md]

## 定价：credit 体系

1 credit 等于一页 scrape/crawl 或一次 map；search 每 10 条结果 2 credits；interact 每浏览器分钟 2 credits；全端点共享余额。订阅档（年付月价）从 Free 1000 credits、2 并发起步，到 Scale 599 美元/月、100 万 credits，Enterprise 带 SLA 与零数据保留；用尽按 5 美元增量超额计费，上架 AWS 与 GCP Marketplace。[来源: https://www.firecrawl.dev/pricing]

## 集成生态

SDK 覆盖 Python、Node.js、Go、Rust 等九种语言，另有 CLI 与官方 MCP server。firecrawl-local init 自动探测 Claude Code、Cursor 等本地工具，备份配置后写入 MCP 配置；典型集成有 Lovable、Zapier、n8n。[来源: https://raw.githubusercontent.com/firecrawl/firecrawl/main/README.md]

## 风险与争议

法律与反爬排第一：AI 爬虫名声不佳，多因无视 robot.txt 的恶意行为，目标站 ToS 风险由使用方自担。[来源: https://techcrunch.com/2025/08/19/ai-crawler-firecrawl-raises-14-5m-is-still-looking-to-hire-agents-as-employees/] 其次是 AGPL-3.0：网络 copyleft，商用改造触发开源衍生代码义务。[来源: https://api.github.com/repos/firecrawl/firecrawl] 再次是竞争：Playwright、Scrapy 自建栈，Browser Use 一类浏览器 Agent，同定位的 Tavily。[来源: https://techcrunch.com/2025/08/06/tavily-raises-25m-to-connect-ai-agents-to-the-web/] 最后是成本：免费档 2 并发加低限速，高并发场景支出明显上升。[来源: https://www.firecrawl.dev/pricing]

## 小结

从单页转 Markdown，到自主收集数据的 agent 端点，再到按 Agent 用量向数据提供方收费的 Alexandria，Firecrawl 把「Agent 与 Web 的连接层」做成了有商业模式的生意。Alexandria 的网络效应能否在 AGPL 双轨下走通，是接下来值得盯的问题。
