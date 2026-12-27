<div align="center">

<img src="./.github/assets/logo.svg" alt="awesome logo: a lens scans an index of packages and settles on the one that fits" width="140" height="140">

<h1>Awesome tada5hi</h1>

**Libraries, frameworks and tools built and maintained by [tada5hi](https://github.com/tada5hi).**

Before writing a utility from scratch, check here: there might already be a package for it.<br>
Includes the [authup](https://github.com/authup) and [routup](https://github.com/routup) ecosystems.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[Contents](#contents) · [Agent Skills](#agent-skills) · [Also Maintaining](#also-maintaining) · [License](#license)

</div>

---

<!-- package-list
Read by the package-list-query and package-list-refresh skills (https://github.com/tada5hi/skills).
Entry format, one entry per repository, keep it strict:
- **[name](https://github.com/owner/repo)** – Short description ending with a period.\
  **Packages**
  - `pkg-a`
  - `pypi: pkg-b`
Items without a prefix are npm packages; other prefixes: pypi, action, image, plugin.
Leave out the block when the entry is one npm package with the same name. Monorepos list the packages a consumer installs, not every internal one.

owners: tada5hi, authup, routup
exclude:
- tada5hi/typescript-swagger: superseded by tada5hi/trapi
- tada5hi/docker-scan: superseded by tada5hi/docken
- tada5hi/monorepo-publish-action: superseded by tada5hi/monoship
- tada5hi/tada5hi: profile README
- tada5hi/typeorm-extension-test-esm: test fixture
- authup/adapters: superseded by authup/authup
- authup/demo: demo app
- authup/documentation: docs site
- authup/helm: deployment
- authup/vue2: legacy backport
- routup/docs-theme: theme of the routup docs sites
- routup/templates: starter templates
- tada5hi/awesome: this list
- @authup/*-console: console app bundles
- @authup/*-kit: internal toolkits, pulled in by the listed packages
- @authup/*-theme: pulled in by @authup/client-web-kit
- @authup/server-config: internal
- @authup/errors: internal
- @authup/kit: internal
- @authup/i18n: internal
- @authup/specs: internal
- @authup/client-web-admin: not published
- @rapiq/adapter-kit: internal, pulled in by the adapters
- @trapi/core: internal
- @vuecs/*: listed packages cover the entry points; components install on demand
- @tada5hi/eslint-config-*: replaced by @tada5hi/eslint-config
-->

## Contents

- [Databases & ORM](#databases--orm)
- [REST APIs & HTTP](#rest-apis--http)
- [Routing](#routing)
- [Authentication & Authorization](#authentication--authorization)
- [Validation & Errors](#validation--errors)
- [Objects & Data](#objects--data)
- [Application Structure & Messaging](#application-structure--messaging)
- [Configuration, Environment & Files](#configuration-environment--files)
- [Internationalization](#internationalization)
- [Frontend](#frontend)
- [Desktop](#desktop)
- [Text & Content](#text--content)
- [Docker, Helm & Releases](#docker-helm--releases)
- [Developer Tooling](#developer-tooling)
- [Agent Skills](#agent-skills)
- [Also Maintaining](#also-maintaining)

## Databases & ORM

- **[typeorm-extension](https://github.com/tada5hi/typeorm-extension)** – Create, drop, migrate and seed TypeORM databases, detect schema drift, take advisory locks and classify database errors.
- **[repoly](https://github.com/tada5hi/repoly)** – Entity repositories behind one contract, with TypeORM, Drizzle and in-memory implementations, transactions and row locks.\
  **Packages**
  - `repoly`
  - `@repoly/typeorm`
  - `@repoly/drizzle`
  - `@repoly/memory`
  - `@repoly/test-kit`
- **[redis-extension](https://github.com/tada5hi/redis-extension)** – Key watchers, typed values, scoreboards and key paths for ioredis clients and clusters.

## REST APIs & HTTP

- **[rapiq](https://github.com/tada5hi/rapiq)** – Typed REST queries (fields, filters, relations, pagination, sort) end-to-end: builders, parsers, URL codec and SQL, TypeORM, Drizzle, Prisma and in-memory adapters, plus an experimental result cache.\
  **Packages**
  - `@rapiq/core`
  - `@rapiq/codec-url`
  - `@rapiq/parser-simple`
  - `@rapiq/parser-expression`
  - `@rapiq/parser-mongo`
  - `@rapiq/adapter-typeorm`
  - `@rapiq/adapter-sql`
  - `@rapiq/adapter-drizzle`
  - `@rapiq/adapter-prisma`
  - `@rapiq/adapter-memory`
  - `@rapiq/cache`
  - `@rapiq/cache-redis`
- **[hapic](https://github.com/tada5hi/hapic)** – Tiny fetch-based HTTP client with ready-made clients for OAuth2, Vault, Harbor, Loki, VictoriaLogs, YouTube, Instagram and TikTok.\
  **Packages**
  - `hapic`
  - `@hapic/oauth2`
  - `@hapic/vault`
  - `@hapic/harbor`
  - `@hapic/loki`
  - `@hapic/victorialogs`
  - `@hapic/youtube`
  - `@hapic/instagram`
  - `@hapic/tiktok`
- **[trapi](https://github.com/tada5hi/trapi)** – Generate REST API metadata and OpenAPI/Swagger documents from TypeScript decorators.\
  **Packages**
  - `@trapi/cli`
  - `@trapi/metadata`
  - `@trapi/swagger`
  - `@trapi/preset-decorators-express`
  - `@trapi/preset-typescript-rest`

## Routing

- **[routup](https://github.com/routup/routup)** – Fast, lightweight, runtime-agnostic and asynchronous routing framework.
- **[routup plugins](https://github.com/routup/plugins)** – Body, cookie and query parsing, file uploads, CORS, static assets, decorators, i18n, request logging, Prometheus metrics, rate limiting and Swagger UI for routup.\
  **Packages**
  - `@routup/basic`
  - `@routup/body`
  - `@routup/cookie`
  - `@routup/query`
  - `@routup/cors`
  - `@routup/assets`
  - `@routup/decorators`
  - `@routup/i18n`
  - `@routup/logger`
  - `@routup/prometheus`
  - `@routup/rate-limit`
  - `@routup/rate-limit-redis`
  - `@routup/swagger-ui`
  - `@routup/upload`

## Authentication & Authorization

- **[authup](https://github.com/authup/authup)** – Self-hosted IAM: OAuth2 and OpenID Connect provider with realms, RBAC and ABAC policies, MFA, admin and account consoles.\
  **Packages**
  - `authup`
  - `create-authup`
  - `@authup/server-core`
  - `@authup/access`
  - `@authup/core-kit`
  - `@authup/core-http-kit`
  - `@authup/client-web-kit`
  - `@authup/client-web-nuxt`
  - `@authup/client-web-components`
  - `@authup/server-adapter-node`
  - `@authup/server-adapter-web`
  - `@authup/server-adapter-socket-io`
  - `@authup/server-adapter-redis`
- **[authup python-sdk](https://github.com/authup/python-sdk)** – Python plugins for authup: FastAPI, ASGI, httpx and requests integrations.\
  **Packages**
  - `pypi: authup`
- **[vouchly](https://github.com/tada5hi/vouchly)** – Verify OAuth2 and OIDC tokens against trusted issuers: JWT, introspection and certificate-bound tokens, on any Web runtime.

## Validation & Errors

- **[validup](https://github.com/tada5hi/validup)** – Compose validators and nested containers onto object paths, with Zod, Standard Schema, validator.js and Vue 3 integrations.\
  **Packages**
  - `validup`
  - `@validup/zod`
  - `@validup/standard-schema`
  - `@validup/validator-js`
  - `@validup/vue`
- **[ebec](https://github.com/tada5hi/ebec)** – Extensible, type-safe error classes with code derivation, message interpolation, grouping, JSON serialization and 43 ready-made HTTP errors.\
  **Packages**
  - `@ebec/core`
  - `@ebec/http`

## Objects & Data

- **[smob](https://github.com/tada5hi/smob)** – Zero-dependency, safe deep merge of objects and arrays with customizable behavior.
- **[pathtrace](https://github.com/tada5hi/pathtrace)** – Get, set and check values at any path in nested objects and arrays.
- **[dycraft](https://github.com/tada5hi/dycraft)** – Shape objects dynamically with default values and getters.
- **[continu](https://github.com/tada5hi/continu)** – Zero-dependency key-value container with defaults, transformers and validators for nested options.
- **[twinop](https://github.com/tada5hi/twinop)** – Derive parallel sync and async APIs from one shared generator body.

## Application Structure & Messaging

- **[eldin](https://github.com/tada5hi/eldin)** – Lightweight, type-safe dependency injection container with scoped lifetimes and hierarchical containers.
- **[orkos](https://github.com/tada5hi/orkos)** – Modular application orchestrator with dependency-ordered startup and shutdown.
- **[singa](https://github.com/tada5hi/singa)** – Tiny library to create and manage singleton instances.
- **[hubwire](https://github.com/tada5hi/hubwire)** – Components with a start/stop/status lifecycle, command handlers, scheduled jobs and a message bus routing commands between them.\
  **Packages**
  - `hubwire`
  - `@hubwire/amqp`
  - `@hubwire/test`
- **[amqp-extension](https://github.com/tada5hi/amqp-extension)** – Publish and consume RabbitMQ messages without amqplib boilerplate: reconnects, exchange and queue setup, payload encoding.

## Configuration, Environment & Files

- **[confinity](https://github.com/tada5hi/confinity)** – Declare a typed configuration once, then load and validate it from files, environment variables, secret files and overrides, with JSON Schema export.
- **[envix](https://github.com/tada5hi/envix)** – Read, transform and require environment variables across Node.js, Deno, Bun and the browser.
- **[locter](https://github.com/tada5hi/locter)** – Locate files with glob patterns and read or write them by format (JSON, YAML, conf, text, TS/JS modules), and resolve module specifiers to file paths.

## Internationalization

- **[ilingo](https://github.com/tada5hi/ilingo)** – Lightweight, framework-agnostic translation library with file-system store, Vue 3, validup, Vuelidate and vuecs integrations.\
  **Packages**
  - `ilingo`
  - `@ilingo/fs`
  - `@ilingo/vue`
  - `@ilingo/validup`
  - `@ilingo/validup-vue`
  - `@ilingo/vuelidate`
  - `@ilingo/vuecs`

## Frontend

- **[vuecs](https://github.com/tada5hi/vuecs)** – Vue 3 theming framework: themeable components, design tokens, dark mode and runtime palettes with Tailwind, Bootstrap and Bulma themes.\
  **Packages**
  - `@vuecs/core`
  - `@vuecs/design`
  - `@vuecs/theme-tailwind`
  - `@vuecs/theme-bootstrap`
  - `@vuecs/theme-bulma`
  - `@vuecs/nuxt`
  - `@vuecs/forms`
  - `@vuecs/table`
  - `@vuecs/list`
  - `@vuecs/overlays`
  - `@vuecs/navigation`
  - `@vuecs/pagination`
  - `@vuecs/tree`

## Desktop

- **[vitron](https://github.com/tada5hi/vitron)** – Build Windows, Linux and macOS desktop apps from modern web projects with Vite and Electron.

## Text & Content

- **[bulletin-board-code](https://github.com/tada5hi/bulletin-board-code)** – Convert BBCode to HTML and back.
- **[mime-explorer](https://github.com/tada5hi/mime-explorer)** – Look up MIME types by path or extension, with meta information and standard extensions per type.

## Docker, Helm & Releases

- **[docken](https://github.com/tada5hi/docken)** – Utilities on top of dockerode, including scanning organized Dockerfiles on the file system.
- **[craneship](https://github.com/tada5hi/craneship)** – Build, tag and push Docker images with tags derived from the git ref, as GitHub Action, CLI and library.
- **[hevi](https://github.com/tada5hi/hevi)** – Version and release Helm charts: bump versions across file:// dependencies, push to OCI registries and GitHub Pages.
- **[hevi-action](https://github.com/tada5hi/hevi-action)** – GitHub Action to run hevi.\
  **Packages**
  - `action: tada5hi/hevi-action`
- **[monoship](https://github.com/tada5hi/monoship)** – Publish only the npm workspace packages the registry is missing, resolving workspace: dependencies and supporting OIDC trusted publishing.
- **[github-runner](https://github.com/tada5hi/github-runner)** – GitHub Actions runner image with libatomic1, g++, make and the GitHub CLI added.\
  **Packages**
  - `image: ghcr.io/tada5hi/github-runner`

## Developer Tooling

- **[javascript](https://github.com/tada5hi/javascript)** – Shared ESLint (TypeScript and Vue), Prettier, commitlint, tsconfig and semantic-release configurations, plus custom ESLint rules.\
  **Packages**
  - `@tada5hi/eslint-config`
  - `@tada5hi/eslint-plugin`
  - `@tada5hi/prettier-config`
  - `@tada5hi/commitlint-config`
  - `@tada5hi/tsconfig`
  - `@tada5hi/semantic-release`

## Agent Skills

- **[skills](https://github.com/tada5hi/skills)** – Curated agent skills for Claude Code and other agents: agent docs, READMEs, release notes, PR review triage, type audits and more.\
  **Packages**
  - `plugin: tada5hi/skills`

## Also Maintaining

- **[rollup/plugins](https://github.com/rollup/plugins)** – The official Rollup plugins.\
  **Packages**
  - `@rollup/plugin-*`
- **[eslint-config-rollup](https://github.com/rollup/eslint-config-rollup)** – Shareable ESLint configuration for Rollup projects.

## License

[CC0 1.0](LICENSE): to the extent possible under law, tada5hi has waived all copyright and related rights to this list.
