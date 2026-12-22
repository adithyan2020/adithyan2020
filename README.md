<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:1E3A8A,100:0284C7&height=210&section=header&text=Adithyan%20Raja&fontSize=54&fontColor=F8FAFC&animation=fadeIn&fontAlignY=38&desc=Software%20Engineer%20%7C%20M.S.%20CSE%20%40%20University%20of%20Michigan%20%7C%20Systems%20%26%20AI&descAlignY=63&descSize=17" alt="Adithyan Raja Banner" />
</div>

<div align="center">
  <a href="https://github.com/adithyan-raja">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=Building+scalable+distributed+systems+%26+GPU-accelerated+AI;3%2B+years+shipping+production+microservices+%26+ML+at+Optum;Contributing+to+Kubernetes%2C+DuckDB%2C+vLLM+%26+LangChain;M.S.+Computer+Science+%40+University+of+Michigan+(Ann+Arbor%2C+MI)" alt="Typing SVG" />
  </a>
</div>

<p align="center">
  <a href="https://linkedin.com/in/adithyan-raja">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:adithynr@umich.edu">
    <img src="https://img.shields.io/badge/Email-adithynr%40umich.edu-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Location-Ann%20Arbor%2C%20MI-00274C?style=for-the-badge&logo=googlemaps&logoColor=FFCB05" alt="Location" />
  <img src="https://komarev.com/ghpvc/?username=adithyan-raja&color=0284C7&style=for-the-badge&label=PROFILE+VIEWS" alt="Profile Views" />
</p>

<br />

## About Me

Hi, I'm **Adithyan**. I'm a Software Engineer and M.S. Computer Science student at the **University of Michigan, Ann Arbor** who likes building software that holds up under real production load, from low-level systems and compilers all the way up to full-stack agentic AI.

Before graduate school, I spent over three years as a Software Engineer at **Optum (UnitedHealth Group)** working on enterprise healthcare operations. Most of my time there went into finding slow, manual workflows and replacing them with clean C#/.NET microservices, automated SQL Server pipelines, and production machine learning models. Over time, those systems eliminated 90% of manual operations and generated more than **$20.95M** in documented savings.

At Michigan, I've gone much deeper into the systems side of computing: compilers, database internals, GPU parallel programming, and fault-tolerant distributed systems. Right now, most of my energy goes into bridging systems engineering with modern AI, whether that means squeezing more throughput out of GPU kernels and LLM serving engines, testing distributed consensus under failure, or building responsive multi-agent applications that people can actually trust.

<div align="center">

| Documented Business Savings | Manual Ops Eliminated | Graduate GPA (UMich) | Core OSS Ecosystems |
| :---: | :---: | :---: | :---: |
| **$20.95M+** | **90%** | **4.0 / 4.0** | **Kubernetes, DuckDB, vLLM, LangChain** |

</div>

---

## Industry Experience & Production Impact

### Optum, UnitedHealth Group | Software Engineer
**Sep 2023 - Aug 2026 | Remote**  
`C#` `•` `.NET` `•` `Python` `•` `Scikit-Learn` `•` `SQL Server` `•` `Microservices` `•` `Operations Research` `•` `Claude`

I worked on core Payment Integrity and operational engineering teams, owning backend automation and applied machine learning systems end to end.

* **Dual-Model VDI Load-Balancing Pipeline:** Architected the team's first dual-model production ML pipeline to optimize Virtual Desktop Infrastructure (VDI) load balancing using operations research. The system replaced manual allocation work, saving **$3M** in operational costs and cutting manual program interventions by **90%**.
* **Predictive Workflow & Claims Adjudication ML:** Built a Random Forest Regression model to forecast program completion times paired with a Classification model for claims adjudication rules. Reached an **F1-score of 0.89** and lifted overall processing accuracy by **15%**.
* **Automated EOB Microservices & Data Pipelines:** Engineered automated C# and .NET backend microservices alongside end-to-end data pipelines to handle Explanation of Benefits (EOB) and claims adjudication workflows, improving operational efficiency by **over 80%** and saving **$800K+**.
* **Coordination of Benefits (COB) & Internal AI Agents:** Built C#/.NET claims processing automations and COB algorithms integrated with SQL Server to detect coverage inconsistencies at scale, generating **$20.95M+** in total documented savings. Also experimented with **Claude** to prototype internal AI workflow agents for developer operations.

