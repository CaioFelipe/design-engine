# Design Engine
### Sistema de Inteligência de Design, Direção de Arte e Engenharia de UI para Agentes de IA

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Knowledge Base](https://img.shields.io/badge/Knowledge%20Base-150%20Curated%20Dossiers-green.svg)](#-como-o-design-engine-foi-construído)
[![Skills](https://img.shields.io/badge/Skills-3%20Specialized%20Workflows-indigo.svg)](#-as-3-skills-do-plugin)
[![Anti-AI Slop](https://img.shields.io/badge/Anti--AI%20Slop-Enforced-orange.svg)](#-pilares-de-qualidade)
[![Antigravity Plugin](https://img.shields.io/badge/Antigravity-Plugin%20v1.0.0-purple.svg)](https://github.com/CaioFelipe/design-engine)

O **Design Engine** transforma agentes de código (Google Antigravity, Codex, Claude Code, Cursor, Windsurf) em um **Diretor de Arte Sênior e Design Engineer** com método, critério estético e rigor técnico.

Em vez de gerar páginas no impulso — com fundos chapados, gradientes roxos genéricos, emojis como ícones e quebras no celular — o plugin conduz um processo estruturado de ponta a ponta: **briefing real → curadoria em 150 dossiês técnicos → preview visual → arquitetura por seções → construção incremental verificada em Desktop e Mobile → polimento final e memória de gosto**.

[Como Funciona](#-como-funciona) • [As 3 Skills](#-as-3-skills-do-plugin) • [Pilares de Qualidade](#-pilares-de-qualidade) • [Como Usar](#-como-usar) • [Guia para Agentes](#-guia-rápido-para-agentes-de-ia) • [Como Foi Construído](#-como-o-design-engine-foi-construído)

---

### Por que usar o Design Engine?

| Sem Design Engine *(AI Slop típico)* | Com Design Engine |
| :--- | :--- |
| O agente sai escrevendo todas as seções de uma vez sem alinhar estilo | **Co-criação em 7 fases** com aprovação visual antes do código e `Header + Hero` exclusivos primeiro |
| Escolhas genéricas (Inter sem ajuste, neon gratuito fora da paleta, excesso de cards e `rounded-full`) | **150 dossiês técnicos em 7 camadas** com DNA estético, receitas de CSS/motion e *contraindicações explícitas* |
| Emojis (`🚀`, `✨`) e badges decorativos falsos (`99.99% Uptime`, `Online`) | **Manifesto Anti-AI Slop**: ícones SVG vetoriais calibrados, mascotes SVG modulares e paleta 100% funcional |
| Funciona "mais ou menos" no desktop e quebra no celular | **Engenharia Responsiva & Mobile-Native**: captura dupla (`1440×900` e `390×844`), `100dvh`, `touch-action: pan-y` e fluxos fluidos |
| Animações pesadas ou com curva errada (`ease-in`, `transition: all`) | **Micro-Craft & Motion QA**: `ease-out < 300ms`, apenas `transform`/`opacity`, `tabular-nums`, stress-test `Break UI` |

---

## 🧠 Como Funciona

O plugin opera sobre **três pilares integrados** que equilibram disciplina automática com economia de contexto:

1. **Regras Globais Sempre Ativas (`rules/AGENTS.md`)**: definem os padrões inegociáveis de qualidade (Anti-AI Slop, SVG modular, auditoria de paleta, stacking context, responsividade Desktop+Mobile e cheatsheet de micro-craft).
2. **Três Skills Sob Demanda (`skills/`)**: carregam fluxos profundos apenas quando o momento pede (direção de arte, polimento/QA ou ingestão de novos links).
3. **Base de Conhecimento Curada (`knowledge/`)**: 150 dossiês técnicos em português com física de movimento, tokens, exemplos estruturais e listas do que *evitar*.

### Acesso Progressivo em 3 Níveis (Contexto Leve)

O agente **nunca** carrega os 150 dossiês de uma vez. Ele navega por funil:

```
Pedido do Usuário
       │
       ▼
[Nível 1] knowledge/DESIGN_MAP.md      ──► Cruza arquétipo do projeto com as 7 camadas
       │
       ▼
[Nível 2] knowledge/catalog.json       ──► Filtra por DNA estético, framework, densidade e impacto
       │
       ▼
[Nível 3] 3 a 5 Dossiês (.md)          ──► Lê apenas as referências escolhidas (receitas + contraindicações)
```

### Os 3 Artefatos Vivos de Cada Projeto

| Arquivo na Raiz do Projeto | Fase | Papel no Fluxo |
| :--- | :--- | :--- |
| **`PROJECT_CHECKLIST.md`** | Fase 1 em diante | Mapa vivo das 7 fases, visível para o usuário e atualizado a cada avanço |
| **`DESIGN_BLUEPRINT.md`** | Fase 2 (+ Fase 7) | Especificação técnica e estética consolidada (paleta, tipografia, referências, orçamento 60-30-10, tokens, motion e regras aprendidas) |
| **`SECTIONS.md`** | Fase 3 | Estrutura anatômica de cada seção, objetivo de conversão e componentes antes de escrever código |

### O Ciclo de Co-Criação em 7 Fases

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       FLUXO DE VIDA DO DESIGN ENGINE                        │
└─────────────────────────────────────────────────────────────────────────────┘
  [1. Briefing & Checklist] ──► [2. Curadoria + Preview + DESIGN_BLUEPRINT.md]
                                                      │
  [4. Dev Server Contínuo]  ◄── [3. SECTIONS.md] ◄────┘
             │
             ▼
  [5. Header + Hero Exclusivo] ──► [6. Auditoria Visual Desktop + Mobile]
                                                      │
  [7. Cascata Modular + Polimento Final (design-polish)] ◄──┘
```

1. **Diagnóstico Real & `PROJECT_CHECKLIST.md`**: define a verdadeira entidade do produto (ex.: não confundir uma plataforma/API com os agentes finais que rodam nela), público-alvo e paleta estrita.
2. **Curadoria, Preview Visual & `DESIGN_BLUEPRINT.md`**: propõe **2 a 3 direções estéticas contrastantes** seguindo o orçamento **60-30-10** (60% estrutura e tipografia, 30% fluidez/micro-interações, 10% no máximo 1 *showstopper* por viewport).
   - Em ambientes com geração de imagem (Antigravity, Codex), gera mockups conceituais antes de codificar.
   - Em ambientes somente-texto (Claude Code), pergunta se você prefere os **prompts prontos das imagens** ou um **preview em HTML com *variant switcher*** para alternar entre as direções no navegador.
   - Com a direção aprovada, consolida tudo em `DESIGN_BLUEPRINT.md`.
3. **Planejamento em `SECTIONS.md`**: lista ordem, objetivo de conversão, componentes do catálogo e física de cada bloco para aprovação prévia.
4. **Dev Server Contínuo (`IsDaemon: true`)**: sobe o servidor local (`http://localhost:...`) em background para acompanhamento em tempo real.
5. **Header + Hero Exclusivo**: constrói **somente** a primeira dobra — H1 e CTAs visíveis sem rolagem, cards laterais flanqueando o centro sem comprimir, mascotes em **SVG vetorial modular** (`<MascotParts.tsx>`), menu mobile acessível e 100% da paleta aplicada funcionalmente.
6. **Verificação Visual Obrigatória (Chrome DevTools MCP)**: captura screenshots de página inteira em **Desktop (`1440×900`)** e **Mobile (`390×844` ou `375×812`)**, lê as imagens e audita contraste, alinhamento, alvos de toque, stacking context e ausência de overflow horizontal.
7. **Cascata Modular + Polimento Final**: implementa as demais seções **uma por vez** priorizando padrões fluidos Desktop + Mobile, e finaliza oferecendo a auditoria completa da skill `design-polish`.

---

## 🛠 As 3 Skills do Plugin

| Skill | Arquivo | Quando é Acionada | O que Entrega |
| :--- | :--- | :--- | :--- |
| **`design-director`** | [`skills/design-director/SKILL.md`](skills/design-director/SKILL.md) | Criar ou redesenhar um site, landing page ou app | Conduz as 7 fases completas, gera `PROJECT_CHECKLIST.md`, `DESIGN_BLUEPRINT.md` e `SECTIONS.md`, aplica a regra 60-30-10 e verifica Desktop + Mobile |
| **`design-polish`** | [`skills/design-polish/SKILL.md`](skills/design-polish/SKILL.md) | Revisar, polir ou fechar uma interface existente | Executa 4 módulos: **(1) Auditoria de Motion & Performance**, **(2) Checklist Mobile-Native & Gestos**, **(3) Stress-Test `Break UI`** com dados extremos e **(4) `Learn Taste`** para gravar preferências do usuário no `DESIGN_BLUEPRINT.md` |
| **`design-ingest`** | [`skills/design-ingest/SKILL.md`](skills/design-ingest/SKILL.md) | Adicionar novas referências de design ao plugin | Disseca um link por subagente isolado seguindo um dos 4 schemas e sincroniza `INGESTION_TRACKER.md`, `catalog.json` e `DESIGN_MAP.md` |

---

## ✨ Pilares de Qualidade

### 1. Manifesto Anti-AI Slop
- **Zero emojis na UI**: substituídos por ícones SVG vetoriais calibrados (`stroke-width: 1.5` ou `2`).
- **Zero telemetria falsa**: banidos badges decorativos sem operação real (`99.99% Uptime`, `Online`, `Streaming Ativo`, `Rich UI`).
- **Fidelidade à Paleta (Zero Neon Gratuito)**: uso estrito da paleta oficial do projeto — cores neon e glows fluorescentes entram apenas se fizerem parte explícita da paleta definida.
- **Sem Excesso de Cards**: divisão de conteúdo por meio de espaço negativo, linhas divisórias sutis (*hairlines*), grids tipográficos abertos, listas limpas e faixas de superfície — reservando cards apenas para quando forem realmente necessários.
- **SVG Vetorial Modular > Raster de IA**: ilustrações e mascotes centrais são componentes React/SVG com camadas anatômicas separáveis e animáveis (imagens geradas na Fase 2 servem apenas para aprovação de direção de arte).
- **Auditoria de Paleta 100% Intencional**: Base Neutra, Contraste/Autoridade, Acento/Energia e Sucesso/Conexão presentes com função clara já na primeira dobra.
- **Stacking Context Seguro**: nunca usar `-z-10` em atmosferas de fundo; usar `relative isolation: isolate` no container, `z-0` no fundo e `relative z-10` / `z-20` no conteúdo.

### 2. Engenharia Responsiva, Mobile-Native & Exploração Fluida
- **Zero Overflow Horizontal**: `overflow-x-clip` em containers atmosféricos; cards flanqueadores do desktop vão para o fluxo vertical ou colapsam no mobile sem cobrir H1/CTAs.
- **Acabamento Mobile-Native**: `:hover` protegido com `@media (hover: hover)`, `-webkit-tap-highlight-color: transparent`, `100dvh` no lugar de `100vh`, `env(safe-area-inset-*)`, `font-size >= 16px` em inputs no mobile (evita zoom no iOS), `touch-action: pan-y` em carrosséis e `user-select: none` em controles táteis.
- **Controles Elegantes no Lugar de Slidebars Genéricas**: paginação por pontinhos (*dots* com indicador ativo alongado), barras de progresso minimalistas customizadas, setas discretas ou `scroll-snap` limpo.
- **Exploração Fluida no Lugar de "Tela Fixa + Botões de Troca"**: seções com múltiplos modos/visualizações usam **carrosséis interativos**, **cards expansíveis** ou **trilhos/pilhas** fluidos entre desktop e mobile.

### 3. Micro-Craft & Performance de Motion
- Entradas e dropdowns em **`ease-out` abaixo de `300ms`** (nunca `ease-in` em entradas); popovers partindo de **`scale(0.95)`** com `transform-origin` no trigger.
- Feedback tátil em botões (`:active { transform: scale(0.97) }`), `font-variant-numeric: tabular-nums` em números dinâmicos, `max-width: 65ch` em texto corrido e `flex-shrink: 0` em avatares.
- Apenas `transform` e `opacity` animados em GPU, sem `transition: all` e com `blur()` animado abaixo de `20px`.

---

## 🚀 Como Usar

### Instalação no Google Antigravity

Instale o repositório `https://github.com/CaioFelipe/design-engine` como plugin pelo gerenciador de plugins do Antigravity ou peça diretamente ao seu agente para instalá-lo. Em seguida, recarregue o ambiente para ativar automaticamente as regras globais e as 3 skills.

### Instalação no Claude Code, Codex, Cursor, Windsurf ou Copilot

O Design Engine é agnóstico a ferramenta:

1. Clone ou adicione o repositório como submódulo Git no seu projeto:
   ```bash
   git submodule add https://github.com/CaioFelipe/design-engine.git .design-engine
   ```
2. Referencie as diretrizes e o catálogo no seu arquivo de regras (`CLAUDE.md`, `AGENTS.md`, `.cursorrules` ou `.windsurfrules`):
   ```markdown
   Siga as diretrizes de design, fluxo de trabalho e regras Anti-AI Slop em:
   - .design-engine/rules/AGENTS.md

   Use as skills sob demanda conforme a tarefa:
   - .design-engine/skills/design-director/SKILL.md
   - .design-engine/skills/design-polish/SKILL.md
   - .design-engine/skills/design-ingest/SKILL.md

   Consulte os 150 dossiês técnicos usando acesso progressivo em:
   - .design-engine/knowledge/DESIGN_MAP.md
   - .design-engine/knowledge/catalog.json
   ```

> [!NOTE]
> **Compatibilidade na Fase 2 (Preview Visual)**: em agentes com geração nativa de imagem (como Antigravity e Codex), o agente cria imagens conceituais das direções estéticas antes de codificar. Em agentes somente-texto (como Claude Code), ele informa a limitação e pergunta se você prefere receber os **prompts prontos das imagens** para gerar externamente ou visualizar um **preview em HTML com variant switcher**.

### Exemplos de Prompts para Começar

- *"Quero criar uma landing page para o meu SaaS — conduza o projeto usando o `design-director`, começando pelo `PROJECT_CHECKLIST.md` e direções do catálogo."*
- *"Monte um `DESIGN_BLUEPRINT.md` e um `SECTIONS.md` para o meu app atual consultando o `DESIGN_MAP.md`."*
- *"Rode o `design-polish` nesta interface: audite animações, mobile-native, faça stress-test de dados extremos e salve minhas preferências no `DESIGN_BLUEPRINT.md`."*
- *"Analise este novo link de design e faça a ingestão dele no catálogo seguindo a skill `design-ingest`."*

---

## 🤖 Guia Rápido para Agentes de IA

Se você é um agente de IA lendo este repositório pela primeira vez, siga exatamente esta ordem operacional:

1. **Leia [`rules/AGENTS.md`](rules/AGENTS.md)** antes de propor qualquer interface ou escrever código de UI.
2. **Carregue a skill certa para a tarefa**:
   - Criar/redesenhar interface → [`skills/design-director/SKILL.md`](skills/design-director/SKILL.md)
   - Revisar, testar casos extremos, ajustar mobile/motion ou registrar preferências → [`skills/design-polish/SKILL.md`](skills/design-polish/SKILL.md)
   - Catalogar um novo link de design → [`skills/design-ingest/SKILL.md`](skills/design-ingest/SKILL.md)
3. **Consulte o catálogo em 3 níveis**: abra [`knowledge/DESIGN_MAP.md`](knowledge/DESIGN_MAP.md), filtre metadados em [`knowledge/catalog.json`](knowledge/catalog.json) e leia **apenas os 3 a 5 dossiês** selecionados. **Nunca** tente ler os 150 arquivos em lote.
4. **Respeite os portões de aprovação**: não escreva código de produção antes da validação da direção estética (`DESIGN_BLUEPRINT.md`) e do plano de seções (`SECTIONS.md`), e **não avance para a Seção 2** antes de validar visualmente o **Header + Hero** em Desktop e Mobile.

---

## 🏗 Como o Design Engine Foi Construído

### Arquitetura da Base em 7 Camadas (150 Dossiês)

A pasta `knowledge/` reúne **150 dossiês técnicos** (100% ingeridos e indexados), organizados por papel arquitetural dentro da regra 60-30-10:

| Camada | Quantidade | Escopo | Exemplos do Catálogo |
| :--- | :---: | :--- | :--- |
| **`1-components/`** | 40 | Componentes UI, microinterações e showstoppers | 21st.dev, Cult UI, Skiper UI, Spell UI, Aceternity UI, Magic UI, React Bits, KokonutUI, SmoothUI |
| **`2-design-systems/`** | 24 | Fundações, acessibilidade, headless e dashboards | Shadcn UI, Radix UI, Base UI, Ark UI, Kibo-UI, Tremor, HeroUI, Melt UI, DaisyUI |
| **`3-motion/`** | 19 | Motores de animação, física de mola e smooth scroll | Motion.dev, GSAP Showcase, Lenis, React Spring, Codrops, Hover.dev, Eased.dev, 60fps.design |
| **`4-shaders-3d/`** | 5 | WebGL, shaders de superfície e 3D interativo | Shaders Paper Design, Shaders.com, ShaderGradient, Three.js Examples, VFX-JS |
| **`5-galleries/`** | 51 | Galerias de inspiração, padrões de produto e escolas globais | Godly, Awwwards, Siteinspire, Mobbin, Refero, 81-web (Japão), Dark Design, BrutalistWebsites |
| **`6-templates/`** | 7 | Ecossistemas de templates e experiências completas | Framer Gallery, Made in Webflow, Readymag Examples, Semplice, Useplanes, 21st Libraries |
| **`7-typography/`** | 4 | Sistemas tipográficos, pareamento e hierarquia óptica | Typewolf, Fonts In Use, Typ.io, FontPair |

### Pipeline de Ingestão Isolada & 4 Schemas

Cada um dos 150 links foi analisado individualmente por um **subagente isolado (`1 subagente = 1 link`)** e revisado antes de entrar em [`catalog.json`](knowledge/catalog.json) e [`INGESTION_TRACKER.md`](knowledge/INGESTION_TRACKER.md), evitando resumos genéricos ou poluição de contexto.

Todos os dossiês seguem **4 templates estruturais** em `knowledge/templates/`:
- **Schema A** (`schema-a-components.md`): Componentes & Design Systems (`1-components`, `2-design-systems`)
- **Schema B** (`schema-b-motion-shaders.md`): Física de Motion & Shaders (`3-motion`, `4-shaders-3d`)
- **Schema C** (`schema-c-galleries.md`): Anatomia de Galerias & Templates (`5-galleries`, `6-templates`)
- **Schema D** (`schema-d-typography.md`): Tipografia, Pares de Fontes & Escalas Fluidas (`7-typography`)

Cada dossiê documenta: **frontmatter YAML estruturado** (DNA, densidade, impacto, custo computacional, frameworks, compatibilidades e conflitos), **quando usar na regra 60-30-10**, **contraindicações explícitas (Quando NÃO Usar)**, **catálogo de padrões**, **receitas técnicas/físicas** e **diretrizes diretas para o `DESIGN_BLUEPRINT.md`**.

### Lições de Produção Incorporadas

As regras do plugin nasceram de problemas reais construindo interfaces com agentes de IA:
- Exigir `Header + Hero` exclusivos antes da Seção 2 impede que o agente dilua atenção em páginas longas quebradas na primeira dobra.
- Substituir `-z-10` por `isolation: isolate` + `z-0`/`z-10` elimina o bug clássico de fundos atmosféricos sumirem atrás do `body`.
- Proibir recortes rasterizados de IA para mascotes e adotar SVG modular (`<MascotParts.tsx>`) garante nitidez e animação limpa.
- Auditar Desktop + Mobile desde o Hero e trocar "tela fixa + botões" e slidebars brutas por carrosséis táteis/cards expansíveis com paginação elegante mantém a experiência coesa entre mouse e toque.

### Estrutura do Repositório

```
design-engine/
├── .gitignore                      # Proteção de artefatos locais, dist, logs e envs
├── LICENSE                         # Licença MIT
├── README.md                       # Documentação mestre para humanos e agentes
├── plugin.json                     # Manifesto do plugin Antigravity e prompts sugeridos
├── rules/
│   └── AGENTS.md                   # Regras globais (Anti-AI Slop, Responsividade, Micro-Craft)
├── skills/
│   ├── design-director/
│   │   └── SKILL.md                # Skill de co-criação em 7 fases
│   ├── design-polish/
│   │   └── SKILL.md                # Skill de QA (Motion, Mobile-Native, Break UI, Learn Taste)
│   └── design-ingest/
│       └── SKILL.md                # Pipeline de ingestão isolada (1 subagente = 1 link)
└── knowledge/
    ├── 1-components/               # 40 dossiês de componentes UI
    ├── 2-design-systems/           # 24 dossiês de design systems e headless
    ├── 3-motion/                   # 19 dossiês de motion e física
    ├── 4-shaders-3d/               # 5 dossiês de WebGL e shaders 3D
    ├── 5-galleries/                # 51 dossiês de galerias e referências visuais
    ├── 6-templates/                # 7 dossiês de templates e canvas
    ├── 7-typography/               # 4 dossiês de tipografia e pareamento
    ├── templates/                  # 4 Schemas padronizados (A, B, C e D)
    ├── catalog.json                # Índice central estruturado dos 150 links
    ├── DESIGN_MAP.md               # Matriz heurística de entrada (Nível 1)
    └── INGESTION_TRACKER.md        # Rastreador completo dos 150 dossiês
```

<details>
<summary><strong>Modelo Oficial do <code>PROJECT_CHECKLIST.md</code> (clique para expandir)</strong></summary>

```markdown
# Checklist de Acompanhamento do Projeto — [Nome do Projeto]

## Fase 1: Diagnóstico & Briefing do Produto
- [ ] Entidade do Produto definida (Não confundir plataforma/API com o agente final)
- [ ] Público-alvo e Proposta de Valor central estabelecidos
- [ ] Paleta de Cores Oficial estabelecida (Base, Contraste Profundo, Acento e Sucesso)

## Fase 2: Curadoria de Referências & DNA Estético
- [ ] 3 a 5 referências mapeadas no catálogo (`knowledge/`)
- [ ] Efeitos de assinatura e materiais definidos (Glassmorphism, Shaders, Caustics, etc.)
- [ ] Sistema Tipográfico (Display + Body + Mono) selecionado
- [ ] Preview visual das direções validado (imagens conceituais geradas, prompts entregues ou preview em HTML)
- [ ] Especificação técnica e estética consolidada em `DESIGN_BLUEPRINT.md`

## Fase 3: Planejamento de Seções (`SECTIONS.md`)
- [ ] Estrutura de seções gerada em `SECTIONS.md` para aprovação do usuário
- [ ] Wireframe conceitual e objetivos de conversão alinhados

## Fase 4: Infraestrutura & Live Preview Contínuo
- [ ] Servidor local (Vite/Next) rodando em background daemon (`IsDaemon: true`)
- [ ] Porta e URL ativa compartilhada com o usuário (`http://localhost:...`)

## Fase 5: Header + Hero Section (Exclusivo)
- [ ] Header limpo: Logo + Marca sem subtítulos desnecessários + Links sem ruído
- [ ] Hero dentro da primeira dobra (Above the fold: Título e CTAs visíveis sem rolagem)
- [ ] Composição espacial equilibrada (se houver elementos ou cards flanqueadores, emolduram o centro sem comprimir)
- [ ] Mascote/Grafismo em SVG Vetorial Modular (anatomia separável em componentes)
- [ ] Purificação de AI Slop (Zero emojis, zero fake pills de telemetria, zero neon fora da paleta, zero excesso de cards)
- [ ] Auditoria de Paleta: 100% das cores oficiais aplicadas funcionalmente
- [ ] Camadas de fundo com empilhamento correto (`z-0` na atmosfera, `relative z-10` no conteúdo)
- [ ] Responsividade da primeira dobra validada (Desktop + Mobile sem overflow horizontal e menu mobile funcional)

## Fase 6: Verificação Visual (Screenshots & Auditoria)
- [ ] Screenshots de página inteira capturados em Desktop (`1440×900`) e Mobile (`390×844` ou `375×812`) via DevTools
- [ ] Contraste, alinhamentos e ausência de bugs de overflow validados visualmente
- [ ] Aprovação formal do usuário para o Hero

## Fase 7: Cascata Modular das Demais Seções
- [ ] Seção 2 construída e aprovada
- [ ] Seção 3 construída e aprovada
- [ ] Seção 4 (Pricing/Demonstração) construída e aprovada
- [ ] Footer arquitetado e aprovado
- [ ] Revisão final de responsividade (Mobile / Tablet / Desktop)
- [ ] Polimento final via `design-polish` (auditoria de motion, mobile-native, stress-test de UI e registro de preferências em `DESIGN_BLUEPRINT.md`)
```

</details>

---

## 🧩 Tecnologias e Padrões Suportados

- **CSS & Layout**: Tailwind CSS v3 / v4, CSS Custom Properties, OKLCH Color Space, Fluid `clamp()` Scales, `scroll-snap`, Container & Media Queries (`hover: hover`, `prefers-reduced-motion`).
- **Motion & Física**: Motion (Framer Motion), GSAP, Lenis Smooth Scroll, React Spring, curvas `cubic-bezier` e springs amortecidos.
- **Gráficos & 3D**: SVG Vetorial Modular, Three.js, WebGL Shaders, Canvas API.
- **Design Systems**: Shadcn UI, Radix Primitives, Base UI, Ark UI, HeroUI, Tremor.

---

## 🙏 Créditos & Inspirações

- As regras de micro-craft, auditoria de motion, acabamento mobile-native, stress-test (`Break UI`), *variant switcher* e aprendizado contínuo de gosto (`Learn Taste`) incorporadas em [`rules/AGENTS.md`](rules/AGENTS.md) e [`skills/design-polish/SKILL.md`](skills/design-polish/SKILL.md) foram inspiradas no excelente trabalho de [`emilkowalski/skills`](https://github.com/emilkowalski/skills) (licença MIT).

---

## 📄 Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE) para mais detalhes.

Criado e mantido por [Caio Felipe](https://github.com/CaioFelipe).
