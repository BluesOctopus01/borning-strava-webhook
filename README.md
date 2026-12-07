# Strava Webhook API

**An event-driven backend integration with the Strava API.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![OAuth2](https://img.shields.io/badge/Auth-OAuth2-475569)
![Strava](https://img.shields.io/badge/Strava-API-FC4C02?logo=strava&logoColor=white)

Built as a Python backend recruitment challenge, this project explores how to receive activity notifications from Strava, authorise athletes and retrieve activity data through an external API.

## Features

- Webhook subscription creation, inspection and deletion.
- Webhook callback verification and event reception.
- OAuth 2.0 authorisation and access-token refresh.
- Retrieval of raw events and detailed activity data.
- In-memory storage for athletes and events.
- Interactive OpenAPI documentation through FastAPI.

## Event flow

```mermaid
sequenceDiagram
    participant A as Athlete
    participant S as Strava
    participant API as FastAPI
    participant M as In-memory storage
    A->>API: Authorise through OAuth
    API->>S: Exchange authorisation code
    S-->>API: Access and refresh tokens
    API->>M: Store athlete
    A->>S: Record activity
    S->>API: Webhook event
    API->>M: Store raw event
    API-->>S: Acknowledge event
```

## Project structure

```text
app/
├── models/       # Athlete and event models
├── routers/      # HTTP endpoints
├── services/     # Strava integration and business logic
├── config.py     # Environment configuration
├── storage.py    # In-memory dictionaries
└── main.py       # FastAPI entry point
requirements.txt
.env.example
```

## Getting started

Requirements: Python 3.11, a Strava developer application and ngrok (or another suitable HTTPS tunnel).

```bash
git clone https://github.com/BluesOctopus01/borning-strava-webhook.git
cd borning-strava-webhook
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1` and use `Copy-Item .env.example .env`.

If dependency installation fails, consult the existing version pins before changing them; installation has not been revalidated for this documentation update.

1. Configure your application at [Strava API settings](https://www.strava.com/settings/api).
2. Run `ngrok http 5000` in a separate terminal.
3. Set `CLIENT_ID`, `CLIENT_SECRET`, a private `TOKEN_SECRET` and `PUBLIC_URL` (the HTTPS tunnel URL without a trailing slash) in the root `.env`.
4. Start the server from the repository root:

```bash
python -m uvicorn --app-dir app main:app --port 5000
```

Open [Swagger UI](http://localhost:5000/docs). Use `POST /subscribe/` to register the webhook, then open `/auth/login` to authorise an athlete. Record a Strava activity to exercise the integration.

## Main endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | / | Basic health response |
| GET | /auth/login | Start OAuth |
| GET | /auth/callback | Handle OAuth redirect |
| POST | /subscribe/ | Create subscription |
| GET | /subscribe/ | List subscriptions |
| DELETE | /subscribe/{sub_id} | Delete subscription |
| GET | /webhook/ | Verify callback |
| POST | /webhook/ | Receive event |

## Limitations and next steps

This is a local learning prototype, not a production service. Storage is volatile, tokens are not encrypted at rest, and automated tests are not yet present. Before deployment, secure token storage, remove sensitive OAuth logging, review endpoint access controls, validate webhook inputs and add mocked integration tests. Never publish actual credentials or expose this prototype to untrusted users.

## Author

[Thomas Métens](https://github.com/BluesOctopus01) — junior full-stack developer, backend focus.