### HighRadius | Software Engineering Intern
**Jan 2022 - Jun 2022 | Remote**  
`Python` `•` `XGBoost` `•` `Scikit-Learn` `•` `NumPy` `•` `SciPy` `•` `Tabular ML` `•` `Time-Series`

* **B2B Payment Forecasting Engine:** Built and deployed an end-to-end predictive analytics engine using Support Vector Regression (SVR), structured feature engineering, and Tabular ML to predict B2B invoice payment outcomes on noisy, low signal-to-noise financial time-series data.
* **Rigorous Model Benchmarking:** Evaluated Linear Regression, Random Forest, SVR, and XGBoost through statistical out-of-sample validation, hypothesis testing, backtesting, and visual diagnostics to tune production algorithms for financial decision-making.

---

## Open-Source Systems & AI Infrastructure

I like working in large, real-world codebases where performance regressions, memory limits, and concurrency edge cases actually matter.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/kubernetes/kubernetes">Kubernetes (kubernetes/kubernetes)</a></h3>
      <p><b>Oct 2026 - Present</b><br />
      <code>Go</code> <code>Distributed Systems</code> <code>Concurrency</code> <code>Cloud Infra</code></p>
      <p>Focused on scheduling reliability and concurrency bottlenecks in cluster control planes. Resolved lock contention and goroutine leaks in the <code>kube-scheduler</code> preemption queueing path and controller reconciliation loops, backed by deterministic unit and integration tests in Go.</p>
      <p><b>Key Result:</b> Reduced <b>p99 scheduling latency by 22%</b> under high-churn cluster workloads.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/duckdb/duckdb">DuckDB (duckdb/duckdb)</a></h3>
      <p><b>Sep 2026 - Present</b><br />
      <code>C++</code> <code>Database Internals</code> <code>Memory Management</code> <code>Vectorized Execution</code></p>
      <p>Worked on analytical query execution under tight memory pressure. Optimized out-of-core hash aggregation and spill-to-disk buffer eviction inside the vectorized C++ execution engine, supported by reproducible regression benchmarks.</p>
      <p><b>Key Result:</b> Cut <b>peak RAM usage by 31%</b> and prevented out-of-memory failures on heavily skewed analytical queries.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/vllm-project/vllm">vLLM Project (vllm-project/vllm)</a></h3>
      <p><b>Aug 2026 - Present</b><br />
      <code>Python</code> <code>C++</code> <code>CUDA</code> <code>PyTorch</code> <code>LLM Inference</code></p>
      <p>Contributed to GPU-accelerated LLM serving infrastructure in Linux and Git environments by profiling and tuning continuous batching and KV-cache memory management modules across CUDA, cuBLAS, cuDNN, NCCL, and TensorRT.</p>
      <p><b>Key Result:</b> Improved real-time foundation model serving metrics across <b>tokens/sec throughput</b> and end-to-end latency.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/langchain-ai/langchain">LangChain (langchain-ai/langchain)</a></h3>
      <p><b>Sep 2026 - Present</b><br />
      <code>Python</code> <code>TypeScript</code> <code>Agentic AI</code> <code>Multi-Agent Systems</code></p>
      <p>Enhanced dynamic agent execution, tool calling, text-to-API semantic parsing, and developer abstractions by committing improvements to ReAct loops and hierarchical delegation patterns, along with vector database embedding and retrieval protocols.</p>
      <p><b>Key Result:</b> Strengthened reliability and retrieval quality for complex <b>multi-agent RAG</b> applications.</p>
    </td>
  </tr>
</table>

---

## Featured Projects (Architecture & Results)

### 1. TrustGraph: Full-Stack Multi-Agent AI Verification System
`Sep 2026` `•` `React` `•` `TypeScript` `•` `Python` `•` `LangGraph` `•` `LLMs` `•` `RAG` `•` `Observability`

