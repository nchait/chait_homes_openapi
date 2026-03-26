# chait_homes_openapi

This repository contains **only the public OpenAPI schema** for the Chait Homes API.

## Purpose

It exists so that [OpenAI Custom GPT Actions](https://platform.openai.com/docs/actions) can access a publicly hosted schema URL without exposing the private implementation.

The full API implementation lives in the private **chait_homes** repository.

## GPT Actions Schema URL

Paste this URL into the GPT Actions schema field:

```
https://raw.githubusercontent.com/nchait/chait_homes_openapi/main/openapi.json
```

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/list_projects` | List all Procore projects |
| `POST` | `/daily_log` | Create a daily log entry |
| `GET` | `/refresh_token` | Refresh the Procore access token |
| `POST` | `/auth_code` | Exchange OAuth authorization code for tokens |

## Notes

- The API is deployed on Google Cloud Run
- Authentication is handled via Procore OAuth2 — tokens are stored in Google Secret Manager
- The schema uses OpenAPI 3.1.0
- No secrets or infrastructure details are exposed in this schema
