---
name: design-glass
description: Aplica um visual "glass" (glassmorphism) acessível a páginas e módulos web — vidro fosco azul-marinho no tema escuro, vidro leitoso no tema claro, brilhos radiais no fundo, cartões translúcidos com desfoque, caixinhas internas, botões, abas, formulários, balões e gráficos com brilho. Use quando o usuário pedir "design glass", "glassmorphism", "visual de vidro", "tema glass" ou quiser uma página/módulo novo com esse estilo.
---

# Design Glass

Visual de vidro fosco com dois temas (escuro e claro), pensado para painéis,
portais e páginas de conteúdo. Esta pasta traz:

- `glass.css` — o kit pronto (tokens + componentes `.gl-*`).
- `exemplo.html` — página de demonstração com todos os componentes nos dois temas.

## 1. Como aplicar

1. Copie `glass.css` para o projeto (ex.: `public/glass.css` ou `src/styles/glass.css`).
2. Ative no `<html>`: `class="glass"` e `data-theme="dark"` ou `"light"`.
   O escuro é o padrão. Para lembrar a escolha da pessoa, coloque no `<head>`,
   antes do CSS, para não piscar:

   ```html
   <script>
     (function (r) { var t; try { t = localStorage.getItem('tema'); } catch (e) {}
       r.dataset.theme = t === 'claro' ? 'light' : 'dark'; r.classList.add('glass'); })(document.documentElement);
   </script>
   <link rel="stylesheet" href="/glass.css">
   ```

3. Monte a página com as classes do kit (seção 2). Para elementos próprios do
   módulo, use as variáveis `--gl-*` no mesmo padrão (seção 4) — não invente
   cores novas.
4. Se o projeto já tiver um CSS próprio (React, Vue, Tailwind…), mantenha os
   tokens da seção 3 como variáveis CSS globais e aplique as mesmas receitas nos
   componentes do projeto, em vez de duplicar estilos.

## 2. Componentes

| Classe | O que é |
|---|---|
| `.gl-topo` | barra superior fixa, sempre azul-marinho (marca) nos dois temas |
| `.gl-card` | cartão principal: degradê translúcido + borda + sombra + desfoque |
| `.gl-card-cab` | cabeçalho do cartão: degradê azul suave + linha inferior; `.ico` em destaque |
| `.gl-caixa` | caixinha interna (sem desfoque, só translúcida); `a`/`button` ganham hover |
| `.gl-destaque` | caixinha tingida por uma cor: `style="--c:#22c55e"` |
| `.gl-chip` | etiqueta arredondada |
| `.gl-btn` / `.gl-btn-primario` | botão de vidro / botão principal em degradê azul |
| `.gl-abas` | grupo de abas; a ativa usa `aria-selected="true"` ou `aria-pressed="true"` |
| `.gl-campo` | `input`, `select`, `textarea` |
| `.gl-balao` | tooltip / balão flutuante |
| `.gl-linha` | linha de gráfico SVG com brilho |
| `.gl-icone-brilho` | ícone com brilho suave |

## 3. Tokens

| Token | Escuro | Claro | Uso |
|---|---|---|---|
| `--gl-fundo` | `#060b16` | `#eaf1f8` | cor sólida do fundo |
| `--gl-glow` | `56,189,248` | idem | brilho do canto superior (trio RGB; troque para sinalizar estado) |
| `--gl-acento` | `56,189,248` | `3,105,161` | realces, linhas, foco (trio RGB) |
| `--gl-card-a/b` | branco .085 → .025 | branco .86 → .58 | degradê dos cartões |
| `--gl-vidro` | branco .055 | branco .62 | caixinhas internas |
| `--gl-vidro-2` | branco .09 | branco .92 | hover |
| `--gl-borda` | branco .11 | marinho .09 | bordas de 1px |
| `--gl-reflexo` | branco .06 | branco .8 | `inset 0 1px 0` (fio de luz no topo) |
| `--gl-solido` | `#0e1729` | `#ffffff` | sem transparência (fallback, `<option>`, cabeçalho de tabela) |
| `--gl-balao` | marinho .9 | branco .94 | tooltips |
| `--gl-ativo-bg/txt` | `#e0f2fe`/`#0c4a6e` | `#0369a1`/`#fff` | aba/botão selecionado |
| `--gl-blur` | 18px | 18px | desfoque dos cartões |
| `--gl-raio` / `--gl-raio-p` | 22px / 16px | | cantos |
| `--text` / `--text-2` / `--muted` | claros | escuros | textos |
| `--accent` / `--ring` | `#38bdf8` / `#7dd3fc` | `#0369a1` / `#0284c7` | ícones / foco |

