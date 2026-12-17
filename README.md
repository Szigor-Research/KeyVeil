# KeyVeil

[![CI](https://github.com/Szigor-Research/KeyVeil/actions/workflows/ci.yml/badge.svg)](https://github.com/Szigor-Research/KeyVeil/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3.10--3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-2ea44f)](./LICENSE)

KeyVeil checks whether an AI agent may spend money. It evaluates a request
against the session permissions, approval rules and remaining budget, then
returns a receipt. It never signs or sends a payment.

## Try three amounts

Run the [Python example](#library-example) with each amount below in a fresh
session. The approval threshold is $3 and the limit per request is $5.

| Request | Decision | Budget effect |
| --- | --- | --- |
| $2 | `approved` | Reserve $2. Repeating the same request in the same store reserves nothing extra. |
| $3 | `pending_human` | Wait for a verified approval. |
| $6 | `blocked` | Reject the request before reserving funds. |

The reference store lives in one process. A receipt hash lets you check
its contents for changes. It is neither a signature nor proof of payment.

## Decision loop

```mermaid
flowchart LR
    A["Payment intent"] --> B["Session scope"]
    B --> C["Organization policy"]
    C --> D{"Verified approval needed?"}
    D -->|yes| E["Approval verifier"]
    D -->|no| F["Atomic budget reservation"]
    E --> F
    F --> G["Hashed decision receipt"]
    G -. adapter boundary .-> H["External execution system"]
```

The implemented loop stops at the hashed decision receipt. Execution belongs
to a separate, explicitly trusted adapter.

## What is implemented

- Finite, positive amount validation at the model boundary.
- Fail-closed session recipient and token allowlists.
- Immutable organization policy with optional global constraints.
- Intent-bound, expiring HMAC approval grants for the local reference flow.
- Thread-safe daily and weekly budget reservations with full-intent idempotency.
- Versioned decision receipts with a canonical intent hash and policy, session,
  approval, and reservation context.
- Canonical SHA-256 receipt hashes for tamper detection.
- Synthetic FastAPI scenarios and a responsive decision-workbench demo.

## Quick start

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
pytest -q
keyveil-dashboard
```

Open `http://127.0.0.1:8765`.

Docker:

```bash
docker build -t keyveil-reference .
docker run --rm -p 8765:8765 keyveil-reference
```

## Library example

```python
import time

from agent_wallet import (
    InMemoryBudgetStore,
    PaymentIntent,
    PolicyEngine,
    SessionScope,
    evaluate_payment,
)

now = int(time.time())
recipient = "0x1111111111111111111111111111111111111111"

scope = SessionScope(
    session_id="task-session-01",
    agent_id="agent-01",
    expires_at_epoch=now + 3600,
    max_per_tx_usd=5.0,
    daily_budget_usd=20.0,
    allowed_recipients=frozenset({recipient}),
    allowed_tokens=frozenset({"USDC"}),
    allowed_methods=frozenset({"api_quota"}),
)
policy = PolicyEngine.from_defaults(
    policy_version="owner-policy-v1",
    budget_scope_id="owner-organization",
    approval_threshold_usd=3.0,
    whitelist_recipients=frozenset({recipient}),
    allowed_tokens=frozenset({"USDC"}),
)
intent = PaymentIntent(
    intent_id="intent_api_001",
    task_id="task_api_001",
    agent_id="agent-01",
    recipient=recipient,
    token="USDC",
    amount_usd=2.0,
    reason="Synthetic API quota",
    intent_tag="api_quota",
)

store = InMemoryBudgetStore()
receipt = evaluate_payment(
    scope,
    policy,
    intent,
    budget_store=store,
    now_epoch=now,
)
print(receipt.status, receipt.verify_hash())
```

## Decision semantics

| Status | Meaning |
|---|---|
| `approved` | Policy passed and budget was reserved. No payment was executed. |
| `blocked` | A session, policy, approval, or budget gate rejected the intent. |
| `pending_human` | The amount requires a valid approval grant. |

An approved receipt contains a `budget_reservation_id`. An integration must
commit that reservation after successful execution or release it after a
terminal failure.

## Documentation

- [Reference architecture](./docs/ARCHITECTURE.md)
- [Security model](./docs/SECURITY_MODEL.md)
- [Open-source boundary](./docs/OPEN_SOURCE_BOUNDARY.md)
- [Security reporting](./SECURITY.md)
- [Contributing](./CONTRIBUTING.md)

## Project status

KeyVeil is an alpha reference implementation. The in-memory budget store and
HMAC approval authority demonstrate contracts; production deployments should
replace them with durable, transactional stores and an independently secured
approval service.

A public reference from [Fire in Stone](https://github.com/Szigor-Research).

## License

[MIT](./LICENSE)
