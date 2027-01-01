<img src="assets/terminal.svg" width="100%" alt="Hi, I'm Qifan. M.S. CS at Georgia Tech, M.S. EE at USC. Backend (Java, Spring Boot) and LLM agents. Looking for SWE internships." />

<p align="left">
  <img src="https://komarev.com/ghpvc/?username=cqftx001&style=flat-square&color=2ea043&labelColor=0d1117&label=profile+views" alt="profile views" />
  <img src="https://img.shields.io/github/followers/cqftx001?style=flat-square&color=2ea043&labelColor=0d1117&label=followers" alt="followers" />
  <img src="https://img.shields.io/github/stars/cqftx001?style=flat-square&color=2ea043&labelColor=0d1117&label=stars&affiliations=OWNER" alt="stars" />
  <br>
  <a href="https://www.linkedin.com/in/kevin99213"><img src="https://img.shields.io/badge/linkedin-kevin99213-2ea043?style=flat-square&labelColor=0d1117&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <!-- 替换为你的求职邮箱 -->
<a href="mailto:qifanc666@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-Contact_Me-2ea043?style=flat-square&labelColor=0d1117&logo=gmail&logoColor=white" alt="Gmail" />
</a>
  <a href="https://leetcode.com/u/RoadtoValley/">
  <img src="https://img.shields.io/badge/LeetCode-RoadtoValley-2ea043?style=flat-square&labelColor=0d1117&logo=leetcode&logoColor=white" alt="LeetCode" />
</a>
  <a href="https://github.com/cqftx001">
  <img src="https://img.shields.io/badge/GitHub-cqftx001-2ea043?style=flat-square&labelColor=0d1117&logo=github&logoColor=white" alt="GitHub" />
</a>
</p>

---

### 🛠 Tech Stack

**Backend**  
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-DC382D?style=flat)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=flat)

**AI / LLM**  
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat&logo=spring&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Tool_Calling-000000?style=flat)
![RAG](https://img.shields.io/badge/RAG-Hybrid_Search-5A45FF?style=flat)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat&logo=postgresql&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white)

**Data & Infrastructure**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Alibaba Cloud OSS](https://img.shields.io/badge/Alibaba_Cloud-OSS-FF6A00?style=flat&logo=alibabacloud&logoColor=white)

**Languages & Frontend**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)

**Engineering**  
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat&logo=flyway&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit_5-25A162?style=flat&logo=junit5&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

