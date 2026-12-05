**English** | [Português](design-system.pt-BR.md)

# RecPass — Design system

RecPass has no separate component library: the design system lives in Tailwind CSS 4 utilities, a handful of CSS variables in `src/app/globals.css`, and a few shared React components in `src/components/`. This document extracts what the code actually uses so it can be reused consistently.

Two surfaces, two moods:

- **Participant app** (mobile, `max-w-md`): light, warm off-white background, navy header, orange accents.
- **Organizer dashboard** `/org` (desktop): dark navy "control room" with translucent white cards.

## 1. Color tokens

### 1.1 Core tokens (`globals.css`)

Declared as CSS variables in `:root` and exposed to Tailwind through `@theme inline` (so `bg-brand`, `text-muted`, etc. are available).

| Token | Hex | Tailwind name | Usage |
|---|---|---|---|
| `--background` | `#f6f3ee` | `background` | Page background (warm off-white); also the PWA `background_color` |
| `--foreground` | `#1b1f2a` | `foreground` | Body text |
| `--brand` | `#123b8c` | `brand` | Primary: header, primary buttons, selected chips, user chat bubbles, active nav item, map "you are here"; also `theme_color` |
| `--brand-2` | `#f26b1d` | `brand-2` | Accent: logo badge "R", voice call button, chat send button, NFC pulse icon |
| `--card` | `#ffffff` | `card` | Cards, chat bubbles, inputs |
| `--muted` | `#6b7280` | `muted` | Secondary text |

Note: most components write the hex directly (`bg-[#123b8c]`, `bg-[#f26b1d]`) instead of the token names. `#123b8c` appears 32 times and `#f26b1d` 16 times in `src/`. Migrating to `bg-brand` / `bg-brand-2` would be a safe refactor.

### 1.2 Occupancy status (`fillStatus` in `src/lib/engine.ts`)

Used by the `Battery` component, labels and the map.

| Status key | Label (pt-BR) | Hex | Rule |
|---|---|---|---|
| `livre` | Vagas | `#16A34A` | fill below 60% |
| `enchendo` | Enchendo | `#CA8A04` | fill 60–84% |
| `ultimas` | Últimas vagas | `#EA580C` | fill 85–98% |
| `lotado` | Lotado | `#DC2626` | fill 99% or more |
| `breve` | Em breve | `#60A5FA` | more than 50 min before start |
| `encerrada` | Encerrada | `#9CA3AF` | after the end time |

### 1.3 Venue heat (`heatColor`)

Same scale as status, applied to map circles and dashboard bars: `#16A34A` (below 45) → `#CA8A04` (45+) → `#EA580C` (65+) → `#DC2626` (85+).

### 1.4 Route surfaces (`MapView.tsx`, `RouteSummary.tsx`)

Color is paired with a dash pattern on the map, so the surface type isn't conveyed by color alone.

| Surface | Label | Hex | Map line |
|---|---|---|---|
| `asfalto` | piso liso | `#2563EB` | solid |
| `paralelepipedo` | paralelepípedo | `#EA580C` | dashed `6 6` |
| `calcada_estreita` | calçada estreita | `#CA8A04` | dotted `2 6` |
| `escadaria` | degraus | `#DC2626` | dotted `1 5` |

Map marker strokes: `#123b8c` (current location), `#059669` (boosted venue), `#1f2937` (default); boarding hubs are filled white.

### 1.5 Archetype colors (`ARCHETYPES` in `src/lib/data.ts`)

| Archetype | Figure | Hex |
|---|---|---|
| Disruptivo | Chico Science | `#E4572E` |
| Guardião das Raízes | Ariano Suassuna | `#B5651D` |
| Visionário Urbano | Maurício de Nassau | `#1F4E9C` |
| Curioso Aprendiz | Paulo Freire | `#2A9D8F` |
| Experimental | Naná Vasconcelos | `#7B2CBF` |
| Introspectiva | Clarice Lispector | `#3D5A80` |

### 1.6 Surface-specific colors

