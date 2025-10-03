# GPT-RAG Solution - Complete Architecture Diagram

## 🏗️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              GPT-RAG Solution Architecture                           │
│                           Resource Group: rg-agl (Australia East)                    │
└─────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────────────┐
│                                   USER ACCESS LAYER                                   │
└──────────────────────────────────────────────────────────────────────────────────────┘

                                    ┌──────────────┐
                                    │   End User   │
                                    │  (Browser)   │
                                    └──────┬───────┘
                                           │ HTTPS
                                           ▼
                        ┌──────────────────────────────────────┐
                        │     Frontend Container App           │
                        │  ca-7orya6fey6hzq-frontend          │
                        │                                      │
                        │  • Chainlit UI (Python)              │
                        │  • Port: 80                          │
                        │  • External Ingress: ✅              │
                        │  • Dapr-enabled                      │
                        │  • OAuth Integration (auth.py)       │
                        │                                      │
                        │  Components:                         │
                        │  - app.py (Chainlit app)            │
                        │  - auth.py (OAuth callback)         │
                        │  - orchestrator_client.py           │
                        │  - feedback.py (ratings)            │
                        └──────────┬───────────────────────────┘
                                   │ Dapr Invocation
                                   │ HTTP/gRPC
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                              ORCHESTRATION LAYER                                      │
└──────────────────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
                        ┌──────────────────────────────────────┐
                        │   Orchestrator Container App         │
                        │  ca-7orya6fey6hzq-orchestrator      │
                        │                                      │
                        │  • FastAPI (Python)                  │
                        │  • Port: 80                          │
                        │  • Internal Service                  │
                        │  • Dapr-enabled                      │
                        │                                      │
                        │  Strategy Pattern:                   │
                        │  ┌────────────────────────────────┐ │
                        │  │ Agent Strategy Factory         │ │
                        │  │                                │ │
                        │  │ 1. SINGLE_AGENT_RAG ⭐        │ │
                        │  │ 2. MULTIAGENT                  │ │
                        │  │ 3. MCP (Model Context Protocol)│ │
                        │  │ 4. MULTIMODAL                  │ │
                        │  │ 5. NL2SQL                      │ │
                        │  └────────────────────────────────┘ │
                        │                                      │
                        │  Core Components:                    │
                        │  - orchestrator.py                  │
                        │  - agent_strategies.py              │
                        │  - single_agent_rag_strategy.py     │
                        │  - nl2sql_strategy.py               │
                        │  - mcp_strategy.py                  │
                        └──────┬───────────────────┬───────────┘
                               │                   │
                ┌──────────────┴────────┐         │
                │                       │         │
                ▼                       ▼         ▼
        ┌───────────────┐      ┌────────────┐  ┌──────────────┐
        │  Azure AI     │      │   Azure    │  │  Cosmos DB   │
        │  Foundry      │      │   Search   │  │  (Cosmos)    │
        │               │      │            │  │              │
        │  GPT-4o       │      │  Index:    │  │  Database:   │
        │  Embeddings   │      │  gpt-rag-  │  │  Convs       │
        │  RAG Agents   │      │  index     │  │              │
        └───────────────┘      └────────────┘  └──────────────┘

