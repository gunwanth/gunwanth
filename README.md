<p align="center">
  <img src="profile-assets/profile-intro.gif" width="960" alt="Gunvanth Madabattula, Full Stack AI Engineer at AAVI Labs" />
</p>

<p align="center">
  <a href="https://gunvanth.duckdns.org/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-2563EB?logo=googlechrome&amp;style=for-the-badge&amp;logoColor=white" /></a>
  <a href="https://gunvanth.duckdns.org/?space=wiki"><img alt="Architecture wiki" src="https://img.shields.io/badge/Architecture%20Wiki-284771?logo=gitbook&amp;style=for-the-badge&amp;logoColor=white" /></a>
  <a href="https://gunvanth.duckdns.org/Gunvanth_Madabattula_Resume.pdf"><img alt="Resume" src="https://img.shields.io/badge/Resume-334B68?logo=readthedocs&amp;style=for-the-badge&amp;logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/gunvanth-m/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&amp;style=for-the-badge&amp;logoColor=white" /></a>
  <a href="mailto:gunvanth752004@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?logo=gmail&amp;style=for-the-badge&amp;logoColor=white" /></a>
</p>

[Projects](#profile-projects) · [Evals](#profile-evals) · [Wiki](#profile-wiki) · [Stack](#profile-stack) · [Experience](#profile-work) · [Connect](#profile-connect)

<a name="profile-about"></a>

## ![About](profile-assets/about.gif)

**Full Stack AI Engineer at AAVI Labs** · Visakhapatnam, India

I build agentic retrieval-augmented generation (RAG) systems, knowledge-graph applications, and the full-stack products that run them. My work spans retrieval and tool orchestration, LLM evaluation, backend APIs, and production delivery. I use rubrics to score generated answers, deterministic checks to verify numbers and state changes, and human approval for sensitive writebacks.

<a name="profile-projects"></a>

## ![Projects and artifacts](profile-assets/projects.gif)

| Project | What I built | Links |
| --- | --- | --- |
| **Enterprise Agentic RAG & Evaluation** | Multi-stage document retrieval with semantic chunking, vector search, query decomposition, and a rubric-based quality gate for enterprise answers. | [Case study](https://gunvanth.duckdns.org/?space=agentic-rag-chatbot) |
| **StockGenius / AskGenius** | Tool-calling market research, SSE streaming, numeric verification, 6+ broker OAuth integrations, and offline-resilient WebSocket and IndexedDB sync. | [Case study](https://gunvanth.duckdns.org/?space=stockgenius-ai-trading) |
| **AAVI Labs Enterprise Platform** | 25+ product and Center of Excellence routes, AI product showcases, and a Firebase / Azure publishing workflow. | [Case study](https://gunvanth.duckdns.org/?space=aavi-labs-service-platform) · [Live site](https://aavilabs.com/) |
| **DataX / DataGlow.ai** | SAP BW modernization proof of concept using a ReAct workflow for ontology lookup, DuckDB batch rules, and human approval before S/4HANA writeback. | [Case study](https://gunvanth.duckdns.org/?space=datax-enterprise-semantic-platform) |
| **Deskhand / ULTRON** | Sandboxed computer-use proof of concept with a fast intent router, a multi-step planner, four-stage action validation, audit receipts, and a persistent API call budget. | [Case study](https://gunvanth.duckdns.org/?space=deskhand-ultron-computer-agent) |
| **ThinkOva / LvlUp** | EdTech commerce and learning integrations with dual-database failover, Cashfree webhook verification, enrollment checks, and automated checkout reminders. | [Case study](https://gunvanth.duckdns.org/?space=thinkova-edtech-platform) · [Live site](https://www.thinkova.ai/) |
| **SAP Supply Chain Control Plane / Rootwise** | Neo4j Graph-RAG for supplier-delay impact analysis, typed evidence with SAP table provenance, and a cost-variance analysis workspace. | [Case study](https://gunvanth.duckdns.org/?space=sap-supply-chain-graph-rag) |
| **NexaCore / AI Rule Builder / Sentinel** | ReAct chat with persistent PostgreSQL retrieval, a visual rule designer and simulation lab, validated Agent Data Protocol (ADP) exports for supervised fine-tuning, and phishing detection for email and SMS. | [Case study](https://gunvanth.duckdns.org/?space=nexacore-adp-sentinel) · [NexaCore](https://github.com/gunwanth/FuboticsAI) · [Rule builder](https://github.com/gunwanth/RuleManagement) · [Sentinel / SafeChat](https://github.com/gunwanth/Safechat_Intelligent_Messaging_System) |
| **Portfolio and Engineering Wiki** | React and FastAPI portfolio with interactive pipeline traces, architecture decision records, benchmark notes, and a static résumé fallback. | [Repository](https://github.com/gunwanth/web_portfolio-main) · [Portfolio](https://gunvanth.duckdns.org/) |

<details>
<summary>Earlier projects and other repositories</summary>

- [Automated EDA and preprocessing](https://github.com/gunwanth/EDA-project) — Streamlit workbench for interactive data exploration, imputation, outlier detection, feature engineering, and PCA. Fork of Yashwanth1026/EDA.
- [Disease Analyzer](https://github.com/gunwanth/Disease_Analyzer) — symptom-based ensemble ML project.
- [MERN Stock Tracker](https://github.com/gunwanth/stock_tracker) — stock search, historical charts, and authenticated watchlists.
- [Agent Data Protocol fork](https://github.com/gunwanth/agent-data-protocol) · [Invoice Memory System](https://github.com/gunwanth/invoice-memory-system) · [Google Play Store Analytics](https://github.com/gunwanth/Google_PlayStore_data_analytics) · [Smart Traffic Flow Analyzer](https://github.com/gunwanth/Smart_Traffic_flow_Analyzer).
- [All repositories](https://github.com/gunwanth?tab=repositories)

</details>

<a name="profile-evals"></a>

## ![Evaluations and reliability checks](profile-assets/evals.gif)

The figures below are reported in the linked portfolio case studies. Each result applies to its corresponding test suite or example scenario.

| System | What was checked | Reported result |
| --- | --- | --- |
| [Enterprise Agentic RAG](https://gunvanth.duckdns.org/?space=agentic-rag-chatbot) | Retrieval precision, answer faithfulness, completeness, tone consistency, and end-to-end latency on enterprise FAQ and Center of Excellence queries. | **96.2%** rubric faithfulness, **91.8%** top-K retrieval precision, **390 ms** end-to-end p95 including the rubric gate. |
| [AskGenius](https://gunvanth.duckdns.org/?space=stockgenius-ai-trading) | Generated financial figures against source data, plus cached rendering and reconnect behavior under Slow 3G and offline scenarios. | **0.0% numeric drift** in the verifier suite and **0 blank screens** in the reported network tests. |
| [DataX](https://gunvanth.duckdns.org/?space=datax-enterprise-semantic-platform) and [SAP Graph-RAG](https://gunvanth.duckdns.org/?space=sap-supply-chain-graph-rag) | DuckDB anomaly quarantine, schema-valid payloads, and fact-level SAP table provenance. | **38 ms** S/4HANA payload synthesis in the DataX proof of concept. The Graph-RAG example cited the source table for every reported fact and correctly excluded an unaffected order. |
| [Deskhand / ULTRON](https://gunvanth.duckdns.org/?space=deskhand-ultron-computer-agent) | Low-complexity routing, validation before actions, and persistent call-budget enforcement. | **Under 300 ms** for the fast path in the proof of concept, with a **150-call** budget cap. |
| [ThinkOva](https://gunvanth.duckdns.org/?space=thinkova-edtech-platform) | Enrollment state, webhook signatures, and course access during pending payment. | **0 unpaid course accesses** in the reported checks. |
| [AAVI Labs Platform](https://gunvanth.duckdns.org/?space=aavi-labs-service-platform) | Startup behavior with missing Firebase configuration and Lighthouse SEO. | **No unhandled startup crashes** in the missing-config checks and **98/100** Lighthouse SEO. |

<a name="profile-wiki"></a>

## ![Engineering knowledge base](profile-assets/wiki.gif)

The [architecture wiki](https://gunvanth.duckdns.org/?space=wiki) covers four system blueprints and three accepted architecture decisions. It documents the trade-offs behind rubric-gated RAG, neuro-symbolic Graph-RAG for ERP, sandboxed computer-use agents, and fault-tolerant commerce and real-time sync. The decision records cover deterministic checks, offline fallbacks, and fast-path routing with explicit token and call budgets.

- [Agentic RAG system guide](https://github.com/gunwanth/FuboticsAI/blob/main/AGENTIC_RAG_SYSTEM_GUIDE.md) · [RAG architecture plan](https://github.com/gunwanth/FuboticsAI/blob/main/RAG_ARCHITECTURE_PLAN.md)
- [Semantic State Network](https://github.com/gunwanth/FuboticsAI/blob/main/SEMANTIC_STATE_NETWORK.md) · [Engineering runbook](https://github.com/gunwanth/FuboticsAI/blob/main/ENGINEERING_UPDATES_RUNBOOK.md)
- [Agent Data Protocol reference](https://www.agentdataprotocol.com/)

<a name="profile-stack"></a>

## ![Tech stack](profile-assets/stack.gif)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&style=flat-square&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&style=flat-square&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-007F74?logo=fastapi&style=flat-square&logoColor=white) ![React](https://img.shields.io/badge/React-16758A?logo=react&style=flat-square&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-245BA7?logo=neo4j&style=flat-square&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&style=flat-square&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1468BB?logo=docker&style=flat-square&logoColor=white)

| Area | Technologies and practices |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, SQL, Java, C |
| **AI systems** | Azure OpenAI, GPT-4o, SambaNova, Hugging Face, ReAct, multi-agent orchestration, MCP, ADP, prompt engineering, structured outputs |
| **Retrieval and evaluation** | Semantic search, vector embeddings, vector databases, Neo4j and Cypher, Graph-RAG, rubric scoring, Pydantic evidence contracts, deterministic verifiers |
| **Backend and integrations** | FastAPI, Flask, Django, Node.js, Express, REST, SSE, WebSockets, OAuth, webhooks |
| **Frontend** | React, Next.js, Tailwind CSS, Framer Motion, React Flow, Streamlit, IndexedDB |
| **Data and ML** | PostgreSQL, MongoDB Atlas, Redis, SQLite, Supabase, MySQL, Oracle, DuckDB, Databricks, Pandas, NumPy, scikit-learn, Plotly, Power BI |
| **Cloud and delivery** | Firebase, Azure Blob Storage, Microsoft Graph, Google Cloud, Docker, Git, GitHub Actions, CI/CD, Playwright, pytest, Postman |

<a name="profile-work"></a>

## ![Work experience](profile-assets/work.gif)

| Role | Work and outcomes |
| --- | --- |
| **Full Stack AI Engineer · AAVI Labs**<br>Mar 2026 – Present | Own architecture, implementation, evaluation, and release for enterprise AI features. Delivered the rubric-gated RAG concierge and a 25+ route service and product platform. |
| **Data Analyst Intern · Naveen PVC Bend Works & Marketing Agencies**<br>Jan – Mar 2025 | Delivered 5+ Power BI dashboards, cut reporting turnaround by 40%, and supported a production server that handled 700+ requests. |
| **AI/ML Virtual Intern · AICTE Eduskills, Cohort 9**<br>Jul – Sep 2024 | Automated lab workflows with Python and worked with Google Cloud generative AI, compute, and storage services. |

<a name="profile-education"></a>

## ![Education, leadership, and credentials](profile-assets/education.gif)

- **B.Tech in Computer Science and Engineering (AI & ML)** · Gayatri Vidya Parishad College of Engineering · 2022–2026 · CGPA 7.8/10.
- **AI Club Tech Lead** · Ran two hands-on AI/ML workshops and mentored five junior students.
- **Google Cloud and AICTE Eduskills** · Google Cloud Study Jam badges in Generative AI and Cloud Computing, and the Google Cloud Generative AI Virtual Internship certificate.
- **Additional training** · Prompt engineering and cognitive AI, Power BI and business data analytics, Python for data science, Java programming, and enterprise virtual experience with Accenture and PwC.
- **Juspay Hiring Challenge 2025** · Qualified for Round 1.2.

<a name="profile-focus"></a>

## ![Current focus](profile-assets/focus.gif)

- Retrieval and response evals for agentic RAG, with separate checks for context relevance, answer quality, and tool results.
- Graph-RAG with explicit evidence for multi-hop enterprise queries.
- Sandboxed computer-use workflows with measurable latency, auditable actions, and approval gates.
- Full-stack AI delivery with observable APIs, offline fallbacks, and reliable integrations.

<a name="profile-activity"></a>

## ![GitHub activity](profile-assets/activity.gif)

GitHub calendar snapshot through December 04, 2026. [See live contributions](https://github.com/gunwanth#contribution-graph). · [Repositories](https://github.com/gunwanth?tab=repositories)

<a href="https://github.com/gunwanth#contribution-graph">
  <img src="profile-assets/contributions.gif" width="960" alt="Calendar of 993 contributions shown on GitHub between November 30, 2025 and December 04, 2026" />
</a>

<a name="profile-connect"></a>

## ![Connect](profile-assets/connect.gif)

Open to AI engineering and full-stack roles. [Email](mailto:gunvanth752004@gmail.com) · [LinkedIn](https://www.linkedin.com/in/gunvanth-m/) · [Portfolio](https://gunvanth.duckdns.org/)

<img src="profile-assets/profile-footer.gif" width="960" alt="" />
