<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=260&color=0:000000,50:0d1117,100:00ff9c&text=riyas%40lab%3A~%24&fontColor=00ff9c&fontSize=60&fontAlignY=40&desc=AI%20%C2%B7%20ML%20%C2%B7%20Deep%20Learning%20%C2%B7%20LLM%20Systems&descAlignY=62&descSize=20&animation=twinkling" alt="banner" />

<a href="https://github.com/mhdriyascp">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=20&duration=2800&pause=800&color=00FF9C&background=0D111700&center=true&vCenter=true&width=900&lines=%3E+loading+transformer.weights...;%3E+attention+is+all+you+need+%28and+good+evals%29;%3E+fine-tune.%20evaluate.%20break.%20repeat.;%3E+12%2B+yrs+production+engineering+%2B+LLM+research+curiosity;%3E+status%3A+open_to_work%20%3D%20True" alt="typing" />
</a>

<br/>

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" />
<img src="https://img.shields.io/badge/Ollama-111111?style=flat-square" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/AWS%20Bedrock-232F3E?style=flat-square&logo=amazonaws&logoColor=white" />

</div>

---

## `$ whoami`

```bash
$ cat /etc/riyas.conf
```

```yaml
name:        Mohammed Riyas C P
location:    Kerala, India  # remote / relocation: open
origin_story: 12+ yrs building production systems (US · UAE · UK)
now:         LLM agents · RAG · evaluation · fine-tuning experiments
obsession:   making AI systems measurable, observable and reliable
stack:       [Python, FastAPI, PHP, JavaScript, Docker, AWS]
ai_stack:    [LangGraph, LangChain, LlamaIndex, MCP, FAISS, ChromaDB, Ollama]
models:      [GPT, Claude, Gemini, Qwen, Falcon]
seeking:     [Engineering Manager, AI Engineering Manager, Solutions Architect]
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
\text{Attention}(Q,K,V)=\text{softmax}\!\left(\frac{QK^{\top}}{\sqrt{d_k}}\right)V
$$

Retrieval ranks by similarity in embedding space:

$$
\text{sim}(\mathbf{q},\mathbf{d})=\frac{\mathbf{q}\cdot\mathbf{d}}{\lVert\mathbf{q}\rVert\,\lVert\mathbf{d}\rVert}
$$

---

## 🧪 Lab notebook: projects

<!-- REPLACE REPO_NAME_x with your real repo names -->

<div align="center">

<a href="https://github.com/mhdriyascp/REPO_NAME_1"><img src="https://github-readme-stats.vercel.app/api/pin/?username=mhdriyascp&repo=REPO_NAME_1&theme=radical&hide_border=true" /></a>
<a href="https://github.com/mhdriyascp/REPO_NAME_2"><img src="https://github-readme-stats.vercel.app/api/pin/?username=mhdriyascp&repo=REPO_NAME_2&theme=radical&hide_border=true" /></a>

</div>

| # | Experiment | Hypothesis / goal | Techniques |
|---|---|---|---|
| 01 | **Stateful chatbot** | Can conversation state be managed cleanly across turns? | memory, state graph, checkpointing |
| 02 | **Content-moderation graph** | Can parallel LLM judges plus a human gate beat a single-model verdict? | LangGraph · conditional routing · parallel evals · structured outputs · human-in-the-loop |
| 03 | **RAG knowledge assistant** | How much does retrieval strategy change grounded-answer quality? | LlamaIndex · embeddings · FAISS · ChromaDB |
| 04 | **Model bake-off** | How do hosted and local models compare on the same task? | OpenAI · Claude · Gemini · Qwen · Falcon · Groq · Ollama |
| 05 | **Prompt regression suite** | Can prompt changes be tested like code? | LangSmith · CI/CD · eval datasets |

<sub>Add measured results (accuracy, latency, cost) to each row as you collect them. Numbers beat adjectives.</sub>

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

**Languages**
<img src="https://skillicons.dev/icons?i=python,php,js,ts,bash&theme=dark" />

**ML / DL / LLM**

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />

**LLM orchestration & retrieval**

<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge" />
<img src="https://img.shields.io/badge/LlamaIndex-8B5CF6?style=for-the-badge" />
<img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge" />
<img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge" />
<img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" />
<img src="https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge" />

**Models & inference**

<img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
<img src="https://img.shields.io/badge/Qwen-615CED?style=for-the-badge" />
<img src="https://img.shields.io/badge/Falcon-0B6E99?style=for-the-badge" />
<img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" />
<img src="https://img.shields.io/badge/Ollama-111111?style=for-the-badge" />
<img src="https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" />

**Backend, data & infra**
<img src="https://skillicons.dev/icons?i=fastapi,django,laravel,react,nextjs,aws,docker,kubernetes,linux,nginx,githubactions,mysql,postgres,mongodb,redis&theme=dark" />

<sub>Mix of production use and hands-on experimentation. Not every tool has equal production depth.</sub>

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

## 📚 Learning log

```python
class Researcher:
    def __init__(self):
        self.reading   = ["Attention Is All You Need", "RAG (Lewis et al.)", "LoRA", "ReAct"]
        self.building  = ["agents", "RAG pipelines", "eval harnesses"]
        self.next      = ["fine-tune a small model", "benchmark local vs hosted LLMs"]

    def loop(self):
        while True:
            read(); implement(); evaluate(); write_down()
```

---

## 📊 Telemetry

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=mhdriyascp&show_icons=true&theme=radical&hide_border=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mhdriyascp&layout=compact&theme=radical&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=mhdriyascp&theme=radical&hide_border=true" />

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=mhdriyascp&theme=react-dark&hide_border=true&bg_color=0d1117&color=00ff9c&line=00ff9c&point=ffffff" />

</div>

---

## 📡 `ping riyas`

```bash
$ curl -X POST hello@riyas.dev -d "collab=AI&roles=EM,AI-EM,SA"   # (use the buttons below)
```

<div align="center">

<a href="https://www.linkedin.com/in/mohammed-riyas/"><img src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:mhdriyascp@gmail.com"><img src="https://img.shields.io/badge/Email-ping%20me-00ff9c?style=for-the-badge&logo=gmail&logoColor=black" /></a>

<br/>

`while alive: learn() and build() and ship()`

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:00ff9c,50:0d1117,100:000000&section=footer" />

</div>
