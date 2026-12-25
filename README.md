<!-- Header banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Hi,%20I'm%20Qifan%20%F0%9F%91%8B&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=M.S.%20CS%20@%20Georgia%20Tech%20-%20Backend%20and%20LLM%20Agents&descAlignY=58&descSize=16" alt="header" />
</p>

<!-- Typing intro -->
<p align="center">
  <a href="https://github.com/cqftx001">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3000&pause=800&color=4FC3F7&center=true&vCenter=true&width=640&lines=High-concurrency+backends+with+Java+%26+Spring+Boot;Kafka+%C2%B7+Redis+Cluster+%C2%B7+MySQL+%C2%B7+PostgreSQL;LLM+agents%3A+tool+calling%2C+memory%2C+RAG;Load-tested+with+k6%2C+fault-injected+on+purpose" alt="typing intro" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=cqftx001&style=flat-square&color=4FC3F7&label=Profile+Views" alt="profile views" />
  <img src="https://img.shields.io/github/followers/cqftx001?style=flat-square&color=4FC3F7&label=Followers" alt="followers" />
  <img src="https://img.shields.io/github/stars/cqftx001?style=flat-square&color=4FC3F7&label=Stars&affiliations=OWNER" alt="stars" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/kevin99213"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

---

### 🧑‍💻 About Me

- 🎓 M.S. in Computer Science at **Georgia Tech** (Jan 2027 – Dec 2028) · M.S. in Electrical Engineering, **USC** (2023)
- ⚙️ Backend-focused: **Java · Spring Boot**, caching, messaging, consistency under failure
- 🤖 Building **LLM agents**: agent loops, tool calling (MCP), memory, RAG and evaluation
- 🔍 I measure what I build: load tests against a baseline, fault injection, and written-down limits
- 💼 Looking for **Software Engineering Internships** · U.S. Permanent Resident, no sponsorship needed

### 🛠 Tech Stack

**Backend**  
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-DC382D?style=flat)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-005571?style=flat)

