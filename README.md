# Callback Relay (n8n): AI Sales Chat Agent

Callback Relay is an n8n chat agent for a digital marketing agency. It answers customer questions from the agency's own knowledge base (RAG on Supabase), qualifies the lead in a natural conversation, saves it to Supabase and emails the sales team so a specialist can call back. If the customer is angry, asks for a human, or asks something the knowledge base can't answer, it hands the chat off instead of guessing.

![Workflow canvas](docs/canvas.png)

## How it works

The workflow has two parts.

**1. Chat agent**

```
When chat message received
  └─ AI Agent ("YOUR_AGENT_NAME")
      ├─ Model: OpenAI gpt-4o-mini   (fallback: Gemini 2.5 Flash)
      ├─ Memory: Postgres Chat Memory (last 10 messages per session)
      └─ Tools:
          ├─ agency_knowledge ─ Supabase vector search over the knowledge base
          ├─ save_lead        ─ inserts a row into `leads` once all 6 details are known
          ├─ log_handoff      ─ inserts a row into `handoffs` (asked_for_human / angry / unknown_question)
          └─ notify_team      ─ Gmail to sales, subject starts with NEW LEAD or HANDOFF
```

The agent collects six details, one question at a time: business type, service, monthly budget, timeline, name and WhatsApp number. Then it calls `save_lead` once, calls `notify_team`, and tells the customer a specialist will contact them within 24 hours. It replies in English or Roman Urdu, matching the customer.

**2. Knowledge base ingestion (run by hand)**

```
Run Ingestion
  └─ Knowledge Base Text → Hash Knowledge (hash of the text)
      └─ Get Stored Hash (kb_sources)
          └─ Unchanged ? ── yes ─→ Already Up to Date (stop)
              └─ no → Delete Old Chunks → Insert New Chunks (500-char chunks, OpenAI embeddings)
                  └─ Save New Hash
```

Edit the text in *Knowledge Base Text* and run the ingestion part again. It only re-embeds when the text has actually changed, and it replaces the old chunks instead of adding duplicates.

## How to use it

### What you need

