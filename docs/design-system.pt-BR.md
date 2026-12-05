[English](design-system.md) | **Português**

# RecPass — Design system

O RecPass não tem uma biblioteca de componentes separada: o design system vive nas classes do Tailwind CSS 4, em algumas variáveis CSS de `src/app/globals.css` e em poucos componentes React compartilhados em `src/components/`. Este documento extrai o que o código de fato usa, para que possa ser reaproveitado com consistência.

Duas superfícies, dois climas:

- **App do participante** (celular, `max-w-md`): claro, fundo off-white quente, cabeçalho azul-marinho, detalhes em laranja.
- **Painel da organização** `/org` (desktop): "sala de controle" azul-marinho escura, com cartões brancos translúcidos.

## 1. Tokens de cor

### 1.1 Tokens principais (`globals.css`)

Declarados como variáveis CSS em `:root` e expostos ao Tailwind com `@theme inline` (então `bg-brand`, `text-muted` etc. existem).

| Token | Hex | Nome no Tailwind | Uso |
|---|---|---|---|
| `--background` | `#f6f3ee` | `background` | Fundo das páginas (off-white quente); também é o `background_color` do PWA |
| `--foreground` | `#1b1f2a` | `foreground` | Texto principal |
| `--brand` | `#123b8c` | `brand` | Primária: cabeçalho, botões principais, chips selecionados, balão do usuário no chat, item ativo da navegação, "você está aqui" no mapa; também é o `theme_color` |
| `--brand-2` | `#f26b1d` | `brand-2` | Destaque: selo "R" do logo, botão de voz, botão de enviar do chat, ícone pulsante do NFC |
| `--card` | `#ffffff` | `card` | Cartões, balões, campos |
| `--muted` | `#6b7280` | `muted` | Texto secundário |

Observação: a maioria dos componentes escreve o hex direto (`bg-[#123b8c]`, `bg-[#f26b1d]`) em vez dos nomes dos tokens. `#123b8c` aparece 32 vezes e `#f26b1d` 16 vezes em `src/`. Migrar para `bg-brand` / `bg-brand-2` seria um refactor seguro.

### 1.2 Status de lotação (`fillStatus` em `src/lib/engine.ts`)

Usados pelo componente `Battery`, nos rótulos e no mapa.

| Chave | Rótulo | Hex | Regra |
|---|---|---|---|
| `livre` | Vagas | `#16A34A` | lotação abaixo de 60% |
| `enchendo` | Enchendo | `#CA8A04` | 60–84% |
| `ultimas` | Últimas vagas | `#EA580C` | 85–98% |
| `lotado` | Lotado | `#DC2626` | 99% ou mais |
| `breve` | Em breve | `#60A5FA` | mais de 50 min antes do início |
| `encerrada` | Encerrada | `#9CA3AF` | depois do fim |

### 1.3 Calor dos polos (`heatColor`)

Mesma escala do status, aplicada aos círculos do mapa e às barras do painel: `#16A34A` (abaixo de 45) → `#CA8A04` (45+) → `#EA580C` (65+) → `#DC2626` (85+).

### 1.4 Tipos de piso na rota (`MapView.tsx`, `RouteSummary.tsx`)

No mapa, a cor vem junto com um padrão de tracejado, então o tipo de piso não depende só da cor.

| Piso | Rótulo | Hex | Linha no mapa |
|---|---|---|---|
| `asfalto` | piso liso | `#2563EB` | contínua |
| `paralelepipedo` | paralelepípedo | `#EA580C` | tracejada `6 6` |
| `calcada_estreita` | calçada estreita | `#CA8A04` | pontilhada `2 6` |
| `escadaria` | degraus | `#DC2626` | pontilhada `1 5` |

Contorno dos marcadores: `#123b8c` (posição atual), `#059669` (polo destacado), `#1f2937` (padrão); pontos de embarque têm preenchimento branco.

### 1.5 Cores dos arquétipos (`ARCHETYPES` em `src/lib/data.ts`)

| Arquétipo | Figura | Hex |
|---|---|---|
| Disruptivo | Chico Science | `#E4572E` |
| Guardião das Raízes | Ariano Suassuna | `#B5651D` |
| Visionário Urbano | Maurício de Nassau | `#1F4E9C` |
| Curioso Aprendiz | Paulo Freire | `#2A9D8F` |
| Experimental | Naná Vasconcelos | `#7B2CBF` |
| Introspectiva | Clarice Lispector | `#3D5A80` |

### 1.6 Cores por contexto

