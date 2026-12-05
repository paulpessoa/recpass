**English** | [Português](architecture.pt-BR.md)

# RecPass — Architecture

This document describes how RecPass is built, based on the code in `src/`, `public/` and `supabase/`. It complements the original Portuguese doc [02 — Solução e arquitetura](02-solucao-e-arquitetura.md), which also covers the concept and the screens.

Guiding principle: **algorithm first, AI only for conversation.** Routes, occupancy and recommendations come from a deterministic engine (`src/lib/engine.ts`) that runs identically on the server and in the browser. The LLM never produces those numbers; it calls the engine through tools.

## 1. System context and components

```mermaid
flowchart TD
  subgraph Physical["Physical world"]
    Tag["NFC tag NTAG213 (stores only /t/id)"]
  end

  subgraph Browser["Browser (mobile PWA and desktop)"]
    Pages["Pages: /, /t/id, /mapa, /agente, /perfil"]
    OrgUI["Organizer dashboard /org"]
    TagsUI["Tag writer /tags (Web NFC)"]
    ClientLib["client.ts (polling, localStorage, voice quota)"]
    EngineC["engine.ts + data.ts (same code as server)"]
    FallbackC["agent-fallback.ts (offline rules)"]
    Speech["Web Speech API (pt-BR)"]
    SW["Service worker sw.js (offline cache)"]
    Map["Leaflet map"]
  end

  subgraph Server["Next.js server (Vercel)"]
    StateAPI["/api/state"]
    AgentAPI["/api/agent"]
    FeedbackAPI["/api/feedback"]
    Store["server-store.ts"]
    Tools["agent-tools.ts (4 tools)"]
    FallbackS["agent-fallback.ts (rule router)"]
    LLMLib["llm.ts (provider by key)"]
    EngineS["engine.ts + data.ts"]
  end

  subgraph External["External services"]
    SB[("Supabase Postgres (RLS on)")]
    Mem[("In-memory state (no Supabase keys)")]
    OpenAI["OpenAI gpt-4.1-mini"]
    Gemini["Gemini Flash-Lite"]
    OSM["OpenStreetMap tiles"]
  end

  Tag -->|"phone opens URL"| Pages
  TagsUI -->|"writes URL"| Tag
  Pages --> ClientLib
  OrgUI --> ClientLib
  ClientLib -->|"GET every 3 s, POST actions"| StateAPI
  ClientLib -->|"chat"| AgentAPI
  Pages -->|"feedback form"| FeedbackAPI
  Pages --> EngineC
  ClientLib -->|"if /api/agent fails"| FallbackC
  FallbackC --> EngineC
  Pages --> Speech
  Pages --> Map
  Map --> OSM
  SW -.->|"caches pages and static assets"| Pages

  StateAPI --> Store
  FeedbackAPI --> Store
  AgentAPI --> Store
  AgentAPI --> FallbackS
  AgentAPI --> LLMLib
  LLMLib --> OpenAI
  LLMLib --> Gemini
  LLMLib --> Tools
  Tools --> EngineS
  FallbackS --> EngineS
  Store --> SB
  Store --> Mem
```

| Component | File(s) | Responsibility |
|---|---|---|
| Tag landing | `src/app/t/[id]/TagLanding.tsx` | Registers location and a tap, shows "you are here", heritage story, full-room alternatives, stair warnings, boarding points, embedded agent |
| Engine | `src/lib/engine.ts` | Festival clock, simulated occupancy, Dijkstra routing by mobility profile, recommendation scoring, dashboard steering effects |
| Mock data | `src/lib/data.ts`, `heritage.ts`, `quiz.ts` | Venues, junctions and street edges with surface type, schedule, personas, archetypes, tag registry, heritage stories, quiz scoring |
| Shared state | `src/lib/server-store.ts`, `src/app/api/state/route.ts` | Reducer-style actions (`tap`, `boost`, `unboost`, `auto`, `clock`, `nudge`, `reset`) over Supabase or memory |
| Agent | `src/app/api/agent/route.ts`, `llm.ts`, `agent-tools.ts`, `agent-fallback.ts` | Cheap rule router, LLM tool loop (max 5 rounds), fallback on error |
| Client runtime | `src/lib/client.ts` | `useSyncExternalStore` hooks for shared state, profile/location/guide/voice quota in `localStorage`, speech helpers, `askAgent` with offline fallback |
| Feedback | `src/app/api/feedback/route.ts`, `FeedbackPrompt.tsx` | Validates and truncates input, then inserts into `app_feedback` |
| PWA | `src/app/manifest.ts`, `public/sw.js`, `src/app/layout.tsx` | Installable app; network-first for pages, cache-first for static assets; SW registered outside React and disabled on localhost |