| Context | Colors | Where |
|---|---|---|
| Organizer dashboard | `#0f1729` background, `bg-white/5` cards with `ring-white/10`, text at `white/50`–`white/60` | `src/app/org/page.tsx` |
| Voice call overlay | gradient `#0b1f4d` → `#123b8c`; phase colors listening `#22c55e`, thinking `#f26b1d`, speaking `#60a5fa` | `VoiceCall.tsx` |
| Heritage guide card | `#2b2118` (dark brown) with `amber-50` text and `amber-400` play button | `TagLanding.tsx` |
| Global error page | `#f6f3ee` background, `#14213d` text, `#4a5568` secondary, `#e5e7eb` buttons | `global-error.tsx` (inline styles, no Tailwind) |

### 1.7 Semantic tints (Tailwind palette)

| Meaning | Classes | Examples |
|---|---|---|
| Accessibility features | `bg-indigo-50 text-indigo-700` | Libras, audio description, captions badges |
| Accessible / positive | `bg-emerald-50 text-emerald-700/800` | Elevator, ramp, "we avoided…", 🌿 balanced suggestion |
| Caution | `bg-amber-50 text-amber-700/900`, `border-amber-400` | Side entrance, route warnings, stairs tag |
| Blocked / error | `bg-red-50 text-red-700/800` | No elevator, building without accessibility, no route |
| Info | `bg-sky-50 text-sky-900 ring-sky-200` | Tag notes (e.g. "elevator to the right") |

## 2. Typography

- **Fonts:** Geist Sans (`--font-geist-sans`) for everything and Geist Mono (`--font-geist-mono`) for clocks and times, loaded with `next/font/google` in `layout.tsx`. Fallback: `system-ui, sans-serif`. `antialiased` on `<html>`.
- **Scale in use** (counts across `src/`):

| Class | Size | Typical use |
|---|---|---|
| `text-[9px]`, `text-[10px]` | 9–10 px | Captions under icons, nav labels, metadata under bubbles |
| `text-[11px]` | 11 px | Badges, bottom nav, fine print |
| `text-xs` (62×) | 12 px | Secondary info, chips, buttons in cards |
| `text-sm` (73×) | 14 px | Body text, chat, card details |
| `text-base` | 16 px | Voice call answer |
| `text-lg` | 18 px | Section titles, ETA numbers |
| `text-xl` / `text-2xl` | 20–24 px | Page titles, tag title, dashboard KPIs |
| `text-4xl` / `text-5xl` | 36–48 px | Emoji illustrations (voice phase, thank-you screen) |

- **Weights:** `font-semibold` for card titles and buttons, `font-bold` for headings and primary CTAs, `font-black` for the "R" logo mark. `leading-snug`/`leading-tight` on titles.
- **Labels:** `uppercase tracking-wide`/`tracking-widest` for small eyebrow labels ("Check-in de contexto", "Modo guia").

## 3. Spacing, radius, shadows

- **Spacing:** Tailwind default 4 px scale. Cards use `p-4` (sometimes `p-5`), stacks use `space-y-3`, page padding `px-4 pt-4 pb-24` (bottom padding clears the fixed nav).
- **Radius:**
  - `rounded-full` (most common): buttons, chips, badges, inputs, floating action buttons.
  - `rounded-2xl`: cards, chat bubbles, map container (16 px inline).
  - `rounded-xl`: quiz options, small stat boxes.
  - `rounded-3xl` / `rounded-t-3xl`: bottom sheet modal (feedback).
- **Elevation:** cards use `shadow-sm` + `ring-1 ring-black/5` (hairline border). Floating buttons use `shadow-lg` (voice button adds `shadow-orange-900/30`). Modal uses `shadow-xl` over a `bg-black/50` scrim. Sticky header uses `shadow`; bottom nav uses `bg-white/95 backdrop-blur`.
- **Z-index layers:** header and bottom nav `z-[1000]` (above Leaflet panes), floating buttons `z-[1001]`, overlays (voice call, feedback) `z-[2000]`.

## 4. Layout and breakpoints

