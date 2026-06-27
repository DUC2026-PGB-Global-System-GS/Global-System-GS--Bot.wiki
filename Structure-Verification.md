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


