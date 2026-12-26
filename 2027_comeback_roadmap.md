# 2027 Comeback Plan — 4-Month Job Sprint (Cloud & Blockchain)

> [!NOTE]
> **Goal:** Get **hireable and into interviews within 3–4 months (Jan–Apr 2027)** starting from ground zero, then deepen into mastery (Months 5–12) *while working*.
> **Core Language:** **Python** (+ **SQL**, plus just enough **Solidity** in Month 3)
> **Pace:** ~3 hours/day, Mon–Sat (~310 focused hours in 4 months). Sunday = rest + catch-up.

---

## Sprint Timeline (Jan – Apr 2027)

```mermaid
flowchart LR
    M1["Month 1 (Jan)<br/>Foundations + Python + SQL"] --> M2["Month 2 (Feb)<br/>FastAPI + Docker + AWS"]
    M2 --> M3["Month 3 (Mar)<br/>Blockchain + Flagship Project"]
    M3 --> M4["Month 4 (Apr)<br/>Interviews + Full Apply Sprint"]
```

---

### Month 1 (Jan 2027): Foundations + Python + SQL
*Stop feeling like a beginner. Build the base that everything else stands on.*

| Week | Core Learning (90 min/day) | Build / Output (60 min/day) |
| :--- | :--- | :--- |
| **Wk 1** | Internet basics (IP, DNS, HTTP, ports), Linux CLI, Git & GitHub | Daily commits with small Python scripts (variables, loops, functions) |
| **Wk 2** | Python core: data structures, OOP, files, exceptions, virtualenvs | Small CLI utility pushed to GitHub |
| **Wk 3** | **SQL (PostgreSQL):** SELECT, JOINs, GROUP BY, indexes, ACID | Schema + queries for a mini Expense/Record Tracker |
| **Wk 4** | Python + PostgreSQL + `pytest` unit tests + HTTP/REST basics | **Mini-Project:** Working CLI Tracker with Postgres & tests |

- **Daily 30 min:** Easy Python DSA (Arrays, Strings, HashMaps) — target **~35–40 problems** this month.

---

### Month 2 (Feb 2027): Cloud Core (FastAPI + Docker + AWS)
*Build and deploy a real backend to the cloud — this is what unlocks India Cloud/Backend jobs.*

| Week | Core Learning (90 min/day) | Build / Output (60 min/day) |
| :--- | :--- | :--- |
| **Wk 5** | **FastAPI:** endpoints, Pydantic validation, error handling, JWT auth | Authenticated REST API connected to PostgreSQL |
| **Wk 6** | **Docker & Docker Compose:** containers, images, volumes, networking | Containerize FastAPI + Postgres (runs with one command) |
| **Wk 7** | **AWS Core (Free Tier):** IAM (least privilege), S3, EC2/ECS, RDS, VPC basics | Deploy your containerized API live on AWS with S3 file upload |
| **Wk 8** | **GitHub Actions (CI/CD):** auto-run `pytest` + deploy on push + basic logging | **Checkpoint:** Live, deployed Cloud API URL + clean README diagram |

- **Daily 30 min:** Easy–Medium DSA (Two Pointers, Sliding Window, Stacks/Queues, Binary Search) — cumulative **~80 problems**.
- **Late Feb:** Start **honest 1-page resume draft** (remove buzzwords you can't defend).

---

### Month 3 (Mar 2027): Blockchain Core + Flagship Project + Early Applying
*Turn your specialization into a live, explainable differentiator.*

| Week | Core Learning (90 min/day) | Build / Output (60 min/day) |
| :--- | :--- | :--- |
| **Wk 9** | **Blockchain First Principles:** SHA-256 hashing, Merkle trees, blocks, PoW vs. PoS, wallets, gas, Ethereum vs. Hyperledger Fabric | Tiny ~80-line toy blockchain in Python |
| **Wk 10** | **Solidity + Local Testnet:** mappings, events, access control, basic security checks (Foundry/Hardhat) | Write, test & deploy `DocumentRegistry.sol` on **Sepolia testnet** |
| **Wk 11** | **Integrate Cloud + Blockchain (`web3.py`):** wire your Month 2 FastAPI + S3 + Postgres backend to the Solidity contract | **Flagship Project:** **Verifiable Document Vault** (Upload → S3 + DB → SHA-256 hash on-chain → `/verify` returns Authentic/Tampered) |
| **Wk 12** | Polish README, architecture diagram, simple web UI + **finalize 1-page ATS resume** | **Begin sending first wave of applications** (20–30 tailored) |

- **Daily 30 min:** Mon/Wed/Fri **Aptitude & SQL/CS Core (OS, DBMS, Networks, OOP)** · Tue/Thu/Sat **DSA (Trees, Graphs, BFS/DFS)**. Cumulative **~115–125 problems**.

---

### Month 4 (Apr 2027): Mock Interviews + Aggressive Hiring Sprint
*Convert your proof of work into real offers.*

- **Daily Split:**
  - **60 min:** Applications & cold LinkedIn outreach (GCCs, product/fintech startups, Cloud/Web3 teams, plus TCS Digital / Infosys SP / Cognizant GenC Pro as safety nets).
  - **60 min:** Deep mock interviews & verbal walkthroughs of **Verifiable Document Vault** (architecture, IAM, Docker, SQL schema, hashing, smart contract security, failure handling).
  - **60 min:** Timed OA practice — Aptitude + Medium DSA + core CS/SQL rapid fire.
- **Target by end of Apr:** **150+ focused DSA problems**, **1 flagship Cloud+Blockchain deployed project**, **1 honest ATS resume**, and an active interview pipeline.

---

## Months 5–12 (May – Dec 2027): Master On the Job
Once you land your role, keep leveling up 1 hour/day:
- **May–Jun:** Terraform (IaC) + AWS **Solutions Architect Associate (SAA-C03)**.
- **Jul–Aug:** **Kubernetes** basics + Redis caching + observability (Prometheus/Grafana/CloudWatch).
- **Sep–Oct:** System Design depth + Smart contract auditing/security (or Hyperledger Fabric if targeting enterprise blockchain).
- **Nov–Dec:** Open-source contributions + aim for higher-comp role jump or internal growth.

---

## Daily 3-Hour Block (Mon–Sat)
| Block | Duration | Focus |
| :--- | :--- | :--- |
| **Block 1** | 90 min | Core learning for the current week |
| **Block 2** | 60 min | Hands-on coding / building / GitHub commits |
| **Block 3** | 30 min | DSA + Aptitude / CS Core (split by day) |
| **Sunday** | Rest | Optional 30-min weekly review |

---

## Target Companies (India)
- **GCCs:** Walmart Global Tech, Goldman Sachs, Target, Lowe's, Siemens, Barclays, JPMorgan, Cisco India, Palo Alto Networks India
- **Product & Fintech Startups:** Razorpay, Groww, Zepto, Meesho, Postman, Freshworks, BrowserStack
- **Safety-Net / Fast-Track Hiring:** TCS Digital/Prime, Infosys SP, Cognizant GenC Pro, Wipro Turbo
