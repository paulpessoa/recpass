# RecPass: proof of concept for the P&D Ideathon at REC'n'Play

English · [Português](README.pt-BR.md)

Context check-in with **NFC tags** plus a mobility and accessibility agent for Bairro do Recife, the historic district that hosts the REC'n'Play festival. It is meant for festival attendees (phone) and the organizing team (desktop).

Live: https://recpass.vercel.app · [System design](docs/SYSTEM_DESIGN.md) · [Research, pitch and roadmap](docs/README.md) (in Portuguese)

The interface is in Brazilian Portuguese.

![RecPass: organizer dashboard on desktop and attendee app on mobile](docs/img/hero.png)

## Demo

<p align="center">
  <img src="docs/img/recpass-demo.gif" alt="RecPass demo: NFC tag check-in, full room with alternatives, guide mode, recommendations, accessible route, agent, profile and organizer dashboard" width="900">
</p>

## Main features

The attendee app is designed for **mobile**; the organizer dashboard for **desktop**.

| | | |
|:---:|:---:|:---:|
| ![NFC tag check-in](docs/img/feat-checkin-nfc.png) | ![Full room and alternatives](docs/img/feat-sala-lotada.png) | ![Heritage guide mode](docs/img/feat-modo-guia.png) |
| **NFC tag check-in**<br>Tap the phone and the page for that floor and room opens. No app, no GPS. | **Full room, alternatives**<br>If a session is full, it shows similar ones you can still reach in time. | **Heritage guide mode**<br>The story of the building in 30 s, with audio, on the tag page itself. |
| ![Live recommendations](docs/img/feat-agora.png) | ![Route by mobility profile](docs/img/feat-mapa-rota.png) | ![Text and voice agent](docs/img/feat-agente.png) |
| **Now**<br>Recommendations for your profile, with occupancy drawn as a "battery". | **Route by mobility profile**<br>Wheelchair, small child, low vision: avoids cobblestones and steps. | **Text and voice agent**<br>Answers with routes, occupancy and alternatives using the same tools as the app. |
| ![Profile and archetypes](docs/img/feat-perfil.png) | | |
| **Profile and archetypes**<br>One-minute quiz (Chico Science, Ariano, Nassau and others) or demo accounts. | | |

### Organizer dashboard (desktop)

![Organizer dashboard: heat map, suggestions, venues and live check-ins](docs/img/feat-painel-org.png)

Venue heat map, live NFC check-ins, system suggestions and a **highlight** button that moves audience from a crowded venue to an empty one.

> The images above were generated from the app running locally, with the demo account "Marcos, wheelchair user" and the simulation clock at 14:25.

### Screenshots of the deployed site

| Dashboard `/org` | Tag `/t/nerd-terreo` | Map `/mapa` |
|:---:|:---:|:---:|
| <img src="docs/screenshots/org-desktop.png" alt="Organizer dashboard on the deployed site" width="480"> | <img src="docs/screenshots/tag-mobile.png" alt="Tag page on mobile" width="200"> | <img src="docs/screenshots/map-mobile.png" alt="Heat map on mobile" width="200"> |

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Leaflet, OpenAI and Google GenAI SDKs, Supabase (optional), PWA, hosted on Vercel.

## Running locally

```bash
npm install
cp .env.example .env.local   # optional: OPENAI_API_KEY (or GEMINI_API_KEY) and SUPABASE_* (without them: rules mode + in-memory state)
npm run dev                   # http://localhost:3000
```

## Screens

| Route | What it does |
|---|---|
| `/` | Now: recommendations and live schedule with occupancy as a "battery" |
| `/t/<id>` | What opens when the phone touches a tag: you are here, heritage guide, full room and alternatives, agent |
| `/mapa` | Heat map and route by mobility profile (smooth pavement, cobblestone, steps) |
| `/agente` | Chat (text and voice). The floating microphone button opens a "call" with a quota of 3 min every 2 h |
| `/perfil` | 7 demo accounts and the self-assessment quiz (Chico Science, Ariano, Nassau, Paulo Freire, Naná, Clarice) |
| `/org` | Organizer dashboard: heat map, highlight empty venues, auto-balance, live check-ins, simulation clock |
| `/tags` | Write and read tags with Chrome on Android (Web NFC) or copy the URL to the NFC Tools app |

## Cost architecture

- **No AI (no cost, runs on the device):** routes (Dijkstra weighted by pavement, steps and crowd per profile), occupancy, recommendations and flow distribution, all in `src/lib/engine.ts`.
- **Cheap router:** questions with a clear intent (route, restroom, boarding) are answered by `agent-fallback.ts` without calling a model.
- **AI only for open conversation:** OpenAI `gpt-4.1-mini` (or Gemini Flash-Lite, depending on the configured key), which talks and calls the deterministic tools. Without internet it falls back to the rules.

## Supabase

```bash
supabase link --project-ref <recpass-project-ref>
supabase db push
```

## Tags

NTAG213: each tag stores only `https://<domain>/t/<id>`. The meaning of each id lives in `TAGS` (`src/lib/data.ts`).

## Proof of concept limitations

- Schedule, occupancy and coordinates are simulated or approximate.
- Shared state uses Supabase when `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are set (migrations in `supabase/migrations`). Without them it stays in memory. Updates come from polling every 3 s; the next step is Realtime.
- The voice quota is enforced in the browser. In production it has to be enforced on the server, per user.

## Status and next steps

This is a proof of concept with no automated tests. Before opening it to the public it still needs: protection for `/org` and `POST /api/state` (currently unauthenticated), server-side limits on AI and feedback calls, Realtime instead of polling, and real schedule and pavement data. See [docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md) and [docs/07-roadmap.md](docs/07-roadmap.md).
