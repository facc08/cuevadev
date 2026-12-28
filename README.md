# cueva.dev

Website of **cueva.dev**, two brothers from Guayaquil, Ecuador, who build websites, online stores, web apps and backend systems. It holds the shared home page and each brother's portfolio.

> 🚧 Work in progress.

## Pages

| Page | Path |
| --- | --- |
| Home | `/` |
| Francisco's portfolio | `/francisco` |

## Stack

- [Vue 3](https://vuejs.org/) with `<script setup>` and TypeScript
- [Vue Router](https://router.vuejs.org/)
- [Vite](https://vite.dev/)
- ESLint + Prettier

## Getting started

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev         # start the dev server at http://localhost:5173
npm run build       # type-check and build into dist/
npm run preview     # serve the production build
npm run lint        # lint and auto-fix
npm run format      # format src/ with Prettier
```

## Project structure

```
src/
├── components/     # shared components (header, footer)
├── router/         # routes
├── styles/         # global styles and design tokens
├── views/          # one component per page
├── App.vue
└── main.ts
```

## Roadmap

- [ ] Design tokens, fonts and base styles
- [ ] Logo and favicon
- [ ] Home page sections
- [ ] Francisco's portfolio sections
- [ ] English / Spanish translations
- [ ] Deploy and add the live link here