┌──────────────────────────────────────────────────────────────────────────────────────┐
│                            DATA INGESTION LAYER                                       │
└──────────────────────────────────────────────────────────────────────────────────────┘

                        ┌──────────────────────────────────────┐
                        │   Ingestion Container App            │
                        │  ca-7orya6fey6hzq-dataingest        │
                        │                                      │
                        │  • FastAPI + APScheduler (Python)    │
                        │  • Port: 80                          │
                        │  • Background Jobs                   │
                        │  • CRON Scheduler                    │
                        │                                      │
                        │  Scheduled Jobs:                     │
                        │  ┌────────────────────────────────┐ │
                        │  │ 1. Blob Indexer                │ │
                        │  │    CRON: */10 * * * *          │ │
                        │  │    (Every hour at :10)         │ │
                        │  │                                │ │
                        │  │ 2. Blob Purger                 │ │
                        │  │    CRON: 0 * * * *             │ │
                        │  │    (Every hour at :00)         │ │
                        │  │                                │ │
                        │  │ 3. NL2SQL Indexer              │ │
                        │  │ 4. Multimodal Images Purger    │ │
                        │  │ 5. SharePoint Indexer          │ │
                        │  └────────────────────────────────┘ │
                        │                                      │
                        │  Document Processing:                │
                        │  - Chunking (6 strategies)          │
                        │  - Embedding generation             │
                        │  - Vector indexing                  │
                        │  - Metadata extraction              │
                        └──────┬───────────────────────────────┘
                               │
                ┌──────────────┴─────────────────┐
                │                                │
                ▼                                ▼
        ┌───────────────┐              ┌──────────────────┐
        │  Storage      │              │  Azure AI        │
        │  Account      │              │  Search          │
        │  st7orya...   │              │  search-7orya... │
        │               │              │                  │
        │  Containers:  │              │  • Vector Store  │
        │  • documents  │──────────────▶  • Full-text    │
        │  • images     │   Indexing   │  • Hybrid       │
        │  • nl2sql     │              │  • Semantic     │
        │  • jobs       │              │                  │
        └───────────────┘              └──────────────────┘

┌──────────────────────────────────────────────────────────────────────────────────────┐
│                         SUPPORTING SERVICES LAYER                                     │
└──────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────┐  ┌──────────────────┐  ┌─────────────────┐  ┌──────────────────┐
│  App Config     │  │  Key Vault       │  │  Container      │  │  App Insights    │
│  appcs-7orya... │  │  kv-7orya...     │  │  Registry       │  │  appi-7orya...   │
│                 │  │                  │  │  cr7orya...     │  │                  │
│  • Centralized  │  │  • Secrets       │  │                 │  │  • Telemetry     │
│    Config       │  │  • API Keys      │  │  • Docker       │  │  • Logging       │
│  • Feature      │  │  • Connection    │  │    Images       │  │  • Monitoring    │
│    Flags        │  │    Strings       │  │  • AcrPull      │  │  • Tracing       │
│  • Label:       │  │  • Certificates  │  │    RBAC         │  │                  │
│    gpt-rag      │  │                  │  │                 │  │                  │
└─────────────────┘  └──────────────────┘  └─────────────────┘  └──────────────────┘

┌──────────────────────────────────────────────────────────────────────────────────────┐
│                           CONTAINER APPS ENVIRONMENT                                  │
│                              cae-7orya6fey6hzq                                        │
│                                                                                       │
│  • Log Analytics Integration                                                          │
│  • Dapr Service Discovery                                                             │
│  • Network Isolation (Optional)                                                       │
│  • Workload Profiles                                                                  │
│  • Managed Identity (System-assigned)                                                 │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 📊 Detailed Component Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                           DOCUMENT PROCESSING PIPELINE                                │
└──────────────────────────────────────────────────────────────────────────────────────┘

1. Upload Document
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Storage Container: documents                            │
│                                                          │
│ Supported Formats:                                       │
│ • PDF (.pdf)                                             │
│ • Word (.docx)                                           │
│ • Excel (.xlsx)                                          │
│ • Markdown (.md)                                         │
│ • Text (.txt)                                            │
│ • Transcripts (.vtt, .srt)                               │
│ • Images (.jpg, .png) → documents-images                 │
└─────────────────────────────────────────────────────────┘
   │
   │ Scan every hour at :10
   ▼
