---
name: design-glass
description: Aplica um visual de vidro no estilo Apple (glassmorphism tipo macOS/visionOS) a páginas, painéis e módulos web — vidro neutro com desfoque forte e saturação, borda fina clara, reflexo de luz no topo, fundo grafite com brilhos na cor escolhida, trilho lateral de ícones, pílulas, blocos de número grandes, selos de status, controle segmentado, interruptores e seletor de cor de fundo, nos temas escuro e claro. Use quando o usuário pedir "design glass", "glassmorphism", "estilo Apple", "visual de vidro", "tema glass" ou quiser um painel/dashboard/módulo novo com esse estilo.
---

# Design Glass (estilo Apple)

Vidro neutro, sem cor própria: quem dá a cor é o fundo. Funciona para painéis de
casa inteligente, dashboards, áreas administrativas e páginas de conteúdo.

Arquivos desta pasta:

- `glass.css` — o kit pronto (tokens + componentes `.gl-*`).
- `exemplo.html` — painel de demonstração com todos os componentes, troca de tema e de cor de fundo.

Antes de criar uma tela, abra `exemplo.html` e siga a mesma estrutura.

## 1. Como aplicar

1. Copie `glass.css` para o projeto (ex.: `public/glass.css`, `src/styles/glass.css`).
2. No `<html>`: `class="glass"`, `data-theme="dark|light"` (escuro é o padrão) e
   `data-fundo="azul|laranja|verde|grafite"`.
3. Para lembrar tema e cor sem piscar, coloque no `<head>`, **antes** do CSS:

   ```html
   <script>
     (function (r) {
       var t, f; try { t = localStorage.getItem('tema'); f = localStorage.getItem('fundo'); } catch (e) {}
       r.dataset.theme = t === 'claro' ? 'light' : 'dark'; r.dataset.fundo = f || 'azul'; r.classList.add('glass');
     })(document.documentElement);
   </script>
   <link rel="stylesheet" href="/glass.css">
   ```

4. Monte a tela com as classes do kit (seção 2). Para peças próprias do módulo, use
   os tokens `--gl-*` e as receitas da seção 4 — não invente cores.
5. Em React/Vue/Tailwind: mantenha os tokens como variáveis CSS globais e aplique as
   receitas nos componentes do projeto (ou carregue `glass.css` e use as classes).

## 2. Estrutura da tela

```html
<div class="gl-app">
  <nav class="gl-rail" aria-label="Menu">          <!-- trilho lateral; no celular vira barra inferior -->
    <a class="gl-rail-marca" href="/" aria-label="Início">…ícone…</a>
    <a href="…" aria-current="page" aria-label="…">…</a>
    <button class="gl-rail-fim" aria-label="Configurações">…</button>
  </nav>
  <main class="gl-main">
    <header class="gl-cab">
      <div><h1 class="gl-titulo">…ícone… Título</h1><p class="gl-subtitulo">…</p></div>
      <div class="gl-cab-acoes">
        <span class="gl-pill">…data…</span>
        <span class="gl-pill gl-pill-grande">…hora…</span>
        <span class="gl-pill"><span class="gl-ponto"></span>Online</span>
      </div>
    </header>
    <h2 class="gl-secao">Seção</h2>
    <div class="gl-tiles">
      <div class="gl-tile"><p class="gl-tile-rot">…ícone… Bateria</p><p class="gl-tile-val">100<small>%</small></p></div>
    </div>
  </main>
</div>
```

## 3. Componentes

| Classe | O que é |
|---|---|
| `.gl-app` / `.gl-main` | grade da página: trilho de 72px + conteúdo |
| `.gl-rail` | trilho de ícones (46px); ativo com `aria-current="page"`; `.gl-rail-marca` = botão na cor do fundo; `.gl-rail-fim` vai para o pé |
| `.gl-cab`, `.gl-titulo`, `.gl-subtitulo`, `.gl-cab-acoes` | cabeçalho com título grande e pílulas à direita |
| `.gl-secao` | título de seção |
| `.gl-pill` (+ `.gl-pill-grande`) | pílula de vidro (data, hora, status) |
| `.gl-ponto` (`.aviso`, `.erro`) | bolinha de status com brilho |
| `.gl-card`, `.gl-card-cab`, `.gl-card-tit`, `.gl-card-sub` | cartão grande |
| `.gl-midia` | área de imagem, 3D, mapa ou gráfico dentro do cartão |
| `.gl-tiles` / `.gl-tile` | grade de blocos de número; `.gl-tile-rot` (ícone + rótulo) e `.gl-tile-val` (número, unidade em `<small>`); `a`/`button` ganham hover |
| `.gl-tingido` + `style="--c: var(--gl-aviso)"` | bloco tingido por um status |
| `.gl-badge` (`.aviso`, `.erro`) | selo em maiúsculas (ex.: NA BASE) |
| `.gl-chip` / `.gl-chips` | etiquetas pequenas (ex.: Modo: Só aspirar) |
| `.gl-btn` / `.gl-btn-primario` | botão de vidro / botão azul Apple |
| `.gl-segmentado` | controle segmentado; ativa com `aria-selected` ou `aria-pressed="true"` |
| `.gl-switch` | interruptor iOS: `<input type="checkbox" role="switch" class="gl-switch">`; `.gl-linha-opcao` alinha rótulo e chave |
| `.gl-campo`, `.gl-rotulo` | campos de formulário |
| `.gl-balao` | tooltip |
| `.gl-fundo-seletor` | pílula fixa no canto com as bolinhas de cor do fundo (`aria-pressed`) |
| `.gl-vidro` | o material puro, para qualquer peça nova |
| `.gl-linha` / `.gl-icone-brilho` | brilho na linha do gráfico / no ícone |

