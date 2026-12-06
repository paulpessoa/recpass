**English** | [Português](README.pt-BR.md)

# RecPass

Tap your phone on an NFC tag and get context-aware, accessible guidance for the REC'n'Play festival in Recife's historic district: where you are, what is full, what to do instead, and a route that avoids cobblestones and stairs for your mobility profile.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8?logo=pwa&logoColor=white)

![RecPass: organizer dashboard on desktop and participant app on mobile](docs/img/hero.png)

**Live demo:** https://recpass.vercel.app · [System design](docs/SYSTEM_DESIGN.md) · [Research, pitch and roadmap](docs/README.md) (in Portuguese)

*The interface is in Brazilian Portuguese.*

Proof of concept built at the **Ideathon P&D Design 2026** (CESAR + Porto Digital), Challenge 4 (Mobility) crossed with Challenge 3 (Accessibility).

## Demo

<p align="center">
  <img src="docs/img/recpass-demo.gif" alt="RecPass demo: NFC check-in, full room with alternatives, heritage guide mode, recommendations, accessible route, agent, profile and organizer dashboard" width="900">
</p>

## About / Problem

During REC'n'Play, mobility information in the Bairro do Recife is scattered, so people lack predictability of time and space: they don't know which streets are blocked, they misjudge walking times between buildings, and they find out a room is full only when they reach the door. For people with disabilities or reduced mobility, that inconvenience becomes a barrier.

The district is a protected heritage site (IPHAN, 1998): façades, street layout and cobblestones can't be changed, so ramps and signs often can't be added. Stairs are on the façade and the accessible entrance is hidden on a side street. GPS also struggles between the old buildings.

RecPass replaces "stone barriers with data bridges": small NFC stickers on street furniture and doors give the phone exact context, with no app install and no GPS. A deterministic engine computes routes, crowding and recommendations, and an AI agent is used only for open-ended conversation. Research details are in [docs/01-pesquisa.md](docs/01-pesquisa.md).

## Features

The participant app is designed for **mobile**; the organizer dashboard for **desktop**.

| | | |
|:---:|:---:|:---:|
| ![NFC tag check-in](docs/img/feat-checkin-nfc.png) | ![Full room and alternatives](docs/img/feat-sala-lotada.png) | ![Heritage guide mode](docs/img/feat-modo-guia.png) |
| **NFC tag check-in**<br>Tap the phone and the page for that floor and room opens. No app, no GPS. | **Full room → alternatives**<br>If it's full, it shows similar activities you can still reach in time. | **Heritage guide mode**<br>The building's story in 30 seconds, read aloud, right at the tag. |
| ![Now: live recommendations](docs/img/feat-agora.png) | ![Route by mobility profile](docs/img/feat-mapa-rota.png) | ![Text and voice agent](docs/img/feat-agente.png) |
| **Now**<br>Recommendations for your profile, with occupancy shown as a "battery". | **Route by mobility profile**<br>Wheelchair, carrying a baby, low vision: avoids cobblestones and steps. | **Text and voice agent**<br>Answers with routes, occupancy and alternatives using the same tools as the app. |
| ![Profile and archetypes](docs/img/feat-perfil.png) | | |
| **Profile and archetypes**<br>A 1-minute quiz (Chico Science, Ariano, Nassau…) or demo accounts. | | |

### Organizer dashboard (desktop)

![Organizer dashboard: heat map, suggestions, venues and live check-ins](docs/img/feat-painel-org.png)

Heat map of the venues, live NFC check-ins, system suggestions and a **Highlight** button that nudges people from a crowded venue to an empty one. Ethical limits: boosting only reorders options that already match at least 50% of a person's profile, nothing is hidden, and boosted suggestions carry a visible 🌿 label ([docs/04-painel-organizacao.md](docs/04-painel-organizacao.md)).

> Screenshots above were taken from the app running locally, with the demo account "Marcos, cadeirante" and the simulation clock at 14:25.

### Screenshots of the deployed site

| Dashboard `/org` | Tag `/t/nerd-terreo` | Map `/mapa` |
|:---:|:---:|:---:|
| <img src="docs/screenshots/org-desktop.png" alt="Organizer dashboard on the deployed site" width="480"> | <img src="docs/screenshots/tag-mobile.png" alt="Tag page on mobile" width="200"> | <img src="docs/screenshots/map-mobile.png" alt="Heat map on mobile" width="200"> |

### Screens

| Route | What it does |
|---|---|
| `/` | Now: recommendations and live schedule with occupancy "batteries"; filters for "only with seats" and "accessible for me" |
| `/t/<id>` | What opens when you tap a tag: you are here, heritage guide, full room → alternatives, stairs → accessible entrance, boarding points, agent |
| `/mapa` | Heat map + route by mobility profile (smooth floor × cobblestones × steps) |
| `/agente` | Chat (text and voice). The floating 🎙️ button opens a "call" with a 3 min per 2 h quota |
| `/perfil` | 7 demo accounts + self-assessment quiz with Pernambuco archetypes (Chico Science, Ariano, Nassau, Paulo Freire, Naná, Clarice); heritage guide on/off |
| `/org` | Organizer dashboard: heat map, highlight empty venues, auto-balance, live check-ins, simulation clock |
| `/tags` | Write, read and clear tags from Chrome on Android (Web NFC), or copy the URL for the NFC Tools app |

