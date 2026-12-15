# Chroma Rush

A browser-based 3D game project built with Next.js, React and Three.js. The game interface is loaded client-side and uses a custom loading screen.

## Technology

- Next.js App Router and React
- Three.js for browser-based 3D rendering
- TypeScript and Tailwind CSS
- PostgreSQL and Drizzle dependencies for server-side data features

## Quick start

Use a current Node.js version, pnpm and a WebGL-capable browser.

```bash
git clone https://github.com/daggerm29-oss/Chrome-rush.git
cd Chrome-rush
pnpm install
pnpm dev
```

Open the local address printed in the terminal.

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start development server |
| `pnpm build` | Create a production build |
| `pnpm start` | Run the production server |

## Repository layout

- `app/` — application routes
- `components/game/` — game interface
- `lib/` — application and game logic
- `public/` — static assets
- `scripts/` — project scripts

## Project status

Experimental development project. Browser and device compatibility may vary. Features requiring backend services need separate configuration.

## Contributing

Use [GitHub Issues](https://github.com/daggerm29-oss/Chrome-rush/issues) for reproducible bugs and suggestions. For pull requests, describe your changes and test them in a supported browser.

## License

The original project software is licensed under the [MIT License](LICENSE). Third-party dependencies, datasets, imagery, models, trademarks and other assets retain their respective licenses and usage terms; the MIT grant does not extend to rights the project does not own.