┌─────────────────────────────────────────────────────────┐
│ Blob Storage Indexer Job                                │
│                                                          │
│ 1. List new/modified blobs                              │
│ 2. Determine file type                                  │
│ 3. Select chunking strategy                             │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Chunking Strategy Selection                             │
│                                                          │
│ • DocAnalysisChunker (PDF, Word, Images)                │
│ • SpreadsheetChunker (Excel)                            │
│ • TranscriptionChunker (VTT, SRT)                       │
│ • JsonChunker (JSON)                                    │
│ • LangChainChunker (Text, Markdown)                     │
│ • MultimodalChunker (Images with Vision)                │
│ • NL2SQLChunker (SQL schemas)                           │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Document Chunking                                       │
│                                                          │
│ • Split into semantic chunks                            │
│ • Extract metadata                                      │
│ • Preserve context                                      │
│ • Generate summaries                                    │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Embedding Generation                                    │
│                                                          │
│ Model: text-embedding-3-large                           │
│ • Vector dimensions: 3072                               │
│ • Batch processing                                      │
│ • Rate limiting                                         │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Azure AI Search Indexing                                │
│                                                          │
│ Index: gpt-rag-index                                    │
│ • Vector fields                                         │
│ • Full-text fields                                      │
│ • Metadata fields                                       │
│ • Hybrid search enabled                                 │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Job Summary Stored                                      │
│                                                          │
│ Container: jobs/blob-storage-indexer/runs/              │
│ • Files processed                                       │
│ • Chunks created                                        │
│ • Duration                                              │
│ • Errors (if any)                                       │
└─────────────────────────────────────────────────────────┘
```

---

## 🔄 Query Flow Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                              USER QUERY FLOW                                          │
└──────────────────────────────────────────────────────────────────────────────────────┘

User types question in Chainlit UI
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Frontend (ca-7orya6fey6hzq-frontend)                    │
│                                                          │
│ 1. Authenticate user (OAuth - auth.py)                  │
│ 2. Check authorization (allowed users/groups)           │
│ 3. Create conversation context                          │
│ 4. Send to orchestrator via Dapr                        │
└─────────────────────────────────────────────────────────┘
   │
   │ Dapr service invocation
   │ Target: orchestrator
   ▼
┌─────────────────────────────────────────────────────────┐
│ Orchestrator (ca-7orya6fey6hzq-orchestrator)           │
│                                                          │
│ orchestrator.py:                                         │
│ 1. Receive request                                      │
│ 2. Load conversation history from Cosmos DB            │
│ 3. Select strategy from config                         │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Agent Strategy Factory                                  │
│                                                          │
│ agent_strategy_factory.py:                              │
│ Based on APP_CONFIG_STRATEGY setting:                   │
│                                                          │
│ ┌─────────────────────────────────────────────┐        │
│ │ STRATEGY OPTIONS:                           │        │
│ │                                             │        │
│ │ 1. single_agent_rag (Default) ⭐           │        │
│ │    → Single agent with RAG                 │        │
│ │    → Azure AI Search retrieval             │        │
│ │    → GPT-4o generation                     │        │
│ │                                             │        │
│ │ 2. multiagent                               │        │
│ │    → Multiple specialized agents           │        │
│ │    → Coordinator pattern                   │        │
│ │                                             │        │
│ │ 3. mcp (Model Context Protocol)             │        │
│ │    → MCP server integration                │        │
│ │    → Extended capabilities                 │        │
│ │                                             │        │
│ │ 4. multimodal                               │        │
│ │    → Vision + text processing              │        │
│ │    → Image understanding                   │        │
│ │                                             │        │
│ │ 5. nl2sql                                   │        │
│ │    → Natural language to SQL               │        │
│ │    → Database queries                      │        │
│ │    → Schema understanding                  │        │
│ └─────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────┘
   │
   │ Default: single_agent_rag
   ▼
┌─────────────────────────────────────────────────────────┐
│ Single Agent RAG Strategy                               │
│                                                          │
│ single_agent_rag_strategy.py:                           │
│                                                          │
│ STEP 1: Retrieval                                       │
│ ┌─────────────────────────────────────────┐            │
│ │ Azure AI Search Query                   │            │
│ │ • Hybrid search (vector + keyword)      │            │
│ │ • Top-K results (configurable)          │            │
│ │ • Semantic ranking                      │            │
│ │ • Metadata filtering                    │            │
│ └─────────────────────────────────────────┘            │
│         │                                               │
│         ▼                                               │
│ ┌─────────────────────────────────────────┐            │
│ │ Retrieved Documents                     │            │
│ │ • Chunk content                         │            │
│ │ • Relevance scores                      │            │
│ │ • Source metadata                       │            │
│ └─────────────────────────────────────────┘            │
│                                                          │
│ STEP 2: Augmentation                                    │
│ ┌─────────────────────────────────────────┐            │
│ │ Context Assembly                        │            │
│ │ • Combine retrieved chunks              │            │
│ │ • Add conversation history              │            │
│ │ • Apply prompt template                 │            │
│ └─────────────────────────────────────────┘            │
│                                                          │
│ STEP 3: Generation                                      │
│ ┌─────────────────────────────────────────┐            │
│ │ Azure AI Foundry / GPT-4o               │            │
│ │ • Generate response                     │            │
│ │ • Stream tokens                         │            │
│ │ • Include citations                     │            │
│ └─────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Response Streaming                                      │
│                                                          │
│ orchestrator.py:                                         │
│ 1. Stream tokens back to frontend                       │
│ 2. Save conversation to Cosmos DB                       │
│ 3. Log telemetry to App Insights                        │
└─────────────────────────────────────────────────────────┘
   │
   │ Dapr response
   ▼
┌─────────────────────────────────────────────────────────┐
│ Frontend Display                                        │
│                                                          │
│ app.py:                                                  │
│ 1. Render streamed response                             │
│ 2. Show citations/sources                               │
│ 3. Enable feedback collection                           │
│ 4. Allow rating (👍 👎)                                 │
└─────────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Feedback Storage                                        │
│                                                          │
│ feedback.py → Cosmos DB:                                │
│ • User rating                                           │
│ • Comments                                              │
│ • Conversation ID                                       │
│ • Timestamp                                             │
└─────────────────────────────────────────────────────────┘
```

