<div align="center">

<img src="./assets/header.svg" alt="Manish Bhamare — Full Stack & AI Engineer · open to work" width="100%" />

<a href="https://manishbb.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2800&pause=900&color=A78BFA&center=true&vCenter=true&width=640&lines=Shipping+production+AI+agents+with+LangGraph+%2B+AWS+Bedrock;Node.js+%C2%B7+NestJS+%C2%B7+Python+%C2%B7+FastAPI+%C2%B7+React+%C2%B7+Next.js;RAG%2C+evals%2C+guardrails+%E2%80%94+AI+you+can+actually+trust;Immediate+joiner+%E2%80%94+let's+build+something" alt="Typing intro" />
</a>

<p>
  <a href="https://manishbb.vercel.app"><img src="https://img.shields.io/badge/Portfolio-manishbb.vercel.app-161b22?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/manishbhamare7224"><img src="https://img.shields.io/badge/LinkedIn-manishbhamare7224-161b22?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mbb7224@gmail.com"><img src="https://img.shields.io/badge/Email-mbb7224%40gmail.com-161b22?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/status-open%20to%20work%20%C2%B7%20immediate%20joiner-161b22?style=flat-square&labelColor=161b22&color=2ea043" alt="Open to work" />
</p>

</div>

---

### `$ whoami`

```python
# about_me.py  —  run it, it's an agent (sort of)
from langgraph.graph import StateGraph, END
from typing import TypedDict


class Engineer(TypedDict):
    name: str
    role: str
    experience: str
    stack: dict[str, list[str]]
    shipping: list[str]
    status: str


manish: Engineer = {
    "name": "Manish Bhamare",
    "role": "Full Stack & AI Engineer",
    "experience": "4+ years",
    "stack": {
        "backend":  ["Node.js", "NestJS", "Python", "FastAPI", "Celery", "Kafka"],
        "frontend": ["React", "Next.js", "TypeScript", "Tailwind"],
        "ai":       ["LangGraph", "LangChain", "AWS Bedrock", "RAG", "Evals", "Guardrails"],
        "data":     ["PostgreSQL", "Redis", "MongoDB", "Pinecone", "ChromaDB"],
        "cloud":    ["AWS", "Docker", "Terraform", "CI/CD"],
    },
    "shipping": [
        "Production agents for Accor's AI Agent Store (3 of 10 live)",
        "Agentic assistant for internal portals — navigates, raises tickets, runs ops",
        "LLM email triage — categorize, prioritize, draft replies",
    ],
    "status": "open to work · immediate joiner · Pune / remote / relocation",
}

# understand -> build -> evaluate -> ship  (and loop until the evals are green)
graph = StateGraph(Engineer)
for step in ("understand", "build", "evaluate", "ship"):
    graph.add_node(step, lambda s: s)
graph.set_entry_point("understand")
graph.add_edge("understand", "build")
graph.add_edge("build", "evaluate")
graph.add_conditional_edges("evaluate", lambda s: "ship" if s else "build")
graph.add_edge("ship", END)

graph.compile().invoke(manish)  # -> 🚀
```

---

### `$ manish.career --trace`

```text
career_trace · 4+ yrs                                                     impact         when
├─ [AGENT]    ITC Infotech  Accor AI Agent Store · Bedrock + LangGraph    3/10 live      2026
│  ├─ [RAG]                 Portal assistant · ChromaDB · multimodal RAG  shipped        2026
│  └─ [LLM]                 Email triage · labels · priority · drafts     shipped        2026
├─ [PIPELINE] TexAu         gen.visalaw.ai · NestJS + FastAPI + Celery    latency −40%   2025–26
├─ [DB]       ZYKRR         CX analytics · Postgres materialized views    queries −50%   2024–25
└─ [API]      Box Ventures  E-commerce + CRM · CI/CD                      releases −45%  2022–24

● all checks passed · 4/4 roles shipped                                   [ HIRE ME ]
```

---

### How I build agentic systems