| Contexto | Cores | Onde |
|---|---|---|
| Painel da organização | fundo `#0f1729`, cartões `bg-white/5` com `ring-white/10`, texto em `white/50`–`white/60` | `src/app/org/page.tsx` |
| Tela da chamada de voz | gradiente `#0b1f4d` → `#123b8c`; fases: ouvindo `#22c55e`, pensando `#f26b1d`, falando `#60a5fa` | `VoiceCall.tsx` |
| Cartão do modo guia | `#2b2118` (marrom escuro) com texto `amber-50` e botão `amber-400` | `TagLanding.tsx` |
| Página de erro global | fundo `#f6f3ee`, texto `#14213d`, secundário `#4a5568`, botões `#e5e7eb` | `global-error.tsx` (estilos inline, sem Tailwind) |

### 1.7 Tons semânticos (paleta do Tailwind)

| Significado | Classes | Exemplos |
|---|---|---|
| Recursos de acessibilidade | `bg-indigo-50 text-indigo-700` | Selos de Libras, audiodescrição, legenda |
| Acessível / positivo | `bg-emerald-50 text-emerald-700/800` | Elevador, rampa, "Desviamos de…", sugestão 🌿 |
| Atenção | `bg-amber-50 text-amber-700/900`, `border-amber-400` | Acesso lateral, avisos da rota, tag de escadaria |
| Bloqueado / erro | `bg-red-50 text-red-700/800` | Sem elevador, prédio sem acessibilidade, sem rota |
| Informação | `bg-sky-50 text-sky-900 ring-sky-200` | Notas da tag (ex.: "elevador à direita") |

## 2. Tipografia

- **Fontes:** Geist Sans (`--font-geist-sans`) para tudo e Geist Mono (`--font-geist-mono`) para relógios e horários, carregadas com `next/font/google` no `layout.tsx`. Reserva: `system-ui, sans-serif`. `antialiased` no `<html>`.
- **Escala em uso** (contagens em `src/`):

| Classe | Tamanho | Uso típico |
|---|---|---|
| `text-[9px]`, `text-[10px]` | 9–10 px | Legendas sob ícones, rótulos da navegação, metadados dos balões |
| `text-[11px]` | 11 px | Selos, navegação inferior, letras miúdas |
| `text-xs` (62×) | 12 px | Informação secundária, chips, botões dos cartões |
| `text-sm` (73×) | 14 px | Texto corrido, chat, detalhes dos cartões |
| `text-base` | 16 px | Resposta na chamada de voz |
| `text-lg` | 18 px | Títulos de seção, número de minutos |
| `text-xl` / `text-2xl` | 20–24 px | Títulos de página, nome da tag, indicadores do painel |
| `text-4xl` / `text-5xl` | 36–48 px | Emojis ilustrativos (fase da voz, tela de agradecimento) |

- **Pesos:** `font-semibold` em títulos de cartão e botões, `font-bold` em títulos e CTAs principais, `font-black` no "R" do logo. `leading-snug`/`leading-tight` nos títulos.
- **Sobretítulos:** `uppercase tracking-wide`/`tracking-widest` em rótulos pequenos ("Check-in de contexto", "Modo guia").

## 3. Espaçamento, raios e sombras

- **Espaçamento:** escala padrão do Tailwind (4 px). Cartões com `p-4` (às vezes `p-5`), pilhas com `space-y-3`, página com `px-4 pt-4 pb-24` (o padding inferior libera a navegação fixa).
- **Raios:**
  - `rounded-full` (o mais comum): botões, chips, selos, campos, botões flutuantes.
  - `rounded-2xl`: cartões, balões do chat, contêiner do mapa (16 px inline).
  - `rounded-xl`: opções do diagnóstico, caixinhas de números.
  - `rounded-3xl` / `rounded-t-3xl`: modal em bottom sheet (feedback).
- **Elevação:** cartões com `shadow-sm` + `ring-1 ring-black/5` (borda fina). Botões flutuantes com `shadow-lg` (o de voz soma `shadow-orange-900/30`). O modal usa `shadow-xl` sobre um fundo `bg-black/50`. Cabeçalho fixo com `shadow`; navegação inferior com `bg-white/95 backdrop-blur`.
- **Camadas (z-index):** cabeçalho e navegação `z-[1000]` (acima das camadas do Leaflet), botões flutuantes `z-[1001]`, sobreposições (voz, feedback) `z-[2000]`.

## 4. Layout e breakpoints

