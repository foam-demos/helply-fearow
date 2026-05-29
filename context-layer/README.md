# Context Layer

Aggregates account context from Stripe (billing), Gong (sales calls), PostHog (product usage), HubSpot/Attio (CRM), and Slack before tickets reach the AI agent. Ensures B2B tickets have full context for accurate resolution.

**Stack:** TypeScript, Node.js, PostgreSQL, Redis for caching

**Run locally:** `npm install && npm run dev`