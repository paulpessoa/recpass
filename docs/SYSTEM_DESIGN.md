# System design: RecPass

Describes what the code in this repository does. It is a proof of concept.

## Problem and user

An attendee walking around a festival spread over several buildings in a historic district needs to know where they are, what is happening nearby, whether a session is full and which way is passable for their mobility needs. GPS is not used: position comes from the last NFC tag read. An organizer needs to see which venues are crowded and steer attention to emptier ones.

## End to end flow

```mermaid
flowchart LR
  Tag[NFC tag NTAG213<br/>URL /t/id] --> App[Next.js web app<br/>in the browser]
  Org[Organizer /org] --> State["/api/state"]
  App -->|poll every 3 s| State
  State -->|service role| SB[(Supabase)]
  State -.->|no config or error| Mem[(Server memory)]
  App -->|chat| Agent["/api/agent"]
  Agent --> Router[Rule router]
  Agent -->|open questions| LLM[OpenAI or Gemini]
  LLM -->|function calls| Engine[Deterministic engine]
  Router --> Engine
  App --> Engine
  App -->|survey| Feedback["/api/feedback"]
  Feedback --> SB
```

One action, step by step (reading a tag):

1. The tag opens `/t/<id>` in the browser.
2. `src/app/t/[id]/TagLanding.tsx` stores the location locally and posts a `tap` action to `/api/state`, with the profile name if a profile exists.
3. `src/lib/server-store.ts` inserts the tap (Supabase or memory) and returns the shared state.
4. The browser runs `src/lib/engine.ts` over that state to show occupancy, the current session, alternatives and routes.
5. The organizer dashboard picks the tap up on its next poll.

## Data

Schedule, venues, street graph, demo accounts, archetypes and tags are static mocks in `src/lib/data.ts`; building stories are in `src/lib/heritage.ts`.

| Table | Content |
|---|---|
| `festival_settings` | Single row: simulation clock, auto-balance flag, nudge counter |
| `venue_boosts` | Highlight level per venue |
| `tag_taps` | Tag id, optional `who`, timestamp |
| `app_feedback` | Rating, NPS, free text, optional name and contact with a consent flag, context |

Row level security is enabled on all four with no policies, so the anon key can neither read nor write. Only the server, with the service role key, accesses them. Migrations are in `supabase/migrations/`.

The user profile stays in the browser (`localStorage`).

## Decisions

| Decision | Rejected alternative | Why | Cost accepted |
|---|---|---|---|
| NFC tag with only a URL | GPS or a native app | Works in a browser, no install; meaning can change without rewriting tags | Position is only as fresh as the last tap; anyone can type the URL |
| Deterministic engine decides routes and recommendations | Letting the model answer freely | Predictable, testable, no cost, the model cannot make up seats or routes | Rules and weights are maintained by hand |
| Rule router before the model | Every message to the model | Saves calls on obvious intents | Only the first turns with a confident match skip the model |
| Provider chosen by which key exists (OpenAI, then Gemini, then rules) | Single provider | Keeps the app working when a provider or key is missing | Two tool-calling loops to maintain (`src/lib/llm.ts`) |
| Polling every 3 s | Supabase Realtime | Simple, works with the in-memory fallback | Constant requests per open tab |
| Fall back to memory when Supabase fails | Returning an error | The demo keeps running | On serverless hosting memory is per instance and is lost; failures are only logged. Feedback is the exception and returns an error |
| Service role only, no client access to the database | Client queries with RLS policies | Smaller surface on the database | All authorization has to live in the API routes, which do not have it yet |

## Paradigms and patterns

| Style | Where |
|---|---|
| Declarative UI | `src/app/`, `src/components/` |
| Functional, pure functions over a state value | `src/lib/engine.ts`, `src/lib/quiz.ts` |
| Command-style discriminated union (`StateAction`) | `src/lib/server-store.ts` |
| Function calling with a fixed tool set | `src/lib/agent-tools.ts`, `src/lib/llm.ts` |
| External store subscribed by React | `src/lib/client.ts` |
| Events: service worker caching | `public/sw.js` |

## Security

- Secrets are read from environment variables on the server only. `.env*` is ignored except `.env.example`.
- `/api/feedback` validates and truncates every field.
- Weak points:
  - There is no login. `/org` is public and `POST /api/state` accepts any action, including `reset` (deletes highlights and taps) and clock changes.
  - `/api/state` does not validate its body.
  - `/api/agent` and `/api/feedback` have no server-side rate limit, so a configured model key can be consumed by anyone. The 3 min voice quota lives in the browser.
  - A tap carries the profile name when there is one, and the public dashboard and `GET /api/state` expose it.

## Operation and cost

Hosted on Vercel; database on Supabase. `next.config.ts` sets `deploymentId` so that a tab left open across a deploy reloads fully. Errors are shown by `src/app/error.tsx` and `src/app/global-error.tsx` and logged on the server. There is no monitoring or alerting. Running cost depends on model usage; estimates are in `docs/05-custos-e-negocio.md` (in Portuguese) and were not measured.

## Limits and scale

With ten times more use, in likely order: polling load on `/api/state` (each request reads three tables), model spend without a server-side cap, and the 200 most recent taps window used by the dashboard. The `nudge` counter is a read followed by a write and can lose increments under concurrency. There are no automated tests.

## Next milestones

| Milestone | User value | Done when |
|---|---|---|
| Authentication for organizer actions | The panel cannot be reset by a visitor | `POST /api/state` rejects organizer actions without a credential |
| Server-side AI and feedback limits | The agent stays available and cost bounded | Over the limit, the agent answers in rules mode |
| Anonymous taps | No names on a public dashboard | `who` is removed or replaced by a non-identifying value |
| Tests for the engine | Routes and recommendations do not regress | Route and recommendation cases run in CI |
| Real schedule and pavement data | Advice matches the street | Mocks in `data.ts` replaced by surveyed data |
| Realtime updates | Faster dashboard, fewer requests | Polling removed |