- **Mobile-first.** O app do participante é uma coluna centralizada `mx-auto max-w-md`, com cabeçalho fixo e navegação inferior de 4 itens. Os botões flutuantes se posicionam em relação a essa coluna e se ajustam no `sm:`.
- **Breakpoints usados:** só os padrões do Tailwind. `sm:` (o modal de feedback deixa de ser bottom sheet e fica centralizado; posição dos botões flutuantes), `md:` (indicadores do painel passam de 2 para 4 colunas), `lg:` (o painel vira grade de 2 colunas `1.3fr / 1fr`, com mais padding).
- `/tags` usa `max-w-2xl`; `/org` ocupa a largura toda.

## 5. Modo escuro

**Não há troca de tema:** o `:root` define `color-scheme: light` e nenhuma variante `dark:` é usada. As superfícies escuras são fixas por contexto (painel da organização, chamada de voz, cartão do modo guia).

## 6. Iconografia

- **Emojis como ícones**, sem biblioteca de ícones. Navegação: ⚡ Agora, 🗺️ Mapa, 💬 Agente, 🧬 Perfil. Perfis de mobilidade: 🚶 ♿ 👶 🦯 👁️ 🎧 (`MOBILITY_LABEL`). Selos: 🤟 Libras, 🔊 audiodescrição, 💬 legenda, 🛗 elevador, 🪜 escada, ♿ rampa, ↪️ acesso lateral, ⚠️ aviso, 🌿 sugestão que distribui o público. Ações: 🎙️ voz, 📝 feedback, 📶 NFC, 📍 local.
- **Marca:** círculo laranja com um "R" branco em negrito (`bg-[#f26b1d] font-black`), no cabeçalho e no painel.
- **Ícones do app:** PNGs em `public/icons/` (192, 512, maskable 512 e Apple touch icon).
- **Movimento:** keyframes `nfc-pulse` (anel que expande, 1,4 s) no topo da tela da tag; `animate-pulse` nos esqueletos de carregamento; `animate-ping` no halo da chamada de voz; `transition-all duration-700` no preenchimento da bateria.

## 7. Componentes principais

| Componente | Arquivo | Variantes / props | Observações |
|---|---|---|---|
| `AppShell` | `src/components/AppShell.tsx` | `title` opcional | Cabeçalho azul fixo (logo, relógio do festival em mono, ao vivo/offline, chip do perfil, chip do local), esqueleto até montar, navegação inferior com estado ativo (`font-bold text-[#123b8c]`); monta `VoiceCall` e `FeedbackPrompt` |
| `Battery` | `src/components/Battery.tsx` | `compact`, `capacity` | Lotação como bateria: corpo contornado + polo, largura e cor pelo status, rótulo "NN% · status", vagas opcionais; tem `aria-label` |
| `ActivityCard` | `src/components/ActivityCard.tsx` | `eta`, `reasons`, `balanced`, `profile` | Cartão branco com linha de metadados, título, caixa de minutos, `Battery`, `A11yBadges`, nota 🌿 quando equilibrado, esmaecido (`opacity-60`) quando sem acesso; ações "Ver rota" (pílula primária) e "Perguntar ao agente" (pílula neutra) |
| `A11yBadges` | mesmo arquivo | derivado da atividade e do local | Selos em pílula com os tons semânticos acima |
| `RouteSummary` | `src/components/RouteSummary.tsx` | `route.ok` verdadeiro/falso | Cabeçalho "A → B" com minutos e metros, passos com bolinha da cor do piso, nota verde do que foi evitado, avisos em âmbar, linha do acesso universal; cartão vermelho quando não há rota |
| `MapView` / `Map` | `src/components/MapView.tsx`, `Map.tsx` | `heat`, `route`, `here`, `boosted`, `showHeat`, `height` | Leaflet + OSM; marcadores coloridos pelo calor; rota estilizada pelo piso; o `Map.tsx` carrega só no navegador |
| `AgentChat` | `src/components/AgentChat.tsx` | — | Balões: usuário (azul, texto branco) e assistente (cartão branco); chips de sugestão; botão de microfone (vermelho ao ouvir), campo arredondado, botão laranja de enviar; cartões de atividade/rota e atalhos |
| `VoiceCall` | `src/components/VoiceCall.tsx` | fases: ouvindo, pensando, falando | Botão laranja flutuante → tela cheia com gradiente azul, esfera colorida por fase, transcrição, tempo restante e botão vermelho de desligar |
| `ProfileQuiz` | `src/components/ProfileQuiz.tsx` | `Option` com `round` (chip) ou quadrada (linha com checkbox) | Uma pergunta por tela; selecionado = fundo azul + texto branco; o foco vai para o título de cada passo |
| `FeedbackPrompt` | `src/components/FeedbackPrompt.tsx` | — | Botão 📝 flutuante; bottom sheet no celular e diálogo centralizado a partir do `sm:`; nota de 1 a 5 com estrelas, NPS de 0 a 10, chips com `aria-pressed` |

