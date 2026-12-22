# LangGraph Restaurant Order Management Agent

A stateful restaurant-ordering agent built with **LangGraph**, **LangChain Groq**, and **Python**.

The agent accepts food orders, checks menu availability, asks the customer to accept a partial order or choose another dish, simulates cooking and serving, and handles retries.

## Features

- Extracts food-order intent using a Groq language model.
- Checks requested dishes and quantities against an in-memory menu.
- Fuzzy-matches simple dish-name variations.
- Handles partial availability and unavailable dishes.
- Simulates cooking and serving outcomes.
- Tracks order, cooking, and serving retry counters in LangGraph state.
- Uses conditional edges to route the workflow.
- Includes scripted scenarios for repeatable testing.

## Workflow

```text
START
  |
user_input
  |
llm
  |---- awaiting_user ----> user_input
  |---- placed -----------> order_confirm
  |---- cook -------------> cook
  |---- serve ------------> serve
  |---- done / failed ----> END

order_confirm ---> llm
cook -----------> llm
serve ----------> llm
```

The `llm` node acts as the workflow brain. Other nodes update the shared state with a status. The LLM node reads that status and the retry counters to decide what happens next.

## Project structure

```text
langgraph-restaurant-agent/
├── main.py
├── test_scenarios.py
├── prompt.md
├── .env.example
├── .gitignore
├── README.md
├── pyproject.toml
└── uv.lock
```

`uv.lock` is generated when you run `uv sync`.

## Requirements

- Python 3.11 or newer
- [uv](https://docs.astral.sh/uv/)
- A Groq API key

## Setup on Windows PowerShell

### 1. Clone the repository

```powershell
git clone https://github.com/YOUR_USERNAME/langgraph-restaurant-agent.git
cd langgraph-restaurant-agent
```

### 2. Install dependencies

```powershell
uv sync --link-mode=copy
```

### 3. Configure the API key

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

Open `.env` and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Get an API key from https://console.groq.com/.

**Never commit `.env` or publish your API key.**

### 4. Run the restaurant agent

```powershell
uv run main.py
```

Follow the prompt and enter an order, for example:

```text
2 pizzas
```

### 5. Run the scripted test scenarios

```powershell
uv run test_scenarios.py
```

The scenarios use scripted user inputs and scripted cooking/serving outcomes, but they still call the Groq model for intent extraction and customer-facing messages. A valid `GROQ_API_KEY` and network access are therefore required.

## Menu and retry settings

The menu and retry settings are configured near the top of `main.py`:

```python
MENU = {
    "pizza": 5,
    "burger": 3,
    "biryani": 10,
    "dosa": 2,
    "pasta": 0,
}

ORDER_RETRIES = 3
COOK_RETRIES = 2
SERVE_RETRIES = 2
```

Cooking and serving are simulated with configurable success probabilities. Tests can override the random outcomes through `simulate()`.

## Main LangGraph concepts demonstrated

- **State:** Shared workflow data, including messages, order details, status, retry counters, and final result.
- **Nodes:** `user_input`, `llm_node`, `order_confirm`, `cook`, and `serve`.
- **Edges:** Connect each workflow step.
- **Conditional edges:** `route_after_llm` selects the next node based on the current status.
- **Messages state:** `add_messages` appends conversation messages to the state.
- **Graph execution:** `builder.compile()` builds the graph; `graph.stream()` runs it and exposes state updates.

## Author

Beeru Gupta

GitHub: https://github.com/Beerugupta9621