```mermaid
flowchart LR
    U([User / Event]) --> R{{Router agent}}
    R -->|knowledge| RAG[(RAG<br/>vector DB)]
    R -->|actions| T[Tools<br/>tickets · APIs · DB]
    R -->|reasoning| L[LLM<br/>AWS Bedrock / OpenAI]
    RAG --> L
    T --> L
    L --> G[Guardrails<br/>+ evals]
    G -->|pass| P([Production])
    G -->|fail| R
    P -.->|traces| O[LangSmith<br/>observability]
    O -.-> R

    classDef base fill:transparent,stroke:#8b949e,stroke-width:1px;
    classDef accent fill:transparent,stroke:#a78bfa,stroke-width:1.5px;
    class U,RAG,T,L,O base;
    class R,G,P accent;
```

---

### Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,ts,js,py,fastapi,react,nextjs,tailwind&theme=dark" alt="Languages and frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,kafka,supabase,graphql,aws,azure,docker,kubernetes&theme=dark" alt="Data and cloud" /><br/>
  <img src="https://skillicons.dev/icons?i=terraform,nginx,githubactions,jest,git,linux,vercel,java,go&theme=dark" alt="DevOps and tools" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-161b22?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LangChain-161b22?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/AWS%20Bedrock-161b22?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Bedrock" />
  <img src="https://img.shields.io/badge/OpenAI-161b22?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Pinecone-161b22?style=flat-square&logoColor=white" alt="Pinecone" />
  <img src="https://img.shields.io/badge/ChromaDB-161b22?style=flat-square&logoColor=white" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/LangSmith-161b22?style=flat-square&logoColor=white" alt="LangSmith" />
  <img src="https://img.shields.io/badge/Pytest-161b22?style=flat-square&logo=pytest&logoColor=white" alt="Pytest" />
  <img src="https://img.shields.io/badge/Stripe-161b22?style=flat-square&logo=stripe&logoColor=white" alt="Stripe" />
</p>

---

### Certifications & wins

| | |
|---|---|
| ☁️ **AWS Certified AI Practitioner** (AIF-C01) | 🥈 **Smart India Hackathon** — National Finals Runner-Up (DRDO) |
| ☁️ **Microsoft Azure Fundamentals** (AZ-900) | 🏆 **PMC Innovation Hackathon** — Winner |
| 🎓 **B.E. Computer Science** — GPA 9.1 / 10 | ⭐ **HackerRank** — 6-star problem solver |

---

### Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=ManishBB&hide_border=true&background=0D1117&stroke=30363D&ring=A78BFA&fire=A78BFA&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=A78BFA&sideLabels=8B949E&dates=8B949E" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=ManishBB&hide_border=true&background=FFFFFF&stroke=D0D7DE&ring=6965E6&fire=6965E6&currStreakNum=1F2328&sideNums=1F2328&currStreakLabel=6965E6&sideLabels=656D76&dates=656D76" />
  <img src="https://streak-stats.demolab.com?user=ManishBB&hide_border=true" alt="GitHub streak" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ManishBB/ManishBB/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ManishBB/ManishBB/output/github-snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/ManishBB/ManishBB/output/github-snake.svg" />
</picture>

</div>

---

<details>
<summary><b>More about me</b></summary>
<br/>

- 🔭 Currently building production agents and exploring **AI security, guardrails & red-teaming**
- 💬 Ask me about **Node.js, NestJS, Python, LangGraph, RAG, PostgreSQL performance, AWS**
- 📝 I write on [Hashnode](https://manishbhamare.hashnode.dev/), [Medium](https://medium.com/@manishbhamare) and [dev.to](https://dev.to/manishbb)
- ⚡ Fun fact: I perform **stand-up as storytelling & poetry**

**Elsewhere:**
[Stack Overflow](https://stackoverflow.com/users/9918963) ·
[LeetCode](https://www.leetcode.com/mrfictioncoder) ·
[HackerRank](https://www.hackerrank.com/desireddreamer) ·
[GeeksforGeeks](https://auth.geeksforgeeks.org/user/manishbhamare) ·
[X / Twitter](https://twitter.com/mrfictioncoder) ·
[Instagram](https://instagram.com/desireddreamer)

</details>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=manishbb&label=profile%20views&color=161b22&style=flat-square" alt="Profile views" />
</p>
