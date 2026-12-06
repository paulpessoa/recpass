[English](README.md) | **Português**

# RecPass

Encoste o celular numa tag NFC e receba orientação acessível e com contexto para o REC'n'Play no Bairro do Recife: onde você está, o que está lotado, o que fazer no lugar e uma rota que desvia de paralelepípedo e degraus conforme o seu perfil de mobilidade.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-instal%C3%A1vel-5A0FC8?logo=pwa&logoColor=white)

![RecPass: painel da organização no desktop e app do participante no celular](docs/img/hero.png)

**Demo no ar:** https://recpass.vercel.app · [Desenho do sistema](docs/SYSTEM_DESIGN.md) (em inglês) · [Documentação completa](docs/README.md)

POC criada no **Ideathon P&D Design 2026** (CESAR + Porto Digital), no Desafio 4 (Mobilidade) cruzado com o Desafio 3 (Acessibilidade).

## Demo

<p align="center">
  <img src="docs/img/recpass-demo.gif" alt="Demonstração do RecPass: check-in por tag NFC, sala lotada com alternativas, modo guia, recomendações, rota acessível, agente, perfil e painel da organização" width="900">
</p>

## Sobre / Problema

Durante o REC'n'Play, as informações de mobilidade no Bairro do Recife estão espalhadas, e falta previsibilidade de tempo e de espaço: as pessoas não sabem quais ruas estão bloqueadas, erram o tempo de caminhada entre os prédios e só descobrem que a sala lotou quando chegam à porta. Para quem tem deficiência ou mobilidade reduzida, o incômodo vira barreira.

O bairro é tombado pelo IPHAN (1998): fachada, traçado das ruas e paralelepípedo não podem ser alterados, então muitas vezes não dá para pôr rampa nem placa. A escadaria fica na fachada e o acesso universal fica escondido na lateral. E o GPS erra entre os casarões.

O RecPass troca "barreiras de pedra por pontes de dados": etiquetas NFC discretas no mobiliário urbano e nas portas dão ao celular o contexto exato, sem instalar app e sem GPS. Um motor determinístico calcula rotas, lotação e recomendações, e um agente de IA entra só na conversa aberta. Os detalhes da pesquisa estão em [docs/01-pesquisa.md](docs/01-pesquisa.md).

## Funcionalidades

O app do participante foi feito para o **celular**; o painel da organização, para o **desktop**.

| | | |
|:---:|:---:|:---:|
| ![Check-in por tag NFC](docs/img/feat-checkin-nfc.png) | ![Sala lotada e alternativas](docs/img/feat-sala-lotada.png) | ![Modo guia do patrimônio](docs/img/feat-modo-guia.png) |
| **Check-in por tag NFC**<br>Encostou o celular, abriu a página daquele andar e daquela sala. Sem app e sem GPS. | **Sala lotada → alternativas**<br>Se lotou, mostra atividades parecidas que ainda dão tempo de alcançar. | **Modo guia do patrimônio**<br>A história do prédio em 30 s, em áudio, na própria tag. |
| ![Agora: recomendações ao vivo](docs/img/feat-agora.png) | ![Rota por perfil de mobilidade](docs/img/feat-mapa-rota.png) | ![Agente por texto e voz](docs/img/feat-agente.png) |
| **Agora**<br>Recomendações para o seu perfil, com a lotação em forma de "bateria". | **Rota por perfil de mobilidade**<br>Cadeira de rodas, criança de colo, baixa visão: evita paralelepípedo e degraus. | **Agente por texto e voz**<br>Responde com rota, lotação e alternativas usando as mesmas ferramentas do app. |
| ![Perfil e arquétipos](docs/img/feat-perfil.png) | | |
| **Perfil e arquétipos**<br>Diagnóstico de 1 min (Chico Science, Ariano, Nassau…) ou contas demo. | | |

### Painel da organização (desktop)

![Painel da organização: mapa de calor, sugestões, polos e check-ins ao vivo](docs/img/feat-painel-org.png)

Mapa de calor dos polos, check-ins NFC ao vivo, sugestões do sistema e o botão **Destacar**, que leva público de um polo cheio para um vazio. Limites éticos: o destaque só reordena opções que já combinam pelo menos 50% com o perfil, nada é escondido e a sugestão impulsionada aparece com o selo 🌿 ([docs/04-painel-organizacao.md](docs/04-painel-organizacao.md)).

