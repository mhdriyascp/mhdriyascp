<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=260&color=0:000000,50:0d1117,100:00ff9c&text=riyas%40lab%3A~%24&fontColor=00ff9c&fontSize=60&fontAlignY=40&desc=AI%20%C2%B7%20ML%20%C2%B7%20Deep%20Learning%20%C2%B7%20LLM%20Systems&descAlignY=62&descSize=20&animation=twinkling" alt="riyas@lab banner: AI, ML, Deep Learning, LLM Systems" />

<a href="https://github.com/mhdriyascp">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=20&duration=2800&pause=800&color=00FF9C&background=0D111700&center=true&vCenter=true&width=900&lines=%3E+loading+transformer.weights...;%3E+attention+is+all+you+need+%28and+good+evals%29;%3E+fine-tune.+evaluate.+break.+repeat.;%3E+12%2B+yrs+production+engineering+%2B+LLM+research+curiosity;%3E+status%3A+open_to_work+%3D+True" alt="Typing animation: 12+ years production engineering, LLM research curiosity, open to work" />
</a>

<br/>

<a href="https://www.linkedin.com/in/mohammed-riyas/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:mhdriyascp@gmail.com"><img src="https://img.shields.io/badge/Email-Ping%20Me-00ff9c?style=for-the-badge&logo=gmail&logoColor=black" alt="Email" /></a>
<img src="https://img.shields.io/badge/Open%20to-EM%20%C2%B7%20AI%20EM%20%C2%B7%20Solutions%20Architect-2EA043?style=for-the-badge" alt="Open to roles" />
<img src="https://img.shields.io/badge/Remote%20%7C%20Relocation-OK-8250DF?style=for-the-badge" alt="Remote or relocation" />

<br/>

<img src="https://img.shields.io/github/followers/mhdriyascp?style=flat-square&logo=github&label=Followers" alt="Followers" />

</div>

---

## `$ whoami`

```yaml
name:         Mohammed Riyas C P
location:     Kerala, India  # remote / relocation: open
origin_story: 12+ yrs building production systems (US · UAE · UK)
now:          LLM agents · RAG · evaluation · fine-tuning experiments
obsession:    making AI systems measurable, observable and reliable
stack:        [Python, FastAPI, PHP, JavaScript, Docker, AWS]
ai_stack:     [LangGraph, LangChain, LlamaIndex, MCP, FAISS, ChromaDB, Ollama]
models:       [GPT, Claude, Gemini, Qwen, Falcon]
seeking:      [Engineering Manager, AI Engineering Manager, Solutions Architect]
```

> **Thesis:** a model that can't be evaluated can't be trusted. I bring production-engineering discipline (uptime, CI/CD, tracing) to LLM systems, because the gap between a demo and a deployed system is where most AI projects die.

---

## 🧬 `neofetch --ai`

```text
        .-""""-.                 riyas@lab
       /  _  _  \                ---------------
      |  (o)(o)  |               OS:        Engineering Lead
      |    __    |               Uptime:    12+ years
       \  \__/  /                Shell:     Python / FastAPI
     .--`'-..-'`--.              Cloud:     AWS · Docker
    /  /|  ||  |\  \             Models:    OpenAI · Claude · Gemini · Qwen
   |  | |  ||  | |  |            Local:     Ollama
   '--' |__||__| '--'            Memory:    FAISS · ChromaDB
                                 Eval:      LangSmith · prompt regression
                                 Focus:     agents · RAG · fine-tuning
```

---

## 🏭 Production DNA

Before LLMs, I shipped systems where downtime costs money.

```diff
+ Medical CRM (Pediatric Products LLC, via Softscotch)
+ 10,000+ monthly transactions
+ 99.9% uptime
+ ~40% less manual effort through workflow automation
+ Billing · insurance claims · inventory · logistics
+ Led engineering delivery across cross-functional teams
```

That experience shapes how I build AI: **evaluate it, trace it, gate it in CI, and keep a human in the loop where it matters.**

---

## 🔬 Research interests

