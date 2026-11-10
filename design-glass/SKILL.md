---
name: design-glass
description: Aplica o material Liquid Glass da Apple (iOS 26 / macOS) a páginas, painéis e módulos web — véu muito leve, aro de luz, volume por sombras internas a páginas, painéis e módulos web, com regras de UI/UX profissionais embutidas — pontos de quebra 375/768/1024/1440, grade de espaço 4/8px, escala de texto a partir de 16px, contraste ≥ 4.5:1, alvos ≥ 44px, texto que nunca vaza da caixa, temas escuro e claro. Inclui vidro neutro com desfoque curto e saturação alta, cantos concêntricos, fundo grafite com brilhos na cor escolhida, trilho lateral, pílulas, blocos de número, botões redondos de Central de Controle, faixas (sliders), selos, controle segmentado, interruptores, campos, estados vazios e de carregamento. Use quando o usuário pedir "design glass", "glassmorphism", "estilo Apple", "Liquid Glass", "iOS 26", "visual de vidro", "tema glass" ou quiser um painel/dashboard/módulo novo com esse estilo.
---

# Design Glass (Liquid Glass da Apple)

Vidro neutro, sem cor própria, no padrão Liquid Glass do iOS 26: um véu quase invisível
que deixa o fundo aparecer, contornado por um aro de luz e com volume dado por sombras
internas. Quem dá a cor é o fundo. Feito para painéis de casa inteligente, dashboards,
áreas administrativas e páginas de conteúdo.

As escalas e regras de qualidade (resolução, espaço, texto, cor, movimento,
acessibilidade) foram mescladas a partir do **ui-ux-pro-max** (MIT, Next Level
Builder) e adaptadas ao vidro. Ver `NOTICE.md`.

Arquivos desta pasta:

- `glass.css` — o kit pronto: tokens + componentes `.gl-*`.
- `exemplo.html` — painel de demonstração com todos os componentes, troca de tema e de cor de fundo.
- `NOTICE.md` — créditos e licença do material de origem.

Antes de criar uma tela, abra `exemplo.html` e siga a mesma estrutura.

## 1. Como aplicar

1. Copie `glass.css` para o projeto (ex.: `public/glass.css`, `src/styles/glass.css`).
2. No `<html>`: `class="glass"` e `data-fundo="azul|laranja|verde|grafite"`.
   Sem `data-theme`, a página segue o tema do sistema (escuro quando o sistema não diz
   nada); `data-theme="dark"` ou `"light"` força um dos dois.
3. `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` —
   nunca bloqueie o zoom.
4. Para lembrar tema e cor sem piscar, coloque no `<head>`, **antes** do CSS:

   ```html
   <script>
     (function (r) {
       var t, f; try { t = localStorage.getItem('tema'); f = localStorage.getItem('fundo'); } catch (e) {}
       if (t === 'light' || t === 'dark') r.dataset.theme = t;
       r.dataset.fundo = f || 'azul'; r.classList.add('glass');
     })(document.documentElement);
   </script>
   <link rel="stylesheet" href="/glass.css">
   ```

   Fora dos aparelhos Apple, a fonte cai para Inter. Para carregá-la:
   `<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap">`
   (com `display=swap`, o texto nunca fica invisível enquanto a fonte chega).
5. Monte a tela com as classes do kit (seções 2 e 3). Peças próprias do módulo usam os
   tokens `--gl-*` e as receitas da seção 6 — não invente cores, tamanhos nem espaços.
6. Em React/Vue/Tailwind: mantenha os tokens como variáveis CSS globais e aplique as
   receitas nos componentes do projeto (ou carregue `glass.css` e use as classes).
7. Antes de entregar, passe a lista da seção 9.

## 2. Estrutura da tela

```html
<a class="gl-pular" href="#conteudo">Pular para o conteúdo</a>
<div class="gl-app">
  <nav class="gl-rail" aria-label="Menu">          <!-- trilho lateral; no celular vira barra inferior -->
    <a class="gl-rail-marca" href="/" aria-label="Início">…ícone…</a>
    <a href="…" aria-current="page" aria-label="…">…</a>
    <button class="gl-rail-fim" aria-label="Configurações">…</button>
  </nav>
  <main class="gl-main" id="conteudo">
    <header class="gl-cab">
      <div><h1 class="gl-titulo">…ícone… Título</h1><p class="gl-subtitulo">…</p></div>
      <div class="gl-cab-acoes">
        <span class="gl-pill">…data…</span>
        <span class="gl-pill gl-pill-grande">…hora…</span>
        <span class="gl-pill"><span class="gl-ponto" aria-hidden="true"></span>Online</span>
      </div>
    </header>
    <h2 class="gl-secao">Seção</h2>
    <div class="gl-tiles">
      <div class="gl-tile"><p class="gl-tile-rot"><svg aria-hidden="true">…</svg>Bateria</p><p class="gl-tile-val">100<small>%</small></p></div>
    </div>
  </main>
</div>
```

