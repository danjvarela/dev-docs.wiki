# storefront

Customer-facing web application combining marketing, product catalog, shopping cart, and checkout functionality for both B2B and B2C users, with login-based pricing and seamless integration with internal ERP and API systems.

## Project Structure

```text
src/
├── components/          # Reusable UI components (Svelte & Astro)
│   ├── home/            # Home page components
│   └── layouts/         # Layout-level components (footer, etc.)
├── layouts/             # Page layout wrappers
│   ├── base-layout.astro
│   └── page-layout.astro
├── lib/                 # Utilities & helpers
├── types/               # TypeScript type definitions
└── pages/               # File-based routing (each file = a route)
```

Astro looks for `.astro` or `.md` files in `src/pages/`. Each page is exposed as a route based on its file name. Static assets go in `public/`.

## Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                       |
| :------------------------ | :------------------------------------------- |
| `pnpm install`            | Installs dependencies                        |
| `pnpm dev`                | Starts local dev server at `localhost:4321`  |
| `pnpm build`              | Build your production site to `./dist/`      |
| `pnpm preview`            | Preview your build locally, before deploying |
| `pnpm lint`               | Run ESLint                                   |
| `pnpm lint:fix`           | Auto-fix lint issues                         |
| `pnpm format`             | Format with Prettier                         |
| `pnpm check`              | TypeScript, Astro & Svelte diagnostics       |
| `pnpm astro -- --help`    | Get help using the Astro CLI                 |
| `pnpm playwright:install` | Install Playwright browsers (one-time)       |
| `pnpm test:e2e`           | Run end-to-end tests (requires dev server)   |
| `pnpm test:e2e:ui`        | Run e2e tests with interactive UI            |

## AI-Assisted Development

This project is configured with GitHub Copilot custom agents, MCP servers, and scoped instructions. See [docs/ai-agents.md](docs/ai-agents.md) for the full setup guide.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for project conventions, file structure, and path aliases.

## Learn More

Check [the Astro documentation](https://docs.astro.build) or join the [Discord server](https://astro.build/chat).
