# Callback Relay (n8n): AI Sales Chat Agent

Callback Relay is an n8n chat agent for a digital marketing agency. It answers customer questions from the agency's own knowledge base (RAG on Supabase), qualifies the lead in a natural conversation, saves it to Supabase and emails the sales team so a specialist can call back. If the customer is angry, asks for a human, or asks something the knowledge base can't answer, it hands the chat off instead of guessing.

![Workflow canvas](docs/canvas.png)

## How it works

The workflow has two parts.

**1. Chat agent**

```
When chat message received
  └─ AI Agent ("Rania")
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

## Setup

1. **Supabase:** create a project and run the SQL below in the SQL editor.
2. **Import:** in n8n, go to *Workflows → Import from File* and import `workflows/Callback-Relay.json`. Do the same for `workflows/Callback-Relay_ErrorAlert.json`.
3. **Credentials:** connect your OpenAI, Google Gemini, Supabase, Postgres (the Supabase database connection string) and Gmail accounts on the nodes that ask for them.
4. **Placeholders:** replace `team@example.com` in *notify_team* and in the error alert workflow with your sales inbox.
5. **Knowledge base:** put your own agency details in *Knowledge Base Text* (and the agent's name and agency in the *AI Agent* system message), then click *Execute workflow* on **Run Ingestion**.
6. **Error workflow:** in the main workflow's *Settings → Error Workflow*, pick **Callback-Relay Error Alerts**.
7. Activate both workflows. Open the chat from the *When chat message received* node to test it.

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

### Test it

Try these in the n8n chat:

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
