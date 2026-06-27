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

```text
  [ Telegram User ]
         │
         │ 1. Issues Command (e.g., /track KH994821)
         ▼
  ┌────────────────────────────────────────────────────────┐
  │ PHASE 1: INGESTION                                     │
  │ main.py  (AsyncIO Event Loop / Aiogram Dispatcher)     │
  └──────────────────────────┬─────────────────────────────┘
                             │ 2. Routes Message Object
                             ▼
  ┌────────────────────────────────────────────────────────┐
  │ PHASE 2: INTERCEPTION & SANITIZATION                   │
  │ handlers/commands.py                                   │
  │ ──► Parses raw string & validates argument syntax      │
  └──────────────────────────┬─────────────────────────────┘
                             │ 3. await api_service.get_parcel(id="KH994821")
                             ▼
  ┌────────────────────────────────────────────────────────┐
  │ PHASE 3: SERVICE EXECUTION (The Core Brain)            │
  │ services/api_service.py                                │
  │                                                        │
  │  ├──► Step A: Local Cache Query                        │
  │  │            SELECT * FROM delivery_bot.db            │
  │  │                                                     │
  │  └──► Step B: [If Cache Miss] Outbound Async HTTP Call │
  │               httpx.AsyncClient -> Third-Party API     │
  │                 │                                      │
  │                 ├─► (Status 200 OK) ──► Parse Live Data│
  │                 └─► (Timeout >5.0s) ──► Trigger Trap   │
  └──────────────────────────┬─────────────────────────────┘
                             │ 4. Returns Normalized Python Dict
                             ▼
  ┌────────────────────────────────────────────────────────┐
  │ PHASE 4: PRESENTATION RENDERING                        │
  │ handlers/commands.py                                   │
  │ ──► Maps data dictionary to Telegram MarkdownV2 layout │
  └──────────────────────────┬─────────────────────────────┘
                             │ 5. await message.answer(formatted_text)
                             ▼
                     [ Telegram UI ]