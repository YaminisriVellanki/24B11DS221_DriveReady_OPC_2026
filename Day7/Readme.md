# Sweet Crumbs Home Bakery — Day 7 Agentic AI Project

## 1. Project Introduction

**Project Name:** Sweet Crumbs Home Bakery  
**Technology:** Python, LangGraph, Pydantic, Groq, VS Code  
**Topic:** Agent Handoffs and Human Approval Workflow

Sweet Crumbs is a home bakery that accepts cake orders from customers.

In this project, we build an AI-powered order workflow that receives customer messages, prepares structured order details, asks the bakery owner for approval, and saves only approved orders.

### Problem Statement

If one AI agent handles customer conversations, calculates prices, and directly saves orders, mistakes may happen. An incorrect order could be recorded without the owner's knowledge.

### Proposed Solution

Divide the work into separate responsibilities and introduce a human approval step.

1. Sales & Support receives the customer's message.
2. The system prepares and validates the order.
3. The owner reviews the order.
4. If approved, Operations saves it.
5. If rejected, the order is not saved as confirmed.

**Main rule: No order should be saved as confirmed without the owner's approval.**

---

## 2. Business Roles

A bakery can divide its work into three main roles.

### 2.1 Marketing

Marketing attracts customers and promotes the bakery.

Responsibilities:
- Promote cakes and bakery products.
- Share seasonal offers.
- Publish customer reviews.
- Attract new customers.

### 2.2 Sales & Support

Sales & Support communicates with customers.

Responsibilities:
- Answer customer questions.
- Explain menu items and prices.
- Collect customer details.
- Understand cake preferences.
- Prepare order details.

### 2.3 Operations

Operations handles approved orders.

Responsibilities:
- Record approved orders.
- Prepare cakes.
- Manage pickup and delivery.
- Maintain order records.

**Day 7 implementation:** The main workflow focuses on Sales & Support, Owner Approval, and Operations. Marketing is included as preparation for Day 8.

---

## 3. Moving from Google Colab to VS Code

### What is Google Colab?

Google Colab is an online Python notebook environment. It allows us to write and execute Python code in separate cells.

### What is VS Code?

Visual Studio Code is a code editor used to develop and manage complete software projects.

### Difference between Colab and VS Code

| Google Colab | VS Code |
|---|---|
| Code is written in notebook cells. | Code is organised into Python files. |
| Run individual cells. | Run the application using the terminal. |
| Uses Colab Secrets for API keys. | Uses `.env` for API keys. |
| Packages may need installation in each session. | Uses a project virtual environment. |
| Runtime can stop when idle. | Applications can continue running while the process is active. |
| Runtime storage may reset. | Files can be saved on the computer. |

### Why move to VS Code?

A real-world application needs:
- Proper folder structure.
- Reusable code.
- Dependency management.
- Secure API key storage.
- Testing.
- Persistent data files.

For example, a Telegram bot needs to continuously listen for messages. A notebook session is not designed to be a permanent hosting environment.

**Analogy:** Colab is a practice kitchen. VS Code is your own bakery kitchen where you organise and manage your work.

---

## 4. Project Structure

```text
sweet_crumbs_day7/
│
├── app.py
├── graph.py
├── tools.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── data/
│   └── .gitkeep
│
└── tests/
    └── test_demo_extract.py
```

### Explanation of Each File

**app.py**

The main application file. It accepts customer messages, starts the workflow, asks the owner for approval, and displays the final response.

**graph.py**

Contains the Pydantic model, shared state, workflow nodes, graph connections, and approval logic.

**tools.py**

Contains reusable functions such as menu display, model configuration, order saving, audit logging, and order listing.

**requirements.txt**

Contains the Python packages required to run the project.

**.env.example**

A sample configuration file showing which environment variables are required.

**.env**

Stores private values such as the Groq API key.

**.gitignore**

Prevents private files and unnecessary folders from being uploaded to GitHub.

**README.md**

Contains project documentation, installation instructions, concepts, and usage details.