---

## 🔐 Security & Identity Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                         SECURITY & IDENTITY ARCHITECTURE                              │
└──────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ Managed Identities (System-assigned)                    │
│                                                          │
│ Each Container App has its own identity:                │
│                                                          │
│ • Frontend: 2820a329-554b-429a-856a-28caa30adf69       │
│   └─ Roles: AcrPull                                     │
│                                                          │
│ • Orchestrator: 8fb2925c-4fc0-4580-bb4e-387467f8f648   │
│   └─ Roles: AcrPull, Cosmos DB Data Contributor        │
│             AI Services User                            │
│                                                          │
│ • Ingestion: 44472406-966e-4d93-b0e4-6c539f0b1216      │
│   └─ Roles: AcrPull, Storage Blob Data Contributor     │
│             Search Index Data Contributor               │
│             AI Services User (embeddings)               │
└─────────────────────────────────────────────────────────┘
   │
   │ No keys or secrets needed!
   │ Authentication via Azure AD tokens
   ▼
┌─────────────────────────────────────────────────────────┐
│ RBAC Assignments                                        │
│                                                          │
│ Resource → Role → Principal                             │
│                                                          │
│ • Container Registry (cr7orya6fey6hzq)                 │
│   └─ AcrPull → All Container Apps                      │
│                                                          │
│ • Storage Account (st7orya6fey6hzq)                    │
│   └─ Storage Blob Data Contributor → Ingestion        │
│                                                          │
│ • Azure AI Search (search-7orya6fey6hzq)               │
│   └─ Search Index Data Contributor → Ingestion        │
│   └─ Search Index Data Reader → Orchestrator          │
│                                                          │
│ • Cosmos DB (cosmos-7orya6fey6hzq)                     │
│   └─ Cosmos DB Data Contributor → Orchestrator        │
│   └─ Cosmos DB Data Contributor → Frontend            │
│                                                          │
│ • App Configuration (appcs-7orya6fey6hzq)              │
│   └─ App Configuration Data Reader → All Apps         │
│                                                          │
│ • Azure OpenAI / AI Foundry                            │
│   └─ Cognitive Services User → Orchestrator           │
│   └─ Cognitive Services User → Ingestion              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ Network Security (Optional - Zero Trust)                │
│                                                          │
│ When networkIsolation=true:                             │
│                                                          │
│ • Virtual Network (192.168.0.0/16)                     │
│   ├─ agent-subnet (AI Foundry agents)                  │
│   ├─ pe-subnet (Private endpoints)                     │
│   ├─ aca-environment-subnet (Container Apps)           │
│   ├─ jumpbox-subnet (VM access)                        │
│   └─ gateway-subnet, bastion, firewall                 │
│                                                          │
│ • Private Endpoints for all services:                  │
│   ├─ Storage Account                                   │
│   ├─ Cosmos DB                                         │
│   ├─ Azure AI Search                                   │
│   ├─ Key Vault                                         │
│   ├─ Container Registry                                │
│   ├─ App Configuration                                 │
│   └─ AI Foundry Account                                │
│                                                          │
│ • Private DNS Zones for resolution                     │
│ • Azure Bastion for VM access                          │
│ • NAT Gateway for outbound                             │
└─────────────────────────────────────────────────────────┘
```

---

## 📦 Repository Structure Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                              REPOSITORY ORGANIZATION                                  │
└──────────────────────────────────────────────────────────────────────────────────────┘

/Users/segraef/Git/GitHub/Azure/
│
├── GPT-RAG/                                    ← Main Infrastructure Repo
│   ├── infra/
│   │   ├── main.bicep                          ← Complete infrastructure
│   │   ├── main.parameters.json                ← Parameters (container apps list)
│   │   ├── modules/                            ← Reusable Bicep modules
│   │   └── constants/                          ← Abbreviations, roles
│   ├── config/                                 ← Setup scripts
│   │   ├── aifoundry/                         ← AI Foundry configuration
│   │   ├── containerapps/                     ← Container Apps setup
│   │   └── search/                            ← Search index templates
│   ├── scripts/                               ← Deployment hooks
│   │   ├── preProvision.sh                    ← Pre-deployment
│   │   └── postProvision.sh                   ← Post-deployment
│   ├── docs/                                  ← Documentation
│   ├── azure.yaml                             ← azd configuration
│   └── README.md
│
├── gpt-rag-ui/                                ← Frontend Application
│   ├── app.py                                 ← Main Chainlit app
│   ├── auth.py                                ← OAuth authentication
│   ├── orchestrator_client.py                 ← Dapr client
│   ├── feedback.py                            ← User feedback
│   ├── Dockerfile                             ← Container image
│   ├── requirements.txt                       ← Python dependencies
│   ├── infra/
│   │   └── main.bicep                         ← Frontend-specific infra
│   ├── scripts/
│   │   └── deploy.sh                          ← Build & deploy script
│   ├── public/                                ← Static assets
│   │   ├── logo_dark.png
│   │   ├── logo_light.png
│   │   └── custom.css
│   ├── .chainlit/                             ← Chainlit config
│   └── azure.yaml                             ← azd service config
│
├── gpt-rag-orchestrator/                      ← Orchestration Service
│   ├── src/
│   │   ├── main.py                            ← FastAPI app
│   │   ├── orchestration/
│   │   │   └── orchestrator.py                ← Main orchestrator
│   │   ├── strategies/
│   │   │   ├── agent_strategies.py            ← Strategy enum
│   │   │   ├── agent_strategy_factory.py      ← Strategy selector
│   │   │   ├── base_agent_strategy.py         ← Base class
│   │   │   ├── single_agent_rag_strategy.py   ← RAG implementation ⭐
│   │   │   ├── nl2sql_strategy.py             ← SQL strategy
│   │   │   └── mcp_strategy.py                ← MCP strategy
│   │   ├── connectors/
│   │   │   ├── aifoundry.py                   ← AI Foundry client
│   │   │   ├── cosmosdb.py                    ← Cosmos DB client
│   │   │   ├── search.py                      ← AI Search client
│   │   │   └── sqldbs.py                      ← SQL Database client
│   │   ├── prompts/                           ← Prompt templates
│   │   │   ├── single_agent_rag/
│   │   │   ├── nl2sql/
│   │   │   └── mcp/
│   │   └── plugins/                           ← Custom plugins
│   ├── evaluations/                           ← Model evaluation
│   │   ├── evaluate.py
│   │   └── golden-dataset.jsonl
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── infra/
│   │   └── main.bicep
│   ├── scripts/
│   │   └── deploy.sh
│   └── azure.yaml
│
└── gpt-rag-ingestion/                         ← Data Ingestion Service
    ├── main.py                                ← FastAPI + APScheduler
    ├── jobs/
    │   ├── blob_storage_indexer.py            ← Main indexing job
    │   ├── multimodal_images_purger.py        ← Image cleanup
    │   ├── nl2sql_indexer.py                  ← SQL schema indexing
    │   └── sharepoint_files_indexer.py        ← SharePoint connector
    ├── chunking/
    │   ├── document_chunking.py               ← Main chunker
    │   ├── chunker_factory.py                 ← Chunker selector
    │   └── chunkers/
    │       ├── base_chunker.py                ← Base class
    │       ├── doc_analysis_chunker.py        ← PDF/Word (Doc Intel)
    │       ├── spreadsheet_chunker.py         ← Excel files
    │       ├── transcription_chunker.py       ← VTT/SRT files
    │       ├── json_chunker.py                ← JSON files
    │       ├── langchain_chunker.py           ← Text/Markdown
    │       ├── multimodal_chunker.py          ← Images
    │       └── nl2sql_chunker.py              ← SQL schemas
    ├── tools/
    │   ├── aisearch.py                        ← Search client
    │   ├── aoai.py                            ← OpenAI client
    │   ├── blob.py                            ← Storage client
    │   └── doc_intelligence.py                ← Document AI
    ├── samples/
    │   ├── documents/                         ← Sample documents
    │   └── fabric/                            ← Fabric datasources
    ├── Dockerfile
    ├── requirements.txt
    ├── infra/
    │   └── main.bicep
    ├── scripts/
    │   └── deploy.sh
    └── azure.yaml

┌─────────────────────────────────────────────────────────┐
│ Deployment Command:                                     │
│                                                          │
│ cd /Users/segraef/Git/GitHub/Azure/GPT-RAG             │
│ azd up                                                  │
│                                                          │
│ This deploys:                                           │
│ 1. Infrastructure (main.bicep)                          │
│ 2. Frontend (gpt-rag-ui)                               │
│ 3. Orchestrator (gpt-rag-orchestrator)                 │
│ 4. Ingestion (gpt-rag-ingestion)                       │
└─────────────────────────────────────────────────────────┘
```

