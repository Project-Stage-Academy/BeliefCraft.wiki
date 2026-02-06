# BeliefCraft MVP

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         UI Layer                            │
│              (Query Interface + Visualization)              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Agent Service (ReAct)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐    │
│  │ Task         │  │ Reasoning    │  │ Recommendation  │    │
│  │ Formulation  │→ │ Engine       │→ │ Generator       │    │
│  └──────────────┘  └──────────────┘  └─────────────────┘    │
│         ↓                 ↕                    ↑            │
└─────────┼─────────────────┼────────────────────┼────────────┘
          │                 │                    │
          ▼                 ▼                    ▼
┌──────────────────┐ ┌──────────────────┐ ┌─────────────────┐
│   Environment    │ │   RAG Service    │ │   Monitoring    │
│   API Service    │ │  (GraphRAG)      │ │   Service       │
│                  │ │                  │ │  (Continuous)   │
│ ┌──────────────┐ │ │ ┌──────────────┐ │ │                 │
│ │ Observation  │ │ │ │ Semantic     │ │ │                 │
│ │ Queries      │ │ │ │ Search       │ │ │                 │
│ ├──────────────┤ │ │ ├──────────────┤ │ │                 │
│ │ Historical   │ │ │ │ Graph        │ │ │                 │
│ │ Analysis     │ │ │ │ Traversal    │ │ │                 │
│ ├──────────────┤ │ │ ├──────────────┤ │ │                 │
│ │ Risk         │ │ │ │ Entity       │ │ │                 │
│ │ Assessment   │ │ │ │ Retrieval    │ │ │                 │
│ └──────────────┘ │ │ └──────────────┘ │ │                 │
└────────┬─────────┘ └────────┬─────────┘ └─────────────────┘
         │                    │
         ▼                    ▼
┌──────────────────┐ ┌──────────────────┐
│   PostgreSQL     │ │   Qdrant         │
│   (Warehouse)    │ │   (Vectors)      │
│                  │ │                  │
│   +              │ │   +              │
│   Metadata Graph │ │   PostgreSQL     │
│                  │ │   (Metadata)     │
└──────────────────┘ └──────────────────┘
```

---

## 2. Component Breakdown

### **2.1 Environment Service (Warehouse Simulator)**

**Responsibilities:**
- Expose warehouse state via REST/GraphQL API
- Provide partial observations (POMDP layer)
- Historical event analysis endpoints
- Risk metrics calculation (lead time, stockout probability)

**Key Endpoints:**
```
GET  /api/v1/observations/current
GET  /api/v1/observations/{product_id}/{location_id}
GET  /api/v1/inventory/balances (ground truth - for evaluation only)
GET  /api/v1/orders/backlog
GET  /api/v1/shipments/in-transit
GET  /api/v1/analysis/lead-time-risk
GET  /api/v1/analysis/stockout-probability
POST /api/v1/analysis/trajectory (what-if scenarios)
```

**Tech Stack:**
- **Database:** PostgreSQL (15+)
- **API Framework:** FastAPI (Python) or NestJS (TypeScript)
- **ORM:** SQLAlchemy / Prisma
- **Data Generator:** Faker + custom business logic

**Database Schema:** (provided in Notion - 15 tables)

---

### **2.2 RAG Service (Knowledge Base)**

**Responsibilities:**
- Ingest and parse "Algorithms for Decision Making" book
- Semantic search over chunks
- Graph traversal for linked entities
- Direct entity retrieval by number

**Architecture:**

```
┌─────────────────────────────────────────────────────────────┐
│                    RAG Service Components                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────┐   │
│  │  Ingestion     │  │  Retrieval     │  │  Graph       │   │
│  │  Pipeline      │  │  Engine        │  │  Engine      │   │
│  └────────────────┘  └────────────────┘  └──────────────┘   │
│         │                    │                   │          │
│         ▼                    ▼                   ▼          │
│  ┌────────────────┐  ┌────────────────┐  ┌──────────────┐   │
│  │ PDF Parser     │  │ Semantic       │  │ Entity       │   │
│  │ (Layout Det.)  │  │ Search (k-NN)  │  │ Linker       │   │
│  ├────────────────┤  ├────────────────┤  ├──────────────┤   │
│  │ Chunker        │  │ Metadata       │  │ Reference    │   │
│  │                │  │ Filter         │  │ Resolver     │   │
│  ├────────────────┤  ├────────────────┤  └──────────────┘   │
│  │ Embedder       │  │ Re-ranker      │                     │
│  └────────────────┘  └────────────────┘                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
         │                      │                  │
         ▼                      ▼                  ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐
