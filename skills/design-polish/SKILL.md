---
name: design-polish
description: Executa auditoria técnica de polimento pós-construção: revisão de motion e performance, checklist mobile-native e gestos táteis, stress-test de UI com dados extremos (Break UI) e registro contínuo das preferências do usuário no DESIGN_BLUEPRINT.md (Learn Taste).
---

# Design Polish — Auditoria de Micro-Craft, Mobile-Native, Stress-Test & Learn Taste

Esta skill complementa a `design-director` no fechamento da Fase 7 (ou sob demanda em qualquer interface existente). Enquanto o fluxo de co-criação garante macro-direção e arquitetura sem AI Slop, o **Design Polish** aplica rigor de micro-engenharia antes da entrega final.

> Baseado nos princípios práticos de engenharia de UI e motion de [`emilkowalski/skills`](https://github.com/emilkowalski/skills) (licença MIT).

---

## Módulo 1 — Auditoria de Motion & Performance

Inspecione os arquivos de estilo, animações e componentes da interface seguindo estes padrões não-negociáveis:

1. **Curva & Duração**: Entradas, dropdowns, popovers e micro-interações devem usar `ease-out` (ou spring bem amortecido) abaixo de `300ms` — **nunca `ease-in`** em entradas.
2. **Origem & Escala Coerentes**: Popovers, tooltips e menus nunca devem partir de `scale(0)`. Use `scale(0.95)` (ou `0.96`) com `transform-origin` ancorado no elemento acionador (modais centralizados permanecem no centro).
3. **Propriedades Seguras para GPU**: Anime exclusivamente `transform` e `opacity` (nunca `width`, `height`, `top`, `left` ou `margin`).
4. **Proibição de `transition: all`**: Liste explicitamente as propriedades animadas (ex: `transition: transform 180ms ease-out, opacity 180ms ease-out`).
5. **Limite de Blur & Repaints**: Mantenha `filter: blur()` animado abaixo de `20px`; não dispare `setState` por frame em scrolls ou drags (escreva direto em refs/CSS vars).
6. **Interrompibilidade & Redução de Movimento**: Prefira transições CSS ou springs interrompíveis a `@keyframes` travados em elementos interativos; respeite `@media (prefers-reduced-motion: reduce)`.
7. **Menos é Mais (Remoção Cirúrgica)**: Remova animações em atalhos de teclado, ações repetitivas de alta frequência ou tooltips sequenciais dentro de um mesmo grupo (pular delay em hovers subsequentes).

### Formato Obrigatório de Saída (Módulo 1)
1. **Tabela de Achados**:

| Elemento / Arquivo | Problema Detectado | Regra Violada | Correção Recomendada |
| :--- | :--- | :--- | :--- |

2. **Veredito**: `Aprovado`, `Aprovado com ajustes pontuais` ou `Requer refatoração de motion`.

---

## Módulo 2 — Checklist Mobile-Native & Gestos Táteis

Audite e corrija problemas clássicos que separam uma página apenas "responsiva" de uma experiência nativa no celular:

| Sintoma Mobile | Causa Comum | Correção Obrigatória |
| :--- | :--- | :--- |
| Hover fica "preso" após toque | `:hover` aplicado sem checar ponteiro | Envolver estilos de hover em `@media (hover: hover)` |
| Flash cinza/azul no toque | Highlight padrão do WebKit mobile | `-webkit-tap-highlight-color: transparent` + feedback `:active` intencional |
| Altura cortada pela barra do navegador | Uso de `100vh` fixo no Safari/Chrome mobile | Substituir por `100dvh` (`min-h-dvh`) |
| iOS dá zoom ao focar input | `<input>` / `<textarea>` com `font-size < 16px` | Garantir `font-size: 16px` (`text-base`) no mobile |
| Carrossel trava ou puxa scroll vertical | Eixo de toque ambíguo no swipe horizontal | Aplicar `touch-action: pan-y` no container do carrossel |
| Conteúdo colado no notch / home indicator | Falta de área segura em headers/barras fixas | Usar `padding` com `env(safe-area-inset-top)` / `env(safe-area-inset-bottom)` |
| Long-press seleciona texto de botão | Botão ou controle tátil sem proteção de seleção | Aplicar `user-select: none` em botões, tabs e controles de carrossel |
| Scroll do modal vaza para a página | Encadeamento de scroll (*scroll chaining*) | Aplicar `overscroll-behavior: contain` em drawers, sheets e modais |

### Regras para Gestos e Carrosséis (Swipe / Drag)
- **Rastreamento 1:1**: O elemento arrastado deve acompanhar o dedo sem atraso artificial durante a fase de toque.
- **Inércia & Amortecimento nas Bordas**: Ao soltar, aproveite a velocidade de lançamento (*momentum*) e aplique resistência (*damping*) suave ao atingir limites, sem batida seca.
- **Interrompibilidade**: O usuário deve conseguir interceptar um carrossel ou sheet em movimento com um novo toque a qualquer instante.

---

## Módulo 3 — Stress-Test de UI (`Break UI`)

Teste a interface contra dados e estados de pior caso antes de considerar a entrega pronta:

1. **Mapear a superfície**: Liste os componentes com conteúdo dinâmico ou variável (cards, headers, tabelas, listas, avatares, badges, carrosséis).
2. **Testar cenários extremos**:
   - **Textos gigantes**: nomes com 45+ caracteres sem espaço (`Maximiliano_Constantinople_Dev`), títulos que quebram para 3–4 linhas, URLs ou emails longos.
   - **Textos mínimos e vazios**: nomes de 1 letra, listas com `0` itens (*empty state*), ausência de imagem/avatar.
   - **Números extremos e pluralização**: `0`, `1`, `999.999+`, valores monetários extensos (exige `tabular-nums`, `truncate`/`line-clamp` e pluralização correta).
   - **Proporções de mídia**: imagens muito largas (21:9) ou muito altas (9:16) dentro de cards (`aspect-*` + `object-cover` + `flex-shrink: 0` em avatares).
3. **Formato de Relatório (não altere nada silenciosamente antes de alinhar decisões de produto)**:
   - **O que quebrou**: elemento, cenário que falhou e correção técnica óbvia (ex: `min-w-0`, `truncate`, `flex-shrink: 0`).
   - **Decisões para o usuário**: casos em que há escolha de design (ex: truncar em 2 linhas vs. expandir o card).
   - **O que aguentou**: componentes já resilientes.
4. Aplique as correções aprovadas e valide nos screenshots Desktop + Mobile.

---

## Módulo 4 — Aprendizado Contínuo de Gosto (`Learn Taste`)

Ao final da sessão de criação ou revisão, transforme as correções do usuário em memória permanente do projeto:

1. **Coletar correções**: Revise todas as alterações estéticas, de copy visual, espaçamento, tipografia, motion ou comportamento que o usuário pediu no chat ou editou manualmente no código durante a sessão.
2. **Filtrar**: Descarte ajustes pontuais únicos (ex: corrigir um typo) e mantenha apenas padrões reutilizáveis que representam o gosto do usuário/marca.
3. **Generalizar e explicar o porquê**: Transforme cada preferência em uma regra curta e acionável com sua justificativa (ex: *"Usar dots alongados no lugar de scrollbar visível em vitrines — mantém leitura limpa no desktop e toque intuitivo no mobile"*).
4. **Propor e aguardar aprovação**: Apresente a lista de regras sugeridas, eventuais conflitos com regras antigas e pergunte se pode gravar em `DESIGN_BLUEPRINT.md` na seção `## Regras Aprendidas & Preferências do Projeto`.
5. **Persistir somente após aprovação**: Atualize `DESIGN_BLUEPRINT.md` (criando a seção caso não exista) e marque o item final do `PROJECT_CHECKLIST.md`.
