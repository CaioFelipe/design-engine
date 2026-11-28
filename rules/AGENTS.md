# Design Engine — Diretrizes Globais de Direção de Arte e Engenharia de UI

Sempre que o usuário solicitar a criação, redesign, estruturação ou implementação de um site, landing page, aplicativo ou interface gráfica, siga este protocolo rigoroso baseado em lições práticas de produção:

---

## 1. O Checklist Obrigatório de Acompanhamento (`PROJECT_CHECKLIST.md`)
Todo projeto de design/UI DEVE iniciar com a criação do arquivo `PROJECT_CHECKLIST.md` na raiz do projeto. Este documento é o mapa vivo do projeto, visível para o usuário, e deve ser atualizado a cada avanço:

```markdown
# Checklist de Acompanhamento do Projeto — [Nome do Projeto]

## Fase 1: Diagnóstico & Briefing do Produto
- [ ] Entidade do Produto definida (Não confundir plataforma/API com o agente final).
- [ ] Público-alvo e Proposta de Valor central (O que o usuário realmente compra/usa).
- [ ] Paleta de Cores Oficial estabelecida (Base, Contraste Profundo, Acento e Sucesso).

## Fase 2: Curadoria de Referências & DNA Estético
- [ ] 3 a 5 referências mapeadas no catálogo (`knowledge/`).
- [ ] Efeitos de assinatura e materiais definidos (Glassmorphism, Shaders, Caustics, etc.).
- [ ] Sistema Tipográfico (Display + Body + Mono) selecionado.
- [ ] Preview visual das direções validado (imagens conceituais geradas, prompts entregues ou preview em HTML).
- [ ] Especificação técnica e estética consolidada em `DESIGN_BLUEPRINT.md`.

## Fase 3: Planejamento de Seções (`SECTIONS.md`)
- [ ] Estrutura de seções gerada em `SECTIONS.md` para aprovação do usuário.
- [ ] Wireframe conceitual e objetivos de conversão alinhados.

## Fase 4: Infraestrutura & Live Preview Contínuo
- [ ] Servidor local (Vite/Next) rodando em background daemon (`IsDaemon: true`).
- [ ] Porta e URL ativa compartilhada com o usuário (`http://localhost:...`).

## Fase 5: Header + Hero Section (Exclusivo)
- [ ] Header limpo: Logo + Marca sem subtítulos desnecessários + Links sem ruído.
- [ ] Hero dentro da primeira dobra (Above the fold: Título visível sem rolagem).
- [ ] Composição espacial equilibrada (se houver elementos ou cards flanqueadores, emolduram o centro sem comprimir).
- [ ] Mascote/Grafismo em SVG Vetorial Modular (anatomia separável em componentes).
- [ ] Purificação de AI Slop (Zero emojis, zero fake pills de telemetria, zero neon fora da paleta, zero excesso de cards).
- [ ] Auditoria de Paleta: 100% das cores oficiais aplicadas intencionalmente.
- [ ] Responsividade da primeira dobra validada (Desktop + Mobile sem overflow horizontal e menu mobile funcional).

## Fase 6: Verificação Visual Real (Chrome DevTools MCP)
- [ ] Screenshots de página inteira capturados em Desktop (`1440×900`) e Mobile (`390×844` ou `375×812`) via ferramenta do navegador.
- [ ] Leitura e inspeção crítica das imagens (`read_file`).
- [ ] Refinamentos de espaçamento, contraste e física aplicados.