There is **no authentication**: the profile lives in `localStorage` and a tag identifies *where*, never *who* (decision recorded in [docs/09](09-estado-e-proximos-passos.md)).

## 2. Main user flows

### 2.1 Tapping an NFC tag

```mermaid
flowchart TD
  A["Participant taps phone on tag"] --> B["OS opens https://domain/t/id"]
  B --> C{"Tag id exists in TAGS?"}
  C -->|"no"| D["404 page"]
  C -->|"yes"| E["TagLanding mounts"]
  E --> F["Save location in localStorage (no GPS)"]
  E --> G["POST /api/state action tap"]
  E --> H["Vibrate phone"]
  F --> I{"Tag kind"}
  I -->|"escadaria (stairs)"| J["Warning: entrance has steps + where the accessible entrance is"]
  I -->|"hub (boarding)"| K["Compare boarding points by crowding and walking time"]
  I -->|"entrada or sala"| L["Current activity for this floor + occupancy battery"]
  L --> M{"Full or last seats?"}
  M -->|"yes"| N["Show up to 3 reachable alternatives from here"]
  M -->|"no"| O["Show activity and next steps"]
  E --> P{"Guide mode on and story exists?"}
  P -->|"yes"| Q["Heritage story card with 30 s audio"]
  E --> R["Embedded agent greeting adapted to profile"]
```

### 2.2 Building a profile and getting recommendations

```mermaid
flowchart TD
  A["Open /perfil?quiz=1 or the agent"] --> B{"Has profile?"}
  B -->|"no"| C["ProfileQuiz: 5 steps, no AI"]
  C --> C1["1. Mobility (multiple choice)"]
  C1 --> C2["2. Vibes"]
  C2 --> C3["3. Favourite place"]
  C3 --> C4["4. Topics"]
  C4 --> C5["5. Needs and name"]
  C5 --> D["scoreArchetype picks one of 6 Pernambuco archetypes"]
  B -->|"demo account"| E["profileFromPersona"]
  D --> F["Profile saved in localStorage"]
  E --> F
  F --> G["recommend(): filter ended, full, inaccessible, unreachable"]
  G --> H["Score: relevance 55%, vacancy 15%, proximity 15%, urgency 15% + accessibility bonuses"]
  H --> I["Optional boost from organizer (only if relevance at least 0.5)"]
  I --> J["Top activities with reasons, ETA and seats"]
  J --> K["See route on /mapa or ask the agent"]
```

### 2.3 Asking the agent

```mermaid
flowchart TD
  A["User sends text or voice"] --> B["askAgent POST /api/agent"]
  B -->|"network error"| Z["Browser runs agent-fallback with local engine (mode offline)"]
  B --> C["Server reads shared state"]
  C --> D["fallbackReply on last message"]
  D --> E{"AI key configured?"}
  E -->|"no"| F["Return rule answer (mode regras, reason sem-chave)"]
  E -->|"yes"| G{"Confident intent and conversation has at most 2 messages?"}
  G -->|"yes"| H["Return rule answer (mode regras, reason intencao-clara)"]
  G -->|"no"| I["LLM with system prompt + last 12 messages + 4 tools"]
  I --> J{"Tool calls?"}
  J -->|"yes"| K["runTool on engine, append results"]
  K --> L{"Rounds less than 5?"}
  L -->|"yes"| I
  L -->|"no"| M["Fall back to rule answer"]
  J -->|"no"| N["Return AI text + activity and route cards (mode ia)"]
  I -->|"error"| M
```

### 2.4 Organizer redistributing the crowd

```mermaid
flowchart LR
  A["Organizer opens /org"] --> B["Heat per venue from engine"]
  B --> C{"Venue at 80% or more?"}
  C -->|"yes"| D["Suggest a venue below 55% with similar activity starting within 90 min"]
  D --> E["Click Highlight"]
  E --> F["POST /api/state action boost"]
  F --> G[("venue_boosts")]
  G --> H["Phones poll /api/state"]
  H --> I["Boosted venue fills gradually over 90 s in the simulation"]
  H --> J["Matching recommendations get a score bonus and the 🌿 label"]
  A --> K["Auto-balance toggle"]
  K --> L["Crowded venues lose score, empty ones gain"]
```

## 3. Sequence diagrams

### 3.1 Agent call with tool use