---

## 🔄 Data Flow Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                            END-TO-END DATA FLOW                                       │
└──────────────────────────────────────────────────────────────────────────────────────┘

PHASE 1: DOCUMENT INGESTION
═══════════════════════════════════════════════════════════════════════════════════════

User uploads document.pdf to Azure Storage
   │
   ▼
[Storage: st7orya6fey6hzq/documents/document.pdf]
   │
   │ Wait for CRON schedule (every hour at :10)
   ▼
[Ingestion App: Blob Storage Indexer Job]
   │
   ├─► List blobs, find new/modified files
   │
   ├─► Download document.pdf
   │
   ├─► Determine file type: PDF
   │
   ├─► Select chunker: DocAnalysisChunker
   │
   ├─► Send to Azure Document Intelligence
   │   └─► Extract: text, tables, structure, layout
   │
   ├─► Break into semantic chunks (500 tokens each)
   │
   ├─► For each chunk:
   │   ├─► Generate embedding (text-embedding-3-large)
   │   ├─► Extract metadata (page, section, source)
   │   └─► Prepare for indexing
   │
   ├─► Batch upload to Azure AI Search (gpt-rag-index)
   │   ├─► Vector field: content_vector (3072 dimensions)
   │   ├─► Text fields: content, title, metadata
   │   └─► Enable hybrid search
   │
   └─► Save job summary to Storage (jobs/blob-storage-indexer/runs/)

