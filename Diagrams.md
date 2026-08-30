# Architecture Diagrams

Visual representations of RAGdoll's architecture, data flow, and component relationships. Diagrams are rendered as Mermaid code (compatible with GitHub, Confluence, and most wiki platforms).

---

## 1. System Architecture Diagram

Overview of all major components and their interactions.

```mermaid
graph TB
    subgraph Frontend["Frontend Layer"]
        UI1["RAGdollConfig<br/>(Admin UI - Next.js)"]
        UI2["RAGdollChat<br/>(User UI - Next.js)"]
    end
    
    subgraph Backend["Backend (FastAPI - Port 8000)"]
        API["API Routes<br/>(8 routers)"]
        Pipeline["Chat Pipeline<br/>(8 steps)"]
        Auth["Auth & JWT<br/>Access Control"]
    end
    
    subgraph Services["Core Services"]
        LLM["LLM Module<br/>(4 providers)"]
        Embedding["Embedding Module<br/>(OpenAI/Gemini)"]
        Transcribe["Transcription<br/>(Whisper)"]
        RAG["RAG Service<br/>(Hybrid Search)"]
    end
    
    subgraph Data["Data Layer (DAO Pattern)"]
        AgentDAO["Agent DAO"]
        DocumentDAO["Document DAO"]
        ContextDAO["Context DAO<br/>(Hybrid Search)"]
        UserDAO["User DAO"]
    end
    
    subgraph Storage["Data Storage"]
        MongoDB["MongoDB<br/>(Agents, Docs,<br/>Contexts, Users)"]
        FAISS["FAISS Indices<br/>(/data/faiss_indices/<br/>agent_*.index)"]
    end
    
    subgraph External["External APIs"]
        OpenAI["OpenAI<br/>(GPT-4o, Embeddings)"]
        Gemini["Google Gemini<br/>(LLM, Embeddings)"]
        Keycloak["Keycloak<br/>(SSO/OAuth)"]
    end
    
    UI1 -->|HTTP/JSON| API
    UI2 -->|HTTP/JSON| API
    API -->|Orchestrate| Pipeline
    Pipeline -->|Coordinate| LLM
    Pipeline -->|Embed Query| Embedding
    Pipeline -->|Transcribe| Transcribe
    Pipeline -->|Search| RAG
    LLM -->|Query| OpenAI
    LLM -->|Query| Gemini
    Embedding -->|API| OpenAI
    Embedding -->|API| Gemini
    RAG -->|Vector Search| FAISS
    RAG -->|DAO Layer| ContextDAO
    RAG -->|DAO Layer| AgentDAO
    ContextDAO -->|Query| MongoDB
    AgentDAO -->|Query| MongoDB
    DocumentDAO -->|Query| MongoDB
    UserDAO -->|Query| MongoDB
    Auth -->|OAuth| Keycloak
```

---

## 2. Chat Pipeline (8-Step Flow)

Detailed processing of a single chat request.

```mermaid
sequenceDiagram
    participant User as User/Frontend
    participant API as API Route
    participant Pipeline as Chat Pipeline
    participant Query as Query Gen
    participant Embed as Embedding
    participant RAG as Hybrid Search
    participant LLM as LLM Provider
    participant DB as MongoDB
    
    User->>API: POST /api/chat/ask
    activate API
    API->>Pipeline: assemble_prompt_with_agent()
    activate Pipeline
    
    Pipeline->>Query: generate_retrieval_query()
    activate Query
    Query->>LLM: Rewrite query for better retrieval
    LLM-->>Query: Optimized query
    deactivate Query
    
    Pipeline->>Embed: Create embedding from query
    activate Embed
    Embed->>LLM: Call embedding model
    LLM-->>Embed: Vector [dim=384 or 768]
    deactivate Embed
    
    Pipeline->>RAG: hybrid_search(agent_id, query_embedding, query_text, alpha=0.75)
    activate RAG
    RAG->>RAG: FAISS: semantic_score = vector_similarity()
    RAG->>DB: MongoDB: BM25(query_text)
    DB-->>RAG: keyword_score
    RAG->>RAG: combined_score = 0.75*sem + 0.25*kw
    RAG-->>RAG: Return top-5 contexts
    deactivate RAG
    
    Pipeline->>Pipeline: Assemble prompt:<br/>- History (100 msgs)<br/>- System + Agent + Role<br/>- Retrieved contexts<br/>- User message
    
    Pipeline->>LLM: generate(prompt, max_tokens=2000, temp=0.7)
    activate LLM
    LLM-->>LLM: Generate response + parse [FUNCTION]...[/FUNCTION]
    LLM-->>Pipeline: Response text + function_call
    deactivate LLM
    
    Pipeline-->>API: {response, contexts_used, function_call}
    deactivate Pipeline
    
    API-->>User: JSON response
    deactivate API
```

---

## 3. Agent & Role Access Control

Hierarchical access control model.