Títulos em ordem (h1 → h2 → h3, sem pular nível). Um único botão principal por tela.

## 3. Componentes

| Classe | O que é |
|---|---|
| `.gl-app` / `.gl-main` | grade da página: trilho de 72px + conteúdo (máx. 1320px) |
| `.gl-grade` / `.gl-grade-2` | grade automática de cartões / duas colunas 5:7 (uma coluna abaixo de 1024px) |
| `.gl-rail` | trilho de ícones (46px); ativo com `aria-current="page"`; `.gl-rail-marca` = botão na cor do fundo; `.gl-rail-fim` vai para o pé. No celular: até 5 destinos |
| `.gl-cab`, `.gl-titulo`, `.gl-subtitulo`, `.gl-cab-acoes` | cabeçalho com título grande e pílulas à direita |
| `.gl-secao` | título de seção |
| `.gl-pill` (+ `.gl-pill-grande`) | pílula de vidro (data, hora, status) |
| `.gl-ponto` (`.aviso`, `.erro`) | bolinha de status — sempre com texto ao lado |
| `.gl-card`, `.gl-card-cab`, `.gl-card-tit`, `.gl-card-sub` | cartão grande |
| `.gl-leitura` | cartão quase sólido para texto longo (termos, ajuda, artigos) |
| `.gl-midia` | área de imagem, 3D, mapa ou gráfico dentro do cartão |
| `.gl-tiles` / `.gl-tile` | blocos de número; `.gl-tile-rot` (ícone + rótulo) e `.gl-tile-val` (número, unidade em `<small>`); `.gl-texto` quando o valor é palavra |
| `.gl-tingido` + `style="--c: var(--gl-aviso)"` | bloco tingido por um status |
| `.gl-badge` (`.aviso`, `.erro`) | selo em maiúsculas (ex.: NA BASE) |
| `.gl-chip` / `.gl-chips` | etiquetas pequenas; a coleção quebra linha |
| `.gl-btn`, `.gl-btn-primario`, `.gl-btn-perigo`, `.gl-acoes` | botões e a linha de botões |
| `[aria-busy="true"]` / `:disabled` | botão carregando (com giro) / desativado (45% de opacidade) |
| `.gl-segmentado` | controle segmentado; ativa com `aria-selected` ou `aria-pressed="true"` |
| `.gl-switch` | interruptor iOS: `<input type="checkbox" role="switch" class="gl-switch">`; `.gl-linha-opcao` alinha rótulo e chave |
| `.gl-campo`, `.gl-rotulo`, `.gl-dica`, `.gl-erro-campo` | campo, rótulo visível, dica e erro (ligados por `aria-describedby`; `aria-invalid="true"` pinta a borda) |
| `.gl-balao` | tooltip (máx. 320px) |
| `.gl-vazio` / `.gl-esqueleto` | estado vazio com ícone e ação / barra de carregamento |
| `.gl-fundo-seletor` | pílula fixa no canto com as cores do fundo (`aria-pressed`) |
| `.gl-pular` | link "Pular para o conteúdo" que aparece no foco |
| `.gl-redondo` (`.p` = 44px) | botão redondo de Central de Controle (56px); ligado com `aria-pressed="true"` (branco sólido) ou na cor `style="--c: 0, 113, 227"` |
| `.gl-faixa` | slider: `<input type="range" class="gl-faixa" style="--v: 60%">`, atualizando `--v` no `input` |
| `.gl-transparente` + `.gl-pelicula` | variante clara do Liquid Glass para controles sobre foto/vídeo/mapa, com película escura atrás |
| `.gl-vidro` | o material puro, para qualquer peça nova |
| `.gl-linha`, `.gl-icone-brilho`, `.gl-grafico-grade`, `.gl-grafico-eixo` | brilho na linha do gráfico e no ícone, grade e rótulos de eixo |
| `.gl-num` | números alinhados (algarismos de mesma largura) |

