# Restaurant Order Agent — Workflow Requirements

## Goal

Build a restaurant order management agent using LangGraph. The agent should accept food orders, check availability, handle partial or unavailable orders, simulate cooking and serving, and manage retries until the order is completed or the session ends.

## Menu

| Dish | Quantity in stock |
|---|---:|
| pizza | 5 |
| burger | 3 |
| biryani | 10 |
| dosa | 2 |
| pasta | 0 |

## Retry limits

- Order attempts: 3
- Cooking re-runs: 2 (the first cooking attempt is free)
- Serving re-runs: 2 (the first serving attempt is free)
- Cooking and serving success probabilities in normal interactive mode: 0.6 each.

## Workflow responsibilities

1. `user_input` reads the next customer message.
2. `llm_node` classifies the message, speaks to the customer, and decides the next workflow status.
3. `order_confirm` matches the requested dish to the menu and checks stock.
4. `cook` simulates a cooking success or failure.
5. `serve` simulates a serving success or failure.
6. `route_after_llm` routes to the next node or terminates the graph.

## Order handling

- Only food-ordering requests are supported.
- A new order should include a dish and quantity; quantity defaults to 1 if omitted.
- If the requested quantity is available, confirm the order and send it to cooking.
- If only a smaller quantity is available, ask the customer whether they accept that quantity or want to order something else.
- If the dish is unavailable, ask for a different order.
- Unrelated messages consume an order attempt.
- Exhausting order attempts ends the session.

## Cooking and serving

- A cooking failure can trigger a re-cook if cooking retries remain.
- A serving failure requires another cooking attempt followed by another serving attempt.
- Retry counters are tracked in the shared LangGraph state.
- If the necessary retries are exhausted, cancel the order with an explanatory final result.
- Successful serving completes the order.

## Scripted scenarios

The `test_scenarios.py` file runs three scripted scenarios:

1. Unrelated question, partial burger availability, then unavailable pasta; order attempts are exhausted.
2. Available pizza order, cooking and serving failures followed by successful retries; order completes.
3. Partial burger order, replacement dosa order, cooking and serving failures; required cooking retries are exhausted.