```mermaid
graph TD
    User["User (OAuth ID)"]
    
    User -->|Owns| Agent1["Agent: Technical Officer"]
    User -->|Owns| Agent2["Agent: Manager"]
    User -->|Collaborates| Agent3["Agent: Shared"]
    
    Agent1 -->|Defined by| Role1["Role: Engineer"]
    Agent1 -->|Defined by| Role2["Role: Manager"]
    Agent1 -->|Config| LLMConfig1["LLM: gpt-4o-mini<br/>Embed: gemini-004<br/>RAG alpha: 0.75"]
    
    Role1 -->|Accesses| Doc1["Doc: laser_manual.pdf"]
    Role1 -->|Accesses| Doc2["Doc: specs.xlsx"]
    
    Role2 -->|Accesses| Doc3["Doc: budget.xlsx"]
    Role2 -->|Accesses| Doc2["Doc: specs.xlsx"]
    
    Doc1 -->|Stored in| MongoDB1["MongoDB<br/>documents + contexts"]
    Doc1 -->|Indexed in| FAISS1["FAISS<br/>/data/faiss_indices/agent_{uuid}.index"]
    
    subgraph Access["Access Query"]
        direction LR
        Check1["User owns Agent?"]
        Check2["Agent has Role?"]
        Check3["Role accesses Doc?"]
        Check1 --> Check2 --> Check3
    end
```

---

## 4. Hybrid Search Algorithm

Vector + Keyword search blending.

```mermaid
graph TD
    Query["User Query:<br/>What is the laser weapon?"]
    
    Query -->|Embed| Embedding["OpenAI/Gemini<br/>Embedding Model"]
    Query -->|Text| BM25["BM25 Full-Text<br/>Search"]
    
    Embedding -->|Vector| FAISS["FAISS Index<br/>IndexFlatL2<br/>/data/faiss_indices/agent_{uuid}.index"]
    BM25 -->|Match| MongoDB["MongoDB<br/>Full-text index"]
    
    FAISS -->|Return| SemanticResults["Semantic Top-10<br/>- Synonyms<br/>- Concepts<br/>- L2 Distance"]
    MongoDB -->|Return| KeywordResults["Keyword Top-10<br/>- Exact matches<br/>- Proper nouns<br/>- BM25 Score"]
    
    SemanticResults -->|Score| Blend["Hybrid Blending<br/>alpha=0.75"]
    KeywordResults -->|Score| Blend
    
    Blend -->|Formula| Formula["score = 0.75 * sem +<br/>0.25 * keyword"]
    
    Formula -->|Filter| Filter["Apply Filters:<br/>- threshold >= 0.5<br/>- role-based access<br/>- agent_id"]
    
    Filter -->|Return| Final["Top-5 Contexts<br/>sent to LLM"]
```

---

## 5. Document Upload & Indexing

File → Chunks → Embeddings → Storage flow.

```mermaid
graph LR
    subgraph Input["Input"]
        File["PDF/DOCX/TXT<br/>max 50 MB"]
    end
    
    subgraph Parse["1. Parse"]
        Parse1["unstructured[all-docs]<br/>Extract raw text"]
    end
    
    subgraph Chunk["2. Chunk"]
        Chunk1["Split by 4000 chars<br/>Overlap 200 chars<br/>Generate chunk_index"]
    end
    
    subgraph Embed["3. Embed"]
        Embed1["For each chunk:<br/>OpenAI 384d or<br/>Gemini 768d"]
    end
    
    subgraph Store["4. Store"]
        Store1["MongoDB:<br/>Document record<br/>+ Context records"]
        Store2["FAISS:<br/>add_vector()<br/>persist to .index"]
    end
    
    subgraph Search["5. Retrieve"]
        Search1["Hybrid Search:<br/>semantic + keyword<br/>return top-5"]
    end
    
    File -->|Parse| Parse1
    Parse1 -->|Chunk| Chunk1
    Chunk1 -->|Embed| Embed1
    Embed1 -->|Store| Store1
    Store1 -->|Link| Store2
    Store2 -->|Query| Search1
    
    style File fill:#e1f5ff
    style Store1 fill:#fff3e0
    style Store2 fill:#f3e5f5
    style Search1 fill:#e8f5e9
```

---

## 6. LLM Provider Selection

Strategy pattern for swappable LLM backends.

