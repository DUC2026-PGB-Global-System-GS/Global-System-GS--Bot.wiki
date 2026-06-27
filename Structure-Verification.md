# 📂 Codebase Architecture & Layer Mapping

**Project Name:** Global-System Automation Bot  
**System Type:** Asynchronous Telegram Bot (Python / Aiogram)  
**Structural Reference:** Audited against physical repository state (`image_53c9b5.png`)

---

## 1. Physical Repository Tree

The codebase strictly follows the **Modular Monolith** pattern, isolating the presentation layer from the execution and persistence layers as captured in `image_53c9b5.png`:

```text
Global-System/
├── .vscode/
│   └── settings.json        # Workspace and IDE formatting rules
├── config/
│   └── settings.py          # [Configuration Layer] Global environment variables & tokens
├── handlers/                # [Presentation Layer] Chat routers (Zero core logic)
│   ├── __init__.py
│   ├── commands.py          # Intercepts slash commands (/start, /help, /track)
│   └── messages.py          # Intercepts raw conversational text inputs
├── services/                # [Execution Layer] Business logic & Outbound network
│   └── api_service.py       # Handles database queries & external async REST calls
├── .gitignore               # Git untracked files & virtual environment exclusions
├── Dockerfile               # Containerization blueprint for production deployment
├── README.md                # System documentation landing page
├── delivery_bot.db          # [Persistence Layer] SQLite local transactional storage
├── main.py                  # [Master Entry Point] AsyncIO event loop bootstrapper
└── requirements.txt         # Package dependency manifest (Strictly non-blocking I/O)  


## 4. Interaction Lifecycle & Logic Processing Flow

Every incoming Telegram update traverses the application architecture through a strictly unidirectional, **5-Phase Request-Response Lifecycle**. This workflow guarantees that the presentation layer (`handlers/`) never communicates directly with external servers or the local database.

```mermaid
flowchart TD
    %% Entry Point
    USER([👤 Telegram User]) -->|1. /track KH994821| P1

    %% Phase 1
    subgraph P1 [PHASE 1: INGESTION]
        MAIN["main.py<br/>(AsyncIO Event Loop / Aiogram Dispatcher)"]
    end

    P1 -->|2. Routes Message Object| P2

    %% Phase 2
    subgraph P2 [PHASE 2: INTERCEPTION & SANITIZATION]
        H1["handlers/commands.py<br/>──► Parses raw string & validates argument syntax"]
    end

    P2 -->|3. await api_service.get_parcel| P3

    %% Phase 3
    subgraph P3 [PHASE 3: SERVICE EXECUTION - The Core Brain]
        direction TB
        SRV{"services/api_service.py"}
        
        DB[("Step A: Local Cache Query<br/>SELECT * FROM delivery_bot.db")]
        
        subgraph NET [Step B: Outbound Async HTTP Call]
            REQ["httpx.AsyncClient ──► Third-Party API"]
            S200["Status 200 OK <br/> (Parse Live Data)"]
            ERR["Timeout > 5.0s <br/> (Trigger Trap)"]
            
            REQ --> S200
            REQ --> ERR
        end

        SRV --> DB
        SRV --> NET
    end

    DB --> NORM["4. Returns Normalized Python Dict"]
    S200 --> NORM
    ERR --> NORM

    NORM --> P4

    %% Phase 4
    subgraph P4 [PHASE 4: PRESENTATION RENDERING]
        H2["handlers/commands.py<br/>──► Maps data dictionary to Telegram MarkdownV2"]
    end

    P4 -->|5. await message.answer| UI([📱 Telegram UI])

    %% GitHub Dark/Light Mode Safe Styling
    style P1 fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#fff
    style P2 fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#fff
    style P3 fill:#1c1917,stroke:#f59e0b,stroke-width:2px,color:#fff
    style P4 fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#fff
    style ERR fill:#7f1d1d,stroke:#ef4444,color:#fca5a5
    style S200 fill:#064e3b,stroke:#10b981,color:#6ee7b7