# Azure PostgreSQL Lab

Hands-on samples for **Azure Database for PostgreSQL – Flexible Server** in Python. Each lab includes an interactive `azdeploy.py` script that provisions a server with **Microsoft Entra ID** authentication, writes connection settings to `.env` / `.env.ps1`, and walks you through the next steps.

## Labs

Follow the step-by-step instructions for each project on Microsoft Learn:

| Folder | Focus | Instructions |
|--------|--------|----------------|
| [`postgresql-build-agent-python`](postgresql-build-agent-python/) | **Agent memory** on PostgreSQL—conversations, messages, and task checkpoints | [01 — Build an agent tool backend](https://microsoftlearning.github.io/mslearn-azure-ai/instructions/azure-database-postgresql/01-build-agent-tool-backend.html) |
| [`postgresql-vector-search-python`](postgresql-vector-search-python/) | **pgvector** and semantic product search with a small Flask UI | [02 — Implement vector search](https://microsoftlearning.github.io/mslearn-azure-ai/instructions/azure-database-postgresql/02-implement-vector-search.html) |
| [`postgresql-optimize-vector-search-python`](postgresql-optimize-vector-search-python/) | Tune vector indexes and query performance | [03 — Optimize vector search](https://microsoftlearning.github.io/mslearn-azure-ai/instructions/azure-database-postgresql/03-optimize-vector-search.html) |

## Prerequisites

- An Azure subscription and permission to create resource groups and PostgreSQL Flexible Server
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) (`az`), signed in with `az login`
- Python 3.10+ (for sample apps)
- Network access to Azure (firewall rules in these labs allow all IPs for learning—tighten this for production)

Each lab’s `azdeploy.py` defaults to region **`eastasia`** and its own resource group name; edit the variables at the top of that file before deploying.

## Quick start (any lab)

1. Open a terminal in the lab folder (for example, `postgresql-vector-search-python`).
2. Run the deployment menu:

   ```bash
   python azdeploy.py
   ```

3. Use the menu in order:
   - **Create PostgreSQL server with Entra authentication** — provisions Flexible Server (PostgreSQL 16, Burstable `Standard_B1ms`), sets you as Entra admin, disables password auth, and opens a broad firewall rule for lab use.
   - **Configure vector extension allow-list** — vector labs only; adds `vector` to `azure.extensions`.
   - **Retrieve connection info and access token** — writes `DB_HOST`, `DB_USER`, and related variables to `.env` and `.env.ps1`.

4. Continue with the lab’s **Instructions** link in the table above (schema setup, SQL, and exercises).

### Load environment variables

**PowerShell (Windows):**

```powershell
. .\.env.ps1
```

**Bash:**

```bash
source .env
```

Tokens expire in about an hour. Run menu option **Retrieve connection info** again, or rely on `DefaultAzureCredential` in the Python samples where configured.

---

## Lab: Build an agent memory backend

**Path:** `postgresql-build-agent-python/`  
**Instructions:** [01 — Build an agent tool backend](https://microsoftlearning.github.io/mslearn-azure-ai/instructions/azure-database-postgresql/01-build-agent-tool-backend.html)

Deploy PostgreSQL with `azdeploy.py`, then create the `agent_memory` database and tables (`conversations`, `messages`, `task_checkpoints`) as described in the module.

```bash
cd agent-backend
pip install -r requirements.txt
python test_workflow.py
```

`agent_tools.py` demonstrates:

- Creating conversations and storing messages (including tool/agent roles)
- Retrieving conversation history
- Saving and reading **task checkpoints** for long-running agent workflows

The test database name is `agent_memory` (see `get_connection()` in `agent_tools.py`).

---

## Lab: Vector search

**Path:** `postgresql-vector-search-python/`  
**Instructions:** [02 — Implement vector search](https://microsoftlearning.github.io/mslearn-azure-ai/instructions/azure-database-postgresql/02-implement-vector-search.html)

After Azure is ready and the database schema (including the `vector` extension and `products` table) is in place:

```bash
cd client
pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000). The app:

- Loads sample products from `sample_products.json`
- Runs similarity search with pgvector’s cosine distance operator (`<=>`)
- Adds items from `new_products.json`

Connection settings come from `DB_HOST` and `DB_USER` (via `.env` or `DefaultAzureCredential`).

---

## Lab: Optimize vector search

**Path:** `postgresql-optimize-vector-search-python/`  
**Instructions:** [03 — Optimize vector search](https://microsoftlearning.github.io/mslearn-azure-ai/instructions/azure-database-postgresql/03-optimize-vector-search.html)

Provides the same interactive deployment flow for PostgreSQL with the **vector** extension allow-listed. Follow the module for optimization exercises (index types, recall/latency tradeoffs, query plans, and related tasks) once your schema and data are loaded.

---

## Repository layout

```
azure-postgresql-lab/
├── postgresql-build-agent-python/          # Lab 01
│   ├── azdeploy.py
│   └── agent-backend/          # Agent memory APIs and workflow test
├── postgresql-vector-search-python/        # Lab 02
│   ├── azdeploy.py
│   └── client/                 # Flask UI and sample embeddings
└── postgresql-optimize-vector-search-python/   # Lab 03
    └── azdeploy.py
```

Generated or local-only files (often gitignored in your fork): `.env`, `.env.ps1`.

## Cost and cleanup

Each lab creates billable Azure resources. When you finish:

```bash
az group delete --name <resource-group-from-azdeploy.py> --yes --no-wait
```

Replace `<resource-group-from-azdeploy.py>` with the `rg` value at the top of that lab’s `azdeploy.py` (for example, `rg-vector-search`).

## Security notes

- Lab firewall rules are intentionally permissive; do not use this pattern in production.
- Prefer Entra authentication over passwords; these scripts disable password auth after setup.
- Do not commit live tokens or production connection strings. Refresh tokens via `azdeploy.py` option 4 (or option 3 in the agent lab).