│  PostgreSQL      │  │  Qdrant          │  │  Blob        │
│  (Metadata +     │  │  (Vectors)       │  │  Storage     │
│   Graph)         │  │                  │  │  (Images)    │
└──────────────────┘  └─────────────-────┘  └──────────────┘
```

**Key Endpoints:**
```
POST /api/v1/search/semantic
POST /api/v1/search/expand-graph
GET  /api/v1/entity/{type}/{number}
POST /api/v1/ingest/pdf (admin only)
GET  /api/v1/health/index-stats
```

#### During RAG Ingestion:
- **Detect** code blocks in Julia syntax (marked as `julia` or within algorithm pseudocode)
- **Translate** Julia code to idiomatic Python equivalents
- **Store both versions**:
  - Original Julia code (for reference/validation)
  - Translated Python code (for agent responses)
- **Preserve**:
  - Algorithm logic and structure
  - Variable names (adapt to Python naming conventions: snake_case)
  - Comments and documentation
  - Mathematical operations semantics

**Common Translation Patterns:**

| Julia | Python Equivalent |
|-------|------------------|
| `function name(x)` | `def name(x):` |
| `end` | (indentation) |
| `1:n` (range) | `range(1, n+1)` |
| `push!(array, x)` | `array.append(x)` |
| `rand()` | `random.random()` |
| `@assert condition` | `assert condition` |
| `broadcast(f, A)` | `np.vectorize(f)(A)` |
| `A .* B` | `A * B` (NumPy element-wise) |

**Metadata Extension:**
Add to chunk metadata:
```json
{
  "code_language_original": "julia",
  "code_language_translated": "python",
  "translation_method": "llm" | "manual" | "hybrid",
  "translation_validated": true | false
}
```

**Tech Stack:**
- **Vector DB:** Qdrant
- **Metadata DB:** PostgreSQL
- **PDF Parsing:** 
  - **Option A:** LlamaParse (Perplexity recommendation)
  - **Option B:** PyMuPDF + layout detection (Detectron2/LayoutLM)
  - **Option C:** Docling (IBM open-source)
- **Embeddings:** 
  - **Recommended:** `text-embedding-3-large` (OpenAI) - 3072 dim
  - **Open-source alternative:** `gte-large-en-v1.5` (Alibaba) - 1024 dim
- **Framework:** LangChain / LlamaIndex
- **API:** FastAPI

**Chunking Strategy:** (provided in Notion)

**Metadata Schema:** (provided in Notion)

---

### **2.3 Agent Service (ReAct Advisor)**

**Responsibilities:**
- Formulate decision problems from warehouse state
- Execute ReAct reasoning loop
- Query RAG for relevant algorithms
- Query Environment for state/risk data
- Generate actionable recommendations with code snippets

**ReAct Loop Architecture:**

```
┌─────────────────────────────────────────────────────────────┐
│                      Agent ReAct Loop                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │  Task            │
                    │  Formulation     │
                    └────────┬─────────┘
                             │
                ┌────────────┼────────────┐
                │            │            │
                ▼            ▼            ▼
       ┌─────────────┐ ┌─────────┐ ┌─────────────┐
       │ Observation │ │ Thought │ │   Action    │
       │  (from Env) │ │ (LLM)   │ │ (Tool Call) │
       └─────────────┘ └─────────┘ └──────┬──────┘
                             ▲            │
                             │            ▼
                             │      ┌──────────┐
                             └──────┤ Tool     │
                                    │ Response │
                                    └──────────┘
                                         │
                                         ▼
                              ┌──────────────────┐
                              │  Recommendation  │
                              │  Generator       │
                              └──────────────────┘