> As imagens acima foram geradas a partir do app rodando localmente, com a conta demo "Marcos, cadeirante" e o relógio da simulação em 14:25.

### Capturas do site no ar

| Painel `/org` | Tag `/t/nerd-terreo` | Mapa `/mapa` |
|:---:|:---:|:---:|
| <img src="docs/screenshots/org-desktop.png" alt="Painel da organização no site publicado" width="480"> | <img src="docs/screenshots/tag-mobile.png" alt="Página de uma tag no celular" width="200"> | <img src="docs/screenshots/map-mobile.png" alt="Mapa de calor no celular" width="200"> |

### Telas

| Rota | O quê |
|---|---|
| `/` | Agora: recomendações e programação ao vivo com a lotação em "bateria"; filtros "só com vagas" e "acessível pra mim" |
| `/t/<id>` | O que abre ao encostar na tag: você está aqui, guia do patrimônio, sala lotada → alternativas, escadaria → acesso universal, pontos de embarque, agente |
| `/mapa` | Mapa de calor + rota por perfil de mobilidade (piso liso × paralelepípedo × degraus) |
| `/agente` | Chat (texto e voz). O botão 🎙️ flutuante abre a "chamada" com cota de 3 min a cada 2 h |
| `/perfil` | 7 contas demo + autodiagnóstico com arquétipos pernambucanos (Chico Science, Ariano, Nassau, Paulo Freire, Naná, Clarice); liga/desliga do modo guia |
| `/org` | Painel da organização: mapa de calor, destaque de polos vazios, auto-equilíbrio, check-ins ao vivo, relógio da simulação |
| `/tags` | Gravar, ler e limpar as tags pelo Chrome Android (Web NFC) ou copiar a URL para o app NFC Tools |

Outros destaques:

- **Sem GPS:** a posição é a da última tag lida. Economiza bateria e funciona entre os casarões.
- **PWA instalável:** manifest + service worker (`public/sw.js`); as páginas já visitadas, inclusive as das tags, abrem sem internet.
- **Voz a custo zero:** Web Speech API do navegador (pt-BR) para reconhecimento e síntese.
- **Pesquisa de feedback:** um botão 📝 em todas as telas grava o feedback dos testes no Supabase (`app_feedback`).

## Stack

| Camada | Tecnologia | Por quê |
|---|---|---|
| Framework | Next.js 16 (App Router), React 19, React Compiler | Rotas de API (agente e estado) e páginas no mesmo deploy na Vercel |
| Linguagem | TypeScript (strict) | Motor, ferramentas e dados compartilham tipos entre servidor e navegador |
| Estilo | Tailwind CSS 4 (tokens com `@theme inline` em `globals.css`) | UI mobile-first rápida durante um ideathon de 2 dias |
| Mapa | Leaflet + react-leaflet, tiles do OpenStreetMap | Tiles gratuitos, círculos de calor e rotas sem chave de API |
| Rotas / lotação / recomendações | Motor determinístico próprio (`src/lib/engine.ts`, Dijkstra) | Custo zero, previsível, roda no servidor e no aparelho |
| Agente de IA | OpenAI `gpt-4.1-mini` (padrão) ou Google Gemini Flash-Lite, com chamada de função | Só para conversa aberta; o modelo consulta as ferramentas do motor em vez de inventar dados |
| Estado / banco | Supabase (Postgres, RLS ligado, acesso só pelo servidor) | Estado painel ↔ celulares, check-ins e feedback; sem chaves, cai para memória |
| Voz | Web Speech API | Reconhecimento e síntese em pt-BR sem serviço pago |
| Offline | Service worker + manifest | A rede do evento satura nos horários de pico |
| Hardware | Etiquetas NFC NTAG213, Web NFC (`NDEFReader`) | Cada tag guarda só `https://<domínio>/t/<id>`; o significado fica no servidor |

## Arquitetura e custo

```mermaid
flowchart LR
  Tag["Tag NFC (URL /t/id)"] --> App["Web app Next.js (navegador, PWA)"]
  App -->|"polling a cada 3 s"| State["/api/state"]
  Org["Painel da organização /org"] -->|"destaques, relógio"| State
  State --> DB[("Supabase ou memória")]
  App -->|"perguntas"| Agent["/api/agent"]
  Agent -->|"intenção óbvia"| Rules["Roteador por regras"]
  Agent -->|"conversa aberta"| LLM["OpenAI ou Gemini"]
  LLM -->|"chamada de ferramentas"| Engine["Motor determinístico"]
  Rules --> Engine
  App -->|"reserva offline"| Engine
```