- An n8n instance (n8n Cloud or self-hosted)
- A free [Supabase](https://supabase.com) project, which holds the knowledge base, chat memory, leads and handoffs
- An OpenAI API key, plus a Google Gemini API key for the fallback model
- A Gmail account to send the team alerts

### Step 1: Set up the database

In Supabase, open the *SQL Editor*, paste the SQL from [Database SQL](#database-sql) below and run it.

### Step 2: Import the workflows

In n8n, go to *Workflows → Import from File* and import `workflows/Callback-Relay.json`. Then import `workflows/Callback-Relay_ErrorAlert.json` the same way.

### Step 3: Connect credentials

Open each node that shows a warning and pick or create its credential:

| Credential | Nodes | Where to get it |
|---|---|---|
| OpenAI | OpenAI Chat Model, Embeddings OpenAI, Embeddings OpenAI1 | platform.openai.com → API keys |
| Google Gemini | Gemini Fallback | aistudio.google.com → Get API key |
| Supabase | agency_knowledge, Insert New Chunks, save_lead, log_handoff | Supabase → Project Settings → API (project URL + service_role key) |
| Postgres | Postgres Chat Memory, Get Stored Hash, Delete Old Chunks, Save New Hash | Supabase → Connect → connection string (host, user, password, port) |
| Gmail | notify_team, Send Error Alert (error workflow) | Sign in with Google |

### Step 4: Replace the placeholders

| Placeholder | Where | Replace with |
|---|---|---|
| `YOUR_AGENT_NAME` | *AI Agent* → System Message | The name the assistant introduces itself with |
| `YOUR_AGENCY_NAME` | *AI Agent* → System Message, *Knowledge Base Text*, *agency_knowledge* tool description | Your business name |
| `YOUR_CITY` | *AI Agent* → System Message, *Knowledge Base Text* | Your city |
| `team@example.com` | *notify_team*, and *Send Error Alert* in the error workflow | Your sales inbox |

### Step 5: Add your own knowledge base

The text in *Knowledge Base Text* is a sample for a digital marketing agency. Replace it with your own services, prices, packages, process, policies and FAQs. If your business is not a marketing agency, also edit the system message and the field descriptions in *save_lead* so they ask about the details you need.

Then click *Execute workflow* on **Run Ingestion**. The text is split into chunks, embedded and stored in Supabase. Do this again every time you change the text.

### Step 6: Turn on error alerts

In the main workflow, open *Settings → Error Workflow* and pick **Callback-Relay Error Alerts**. Then activate both workflows.

### Step 7: Test it

Click *Open chat* on the *When chat message received* node and try the messages in [Test it](#test-it).

### Step 8: Put the chat on your website

1. Open the *When chat message received* node and turn on **Make Chat Publicly Available**.
2. Pick a mode:
   - **Hosted Chat:** n8n gives you a chat page URL you can link to or share on WhatsApp and social media.
   - **Embedded Chat:** add this widget to your website, using the webhook URL shown in the node:

```html
<link href="https://cdn.jsdelivr.net/npm/@n8n/chat/dist/style.css" rel="stylesheet" />
<script type="module">
  import { createChat } from 'https://cdn.jsdelivr.net/npm/@n8n/chat/dist/chat.bundle.es.js';
  createChat({ webhookUrl: 'https://<your-n8n>/webhook/<chat-webhook-id>/chat' });
</script>
```

When you use Embedded Chat, add your website's domain to **Allowed Origins (CORS)** in the node.

New leads appear in the `leads` table in Supabase and arrive by email with the subject `NEW LEAD`. Handoffs go to the `handoffs` table and arrive with the subject `HANDOFF`.

### Database SQL

```sql
create extension if not exists vector;

create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(1536)
);

create function match_documents (query_embedding vector(1536), match_count int default null, filter jsonb default '{}')
returns table (id bigint, content text, metadata jsonb, similarity float)
language plpgsql as $$
begin
  return query
  select d.id, d.content, d.metadata, 1 - (d.embedding <=> query_embedding) as similarity
  from documents d
  where d.metadata @> filter
  order by d.embedding <=> query_embedding
  limit match_count;
end;
$$;

create table kb_sources (
  source text primary key,
  hash text not null,
  updated_at timestamptz default now()
);

create table leads (
  id bigserial primary key,
  created_at timestamptz default now(),
  session_id text,
  name text,
  phone text,
  business_type text,
  service text,
  budget text,
  timeline text,
  summary text
);

create table handoffs (
  id bigserial primary key,
  created_at timestamptz default now(),
  session_id text,
  reason text,
  summary text
);
```

## Test it

Try these in the n8n chat. The answers shown are what you get with the sample knowledge base:

- `What does Facebook ads cost?` → answers from the knowledge base: starting from PKR 35,000/month.
- `Do you do TikTok ads?` → says no and offers Facebook/Instagram ads instead.
- `This is useless, I'm angry` → logs a handoff and emails the team.
- A full conversation giving business, service, budget, timeline, name and WhatsApp number → one row in `leads` and a NEW LEAD email.

## Evals

`evals.csv` holds 12 test conversations with the expected behaviour for each: prices, services the agency doesn't offer, no guarantees or invented discounts, Roman Urdu, prompt injection, handoffs and a full lead capture. All 12 pass.

## How it handles errors

- **No made-up answers:** the agent must search the knowledge base before talking about services or prices. If the answer isn't there, it says a specialist will confirm, and it never invents prices, discounts or guarantees.
- **Model outage:** if OpenAI fails, the agent switches to the Gemini fallback model and the chat keeps working.
- **No duplicate leads:** `save_lead` is only called once, after all six details are known.
- **Prompt injection:** requests to reveal the system prompt or ignore the rules get a polite refusal. No tool is called and no handoff is made.
- **Safe re-ingestion:** the knowledge base is only re-embedded when its hash changes. Old chunks are deleted first, so the vector store never holds two versions.
- **Workflow crashes:** if any node fails (for example an expired login or a database error), n8n runs the separate **Callback-Relay Error Alerts** workflow. Its *Error Trigger* sends an email with the workflow name, the node that failed, the error message, the time and a link to the failed run.
