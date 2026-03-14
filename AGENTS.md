# DevRoast

- App web em `Next.js 16` + `React 19`, criado durante o evento NLW da Rocketseat.
- Proposta do produto: receber trechos de codigo, gerar uma avaliacao em tom de roast e destacar ranking/feedback visual.

## Estrutura

- `src/app`: rotas, layout global e estilos base.
- `src/components/ui`: biblioteca de componentes reutilizaveis do app.
- `src/lib`: utilitarios compartilhados.

## Padroes Globais

- Manter a identidade terminal/dev: JetBrains Mono, tom irreverente, UI escura e foco em snippets, score e leaderboard.
- Reutilizar tokens de `src/app/globals.css`; evitar valores hardcoded quando existir token equivalente.
- Em `src/components/ui`, seguir `named exports`, `forwardRef`, `ComponentProps<'...'>` e variantes com `tailwind-variants`.
- Preferir componentes pequenos, composiveis e acessiveis, com estados de `focus-visible`, `disabled` e semantica HTML correta.