Other highlights:

- **No GPS:** position is the last tag read, which saves battery and works between old buildings.
- **Installable PWA:** web manifest + service worker (`public/sw.js`); pages already visited, including tag pages, open offline.
- **Voice at zero cost:** browser Web Speech API (pt-BR) for recognition and synthesis.
- **Feedback survey:** a 📝 button on every screen saves anonymous test feedback to Supabase (`app_feedback`).

## Tech stack

| Layer | Tech | Why |
|---|---|---|
| Framework | Next.js 16 (App Router), React 19, React Compiler | Server routes for the agent/state API and client pages in one deploy on Vercel |
| Language | TypeScript (strict) | The engine, tools and data share typed models between server and browser |
| Styling | Tailwind CSS 4 (`@theme inline` tokens in `globals.css`) | Fast mobile-first UI during a 2-day ideathon |
| Map | Leaflet + react-leaflet, OpenStreetMap tiles | Free tiles, heat circles and route polylines with no API key |
| Routing / crowding / recommendations | Custom deterministic engine (`src/lib/engine.ts`, Dijkstra) | Zero cost, predictable, runs on both server and device |
| AI agent | OpenAI `gpt-4.1-mini` (default) or Google Gemini Flash-Lite, with function calling | Only for open conversation; the model calls engine tools instead of inventing data |
| Shared state / DB | Supabase (Postgres, RLS on, server-only access) | Dashboard ↔ phones state, tag taps and feedback; falls back to in-memory without keys |
| Voice | Web Speech API | Recognition and synthesis in pt-BR without paid services |
| Offline | Service worker + web manifest | The event network saturates at peak times |
| Hardware | NTAG213 NFC stickers, Web NFC (`NDEFReader`) | Each tag stores only `https://<domain>/t/<id>`; meaning lives on the server |

## Architecture & cost model

```mermaid
flowchart LR
  Tag["NFC tag (URL /t/id)"] --> App["Next.js web app (browser, PWA)"]
  App -->|"poll every 3 s"| State["/api/state"]
  Org["Organizer dashboard /org"] -->|"highlights, clock"| State
  State --> DB[("Supabase or in-memory")]
  App -->|"questions"| Agent["/api/agent"]
  Agent -->|"obvious intent"| Rules["Rule-based router"]
  Agent -->|"open conversation"| LLM["OpenAI or Gemini"]
  LLM -->|"tool calls"| Engine["Deterministic engine"]
  Rules --> Engine
  App -->|"offline fallback"| Engine
```

Principle: **algorithm first, AI only for conversation.**

- **No AI (no cost, runs on the device):** routes (Dijkstra weighted by pavement, steps and crowd per profile), occupancy, recommendations and flow distribution, all in `src/lib/engine.ts`.
- **Cheap router:** questions with a clear intent (route, restroom, boarding) are answered by `agent-fallback.ts` without calling a model.
- **AI only for open conversation:** OpenAI `gpt-4.1-mini` (or Gemini Flash-Lite, depending on the configured key), which talks and calls the deterministic tools. Without internet it falls back to the rules.

Detailed component, flow, sequence and data-model diagrams are in [docs/architecture.md](docs/architecture.md) and [docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md).

## Getting started

### Prerequisites

