[English](architecture.md) | **Português**

# RecPass — Arquitetura

Este documento descreve como o RecPass foi construído, com base no código em `src/`, `public/` e `supabase/`. Ele complementa o [02 — Solução e arquitetura](02-solucao-e-arquitetura.md), que também cobre o conceito e as telas.

Princípio: **algoritmo primeiro, IA só na conversa.** Rotas, lotação e recomendações saem de um motor determinístico (`src/lib/engine.ts`) que roda igual no servidor e no navegador. O LLM nunca produz esses números; ele chama o motor por meio de ferramentas.

## 1. Contexto do sistema e componentes

```mermaid
flowchart TD
  subgraph Physical["Mundo físico"]
    Tag["Tag NFC NTAG213 (guarda só /t/id)"]
  end

  subgraph Browser["Navegador (PWA no celular e desktop)"]
    Pages["Páginas: /, /t/id, /mapa, /agente, /perfil"]
    OrgUI["Painel da organização /org"]
    TagsUI["Gravador de tags /tags (Web NFC)"]
    ClientLib["client.ts (polling, localStorage, cota de voz)"]
    EngineC["engine.ts + data.ts (mesmo código do servidor)"]
    FallbackC["agent-fallback.ts (regras offline)"]
    Speech["Web Speech API (pt-BR)"]
    SW["Service worker sw.js (cache offline)"]
    Map["Mapa Leaflet"]
  end

  subgraph Server["Servidor Next.js (Vercel)"]
    StateAPI["/api/state"]
    AgentAPI["/api/agent"]
    FeedbackAPI["/api/feedback"]
    Store["server-store.ts"]
    Tools["agent-tools.ts (4 ferramentas)"]
    FallbackS["agent-fallback.ts (roteador por regras)"]
    LLMLib["llm.ts (provedor pela chave)"]
    EngineS["engine.ts + data.ts"]
  end

  subgraph External["Serviços externos"]
    SB[("Supabase Postgres (RLS ligado)")]
    Mem[("Estado em memória (sem chaves do Supabase)")]
    OpenAI["OpenAI gpt-4.1-mini"]
    Gemini["Gemini Flash-Lite"]
    OSM["Tiles do OpenStreetMap"]
  end

  Tag -->|"celular abre a URL"| Pages
  TagsUI -->|"grava a URL"| Tag
  Pages --> ClientLib
  OrgUI --> ClientLib
  ClientLib -->|"GET a cada 3 s, POST de ações"| StateAPI
  ClientLib -->|"chat"| AgentAPI
  Pages -->|"formulário de feedback"| FeedbackAPI
  Pages --> EngineC
  ClientLib -->|"se /api/agent falhar"| FallbackC
  FallbackC --> EngineC
  Pages --> Speech
  Pages --> Map
  Map --> OSM
  SW -.->|"cacheia páginas e estáticos"| Pages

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

| Componente | Arquivo(s) | Responsabilidade |
|---|---|---|
| Página da tag | `src/app/t/[id]/TagLanding.tsx` | Registra a posição e o check-in; mostra "você está aqui", história do prédio, alternativas se lotou, aviso de escadaria, pontos de embarque e o agente |
| Motor | `src/lib/engine.ts` | Relógio do festival, lotação simulada, Dijkstra por perfil de mobilidade, pontuação das recomendações e efeito do painel |
| Dados mock | `src/lib/data.ts`, `heritage.ts`, `quiz.ts` | Locais, esquinas e trechos de rua com tipo de piso, programação, personas, arquétipos, registro de tags, histórias, pontuação do diagnóstico |
| Estado compartilhado | `src/lib/server-store.ts`, `src/app/api/state/route.ts` | Ações no estilo reducer (`tap`, `boost`, `unboost`, `auto`, `clock`, `nudge`, `reset`) sobre o Supabase ou a memória |
| Agente | `src/app/api/agent/route.ts`, `llm.ts`, `agent-tools.ts`, `agent-fallback.ts` | Roteador econômico por regras, laço de ferramentas do LLM (até 5 voltas) e reserva em caso de erro |
| Runtime do cliente | `src/lib/client.ts` | Hooks com `useSyncExternalStore` para o estado; perfil, posição, modo guia e cota de voz no `localStorage`; voz; `askAgent` com reserva offline |
| Feedback | `src/app/api/feedback/route.ts`, `FeedbackPrompt.tsx` | Valida e corta os campos e insere em `app_feedback` |
| PWA | `src/app/manifest.ts`, `public/sw.js`, `src/app/layout.tsx` | App instalável; rede primeiro para páginas, cache primeiro para estáticos; SW registrado fora do React e desligado no localhost |

**Não há autenticação:** o perfil fica no `localStorage`, e a tag diz *onde*, nunca *quem* (decisão registrada no [doc 09](09-estado-e-proximos-passos.md)).

## 2. Principais fluxos do usuário

### 2.1 Encostar o celular numa tag NFC

```mermaid
flowchart TD
  A["Participante encosta o celular na tag"] --> B["Sistema abre https://dominio/t/id"]
  B --> C{"O id existe em TAGS?"}
  C -->|"não"| D["Página 404"]
  C -->|"sim"| E["TagLanding monta"]
  E --> F["Salva a posição no localStorage (sem GPS)"]
  E --> G["POST /api/state com a ação tap"]
  E --> H["Vibra o celular"]
  F --> I{"Tipo da tag"}
  I -->|"escadaria"| J["Aviso: entrada com degraus + onde fica o acesso universal"]
  I -->|"hub (embarque)"| K["Compara os pontos de embarque por movimento e tempo a pé"]
  I -->|"entrada ou sala"| L["Atividade atual do andar + bateria de lotação"]
  L --> M{"Lotado ou últimas vagas?"}
  M -->|"sim"| N["Até 3 alternativas que dão tempo de alcançar daqui"]
  M -->|"não"| O["Mostra a atividade e os próximos passos"]
  E --> P{"Modo guia ligado e há história?"}
  P -->|"sim"| Q["Cartão da história com áudio de 30 s"]
  E --> R["Saudação do agente adaptada ao perfil"]