[Azure AI Search: gpt-rag-index]
   │
   └─► Document indexed and ready for queries ✅


PHASE 2: USER QUERY
═══════════════════════════════════════════════════════════════════════════════════════

User asks: "What is in the document about X?"
   │
   ▼
[Frontend: Chainlit UI]
   │
   ├─► Authenticate user (OAuth)
   ├─► Check authorization (groups/users)
   └─► Send to orchestrator via Dapr
   │
   ▼
[Orchestrator: FastAPI Endpoint]
   │
   ├─► Load conversation history from Cosmos DB
   ├─► Select strategy: single_agent_rag
   └─► Execute strategy
   │
   ▼
[Single Agent RAG Strategy]
   │
   ├─► RETRIEVAL PHASE
   │   ├─► Generate query embedding (text-embedding-3-large)
   │   ├─► Execute hybrid search on Azure AI Search
   │   │   ├─► Vector similarity search
   │   │   ├─► Keyword search (BM25)
   │   │   └─► Semantic ranking
   │   └─► Get top-K relevant chunks (e.g., top 5)
   │
   ├─► AUGMENTATION PHASE
   │   ├─► Combine retrieved chunks
   │   ├─► Add conversation history
   │   ├─► Apply prompt template
   │   └─► Build context for LLM
   │
   └─► GENERATION PHASE
       ├─► Send to Azure OpenAI / AI Foundry (GPT-4o)
       ├─► Stream response tokens
       └─► Include citations from retrieved chunks
   │
   ▼