| Area | Questions I'm exploring |
|---|---|
| 🧠 **Large Language Models** | How do model choice, context length and prompt structure change output quality and cost? |
| 🕸️ **Agentic systems** | How do you make multi-step tool-using agents deterministic enough to trust? (routing, checkpoints, human-in-the-loop) |
| 🔎 **Retrieval (RAG)** | Chunking, embeddings and retrieval strategy: what actually moves answer accuracy? |
| 🎯 **Fine-tuning** | When does fine-tuning beat prompting or RAG, and how do you measure it? |
| 📏 **Evaluation** | Regression testing for prompts and workflows; LLM-as-judge reliability |
| 🛡️ **Safety & guardrails** | Structured outputs, moderation pipelines, permission boundaries for tools |
| 🧪 **Deep learning foundations** | Transformers, attention, optimization, and the maths behind them |

The core operation behind every LLM I work with:

$$
\mathrm{Attention}(Q,K,V) = \mathrm{softmax}\left(\frac{QK^{T}}{\sqrt{d_k}}\right)V
$$

Retrieval ranks by similarity in embedding space:

$$
\mathrm{sim}(q,d) = \frac{q \cdot d}{\|q\| \, \|d\|}
$$

---

## 🧪 Lab notebook: projects

<!-- REPLACE: put your real repo names in the two links below (no images, so nothing can break) -->

