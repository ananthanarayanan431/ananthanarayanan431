<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027%2C50:203A43%2C100:2C5364&height=180&section=header&text=Anantha%20Narayanan&fontSize=42&fontColor=ffffff&fontAlignY=36&desc=Founder%20%40%20AgentDrops%20%E2%80%94%20we%20experiment%20first%2C%20then%20we%20drop%20it%20for%20you&descSize=16&descAlignY=58" alt="header banner"/>

[![AgentDrops](https://img.shields.io/badge/Founder-AgentDrops-000000?style=for-the-badge&logo=rocket&logoColor=white)](https://agentdrops.tech/)
[![Website](https://img.shields.io/badge/ananthanarayanan.com-4A9DFF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ananthanarayanan.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/rananthanarayananofficial)

</div>

## 👋 About Me

I'm the **founder of [AgentDrops](https://agentdrops.tech/)**, a research-first AI company in Hyderabad. We build agentic products, voice agents and custom software, and every one of them starts as a written experiment in our lab before any production code is written.

Most AI projects jump from a demo straight to a deadline and skip the step that answers *"does this actually work?"*. That step is the whole company: we define success in numbers, test models and architectures on real cases, and only ship when the evidence says go. A fast "no" counts as a result too.

Before AgentDrops I was a Software Engineer at Launch Ventures. I like taking new protocols and frameworks (MCP, A2A, LangGraph, DSPy) apart to see how they work, then shipping small, focused projects with what I learn.

- 🚀 Building **[AgentDrops](https://agentdrops.tech/)**: agents, voice and software, proven in the lab before they ship
- 🔭 Side projects: **[MentorAgents](https://github.com/ananthanarayanan431/mentoragent)** and **[Promptly](https://github.com/ananthanarayanan431/promptly)**
- 📦 Shipping open source from AgentDrops: **[endofmodel](https://github.com/Agentdrops/endofmodel)**, **[redactllm](https://github.com/Agentdrops/redactllm)** and **[toolglot](https://github.com/Agentdrops/toolglot)** on PyPI
- 🤝 Contributed to **[LangChain](https://github.com/langchain-ai/docs/pull/8464)**, **[Google ADK](https://github.com/google/adk-python/pull/3988)** and **[drift-ui](https://github.com/drift-ui/ui/pull/111)** ([see below](#-open-source-contributions))
- 🌱 Exploring knowledge-graph memory (FalkorDB, Cognee), Google's ADK, and medallion data platforms on ClickHouse
- 🧩 90 public repos spanning GenAI agents, RAG systems, full-stack apps, and hands-on ML fundamentals
- ✍️ I write about what I build on [Medium](https://medium.com/@ananthanarayanan431)
- 📫 Reach me at [me@ananthanarayanan.com](mailto:me@ananthanarayanan.com), or [start an experiment with AgentDrops](https://agentdrops.tech/contact/)

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=ananthanarayanan431&label=Profile%20Views&color=4A9DFF&style=for-the-badge)
![Followers](https://img.shields.io/github/followers/ananthanarayanan431?label=Followers&style=for-the-badge&color=4A9DFF)

</div>

<br/>

## 🧪 AgentDrops

> **We experiment first. Then we drop it for you.**

| What we build | |
|---|---|
| 🤖 **[Agentic products](https://agentdrops.tech/services/#agentic-products)** | Agents that take a goal, use your tools and data, and finish real work |
| 🎙️ **[Voice agents](https://agentdrops.tech/services/#voice-agents)** | Answer, qualify, book and follow up, and know when to hand the call to a person |
| 🧱 **[Custom software](https://agentdrops.tech/services/#custom-software)** | Web platforms, internal tools, mobile apps and APIs on typed stacks your team can own |
| 🔬 **[Applied research](https://agentdrops.tech/services/#applied-research)** | Feasibility sprints, model evaluations and prototypes for teams that need evidence before a budget |
| ⚙️ **[AI automation](https://agentdrops.tech/services/#automation)** | Workflow automation, document AI and retrieval over your own knowledge, monitored once live |

**How every project runs:**

```
01 Question  →  02 Experiment  →  03 Evidence  →  04 Build  →  05 Drop  →  06 Measure
                                  (go / no-go)
```

Every experiment states its question, success line and kill rule before it runs. Failed experiments get reported, not hidden. Clients own the code, prompts, eval sets and docs. → **[Inside the lab](https://agentdrops.tech/lab/)**

<br/>

## 📦 Open Source Packages

Small Python libraries from AgentDrops that fix problems we kept hitting in production LLM apps.

| Package | | What it does |
|---|---|---|
| [**endofmodel**](https://github.com/Agentdrops/endofmodel) | [![PyPI](https://img.shields.io/pypi/v/endofmodel?style=flat-square&label=PyPI)](https://pypi.org/project/endofmodel/) ![Stars](https://img.shields.io/github/stars/Agentdrops/endofmodel?style=flat-square&label=%E2%AD%90) | **Know before your LLM model dies.** Flags deprecated models on live calls, catches silent redirects to a different model, and blocks retired model IDs in CI. Works with OpenAI, Anthropic, LiteLLM and LangChain. |
| [**redactllm**](https://github.com/Agentdrops/redactllm) | [![PyPI](https://img.shields.io/pypi/v/redactllm?style=flat-square&label=PyPI)](https://pypi.org/project/redactllm/) ![Stars](https://img.shields.io/github/stars/Agentdrops/redactllm?style=flat-square&label=%E2%AD%90) | **Keep personal data out of LLM APIs.** One line, `redactllm.install()`, masks phone numbers, Aadhaar, PAN and API keys before they leave your server and restores them in the reply. OpenAI, Anthropic, Gemini, Google ADK. |
| [**toolglot**](https://github.com/Agentdrops/toolglot) | [![PyPI](https://img.shields.io/pypi/v/toolglot?style=flat-square&label=PyPI)](https://pypi.org/project/toolglot/) ![Stars](https://img.shields.io/github/stars/Agentdrops/toolglot?style=flat-square&label=%E2%AD%90) | **One tool schema, every model.** Rewrites tool JSON Schemas so every provider accepts them, reports each change, and validates arguments against your original schema. OpenAI, Anthropic, Gemini, DeepSeek, MCP. |

```bash
pip install endofmodel redactllm toolglot
```

<br/>

## 🤝 Open Source Contributions

| Project | PR | Contribution |
|---|---|---|
| **LangChain** · langchain-ai/docs | [#8464](https://github.com/langchain-ai/docs/pull/8464) | Got `endofmodel` listed as an official LangChain callbacks integration: `EndOfModelCallbackHandler` warns when a chat model is deprecated or retired, or when the provider answers with a different model than requested |
| **Google ADK** · google/adk-python | [#3988](https://github.com/google/adk-python/pull/3988) | Fixed a `TypeError: 'NoneType' object is not iterable` crash when an agent used as a tool returned no content parts, which broke multi-agent workflows. Merged into main |
| **drift-ui** | [#111](https://github.com/drift-ui/ui/pull/111) | Added an `address-input` component that follows each country's field order, labels and postal code rules, with built-in layouts for 8 countries |
| **drift-ui** | [#110](https://github.com/drift-ui/ui/pull/110) | Let the `date-time-range` picker accept typed ranges like `last 7 days` or `next fri 3pm`, parsed live with no new dependency |
| **Data Science Materials** · krishnaik06 | [#24](https://github.com/krishnaik06/The-Grand-Complete-Data-Science-Materials/pull/24) | Added a LangChain app for chatting with PDFs: upload a file, then ask questions answered from its content |

<br/>

## 🔭 Side Projects

| Project | Description |
|---|---|
| [promptly](https://github.com/ananthanarayanan431/promptly) | **Promptly**: a 4-model council optimizes, blind-reviews, and synthesizes prompts, plus GEPA and SkillOpt optimizers |
| [mentoragent](https://github.com/ananthanarayanan431/mentoragent) | **MentorAgents**: AI mentors that answer from a memory of a real expert's public work. FastAPI + LangGraph RAG, React 19, MongoDB Atlas vector search |
| [FalkorDB-project](https://github.com/ananthanarayanan431/FalkorDB-project) | Exit-interview knowledge transfer: a FalkorDB graph finds what only the leaver knows and builds a handover plan for each receiver |
| [medallian-architecuture](https://github.com/ananthanarayanan431/medallian-architecuture) | Bronze → silver → gold data platform on Postgres and ClickHouse, with a FastAPI + React console |
| [production-rag-application](https://github.com/ananthanarayanan431/production-rag-application) | Apple Support Bot: production RAG with FastAPI, LangGraph, PageIndex, and Ragas evals |
| [building-deskbreak](https://github.com/ananthanarayanan431/building-deskbreak) | **DeskBreak**: a Swift macOS menu bar app for water and walk reminders, installable with Homebrew |

<br/>

## ⭐ Featured Projects

| Repo | Stars | Description |
|---|---|---|
| [**Langchain-Projects-LLM**](https://github.com/ananthanarayanan431/Langchain-Projects-LLM) | ![Stars](https://img.shields.io/github/stars/ananthanarayanan431/Langchain-Projects-LLM?style=flat-square&label=) | LLM projects with LangChain, GPT, LLaMA & Hugging Face models |
| [**deepresearch-agent**](https://github.com/ananthanarayanan431/deepresearch-agent) | ![Stars](https://img.shields.io/github/stars/ananthanarayanan431/deepresearch-agent?style=flat-square&label=) | Deep-research style autonomous agent |
| [**CrewAI---Projects**](https://github.com/ananthanarayanan431/CrewAI---Projects) | ![Stars](https://img.shields.io/github/stars/ananthanarayanan431/CrewAI---Projects?style=flat-square&label=) | Multi-agent projects built with CrewAI |
| [**LangGraph-Projects**](https://github.com/ananthanarayanan431/LangGraph-Projects) | ![Stars](https://img.shields.io/github/stars/ananthanarayanan431/LangGraph-Projects?style=flat-square&label=) | Multi-agent AI framework built with LangGraph |
| [**promptly**](https://github.com/ananthanarayanan431/promptly) | ![Stars](https://img.shields.io/github/stars/ananthanarayanan431/promptly?style=flat-square&label=) | Prompt optimization platform with a multi-LLM council |
| [**cognee-project**](https://github.com/ananthanarayanan431/cognee-project) | ![Stars](https://img.shields.io/github/stars/ananthanarayanan431/cognee-project?style=flat-square&label=) | **DebateMind**: an AI debate coach with per-user knowledge-graph memory (Cognee + Neo4j), built for the WeMakeDevs × Cognee Hackathon |
| [**Gemini-ChatBot-LLM**](https://github.com/ananthanarayanan431/Gemini-ChatBot-LLM) | ![Stars](https://img.shields.io/github/stars/ananthanarayanan431/Gemini-ChatBot-LLM?style=flat-square&label=) | Chatbot built on Google's Gemini model |

<br/>

## 🛠️ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white) ![Swift](https://img.shields.io/badge/swift-F54A2A?style=for-the-badge&logo=swift&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)

**GenAI / Agents / ML**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white) ![HuggingFace](https://img.shields.io/badge/🤗%20HuggingFace-FFD21E?style=for-the-badge) ![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=for-the-badge&logo=Keras&logoColor=white) ![scikit--learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

**Backend**

![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) ![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB) ![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white) ![Celery](https://img.shields.io/badge/celery-%23a9cc54.svg?style=for-the-badge&logo=celery&logoColor=ddf4a4) ![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)

**Frontend**

![Vue.js](https://img.shields.io/badge/vue.js-%2335495e.svg?style=for-the-badge&logo=vuedotjs&logoColor=%234FC08D) ![React](https://img.shields.io/badge/React-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white) ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) ![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white) ![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white) ![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)

**Databases**

![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black) ![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)

**DevOps / Cloud / Tools**

![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white) ![Notion](https://img.shields.io/badge/Notion-%23000000.svg?style=for-the-badge&logo=notion&logoColor=white)

<br/>

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-stats-extended.vercel.app/api?username=ananthanarayanan431&theme=tokyonight&hide_border=false&include_all_commits=true&count_private=true" />
<img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=ananthanarayanan431&theme=tokyonight&hide_border=false&include_all_commits=true&count_private=true&layout=compact" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=ananthanarayanan431&theme=tokyonight&hide_border=false" />

</div>

## 📈 Activity Graph

<div align="center">
<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=ananthanarayanan431&theme=tokyo-night&hide_border=false&area=true" />
</div>

## 🐍 Contribution Snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ananthanarayanan431/ananthanarayanan431/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ananthanarayanan431/ananthanarayanan431/output/github-contribution-grid-snake.svg" />
  <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/ananthanarayanan431/ananthanarayanan431/output/github-contribution-grid-snake.svg" />
</picture>

<sub>Auto-regenerated daily by <a href="https://github.com/ananthanarayanan431/ananthanarayanan431/actions/workflows/snake.yml">GitHub Actions</a> from my real contribution graph</sub>

</div>

## ✍️ Random Dev Quote

<div align="center">
<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" />
</div>

<br/>

## 🌐 Connect With Me

<div align="center">

[![Website](https://img.shields.io/badge/Website-000000?logo=googlechrome&logoColor=white)](https://ananthanarayanan.com)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:me@ananthanarayanan.com)
[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://instagram.com/anantha.narayanan_)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/rananthanarayananofficial)
[![Medium](https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white)](https://medium.com/@ananthanarayanan431)
[![X](https://img.shields.io/badge/X-black.svg?logo=X&logoColor=white)](https://x.com/@AnanthaNara2810)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?logo=YouTube&logoColor=white)](https://youtube.com/@ananthanarayanan2038)

</div>

<br/>

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364%2C50:203A43%2C100:0F2027&height=100&section=footer" alt="footer banner"/>

<sub>Thanks for stopping by — <b>⭐ star a repo</b> if something here was useful to you!</sub>

</div>