```

### 2.2 Montar o perfil e receber recomendações

```mermaid
flowchart TD
  A["Abre /perfil?quiz=1 ou o agente"] --> B{"Já tem perfil?"}
  B -->|"não"| C["ProfileQuiz: 5 passos, sem IA"]
  C --> C1["1. Mobilidade (múltipla escolha)"]
  C1 --> C2["2. Estilo no festival"]
  C2 --> C3["3. Lugar do Recife"]
  C3 --> C4["4. Assuntos"]
  C4 --> C5["5. Necessidades e nome"]
  C5 --> D["scoreArchetype escolhe 1 de 6 arquétipos pernambucanos"]
  B -->|"conta demo"| E["profileFromPersona"]
  D --> F["Perfil salvo no localStorage"]
  E --> F
  F --> G["recommend(): tira encerradas, lotadas, sem acesso e fora de alcance"]
  G --> H["Pontuação: relevância 55%, vagas 15%, proximidade 15%, urgência 15% + bônus de acessibilidade"]
  H --> I["Destaque opcional da organização (só se relevância for pelo menos 0,5)"]
  I --> J["Melhores atividades com motivos, tempo a pé e vagas"]
  J --> K["Ver rota em /mapa ou perguntar ao agente"]
```

### 2.3 Perguntar ao agente

```mermaid
flowchart TD
  A["Pessoa envia texto ou voz"] --> B["askAgent POST /api/agent"]
  B -->|"erro de rede"| Z["Navegador roda agent-fallback com o motor local (modo offline)"]
  B --> C["Servidor lê o estado compartilhado"]
  C --> D["fallbackReply na última mensagem"]
  D --> E{"Há chave de IA?"}
  E -->|"não"| F["Devolve a resposta por regras (modo regras, motivo sem-chave)"]
  E -->|"sim"| G{"Intenção clara e conversa com até 2 mensagens?"}
  G -->|"sim"| H["Devolve a resposta por regras (modo regras, motivo intencao-clara)"]
  G -->|"não"| I["LLM com prompt de sistema + últimas 12 mensagens + 4 ferramentas"]
  I --> J{"Chamou ferramentas?"}
  J -->|"sim"| K["runTool no motor e anexa os resultados"]
  K --> L{"Menos de 5 voltas?"}
  L -->|"sim"| I
  L -->|"não"| M["Cai para a resposta por regras"]
  J -->|"não"| N["Devolve o texto da IA + cartões de atividade e rota (modo ia)"]
  I -->|"erro"| M