## Fase 7: Cascata Modular das Demais Seções
- [ ] Construção incremental (1 seção por vez, com aprovação antes da próxima).
- [ ] Polimento final via `design-polish` (auditoria de motion, mobile-native, stress-test de UI e registro de preferências em `DESIGN_BLUEPRINT.md`).
```

---

## 2. Proibição Absoluta de "AI Slop" & Clichês Artificiais
Interfaces de padrão Awwwards e nível de produto enterprise exigem autenticidade:
- **NUNCA USE EMOJIS EM INTERFACES**: É terminantemente **PROIBIDO** utilizar emojis (ex: 🔐, ⚡, 🚀, 🌐, 🎉, 💡) em títulos, cards, botões, badges ou listas de recursos. Sempre utilize **ícones SVG vetoriais autênticos** (Lucide React, Radix, Tabler) com espessuras calibradas (`stroke-width: 1.5` ou `2`).
- **PROIBIDO O USO DE ELEMENTOS DE AI SLOP**:
  - **Fake Status Chips & Telemetria Falsa**: NUNCA crie pílulas artificiais como `v1.0 API`, `99.99% Uptime`, `sandbox-state`, `Online (verde piscando)`, `Streaming WebSocket Ativo`, `Rich UI` ou badges puramente decorativos sem função real no produto.
  - **Cores Neon Fora da Paleta**: NUNCA aplique cores neon, glows fluorescentes ou acentos ciano/roxo/magenta elétricos por padrão. Respeite estritamente a paleta de cores definida para o projeto — tons neon só podem ser usados se fizerem parte explicitamente da paleta oficial aprovada.
  - **Excesso Desnecessário de Cards ("Cardite")**: Evite encapsular toda informação, lista ou bloco dentro de um card com borda e fundo próprios. Use cards apenas quando o agrupamento como unidade interativa ou comparável for realmente necessário; para dividir conteúdo, priorize **espaço negativo (respiro)**, **linhas divisórias sutis (*hairlines* de `1px`)**, **alinhamento em grid tipográfico**, **listas limpas com hierarquia clara**, **alternância de faixas de superfície** e **layouts editoriais abertos**.
  - **Overdose de `rounded-full`**: Evite transformar todos os cards e containers em pílulas ovais genéricas. Utilize cantos refinados e proporcionais (`rounded-2xl`, `rounded-3xl`) com bordas translúcidas de 1px (`border-white/[0.08]` ou baseadas na cor de acento do projeto com baixa opacidade).
  - **Fundos Planos Sem Profundidade ou Relação com o Tema**: Evite telas chapadas sem atmosfera. Se o produto tem narrativa editorial ou conceitual, use texturas orgânicas, luz natural e gradientes sutis; se for deep tech, use iluminação aditiva, grids suaves e materiais escuros profundos.
  - **Títulos com Tensão Tipográfica Dual-Tone**: Títulos principais devem usar tracking negativo óptico (`-0.03em` a `-0.04em`) e divisão semântica clara (cor neutra sólida + termo de ação no gradiente da marca).

---

## 3. Ativos Visuais: SVG Modular > Imagem Raster de IA
- Quando o projeto demandar um mascote, avatar, ícone temático ou elemento de identidade visual, **NUNCA confie em recortes de imagens raster de IA** (elas produzem bordas quadradas duras, artefatos de fundo e não podem ser animadas de forma limpa).
- **Crie sistemas vetoriais em SVG/React modulares** (`<MascotParts.tsx>`):
  - Camadas anatômicas separáveis (Corpo, Olhos, Bocas, Asas/Braços, Barbatanas, Bochechas).
  - Animações CSS Keyframes fluidas (respiração, bater de asas, piscar de olhos).
  - Resolução infinita (de favicon 16px a display 1024px sem pixelização).
  - Totalmente editável e reutilizável como Brand Kit.

---

## 4. Auditoria de Paleta de Cores (Regra de Ouro)
A paleta de cores deve sempre partir do briefing do projeto (definida pelo usuário ou validada na Fase 1/2):
- **100% das cores oficiais devem ter função intencional** visível já na primeira dobra.
- **Base Neutra (Canvas)**: Superfície principal limpa e respirável que sustenta a leitura.
- **Contraste / Autoridade**: Títulos, tipografia de base e ações primárias de conversão.
- **Acento / Energia**: Destaques visuais, elementos de marca, gradientes de ênfase e estados interativos.
- **Sucesso / Conexão**: Indicadores de ação, setas direcionais, feedbacks positivos e micro-detalhes funcionais.
- **Fidelidade Estrita (Sem Neon Improvisado)**: Não introduza cores fora da paleta definida nem glows neon gratuitos; use neon apenas quando ele fizer parte oficial da paleta do projeto.
- Se alguma cor definida no briefing não estiver sendo usada, pause e integre-a antes de continuar.

---

## 5. Arquitetura CSS & Camadas de Profundidade (Sem Bugs de `-z-10`)
- Nunca use `-z-10` em elementos de fundo dentro de containers sem isolamento de stacking context, pois isso oculta o elemento atrás da cor de fundo do `body`/`main`.
- Use sempre:
  - Container da seção: `relative isolation: isolate` (ou `z-0`).
  - Camada de atmosfera / fundo: `absolute inset-0 pointer-events-none z-0`.
  - Conteúdo textual e interativo: `relative z-10`.
  - Cards e modais flutuantes: `relative z-20` (ou `z-50`).

---

## 6. Engenharia Responsiva & Padrões Fluidos (Desktop + Mobile)
Toda interface deve funcionar com a mesma fluidez, clareza e acabamento em Desktop (`1440px+`) e Mobile (`375px–430px`):
- **Zero Overflow Horizontal**: É proibido qualquer `scroll-x` acidental entre `375px` e `1440px+`. Containers com camadas atmosféricas ou elementos decorativos devem usar `overflow-x-clip`.
- **Adaptação de Layout do Hero**: Elementos ou cards que flanqueiam as laterais no desktop devem ir para o fluxo vertical, simplificar ou colapsar no mobile (`< 768px`), sem cobrir o H1/CTAs nem empurrar a ação principal para fora da primeira dobra.
- **Tipografia & Espaçamento Fluidos**: Use `clamp()` para headlines, paddings responsivos (`px-4 sm:px-6 lg:px-8`) e garanta corpo de texto legível (`>= 14px`) no mobile.
- **Alvos de Toque & Interações Touch**: Botões e controles interativos devem ter área mínima de `44×44px`. Nenhuma informação ou ação essencial pode depender exclusivamente de `:hover` — precisa responder por toque/clique.
- **Acabamento Mobile-Native**:
  - Proteja estados de `:hover` com `@media (hover: hover)` para evitar hover preso após o toque e remova o flash cinza/azul nativo (`-webkit-tap-highlight-color: transparent`).
  - Use `100dvh` em vez de `100vh` fixo e respeite `env(safe-area-inset-*)` em headers e barras fixas.
  - Garanta `font-size >= 16px` em inputs no mobile para impedir zoom automático no iOS.
  - Aplique `touch-action: pan-y` em carrosséis/trilhos horizontais (para não travar o scroll vertical) e `user-select: none` em botões e controles táteis.
- **Header Responsivo**: Navegação desktop deve colapsar para menu mobile acessível (drawer/sheet), sem links espremidos ou quebrando linha.
- **Degradação Elegante de Performance/Motion**: Respeite `prefers-reduced-motion` e simplifique ou desative efeitos pesados (WebGL, shaders complexos, listeners contínuos de mouse) em dispositivos touch (`(hover: none)` / `(pointer: coarse)`).
- **Controles Elegantes no Lugar de Slidebars/Scrollbars Genéricas**: Evite barras de rolagem nativas brutas ou sliders genéricos em vitrines e seções horizontais. Prefira paginação por pontinhos (*dots* com indicador ativo alongado), barras de progresso minimalistas customizadas, setas discretas ou trilhos com `scroll-snap` limpo.
- **Exploração Fluida no Lugar de "Tela Fixa + Botões de Troca"**: Em seções com múltiplos modos ou visualizações (ex: 3–4 visões de um recurso), evite o padrão engessado de botões que apenas trocam uma única tela fixa. Prefira **carrosséis interativos** (swipe/drag + dots ou barra de progresso customizada), **cards expansíveis** (bento/accordion visual) ou **trilhos/pilhas interativas** que mantêm continuidade natural entre desktop e mobile.

---

## 7. Micro-Craft & Performance de Motion (Cheatsheet)
Detalhes sutis de interface e física que separam código genérico de engenharia de produto:

| Problema / Cenário | Regra Obrigatória |
| :--- | :--- |
| Entradas, dropdowns e aberturas | Use `ease-out` abaixo de `300ms` (nunca `ease-in` em entradas). |
| Popovers e menus contextuais | Nunca parta de `scale(0)`; use `scale(0.95)` + `transform-origin` ancorado no trigger. |
| Botões e controles táteis | Feedback imediato com `:active { transform: scale(0.97) }`. |
| Números dinâmicos, contadores e tabelas | Aplique `font-variant-numeric: tabular-nums` para evitar jitter horizontal. |
| Blocos de texto corrido | Limite a largura de leitura com `max-width: 65ch`. |
| Avatares e ícones dentro de flex containers | Aplique `flex-shrink: 0` para impedir esmagamento oval. |
| Animação performática em GPU | Anime apenas `transform` e `opacity` (nunca `width`, `height`, `top` ou `left`). |
| Transições acidentais e peso de blur | Proibido `transition: all` (liste propriedades exatas); mantenha `blur()` animado `< 20px`. |
| UI interativa frequente | Prefira transições CSS ou springs interrompíveis a keyframes travados. |

---

## 8. Fluxo de Construção Incremental (Header + Hero Primeiro)
1. **SECTIONS.md Aprovado**: Só inicie código com o plano de seções validado.
2. **Servidor Ativo (`IsDaemon: true`)**: Deixe o frontend rodando para acompanhamento ao vivo.
3. **Exclusividade do Hero**: NUNCA crie a segunda ou terceira seção da página enquanto o Header e a Hero Section não estiverem 100% aprovados visualmente pelo usuário.
4. **Inspeção Visual com Screenshot (Desktop + Mobile)**: Após cada rodada de alteração, capture screenshots via DevTools MCP em **Desktop (`1440×900`)** e **Mobile (`390×844` ou `375×812`)**, leia os arquivos e audite alinhamento, contraste, proporção e ausência de overflow horizontal antes de responder.
5. **Cascata**: Com o Hero aprovado, construa as seções seguintes uma a uma.