```mermaid
sequenceDiagram
  autonumber
  actor U as Participant
  participant C as AgentChat or VoiceCall
  participant A as /api/agent
  participant S as server-store
  participant R as agent-fallback
  participant L as LLM (OpenAI or Gemini)
  participant T as agent-tools + engine

  U->>C: "The room is full, what now?"
  C->>A: POST messages, profile, venueId, voice flag
  A->>S: getState()
  S-->>A: clock, boosts, autoBalance, taps
  A->>R: fallbackReply(last message)
  R-->>A: text, cards, confident=false
  A->>L: system prompt + history (last 12) + tool definitions
  L-->>A: tool call recomendar_atividades
  A->>T: runTool(recomendar_atividades)
  T-->>A: JSON with titles, occupancy, minutes on foot, reasons
  Note over A,T: Activity cards are collected while tools run
  A->>L: tool result
  L-->>A: tool call calcular_rota
  A->>T: runTool(calcular_rota)
  T-->>A: JSON with steps, detours, warnings
  A->>L: tool result
  L-->>A: final text (no more tool calls)
  A-->>C: text, deduplicated cards, mode ia, model
  alt voice call
    C->>U: speechSynthesis reads the answer, then listens again
  else text chat
    C->>U: message with activity and route cards
  end
```

If the provider throws or the loop hits 5 rounds, the endpoint returns the rule-based answer with a `reason`. If the request itself fails (offline), `askAgent` in `client.ts` runs the same fallback in the browser with the last known state.

### 3.2 Tag tap reaching the organizer dashboard

```mermaid
sequenceDiagram
  autonumber
  actor P as Participant phone
  participant TL as TagLanding
  participant API as /api/state
  participant ST as server-store
  participant DB as Supabase
  participant ORG as /org dashboard

  P->>TL: open /t/paco-frevo
  TL->>TL: save location in localStorage
  TL->>API: POST type tap, tag, who
  API->>ST: applyAction(tap)
  alt Supabase configured
    ST->>DB: insert into tag_taps
    ST->>DB: read settings, boosts, last 200 taps
    DB-->>ST: rows
  else no keys or DB error
    ST->>ST: prepend tap in memory (max 200)
  end
  ST-->>API: SharedState
  API-->>TL: state + serverNow
  loop every 3 s
    ORG->>API: GET /api/state
    API-->>ORG: state with new tap
  end
  ORG->>ORG: live check-ins and taps in last 15 min
```

## 4. Data model

### 4.1 Database (Supabase migrations)

Tables from `supabase/migrations/`. All have RLS enabled and **no policies**, so only the server (service role) can read or write. `venue_id` and `tag_id` refer to ids defined in code (`VENUES`, `TAGS` in `src/lib/data.ts`), not to database tables.

```mermaid
erDiagram
  FESTIVAL_SETTINGS {
    smallint id PK "always 1 (single row)"
    real clock_fixed_min "simulation clock in minutes, default 865 = 14:25"
    timestamptz clock_set_at
    boolean auto_balance
    integer nudges
  }
  VENUE_BOOSTS {
    text venue_id PK "id from VENUES in code"
    real level "0 to 1"
    timestamptz since
  }
  TAG_TAPS {
    bigint id PK
    text tag_id "id from TAGS in code"
    text who "optional profile name"
    timestamptz created_at
  }
  APP_FEEDBACK {
    bigint id PK
    timestamptz created_at
    smallint rating "1 to 5, required"
    smallint recommend "0 to 10 (NPS)"
    text would_use "sim, talvez, nao"
    text_array liked
    text missing
    text area
    text role
    text name
    text contact
    boolean can_contact
    jsonb context "path, tag, profile, time used"
  }
```

### 4.2 Domain model (TypeScript, `src/lib/data.ts` and `engine.ts`)

```mermaid
erDiagram
  VENUE ||--o{ ACTIVITY : hosts
  VENUE ||--o{ TAG_POINT : "has tags"
  VENUE ||--o{ EDGE : "connected by"
  JUNCTION ||--o{ EDGE : "connected by"
  ARCHETYPE ||--o{ PERSONA : "describes"
  ARCHETYPE ||--o{ PROFILE : "assigned to"
  VENUE {
    string id PK
    string kind "polo, hub, palco"
    boolean accessible
    boolean elevator
    string mainEntrance "nivel, rampa, escada"
    string universalAccess
    number baseCrowd "0 to 1"
  }
  ACTIVITY {
    string id PK
    string venueId FK
    number floor
    string start "HH:MM"
    number durationMin
    number capacity
    number popularity
    string track
    boolean libras
    boolean audiodescricao
    boolean legenda
  }
  EDGE {
    string a FK
    string b FK
    string street
    string surface "asfalto, paralelepipedo, calcada_estreita, escadaria"
    boolean narrow
  }
  JUNCTION {
    string id PK
    number lat
    number lng
  }
  TAG_POINT {
    string id PK
    string venueId FK
    string kind "entrada, sala, escadaria, hub, encontro"
    number floor
  }
  ARCHETYPE {
    string id PK
    string figure
    string color
  }
  PERSONA {
    string id PK
    string mobility
    string archetypeId FK
  }
  PROFILE {
    string name
    string mobilities "list, multiple choice"
    string archetypeId FK
    string interests
    string needs
  }
```