- **Mobile-first.** The participant app is a centered column `mx-auto max-w-md` with a sticky header and fixed 4-item bottom navigation. Floating buttons are positioned relative to that column and shift slightly at `sm:`.
- **Breakpoints used:** Tailwind defaults only. `sm:` (feedback modal becomes centered instead of bottom sheet; floating button offsets), `md:` (dashboard KPIs go from 2 to 4 columns), `lg:` (dashboard switches to a 2-column `1.3fr / 1fr` grid with more padding).
- `/tags` uses `max-w-2xl`; `/org` uses the full width.

## 5. Dark mode

There is **no theme switch**: `:root` sets `color-scheme: light` and no `dark:` variants are used. Dark surfaces are fixed per context (organizer dashboard, voice call overlay, heritage card).

## 6. Iconography

- **Emoji as icons**, no icon library. Navigation: ⚡ Agora, 🗺️ Mapa, 💬 Agente, 🧬 Perfil. Mobility profiles: 🚶 ♿ 👶 🦯 👁️ 🎧 (`MOBILITY_LABEL`). Badges: 🤟 Libras, 🔊 audio description, 💬 captions, 🛗 elevator, 🪜 stairs, ♿ ramp, ↪️ side entrance, ⚠️ warning, 🌿 crowd-balancing suggestion. Actions: 🎙️ voice, 📝 feedback, 📶 NFC, 📍 location.
- **Logo mark:** an orange circle with a bold white "R" (`bg-[#f26b1d] font-black`), used in the header and dashboard.
- **App icons:** PNGs in `public/icons/` (192, 512, maskable 512, Apple touch icon).
- **Motion:** `nfc-pulse` keyframes (expanding ring, 1.4 s) on the tag hero; `animate-pulse` skeletons while mounting; `animate-ping` halo in the voice call; `transition-all duration-700` on battery fill.

## 7. Core components

| Component | File | Variants / props | Notes |
|---|---|---|---|
| `AppShell` | `src/components/AppShell.tsx` | optional `title` | Navy sticky header (logo, festival clock in mono, online/offline, profile chip, location chip), skeleton until mounted, bottom nav with active state (`font-bold text-[#123b8c]`), mounts `VoiceCall` and `FeedbackPrompt` |
| `Battery` | `src/components/Battery.tsx` | `compact`, `capacity` | Occupancy as a battery: outlined body + tip, fill width and color from status, label "NN% · status", optional seat count; has `aria-label` |
| `ActivityCard` | `src/components/ActivityCard.tsx` | `eta`, `reasons`, `balanced`, `profile` | White card with metadata line, title, ETA box, `Battery`, `A11yBadges`, 🌿 note when balanced, dimmed (`opacity-60`) when inaccessible; actions "Ver rota" (primary pill) and "Perguntar ao agente" (neutral pill) |
| `A11yBadges` | same file | derived from activity and venue | Pill badges using the semantic tints above |
| `RouteSummary` | `src/components/RouteSummary.tsx` | `route.ok` true/false | Header "A → B" with minutes and meters, ordered steps with a surface color dot, emerald "avoided" note, amber warnings, accessible-entrance line; red card when no route |
| `MapView` / `Map` | `src/components/MapView.tsx`, `Map.tsx` | `heat`, `route`, `here`, `boosted`, `showHeat`, `height` | Leaflet + OSM; circle markers colored by heat; route polylines styled by surface; `Map.tsx` loads it client-only |
| `AgentChat` | `src/components/AgentChat.tsx` | — | Bubbles: user (navy, white text) vs assistant (white card); suggestion chips; mic button (red while listening), rounded input, orange send button; inline activity/route cards and shortcut links |
| `VoiceCall` | `src/components/VoiceCall.tsx` | phases: listening, thinking, speaking | Orange floating button → full-screen navy gradient overlay with colored orb per phase, transcript, remaining time and red hang-up button |
| `ProfileQuiz` | `src/components/ProfileQuiz.tsx` | `Option` with `round` (chip) or square (checkbox row) | One question per screen; selected = navy fill + white text; focuses the step title on change |
| `FeedbackPrompt` | `src/components/FeedbackPrompt.tsx` | — | Floating 📝 button; bottom sheet on mobile, centered dialog from `sm:`; star-like 1–5 rating, 0–10 NPS, toggle chips with `aria-pressed` |

