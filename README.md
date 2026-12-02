<h1 align="center">Rohit Yeluri</h1>
<p align="center"><b>AI Engineer · Columbus, OH · 5+ years</b><br/>
I ship production GenAI: agents, retrieval, and the cloud systems that keep them honest.</p>

<p align="center">
  <a href="https://rohityeluri.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Watch_it_like_a_show-E50914?style=for-the-badge&logo=netflix&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/rohitdv1999/bluewhale-genai"><img src="https://img.shields.io/badge/Featured_repo-bluewhale--genai-111?style=for-the-badge&logo=github&logoColor=white" alt="bluewhale-genai" /></a>
</p>


<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,ts,go,aws,azure,postgres,redis,kafka,elasticsearch,docker,kubernetes,spring,nodejs,react,githubactions&perline=8" alt="Tech I use" />
</p>

---

### Numbers I've moved

| | |
|---|---|
| **4 min → 40 s** | parts questions answered at AutoZone, by Bedrock agents with live inventory tools |
| **71% → 90%** | score on a 400-question eval suite that gates every AutoZone release |
| **3 s → 0.7 s** | case lookups at Wells Fargo, across ~40,000 dispute and chargeback cases a month |
| **152 s → 4 s** | full search-index rebuild on BluewhaleAI (38× faster) |
| **13 tools** | in the MCP server that lets any AI app use the BluewhaleAI platform |

### The work, season by season

<table>
<tr>
<td width="33%" valign="top">
<a href="https://rohityeluri.vercel.app/title/autozone"><b>AutoZone</b></a> · AI Engineer · 2026 – now<br/>
<sub>Store assistant on Amazon Bedrock agents and Step Functions. Grounded answers with sources, Redis caching, a 400-question eval suite.</sub>
</td>
<td width="33%" valign="top">
<a href="https://rohityeluri.vercel.app/title/wells-fargo"><b>Wells Fargo</b></a> · Software Engineer · 2025 – 2026<br/>
<sub>Event-driven Java 17 / Spring Boot and Node.js services for disputes and chargebacks, Kafka, secure document pipelines.</sub>
</td>
<td width="33%" valign="top">
<a href="https://rohityeluri.vercel.app/title/myntra"><b>Myntra</b></a> · Software Engineer · 2019 – 2022<br/>
<sub>Java microservices for orders, inventory and catalog, kept in sync with Kafka through peak sale days.</sub>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://rohityeluri.vercel.app/title/bluewhaleai"><b>BluewhaleAI</b></a> · built end to end<br/>
<sub>AI job-search platform: one gateway over Bedrock, Azure OpenAI and SageMaker, pgvector retrieval with traceable sources, LangGraph agents, MCP server. Core code: <a href="https://github.com/rohitdv1999/bluewhale-genai">bluewhale-genai</a>.</sub>
</td>
<td width="33%" valign="top">
<a href="https://rohityeluri.vercel.app/title/kv-store"><b>Distributed KV Store</b></a><br/>
<sub>Consensus, leader election, log replication and write-ahead-log durability with automatic recovery.</sub>
</td>
<td width="33%" valign="top">
<a href="https://rohityeluri.vercel.app/title/search-engine"><b>Crawler &amp; Search</b></a><br/>
<sub>Distributed web crawler and inverted-index search engine with ranking, caching and dedupe.</sub>
</td>
</tr>
</table>

### Open source

| Project | What it is | Built with |
|---|---|---|
| [**bluewhale-genai**](https://github.com/rohitdv1999/bluewhale-genai) | AI core of BluewhaleAI: hybrid RAG on pgvector, multi-provider LLM gateway, agents with human approval, eval gate in CI | Python · FastAPI · Bedrock · Azure OpenAI |
| [**bedrock-agent-workflows**](https://github.com/rohitdv1999/bedrock-agent-workflows) | Product-assistant agent: Bedrock tool use run by Step Functions, Lambda tools, human approval, Guardrails, least-privilege CDK | TypeScript · AWS CDK · Step Functions |
| [**llm-eval-gate**](https://github.com/rohitdv1999/llm-eval-gate) | Regression gate that blocks a release when LLM/RAG quality drops: fact, citation and refusal scorers, baselines, JUnit reports | Python · CI |
| [**mcp-career-tools**](https://github.com/rohitdv1999/mcp-career-tools) | MCP server with 13 job-search and resume tools: explainable matching, skill gaps, sponsorship and salary extraction | TypeScript · MCP |
| [**skills-graph**](https://github.com/rohitdv1999/skills-graph) | Skills knowledge graph that explains why a candidate fits a job, what is missing and how to close the gap | Python · Neo4j · Cypher |
| [**code-graph**](https://github.com/rohitdv1999/code-graph) | Maps Python/TypeScript repos into a call graph: callers, impact analysis, cycles, dead code, context packs for agents | Python · tree-sitter |
| [**dispute-events-service**](https://github.com/rohitdv1999/dispute-events-service) | Event-driven dispute and chargeback service: case state machine, transactional outbox to Kafka, retry topics, PAN masking | Java 21 · Spring Boot · Kafka |
| [**raft-kv**](https://github.com/rohitdv1999/raft-kv) | Distributed key-value store on Raft: leader election, log replication, CRC-checked write-ahead log with crash recovery | Go |
| [**crawl-search**](https://github.com/rohitdv1999/crawl-search) | Async crawler and search engine: polite frontier, robots.txt, dedupe, BM25 with phrase search and snippets | Python · asyncio · SQLite |

Every repo has tests and CI, and runs locally without cloud keys.

### What I build with

**GenAI & agents** — Amazon Bedrock (Agents, Guardrails) · Azure OpenAI · LangGraph · LangChain · MCP · RAG · embeddings · function calling · structured outputs · LLM evaluation · Langfuse<br/>
**Data** — PostgreSQL · pgvector · Redis · Elasticsearch · Neo4j · DynamoDB · Kafka<br/>
**Cloud** — AWS Lambda · Step Functions · API Gateway · EventBridge · SQS/SNS · S3 · ECS · IAM · KMS<br/>
**Backend** — Python · Java 17/21 · TypeScript · Node.js · Spring Boot · GraphQL · REST<br/>
**Shipping** — Docker · Kubernetes · GitHub Actions · OpenTelemetry · Jest · JUnit · Mockito

<details>
<summary>All 78 skills, by genre</summary>
<br/>

Browse them on the portfolio — every skill links to the projects it was used in: **[rohityeluri.vercel.app/#skills](https://rohityeluri.vercel.app/#skills)**

</details>

### Education

MS, Information Technology in Management — Cumberland University, Tennessee (2023 – 2025)<br/>
B.Tech, Electronics & Communication — JNTU Hyderabad

---

<p align="center"><sub>Every number above comes from shipped work. The portfolio tells each project as a short series, with a trailer and narrated episodes.</sub></p>