### 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| 🌊&nbsp;[**Aquarius**](https://github.com/cqftx001/Aquarius) | High-concurrency short-video feed backend: hybrid push/pull following feed, parallel-recall recommendation with degradation, sharded Redis like counters with write-behind to MySQL, two-level video detail cache, isolated FFmpeg transcoding. Feeds and likes load-tested with k6 against comparison runs, with fault injection (killed consumer, Kafka outage, added latency). Hybrid fan-out: **5,001 → 1** feed writes for a post by a 5,000-follower creator in pull mode<br>高并发短视频 Feed 后端：推拉结合的关注流、带降级的多路召回推荐流、分片 Redis 点赞计数 + 异步落库、两级缓存的视频详情、隔离的转码服务。关注流、推荐流和点赞用 k6 做了对照压测，并做了故障注入（杀消费者、停 Kafka、注入延迟）；5,000 粉丝的作者切到拉模式后，单次发布的 Feed 写入从 **5,001 降到 1** | `Spring Boot 4` `Kafka` `Redis Cluster` `MySQL` `k6` |
| 🧭&nbsp;[**Polaris**](https://github.com/cqftx001/Polaris) | Crash-recoverable personal AI agent platform: its own agent runtime with a PostgreSQL execution journal, idempotent tool calls, a taint rule against prompt injection, three-layer memory, hybrid RAG with checked citations, LangGraph workflows, and MCP plugins. Notification delivered exactly once in **10 of 10** fault scenarios (in 5 of them the user is asked first); cross-session accuracy **17.5% → 95%** with full memory<br>可中断恢复的个人 AI Agent 平台：自研 Agent Runtime + PostgreSQL 执行日志、幂等工具调用、防提示注入的污点规则、三层记忆、带引用校验的混合检索 RAG、LangGraph 工作流和 MCP 插件。10 个故障场景中通知 **10/10** 恰好送达一次（其中 5 个会先询问用户）；完整记忆下跨会话正确率 **17.5% → 95%** | `Python` `FastAPI` `LangGraph` `PostgreSQL` `pgvector` `MCP` |

### 🤖 Agent Projects

| Project | What it does | Stack |
|---|---|---|
| ✂️&nbsp;[**Video&#8209;Clip&#8209;Agent**](https://github.com/cqftx001/video-clip-agent) | Video understanding and clipping agent: timestamped transcripts, citation-checked summaries, fixed-length clips picked by 0/1 knapsack and snapped to speech pauses, and a cross-video clip library with hybrid vector + keyword search (RRF)<br>视频理解与精剪 Agent：带时间戳的逐字稿、程序校验引用的总结、按目标时长用 0/1 背包挑句并对齐停顿的原声精剪，以及向量 + 关键词混合检索（RRF）的跨视频素材库 | `Spring Boot` `Spring AI` `pgvector` `FFmpeg` |
| 📚&nbsp;[**KnowledgeHub**](https://github.com/cqftx001/KnowledgeHub-2step-rag) | Local two-step RAG assistant for documents, with an evaluation harness (golden set, Hit@k, MRR, LLM judge)<br>本地两段式 RAG 文档问答，自带检索与回答质量评测（黄金集、Hit@k、MRR、LLM 评审） | `LangChain` `Ollama` `pgvector` `Streamlit` |

### 🧱 Backend & Full-Stack Projects

| Project | What it does | Stack |
|---|---|---|
| ⚓&nbsp;[**HarborDesk**](https://github.com/cqftx001/HarborDesk) | Freight-forwarding ops desk: per-container delivery confirmation with row locks and unique constraints, RabbitMQ TTL + dead-letter follow-ups, Redis cache-aside, and an LLM agent that looks up vessel ETAs via Playwright MCP<br>货代操作工作台：逐柜确认收货日（行锁 + 唯一约束）、RabbitMQ TTL + 死信触发超时跟进、Redis 旁路缓存，以及通过 Playwright MCP 查询船期的 LLM Agent | `Spring Boot 3` `MyBatis` `RabbitMQ` `Redis` `Spring AI` |
| 🏦&nbsp;[**BankX**](https://github.com/cqftx001/bankX)&nbsp;·&nbsp;[web](https://github.com/cqftx001/bankX-web) | Banking system with permission-based access control and role-scoped APIs; optimistic locking + retries for concurrent transfers, idempotency keys backed by a unique constraint<br>银行系统：基于权限的访问控制与按角色划分的接口；乐观锁 + 重试保证并发转账安全，唯一约束实现幂等 | `Spring Boot 4` `JPA` `Spring Security` `PostgreSQL` `React` |
| 🎒&nbsp;[**CampusHub**](https://github.com/cqftx001/CampusHub)&nbsp;·&nbsp;[web](https://github.com/cqftx001/CampusHub-Web) | Campus second-hand marketplace as a modular monolith: JWT with rotating refresh tokens, Redis-backed rate limiting, reservations with conflict handling, real-time chat over WebSocket<br>校园二手交易平台（模块化单体）：JWT + 轮换刷新令牌、Redis 登录限流、预约下单与冲突处理、WebSocket 实时聊天 | `Spring Boot 3` `PostgreSQL` `Redis` `React` `TypeScript` |

### 📊 GitHub Stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=cqftx001&theme=github_dark" />
    <img height="170" alt="GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=cqftx001&theme=github" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=cqftx001&theme=github_dark" />
    <img height="170" alt="Top languages" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=cqftx001&theme=github" />
  </picture>
</p>

---

<p align="center">U.S. Permanent Resident · Authorized to work without sponsorship.</p>