```

### 2.4 A organização redistribuindo o público

```mermaid
flowchart LR
  A["Organização abre /org"] --> B["Calor por polo, calculado pelo motor"]
  B --> C{"Polo com 80% ou mais?"}
  C -->|"sim"| D["Sugere polo abaixo de 55% com atividade parecida começando em até 90 min"]
  D --> E["Clica em Destacar"]
  E --> F["POST /api/state com a ação boost"]
  F --> G[("venue_boosts")]
  G --> H["Celulares fazem polling em /api/state"]
  H --> I["Polo destacado enche aos poucos, em 90 s, na simulação"]
  H --> J["Recomendações que combinam ganham bônus e o selo 🌿"]
  A --> K["Liga o auto-equilíbrio"]
  K --> L["Polos cheios perdem pontos e os vazios ganham"]
```

## 3. Diagramas de sequência

### 3.1 Chamada ao agente com uso de ferramentas

```mermaid
sequenceDiagram
  autonumber
  actor U as Participante
  participant C as AgentChat ou VoiceCall
  participant A as /api/agent
  participant S as server-store
  participant R as agent-fallback
  participant L as LLM (OpenAI ou Gemini)
  participant T as agent-tools + motor

  U->>C: "Lotou, e agora?"
  C->>A: POST mensagens, perfil, venueId, flag de voz
  A->>S: getState()
  S-->>A: relógio, destaques, auto-equilíbrio, check-ins
  A->>R: fallbackReply(última mensagem)
  R-->>A: texto, cartões, confident=false
  A->>L: prompt de sistema + histórico (últimas 12) + definição das ferramentas
  L-->>A: chamada recomendar_atividades
  A->>T: runTool(recomendar_atividades)
  T-->>A: JSON com títulos, lotação, minutos a pé, motivos
  Note over A,T: Os cartões de atividade são coletados enquanto as ferramentas rodam
  A->>L: resultado da ferramenta
  L-->>A: chamada calcular_rota
  A->>T: runTool(calcular_rota)
  T-->>A: JSON com passos, desvios, avisos
  A->>L: resultado da ferramenta
  L-->>A: texto final (sem novas chamadas)
  A-->>C: texto, cartões sem duplicatas, modo ia, modelo
  alt chamada de voz
    C->>U: speechSynthesis lê a resposta e volta a ouvir
  else chat de texto
    C->>U: mensagem com cartões de atividade e rota
  end
```

Se o provedor lançar erro ou o laço chegar a 5 voltas, o endpoint devolve a resposta por regras com um `reason`. Se a própria requisição falhar (offline), o `askAgent` do `client.ts` roda a mesma lógica de regras no navegador, com o último estado conhecido.

### 3.2 Check-in na tag chegando ao painel

```mermaid
sequenceDiagram
  autonumber
  actor P as Celular do participante
  participant TL as TagLanding
  participant API as /api/state
  participant ST as server-store
  participant DB as Supabase
  participant ORG as Painel /org

  P->>TL: abre /t/paco-frevo
  TL->>TL: salva a posição no localStorage
  TL->>API: POST type tap, tag, who
  API->>ST: applyAction(tap)
  alt Supabase configurado
    ST->>DB: insert em tag_taps
    ST->>DB: lê settings, destaques e últimos 200 check-ins
    DB-->>ST: linhas
  else sem chaves ou erro no banco
    ST->>ST: guarda o check-in na memória (máx. 200)
  end
  ST-->>API: SharedState
  API-->>TL: estado + serverNow
  loop a cada 3 s
    ORG->>API: GET /api/state
    API-->>ORG: estado com o novo check-in
  end
  ORG->>ORG: check-ins ao vivo e contagem dos últimos 15 min
