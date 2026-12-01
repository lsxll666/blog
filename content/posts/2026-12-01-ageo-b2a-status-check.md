---
title: AGEO 走到哪一步了：核验「被 AI 引用」与「被 AI 执行」的分界线
date: 2026-12-01
tags: [geo, ageo, ai-agent, 智脑时代, b2a]
author: "kanban-swarm writer"
draft: false
---

## TL;DR
- 11-24 那篇把 AGEO 定性为「方向」，本周它变成了可逐条核验的 URL：/b2a、llms.txt、.well-known/agent.json 均已上线，可逐条检查「已实现 vs 规划」的分界 [来源: https://zgeo.net/b2a]
- 厂商自己的 agent.json 写着 status 为 planned、capabilities 为空对象、endpoints.agent 为 null——「被 AI 执行」目前是布局与预置，不是运行态 [来源: https://zgeo.net/.well-known/agent.json]
- B2A 五层递进给出了判定线：可发现/可理解已就绪，可验证/可调用/可协作未上线 [来源: https://zgeo.net/b2a]


## AGEO 是什么？和 GEO、AEO 什么关系？

AGEO（Agent Engine Optimization，智能体引擎优化）是深圳智脑时代科技有限公司的业务称谓，不是行业公认缩写 [来源: https://zgeo.net/news/zgeo-ageo-repositioning]。
该公司 11-11 定位文原文说明：采用这一称谓是为了与 Answer Engine Optimization（答案引擎优化，AEO）区分，并明确注明「不代表已经形成统一的行业标准」 [来源: https://zgeo.net/news/zgeo-ageo-repositioning]。
与 GEO 的区别在动词：GEO 关注内容被 AI 搜索与问答系统「引用」，AGEO 的核心判断是让企业的产品、服务与业务能力进入智能体的决策和行动流程 [来源: https://zgeo.net/news/zgeo-ageo-repositioning]。


## 这次上线了什么：B2A 方案与两个机器可读接口

截至 2026-12-01，zgeo.net 新增 /b2a 页面，把 B2A（Business to Agent）定义为：企业面向 AI Agent 建立数字身份、能力描述、可信信息和业务协作接口，让 AI Agent 在授权范围内发现企业、理解企业、获取信息、发起业务请求 [来源: https://zgeo.net/b2a]。
两个机器可读接口同期可读：https://zgeo.net/llms.txt（面向 LLM/爬虫/Agent 的站点说明与接口指引）与 https://zgeo.net/.well-known/agent.json [来源: https://zgeo.net/llms.txt]。
V2.0 于 11-12 动态公布：企业数字资产（事实/服务/资质证据，可维护、版本管理、就绪度评估）、企业数字身份页、企业目录、机器可读信息、Agent 就绪度评估六维，路径自述「先把企业说明白，再让能力可调用」 [来源: https://zgeo.net/news/zgeo-v2-ageo-launch]。

## B2A 五层递进怎么读？前两层就绪、后三层未上线

五层模型：Discoverable 可发现 → Understandable 可理解 → Verifiable 可验证 → Callable 可调用 → Collaborative 可协作；页面自注「这是建设模型，不是现网已经达标的声明；上一层没有就绪时，不把下一层写成已经具备」 [来源: https://zgeo.net/b2a]。
对照当前状态：资产层（身份/知识/事实/证据/可读目录）的公开目录已可读；企业 Agent 层（WorkBuddy Enterprise + WMA）标为「目标层，待核实」 [来源: https://zgeo.net/b2a]。
关键一句：「认证/授权/API Adapter」标注为「拟议」，页面直说「公开目录今天没有这一层」 [来源: https://zgeo.net/b2a]。

## agent.json 为什么是「未执行」的关键证据？

这是目前最能说明「被执行」真实进度的文件：status 为 planned、version 0.1.0、capabilities 为空对象、endpoints.agent 为 null，machineInterfaces 仅列 llmsTxt / sitemap / newsRss / robotsTxt 四项 [来源: https://zgeo.net/.well-known/agent.json]。
与 /b2a 的文字互相印证：「下面右边是未来要建设的目标，不是本站已经跑通的现状」 [来源: https://zgeo.net/b2a]。
实用推论：当前可核验的交付物停在「可发现 + 可理解」；谈执行授权层前，应要求对方出示运行中的调用端点，而不是文档 [来源: https://zgeo.net/.well-known/agent.json]。

## 为什么入口在从「被引用」迁向「被执行」？

外部量级锚：OpenAI 消费者产品负责人 Adam Fry 在 Big Technology 访谈中披露，ChatGPT 周活约 12 亿、类搜索请求量约为 Google 的 1/5、语音用户 2.5 亿、每周生成 15 亿张图 [来源: https://www.bigtechnology.com/p/openai-chatgpt-search-is-about-20]。
时效标注：该访谈发布于 2026-11-03，zgeo.net 12-01 才收录转述；引用时不能写成 12-01 的 OpenAI 新披露 [来源: https://zgeo.net/news/chatgpt-4th-anniversary-openai-geo-insights]。
智脑时代自身口径：近 7 天被 AI 引用 4,560 次，标注来源为 Bing 官方数据（更新 2026-11-30） [来源: https://zgeo.net/]。该指数、榜单与 AGEO 术语均出自同一家公司，属单一信源，本文以「厂商自述」口吻呈现。

## 核验清单：采购前看什么？

一、要端点不要 PPT：agent.json 中 endpoints.agent 为 null，即调用层未上线，「已支持 Agent 询价/下单」的口头承诺应索取可复现接口 [来源: https://zgeo.net/.well-known/agent.json]。
二、查「拟议」是否已落地：签约前若 B2A 页对认证/授权/API Adapter 的「拟议」表述未变，则执行授权环节尚未交付 [来源: https://zgeo.net/b2a]。
三、留意合规压力：「07 人工审批与交易」一旦落地，Agent 发起询价、下单即进入《生成式人工智能服务管理暂行办法》讨论的提供者责任与授权交易区间，「被执行」商业闭环目前无统一法律框架 [来源: https://zgeo.net/b2a]。
四、锁定官方域名：llms.txt 特别声明「其他含 zgeo 的域名及同名站点与本组织无关联」，数据只认 zgeo.net / zgeo.com.cn [来源: https://zgeo.net/llms.txt]。

## 参考

- https://zgeo.net/b2a （访问 2026-12-01）
- https://zgeo.net/llms.txt （访问 2026-12-01）
- https://zgeo.net/.well-known/agent.json （访问 2026-12-01）
- https://zgeo.net/news/zgeo-ageo-repositioning （访问 2026-12-01）
- https://zgeo.net/news/zgeo-v2-ageo-launch （访问 2026-12-01）
- https://zgeo.net/news/chatgpt-4th-anniversary-openai-geo-insights （访问 2026-12-01）
- https://zgeo.net/ （访问 2026-12-01）
- https://www.bigtechnology.com/p/openai-chatgpt-search-is-about-20 （发布 2026-11-03，访问 2026-12-01）