[Orchestrator: Response Handler]
   │
   ├─► Stream tokens back to frontend
   ├─► Save conversation to Cosmos DB
   │   ├─► User message
   │   ├─► Assistant message
   │   ├─► Metadata (tokens, latency, model)
   │   └─► Citations
   │
   └─► Log telemetry to App Insights
   │
   ▼
[Frontend: Display Response]
   │
   ├─► Render streaming response
   ├─► Show citations with sources
   ├─► Enable feedback buttons (👍 👎)
   └─► Allow follow-up questions
   │
   │ User provides feedback
   ▼
[Feedback Handler]
   │
   └─► Save to Cosmos DB:
       ├─► Rating (positive/negative)
       ├─► Comments
       ├─► Conversation ID
       └─► Timestamp


PHASE 3: CONTINUOUS MONITORING
═══════════════════════════════════════════════════════════════════════════════════════

[App Insights: appi-7orya6fey6hzq]
   │
   ├─► Collect telemetry from all apps
   │   ├─► Request traces
   │   ├─► Performance metrics
   │   ├─► Error logs
   │   └─► Custom events
   │
   ├─► Monitor:
   │   ├─► Query latency
   │   ├─► Indexing success rate
   │   ├─► Token usage
   │   ├─► User satisfaction (feedback)
   │   └─► System health
   │
   └─► Alerts & dashboards available in Azure Portal