- Node.js (a version supported by Next.js 16) and npm
- Optional: a Supabase project and the [Supabase CLI](https://supabase.com/docs/guides/cli)
- Optional: an OpenAI or Gemini API key
- To write tags: an Android phone with Chrome (Web NFC requires HTTPS, i.e. the deployed app) or the NFC Tools app

### Install and run

```bash
npm install
cp .env.example .env.local   # optional: without keys the agent runs in rules mode and state stays in memory
npm run dev                   # http://localhost:3000
```

### Environment variables

All are optional. Names come from [`.env.example`](.env.example).

| Variable | Used for |
|---|---|
| `OPENAI_API_KEY` | Enables the AI agent with OpenAI (takes precedence over Gemini) |
| `OPENAI_MODEL` | Optional model override; default `gpt-4.1-mini` |
| `GEMINI_API_KEY` | Enables the AI agent with Gemini when there is no OpenAI key |
| `GEMINI_MODEL` | Optional model override; default `gemini-3.8-flash-lite` |
| `SUPABASE_URL` | Supabase project URL; with the service role key, enables persistent shared state |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side Supabase access (tables have RLS on and no public policies) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SECRET_KEY`, `SUPABASE_ACCESS_TOKEN` | Listed in `.env.example`; not read by the app code (the access token is for the Supabase CLI) |

With no AI key, the agent answers in rule mode (free). With no Supabase variables, shared state is kept in server memory.

### Database (Supabase)

```bash
supabase link --project-ref <your-project-ref>
supabase db push
```

Migrations are in `supabase/migrations`.

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint (Next.js core-web-vitals + TypeScript config) |

There is no automated test suite yet. Pre-commit check: `npx tsc --noEmit && npx eslint src && npm run build`.

### NFC tags

NTAG213: each tag stores only `https://<domain>/t/<id>`. The meaning of each id lives in `TAGS` (`src/lib/data.ts`), so it can change without rewriting the tag. Writing, reading and security are covered in [docs/03-tags-nfc.md](docs/03-tags-nfc.md).

## Project structure

```text
src/
  app/                 Next.js App Router pages and API routes
    api/agent/         Agent endpoint: rule router + LLM with tool calling
    api/state/         Shared state (dashboard ↔ phones): GET snapshot, POST actions
    api/feedback/      Validated feedback survey submission
    t/[id]/            Tag landing page (what opens on NFC tap)
    org/  mapa/  agente/  perfil/  tags/   Dashboard, map, chat, profile, tag writer
  components/          UI: AppShell, ActivityCard, Battery, MapView, AgentChat, VoiceCall, ProfileQuiz, FeedbackPrompt
  lib/
    engine.ts          Deterministic engine: festival clock, simulated occupancy, routes, recommendations
    agent-tools.ts     Tool definitions + system prompt for the LLM
    agent-fallback.ts  Rule-based answers (no AI), also used offline in the browser
    llm.ts             OpenAI / Gemini providers, chosen by which key is set
    server-store.ts    Shared state: Supabase or in-memory
    client.ts          Client hooks: polling, localStorage profile, voice quota, Web Speech
    data.ts            Mock data: venues, street graph, schedule, personas, archetypes, tags
public/sw.js           Service worker (offline shell and visited pages)
supabase/migrations/   SQL schema (state tables and feedback)
docs/                  Project documentation (Portuguese), system design and images
```

## Documentation

Architecture & design:

- [Architecture](docs/architecture.md) ([PT](docs/architecture.pt-BR.md)): components, user flows, sequence diagrams, data model, trade-offs
- [Design system](docs/design-system.md) ([PT](docs/design-system.pt-BR.md)): colors, typography, components, accessibility
- [System design](docs/SYSTEM_DESIGN.md): technical overview and production hardening notes

Original project docs (Portuguese):

| Document | Content |
|---|---|
| [Index](docs/README.md) | Overview of all docs |
| [01 — Research](docs/01-pesquisa.md) | Problem, bottlenecks, interviews, proto-personas, CSD matrix |
| [02 — Solution and architecture](docs/02-solucao-e-arquitetura.md) | Concept, screens, algorithms, agent, data |
| [03 — NFC tags](docs/03-tags-nfc.md) | How to write them, placement, security |
| [04 — Organizer dashboard](docs/04-painel-organizacao.md) | Crowd distribution and ethical limits |
| [05 — Costs and business](docs/05-custos-e-negocio.md) | Estimates with and without AI, sponsorship, legacy |
| [06 — Pitch and demo](docs/06-pitch-e-demo.md) | 3 and 5 minute scripts, demo setup, likely questions |
| [07 — Roadmap](docs/07-roadmap.md) | From the ideathon to Demoday and beyond |
| [08 — Inspirations and field validation](docs/08-inspiracoes-e-validacao.md) | References and field walk |
| [09 — Current state and next steps](docs/09-estado-e-proximos-passos.md) | What works, decisions, open items, user test script |
| [References](docs/referencias/README.md) | Research slides and infographic |

## Limitations of the POC

- Schedule, occupancy and coordinates are simulated or approximate.
- Shared state updates by polling every 3 s; Supabase Realtime is the planned next step.
- The voice quota is enforced in the browser; in production it needs to be server-side, per user.
- `/org` and `POST /api/state` are currently unauthenticated, and there are no automated tests or server-side rate limits on AI/feedback calls yet.
- Heritage stories are demo content pending curation.

## Roadmap

From [docs/07-roadmap.md](docs/07-roadmap.md), [docs/09](docs/09-estado-e-proximos-passos.md) and [docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md):

- [ ] Protect `/org` and `POST /api/state` with authentication and add server-side rate limits on AI and feedback calls
- [ ] Real festival schedule and real venue coordinates and entrances
- [ ] Field survey of street surfaces, curb cuts and side ramps with wheelchair users
- [ ] Supabase Realtime instead of polling, server-side voice quota, signed tag URLs (HMAC)
- [ ] AI limits: global spend cap, anonymous per-device quota, AI unlocked by a signed tag pass
- [ ] Bring back sign language (VLibras) loaded in isolation
- [ ] MCP server (`/api/mcp`) exposing the 4 agent tools to Claude, ChatGPT apps and Gemini CLI
- [ ] Real-time traffic blocks (CTTU) and reuse for Carnival, São João and Olinda

## License

No license file has been added yet, so all rights are reserved by default.

## Author

**Paul Pessoa** — Frontend Engineer, Brazil

- GitHub: [@paulpessoa](https://github.com/paulpessoa)
- LinkedIn: [linkedin.com/in/paulmspessoa](https://linkedin.com/in/paulmspessoa)
