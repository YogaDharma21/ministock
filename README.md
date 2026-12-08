# MiniStock

MiniStock is a polyglot monorepo for inventory, warehouse, and merchant management microservices and web application.

## Project Structure

```
apps/
├── backend/    # Go microservices (api-gateway, user, product, warehouse, merchant, transaction, notification)
└── website/    # Vue.js 3 web frontend (ministock-vue)

bruno/          # Bruno API collection
docker/         # Root Docker configurations
docs/           # Architecture documentation
scripts/        # Utility scripts
.github/        # CI/CD workflows
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) and [pnpm](https://pnpm.io/) (for `apps/website`)
- [Docker](https://www.docker.com/) (for containerization)
- [Go](https://go.dev/) (for `apps/backend` services)

### Running Backend Infrastructure

```bash
docker-compose -f apps/backend/docker-compose.yml up -d
```

### Running Frontend

```bash
cd apps/website
pnpm install
pnpm dev
```

## CI/CD

This repository uses GitHub Actions with path-based filtering:
- Changes to `apps/web/**` trigger web app builds
- Changes to `apps/backend/**` trigger backend builds

## License

[MIT](LICENSE)
