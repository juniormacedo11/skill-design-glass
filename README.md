# Skill Design Glass

Skill para o [Claude Code](https://claude.com/claude-code) que aplica um visual
**glass (glassmorphism)** acessível a páginas e módulos web: vidro fosco
azul-marinho no tema escuro, vidro leitoso no tema claro, brilhos no fundo,
cartões translúcidos, botões, abas, formulários e gráficos com brilho.

## Conteúdo

```
design-glass/
├── SKILL.md       instruções da skill (tokens, componentes, receitas e regras)
├── glass.css      kit pronto: tokens + componentes .gl-*
└── exemplo.html   página de demonstração nos dois temas
```

## Instalar

Para usar em todos os projetos, copie a pasta `design-glass` para a pasta de skills do usuário:

- Windows: `C:\Users\<você>\.claude\skills\design-glass`
- macOS / Linux: `~/.claude/skills/design-glass`

Ou, só num projeto: `<projeto>/.claude/skills/design-glass`.

```bash
git clone <url-deste-repositório> skill-design-glass
cp -r skill-design-glass/design-glass ~/.claude/skills/
```

## Usar

No Claude Code, peça algo como *"aplica o design glass nesta página"* ou
*"cria um módulo novo com visual glass"*. A skill também pode ser chamada
diretamente com `/design-glass`.

Sem o Claude, dá para usar só o CSS: copie `glass.css`, coloque
`class="glass" data-theme="dark"` (ou `light`) no `<html>` e use as classes `.gl-*`.
Abra `exemplo.html` para ver todos os componentes.

## Acessibilidade

Contraste mínimo 4.5:1, alvos de 44px, foco visível, animações só com
`prefers-reduced-motion: no-preference` e caixas sólidas com
`prefers-reduced-transparency: reduce`.