## 4. Escalas (tokens)

### Resolução

| Faixa | Largura | O que muda |
|---|---|---|
| Celular | < 768px (teste em 375px e 320px) | trilho vira barra inferior; margem 16px; cartão com 16px de respiro; blocos em 2 colunas |
| Tablet | 768–1023px | trilho lateral; margem 24px; `.gl-grade-2` em uma coluna |
| Computador | 1024–1439px | duas colunas; conteúdo até 1320px |
| Grande | ≥ 1440px | margem 32px |

Teste sempre em **320, 375, 768, 1024 e 1440px**, em pé e deitado. Nada pode rolar para
os lados. Use `100dvh` (com `100vh` antes, de reserva) em vez de só `100vh`.

### Espaço — grade de 4/8px

`--gl-e1` 4 · `--gl-e2` 8 · `--gl-e3` 12 · `--gl-e4` 16 · `--gl-e5` 20 · `--gl-e6` 24 ·
`--gl-e8` 32 · `--gl-e12` 48 · `--gl-e16` 64. Ritmo vertical: 8 dentro do componente,
12–16 entre itens, 24–32 entre blocos, 48–64 entre seções. Pelo menos 8px entre dois
alvos de toque.

### Texto — escala 12 · 14 · 16 · 18 · 24 · 32

| Token | Tamanho | Uso |
|---|---|---|
| `--gl-t-xs` | 12px | selos, chips, eixos — **nunca menor que isso** |
| `--gl-t-sm` | 14px | rótulos, subtítulos, dicas |
| `--gl-t-md` | 16px | texto do corpo e campos (16px evita o zoom do iPhone) |
| `--gl-t-lg` | 18px | título de cartão e de seção |
| `--gl-t-xl` / `--gl-t-2xl` | 24 / 32px | números dos blocos |
| `--gl-t-tela` | 28–40px | título da tela |

Peso: 400 corpo, 500 rótulo, 600 botão, 700 título/número. Entrelinha 1.5 no corpo
(`--gl-lh`), 1.15 em títulos. Linha de leitura até 65 caracteres (`--gl-medida`).
Números em colunas, relógios e preços com `font-variant-numeric: tabular-nums`.

### Cor

| Token | Escuro | Claro | Uso |
|---|---|---|---|
| `--gl-tint` | conforme `data-fundo` | idem | brilhos do fundo e botão de marca (trio RGB) |
| `--gl-base-a/b` | `#1b2028` → `#0c0f14` | `#eef1f6` → `#dde3ec` | degradê grafite do fundo |
| `--gl-vidro-a/b/c` | branco .09 → .025 → .06 | branco .58 → .26 → .44 | véu do vidro: canto de cima, meio, base |
| `--gl-aro` | branco .5 → .03 → tom do fundo .22 → .32 | branco 1 → .25 → tom .18 → .9 | aro de luz de 1px (degradê a 135°) |
| `--gl-sombra` | brilho interno + sombra 12/32px .32 | brilho interno forte + sombra .12 | volume dos cartões e blocos |
| `--gl-sombra-ctrl` | — | — | volume de controles (opção ativa, botão redondo) |
| `--gl-ativo-bg` / `--gl-cheio-bg` | branco .22 / branco | branco / `#1d1d1f` | opção ativa (vidro mais claro) / botão ligado (sólido) |
| `--gl-vidro-int` | branco .06 | branco .55 | chips, campos, botões dentro do vidro |
| `--gl-vidro-hover` | branco .14 | branco .85 | hover / item ativo |
| `--gl-vidro-leitura` | grafite .86 | branco .9 | cartão de texto longo |
| `--gl-borda` / `-forte` | branco .08 / .2 | marinho .08 / branco .95 | borda de base, sob o aro |
| `--text` / `--text-2` / `--muted` | `#f5f5f7` / .82 / .62 | `#1d1d1f` / `#3a3a3c` / `#5f5f66` | textos (todos ≥ 4.5:1 sobre o vidro) |
| `--gl-ok` / `--gl-aviso` / `--gl-erro` | `48,209,88` / `255,159,10` / `255,69,58` | idem | status (RGB) — no claro, o texto escurece sozinho |
| `--gl-primario` / `--gl-perigo` | `#0071e3` / `#d70015` | idem | botão principal / destrutivo (≥ 4.5:1 com branco) |
| `--ring` | `#64d2ff` | `#0071e3` | anel de foco de 2px |

