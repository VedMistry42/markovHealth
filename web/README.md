# MarkovHealth Web Dashboard

The frontend and API orchestration layer for the MarkovHealth platform. Built with **Next.js 14**, this application serves as the interface between the clinical RL engine and the end-users.

## 🏗️ Architecture Overview

The web application acts as a central hub, orchestrating the following pipelines:

1. **Ingestion Pipeline**: 
   - Uses `pdf-parse` for client-side and server-side text extraction.
   - Implements a de-identification utility to ensure data privacy.
2. **Matching Engine**: 
   - Connects to Google Gemini via specialized `lib/gemini.ts` hooks.
   - Evaluates patient summaries against trial protocols.
3. **Logistics Dispatch**: 
   - Interfaces via HMAC-signed requests to the **FastAPI Logistics Engine**.
   - Triggers the RL solver to determine optimal transport actions.
4. **Real-time Map**: 
   - Integrated with **Mapbox GL** for geo-spatial visualization of matches and mobility units.

## 🚀 Deployment & Local Setup

### Environment Variables
From the repository root, copy the template:

```bash
cp web/.env.example web/.env
```

Replace the placeholders in `web/.env` with your own values. Git ignores this file; do not commit credentials.

- `GEMINI_API_KEY`: API key from Google AI Studio.
- `NEXTAUTH_SECRET`: Generate a random value with `openssl rand -base64 32`.
- `NEXT_PUBLIC_MAPBOX_TOKEN`: A public access token from your Mapbox account.
- `DATABASE_URL`: Connection string for your own development PostgreSQL database (for example, in Supabase) if you use Prisma.
- `NEXTAUTH_URL` and `NEXT_PUBLIC_FASTAPI_URL`: Keep the local defaults unless your services run at different addresses.
- `FASTAPI_WEBHOOK_URL` and `FASTAPI_WEBHOOK_SECRET`: Leave both blank for local development. If you use a separate webhook receiver, set its URL and configure the same generated signing secret on both the web app and the receiver. The current `axiom-backend` does not expose `/webhook`.

### Commands
Run these from `web/`:

- `npm run dev`: Start the dev server.
- `npx prisma db push`: If you use Prisma, sync the schema to your development database only.
- `npx prisma generate`: Update the local client.

## 🔒 Security Posture
- **JWT-based Sessions**: Powered by NextAuth for secure multi-tenant access.
- **Role-Based Access Control (RBAC)**: Strict isolation between Patient and Researcher portals.
- **Audit Logging**: Every match request and logistics dispatch is audited in the internal `AuditRecord` log.

---
Built by [DeepMind / Advanced Agentic Coding Team] for MarkovHealth.