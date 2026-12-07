# Growfast Growth Command Center

Marketing planner for Kapil (LinkedIn, Instagram), Twinkle (LinkedIn) and Growfast (LinkedIn, Instagram).
Live at https://marketing.growfast.agency

## What's inside
- **Calendar**: week board, five channel lanes, status and owner per post, cadence meters
- **Strategy**: role, audience, pillars, voice, cadence and lead magnet for each channel, plus the weekly rhythm
- **Ideas and repurpose**: idea bank; turn one idea into five channel-specific posts
- **AI studio**: drafts in each channel's voice (via the `mkt-ai` Supabase function)
- **Leads**: pipeline from Engaged to Won, linked to the post that brought each lead in
- **Scorecard**: weekly numbers per channel with a followers trend

## How it runs
A single static `index.html`, deployed on Vercel (project `growfast-marketing`).

- **Login**: the same team PIN login as the other Growfast tools (`pin-auth` function, `growfast-teams` Supabase project).
- **Access**: anyone with `employees.role = 'admin'`, or `employees.mkt_role` set to `member` or `admin`.
- **Data**: tables `mkt_posts`, `mkt_ideas`, `mkt_leads`, `mkt_metrics` (`id text`, `doc jsonb`), protected by RLS through `mkt_can()`, with live updates over Supabase Realtime.
- **AI**: edge function `mkt-ai` calls the Anthropic API. It needs the `ANTHROPIC_API_KEY` secret, and `MKT_AI_MODEL` can optionally override the model.

Give someone access:
```sql
update public.employees set mkt_role = 'member' where name = 'Twinkle';
```

The same file also runs as a Claude artifact. There it uses Claude's built-in storage and AI instead of Supabase.

## Hand-over to Sales
Marketing leads move from Engaged to Connected, Conversation and Qualified. A serious lead gets handed over with **Send to Sales**:
- `mkt_handoff()` creates a **Qualified** prospect in `sales_contacts`, and optionally a **Discovery** deal in `sales_deals`. It also logs the marketing context in `sales_activities` and notifies the chosen sales owner.
- `mkt_sales_status()` returns the live Sales stage, which is shown on the lead. Leads won in Sales count in the funnel.
- When Sales wins the deal, the existing Sales trigger creates the project on the Projects board.

The older trigger `mkt_leads_won`, which made a lead a Sales client when marketing marked it "Won", is still in the database. It never fires now, because marketing no longer has a Won stage; wins happen in Sales.

## Dropdowns (`gf-select.js`)
Every single-choice `<select>` opens GrowFast's own dropdown list instead of the browser's menu; with more than 10 options the field turns into a search box while it's open. The real `<select>` stays the field (it shows the value, keeps `.value` and fires the usual `input`/`change` events), so app code doesn't change. Add `data-native` to a `<select>` (or a parent) to keep the browser's menu, or `data-search` to always show the search box. The same file is copied into every app folder (Projects, Tasks, Admin, Sales, Finances, Marketing): keep the copies identical and bump the `?v=` on its `<script>` tag when it changes.