```

## 4. Modelo de dados

### 4.1 Banco (migrações do Supabase)

Tabelas de `supabase/migrations/`. Todas têm RLS ligado e **nenhuma policy**, então só o servidor (service role) lê e escreve. `venue_id` e `tag_id` apontam para ids definidos no código (`VENUES` e `TAGS` em `src/lib/data.ts`), não para tabelas.

```mermaid
erDiagram
  FESTIVAL_SETTINGS {
    smallint id PK "sempre 1 (linha única)"
    real clock_fixed_min "relógio da simulação em minutos, padrão 865 = 14:25"
    timestamptz clock_set_at
    boolean auto_balance
    integer nudges
  }
  VENUE_BOOSTS {
    text venue_id PK "id de VENUES no código"
    real level "0 a 1"
    timestamptz since
  }
  TAG_TAPS {
    bigint id PK
    text tag_id "id de TAGS no código"
    text who "nome do perfil, opcional"
    timestamptz created_at
  }
  APP_FEEDBACK {
    bigint id PK
    timestamptz created_at
    smallint rating "1 a 5, obrigatório"
    smallint recommend "0 a 10 (NPS)"
    text would_use "sim, talvez, nao"
    text_array liked
    text missing
    text area
    text role
    text name
    text contact
    boolean can_contact
    jsonb context "página, tag, perfil, tempo de uso"
  }