```

---

## 🎨 Visual Summary

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                          GPT-RAG SOLUTION - QUICK OVERVIEW                            │
└──────────────────────────────────────────────────────────────────────────────────────┘

   👤 USER                    ☁️ AZURE CONTAINER APPS               🗄️ AZURE SERVICES
    │                              (Australia East)
    │
    │ Chat                    ┌─────────────────────┐
    ├────────────────────────▶│     FRONTEND        │
    │                         │   (Chainlit UI)     │
    │                         │   Port: 80          │
    │◀────────────────────────│   External: ✅      │
    │ Response                └──────────┬──────────┘
    │                                    │ Dapr
    │                                    │
    │                         ┌──────────▼──────────┐      ┌─────────────────┐
    │                         │   ORCHESTRATOR      │─────▶│  Azure OpenAI   │
    │                         │   (FastAPI)         │      │  GPT-4o         │
    │                         │   Strategies: 5     │◀─────│  Embeddings     │
    │                         └──────────┬──────────┘      └─────────────────┘
    │                                    │                           │
    │                                    │                           │
    │                         ┌──────────▼──────────┐      ┌────────▼─────────┐
    │                         │   INGESTION         │─────▶│  Azure Search    │
    │                         │   (APScheduler)     │      │  (Vector Store)  │
    │                         │   CRON: Hourly      │◀─────│  gpt-rag-index   │
    │                         └──────────┬──────────┘      └─────────────────┘
    │                                    │
    │                                    │
    📄 Upload Docs            ┌──────────▼──────────┐      ┌─────────────────┐
    ├───────────────────────▶│  Storage Account    │      │  Cosmos DB      │
    │                         │  • documents        │      │  • Conversations│
    │                         │  • images           │◀─────│  • Feedback     │
    │                         │  • jobs             │      └─────────────────┘
    │                         └─────────────────────┘
    │
    │                         ┌──────────────────────────────────┐
    │                         │    SUPPORTING SERVICES           │
    │                         │  • App Configuration             │
    │                         │  • Key Vault                     │
    │                         │  • Container Registry            │
    │                         │  • Application Insights          │
    │                         │  • Log Analytics                 │
    │                         └──────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│ KEY FEATURES:                                                                    │
│ ✅ Retrieval-Augmented Generation (RAG)                                         │
│ ✅ Multiple AI strategies (RAG, NL2SQL, Multimodal, MCP)                       │
│ ✅ Automatic document ingestion & chunking                                      │
│ ✅ Hybrid search (vector + keyword)                                             │
│ ✅ Conversation history & feedback                                              │
│ ✅ OAuth authentication & authorization                                         │
│ ✅ Managed identities (no secrets!)                                             │
│ ✅ Scalable microservices architecture                                          │
│ ✅ Full observability (App Insights)                                            │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│ YOUR DEPLOYMENT:                                                                 │
│ • Resource Group: rg-agl                                                         │
│ • Location: Australia East                                                       │
│ • Frontend: https://ca-7orya6fey6hzq-frontend.whiteflower-d9c16a88...          │
│ • Storage: st7orya6fey6hzq                                                      │
│ • Search: search-7orya6fey6hzq                                                  │
│ • Cosmos: cosmos-7orya6fey6hzq                                                  │
│ • App Config: appcs-7orya6fey6hzq                                               │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## 📝 Component Reference Table

| Component | Type | Name | Purpose | Repository |
|-----------|------|------|---------|------------|
| Frontend | Container App | ca-7orya6fey6hzq-frontend | Chainlit UI | gpt-rag-ui |
| Orchestrator | Container App | ca-7orya6fey6hzq-orchestrator | RAG orchestration | gpt-rag-orchestrator |
| Ingestion | Container App | ca-7orya6fey6hzq-dataingest | Document processing | gpt-rag-ingestion |
| Storage | Storage Account | st7orya6fey6hzq | Document storage | - |
| Search | AI Search | search-7orya6fey6hzq | Vector database | - |
| Database | Cosmos DB | cosmos-7orya6fey6hzq | Conversations | - |
| Config | App Config | appcs-7orya6fey6hzq | Centralized config | - |
| Registry | Container Registry | cr7orya6fey6hzq | Docker images | - |
| Monitoring | App Insights | appi-7orya6fey6hzq | Telemetry | - |
| AI | OpenAI/AI Foundry | - | GPT-4o, Embeddings | - |

---

## 🚀 Quick Navigation

- **Deploy**: `cd GPT-RAG && azd up`
- **Frontend URL**: https://ca-7orya6fey6hzq-frontend.whiteflower-d9c16a88.australiaeast.azurecontainerapps.io
- **Upload Documents**: Azure Portal → st7orya6fey6hzq → containers → documents
- **Monitor Jobs**: Azure Portal → ca-7orya6fey6hzq-dataingest → Logs
- **View Conversations**: Azure Portal → cosmos-7orya6fey6hzq → Data Explorer
- **Check Config**: Azure Portal → appcs-7orya6fey6hzq → Configuration explorer

---

**Generated**: October 3, 2025
**Solution**: GPT-RAG Enterprise RAG Platform
**Deployment**: rg-agl (Australia East)
