<div align="center">

# Jash Thakkar

**AI Systems Engineer & Independent Researcher** · Founder & Lead Research Engineer at [**SymtraceLabs**](https://github.com/symtrace)

*Building neuro-symbolic models, physics-informed world models, and deterministic developer systems-from first principles to bare metal.*

<p>
  <a href="https://jasht.in"><kbd>&nbsp;Portfolio · jasht.in&nbsp;</kbd></a>
  &nbsp;
  <a href="https://blog.jasht.in"><kbd>&nbsp;Technical Blogs · blog.jasht.in&nbsp;</kbd></a>
  &nbsp;
  <a href="https://linkedin.com/in/thejashthakkar"><kbd>&nbsp;LinkedIn&nbsp;</kbd></a>
  &nbsp;
  <a href="https://x.com/the_JashThakkar"><kbd>&nbsp;X / @the_JashThakkar&nbsp;</kbd></a>
</p>

</div>

---

> [!IMPORTANT]
> **Research Thesis:** Modern AI systems rarely fail because models are too small-they fail because we treat program structure, physical laws, memory, and runtime constraints as afterthoughts. My work sits at the intersection of **machine learning systems**, **compilers**, and **low-latency execution**.

### How I Approach Systems

```diff
- Treating LLMs as black-box wrappers glued together with prompt chains
+ Grounding neural architectures in LLVM IR graphs, physical invariants, and structured memory

- Evaluating coding agents solely on whether unit tests pass
+ Auditing structural intent, AST semantics, and repository-level reliability

- Shipping cloud-bound inference pipelines with opaque latency overhead
+ Compiling models to microcontrollers, WebAssembly, ONNX Runtime, and embedded JVMs
```
---

### Flagship Independent Research & Builds

| System / Paper | Domain | What It Explores & Proves | Core Stack |
| :--- | :--- | :--- | :--- |
| **[JanusIR-500M-Research](https://blog.jasht.in/home)** | Compiler AI · GNNs | A **545.7M-parameter** hybrid architecture fusing causal language decoders with relational graph attention over **LLVM IR**-teaching neural networks how compilers reason about program logic. | `PyTorch` `LLVM` `GNNs` `Hugging Face` |
| **[PI-WorldModel](https://blog.jasht.in/home)** | World Models · Edge AI | An open-source physics-informed latent world model that respects basic motion laws without hallucinating physics, running on microcontrollers in **2.94 microseconds**. | `PyTorch` `C` `Embedded Systems` |
| **[Symtrace](https://github.com/symtrace/symtrace)** | Static Analysis · DevTools | A deterministic semantic Git diff engine that replaces line-based diffs with AST-level `MOVE`, `RENAME`, and `MODIFY` detection using `tree-sitter` and `BLAKE3`. | `Rust` `tree-sitter` `BLAKE3` `Git` |
| **[KAG vs RAG](https://github.com/JashT14/KAG_vs_RAG)** | Retrieval · Benchmarking | Controlled research benchmark pitting Knowledge-Augmented Generation (Neo4j graphs) against vector RAG on multi-hop reasoning, scored via LLM-as-Judge. | `Python` `Neo4j` `Vector Search` |
| **[AI-Memory-Systems](https://github.com/JashT14/AI-Memory-Systems)** | Agentic AI · Cognition | Systems-level exploration of Short-Term (STM) and Long-Term (LTM) memory architectures and contextual retrieval for persistent autonomous agents. | `Python` `Agentic Systems` |
| **[Java-Embedded-ML](https://github.com/JashT14/Java-Embedded-ML)** | Inference Optimization | Embedding Python-trained ML models directly inside legacy Java runtimes for **sub-millisecond inference** with zero network serialization overhead. | `Java` `Python` `ONNX` |

<details>
<summary><b>Explore more systems: Local-First Retrieval, Simulations & Infrastructure</b></summary>
<br />

* **VectorVault** - An offline semantic search engine written from scratch in **C** (vector embeddings + cosine similarity) and compiled to **WebAssembly** for portable, zero-backend retrieval.
* **KnowledgeVault** - Privacy-first, on-device mobile RAG pipeline running entirely locally on Android using **React Native** and **ONNX Runtime**.
* **[1D-Quantum-Wave-Packet-Propagation](https://github.com/JashT14/1D-Quantum-Wave-Packet-Propagation)** - Numerical simulation of the Schrödinger equation for Gaussian wave packets, extracting emergent classical motion from expectation values.
* **Canontra (SymtraceLabs)** - Exploring polyglot program identity and canonical intermediate representations for deterministic code intelligence.

</details>

---

### Selected Technical Writing & Field Notes

I write long-form deep dives at [**blog.jasht.in**](https://blog.jasht.in) on the mechanics behind AI architectures, compiler diagnostics, and production reliability-skipping surface summaries in favor of benchmarks and first-principles breakdowns.

<details open>
<summary><b>Recent Essays & Research Breakdowns</b></summary>
<br />

* **AI & World Models**
  * *PI-WorldModel: Teaching AI How to Dream Without Hallucinating Physics*
  * *JanusIR-500M: Teaching Neural Networks How Compilers Actually Think*
  * *Your AI Coding Agent Passed the Tests. It Still Broke the Repository* (SWE-CC & agent governance)
  * *TimesFM-3: What Changed in Google's Time-Series Foundation Model?*
* **Systems, Compilers & Reliability**
  * *The Engineering of Great Error Messages* (diagnostics from Rust & Clang to custom CLIs)
  * *When GitHub Breaks: The Hidden Dependencies of Modern Software Delivery*
  * *The $6.3 Billion Lesson: Protecting More Than the Private Key*
  * *Designing AI Memory Systems* & *Backend Systems from First Principles*

</details>

---

### Technical Toolkit

<details>
<summary><b>View Languages, ML Systems & Infrastructure Stack</b></summary>
<br />

| Layer | Technologies |
| :--- | :--- |
| **Core & Systems** | `Rust` · `C` · `Python` · `Java` · `TypeScript` · `WebAssembly` |
| **AI, ML & Compilers** | `PyTorch` · `LLVM IR` · `ONNX Runtime` · `GNNs` · `tree-sitter` · `scikit-learn` · `MLflow` |
| **Retrieval & Data** | `Neo4j` · `PostgreSQL` · `MongoDB` · `SQLite` · `Vector Search` · `RAG / KAG` |
| **Platform & Cloud** | `Docker` · `Kubernetes` · `Terraform` · `AWS` · `GCP` · `GitHub Actions` |

</details>

---

> [!TIP]
> **Currently open to:** AI Systems Engineering, ML Systems, and Research Engineering roles-as well as collaborations on neuro-symbolic code models, embedded world models, and deterministic developer tooling.

If you're working on hard problems in **agentic architectures, compiler-aware AI, or low-latency ML**, I'd love to trade notes. Reach out via [LinkedIn](https://linkedin.com/in/thejashthakkar), [X](https://x.com/the_JashThakkar), or explore the full archive at [jasht.in](https://jasht.in).
