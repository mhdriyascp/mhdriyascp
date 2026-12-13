<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=260&color=0:020B08,50:0B3D2E,100:066B50&text=riyas%40lab&fontColor=8AFFC7&fontSize=64&fontAlignY=42&desc=Agentic%20AI%20%C2%B7%20Machine%20Learning%20%C2%B7%20Deep%20Learning%20%C2%B7%20Research&descSize=17&descAlignY=64&animation=fadeIn" alt="riyas@lab: Agentic AI, Machine Learning, Deep Learning, Research" />

<img width="100%" src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=17&duration=2600&pause=900&color=8AFFC7&background=0D1117&center=true&vCenter=true&width=800&height=50&lines=%24+python+-m+riyas.boot+--mode%3Dcurious;%3E+loading+transformer.weights...+%5B+OK+%5D;%3E+attention+is+all+you+need...+to+debug;%3E+routing+tools+with+LangGraph+%2B+MCP;%3E+grounding+answers+with+document+RAG;%3E+tracing+every+LLM+run+with+LangSmith;%3E+11%2B+years+of+shipping+software+%5B+OK+%5D" alt="Terminal boot sequence animation" />

### Mohammed Riyas &nbsp;·&nbsp; Engineering Lead &amp; Solutions Architect

<p>
  <a href="https://www.linkedin.com/in/mohammed-riyas/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/mhdriyascp?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Explore%20the%20lab-0D1117?style=for-the-badge&logo=github&logoColor=8AFFC7" alt="GitHub repositories" /></a>
  <img src="https://img.shields.io/badge/Kerala%2C%20India-066B50?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Kerala, India" />
</p>

<img src="https://img.shields.io/badge/LLM%20Agents-0D1117?style=flat-square&labelColor=0D1117&color=8AFFC7" alt="LLM Agents" />
<img src="https://img.shields.io/badge/Multi--Agent%20Systems-0D1117?style=flat-square&labelColor=0D1117&color=8AFFC7" alt="Multi-Agent Systems" />
<img src="https://img.shields.io/badge/RAG-0D1117?style=flat-square&labelColor=0D1117&color=8AFFC7" alt="RAG" />
<img src="https://img.shields.io/badge/Transformers-0D1117?style=flat-square&labelColor=0D1117&color=8AFFC7" alt="Transformers" />
<img src="https://img.shields.io/badge/Fine--tuning-0D1117?style=flat-square&labelColor=0D1117&color=8AFFC7" alt="Fine-tuning" />
<img src="https://img.shields.io/badge/LLMOps-0D1117?style=flat-square&labelColor=0D1117&color=8AFFC7" alt="LLMOps" />

</div>

---

## `$ whoami`

```text
riyas
```

```json
{
  "name": "Mohammed Riyas",
  "role": "Engineering Lead & Solutions Architect",
  "location": "Kerala, India",
  "experience_years": "11+",
  "obsessions": ["LLM agents", "multi-agent workflows", "document RAG"],
  "currently_studying": ["machine learning", "transformers", "small-model fine-tuning"],
  "habits": [
    "trace every answer back through prompt, retrieval and tool calls",
    "turn every new concept into a notebook or a working prototype",
    "measure before claiming an improvement"
  ],
  "status": "experimenting"
}
```

I lead engineering teams and build AI systems hands-on. I'm fascinated by *why* a model answers the way it does, and I like following a response back through the prompt, retrieval, and tool calls to see what made it work. That curiosity carries from Jupyter notebooks into the FastAPI and LangGraph apps I build.

---

## `$ ./system_status.sh --all`

```text
┌─────────────────────────────────────────────────────────────────┐
│  MODULE                    STATUS        NOTES                  │
├─────────────────────────────────────────────────────────────────┤
│  engineering_leadership    ● ONLINE      11+ years              │
│  solution_architecture     ● ONLINE      APIs · RBAC · systems  │
│  agentic_ai                ● ONLINE      LangGraph · MCP        │
│  document_rag              ● ONLINE      Chroma · FAISS · pgv   │
│  llmops_evaluation         ● ONLINE      LangSmith · CI/CD      │
│  machine_learning          ◐ TRAINING    baselines & ablations  │
│  deep_learning             ◐ TRAINING    attention · fine-tune  │
│  curiosity                 ● ∞           no timeout set         │
└─────────────────────────────────────────────────────────────────┘
```

