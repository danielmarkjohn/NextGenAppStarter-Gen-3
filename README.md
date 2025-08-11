# NextGenApp — Next.js Fullstack Boilerplate

Features:
- Next.js (App Router) + TypeScript + Tailwind
- Redux Toolkit + Apollo Client
- GraphQL via /api/graphql (apollo-server-micro)
- MongoDB (Mongoose) models and seed script
- JWT auth with refresh tokens (HttpOnly cookies)
- OpenAPI (public/openapi.json) + swagger static UI
- Dockerfile + docker-compose + nginx proxy
- Generator scripts: component/page/resolver
- Github Actions CI template, ESLint, Prettier, Jest

Quickstart:
1. cp .env.example .env
2. npm ci
3. npm run dev
4. Open http://localhost:3000

Docker quickstart (requires docker-compose):
1. cd infra
2. docker-compose up --build

Generator examples:
- npm run gen:component -- ComponentName
- npm run gen:page -- pageName
- npm run gen:resolver -- ResolverName


## Additional features added
- Playwright E2E tests: `npm run e2e`
- Storybook for components: `npm run storybook`
- Dynamic Swagger UI served at `/api/docs` (reads public/openapi.json)
- RBAC middleware and protected sample page at `/protected`
- Forgot / Reset password API stubs (integrate SendGrid by adding your API key)
- Generator scripts now update exports and attempt to wire resolvers/typeDefs
- Helm chart in `infra/helm` and k8s manifests in `infra/k8s`
- GitHub Actions workflow to build/push to ECR and deploy to EKS via Helm (configure secrets)
