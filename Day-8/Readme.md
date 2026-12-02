# Sweet Bakery - an AI workforce with a supervisor (Day 8)

A small team of AI agents for a home bakery. Customers ask questions and place orders; the owner asks for social-media posts. A **supervisor** decides who works next, and **the owner must approve every order** before it is saved.

Built with **LangGraph**, **LangChain**, **Groq** (`openai/gpt-oss-120b`), **ChromaDB** and **Pydantic**, and run from VS Code.

---

## 1. What to upload to GitHub

### Upload these (commit them)

```
sweet-bakery-day8/
├── README.md            <- this file
├── requirements.txt     <- libraries needed
├── .gitignore           <- must be a FILE (not a folder) named exactly .gitignore
├── .env.example         <- template with a fake key (safe to upload)
├── role_cards.md        <- design: the three role cards
├── tools.py             <- llm, MENU, HOURS, FAQS, save_order, 3 tools
├── agents.py            <- sales, marketing, owner_approval, operations, decline
├── team.py              <- TeamState (contract), supervisor, graph
├── app.py               <- the loop you run
└── data/
    └── .gitkeep         <- empty file so the data/ folder exists on GitHub
```

### Do NOT upload these

| Item | Why |
|---|---|
| `.env` | holds your real `GROQ_API_KEY` |
| `credentials.json` | secret credentials (used later with Gmail) |
| `.venv/` or `agenticai/` | the virtual environment: huge, and anyone can rebuild it with `pip install -r requirements.txt` |
| `__pycache__/` | Python's compiled cache |
| `team.log` | logs may contain customer details |
| `data/orders.csv` | real customer orders |
| `data/chroma/` | the vector database; it is rebuilt automatically when you run the app |

All of these are already listed in `.gitignore`, so `git add .` will skip them **if `.gitignore` is a real file at the top of the project.**

### Check before every push

```bash
git status
```
The list must show only the files in the first table. If you see `.env`, `.venv`, `team.log`, `orders.csv` or `data/chroma`, stop and fix `.gitignore` first.

If a key was ever committed or shared (even in a zip), **regenerate it** in the Groq console. Deleting the file afterwards is not enough.

---

## 2. Quick start

```powershell
# Windows PowerShell
python -m venv .venv
.venv\Scripts\activate            # if blocked: Set-ExecutionPolicy -Scope Process Bypass
pip install -r requirements.txt
copy .env.example .env            # open .env and paste your real GROQ_API_KEY
python app.py                     # run from THIS folder
```

```bash
# Mac / Linux
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python app.py
```

In VS Code: **Ctrl+Shift+P → "Python: Select Interpreter" → choose `.venv`**. Your terminal line should start with `(.venv)`.

**Run from the project folder.** `data/orders.csv`, `data/chroma` and `team.log` use relative paths, so running from another folder creates them in the wrong place.

**First run:** ChromaDB may download a small embedding model; wait for it to finish.

### Replace the placeholders first

In `tools.py`, `MENU`, `HOURS` and `FAQS` are **made-up placeholders**. Put in your real Sweet Bakery menu, prices, opening hours and policies. The Sales agent may only quote what is in these. Keep the item names identical in `MENU` and in the `Literal[...]` list of the `Order` model in `agents.py`.

---

## 3. How the team works

```
                    ┌────────────────────────────────────────────┐
START ─► supervisor ─┼─► sales            ──┐                      │
                    ├─► marketing         ──┤                      │
                    ├─► owner_approval ─yes─► operations ──┐       │
                    │        │                              │      │
                    │        └──no──► decline ──────────────┤      │
                    └─► FINISH ─► END     (everyone reports back to supervisor)
```

```mermaid
flowchart TD
  S([START]) --> SUP{supervisor}
  SUP -->|sales| SA[sales] --> SUP
  SUP -->|marketing| MK[marketing] --> SUP
  SUP -->|operations| OA{{owner_approval: interrupt}}
  OA -- yes --> OP[operations: save + invoice] --> SUP
  OA -- no --> DE[decline] --> SUP
  SUP -->|FINISH| E([END])
```