**data/**

Stores generated order and audit CSV files.

**tests/**

Contains automated tests for checking application behaviour.

---

## 5. Virtual Environment — .venv

A virtual environment is an isolated Python environment created for a particular project.

It keeps the packages of one project separate from those of other projects.

### Why do we need it?

Different projects may require different versions of Python packages. A virtual environment prevents package conflicts.

### Create a virtual environment

```powershell
py -m venv .venv
```

### Activate it in Windows PowerShell

```powershell
.venv\Scripts\Activate.ps1
```

For Command Prompt:

```bat
.venv\Scripts\activate.bat
```

When activated, the terminal displays `(.venv)`.

**Analogy:** A virtual environment is like a separate pencil box for each project.

---

## 6. Dependencies — requirements.txt

A dependency is an external Python package required by an application.

The `requirements.txt` file records the packages needed for the project.

Important packages:

| Package | Purpose |
|---|---|
| LangGraph | Builds and manages the agent workflow. |
| LangChain-Groq | Connects to Groq language models. |
| Pydantic | Defines and validates structured data. |
| python-dotenv | Reads environment variables from `.env`. |
| typing_extensions | Provides additional Python typing features. |

Install all dependencies:

```bash
pip install -r requirements.txt
```

This makes project setup easier because all required packages can be installed using one command.

---

## 7. Environment Variables — .env

An API key is a private credential used to access an external service.

We use a `.env` file to store the Groq API key instead of writing it directly in Python code.

Example:

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=openai/gpt-oss-120b
```

The model name should be one that is available to your Groq account.

### Why use .env?

- Keeps API keys outside source code.
- Makes configuration easier.
- Reduces the chance of exposing secrets.
- Allows different environments to use different configurations.

### What is python-dotenv?

`python-dotenv` is a package that loads environment variables from the `.env` file.

**Analogy:** `.env` is like a private locker where we keep important keys.

Never upload your real API key to GitHub.

---

## 8. .gitignore and Git Safety

Git is a version-control system used to track changes in code.

GitHub is an online platform used to store and collaborate on Git repositories.

The `.gitignore` file tells Git which files and folders should not be tracked.

Example:

```gitignore
.env
.venv/
__pycache__/
*.pyc
data/orders.csv
data/audit.csv
credentials.json
```

### Why ignore these files?

- `.env` may contain API keys.
- `.venv/` contains installed packages.
- `__pycache__/` contains generated Python cache files.
- CSV files may contain customer information.
- `credentials.json` may contain private credentials.

**Important:** If an API key is accidentally uploaded, revoke it and create a new one. Adding it to `.gitignore` afterwards does not remove an already committed secret.

---

## 9. When Should We Split One Agent into Multiple Agents?

An AI agent is a system that uses an AI model and may use tools to complete a task.

One agent can perform multiple tasks, but too many responsibilities can make it difficult to control.

The Day 7 lesson identifies five warning signs.

### 1. Too many tools

One agent may have too many tools, such as:
- Menu lookup.
- Price calculation.
- FAQ answering.
- Order saving.
- Invoice generation.
- Email sending.
- Social media posting.

This can make the system harder to manage.

### 2. Conflicting rules

Customer communication should be friendly, but financial records must be accurate.

Different responsibilities may require different instructions.

### 3. Different permissions

Answering customer questions is different from writing confirmed orders into a file.

Some actions require stricter control.

### 4. Human approval is required

The bakery owner must approve an order before it is saved.

This is a natural point to divide the workflow.

### 5. Difficult testing

If one agent handles everything, changing one responsibility may accidentally affect another.

Separating responsibilities makes testing and maintenance easier.

### Important Point

Do not create multiple agents just to make a project look impressive. Each agent adds extra calls, cost, time, and handoffs.

Split agents when responsibilities, tools, permissions, or rules clearly differ.

---

## 10. Shared State and Agent Handoff

### What is State?

State is shared information that moves between nodes in a LangGraph workflow.

One node writes information into the state, and another node reads it.

### Example

```python
class BakeryState(TypedDict, total=False):
    message: str
    order: dict
    approved: bool
    reply: str
```

### Explanation

| Field | Meaning |
|---|---|
| message | Original customer message. |
| order | Structured order details. |
| approved | Owner's approval decision. |
| reply | Final response. |

`TypedDict` describes the expected structure of a dictionary.

`total=False` means that all keys are not required at the beginning. Different workflow nodes can add values as the workflow progresses.

### What is a Handoff?

A handoff happens when one node prepares information and passes it through shared state to another node.

In Sweet Crumbs:

1. Sales prepares an order.
2. Sales stores the order in state.
3. Owner Approval reads the order.
4. Operations reads the approved order and saves it.

**Analogy:** In a relay race, one runner passes a baton to the next runner. Here, the structured order is the baton.

---

## 11. Pydantic and Structured Data

### What is Pydantic?

Pydantic is a Python library used to define data models and validate data.

Customers may send messages in normal sentences. Our application needs structured information to process those messages safely.

Example order model:

```python
class OrderDraft(BaseModel):
    name: str
    item: Literal["plum cake", "chocolate cake", "cupcake"]
    qty: int = Field(ge=1)
    date: str
    eggless: bool
    notes: str = ""
```

### Field Explanation

- `name`: Customer name.
- `item`: Selected cake.
- `qty`: Number of cakes.
- `date`: Requested pickup date.
- `eggless`: Whether an eggless cake is required.
- `notes`: Additional customer information.

### What is Literal?

`Literal` restricts a field to specific allowed values.

For example:

```python
Literal["plum cake", "chocolate cake", "cupcake"]
```

Only these three menu items are allowed.

### What is Field(ge=1)?

`ge=1` means greater than or equal to one.

It prevents an order quantity of zero or a negative number.

### What is Structured Output?

Structured output means asking an AI model to return information in a predefined format instead of an ordinary paragraph.

When Groq is configured, the application uses the Pydantic model to guide structured order extraction.

### Why is validation important?

It helps prevent:
- Missing customer names.
- Unsupported products.
- Invalid quantities.
- Incorrect data structures.

---

## 12. LangGraph Fundamentals

LangGraph is a framework used to create workflows involving AI agents and other functions.

A graph consists of nodes, edges, shared state, and control flow.

### Node

A node is a function that performs one specific task.

Examples:
- Sales node.
- Owner Approval node.
- Operations node.
- Decline node.

### Edge

An edge connects one node to another and determines the workflow sequence.

### START

The entry point of the workflow.

### END

The point where the workflow finishes.

### Conditional Edge

A conditional edge selects the next node based on a condition.

In this project:

- If approved is `True`, go to Operations.
- If approved is `False`, go to Decline.

### Day 7 Graph

```text
START
  |
  v
SALES
  |
  v
OWNER APPROVAL
  |
  +------ YES ------> OPERATIONS ------> END
  |
  +------ NO -------> DECLINE ---------> END
```

The graph structure ensures that the Operations node is reached only after approval.

---

## 13. Checkpointing and InMemorySaver

### What is a Checkpoint?

A checkpoint is a saved snapshot of the workflow's state.

It allows a workflow to pause and resume later.

### What is InMemorySaver?

`InMemorySaver` is a LangGraph checkpointer that stores workflow checkpoints in memory.

It is useful for workshop demonstrations and local testing.

However, its data is not permanent. When the Python process ends, the in-memory checkpoints are lost.

### What is thread_id?

A `thread_id` identifies one workflow run.

When a workflow pauses, the same thread ID is required to resume that particular workflow.

In this project, each order receives its own unique thread ID.

**Analogy:** A checkpoint is like saving progress in a video game. You can continue from the saved point instead of starting again.

---

## 14. Human-in-the-Loop (HITL)

Human-in-the-loop means including a human in an automated process to review information or make a decision.

In Sweet Crumbs, the bakery owner is the human reviewer.

The owner reviews:

- Customer name.
- Cake item.
- Quantity.
- Pickup date.
- Eggless preference.
- Total price.

Then the owner chooses yes or no.

### Why is Human Approval Important?

AI can misunderstand customer messages or extract incorrect details.

The owner must check the order before it becomes a confirmed business commitment.

Human approval is especially useful for actions involving:
- Money.
- Customer commitments.
- Sending important messages.
- Deleting information.
- Updating important records.

---

## 15. interrupt() — Pausing the Workflow

`interrupt()` is a LangGraph function that pauses workflow execution and requests external input.

Example:

```python
from langgraph.types import interrupt

def owner_approval(state):
    decision = interrupt({
        "question": "Approve this order?",
        "order": state["order"]
    })

    return {"approved": decision == "yes"}
```

### How it works

1. The workflow reaches Owner Approval.
2. `interrupt()` pauses execution.
3. The application receives the interruption information.
4. The order is displayed to the owner.
5. The owner enters yes or no.
6. The application resumes the workflow.

The interruption allows the application to collect human input outside the graph.

---

## 16. Command(resume=...) — Resuming the Workflow

After the owner provides an answer, the application resumes the paused workflow using `Command(resume=answer)`.

Example:

```python
from langgraph.types import Command

result = graph.invoke(
    Command(resume="yes"),
    config
)
```

### Explanation

- `Command` represents a control instruction for the graph.
- `resume` provides the owner's answer.
- The same configuration and thread ID must be used.
- The workflow continues from the interrupted point.

### Important Replay Behaviour

When an interrupted node resumes, the node may execute again from its beginning.

Therefore, do not perform important side effects such as saving orders before `interrupt()` in that same node.

Keep saving in a separate Operations node that runs only after approval.

---

## 17. Why Should Saving Happen After Approval?

### Unsafe Workflow

```text
Save order
    |
    v
Ask owner for approval
```

This is unsafe because the order is already saved before the owner approves it.

Also, code before an interrupt can run again when the workflow resumes, potentially causing duplicate actions.

### Safe Workflow

```text
Sales
  |
  v
Owner Approval
  |
  +---- YES ----> Operations ----> Save order
  |
  +---- NO -----> Decline -------> Audit only
```

### Main Safety Principle

Important safety rules should be enforced by the graph structure, not only by instructions in an AI prompt.

---

## 18. CSV and Audit Logging

### What is CSV?

CSV stands for Comma-Separated Values.

It is a simple file format that stores information in rows and columns.

### Orders File

`data/orders.csv` stores approved orders.

### Audit File

`data/audit.csv` records important decisions, such as approval or rejection.

### Difference

| orders.csv | audit.csv |
|---|---|
| Stores confirmed orders. | Stores workflow decisions. |
| Only approved orders are saved. | Can record approvals and declines. |
| Used by Operations. | Used for tracking and review. |

An audit log helps the owner understand what happened during the workflow.

---

## 19. Understanding the Python Files

### tools.py

Contains reusable tools and functions:
- Bakery menu.
- Optional Groq model configuration.
- Environment variable loading.
- Saving approved orders.
- Writing audit records.
- Listing saved orders.

### graph.py

Contains:
- Pydantic order model.
- Shared state.
- Sales node.
- Owner Approval node.
- Operations node.
- Decline node.
- Conditional routing.
- Graph compilation.
- Checkpointing.

### app.py

Contains:
- Application startup.
- Customer input.
- Menu and orders commands.
- Unique thread ID creation.
- Interrupt detection.
- Owner approval input.
- Workflow resumption.
- Final response display.

Run the project using:

```bash
python app.py
```

---

## 20. Running the Project in VS Code

### Step 1: Open the Correct Folder

Open the inner `sweet_crumbs_day7` folder in VS Code. It must be the folder that directly contains `app.py`.

### Step 2: Open the Terminal

Select:

**Terminal → New Terminal**

### Step 3: Create the Virtual Environment

```powershell
py -m venv .venv
```

### Step 4: Activate It

```powershell
.venv\Scripts\Activate.ps1
```

### Step 5: Install Dependencies

```powershell
pip install -r requirements.txt
```

### Step 6: Run the Application

```powershell
python app.py
```

### Common Folder Error

If you see:

```text
can't open file ... app.py:
[Errno 2] No such file or directory
```

You are probably in the outer folder.

Run:

```powershell
cd .\sweet_crumbs_day7
```

Then:

```powershell
python app.py
```

---

## 21. Testing the Application

### Available Commands

| Command | Purpose |
|---|---|
| menu | Displays bakery menu and prices. |
| orders | Displays approved orders. |
| quit | Exits the application. |

### Menu

| Cake | Price |
|---|---:|
| Plum Cake | Rs. 500 |
| Chocolate Cake | Rs. 650 |
| Cupcake | Rs. 80 |

### Test 1: Approved Order

Enter:

```text
I'm Ravi, 2 eggless plum cakes for 24 Dec
```

When asked, enter:

```text
yes
```

Expected result:
- Owner approves the order.
- Operations saves the order.
- The order appears in `data/orders.csv`.

### Test 2: Rejected Order

Enter another valid order and respond:

```text
no
```

Expected result:
- Order is rejected.
- It is not added to `data/orders.csv`.
- The decision is recorded in `data/audit.csv`.

### Test 3: Invalid Product

Enter:

```text
I'm Ravi, 3 donuts for 24 Dec
```

Expected result:
- Unsupported item is rejected.
- It should not reach owner approval.

### DEMO Mode

Without a Groq API key, the project uses a simple local parser.

It is designed for the workshop's example messages. It is not a full conversational agent and may not understand every possible customer sentence.

---

## 22. Unit Testing

Testing means checking whether the application behaves as expected.

The project contains:

```text
tests/test_demo_extract.py
```

Run tests using:

```bash
python -m unittest discover -s tests -v
```

The tests check basic order extraction, including valid orders, unsupported items and missing customer names.

Testing helps find problems before using the application.

---

## 23. Day 7 Practical Tasks

### Task 1: Create Your Own VS Code Project

- Create the project folder.
- Create the Python files.
- Create `.venv`.
- Add `requirements.txt`.
- Create `.env.example`.
- Create `.gitignore`.

### Task 2: Define Two Roles

Write one sentence describing Sales & Support and one sentence describing Operations.

### Task 3: Create the Handoff Model

Create a Pydantic model containing the order information that must pass from Sales to Operations.

### Task 4: Build the Approval Graph

Create four nodes:

1. Sales.
2. Owner Approval.
3. Operations.
4. Decline.

### Task 5: Test Both Paths

Test the yes and no approval paths.

### Task 6: Break It on Purpose

In a temporary copy, move the save operation before `interrupt()`.

Observe what happens when the owner rejects the order or when the workflow resumes.

Then restore the safe design.

### Before Day 8

Write one-line responsibilities for:

- Marketing.
- Sales & Support.
- Operations.

Day 8 builds on these roles by adding a Marketing agent and a supervisor to coordinate the agents.

---

## 24. Extra Features Added to This Project

The Sweet Crumbs implementation includes additional practice features:

- DEMO mode without an API key.
- Optional Groq structured-output extraction.
- Unique order IDs.
- Menu command.
- Approved-order listing.
- Separate audit log.
- Basic input validation.
- Unit tests.

These are additional project features, not requirements of every basic Day 7 implementation.

---

## 25. Limitations and Production Considerations

This is a learning project, not a production bakery ordering platform.

- `InMemorySaver` does not preserve checkpoints after the process exits.
- The local parser supports only a limited message pattern.
- CSV files are suitable for a small demonstration, not a high-volume business system.
- Customer data and API keys must be protected.
- A real application should validate dates, stock, duplicate orders and contact details.
- A production approval process should authenticate the owner.
- Important actions should be designed to avoid duplicate execution during retries or workflow resumption.

---

## 26. Quick Revision of All Concepts

| Concept | Meaning |
|---|---|
| VS Code | Editor used to develop and run the project. |
| Virtual environment | Isolated Python environment. |
| Dependencies | External packages required by the project. |
| requirements.txt | List of project dependencies. |
| .env | Stores private environment variables. |
| .gitignore | Prevents selected files from being tracked by Git. |
| AI Agent | AI-based system that can use tools to perform tasks. |
| Agent Splitting | Dividing responsibilities between agents. |
| Shared State | Information passed between graph nodes. |
| Handoff | Passing information from one workflow step to another. |
| Pydantic | Validates structured data. |
| Structured Output | Model response in a predefined data format. |
| LangGraph | Framework for building stateful workflows. |
| Node | Function that performs one step. |
| Edge | Connection between nodes. |
| Conditional Edge | Chooses the next node based on a condition. |
| Checkpoint | Saved workflow progress. |
| InMemorySaver | Stores checkpoints in memory. |
| thread_id | Identifies a workflow run. |
| Human-in-the-Loop | Human review in an automated workflow. |
| interrupt() | Pauses graph execution for input. |
| Command(resume=...) | Resumes a paused workflow with an answer. |
| CSV | Tabular data file format. |
| Audit Log | Record of important decisions and events. |
| Unit Testing | Automatically checks expected program behaviour. |

---

## 27. Interview Explanation

**Question: Explain your Sweet Crumbs project.**

I developed a Sweet Crumbs Home Bakery order workflow using Python and LangGraph. The Sales step receives customer messages and prepares structured order details using Pydantic validation. The order is passed through shared graph state to an owner approval step. I used LangGraph's `interrupt()` to pause the workflow and `Command(resume=...)` to continue after the owner enters yes or no. If approved, the Operations node saves the order in a CSV file. If rejected, the Decline node records the decision without saving it as a confirmed order.

**Question: Why did you use multiple roles?**

Sales and Operations have different responsibilities. Sales communicates with customers and prepares orders, while Operations records only approved orders.

**Question: What is human-in-the-loop?**

It means including a human in an automated workflow to review or approve an important action.

**Question: What is the purpose of interrupt()?**

It pauses the graph when human input is required.

**Question: What is Command(resume=...)?**

It sends the human's decision back to the paused workflow so execution can continue.

**Question: Why use Pydantic?**

It validates order details and ensures that the data follows the expected structure.

**Question: Why use shared state?**

It allows different nodes to share information without directly depending on each other's internal functions.

**Question: Why save only after approval?**

It prevents unapproved orders from becoming confirmed business records.

---

## 28. Final Summary

Day 7 teaches us how to move from notebook-based code to a structured VS Code project, organise Python files, manage dependencies and secrets, split responsibilities, pass information through shared state, validate structured data, and create a human approval workflow using LangGraph.

**Day 7 in one sentence:**

Sales prepares a validated order, the workflow pauses for the owner's decision, and Operations saves the order only when approval is given.

**End of Day 7 — Sweet Crumbs Home Bakery**