---

## `$ ls -la ~/experiments`

| Experiment | Hypothesis → Build | Stack |
| --- | --- | --- |
| [**OmniChat AI**](https://github.com/mhdriyascp/omnichat-ai) | One assistant, many model providers. Streamed replies, Chroma document search, Tavily web search, and SQLite conversation memory. | `ChromaDB` `Tavily` `SQLite` |
| [**Tripnexus AI**](https://github.com/mhdriyascp/tripnexus-ai) | Agents that research flights and hotels and plan itineraries, with persistent PostgreSQL state. | `LangGraph` `PostgreSQL` |
| [**Tripnexus AI MCP**](https://github.com/mhdriyascp/tripnexus-ai-mcp) | A FastAPI planner that reaches travel and weather tools through the Model Context Protocol. | `FastAPI` `MCP` |
| [**Agentic Chatbot**](https://github.com/mhdriyascp/agentic-chatbot) | A Streamlit chatbot with LangGraph state, token streaming, local Ollama inference, and LangSmith tracing. | `Streamlit` `LangGraph` `Ollama` `LangSmith` |
| [**Multi-Agent Research System**](https://github.com/mhdriyascp/langchain-multi-agent-research-system) | A pipeline that researches sources, drafts a report, and runs a critique pass on itself. | `LangChain` `Tavily` |
| [**LangGraph Workflow Research**](https://github.com/mhdriyascp/langGraph-workflow-research) | Notebooks exploring conditional routing, parallel model checks, structured output, and human review. | `LangGraph` `Jupyter` |
| [**AI Digital Twin**](https://github.com/mhdriyascp/ai-digital-twin) | A FastAPI and Next.js app with local document RAG, supporting Ollama and hosted models. | `FastAPI` `Next.js` `RAG` `Ollama` |

---

## `$ ./agent --trace --verbose`

```mermaid
flowchart LR
    Q([User request]) --> R{LangGraph<br/>router}
    R -->|knowledge| D[(Vector store<br/>retrieval)]
    R -->|action| T[[MCP tool call]]
    R -->|needs judgment| H[Human review]
    D --> A([Grounded response])
    T --> A
    H --> A
    R -.-> L>LangSmith trace]
    D -.-> L
    T -.-> L
    A -.-> L
```

> When a run goes wrong, I ask one question: **did it fail in routing, retrieval, tool execution, or the final answer?** Traces turn that from a guess into a lookup.

---

## `$ neofetch --stack`

| Layer | Tools |
| --- | --- |
| **Agents & orchestration** | <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-17614F?style=flat-square"> <img alt="LangChain" src="https://img.shields.io/badge/LangChain-17614F?style=flat-square"> <img alt="MCP" src="https://img.shields.io/badge/MCP-17614F?style=flat-square"> <img alt="Tavily" src="https://img.shields.io/badge/Tavily-17614F?style=flat-square"> |
| **Document RAG & vector search** | <img alt="LlamaIndex" src="https://img.shields.io/badge/LlamaIndex-226279?style=flat-square"> <img alt="FAISS" src="https://img.shields.io/badge/FAISS-226279?style=flat-square"> <img alt="ChromaDB" src="https://img.shields.io/badge/ChromaDB-226279?style=flat-square"> <img alt="pgvector" src="https://img.shields.io/badge/pgvector-226279?style=flat-square"> |
| **LLMOps & evaluation** | <img alt="LangSmith" src="https://img.shields.io/badge/LangSmith-50497A?style=flat-square"> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-50497A?style=flat-square"> · prompt regression, evaluation datasets, human review |
| **Model providers & inference** | OpenAI · Claude · Gemini · Groq · OpenRouter · Amazon Bedrock · Ollama · Qwen · Llama · Falcon |
| **ML & deep learning lab** | <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-88463E?style=flat-square"> <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-88463E?style=flat-square"> <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-88463E?style=flat-square"> <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-88463E?style=flat-square"> · NumPy, pandas, transformers, attention |
| **Languages & backend** | <img alt="Python" src="https://img.shields.io/badge/Python-305986?style=flat-square"> <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-305986?style=flat-square"> <img alt="PHP" src="https://img.shields.io/badge/PHP-305986?style=flat-square"> <img alt="Yii2" src="https://img.shields.io/badge/Yii2-305986?style=flat-square"> <img alt="Node.js" src="https://img.shields.io/badge/Node.js-305986?style=flat-square"> · SQLAlchemy, Alembic, Pydantic, Django REST Framework, Laravel, REST, SSE |
| **Frontend & prototypes** | <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-344D73?style=flat-square"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-344D73?style=flat-square"> <img alt="React" src="https://img.shields.io/badge/React-344D73?style=flat-square"> <img alt="Next.js" src="https://img.shields.io/badge/Next.js-344D73?style=flat-square"> <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-344D73?style=flat-square"> · HTML, CSS |
| **Databases & caching** | PostgreSQL · MySQL · SQLite · MongoDB · Redis |
| **Cloud & DevOps** | <img alt="AWS" src="https://img.shields.io/badge/AWS-455460?style=flat-square"> <img alt="Docker" src="https://img.shields.io/badge/Docker-455460?style=flat-square"> <img alt="Linux" src="https://img.shields.io/badge/Linux-455460?style=flat-square"> <img alt="Git" src="https://img.shields.io/badge/Git-455460?style=flat-square"> · Docker Compose, Nginx, uv, CI/CD |

---

## `$ tail -f production.log`

A production system I led end to end: a **medical CRM** covering billing, insurance claims, inventory, and logistics.

```text
 transactions / month   ██████████████████████  10,000+
 uptime                 ██████████████████████  99.9%
 years shipping         ██████████████████████  11+
```

<details>
<summary><strong>$ man leadership</strong></summary>

<br />

- **Solution architecture** · API contracts, system integrations, workflow design, and role-based access control.
- **Engineering delivery** · Cross-functional planning, technical reviews, release coordination, and AWS operations.
- **Applied AI** · Tool routing, checkpointing, token streaming, retrieval-grounded answers, and human review where decisions need judgment.

</details>

---

## `$ cat research.log`

```text
 H1  Deep learning     How do attention, context length, and fine-tuning
                       affect model behavior?
 H2  Machine learning  Can a repeatable baseline reveal whether a change
                       actually improves model quality?
 H3  Retrieval         Which chunking and embedding choices improve grounded
                       answers on the same document questions?
 H4  Agent evaluation  Where did the run fail: routing, retrieval, tool
                       execution, or the final answer?
```

<details>
<summary><strong>$ ./experiment_loop.sh</strong></summary>

<br />

```mermaid
flowchart LR
    A[Question] --> B[Baseline]
    B --> C[Change one thing]
    C --> D[Evaluate on the same data]
    D --> E{Better?}
    E -->|yes| F[Keep + write it up]
    E -->|no| G[Learn why]
    F --> A
    G --> A
```

</details>

---

## `$ ./telemetry --github`

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=mhdriyascp&show_icons=true&hide_border=true&bg_color=0D1117&title_color=8AFFC7&icon_color=066B50&text_color=C9D1D9" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mhdriyascp&layout=compact&hide_border=true&bg_color=0D1117&title_color=8AFFC7&text_color=C9D1D9" alt="Top languages" />
  <br />
  <img src="https://streak-stats.demolab.com/?user=mhdriyascp&hide_border=true&background=0D1117&stroke=066B50&ring=8AFFC7&fire=8AFFC7&currStreakLabel=8AFFC7&sideLabels=C9D1D9&currStreakNum=C9D1D9&sideNums=C9D1D9&dates=8B949E" alt="GitHub streak" />
</div>

---

## `$ ping riyas`

```text
PING riyas.lab (agents · rag · transformers · evaluation)
64 bytes from riyas: icmp_seq=1 ttl=64 time=0.1 ms
```

Always up for a conversation about agent design, RAG quality, evaluation, or how transformers really behave.

<div align="center">

<a href="https://www.linkedin.com/in/mohammed-riyas/"><img src="https://img.shields.io/badge/LinkedIn-%2Fmohammed--riyas-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/mhdriyascp"><img src="https://img.shields.io/badge/GitHub-%2Fmhdriyascp-0D1117?style=for-the-badge&logo=github&logoColor=8AFFC7" alt="GitHub" /></a>

<sub><code>exit 0</code> &nbsp;·&nbsp; thanks for stopping by the lab</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:020B08,50:0B3D2E,100:066B50&section=footer" alt="" />

</div>
