# Hoi, I'm Julius

### M.Sc. Artificial Intelligence @ UZH | Data Engineer @ Swissgrid | Creator of [Amortia](https://amortia.cloud)

I'm an AI Master's student at the **University of Zurich**, with a background in **Statistics and Data Science** from **LMU Munich**. I build data platforms for energy and blockchain research, and design verifiable economic, identity, and audit infrastructure for autonomous AI agents. My interests connect distributed systems, mechanism design, data engineering, and execution-verified agent infrastructure.

---

### 🚀 Currently...

- **Building [Amortia](https://amortia.cloud)** ([`amortia/amortia`](https://github.com/amortia/amortia)) — an open-source (`Apache-2.0`) W3C DID identity, dynamic congestion pricing, cryptographic receipt auditing, and Layer-2 USDC batch settlement overlay for unmodified **MCP** and **A2A** AI agents, spun out of my UZH Master's thesis ([`a2a-mcp-econ`](https://github.com/JuliusLhamo/a2a-mcp-econ)).
- **Data Engineer at Swissgrid** (Performance Monitoring), building energy-market ETL pipelines, an ENTSO-E transformation microservice, and the validation, orchestration, and monitoring around them.
- **Building MAP** at UZH (Blockchain & DLT Group): a self-hosted multichain blockchain research platform, with work on snapshot-bound history APIs and a Kubernetes/GitOps migration.

---

### 🛠 Tech Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Languages** | Python, Solidity (`0.8.26`), SQL, C++, Java |
| **Agent & Protocol Stack** | MCP (FastMCP / stdio bridge), A2A, `x402`, W3C DIDs (`did:erc8004`), EIP-712, EIP-1559 / Virtual-AMM pricing |
| **Data & Storage** | ClickHouse, PostgreSQL, SQLite (WAL), Kafka, Redis, Elasticsearch, Delta Lake |
| **Pipelines & Orchestration** | Temporal, Camunda, FME, Spark Structured Streaming |
| **Platform & DevOps** | Docker, Kubernetes (`kind` / `k3s`), Helm v3, Kustomize, Argo CD, GitHub Actions, GHCR, Cloudflare |
| **Services & Gateways** | FastAPI, ASGI middleware, `ForwardAuth` / `ext_authz`, REST / JSON-RPC / SSE, XSD/XML validation |
| **Observability** | Prometheus, Grafana, Alertmanager, OpenTelemetry (OTLP), MLflow 3, Grafana Tempo, Tableau, Weights & Biases |
| **AI / ML** | PyTorch, `vllm-metal`, reinforcement learning, multi-agent mechanism design, NLP/RAG |
| **Web3 & Verification** | Foundry (unit & fuzz testing), Base L2 (ETH / ERC-20 USDC), Slither, differential testing, historical replay |

---

### 🧪 Featured Projects

#### ⚡ [Amortia](https://amortia.cloud) — Economic, Identity & Audit Layer for Autonomous AI Agents

*Open-Source Product ([`amortia/amortia`](https://github.com/amortia/amortia), Apache-2.0) · UZH BDLT Master's Thesis ([`JuliusLhamo/a2a-mcp-econ`](https://github.com/JuliusLhamo/a2a-mcp-econ))*

- **Zero-modification integration:** wraps unmodified MCP tool servers and A2A specialist agents via a 1-line FastMCP/ASGI middleware, a Docker/Kubernetes Helm sidecar (`amortia-proxy`), or a local stdio bridge (`amortia-bridge`) for Claude Desktop, Cursor, Windsurf, and Cline.
- **Verifiable identity & cryptographic receipts:** serves W3C DID documents (`/.well-known/did.json`) anchored to ERC-8004, signs SHA-256 `output_hash` receipts on every HTTP/SSE response, and verifies tamper-evident hash-chained JSONL ledgers offline or against RPC (`amortia-audit verify`).
- **Dynamic congestion pricing & spend firewall:** implements EIP-1559 utilization-adaptive fees (with a formally proven stability bound $\delta\eta < 2$) and convex Virtual-AMM capacity barriers; live evaluation across **7 open-weights LLMs** shows **23.9×–31.2× runaway retry-storm spend suppression** at **0.47% latency overhead** (`14.8B` scale) and **95.6%** oracle welfare efficiency.
- **1,130× Layer-2 settlement amortization:** off-chain cumulative EIP-712 payment vouchers settle asynchronously on **Base L2** (`EscrowBatchSettlement.sol`, ETH & ERC-20 USDC, $O(1)$ Pull-Over-Push claims, 15/15 Foundry unit + fuzz tests), reducing L2 execution gas to **78.8 gas/call** and validated with a strictly causal Guarded-DP settlement daemon across **57,600 real Base Mainnet blocks**.
- **Production observability:** native Prometheus `/metrics`, auto-provisioned Grafana dashboards, Alertmanager rules, and OpenTelemetry / MLflow 3 GenAI tracing.

#### 🧱 MAP — Multichain Analytics Platform

*University of Zurich, Blockchain & DLT Group — Master's Project & Independent Study*

- **Ethereum data at scale:** a stored release covering **26M+ blocks**, a **3.73B-event token-transfer index**, and a discovery catalog of **1.83M contracts** in ClickHouse.
- **Durable ingestion:** Cryo/web3.py → transactional Kafka → ClickHouse, orchestrated with **Temporal**, with **250-block checkpoints**, coverage tracking, restart-safe backfills, and synchronization against the provider's finalized head.
- **Research access:** FastAPI APIs, scoped keys, normal/admin roles, Redis-backed request limits, and project-table workspaces. Resumable Parquet imports include schema review and reconciliation; a **973 MB / 999,424-row** local trial completed alongside reads and chain ingestion.
- **Multichain validation:** bounded Alchemy pilots on **Polygon, Arbitrum, Base, and BNB Smart Chain**, reconciling blocks, transactions, and logs against frozen provider payloads over four blocks per chain.
- **Lakehouse prototype:** a blocks-only **Spark/Delta Lake shadow pipeline** with Bronze/Silver/Gold transformations, schema contracts, and quarantine; replay, recovery, and time travel tested on synthetic workloads up to **100K blocks**.
- **Current work:** snapshot-bound history pagination in an isolated, tested API release candidate, plus a **k3s/Argo CD** migration design for **dev → staging → production**.

---

### 📫 Connect with me

- **Website & Docs:** [amortia.cloud](https://amortia.cloud) · [Brand Kit](https://amortia.cloud/brand/brand-kit.html)
- **GitHub Org:** [`github.com/amortia`](https://github.com/amortia)
- **Email:** [julius.landes@amortia.cloud](mailto:julius.landes@amortia.cloud)
- **LinkedIn:** [Julius Landes](https://linkedin.com/in/juliuslandes)
- **Languages:** German (Native), English (C1)