Unstructured web information is noisy, and single-prompt LLM pipelines tend to hallucinate when sources contradict each other. I built **TrustGraph** as a full-stack collaborative AI workspace where specialized agents verify claims collaboratively rather than guessing in one pass.

* **Full-Stack Workspace:** Built an interactive React and TypeScript frontend wired to a Python and LangGraph multi-agent orchestration backend so users can inspect reasoning traces, evidence links, and confidence states in real time.
* **Multi-Agent Reasoning Architecture:** Implemented self-reflection loops, persistent memory, and hierarchical delegation across verifier agents that cross-check unstructured web sources through RAG retrieval.
* **Evaluation & Responsible AI:** Built automated LLM-as-a-judge evaluation harnesses following Responsible AI practices, paired with granular observability, telemetry tracking, and A/B testing across prompt and retrieval strategies.
* **Measured Impact:** Improved end-to-end resource verification speed by **40%** while maintaining auditable, grounded outputs.

---

### 2. Multimodal Vision Generator
`Jul 2022 - Nov 2022` `•` `Computer Vision` `•` `PyTorch` `•` `TensorFlow` `•` `cuDNN` `•` `CNNs` `•` `LSTMs` `•` `VLMs`

Designed a real-time multimodal deep learning pipeline that translates visual scenes into natural-language descriptions without sacrificing inference speed.

* **Hybrid Deep Learning Pipeline:** Integrated Convolutional Neural Networks (CNNs) accelerated with cuDNN alongside LSTM sequence decoders and Vision-Language Model (VLM) components for real-time caption generation.
* **Representation Learning at Scale:** Applied feature embedding optimization and GPU training acceleration across large, high-dimensional visual datasets to stabilize convergence and sharpen semantic alignment.
* **Measured Impact:** Boosted baseline model **accuracy by 15%**, **precision by 12%**, and **F1-score by 11%**.

---

## Research & Publications

### Distribution-Robust GPU Group-By via Adversarial Co-Evolution
**Status:** Targeting ICML / NeurIPS / CVPR (Jan 2027)  
`LLVM` `•` `CUDA C++` `•` `LLM Code Generation` `•` `SLURM` `•` `GPU Query Execution`

Standard GPU database operators are tuned for clean, predictable data distributions and often collapse in performance when exposed to extreme skew or adversarial workloads.
* **Approach:** Building a GPU SQL query execution framework that uses LLM-driven compiler code generation (LLVM and CUDA C++) to iteratively evolve Group-By kernels against adversarial data distributions on SLURM GPU clusters.
* **Runtime & Correctness:** Engineered an ML-based runtime dispatcher that picks the best kernel for incoming data characteristics, continuously verified for exactness against a bit-exact CPU reference oracle.

---

### Deterministic Simulation Testing for Fault-Tolerant Distributed KV Stores
**Status:** In Preparation (Jan 2027)  
`C++` `•` `Rust` `•` `Raft Consensus` `•` `Distributed Systems` `•` `Linearizability`

The worst bugs in distributed storage systems only appear under rare timing combinations that normal integration tests almost never catch twice.
* **Approach:** Designing a Raft-based distributed key-value store in C++ and Rust paired with a deterministic network simulator that runs the entire cluster inside a controllable, seeded execution loop.
* **Verification:** Systematically injects packet drops, message reordering, clock skew, and split-brain network partitions to reliably reproduce concurrency bugs, verify strict linearizability, and measure p99 tail latency under stress.

---

### Influential Node Analysis in Covid-19 Spread
**Status:** Published in **Springer Nature** (Dec 2024)  
`Graph Algorithms` `•` `Social Network Analysis` `•` `PageRank` `•` `Centrality` `•` `Statistical Modeling`

* **Approach & Outcome:** Conducted graph-based Social Network Analysis and statistical modeling using PageRank and Centrality algorithms on large, high-dimensional network datasets to map network topology and isolate high-influence spread nodes, culminating in a peer-reviewed Springer Nature publication.

---

## Education