```mermaid
graph TD
    Agent["Agent Config"]
    
    Agent -->|llm_provider: openai<br/>llm_model: gpt-4o-mini| OpenAI["OpenAI LLM"]
    Agent -->|llm_provider: gemini<br/>llm_model: gemini-2.0-flash| Gemini["Gemini LLM"]
    Agent -->|llm_provider: idun<br/>llm_model: custom| Idun["Idun LLM"]
    Agent -->|llm_provider: mock<br/>llm_model: mock| Mock["Mock LLM"]
    
    OpenAI -->|API| OpenAIEP["https://api.openai.com<br/>POST /chat/completions"]
    Gemini -->|API| GeminiEP["https://generativelanguage<br/>.googleapis.com<br/>POST /generateContent"]
    Idun -->|HTTP| IdunEP["Custom HTTP Endpoint<br/>(NTNU)"]
    Mock -->|Testing| MockEP["Return Predefined<br/>Response"]
    
    OpenAIEP -->|Return| OpenAIResp["gpt-4o-mini:<br/>$0.15/1M tokens<br/>128K context"]
    GeminiEP -->|Return| GeminiResp["gemini-2.0-flash:<br/>$0.075/1M tokens<br/>1M context"]
    IdunEP -->|Return| IdunResp["Custom Model:<br/>Custom pricing"]
    MockEP -->|Return| MockResp["Offline<br/>Deterministic"]
```

---

## 7. Deployment Architecture

Container orchestration with Docker Compose.

```mermaid
graph TB
    subgraph Containers["Docker Containers"]
        API["ragdoll_backend<br/>(FastAPI + Uvicorn)<br/>port 8000"]
        Config["ragdoll_config<br/>(Next.js Admin UI)<br/>port 3000"]
        Chat["ragdoll_chat<br/>(Next.js User UI)<br/>port 3001"]
        Mongo["mongodb:4.11<br/>port 27017"]
        Keycloak["keycloak<br/>port 8080"]
        Nginx["nginx<br/>reverse proxy<br/>port 80/443"]
    end
    
    subgraph Volumes["Persistent Volumes"]
        FAISSData["/data/faiss_indices<br/>(FAISS indices)"]
        MongoData["mongodb_data<br/>(DB persistence)"]
    end
    
    Config -.->|HTTP| Nginx
    Chat -.->|HTTP| Nginx
    Nginx -->|Port 8000| API
    Nginx -->|Port 3000| Config
    Nginx -->|Port 3001| Chat
    API -->|Query| Mongo
    API -->|Read/Write| FAISSData
    Mongo -->|Data| MongoData
    API -->|OAuth| Keycloak
```

---

## 8. Data Model Relationships

Entity relationship diagram.

```mermaid
erDiagram
    USER ||--o{ AGENT : owns
    USER ||--o{ API_KEY : has
    AGENT ||--o{ ROLE : defines
    ROLE ||--o{ DOCUMENT : accesses
    DOCUMENT ||--o{ CONTEXT : contains
    AGENT ||--|| CONFIG : has
    
    USER {
        string id PK
        string auth_provider
        string name
        string email
        list owned_agents
        list collaborating_agents
    }
    
    AGENT {
        string id PK
        string name
        string owner_id FK
        string llm_provider
        string llm_model
        string embedding_model
        number top_k
        number similarity_threshold
        number hybrid_alpha
        text prompt
    }
    
    ROLE {
        string id PK
        string agent_id FK
        string name
        list document_access
    }
    
    DOCUMENT {
        string id PK
        string name
        string agent_id FK
        string role_id FK
        number size_bytes
        timestamp created_at
    }
    
    CONTEXT {
        string id PK
        string document_id FK
        string agent_id FK
        number chunk_index
        number total_chunks
        text text
        number embedding_dim
    }
    
    CONFIG {
        string agent_id FK
        number max_tokens
        number temperature
        boolean streaming
    }
    
    API_KEY {
        string id PK
        string user_id FK
        string key_hash
        timestamp expiry
        timestamp last_used
    }
```

---

## 9. Authentication Flow

OAuth 2.0 with Keycloak and JWT.

```mermaid
sequenceDiagram
    participant Browser as User Browser
    participant Frontend as RAGdollConfig/Chat
    participant Keycloak as Keycloak (OAuth)
    participant Backend as FastAPI Backend
    participant MongoDB as MongoDB
    
    Browser->>Frontend: Click "Login"
    Frontend->>Keycloak: Redirect to /auth/login
    Keycloak-->>Browser: Login form
    Browser->>Keycloak: Enter credentials
    Keycloak->>Keycloak: Verify credentials
    Keycloak->>Browser: Redirect + auth code
    Frontend->>Backend: POST /api/login {code}
    Backend->>Keycloak: Exchange code for token
    Keycloak-->>Backend: ID token + access token
    Backend->>MongoDB: Check/create user in DB
    MongoDB-->>Backend: User record
    Backend->>Backend: Create JWT (15 min TTL)
    Backend-->>Frontend: {access_token, expires_in}
    Frontend->>Frontend: Store JWT in localStorage
    Frontend->>Backend: GET /api/agents (Authorization: Bearer JWT)
    Backend->>Backend: Validate JWT signature
    Backend->>MongoDB: Query user's agents
    MongoDB-->>Backend: Agent list
    Backend-->>Frontend: JSON response
    Frontend-->>Browser: Display agents
```

---

See [Architecture.md](Architecture) for system design rationale. See [Pipeline.md](Pipeline) for pipeline orchestration details.