Cor de fundo nova: `html.glass[data-fundo="roxo"] { --gl-tint: 191, 90, 242; }` e uma
bolinha a mais no `.gl-fundo-seletor`. Em fundos claros (laranja, verde), o ícone do
`.gl-rail-marca` precisa ser escuro — siga a regra que já existe no CSS.

### Camadas, movimento e material

- Camadas: `--gl-z-trilho` 10 · `--gl-z-flutuante` 20 · `--gl-z-sobreposto` 40 · `--gl-z-modal` 100 · `--gl-z-aviso` 1000. Nada de `z-index: 9999`.
- Movimento: `--gl-dur-rapida` 150ms (hover, toque) · `--gl-dur` 250ms (troca de estado) · `--gl-dur-lenta` 400ms (painéis). Entrada com `--gl-curva` (desacelera), saída com `--gl-curva-saida` e mais curta (~65% da entrada). Pressionar: `scale(--gl-aperto)` = .97. Anime só `transform` e `opacity`; no máximo 1–2 elementos animados por tela.
- Material: `--gl-blur` 16px, `--gl-sat` 190%, `--gl-luz` 1.1 (escuro) / 1.04 (claro). Raios `--gl-raio` 28 · `--gl-raio-m` 24 · `--gl-raio-p` 14 · `--gl-raio-dentro` = raio de fora − respiro (mín. 12px).

## 5. Texto dentro das caixas

- **Alinhamento**: texto à esquerda; números à esquerda no bloco (estilo Apple), à direita em tabelas. Centralizado só em estado vazio e chips de rodapé.
- **Bloco de número**: rótulo em cima, valor embaixo (`justify-content: space-between`); blocos da mesma linha com a mesma altura; respiro de 16px (celular) / 16×20px.
  O valor se mede pela largura do próprio bloco (`container-type: inline-size` + `cqi`) e
  nunca quebra no meio da palavra. Não force colunas em `.gl-tiles` (`repeat(2, …)` num
  cartão estreito espreme o bloco): deixe o mínimo de 150px por bloco decidir.
- **Cartão**: respiro de 24px (16px no celular). Cabeçalho com título/subtítulo à esquerda e selo/ação à direita, alinhados pelo topo; o lado do texto encolhe (`min-width: 0`), o selo não.
- **Nada vaza**: todo filho de grid/flex que tem texto leva `min-width: 0`. Valores, IDs e links longos quebram com `overflow-wrap: anywhere`. Nunca `word-break: break-all` em texto corrido, nunca altura fixa com `overflow: hidden` em texto.
- **Quebrar antes de cortar**: rótulos, títulos, botões, erros e avisos quebram linha — nunca são cortados. Só rótulos curtos (selo, chip, pílula) ficam numa linha e, se faltar espaço, cortam com reticências, com o texto completo no `title`/`aria-label`.
- **Coleção de chips** quebra linha antes de encolher os rótulos; se esconder itens, mostre um "+n" clicável.
- **Títulos** com `text-wrap: balance`; parágrafos com `text-wrap: pretty`. Nada de `<br>` forçado.
- **Ícone + texto**: ícone de 16–18px alinhado à primeira linha, 8px de distância, `aria-hidden="true"` quando o texto já diz tudo.

## 6. Receitas (para peças novas)

- **Material Liquid Glass** (ou só a classe `.gl-vidro`):
  - véu: `background: linear-gradient(160deg, var(--gl-vidro-a), var(--gl-vidro-b) 55%, var(--gl-vidro-c))` —
    quase transparente no meio, um pouco mais claro no canto de cima e na base;
  - lente: `backdrop-filter: blur(var(--gl-blur)) saturate(var(--gl-sat)) brightness(var(--gl-luz))` (+ `-webkit-`) —
    desfoque curto, o fundo continua reconhecível;
  - aro: `::before` com `inset: -1px; padding: 1px; border-radius: inherit; background: var(--gl-aro)` e
    a máscara `linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0)` com
    `mask-composite: exclude` — anel de luz forte no canto de cima à esquerda e de novo embaixo à direita;
  - volume: `box-shadow: var(--gl-sombra)` — brilho interno de 1px no topo, luz fraca na base,
    brilho difuso dentro e sombra externa curta (12/32px), nunca sombra longa e pesada.