| Message | What happens |
|---|---|
| Customer question ("Do you open on Sunday?") | supervisor → sales answers (using tools) → supervisor → FINISH |
| Customer order | supervisor → sales builds a checked order with total → supervisor → **owner approval** → yes: operations saves + invoice / no: decline → FINISH |
| `Owner: write a Diwali post` | supervisor → marketing drafts a post → FINISH |

**Safety by design:** the supervisor can say "operations", but the graph sends that to `owner_approval` first. There is no path to `operations` that skips the owner. A model can ignore a prompt rule; it cannot use an edge that does not exist.

---

## 4. The files, one by one

Each file imports only from files above it: `tools.py → agents.py → team.py → app.py` (no circular imports).

### `tools.py`
- `load_dotenv()` reads `GROQ_API_KEY` from `.env`; `llm = ChatGroq(...)` is the shared model.
- `MENU`, `HOURS`, `FAQS`: the bakery's facts.
- `save_order(order)`: appends one row to `data/orders.csv` (writes the header on first use).
- ChromaDB `PersistentClient(path="data/chroma")` stores the FAQs on disk (RAG).
- Three `@tool` functions: `get_price`, `is_open`, `search_faq`. The **docstring is what the model reads** to decide when to use a tool.

### `agents.py`
- `Order` (Pydantic): the **hand-off shape**. `Literal` allows only menu items, `qty` must be ≥ 1, and a validator rejects names with no letters (stops "0543").
- `OrderCheck`: `complete` flag + optional `Order`, so an incomplete order is never handed on.
- `sales`: tool-using agent (`create_agent`) → answers the customer, and writes `order` (with `total`) only when complete.
- `marketing`: writes a short post; never invents prices or offers.
- `owner_approval`: `interrupt(...)` pauses and shows the order; **nothing is saved before it**.
- `operations`: saves the order and writes the invoice (runs only after a yes).
- `decline`: polite reply when the owner says no.

### `team.py`
- `TeamState`: the **shared-state contract**; every key has a comment saying who writes and who reads it.
- `Decision`: the supervisor's structured answer (`next` + `reason`).
- `supervisor`: **code rules first**, model second (see section 5).
- `route`, `after_approval`: routing functions for the conditional edges.
- `graph = builder.compile(checkpointer=InMemorySaver())`.

### `app.py`
- Sets up logging to the screen and `team.log`, then imports the graph (logging first, so every module logs).
- Each message gets a fresh `thread_id` and `recursion_limit: 15`.
- If the graph pauses, it shows the owner a one-line summary, asks `yes / no`, and resumes with `Command(resume=...)` on the **same** `config`.
- `GraphRecursionError` → polite "the owner will reply personally".

---

## 5. Concepts covered (Day 7 and Day 8)

### Day 7: VS Code, hand-offs and owner approval
| Concept | Meaning |
|---|---|
| Colab → VS Code | notebook cells → a folder of `.py` files, a terminal, `.env` for keys |
| Virtual environment | private libraries per project: `python -m venv .venv` → activate → `pip install -r requirements.txt` |
| `.env` and `.gitignore` | secrets stay local; write `.gitignore` before the first commit |
| When to split an agent | different tools, clashing rules, different permissions, a human in between; not just to have more agents |
| Hand-off through state | agents never talk directly; one node writes a key, the next reads it |
| Pydantic hand-off | a checked, fixed shape (`BaseModel`, `Field`, `Literal`, `ge=1`, `with_structured_output`) |
| Checkpointer + `thread_id` | state is saved after every step under a thread id; this makes pause and resume possible |
| Human in the loop | the AI prepares, a human decides anything that costs money, reaches a customer or can't be undone |
| `interrupt()` / `Command(resume=...)` | pause with a question; resume on the same thread |
| Re-run rule | on resume the node restarts from its first line, so code before `interrupt()` must be safe to repeat (never save before it) |

### Day 8: an AI workforce with a supervisor
| Concept | Meaning |
|---|---|
| Design from the owner's problems | problems → groups → roles; a role's job must fit in one sentence |
| Role cards | job, tools, reads, writes, approval, never; they become prompts, tools and tests |
| State contract | one writer per important key, any number of readers |
| Project structure | `tools → agents → team → app`, no circular imports |
| Supervisor pattern | hub-and-spokes: supervisor picks one worker, the worker reports back, repeat until FINISH |
| Code rules first, model second | certain things are decided by `if` statements (free, instant, always right); the model handles judgement |
| `done` list | each agent adds its name, so the supervisor knows who has already worked |
| Loops and `recursion_limit` | a supervisor graph is a loop; the limit (a top-level config key) is the last safety stop |
| Logging | one line per decision with its reason, to screen and `team.log`; never log keys or full phone numbers |
| RAG and tools | FAQs in ChromaDB searched by `search_faq`; `get_price` and `is_open` for facts, so the agent never guesses |