## 4. Tokens

| Token | Escuro | Claro | Uso |
|---|---|---|---|
| `--gl-tint` | conforme `data-fundo` | idem | cor dos brilhos do fundo e do botão de marca (trio RGB) |
| `--gl-base-a/b` | `#1b2028` → `#0c0f14` | `#eef1f6` → `#dde3ec` | degradê grafite do fundo |
| `--gl-vidro-a/b` | branco .10 → .04 | branco .66 → .42 | material do vidro |
| `--gl-vidro-int` | branco .06 | branco .55 | chips, campos, botões dentro do vidro |
| `--gl-vidro-hover` | branco .14 | branco .85 | hover / item ativo |
| `--gl-borda` / `-forte` | branco .12 / .22 | branco .75 / .95 | borda fina |
| `--gl-reflexo` | branco .55 | branco | fio de luz no topo |
| `--gl-sombra` | sombra longa + inset | sombra suave + inset | profundidade |
| `--gl-blur` / `--gl-sat` | 30px / 180% | idem | desfoque e saturação |
| `--gl-raio` / `-m` / `-p` | 24 / 20 / 14px | | cartão / bloco / campo |
| `--gl-ok` / `--gl-aviso` / `--gl-erro` | `48,209,88` / `255,159,10` / `255,69,58` | idem | cores de status iOS (RGB) |
| `--gl-primario` | `#0071e3` | idem | botão principal (4.7:1 com branco) |
| `--gl-ativo-bg/txt` | branco/preto | preto/branco | opção ativa do segmentado |
| `--text` / `--text-2` / `--muted` | `#f5f5f7` / .82 / .62 | `#1d1d1f` / `#3a3a3c` / `#5f5f66` | textos |
| `--gl-fonte` | SF Pro → Inter → Segoe UI | | fonte do sistema Apple, com alternativas |

Para uma cor de fundo nova: `html.glass[data-fundo="roxo"] { --gl-tint: 191, 90, 242; }`
e uma bolinha a mais no `.gl-fundo-seletor`. Em fundos claros (laranja, verde), o ícone
do `.gl-rail-marca` precisa ser escuro — siga a regra já existente no CSS.

## 5. Receitas (para peças novas)

- **Material**: `background: linear-gradient(180deg, var(--gl-vidro-a), var(--gl-vidro-b))`,
  `border: 1px solid var(--gl-borda)`, `box-shadow: var(--gl-sombra)`,
  `backdrop-filter: blur(var(--gl-blur)) saturate(var(--gl-sat))` (+ `-webkit-`).
  Ou só adicione a classe `.gl-vidro`.
- **Reflexo**: `::before` de 1px no topo, de 12% a 88%, `linear-gradient(90deg, transparent, var(--gl-reflexo), transparent)`.
- **Número**: grande e pesado (700, `letter-spacing: -.03em`), unidade pequena em
  `--muted`; rótulo pequeno em cima, com ícone de traço de 16px.
- **Status**: sempre `rgba(var(--c), .14)` de fundo + `rgba(var(--c), .38)` de borda +
  texto `rgb(var(--c))` (no claro, escurecido com `color-mix`).
- **Gráfico**: linha na cor `rgb(var(--gl-tint))` com `.gl-linha`; área com degradê
  vertical da mesma cor (.45 → 0).
- **Ícones**: traço (stroke) de 2px, cantos redondos, 22px no trilho, 16–18px no resto.

## 6. Regras (não quebrar)

- Vidro é **neutro**: nada de cartão azul ou colorido. A cor vem do fundo, dos status e
  do botão principal.
- Blur só nas peças de primeiro nível (cartão, bloco, pílula, trilho, balão). O que fica
  dentro delas é só translúcido — vidro sobre vidro com blur pesa e embaça.
- Cantos bem arredondados, bordas de 1px, sombras longas e suaves. Nada de borda grossa.
- Contraste ≥ 4.5:1 nos dois temas; alvos ≥ 44px; foco visível (`--ring`).
- Animação só em `prefers-reduced-motion: no-preference`; com
  `prefers-reduced-transparency: reduce` tudo vira sólido (`--gl-solido`).
- Celular (< 768px): o trilho vira barra inferior; sem rolagem lateral em 375px.
- Não copie logos, ícones ou fontes da Apple para dentro do projeto: o kit usa a fonte
  do sistema e ícones próprios.

## 7. Conferir

Abra a tela nos dois temas, com pelo menos duas cores de fundo, em 1440px e 375px:
texto legível sobre o vidro, bordas visíveis no claro, barra inferior sem cobrir
conteúdo importante e nada vazando para os lados. Teste também com "reduzir
transparência" e "reduzir movimento" ligados no sistema.