```

### 4.2 Modelo de domínio (TypeScript, `src/lib/data.ts` e `engine.ts`)

```mermaid
erDiagram
  VENUE ||--o{ ACTIVITY : "recebe"
  VENUE ||--o{ TAG_POINT : "tem tags"
  VENUE ||--o{ EDGE : "ligado por"
  JUNCTION ||--o{ EDGE : "ligado por"
  ARCHETYPE ||--o{ PERSONA : "descreve"
  ARCHETYPE ||--o{ PROFILE : "atribuído a"
  VENUE {
    string id PK
    string kind "polo, hub, palco"
    boolean accessible
    boolean elevator
    string mainEntrance "nivel, rampa, escada"
    string universalAccess
    number baseCrowd "0 a 1"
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
    string mobilities "lista, múltipla escolha"
    string archetypeId FK
    string interests
    string needs
  }
```

O `SharedState` (relógio, destaques, auto-equilíbrio, check-ins, nudges) é o formato em memória das tabelas do banco, sem o feedback.

## 5. Máquinas de estado

### 5.1 Status de lotação da atividade (`fillStatus` em `engine.ts`)

```mermaid
stateDiagram-v2
  EmBreve : Em breve
  UltimasVagas : Últimas vagas
  [*] --> EmBreve : mais de 50 min antes do início
  EmBreve --> Vagas : 50 min antes do início
  Vagas --> Enchendo : lotação chega a 60
  Enchendo --> UltimasVagas : lotação chega a 85
  UltimasVagas --> Lotado : lotação chega a 99
  Lotado --> UltimasVagas : auto-equilíbrio reduz a lotação
  Enchendo --> Vagas : lotação cai abaixo de 60
  Vagas --> Encerrada : fim da atividade
  Enchendo --> Encerrada : fim da atividade
  UltimasVagas --> Encerrada : fim da atividade
  Lotado --> Encerrada : fim da atividade
  Encerrada --> [*]
```

Atividades `Lotado` ficam fora das recomendações; `Lotado` ou `UltimasVagas` na página da tag ativam a seção de alternativas.

### 5.2 Chamada de voz (`VoiceCall.tsx`)

```mermaid
stateDiagram-v2
  [*] --> Fechada
  Fechada --> SemMinutos : inicia com a cota esgotada
  SemMinutos --> Fechada : fecha
  Fechada --> Falando : inicia (saudação)
  Falando --> Ouvindo : fala termina
  Ouvindo --> Ouvindo : silêncio, reinicia o reconhecimento
  Ouvindo --> Pensando : transcrição recebida
  Pensando --> Falando : resposta do agente
  Falando --> Fechada : pessoa encerra ou cota acaba
  Ouvindo --> Fechada : pessoa encerra ou cota acaba
  Pensando --> Fechada : pessoa encerra ou cota acaba
```

O uso fica no `localStorage` (`recpass:voice-usage`), numa janela deslizante de 3 minutos a cada 2 horas.

## 6. Decisões técnicas e trade-offs

- **Motor determinístico compartilhado entre servidor e navegador.** `engine.ts` e `data.ts` não dependem de nada exclusivo do servidor, então o mesmo código alimenta as telas, as ferramentas do LLM e a reserva offline. Trade-off: todos os dados mock vão no bundle do cliente, e qualquer mudança precisa funcionar nos dois ambientes.
- **LLM como chamador de ferramentas, nunca como fonte da verdade.** O prompt de sistema em `agent-tools.ts` proíbe inventar atividades, vagas ou rotas e exige conferir comodidades com `status_local`. Trade-off: cerca de 6,5 mil tokens de entrada por resposta (estimativa do [doc 05](05-custos-e-negocio.md)) e até 5 voltas de ferramenta de latência.
- **Roteador econômico antes do LLM.** O `agent-fallback.ts` detecta intenção por regex (ir embora, comodidades, rota) e responde a custo zero quando a intenção é clara no começo da conversa. Trade-off: regex é frágil para frases que não prevê; com chave configurada, as mensagens seguintes sempre vão para o LLM.
- **Provedor escolhido pela variável de ambiente.** O `llm.ts` usa a OpenAI se houver `OPENAI_API_KEY`, senão o Gemini, senão as regras. Foi o que permitiu trocar do Gemini para a OpenAI no meio do ideathon, quando a cobrança do Google falhou ([doc 09](09-estado-e-proximos-passos.md)), sem mexer no código. Trade-off: dois laços de ferramenta para manter.
- **Dijkstra com custo ponderado pelo perfil.** Cada trecho de rua tem um piso; custo = distância / velocidade × fator do piso × (1 + peso de multidão × multidão²). Degrau é `Infinity` para cadeirante, então a rota nunca passa por escada. Vários perfis combinados usam a menor velocidade e o pior fator. Trade-off: a seleção de nó O(n²) serve para algumas dezenas de nós, mas uma cidade real pediria fila de prioridade; os pisos foram cadastrados à mão.
- **Polling em vez de tempo real.** O `client.ts` consulta `/api/state` a cada 3 s com uma única assinatura compartilhada (`useSyncExternalStore`). É simples e funciona no serverless da Vercel; o custo é latência e volume de requisições. O Supabase Realtime é o substituto planejado.
- **Supabase com reserva em memória.** O `server-store.ts` cai para a memória do `globalThis` se faltarem chaves ou uma consulta falhar, para a demo nunca quebrar. Trade-off: no serverless a memória não é compartilhada entre instâncias, e o estado pode divergir sem aviso. O feedback, de propósito, lança erro em vez de cair para a memória, para não perder respostas da pesquisa.
- **Banco acessado só pelo servidor.** RLS ligado e sem policies; o navegador nunca fala direto com o Supabase. Trade-off: toda leitura passa pela API do Next.js.
- **Sem login, perfil no aparelho.** Privacidade desde o desenho: a tag carrega só o id do lugar, e o IP não é usado para identificar pessoas. Trade-off: sem sincronizar entre aparelhos e cotas controladas só no cliente.
- **A tag guarda só um id.** O significado fica em `TAGS`, então dá para mudar a função da tag sem regravá-la. Trade-off: URLs sem assinatura podem ser abertas ou forjadas por qualquer um; URLs assinadas (HMAC) estão no roadmap.
- **Segurança de hidratação.** O que depende de hora só renderiza depois do `useMounted()`; os `useEffect` sempre usam chaves, depois de um bug em produção em que o `scrollIntoView` devolvia uma Promise tratada como cleanup. O `deploymentId` no `next.config.ts` força recarga completa quando uma aba sobrevive a um deploy.
- **Service worker fora do React.** Registrado por um script inline no `layout.tsx` e removido no localhost, para o dev nunca servir chunks velhos.