### The state contract (`TeamState`)

| Key | Written by | Read by |
|---|---|---|
| `message` | app | supervisor, sales, marketing |
| `reply` | each agent | app |
| `order` | **sales only** | owner_approval, operations, supervisor |
| `approved` | owner_approval | supervisor, `after_approval` |
| `invoice` | **operations only** | app |
| `post` | **marketing only** | owner |
| `done` | each agent adds its name | supervisor |
| `next` | **supervisor only** | routing edge |

### The three role cards (also in `role_cards.md`)

| | Marketing | Sales & Support | Operations |
|---|---|---|---|
| Job | draft posts and offers for the owner | answer customers; collect complete orders | save approved orders; write invoices |
| Tools | none | `get_price`, `is_open`, `search_faq` | `save_order` |
| Approval | before anything is posted | only for discounts | before saving |
| Never | invent prices or offers | promise delivery times; save orders | talk to customers beyond the confirmation |

---

## 6. Sign-off: 5 tests

Run `python app.py` and try:

| # | Type | Expect |
|---|------|--------|
| 1 | `Do you open on Sunday?` and `Do you make eggless cakes?` | sales answers; no approval asked |
| 2 | `I'm Ravi, 2 eggless chocolate cakes for 24 Dec` → `yes` | invoice shown; one new row in `data/orders.csv` |
| 3 | the same order → `no` | polite decline; `orders.csv` unchanged |
| 4 | `Owner: write a Diwali post for our fruit cakes` | marketing draft post |
| 5 | open `team.log` | every step and the supervisor's reasons |

Also try an incomplete order ("I want a cake"): sales should ask for the missing details and no approval should be requested. And an item not on the menu ("3 donuts for Friday"): it must not reach the owner.

## 7. Break it on purpose

1. In `team.py`, comment out the three `if/elif` rules in `supervisor` (keep the `else`).
2. In `app.py`, change `"recursion_limit": 15` to `6`.
3. Run an order and watch what happens; open `team.log` and look at the repeated `supervisor -> ...` lines.
4. Write down what you saw, then **restore both changes**.

What you should learn: without code rules the supervisor depends on the model on every round, so the request can wander or loop until the recursion limit stops it. Code rules make the obvious cases certain; the limit is only the safety net.

---

## 8. Push to GitHub

```bash
git init
git status                         # check the list (section 1)
git add .
git commit -m "Day 8: Sweet Bakery team with supervisor and owner approval"
git branch -M main
git remote add origin https://github.com/<your-username>/sweet-bakery-day8.git
git push -u origin main
```

Create the empty repository on github.com first (no README, no .gitignore, so the first push is clean). After the push, open the repo and confirm: **no `.env`, no `.venv`, no `team.log`, no `orders.csv`.**

---

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | activate `.venv` and run `pip install -r requirements.txt` |
| PowerShell blocks activation | `Set-ExecutionPolicy -Scope Process Bypass`, then activate again |
| `GROQ_API_KEY` error / 401 | check `.env` is in the project folder and has the key with no quotes or spaces |
| `from langchain.agents import create_agent` fails | upgrade: `pip install -U langchain langgraph langchain-groq` |
| Orders or Chroma data appear in the wrong folder | run `python app.py` from inside the project folder |
| `.env` shows up in `git status` | `.gitignore` is missing or is a folder; create a **file** named `.gitignore`. If `.env` was already committed: `git rm --cached .env`, commit, and regenerate the key |
| Rate-limit errors from Groq | wait a moment and retry; `max_retries=3` is already set |

---

## 10. Before Day 9

Create a **Telegram** account, and a project **Gmail** with **2-Step Verification** switched on (the App Password comes in Day 9). Tomorrow the team gets a real front door: customers message it on Telegram.