```

**Tools Available to Agent:**

```python
tools = [
    # RAG Tools
    "search_knowledge_base",
    "expand_graph_by_ids",
    "get_entity_by_number",
    
    # Environment Tools
    "get_current_observations",
    "get_inventory_history",
    "get_order_backlog",
    "get_shipments_in_transit",
    "calculate_lead_time_risk",
    "calculate_stockout_probability",
    "simulate_trajectory",
    
    # Planning Tools
    "formulate_mdp",
    "formulate_pomdp",
    "estimate_belief_state",
]
```

**Example Task Scenarios:**

1. **Inventory Replenishment:**
   - Input: High stockout probability for Product X
   - Agent Action: Search for inventory control algorithms (s,S) policy
   - Output: Recommended reorder point + code snippet

2. **Risk Assessment:**
   - Input: Shipment delayed, order deadline approaching
   - Agent Action: Query lead time distributions, search risk-aware planning
   - Output: Probability of SLA violation + mitigation strategy

3. **State Estimation:**
   - Input: Conflicting observations from different sensors
   - Agent Action: Search POMDP belief state algorithms
   - Output: Bayesian update formula + estimated true state

**Tech Stack:**
- **LLM:** GPT-4 Turbo / Claude 3.5 Sonnet
- **Framework:** LangGraph (for ReAct loop with state management)
- **API:** FastAPI
- **Caching:** Redis (for repeated queries)

**Key Endpoints:**
```
POST /api/v1/agent/analyze (single query)
POST /api/v1/agent/batch-analyze (batch mode)
GET  /api/v1/agent/monitoring/alerts (continuous monitoring)
POST /api/v1/agent/evaluate (ground truth comparison)
```

---

### **2.4 Monitoring Service (Continuous Mode)**

**Responsibilities:**
- Poll Environment API for anomalies
- Detect high-risk situations
- Trigger agent analysis automatically
- Alert dashboard

**Trigger Conditions:**
```python
triggers = [
    "stockout_probability > 0.8",
    "lead_time > p95_threshold",
    "observation_mismatch > tolerance",
    "order_backlog_growth_rate > threshold",
    "sensor_missing_rate > 0.3",
]
```

**Tech Stack:**
- **Scheduler:** Celery + Redis
- **Alerting:** WebSocket / Server-Sent Events (SSE)

---

### **2.5 UI Layer**

**Features:**
- Query interface (natural language input)
- Warehouse state visualization (heatmaps, graphs)
- Recommendation display (formatted with code blocks)
- Monitoring dashboard (alerts, metrics)

**Tech Stack:**
- **Framework:** React + TypeScript / Next.js
- **Charts:** Plotly / Recharts
- **Real-time:** WebSocket / SSE

---

## 3. Data Flow Examples

### **Example 1: Batch Analysis - "What products need reordering?"**

```
1. User → UI: "Analyze inventory and recommend reorders"
2. UI → Agent: POST /api/v1/agent/batch-analyze
3. Agent → Environment: GET /api/v1/observations/current
4. Agent (Thought): "Need to check stockout probabilities"
5. Agent → Environment: GET /api/v1/analysis/stockout-probability
6. Agent (Thought): "High risk for Products [X, Y, Z]. Need reorder policy."
7. Agent → RAG: search_knowledge_base(query="inventory control (s,S) policy", k=5)
8. RAG → Agent: Returns chunks + Algorithm 3.2 + Formula (s,S)
9. Agent → RAG: get_entity_by_number(type="algorithm", number="3.2")
10. RAG → Agent: Full algorithm code
11. Agent (Thought): "Apply (s,S) policy to each product"
12. Agent → Environment: GET /api/v1/analysis/lead-time-risk (for each product)
13. Agent: Generates recommendations with formulas + code
14. Agent → UI: JSON response with recommendations
15. UI: Renders formatted output
```

### **Example 2: Continuous Monitoring - Delayed Shipment Alert**

```
1. Monitoring Service → Environment: Periodic poll for delayed shipments
2. Environment → Monitoring: Shipment #12345 is 2 days late
3. Monitoring → Agent: POST /api/v1/agent/analyze (automatic trigger)
4. Agent → Environment: GET /api/v1/shipments/12345/details
5. Agent → Environment: GET /api/v1/orders/affected-by-shipment/12345
6. Agent (Thought): "Order #999 at risk. Need risk assessment."
7. Agent → RAG: search_knowledge_base(query="risk-aware decision making under uncertainty")
8. RAG → Agent: CVaR, robust MDP sections
9. Agent: Calculates P(SLA violation) using lead time distributions
10. Agent → UI: Alert with mitigation recommendations
11. UI → User: Push notification + dashboard update
```

---

## 4. Technology Stack Summary

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| **Environment DB** | PostgreSQL 15+ | Mature, excellent JSON support, window functions for time-series |
| **Vector DB** | Qdrant | Fast, open-source, good filtering capabilities |
| **Metadata DB** | PostgreSQL | Co-locate with vector metadata, simplify deployment |
| **Agent Framework** | LangGraph | State management, debugging tools, built for ReAct |
| **LLM** | GPT-4 Turbo | Best reasoning for complex algorithms |
| **Embeddings** | text-embedding-3-large | SOTA performance, 3072 dimensions |
| **PDF Parsing** | Docling or LlamaParse | Layout detection + formula extraction |
| **API Framework** | FastAPI | Async, auto-docs, Python ecosystem |
| **Task Queue** | Celery + Redis | Proven, scalable background jobs |
| **Frontend** | Next.js + TypeScript | SSR, API routes, type safety |
| **Monitoring** | Prometheus + Grafana | Standard observability stack |

---

## 5. System Properties

| Property | Implementation |
|----------|---------------|
| **Scalability** | Horizontal scaling of API services (Docker + K8s) |
| **Observability** | Structured logging (JSON), tracing (OpenTelemetry) |
| **Testing** | Unit (pytest), Integration (Testcontainers), E2E (Playwright) |
| **Evaluation** | Ground truth comparison (`INVENTORY_BALANCES` vs agent decisions) |
| **Latency Target** | < 10s for single query, < 5min for batch |
| **Accuracy Target** | > 80% retrieval precision@5, > 70% recommendation acceptance rate |

---

## 6. Critical Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| **PDF parsing quality** | Test 3 parsers on sample chapters, benchmark accuracy |
| **Context window overflow** | Implement hierarchical summarization for large appendices |
| **LLM hallucination** | Force citations (include chunk IDs in prompts), validation layer |
| **Graph traversal explosion** | Limit max depth=2, max entities=20 per expansion |
| **Data generator realism** | Validate distributions against real warehouse KPIs |
| **Integration complexity** | API contract testing, schema validation (Pydantic) |

---

## 7. Development Phases (1 Month)

### **Foundation**
- PostgreSQL schema setup + migrations
- Qdrant deployment
- Basic FastAPI services scaffolding
- Data generator prototype

### **RAG Pipeline**
- PDF parsing + chunking
- Embedding generation + indexing
- GraphRAG implementation
- RAG API endpoints

### **Agent + Environment**
- Environment API implementation
- ReAct agent loop
- Tool integration
- Basic recommendations

### **Integration + UI**
- End-to-end testing
- Monitoring service
- UI development
- Documentation + deployment

---

## 8. Success Metrics

### **Technical Metrics:**
- RAG retrieval precision@5 > 0.8
- Agent response time < 10s (p95)
- API uptime > 99%

### **Business Metrics:**
- Recommendation acceptance rate > 70%
- False positive alert rate < 10%
- Coverage of decision scenarios > 90%

---

## 9. Team Structure (10 people)

### **Subteam 1: Environment (3 people)**
- Database schema + migrations
- Data generator
- Environment API
- Risk calculation endpoints

### **Subteam 2: RAG (3 people)**
- PDF parsing + chunking
- Embedding pipeline
- Qdrant + PostgreSQL setup
- GraphRAG implementation
- RAG API

### **Subteam 3: Agent (4 people)**
- ReAct loop implementation
- Tool integration
- Prompt engineering
- Recommendation generator
- Evaluation framework

### **Team: Integration + UI (10 people)**
- API gateway / orchestration
- Monitoring service
- Frontend UI
- E2E testing
- DevOps / deployment