Princípio: **algoritmo primeiro, IA só na conversa.**

- **Sem IA (custo zero, roda no aparelho):** rotas (Dijkstra com peso de piso, degraus e multidão por perfil), lotação, recomendações e a distribuição de fluxo — tudo em `src/lib/engine.ts`.
- **Roteador econômico:** perguntas com intenção clara (rota, banheiro, embarque) são respondidas por `agent-fallback.ts` sem chamar a IA.
- **IA só para conversa aberta:** OpenAI `gpt-4.1-mini` (ou Gemini Flash-Lite, conforme a chave configurada), que conversa e chama as ferramentas determinísticas. Sem internet, cai para as regras.

Os diagramas de componentes, fluxos, sequência e modelo de dados estão em [docs/architecture.pt-BR.md](docs/architecture.pt-BR.md) e [docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md) (em inglês).

## Como rodar

### Pré-requisitos

- Node.js (versão suportada pelo Next.js 16) e npm
- Opcional: um projeto no Supabase e o [Supabase CLI](https://supabase.com/docs/guides/cli)
- Opcional: uma chave da OpenAI ou do Gemini
- Para gravar tags: Android com Chrome (a Web NFC exige HTTPS, ou seja, o app publicado) ou o app NFC Tools

### Instalar e rodar

```bash
npm install
cp .env.example .env.local   # opcional: sem chaves, o agente roda no modo regras e o estado fica em memória
npm run dev                   # http://localhost:3000
```

### Variáveis de ambiente

Todas são opcionais. Os nomes vêm do [`.env.example`](.env.example).

| Variável | Para quê |
|---|---|
| `OPENAI_API_KEY` | Liga o agente com a OpenAI (tem prioridade sobre o Gemini) |
| `OPENAI_MODEL` | Troca o modelo; padrão `gpt-4.1-mini` |
| `GEMINI_API_KEY` | Liga o agente com o Gemini quando não há chave da OpenAI |
| `GEMINI_MODEL` | Troca o modelo; padrão `gemini-3.8-flash-lite` |
| `SUPABASE_URL` | URL do projeto Supabase; junto com a service role, ativa o estado persistente |
| `SUPABASE_SERVICE_ROLE_KEY` | Acesso ao Supabase pelo servidor (tabelas com RLS ligado e sem policies públicas) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SECRET_KEY`, `SUPABASE_ACCESS_TOKEN` | Listadas no `.env.example`; o código do app não as lê (o access token é do Supabase CLI) |

Sem chave de IA, o agente responde no modo regras (grátis). Sem as variáveis do Supabase, o estado compartilhado fica na memória do servidor.

### Banco (Supabase)

```bash
supabase link --project-ref <ref-do-seu-projeto>
supabase db push
```

As migrações ficam em `supabase/migrations`.

### Scripts

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção |
| `npm run start` | Serve o build de produção |
| `npm run lint` | ESLint (config core-web-vitals + TypeScript do Next) |

Ainda não há testes automatizados. Checagem antes de commitar: `npx tsc --noEmit && npx eslint src && npm run build`.

### Tags NFC

NTAG213: cada tag guarda só `https://<domínio>/t/<id>`. O significado de cada id fica em `TAGS` (`src/lib/data.ts`) e pode mudar sem regravar a tag. Gravação, leitura e segurança estão em [docs/03-tags-nfc.md](docs/03-tags-nfc.md).

## Estrutura do projeto

```text
src/
  app/                 Páginas e rotas de API (App Router)
    api/agent/         Endpoint do agente: roteador por regras + LLM com ferramentas
    api/state/         Estado compartilhado (painel ↔ celulares): GET retrato, POST ações
    api/feedback/      Envio validado da pesquisa de feedback
    t/[id]/            Página da tag (o que abre ao encostar o celular)
    org/  mapa/  agente/  perfil/  tags/   Painel, mapa, chat, perfil, gravador de tags
  components/          UI: AppShell, ActivityCard, Battery, MapView, AgentChat, VoiceCall, ProfileQuiz, FeedbackPrompt
  lib/
    engine.ts          Motor determinístico: relógio do festival, lotação simulada, rotas, recomendações
    agent-tools.ts     Ferramentas e prompt de sistema do LLM
    agent-fallback.ts  Respostas por regras (sem IA), usadas também offline no navegador
    llm.ts             Provedores OpenAI / Gemini, escolhidos pela chave presente
    server-store.ts    Estado compartilhado: Supabase ou memória
    client.ts          Hooks do cliente: polling, perfil no localStorage, cota de voz, Web Speech
    data.ts            Dados mock: locais, grafo de ruas, programação, personas, arquétipos, tags
public/sw.js           Service worker (shell offline e páginas visitadas)
supabase/migrations/   Schema SQL (tabelas de estado e feedback)
docs/                  Documentação do projeto, desenho do sistema e imagens
```

## Documentação

Arquitetura e design:

- [Arquitetura](docs/architecture.pt-BR.md) ([EN](docs/architecture.md)): componentes, fluxos, diagramas de sequência, modelo de dados, trade-offs
- [Design system](docs/design-system.pt-BR.md) ([EN](docs/design-system.md)): cores, tipografia, componentes, acessibilidade
- [Desenho do sistema](docs/SYSTEM_DESIGN.md) (EN): visão técnica e pendências para produção

Documentação original do projeto:

| Documento | Conteúdo |
|---|---|
| [Índice](docs/README.md) | Visão geral de todos os documentos |
| [01 — Pesquisa](docs/01-pesquisa.md) | Problema, gargalos, entrevistas, proto-personas e Matriz CSD |
| [02 — Solução e arquitetura](docs/02-solucao-e-arquitetura.md) | Conceito, telas, algoritmos, agente e dados |
| [03 — Tags NFC](docs/03-tags-nfc.md) | Como gravar, quais pontos e segurança |
| [04 — Painel da organização](docs/04-painel-organizacao.md) | Distribuição de fluxo e os limites éticos |
| [05 — Custos e negócio](docs/05-custos-e-negocio.md) | Estimativa com e sem IA, patrocínio e legado |
| [06 — Pitch e demo](docs/06-pitch-e-demo.md) | Roteiro de 3 e de 5 min, montagem da demo, perguntas prováveis |
| [07 — Roadmap](docs/07-roadmap.md) | Do ideathon ao Demoday e depois |
| [08 — Inspirações e validação de campo](docs/08-inspiracoes-e-validacao.md) | Referências e caminhada de campo |
| [09 — Estado atual e próximos passos](docs/09-estado-e-proximos-passos.md) | O que funciona, decisões, pendências, roteiro de teste |
| [Referências](docs/referencias/README.md) | Slides e infográfico da pesquisa |

## Limitações da POC

- A programação, a lotação e as coordenadas são simuladas ou aproximadas.
- O estado compartilhado é atualizado por polling a cada 3 s; o próximo passo é o Supabase Realtime.
- A cota de voz é controlada no navegador; em produção precisa ser no servidor, por usuário.
- `/org` e `POST /api/state` ainda não têm autenticação, e faltam testes automatizados e limites no servidor para chamadas de IA e feedback.
- As histórias dos prédios são conteúdo de demonstração e precisam passar pela curadoria.

## Roadmap

A partir de [docs/07-roadmap.md](docs/07-roadmap.md), [docs/09](docs/09-estado-e-proximos-passos.md) e [docs/SYSTEM_DESIGN.md](docs/SYSTEM_DESIGN.md):

- [ ] Proteger `/org` e `POST /api/state` com autenticação e limitar no servidor as chamadas de IA e de feedback
- [ ] Programação real do festival e coordenadas e acessos reais dos polos
- [ ] Levantamento em campo de piso, rebaixamentos de calçada e rampas laterais, com cadeirantes
- [ ] Supabase Realtime no lugar do polling, cota de voz no servidor, tags com URL assinada (HMAC)
- [ ] Limites de IA: teto de gasto geral, cota anônima por aparelho, IA liberada por passe assinado da tag
- [ ] Voltar com Libras (VLibras) carregado de forma isolada
- [ ] Servidor MCP (`/api/mcp`) com as 4 ferramentas do agente para Claude, apps do ChatGPT e Gemini CLI
- [ ] Bloqueios da CTTU em tempo real e reaproveitamento no Carnaval, São João e Olinda

## Licença

Ainda não há arquivo de licença, então todos os direitos ficam reservados por padrão.

## Autor

**Paul Pessoa** — Frontend Engineer, Brasil

- GitHub: [@paulpessoa](https://github.com/paulpessoa)
- LinkedIn: [linkedin.com/in/paulmspessoa](https://linkedin.com/in/paulmspessoa)
