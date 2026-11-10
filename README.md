# Skill Design Glass

Skill para o [Claude Code](https://claude.com/claude-code) que aplica um visual de
**vidro no estilo Apple** (glassmorphism tipo macOS/visionOS) a páginas, painéis e
módulos web: vidro neutro com desfoque forte, borda fina clara, reflexo de luz no topo,
fundo grafite com brilhos na cor escolhida, trilho lateral de ícones, pílulas, blocos
de número grandes, selos de status, controle segmentado e interruptores — nos temas
escuro e claro.

## Conteúdo

```
design-glass/
├── SKILL.md       instruções da skill (estrutura, componentes, tokens, receitas e regras)
├── glass.css      kit pronto: tokens + componentes .gl-*
├── exemplo.html   painel de demonstração (troca de tema e de cor de fundo)
└── NOTICE.md      créditos: regras de UI/UX adaptadas do ui-ux-pro-max (MIT)
```

As escalas de resolução (375 · 768 · 1024 · 1440), espaço (grade 4/8), texto
(12 · 14 · 16 · 18 · 24 · 32), movimento e as regras de texto dentro de caixas vêm do
[ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), adaptadas ao vidro.

## Instalar

Para usar em todos os projetos, copie a pasta `design-glass` para a pasta de skills do usuário:

- Windows: `C:\Users\<você>\.claude\skills\design-glass`
- macOS / Linux: `~/.claude/skills/design-glass`

Ou só num projeto: `<projeto>/.claude/skills/design-glass`.

```bash
git clone <url-deste-repositório> skill-design-glass
cp -r skill-design-glass/design-glass ~/.claude/skills/
```

## Usar

No Claude Code, peça algo como *"aplica o design glass nesta página"* ou *"cria um
painel novo no estilo glass da Apple"*. A skill também pode ser chamada com `/design-glass`.

Sem o Claude, dá para usar só o CSS:

```html
<html class="glass" data-theme="dark" data-fundo="azul">
  <link rel="stylesheet" href="glass.css">
```

e as classes `.gl-*`. Abra `exemplo.html` para ver tudo funcionando.

## Acessibilidade

Contraste mínimo 4.5:1, alvos de 44px, foco visível, animações só com
`prefers-reduced-motion: no-preference` e peças sólidas com
`prefers-reduced-transparency: reduce`.
