# JDO AI Study Coach

A small Dutch-language AI study-choice prototype for JDO Academy.

## Stack
- Node.js + Express static web app (Render)
- Supabase Postgres for storing anonymous advice sessions
- Supabase Edge Function calling OpenAI API for personalized advice

## Required Supabase Edge Function secrets
Set these in Supabase Dashboard → Edge Functions → Secrets:
- OPENAI_API_KEY: your OpenAI API key

The function uses the platform-provided SUPABASE_URL and SUPABASE_SERVICE_ROLE_KEY to store validated advice server-side. Never put service-role keys or OpenAI keys in frontend code.

## Prototype notes
- No names, email addresses, or other direct identifiers are collected.
- The function validates all input against fixed allowlists.
- Public table access is denied by RLS; inserts are performed only by the Edge Function.
- AI output is constrained to a small JSON schema and presented as exploratory guidance, not an official JDO course promise.