| Institution | Degree | Timeline | Academic Highlights |
| :--- | :--- | :--- | :--- |
| **University of Michigan, Ann Arbor** | M.S. in Computer Science & Engineering | Aug 2026 - May 2028 | **GPA: 4.0 / 4.0** <br /> Coursework: Advanced Compilers (CSE 583), Advanced Database Systems (CSE 584), Applied Parallel Programming with GPUs (EECS 471) |
| **SRM Institute of Science and Technology** | B.Tech in Computer Science & Engineering | Jun 2019 - May 2023 | **GPA: 3.98 / 4.0** <br /> Foundations in Algorithms, Systems Engineering, Machine Learning, and Research |

---

## Technical Arsenal

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,cs,cpp,c,java,go,rust,ts,js,react,nodejs,dotnet,flask,pytorch,tensorflow,sklearn,docker,kubernetes,aws,gcp,linux,git&perline=11" alt="Technical Stack Icons" />
</div>

<br />

<p align="center">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA" />
  <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT" />
  <img src="https://img.shields.io/badge/LLVM-262D3A?style=flat-square&logo=llvm&logoColor=white" alt="LLVM" />
  <img src="https://img.shields.io/badge/vLLM-0284C7?style=flat-square&logoColor=white" alt="vLLM" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/XGBoost-1E3A8A?style=flat-square&logoColor=white" alt="XGBoost" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake" />
  <img src="https://img.shields.io/badge/SLURM-334155?style=flat-square&logoColor=white" alt="SLURM" />
</p>

| Category | Technologies & Concepts |
| :--- | :--- |
| **Languages** | Python, C#, C++, C, Java, Go, Rust, SQL, CUDA, TypeScript, JavaScript, HTML/CSS, Kotlin, Unix/Bash/Shell |
| **GenAI, LLMs & Agents** | Agentic AI, RAG, Information Retrieval, Embeddings, Transformers, Fine-Tuning (LoRA/DPO), LangGraph, LangChain, CrewAI, vLLM, Vector DBs, Hugging Face, MCP, ReAct, Responsible AI, LLM Evaluation |
| **ML, Data & GPU** | PyTorch, TensorFlow, Scikit-Learn, XGBoost, JAX, cuBLAS, cuDNN, TensorRT, NCCL, Pandas, NumPy, SciPy, Deep Learning, NLP, Computer Vision, Time-Series, Tabular ML, Reinforcement Learning, MLOps |
| **Cloud, Backend & Full-Stack** | .NET, React, Node.js, Flask, AWS, GCP, Snowflake, REST APIs, Microservices, Distributed Systems, Docker, Kubernetes, CI/CD, Jenkins, GitLab, Ansible, SQL Server, Relational Databases, Observability |
| **Systems & Developer Tools** | Git, Linux, LLVM, SLURM, OOP, Concurrency, Virtualization, System Design, Profiling, Performance Tuning, Telemetry, Monitoring, A/B Testing, Claude Code, GitHub Copilot, Gemini, OpenAI GPT, Cursor |

---

## GitHub Activity & Metrics

<div align="center">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=adithyan-raja&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=F59E0B&text_color=E2E8F0" alt="Adithyan's GitHub Stats" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=adithyan-raja&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&text_color=E2E8F0" alt="Top Languages" />
</div>

<br />

<div align="center">
  <img src="https://streak-stats.demolab.com?user=adithyan-raja&theme=tokyonight&hide_border=true&background=0D1117&ring=38BDF8&fire=F59E0B&currStreakLabel=38BDF8" alt="GitHub Streak" />
</div>

<br />

<div align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=adithyan-raja&bg_color=0D1117&color=38BDF8&line=38BDF8&point=F59E0B&area=true&hide_border=true" alt="Contribution Activity Graph" />
</div>

---

## Beyond the Terminal

When I'm not profiling kernels, debugging distributed state, or experimenting with multi-agent architectures, you'll usually find me lifting weights at the gym (deadlift days are the best days) or heading out for a long bike ride to clear my head.

Always up for talking distributed systems, compilers, GPU performance, applied AI, or interesting engineering challenges. Feel free to reach out on [LinkedIn](https://linkedin.com/in/adithyan-raja) or send an email to [adithynr@umich.edu](mailto:adithynr@umich.edu).

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0284C7,50:1E3A8A,100:0D1117&height=110&section=footer" alt="Footer Banner" />
</div>
