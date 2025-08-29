# README.md
# Travelloop

Travelloop is a modern full-stack web application built with Next.js, Prisma, PostgreSQL, Redis, R2 (object storage), and Meilisearch. It leverages a scalable architecture for fast, reliable, and search-optimized travel experiences.

## Architecture Overview

- **Frontend:** [Next.js](https://nextjs.org/) (React-based SSR/SSG framework)
- **Backend:** API routes in Next.js, integrated with [Prisma](https://www.prisma.io/) ORM
- **Database:** [PostgreSQL](https://www.postgresql.org/) for relational data
- **Cache/Session:** [Redis](https://redis.io/) for caching and session management
- **Object Storage:** [R2](https://www.cloudflare.com/products/r2/) for media and file storage
- **Search:** [Meilisearch](https://www.meilisearch.com/) for fast, typo-tolerant search

## Environment Variables

See [.env.example](.env.example) for required variables. Copy and rename to `.env` and fill in your values.

## Scripts

| Command           | Description                |
|-------------------|---------------------------|
| `pnpm dev`        | Start development server  |
| `pnpm build`      | Build for production      |
| `pnpm start`      | Start production server   |

## Pre-commit Hooks

Travelloop uses pre-commit hooks to ensure code quality:

- **Lint:** Checks code style (`pnpm lint`)
- **Format:** Auto-formats code (`pnpm format`)
- **Type-check:** Ensures type safety (`pnpm type-check`)

Hooks are managed via [lint-staged](https://github.com/okonet/lint-staged) and [husky](https://github.com/typicode/husky).

## Getting Started

1. Clone the repo
2. Copy `.env.example` to `.env` and set your values
3. Install dependencies: `pnpm install`
4. Run development server: `pnpm dev`

## License

MIT