**AI / LLM**  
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
| 🎬 [**StreamHub**](https://github.com/cqftx001/StreamHub) | High-concurrency short-video feed backend: hybrid push/pull following feed, parallel-recall recommendation with degradation, sharded Redis like counters with write-behind to MySQL, two-level video detail cache, isolated FFmpeg transcoding. Every core feature load-tested with k6 against a baseline and fault-injected (killed consumers, Kafka outage, added latency). Hybrid fan-out: **5,001 → 1** feed writes per post<br>高并发短视频 Feed 后端：推拉结合的关注流、带降级的多路召回推荐流、分片 Redis 点赞计数 + 异步落库、两级缓存的视频详情、隔离的转码服务。每个核心功能都用 k6 对照基线压测，并做了故障注入（杀消费者、停 Kafka、注入延迟）；推拉结合后单次发布的 Feed 写入从 **5,001 降到 1** | `Spring Boot 4` `Kafka` `Redis Cluster` `MySQL` `k6` |
| 🧭 [**Polaris**](https://github.com/cqftx001/Polaris) 🚧 | Personal learning agent: a self-built single-agent runtime (agent loop, tool calling, context engineering, permissions), three-layer memory, and LangGraph workflows for lecture study and topic research. In progress<br>个人学习 Agent：自研单 Agent 运行时（Agent 循环、工具调用、上下文工程、权限），三层记忆，以及用 LangGraph 编排的课程学习和专题调研工作流；开发中 | `Python` `FastAPI` `LangGraph` `PostgreSQL` `Redis` |
| ✂️ [**Video-Clip-Agent**](https://github.com/cqftx001/video-clip-agent) | Video understanding and clipping agent: timestamped transcripts, citation-checked summaries, fixed-length clips picked by 0/1 knapsack and snapped to speech pauses, and a cross-video clip library with hybrid vector + keyword search (RRF)<br>视频理解与精剪 Agent：带时间戳的逐字稿、程序校验引用的总结、按目标时长用 0/1 背包挑句并对齐停顿的原声精剪，以及向量 + 关键词混合检索（RRF）的跨视频素材库 | `Spring Boot` `Spring AI` `pgvector` `FFmpeg` |
| ⚓ [**HarborDesk**](https://github.com/cqftx001/HarborDesk) | Freight-forwarding ops desk: per-container delivery confirmation with row locks and unique constraints, RabbitMQ TTL + dead-letter follow-ups, Redis cache-aside, and an LLM agent that looks up vessel ETAs via Playwright MCP<br>货代操作工作台：逐柜确认收货日（行锁 + 唯一约束）、RabbitMQ TTL + 死信触发超时跟进、Redis 旁路缓存，以及通过 Playwright MCP 查询船期的 LLM Agent | `Spring Boot 3` `MyBatis` `RabbitMQ` `Redis` `Spring AI` |

### 🧱 Full-Stack Projects

| Project | What it does | Stack |
|---|---|---|
| 🏦 [**BankX**](https://github.com/cqftx001/bankX) · [web](https://github.com/cqftx001/bankX-web) | Banking system with permission-based access control and role-scoped APIs; optimistic locking + retries for concurrent transfers, idempotency keys backed by a unique constraint<br>银行系统：基于权限的访问控制与按角色划分的接口；乐观锁 + 重试保证并发转账安全，唯一约束实现幂等 | `Spring Boot 4` `JPA` `Spring Security` `PostgreSQL` `React` |
| 🎒 [**CampusHub**](https://github.com/cqftx001/CampusHub) · [web](https://github.com/cqftx001/CampusHub-Web) | Campus second-hand marketplace as a modular monolith: JWT with rotating refresh tokens, Redis-backed rate limiting, reservations with conflict handling, real-time chat over WebSocket<br>校园二手交易平台（模块化单体）：JWT + 轮换刷新令牌、Redis 登录限流、预约下单与冲突处理、WebSocket 实时聊天 | `Spring Boot 3` `PostgreSQL` `Redis` `React` `TypeScript` |
| 📚 [**KnowledgeHub**](https://github.com/cqftx001/KnowledgeHub-2step-rag) | Local two-step RAG assistant for documents, with an evaluation harness (golden set, Hit@k, MRR, LLM judge)<br>本地两段式 RAG 文档问答，自带检索与回答质量评测（黄金集、Hit@k、MRR、LLM 评审） | `LangChain` `Ollama` `pgvector` `Streamlit` |

### 🎓 Coursework & Early Projects

| Project | What it does | Stack |
|---|---|---|
| 🎣 [**Discord Fish Game**](https://github.com/cqftx001/DiscordFishgame-with-Integrated-AIChatbot-Backend) · [bot](https://github.com/cqftx001/Discord-Fishgame-with-Integrated-AI-Chatbot-Frontend) | Discord fishing game bot with an integrated AI chatbot<br>集成 AI 聊天的 Discord 钓鱼小游戏机器人 | `Python` `Laravel` |
| ☁️ [**Web Cloud Storage**](https://github.com/cqftx001/Web-Cloud-Storage-App) | File storage, notes and credential manager with Spring Security and Selenium tests<br>文件存储、笔记和网站凭据管理，Spring Security 鉴权，Selenium 自动化测试 | `Spring Boot` `MyBatis` `Thymeleaf` |
| 👥 [**Employee Manager**](https://github.com/cqftx001/Employee_Manager_App) | CRUD app for employee records with search and filters<br>员工信息增删改查，支持搜索筛选 | `Spring Boot` `MongoDB` `React` |
| 🔌 [**EE450 Socket Programming**](https://github.com/cqftx001/EE450-SocketProgramming) | Multi-server course lookup system with authentication over TCP/UDP<br>多服务器课程查询系统，含 TCP/UDP 通信与登录认证 | `C++` |
| 📈 [**EE559 Machine Learning**](https://github.com/cqftx001/EE559-Machine-Learning-I-Supervised-Method) · [Pattern Recognition](https://github.com/cqftx001/Mathematical-Pattern-Recognition-for-Human-Motion) | Supervised learning coursework and human-motion classification with PCA<br>监督学习课程作业，以及基于 PCA 的人体动作分类 | `Python` |
| ☕ [**CSCI455**](https://github.com/cqftx001/CSCI455) | Data structures programming assignments (MineSweeper, hash table, …)<br>数据结构编程作业（扫雷、哈希表等） | `Java` |

### 📊 GitHub Stats

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=cqftx001&theme=tokyonight" alt="profile details" />
</p>

<p align="center">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=cqftx001&theme=tokyonight" alt="stats" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=cqftx001&theme=tokyonight" alt="top langs" />
</p>

<p align="center">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=cqftx001&theme=tokyonight" alt="repos per language" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=cqftx001&theme=tokyonight&utcOffset=-8" alt="productive time" />
</p>

<!-- Contribution snake: generated by .github/workflows/snake.yml into the "output" branch -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cqftx001/cqftx001/output/github-snake-dark.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/cqftx001/cqftx001/output/github-snake.svg" />
  </picture>
</p>

<!-- Footer -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" alt="footer" />
</p>