| Project | What it demonstrates | Stack |
|---|---|---|
| [**Stateful chatbot**](https://github.com/mhdriyascp?tab=repositories) | Conversation memory and state management across turns | Python · LLM APIs |
| [**LangGraph content-moderation workflow**](https://github.com/mhdriyascp?tab=repositories) | Conditional routing · parallel LLM evaluations · structured outputs · human-in-the-loop review | LangGraph · Python |

**Experiments and questions I'm working through**

| # | Experiment | Hypothesis / goal | Techniques |
|---|---|---|---|
| 01 | **RAG knowledge assistant** | How much does retrieval strategy change grounded-answer quality? | LlamaIndex · embeddings · FAISS · ChromaDB |
| 02 | **Model bake-off** | How do hosted and local models compare on the same task? | OpenAI · Claude · Gemini · Qwen · Falcon · Groq · Ollama |
| 03 | **Prompt regression suite** | Can prompt changes be tested like code? | LangSmith · CI/CD · eval datasets |

<sub>Add measured results (accuracy, latency, cost) as you collect them. Numbers beat adjectives.</sub>

---

## 🏗️ System design: the agentic RAG pipeline

```mermaid
flowchart TB
    Q([Query]) --> R{Router<br/>LangGraph}
    R -->|knowledge| RET[Retriever<br/>embeddings + semantic search]
    R -->|action| TOOL[Tool call<br/>via MCP]
    R -->|risky| HUM[/Human review/]
    RET --> VS[(FAISS · ChromaDB)]
    VS --> CTX[Context assembly]
    CTX --> GEN[LLM generation<br/>GPT · Claude · Gemini · local]
    TOOL --> GEN
    HUM --> GEN
    GEN --> J[Parallel LLM judges]
    J --> OUT([Structured output])
    GEN -. trace .-> LS[LangSmith<br/>tracing + evals]
    LS -. regression gate .-> CI[CI/CD]
```

---

## 🧰 Tech arsenal

> Grouped by domain. **Daily drivers** are what I reach for in real projects; **Exploring** is hands-on learning and experiments.

<table>
<tr>
<th align="left">Domain</th>
<th align="left">Daily drivers</th>
<th align="left">Exploring</th>
</tr>

<tr>
<td><b>💻 Languages</b></td>
<td>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash" />
<img src="https://img.shields.io/badge/SQL-336791?style=flat-square" alt="SQL" />
</td>
<td>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
</td>
</tr>

<tr>
<td><b>🧠 ML / Deep learning</b></td>
<td>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas" />
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
</td>
<td>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
<img src="https://img.shields.io/badge/Fine--tuning-experiments-555555?style=flat-square" alt="Fine-tuning experiments" />
</td>
</tr>

<tr>
<td><b>🕸️ LLM orchestration & agents</b></td>
<td>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph" />
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square" alt="MCP" />
</td>
<td>
<img src="https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square" alt="CrewAI" />
<img src="https://img.shields.io/badge/Tool%20calling-555555?style=flat-square" alt="Tool calling" />
</td>
</tr>

<tr>
<td><b>🔎 RAG & vector search</b></td>
<td>
<img src="https://img.shields.io/badge/LlamaIndex-8B5CF6?style=flat-square" alt="LlamaIndex" />
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square" alt="FAISS" />
<img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square" alt="ChromaDB" />
</td>
<td>
<img src="https://img.shields.io/badge/Embeddings-555555?style=flat-square" alt="Embeddings" />
<img src="https://img.shields.io/badge/Semantic%20search-555555?style=flat-square" alt="Semantic search" />
</td>
</tr>

<tr>
<td><b>🤖 Models & inference</b></td>
<td>
<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
<img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude" />
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
<img src="https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="Amazon Bedrock" />
<img src="https://img.shields.io/badge/Ollama-111111?style=flat-square" alt="Ollama" />
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq" />
</td>
<td>
<img src="https://img.shields.io/badge/Qwen-615CED?style=flat-square" alt="Qwen" />
<img src="https://img.shields.io/badge/Falcon-0B6E99?style=flat-square" alt="Falcon" />
</td>
</tr>

<tr>
<td><b>📏 LLMOps & evaluation</b></td>
<td>
<img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square" alt="LangSmith" />
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</td>
<td>
<img src="https://img.shields.io/badge/Prompt%20regression-555555?style=flat-square" alt="Prompt regression" />
<img src="https://img.shields.io/badge/LLM--as--judge-555555?style=flat-square" alt="LLM as judge" />
</td>
</tr>

<tr>
<td><b>⚙️ Backend & APIs</b></td>
<td>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
<img src="https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel" />
<img src="https://img.shields.io/badge/Yii2-0095D5?style=flat-square" alt="Yii2" />
<img src="https://img.shields.io/badge/REST-555555?style=flat-square" alt="REST" />
</td>
<td>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
</td>
</tr>

<tr>
<td><b>🎨 Frontend</b></td>
<td>
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
<img src="https://img.shields.io/badge/HTML%2FCSS-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML and CSS" />
</td>
<td>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
</td>
</tr>

<tr>
<td><b>🗄️ Databases</b></td>
<td>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
</td>
<td>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
</td>
</tr>

<tr>
<td><b>☁️ Cloud & DevOps</b></td>
<td>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</td>
<td>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
</td>
</tr>
</table>

---

## 🏢 Engineering leadership

<details>
<summary><b>Click to expand: how I lead and deliver</b></summary>

<br/>

- Lead cross-functional teams (backend, frontend, QA, DevOps, design) from architecture decisions through release
- Translate business needs into technical deliverables, roadmaps and sprint plans
- Set engineering standards: code review, CI/CD, testing, observability
- Manage dependencies, delivery risks and priorities; communicate trade-offs to stakeholders
- Mentor engineers and stay hands-on enough to review designs and code with credibility

**Domains:** healthcare technology · CRM / ERP · e-commerce · order, inventory and logistics workflows · payments and third-party integrations

</details>

---

## 📚 Learning log

```python
class Researcher:
    def __init__(self):
        self.reading  = ["Attention Is All You Need", "RAG (Lewis et al.)", "LoRA", "ReAct"]
        self.building = ["agents", "RAG pipelines", "eval harnesses"]
        self.next     = ["fine-tune a small model", "benchmark local vs hosted LLMs"]

    def loop(self):
        while True:
            read(); implement(); evaluate(); write_down()
```

---

## 📡 Let's connect

I'm open to **Engineering Manager**, **AI Engineering Manager** and **Solutions Architect** roles (remote or relocation), and to conversations with teams building AI products that need to work in production.

<div align="center">

<a href="https://www.linkedin.com/in/mohammed-riyas/"><img src="https://img.shields.io/badge/LinkedIn-Let's%20Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:mhdriyascp@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20Touch-00ff9c?style=for-the-badge&logo=gmail&logoColor=black" alt="Email" /></a>
<a href="https://github.com/mhdriyascp?tab=repositories"><img src="https://img.shields.io/badge/GitHub-All%20Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub repositories" /></a>

<br/><br/>

`while alive: learn() and build() and ship()`

<sub>Tech list mixes production use and hands-on experimentation; it does not imply equal production depth in every tool.</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:00ff9c,50:0d1117,100:000000&section=footer" alt="footer" />

</div>