- **Controle sobre mídia**: `.gl-transparente` + `.gl-pelicula` entre a mídia e o controle.
- **Botão colorido** (principal/destrutivo): cor sólida com um brilho por cima
  (`linear-gradient(180deg, rgba(255,255,255,.2), transparent 55%)`) e aro interno de 1px.
- **Status**: fundo `rgba(var(--c), .14)` + borda `rgba(var(--c), .38)` + texto
  `color-mix(in srgb, rgb(var(--c)) var(--gl-badge-p), #000)` — e sempre texto ou ícone
  junto, nunca só a cor.
- **Gráfico**: linha `rgb(var(--gl-tint))` com `.gl-linha`; área com degradê vertical
  (.45 → 0); grade fraca (`.gl-grafico-grade`); eixos com unidade (`.gl-grafico-eixo`);
  `role="img"` + `aria-label` contando o que o gráfico mostra; tabela ou texto como
  alternativa quando o dado importa.
- **Ícones**: SVG de traço 2px, cantos redondos, um só estilo (nada de emoji como ícone);
  22px no trilho, 16–18px no resto; botão só de ícone leva `aria-label`.
- **Tema novo de cor**: nunca escreva cor só para um tema. Crie um token e dê o valor no
  bloco escuro, no `@media (prefers-color-scheme: light)` e no `[data-theme="light"]`.

## 7. Regras do visual (não quebrar)

- Vidro é **neutro**: nada de cartão azul ou colorido. A cor vem do fundo, dos status e
  dos botões principal/destrutivo.
- **Camadas**: o Liquid Glass é a camada de controles e navegação que flutua sobre o
  conteúdo. Trilho, pílulas, botões redondos, segmentados e balões são vidro. Em painéis,
  cartões e blocos também usam o material; texto longo, listas grandes e tabelas vão em
  `.gl-leitura` (quase sólido).
- **Nada de vidro sobre vidro**: o desfoque fica só nas peças de primeiro nível. O que
  está dentro delas (chips, campos, botões, `.gl-redondo` dentro de cartão) é só translúcido.
- **Cor com motivo**: tinja só o que é importante (ação principal, estado ligado, status).
  Não pinte todos os controles com a cor da marca.
- **Cantos concêntricos**: o canto de dentro segue o de fora menos o respiro
  (`--gl-raio-dentro`). Controles são cápsulas (`border-radius: 999px`) ou círculos.
- **Sombra curta**: o volume vem das sombras internas e do aro; a sombra externa é curta
  e difusa. Uma só escala de sombra e raio.
- Não copie logos, ícones ou fontes da Apple para dentro do projeto.

## 8. Acessibilidade e toque (obrigatório)

- Contraste ≥ 4.5:1 em texto (3:1 em texto grande, ícones com significado e bordas de
  controles), medido nos **dois** temas.
- Alvos ≥ 44×44px, com 8px entre eles; foco visível de 2px (`--ring`) e nunca escondido
  atrás da barra fixa.
- Link "Pular para o conteúdo"; ordem de tabulação igual à visual; rótulo visível em
  todo campo; erro embaixo do campo, dizendo a causa e como resolver.
- `prefers-reduced-motion` → sem animação; `prefers-reduced-transparency` → tudo sólido;
  `prefers-contrast: more` → bordas fortes e fundo sólido; `forced-colors` → bordas do sistema.
- Barra inferior e seletor de fundo respeitam a área segura (`env(safe-area-inset-*)`).

## 9. Antes de entregar

- [ ] Testado em 320, 375, 768, 1024 e 1440px, em pé e deitado, sem rolagem lateral
- [ ] Dois temas conferidos separadamente, com pelo menos duas cores de fundo
- [ ] Texto ≥ 4.5:1; nenhum texto menor que 12px; corpo e campos com 16px
- [ ] Espaços só da grade 4/8; nenhuma cor, tamanho ou sombra fora dos tokens
- [ ] Nenhum texto cortado ou vazando da caixa; números com algarismos alinhados
- [ ] Alvos ≥ 44px; foco visível; botões só de ícone com `aria-label`
- [ ] Um único botão principal por tela; ação destrutiva separada e em vermelho
- [ ] Estados vazio, carregando, erro e desativado desenhados
- [ ] Testado com "reduzir movimento", "reduzir transparência", "aumentar contraste" e texto maior no sistema
- [ ] Nenhum vidro com desfoque dentro de outro; cor só em ação principal, estado ligado e status
- [ ] Cantos de dentro concêntricos com os de fora