`SharedState` (clock, boosts, autoBalance, taps, nudges) is the in-memory shape of the four database tables minus feedback.

## 5. State machines

### 5.1 Activity occupancy status (`fillStatus` in `engine.ts`)

```mermaid
stateDiagram-v2
  [*] --> EmBreve : more than 50 min before start
  EmBreve --> Vagas : 50 min before start
  Vagas --> Enchendo : fill reaches 60
  Enchendo --> UltimasVagas : fill reaches 85
  UltimasVagas --> Lotado : fill reaches 99
  Lotado --> UltimasVagas : auto-balance lowers fill
  Enchendo --> Vagas : fill drops below 60
  Vagas --> Encerrada : end time
  Enchendo --> Encerrada : end time
  UltimasVagas --> Encerrada : end time
  Lotado --> Encerrada : end time
  Encerrada --> [*]
```

`Lotado` activities are excluded from recommendations; `Lotado` or `UltimasVagas` on a tag page triggers the alternatives section.

### 5.2 Voice call (`VoiceCall.tsx`)

```mermaid
stateDiagram-v2
  [*] --> Closed
  Closed --> NoMinutes : start with quota used up
  NoMinutes --> Closed : close
  Closed --> Speaking : start (greeting)
  Speaking --> Listening : speech ends
  Listening --> Listening : silence, restart recognition
  Listening --> Thinking : transcript received
  Thinking --> Speaking : agent reply
  Speaking --> Closed : user ends or budget reached
  Listening --> Closed : user ends or budget reached
  Thinking --> Closed : user ends or budget reached
```

Usage is stored in `localStorage` (`recpass:voice-usage`) as a sliding window of 3 minutes per 2 hours.

## 6. Key technical decisions and trade-offs

- **Deterministic engine shared by server and browser.** `engine.ts` and `data.ts` have no server-only dependencies, so the same code powers screens, the LLM tools and the offline fallback. Trade-off: all mock data ships to the client bundle, and logic changes must stay compatible in both environments.
- **LLM as a tool caller, never a source of truth.** The system prompt in `agent-tools.ts` forbids inventing activities, seats or routes and requires checking amenities via `status_local`. Trade-off: about 6.5k input tokens per answer (estimate in [doc 05](05-custos-e-negocio.md)) and up to 5 tool rounds of latency.
- **Cheap rule router before the LLM.** `agent-fallback.ts` uses regex intent detection for leaving, amenities and routes, answering at zero cost when the intent is clear at the start of a conversation. Trade-off: regex is brittle for phrasing it doesn't anticipate; later turns always go to the LLM when a key exists.
- **Provider chosen by environment key.** `llm.ts` picks OpenAI if `OPENAI_API_KEY` is set, otherwise Gemini, otherwise rules. This allowed switching from Gemini to OpenAI during the ideathon when Gemini billing failed ([doc 09](09-estado-e-proximos-passos.md)) without code changes. Trade-off: two tool-loop implementations to maintain.
- **Dijkstra with profile-weighted costs.** Each street edge has a surface; cost = distance / speed × surface factor × (1 + crowd weight × crowd²). Stairs are `Infinity` for wheelchair users, so they are never routed through steps. Multiple mobilities combine by taking the slowest speed and the worst factor. Trade-off: the O(n²) node selection is fine for a few dozen nodes but would need a priority queue for a real city graph; surfaces are hand-entered.
- **Polling instead of realtime.** `client.ts` polls `/api/state` every 3 s through a single shared subscription (`useSyncExternalStore`). Simple and works on Vercel serverless; trade-off is latency and request volume. Supabase Realtime is the planned replacement.
- **Supabase with in-memory fallback.** `server-store.ts` degrades to `globalThis` memory if keys are missing or a query fails, so the demo never breaks. Trade-off: on serverless, memory isn't shared across instances, so state can diverge silently. Feedback inserts deliberately throw instead of falling back, to avoid losing survey data.
- **Server-only database access.** RLS is on with no policies; the browser never talks to Supabase directly. Trade-off: every read goes through the Next.js API.
- **No login, profile on device.** Privacy by design: tags carry only a location id, and IP is explicitly not used to identify people. Trade-off: no cross-device sync and quotas enforced only client-side.
- **Tag stores only an id.** Meaning lives in `TAGS`, so a tag can be re-purposed without rewriting it. Trade-off: unsigned URLs can be opened or forged by anyone; signed URLs (HMAC) are on the roadmap.
- **Hydration safety.** Time-dependent UI renders only after `useMounted()`; `useEffect` bodies always use braces after a production bug where `scrollIntoView` returned a Promise treated as a cleanup function. `deploymentId` in `next.config.ts` forces a full reload when a tab survives a deploy.
- **Service worker outside React.** Registered by an inline script in `layout.tsx` and unregistered on localhost so dev never serves stale chunks.