**Padrões de botão**

| Tipo | Classes |
|---|---|
| Pílula primária | `rounded-full bg-[#123b8c] px-3 py-1.5 text-xs font-semibold text-white` |
| Pílula de destaque (enviar) | `rounded-full bg-[#f26b1d] px-4 text-sm font-bold text-white` |
| Pílula neutra | `rounded-full bg-gray-100 text-gray-700` ou `bg-white ring-1 ring-black/10` |
| CTA de largura total | `w-full rounded-2xl bg-[#123b8c] py-3 font-bold text-white` |
| Chip de alternância | desligado: `bg-white text-gray-700 ring-gray-300`; ligado: `bg-[#123b8c] text-white ring-[#123b8c]` |
| Ação flutuante | `h-14 w-14 rounded-full shadow-lg`, fixo acima da navegação |

## 8. Acessibilidade

O que o código já faz:

- Acessibilidade é o produto: rotas por perfil de mobilidade, aviso de escadaria com o acesso universal, selos de Libras/audiodescrição/legenda, histórias dos prédios em áudio, interação por voz, vibração (`navigator.vibrate`) ao ler a tag.
- `lang="pt-BR"` no `<html>`; reconhecimento e síntese de voz em `pt-BR`.
- `aria-label` nos botões só com ícone (voz, desligar, microfone, ouvir resposta, feedback), `aria-pressed` nos chips, `aria-modal` + `aria-labelledby` no diálogo de feedback, `aria-busy` nos esqueletos, `legend` com `sr-only` no grupo de contato, foco levado ao título de cada passo do diagnóstico.
- No mapa, os tipos de piso usam tracejado além da cor.
- O prompt de sistema pede ao agente que descreva o caminho com referências táteis e sonoras e evite emojis para pessoas com baixa visão, e que use no máximo 2 frases curtas no modo voz.
- Os controles principais têm 44 px (`h-11`) ou mais (`h-14` nos botões flutuantes).

Lacunas a conhecer (contraste WCAG 2.x medido sobre branco):

- Texto branco sobre o laranja `#f26b1d` dá **3,05:1**, abaixo de 4,5:1 para texto pequeno (ex.: o botão "enviar", de 14 px).
- Cores de status usadas como texto de 12 px na `Battery`: verde `#16A34A` 3,3:1, amarelo `#CA8A04` 2,94:1, laranja `#EA580C` 3,56:1, azul `#60A5FA` 2,54:1; só o vermelho `#DC2626` (4,83:1) passa. A porcentagem e o formato de bateria ajudam, mas tons mais escuros seriam mais seguros.
- `--muted` `#6b7280` sobre o fundo `#f6f3ee` dá 4,37:1 (um pouco abaixo de 4,5:1); sobre os cartões brancos, 4,83:1.
- Não há estilo de foco próprio; depende do padrão do navegador.
- Leitores de tela leem os emojis pelo nome; os decorativos, na maioria dos lugares, não estão com `aria-hidden`.
- O VLibras foi removido porque alterava o DOM do React; voltar com ele de forma isolada está no roadmap.

Contrastes de referência que passam: branco sobre `#123b8c` 10,3:1, `#1b1f2a` sobre `#f6f3ee` 14,9:1, branco sobre `#0f1729` 17,9:1.

## 9. Voz e tom

Dos textos da interface e do prompt de sistema do agente (`src/lib/agent-tools.ts`):

- **Português do Brasil, informal e acolhedor:** "você", "pra", "Tô ouvindo", "Lotou, e agora?". Sotaque recifense leve quando couber.
- **Curto e direto:** no máximo 4 frases curtas; no modo voz, 2, sem listas e sem ids.
- **Honesto:** nunca inventar atividades, vagas, rotas ou comodidades; deixar claro que programação e lotação são simuladas.
- **Empurrão transparente:** quando a sugestão também ajuda a distribuir o público, dizer isso ("também ajuda a distribuir o público") sem pressionar; a escolha é da pessoa.
- **Respeito ao perfil:** nunca sugerir degraus para cadeirante ou mobilidade reduzida; sempre dizer onde fica o acesso universal.
- **Identidade local:** os arquétipos são figuras da cultura pernambucana (Chico Science, Ariano Suassuna, Nassau, Paulo Freire, Naná Vasconcelos, Clarice Lispector), e cada tag pode contar a história do prédio.
