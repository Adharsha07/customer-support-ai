# Customer Support AI

**GitHub project:** [Adharsha07/customer-support-ai](https://github.com/Adharsha07/customer-support-ai)

An end-to-end customer-support prototype for a fictional online store. It combines the original policy-retrieval work with the product features needed to make the flow reviewable by a real customer:

- authenticated customer accounts with PBKDF2 password hashing and expiring bearer sessions;
- customer-scoped order lookup backed by SQLite;
- source-backed return-policy answers with explicit version selection and safe clarification;
- persisted support tickets with priorities, order links, and agent-only resolution;
- a responsive browser interface;
- a Docker image and Compose file for a repeatable deployment.

All customer, order, and policy data in the seeded demo is fictional. The policy engine remains deliberately bounded: it does not promise refund approval, invent an exact deadline, or expose another user's order.

## Architecture and flow

### Architecture diagram
This shows the two apps in this folder: the product app (`app.py`) with accounts, orders, tickets and SQLite, and the policy lab (`api.py`) with the versioned policy engine and the optional local model, plus the tests and evaluations around them.

```mermaid
flowchart TB
    subgraph Entry["Product entry points"]
        direction LR
        UI["Product browser UI<br/>static/index.html"]
        DOCKER["Dockerfile and docker-compose.yml<br/>support-data volume"]
    end

    subgraph Product["Product app: python3 app.py"]
        H["Handler<br/>do_GET, do_POST, do_PATCH"]
        AUTH["register, login, current_user<br/>PBKDF2 and hashed session tokens"]
        CHAT["App.chat<br/>regex routing"]
        ORD["App.orders<br/>only the signed-in user's rows"]
        POL["answer_policy and policy_for<br/>POLICIES list in app.py"]
        TIX["create_ticket, tickets, resolve_ticket<br/>resolve is agent only"]
    end

    subgraph Storage["Storage"]
        DB[("SQLite support.sqlite3<br/>users, sessions, orders, tickets, audit_log")]
    end

    subgraph Lab["Policy lab: python3 api.py"]
        LABUI["Policy lab form<br/>index.html"]
        AR["answer_request<br/>api.py"]
        RQ["route_question<br/>routing.py"]
        RS["respond<br/>support.py"]
        PJ[("data/policies.json<br/>versions v1 and v2")]
        VAL["checked_answer<br/>validation.py"]
    end

    subgraph External["Optional local model"]
        OL["local_model.py<br/>Ollama qwen2.5:1.5b-instruct"]
    end

    subgraph Checks["Tests and evaluation"]
        direction LR
        TESTS["unittest<br/>tests/test_app.py and test_*.py"]
        EV["evaluate.py<br/>20 product-flow cases"]
        EVH["evaluate_holdout_v10.py and others<br/>frozen question sets via HTTP"]
    end

    UI -- "fetch with Bearer token" --> H
    DOCKER -. "runs python app.py" .-> H
    H --> AUTH
    H -- "POST /api/chat" --> CHAT
    H -- "GET /api/orders" --> ORD
    H -- "POST /api/policy/answer" --> POL
    H -- "GET, POST, PATCH /api/tickets" --> TIX
    CHAT -- "order words" --> ORD
    CHAT -- "return words" --> POL
    AUTH --> DB
    ORD --> DB
    TIX -- "tickets and audit_log rows" --> DB
    DB ~~~ LABUI
    LABUI -- "POST /api/answer" --> AR
    AR -. "model router on" .-> RQ
    AR --> RS
    PJ --> RS
    RS -- "cited passage and facts" --> VAL
    RQ -. "classify_intent" .-> OL
    AR -. "local model on, propose_facts" .-> OL
    OL -. "proposed facts" .-> VAL
    VAL -. "lab checked by" .-> TESTS
    VAL -. "lab checked by" .-> EVH
    DB -. "product checked by" .-> EV
```

In the product app every request goes through one `Handler`, which reads the bearer token, calls a method on `App` and turns Python errors into HTTP codes (`PermissionError` becomes 401, `LookupError` 404, `ValueError` and `RuntimeError` 400). Every order and ticket query is filtered by the signed-in user's id, except the agent's ticket queue. The policy lab has no login or database: `support.py` picks the policy version by purchase date and scope from `data/policies.json`, and when the local model is switched on its proposed facts are only shown if `validation.py` matches them to the cited passage. The model router and the model are dotted because they are off unless `api.py` is started with `--local-model` (and `--model-router`); the dotted arrows into the bottom row show which app each test and evaluation exercises.

### Step-by-step flow
This follows one chat message in the product app, from the browser to the JSON reply.

```mermaid
flowchart TD
    S(["Start: browser sends POST /api/chat<br/>with a bearer token"])
    B{"Valid JSON object<br/>under 64 KiB?"}
    T{"Token matches an<br/>unexpired session?"}
    ERR(["End: error JSON<br/>400 or 401"])
    HO{"Explicit request to<br/>speak to a person?"}
    HAND["Reply: offer a human-support request"]
    OW{"Order words, for example<br/>tracking or parcel?"}
    ON{"How many of this user's<br/>orders match?"}
    NF["Reply: order not found in your account"]
    ASK["Reply: list the orders and ask which one"]
    OREP["Reply: status, carrier and tracking number"]
    PW{"Return-policy words, for example<br/>refund or packaging?"}
    CTX{"purchase_date, country and<br/>category all given?"}
    VER{"How many policy versions<br/>match the date and scope?"}
    PCL["Reply: ask for missing details<br/>or say no policy applies"]
    PANS["Reply: policy text with source and version<br/>or clarify for an exact deadline"]
    HW{"Help or ticket words?"}
    GRT["Reply: greeting or ask which<br/>of the three things is needed"]
    E(["End: JSON reply with its kind"])

    S --> B
    B -- "no" --> ERR
    B -- "yes" --> T
    T -- "no" --> ERR
    T -- "yes" --> HO
    HO -- "yes" --> HAND
    HO -- "no" --> OW
    OW -- "yes" --> ON
    ON -- "none" --> NF
    ON -- "several, none named" --> ASK
    ON -- "one" --> OREP
    OW -- "no" --> PW
    PW -- "yes" --> CTX
    CTX -- "no" --> PCL
    CTX -- "yes" --> VER
    VER -- "none" --> PCL
    VER -- "two or more" --> ERR
    VER -- "one" --> PANS
    PW -- "no" --> HW
    HW -- "yes" --> HAND
    HW -- "no" --> GRT
    HAND --> E
    NF --> E
    ASK --> E
    OREP --> E
    PCL --> E
    PANS --> E
    GRT --> E
```

The checks run in a fixed order, so an explicit request for a person wins over everything else, and order words are checked before return-policy words. An order reply only ever uses orders that belong to the signed-in user. A policy answer needs the purchase date, country and category, and if two policy versions ever matched the same purchase the server would return an error for a reviewer to resolve instead of picking one.

## Run locally

From this directory:

```sh
python3 app.py --port 8766
```

Open <http://127.0.0.1:8766>. The seeded demo account is `demo@example.com` with password `demo-password-123`; the agent account is `agent@example.com` with password `agent-password-123`.

The SQLite path can be changed with `--db` or `DATABASE_PATH`. Set `SEED_DEMO=0` and use `--no-seed` when creating a clean database for a real integration.

## Run with Docker

```sh
docker compose up --build
```

The database is stored in the named `support-data` volume. Put a TLS reverse proxy and an external secret/session strategy in front of the service before exposing it publicly; the included server is a compact application reference, not a finished compliance boundary.

## API surface

`POST /api/auth/register` and `POST /api/auth/login` return a bearer token. Send it as `Authorization: Bearer <token>` to call authenticated endpoints:

- `GET /api/me` — current account;
- `GET /api/orders` or `GET /api/orders?id=order-1001` — only the current user's orders;
- `POST /api/chat` — bounded conversational routing for order status, return policies, and human handoff;
- `POST /api/policy/answer` — answer a bounded policy question from versioned evidence;
- `GET /api/tickets` — customer tickets, or the complete queue for an agent;
- `POST /api/tickets` — create a ticket, optionally linked to an owned order;
- `PATCH /api/tickets/<id>` — resolve a ticket as an agent.

`GET /health` is intentionally unauthenticated for container health checks.

## Verification

```sh
python3 -m unittest discover -s tests -v
```

The tests cover password/session behavior, customer scoping, policy-version boundaries, safe deadline handling, ticket creation, and agent-only resolution.

```sh
python3 evaluate.py
```

This runs the 20-case product-flow evaluation. It currently passes 17 of 20. The 3 failures are features not built yet: a way to read the audit log, and the customer's email in the agent queue. See `reports/portfolio-report.md` for details.

## Next production steps

Use a managed database, rotate signing/session secrets, add rate limiting and structured logs, put the service behind HTTPS, replace the demo policy fixture with a reviewed policy ingestion pipeline, and add an independent evaluation set for the optional model router. The model must remain subordinate to policy applicability and fact validation.