**Button patterns**

| Kind | Classes |
|---|---|
| Primary pill | `rounded-full bg-[#123b8c] px-3 py-1.5 text-xs font-semibold text-white` |
| Accent pill (send) | `rounded-full bg-[#f26b1d] px-4 text-sm font-bold text-white` |
| Neutral pill | `rounded-full bg-gray-100 text-gray-700` or `bg-white ring-1 ring-black/10` |
| Full-width CTA | `w-full rounded-2xl bg-[#123b8c] py-3 font-bold text-white` |
| Toggle chip | off: `bg-white text-gray-700 ring-gray-300`; on: `bg-[#123b8c] text-white ring-[#123b8c]` |
| Floating action | `h-14 w-14 rounded-full shadow-lg`, fixed above the bottom nav |

## 8. Accessibility notes

What the code already does:

- Accessibility is the product: routes by mobility profile, stairs warnings with the accessible entrance, Libras/audio description/caption badges, heritage stories read aloud, voice interaction, haptic feedback (`navigator.vibrate`) on tag read.
- `lang="pt-BR"` on `<html>`; speech recognition and synthesis in `pt-BR`.
- `aria-label` on icon-only buttons (voice, hang up, mic, listen to answer, feedback), `aria-pressed` on toggle chips, `aria-modal` + `aria-labelledby` on the feedback dialog, `aria-busy` on loading skeletons, `sr-only` legend in the contact fieldset, focus moved to each quiz step title.
- Surface types on the map use dash patterns in addition to color.
- The system prompt tells the agent to describe routes with tactile/sound references and avoid emojis for low-vision users, and to use at most 2 short sentences in voice mode.
- Touch targets for main controls are 44 px (`h-11`) or larger (`h-14` floating buttons).

Gaps worth knowing (measured WCAG 2.x contrast on white):

- White text on the orange accent `#f26b1d` is **3.05:1**, below 4.5:1 for small text (e.g. the 14 px "send" button).
- Status colors used as 12 px text in `Battery`: green `#16A34A` 3.3:1, yellow `#CA8A04` 2.94:1, orange `#EA580C` 3.56:1, blue `#60A5FA` 2.54:1; only red `#DC2626` (4.83:1) passes. The percentage text and the battery shape help, but darker shades would be safer.
- `--muted` `#6b7280` on the `#f6f3ee` background is 4.37:1 (just under 4.5:1); on white cards it is 4.83:1.
- No visible custom focus styles; browser defaults are relied upon.
- Emoji icons are read by screen readers as their names; decorative ones are not hidden with `aria-hidden` in most places.
- Sign language (VLibras) was removed because it mutated React's DOM; bringing it back in isolation is on the roadmap.

Reference contrasts that pass: white on `#123b8c` 10.3:1, `#1b1f2a` on `#f6f3ee` 14.9:1, white on `#0f1729` 17.9:1.

## 9. Voice and tone

From UI copy and the agent's system prompt (`src/lib/agent-tools.ts`):

- **Brazilian Portuguese, informal and warm:** "você", "pra", "Tô ouvindo", "Lotou, e agora?". A light Recife accent when it fits.
- **Short and direct:** the agent uses at most 4 short sentences; 2 in voice mode, with no lists or ids.
- **Honest:** never invent activities, seats, routes or amenities; say the schedule and occupancy are a simulation.
- **Transparent nudging:** when a suggestion also helps spread the crowd, say so ("também ajuda a distribuir o público") without pressure; the choice is the person's.
- **Respectful of the profile:** never suggest steps to wheelchair or reduced-mobility users; always say where the accessible entrance is.
- **Local identity:** archetypes are figures from Pernambuco culture (Chico Science, Ariano Suassuna, Nassau, Paulo Freire, Naná Vasconcelos, Clarice Lispector), and each tag can tell the building's story.