Para outra cor de marca, troque `--gl-acento`, `--gl-glow`, `--accent`, `--ring`,
`--gl-ativo-*` e o degradê do `.gl-btn-primario` juntos — e confira o contraste.

## 4. Receitas (para criar componentes novos)

- **Fundo**: três `radial-gradient` (canto superior esquerdo com `--gl-glow`,
  meio da direita, embaixo à esquerda) sobre `--gl-fundo`, com `background-attachment: fixed`.
- **Cartão**: `linear-gradient(150deg, var(--gl-card-a), var(--gl-card-b) 60%)` +
  `border: 1px solid var(--gl-borda)` + `box-shadow: var(--gl-sombra)` +
  `backdrop-filter: blur(var(--gl-blur))`.
- **Caixinha interna**:
  ```css
  .meu-item {
    background: var(--gl-vidro); border: 1px solid var(--gl-borda);
    box-shadow: inset 0 1px 0 var(--gl-reflexo); border-radius: var(--gl-raio-p);
  }
  .meu-item:hover { background: var(--gl-vidro-2); border-color: rgba(var(--gl-acento), .45); }
  ```
- **Cabeçalho**: nunca faixa sólida — `linear-gradient(90deg, rgba(var(--gl-acento), .14), transparent 70%)`
  e `border-bottom: 1px solid rgba(var(--gl-acento), .32)`.
- **Destaque por cor `--c`**: `linear-gradient(135deg, color-mix(in srgb, var(--c) 22%, transparent), var(--gl-vidro) 70%)`
  e borda `color-mix(in srgb, var(--c) 35%, var(--gl-borda))`.
- **Gráficos**: linha principal com `filter: drop-shadow(0 0 5px rgba(var(--gl-acento), var(--gl-brilho-linha)))`;
  área com degradê vertical da cor do acento (≈.4 no topo → 0 embaixo).
- **Foco**: `border-color: var(--ring); box-shadow: 0 0 0 3px rgba(var(--gl-acento), .2)`.
- Sempre escreva `-webkit-backdrop-filter` junto com `backdrop-filter` (Safari).

## 5. Regras (não quebrar)

- Desfoque só no cartão, no topo e no balão. Vidro dentro de vidro **não** leva blur
  (pesa no celular e embaça o texto).
- Contraste mínimo 4.5:1 em texto; confira nos dois temas, principalmente no claro.
- Alvos de toque com pelo menos 44px; foco sempre visível.
- Animação só dentro de `@media (prefers-reduced-motion: no-preference)`.
- `@media (prefers-reduced-transparency: reduce)` → sem blur, fundo `--gl-solido`.
- Nada de degradê roxo/rosa nem brilho neon forte; o brilho é discreto.
- Cores de status (ok, atenção, erro) do projeto continuam as dele: o vidro só tinge
  com elas via `--c`.
- Sem rolagem horizontal no celular (375px).

## 6. Conferir

Abra a página nos dois temas (troque `data-theme`) e em 375px de largura: texto
legível sobre o vidro, bordas visíveis no tema claro, nada vazando para os lados, e
teste com "reduzir transparência" e "reduzir movimento" ligados no sistema.
`exemplo.html` serve de referência visual.
