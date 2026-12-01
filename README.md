# How to Master Node.js: The Complete 2027 Backend JavaScript Roadmap

> A free, staged path to mastering Node.js and backend JavaScript: modern JavaScript, the event loop, async patterns, core modules, HTTP APIs, databases, authentication, testing, TypeScript, performance, security and deployment, with time estimates, best resources and projects for every stage.

**Last reviewed: December 2026** (current versions: **Node.js 26 "Lithium"** is the Active LTS since October 2026; **Node.js 24 "Krypton"** is in Maintenance LTS)

If you are searching for **how to master Node.js** or **how to learn backend JavaScript**, this roadmap walks you from JavaScript fundamentals to production-grade Node.js services. It explains what to learn, in what order, how long each stage usually takes, which free resources are worth it, and what to build to prove your skills. It assumes no prior backend experience, but it also works as a gap-filling checklist for working developers.

Paid resources are marked **(paid)**. Everything else is free.

---

## Table of Contents

- [Why Node.js in 2027](#why-nodejs-in-2027)
- [Which Node.js Version to Use](#which-nodejs-version-to-use)
- [The Roadmap at a Glance](#the-roadmap-at-a-glance)
- [Stage 0: Setup](#stage-0-setup)
- [Stage 1: Modern JavaScript](#stage-1-modern-javascript)
- [Stage 2: How Node.js Works](#stage-2-how-nodejs-works)
- [Stage 3: Core Modules and the Standard Library](#stage-3-core-modules-and-the-standard-library)
- [Stage 4: Packages, Modules and Tooling](#stage-4-packages-modules-and-tooling)
- [Stage 5: HTTP and Web Frameworks](#stage-5-http-and-web-frameworks)
- [Stage 6: Databases and Data Access](#stage-6-databases-and-data-access)
- [Stage 7: Authentication and Security](#stage-7-authentication-and-security)
- [Stage 8: Testing](#stage-8-testing)
- [Stage 9: TypeScript for Node.js](#stage-9-typescript-for-nodejs)
- [Stage 10: Performance, Scaling and Reliability](#stage-10-performance-scaling-and-reliability)
- [Stage 11: Deployment and Operations](#stage-11-deployment-and-operations)
- [Framework Comparison](#framework-comparison)
- [Node.js vs Deno vs Bun](#nodejs-vs-deno-vs-bun)
- [Best Free Courses and Docs](#best-free-courses-and-docs)
- [Books](#books)
- [YouTube Channels](#youtube-channels)
- [Projects by Level](#projects-by-level)
- [Interview Preparation](#interview-preparation)
- [Common Mistakes](#common-mistakes)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)

---

## Why Node.js in 2027

- **One language across the stack:** JavaScript/TypeScript on the frontend and backend, shared types and validation code.
- **Excellent for I/O-heavy work:** APIs, real-time apps, proxies, queues and integrations, thanks to non-blocking I/O.
- **Huge ecosystem:** npm is the largest package registry in the world.
- **Modern built-ins:** `fetch`, a test runner, watch mode, `.env` file loading, a permission model, built-in SQLite, WebSocket client and native TypeScript type stripping mean fewer dependencies than a few years ago.
- **Widely used** by startups and large companies for APIs, backend-for-frontend layers, serverless functions and tooling.

---

## Which Node.js Version to Use

Node.js release lines move through **Current → Active LTS → Maintenance LTS → End of life**. Production apps should run an LTS line. Dates below come from the official [Release schedule](https://github.com/nodejs/Release) and the [previous releases page](https://nodejs.org/en/about/previous-releases).

| Version | Codename | Status (Dec 2026) | End of life |
|---|---|---|---|
| Node.js 26 | Lithium | **Active LTS** (since Oct 28, 2026) | April 30, 2029 |
| Node.js 24 | Krypton | Maintenance LTS | April 30, 2028 |
| Node.js 22 | Jod | Maintenance LTS | April 30, 2027 |
| Node.js 20 and older | - | End of life | - |

**Best pick:** Node.js 26 for new projects. Plan upgrades of Node 22 apps before April 2027.

**Release model change:** Node.js 26 is the last line under the old "two majors a year" model. Starting with Node.js 27 (planned for April 2027), the project moves to one major release per year, and every release line becomes LTS.

Notable recent changes worth knowing (see the [Node.js 26.0.0 release notes](https://nodejs.org/en/blog/release/v26.0.0)):

- The **Temporal** date/time API is enabled by default in Node.js 26.
- V8 14.6 brings `Map.prototype.getOrInsert()`, `getOrInsertComputed()` and `Iterator.concat()`.
- **TypeScript type stripping** is stable: `node app.ts` runs TypeScript files that use erasable syntax (see the [TypeScript docs](https://nodejs.org/api/typescript.html)). The `--experimental-transform-types` flag was removed in 26.
- `module.register()` is runtime-deprecated, and some legacy internal stream modules were removed.

---

## The Roadmap at a Glance

Time estimates assume about 10 hours per week.

| Stage | Topic | Time | You are done when you can... |
|---|---|---|---|
| 0 | Setup | 1-2 days | Install Node with a version manager, run scripts, use the debugger |
| 1 | Modern JavaScript | 4-8 weeks | Use closures, classes, modules, promises and `async`/`await` fluently |
| 2 | How Node works | 2 weeks | Explain the event loop, libuv, microtasks vs macrotasks, and why blocking is bad |
| 3 | Core modules | 3 weeks | Use `fs`, `path`, `events`, `streams`, `http`, `crypto`, `child_process`, `worker_threads` |
| 4 | Packages and tooling | 1-2 weeks | Manage dependencies, understand ESM vs CommonJS, lint and format code |
| 5 | HTTP and frameworks | 4 weeks | Build a REST API with routing, validation, error handling and logging |
| 6 | Databases | 4 weeks | Model data in PostgreSQL, run migrations, avoid N+1 queries, use Redis |
| 7 | Auth and security | 3 weeks | Implement sessions or tokens securely, hash passwords, defend against OWASP Top 10 |
| 8 | Testing | 2 weeks | Write unit, integration and API tests that run in CI |
| 9 | TypeScript | 3 weeks | Build a fully typed service with validated inputs |
| 10 | Performance and scaling | 3-4 weeks | Profile CPU and memory, use streams, workers, caching and queues |
| 11 | Deployment and ops | 2-3 weeks | Ship a containerized service with health checks, logs, metrics and graceful shutdown |

**Total:** about 8-11 months part-time to a strong junior backend level. Frontend developers who already know JavaScript can often skip most of stage 1 and finish in 4-6 months.

---

## Stage 0: Setup

- Install Node.js with a version manager so you can switch versions per project: [nvm](https://github.com/nvm-sh/nvm) (macOS/Linux), [fnm](https://github.com/Schniz/fnm) (cross-platform, fast) or [Volta](https://volta.sh).
- Use an editor with good JavaScript/TypeScript support (VS Code is the common default).
- Learn to run `node file.js`, use the REPL, `node --watch` for auto-restart, and `node --inspect` with Chrome DevTools or your editor's debugger.
- Learn `npm init`, `npm install`, `npm run`, and `npx`.

---

## Stage 1: Modern JavaScript

**Time:** 4-8 weeks. Node.js skills are JavaScript skills; weak JavaScript is the most common reason people struggle with backend Node.

Learn:
- Values, types and coercion; `let`/`const`; equality.
- Functions, scope, closures, `this`, arrow functions.
- Objects, prototypes, classes, getters/setters, private fields (`#x`).
- Arrays and their methods (`map`, `filter`, `reduce`, `find`, `flatMap`, `toSorted`).
- Destructuring, spread/rest, optional chaining, nullish coalescing.
- Modules: `import`/`export`.
- Errors: `try`/`catch`, custom error classes, `error.cause`.
- Asynchronous JavaScript: callbacks → promises → `async`/`await`; `Promise.all`, `allSettled`, `race`, `any`.
- Iterators and generators, async iterators (`for await`).
- `Map`, `Set`, `WeakMap`; dates with `Temporal`.

**Best resources:**

| Resource | Cost | Why |
|---|---|---|
| [The Modern JavaScript Tutorial](https://javascript.info) | Free | **Best pick.** Thorough, current, with exercises |
| [MDN JavaScript Guide and Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Free | The authoritative reference |
| [Eloquent JavaScript](https://eloquentjavascript.net) by Marijn Haverbeke | Free online | Excellent book, including a Node.js chapter |
| [You Don't Know JS Yet](https://github.com/getify/You-Dont-Know-JS) by Kyle Simpson | Free on GitHub | Deep understanding of scope, closures, types |
| [Exercism JavaScript track](https://exercism.org/tracks/javascript) | Free | Practice with mentor feedback |

---

## Stage 2: How Node.js Works

**Time:** 2 weeks. This stage separates people who use Node from people who understand it.

- **Architecture:** V8 runs your JavaScript; libuv provides the event loop, thread pool and async I/O; C++ bindings connect them.
- **The event loop phases:** timers, pending callbacks, poll, check (`setImmediate`), close callbacks. Read the official [event loop guide](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick).
- **Microtasks vs macrotasks:** `process.nextTick` and promise callbacks run before the loop continues.
- **The thread pool:** file system, DNS lookup, crypto and zlib use it; its default size is 4 (`UV_THREADPOOL_SIZE`).
- **Blocking the event loop:** synchronous loops, `JSON.parse` of huge payloads, sync crypto, catastrophic regular expressions. One slow request can stall every request.
- **Memory:** V8 heap, garbage collection, how leaks happen (global caches, listeners, closures).

**Exercise:** write a script that logs the order of `setTimeout`, `setImmediate`, `process.nextTick` and `Promise.resolve().then` callbacks; predict the output first. Then build a small HTTP server, add a CPU-heavy endpoint, and measure how it affects a fast endpoint under load.

---

## Stage 3: Core Modules and the Standard Library

**Time:** 3 weeks. Keep the [Node.js API docs](https://nodejs.org/api/) open.

| Module | What to learn |
|---|---|
| `node:fs/promises`, `node:path` | Reading/writing files, directories, path handling across OSes |
| `node:events` | `EventEmitter`, error events, `once`, avoiding listener leaks |
| [`node:stream`](https://nodejs.org/api/stream.html) | Readable, Writable, Transform, `pipeline()`, backpressure |
| `node:http` / `node:https` | Raw servers and requests (understand them before frameworks) |
| `fetch` (global) | HTTP client built on [undici](https://github.com/nodejs/undici) |
| `node:crypto` | Hashing, random IDs (`randomUUID`), `scrypt`, timing-safe comparison |
| `node:child_process` | Spawning processes, `execFile` vs `exec` (and injection risks) |
| [`node:worker_threads`](https://nodejs.org/api/worker_threads.html) | CPU-bound work off the main thread |
| `node:cluster` | Multi-process servers (often replaced by containers/orchestrators) |
| [`node:test`](https://nodejs.org/api/test.html) | Built-in test runner and mocking |
| [`node:sqlite`](https://nodejs.org/api/sqlite.html) | Built-in SQLite (release candidate stability in recent versions) |
| `node:util` | `parseArgs`, `styleText`, `promisify`, `inspect` |
| `process` | `env`, `argv`, exit codes, signals, `--env-file` |
| [Permission model](https://nodejs.org/api/permissions.html) | Restrict file system, child process and worker access (stable) |

**Exercises:**
- A CLI that copies a large file using streams and shows progress, without loading the file into memory.
- A log tailer that watches a file and emits events for error lines.
- A hashing tool that uses worker threads to hash many files in parallel.

---

## Stage 4: Packages, Modules and Tooling

**Time:** 1-2 weeks.

- **ESM vs CommonJS:** `"type": "module"`, `.mjs`/`.cjs`, `import` vs `require`. Recent Node versions can `require()` synchronous ES modules, which eased the migration. Prefer ESM for new code.
- **`package.json`:** `scripts`, `dependencies` vs `devDependencies`, `engines`, `exports`.
- **Semantic versioning** and lockfiles; why you commit `package-lock.json`.
- **Package managers:** npm (default), [pnpm](https://pnpm.io) (fast, disk-efficient, strict), Yarn.
- **Supply chain hygiene:** `npm audit`, minimal dependencies, checking maintenance status, avoiding typosquats, being careful with install scripts.
- **Linting and formatting:** [ESLint](https://eslint.org) and [Prettier](https://prettier.io), or [Biome](https://biomejs.dev) as a single fast tool.

---

## Stage 5: HTTP and Web Frameworks

**Time:** 4 weeks.

Learn the HTTP fundamentals well: methods, status codes, headers, content negotiation, caching headers, CORS, cookies. Then:

- Routing, middleware, request validation (for example with [Zod](https://zod.dev)), centralized error handling.
- REST API design: resources, pagination, filtering, idempotency, versioning, consistent error format. Document with [OpenAPI](https://www.openapis.org).
- Structured logging with [Pino](https://github.com/pinojs/pino).
- File uploads with streams; rate limiting; request timeouts.
- Real-time: WebSockets ([ws](https://github.com/websockets/ws), [Socket.IO](https://socket.io)) and Server-Sent Events.
- Alternatives to REST: [GraphQL](https://graphql.org/learn/) and [tRPC](https://trpc.io) for TypeScript monorepos.

**Best pick:** learn **Express** first (most tutorials and job listings) or **Fastify** (faster, schema-based validation, excellent TypeScript support). See the [framework comparison](#framework-comparison).

**Project:** a REST API for a bookmarks or notes app with validation, pagination, errors in a consistent JSON format, request logging and an OpenAPI description.

---

## Stage 6: Databases and Data Access

**Time:** 4 weeks.

- **SQL first:** PostgreSQL is the best default. Learn schema design, primary/foreign keys, indexes, joins, transactions, isolation levels. Start with the [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html).
- **Connection pooling** and why opening a connection per request is a problem.
- **Migrations** in version control.
- **Avoiding SQL injection:** always use parameterized queries.
- **N+1 queries** and how to detect them.
- **Redis** ([docs](https://redis.io/docs/latest/)) for caching, rate limiting, sessions and simple queues.
- **Document databases:** MongoDB ([Node driver docs](https://www.mongodb.com/docs/drivers/node/current/), [Mongoose](https://mongoosejs.com)) when your data fits the model.

### Data access options

| Tool | Style | Best for |
|---|---|---|
| [node-postgres (pg)](https://node-postgres.com) | Raw SQL driver | Learning SQL properly; full control |
| [Kysely](https://kysely.dev) | Type-safe query builder | TypeScript users who like SQL |
| [Drizzle ORM](https://orm.drizzle.team) | Lightweight TypeScript ORM, SQL-like | Modern TypeScript projects |
| [Prisma](https://www.prisma.io/docs) | Schema-first ORM with generated client | Fast productivity, great DX |
| [TypeORM](https://typeorm.io) / [Sequelize](https://sequelize.org) | Classic ORMs | Existing codebases, NestJS projects |

**Best pick:** learn raw SQL with `pg` first, then use Drizzle or Prisma in projects.

---

## Stage 7: Authentication and Security

**Time:** 3 weeks.

- **Passwords:** never store plaintext; use `scrypt` (built into `node:crypto`), bcrypt or argon2.
- **Sessions vs tokens:** server-side sessions with secure, `HttpOnly`, `SameSite` cookies are the simplest safe default for web apps; JWTs suit some API and service-to-service cases but are easy to misuse (no easy revocation, long expirations, storing them in `localStorage`).
- **OAuth 2.0 / OpenID Connect** for "Sign in with..." flows; consider libraries like [Auth.js](https://authjs.dev) or [Better Auth](https://www.better-auth.com).
- **Authorization:** role- and resource-based checks on every request.
- **OWASP risks:** injection, broken access control, SSRF, XSS (for server-rendered pages), insecure deserialization, vulnerable dependencies. Read the [OWASP Top 10](https://owasp.org/www-project-top-ten/) and the [OWASP Node.js Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html).
- **Node-specific:** prototype pollution, ReDoS (regular-expression denial of service), `child_process` command injection, path traversal. See the official [Node.js security best practices](https://nodejs.org/en/learn/getting-started/security-best-practices).
- **Secrets:** environment variables or a secret manager, never in Git.

---

## Stage 8: Testing

**Time:** 2 weeks, then continuously.

| Tool | Use |
|---|---|
| [`node:test`](https://nodejs.org/api/test.html) | Built-in runner with mocks, coverage and watch mode; zero dependencies |
| [Vitest](https://vitest.dev) | Fast, modern, great TypeScript support |
| [Jest](https://jestjs.io) | Very widely used, especially in older codebases |
| [Supertest](https://github.com/ladjs/supertest) | HTTP assertions against your app |
| [Playwright](https://playwright.dev) | End-to-end browser tests |
| Testcontainers | Real databases in tests via Docker |

Test the API through HTTP with a real database for your most valuable tests; unit test pure logic. Run tests in CI on every pull request.

---

## Stage 9: TypeScript for Node.js

**Time:** 3 weeks.

TypeScript is used in a large share of professional Node.js codebases. Learn:
- Types, interfaces, unions and narrowing, generics, utility types.
- `strict` mode and `tsconfig.json` options for Node (`module`/`moduleResolution` `nodenext`).
- Runtime validation at the boundaries (Zod or similar), because TypeScript types disappear at runtime.
- Running TypeScript: Node's native type stripping (`node app.ts`) for erasable syntax, `tsc` for type checking, or tools like `tsx`.
- Typed linting with [typescript-eslint](https://typescript-eslint.io).

Resource: the official [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html).

---

## Stage 10: Performance, Scaling and Reliability

**Time:** 3-4 weeks.

- **Measure first:** load test with [autocannon](https://github.com/mcollina/autocannon) or [k6](https://k6.io); profile with `--cpu-prof`, `--heap-prof` and DevTools; see the official [profiling guide](https://nodejs.org/en/learn/getting-started/profiling).
- **Keep the event loop free:** move CPU work to worker threads or separate services; monitor event loop delay (`perf_hooks.monitorEventLoopDelay`).
- **Streams and backpressure** for large payloads.
- **Caching:** HTTP caching headers, in-memory LRU, Redis.
- **Background jobs** with queues such as [BullMQ](https://bullmq.io) on Redis; retries with backoff; idempotent handlers.
- **Horizontal scaling:** stateless processes behind a load balancer; sticky sessions only when needed (for example some WebSocket setups).
- **Resilience:** timeouts on every outbound call, retries with jitter, circuit breakers.
- **Memory leaks:** heap snapshots, comparing snapshots, common leak patterns.

---

## Stage 11: Deployment and Operations

**Time:** 2-3 weeks.

- Follow the [Twelve-Factor App](https://12factor.net) principles: config in env, stateless processes, logs as streams.
- Set `NODE_ENV=production` (see [development vs production](https://nodejs.org/en/learn/getting-started/nodejs-the-difference-between-development-and-production)).
- Containerize with a small multi-stage Docker image running as a non-root user ([Docker guides](https://docs.docker.com/guides/)).
- **Graceful shutdown:** handle `SIGTERM`, stop accepting connections, finish in-flight requests, close DB pools.
- Health and readiness endpoints.
- Observability: structured logs (Pino), metrics, and traces with [OpenTelemetry for JavaScript](https://opentelemetry.io/docs/languages/js/).
- Hosting options: containers on any cloud, platform-as-a-service providers, serverless functions (watch cold starts and connection pooling), or edge runtimes for lightweight handlers.

---

## Framework Comparison

| Framework | Style | Strengths | Trade-offs | Best for |
|---|---|---|---|---|
| [Express](https://expressjs.com) | Minimal, middleware | Ubiquitous, huge ecosystem, easiest to find help | Fewer built-ins; older design | **Learning and many existing jobs** |
| [Fastify](https://fastify.dev) | Plugin-based, schema-first | Fast, JSON-schema validation and serialization, good logging (Pino) | Smaller ecosystem than Express | **Best pick for new performance-minded APIs** |
| [NestJS](https://nestjs.com) | Opinionated, Angular-style modules and DI | Structure for large teams, TypeScript-first | More abstraction and boilerplate | Enterprise teams |
| [Hono](https://hono.dev) | Web-standard (Request/Response) | Tiny, runs on Node, Bun, Deno and edge runtimes | Younger ecosystem | Edge and multi-runtime apps |
| [Koa](https://koajs.com) | Minimal, async middleware | Clean design | Smaller community | Small services |
| Full-stack frameworks (Next.js, Nuxt, Remix/React Router, SvelteKit) | Frontend + server | One codebase for UI and backend routes | Backend features vary | Web apps where the UI is central |

---

## Node.js vs Deno vs Bun

| Runtime | Highlights | When to use it |
|---|---|---|
| **Node.js** | Most mature, LTS releases, largest ecosystem and hosting support | **Default choice for production** |
| [Deno](https://deno.com) | Secure-by-default permissions, built-in TypeScript and tooling, npm compatibility | Greenfield projects and scripts where its tooling appeals |
| [Bun](https://bun.sh) | Very fast startup, bundler, test runner and package manager in one, high Node compatibility | Tooling, fast scripts, teams willing to validate compatibility |

Knowledge transfers: all three run JavaScript and TypeScript and increasingly share web-standard APIs (`fetch`, `Request`, `Response`, Web Streams).

---

## Best Free Courses and Docs

| Resource | Type | Notes |
|---|---|---|
| [Node.js Learn](https://nodejs.org/en/learn) | Official guides | **Best pick** for Node-specific concepts |
| [Node.js API docs](https://nodejs.org/api/) | Reference | Read the pages for modules you use; note stability indexes |
| [Full Stack Open](https://fullstackopen.com/en/) (University of Helsinki) | Course | Excellent Node/Express, MongoDB, testing, TypeScript and GraphQL parts |
| [The Odin Project: Full Stack JavaScript](https://www.theodinproject.com/paths/full-stack-javascript) | Course | Project-based path including Node.js and Express |
| [freeCodeCamp: Back End Development and APIs](https://www.freecodecamp.org/learn/back-end-development-and-apis/) | Course + cert | Node, Express, MongoDB with projects |
| [NodeSchool](https://nodeschool.io) | Workshops | Older interactive workshoppers, still useful for fundamentals |
| [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices) | Guide | Large, community-maintained list of production practices |
| [roadmap.sh Node.js](https://roadmap.sh/nodejs) and [Backend](https://roadmap.sh/backend) | Visual roadmaps | Compare your progress |

**Certification:** the OpenJS Foundation offers Node.js certifications (JSNAD for application developers, JSNSD for services developers) via the [OpenJS certification page](https://openjsf.org/certification) (paid). They are optional; a portfolio usually matters more.

---

## Books

| Book | Author(s) | Cost | Notes |
|---|---|---|---|
| [Eloquent JavaScript](https://eloquentjavascript.net) | Marijn Haverbeke | Free online | Strong JavaScript foundation |
| [You Don't Know JS Yet](https://github.com/getify/You-Dont-Know-JS) | Kyle Simpson | Free on GitHub | Deep JavaScript |
| *Node.js Design Patterns* ([book site](https://www.nodejsdesignpatterns.com)) | Luciano Mammino, Mario Casciaro | Paid | **Best pick** for intermediate to advanced Node: streams, async patterns, scaling |
| *Node.js in Action, 2nd ed.* ([Manning](https://www.manning.com/books/node-js-in-action-second-edition)) | Alex Young, Bradley Meck, Mike Cantelon and others | Paid | Older but solid fundamentals |

---

## YouTube Channels

| Channel | Good for |
|---|---|
| [Hussein Nasser](https://www.youtube.com/@hnasr) | Backend engineering fundamentals: databases, protocols, proxies |
| [Fireship](https://www.youtube.com/@Fireship) | Quick overviews of tools and concepts |
| [Web Dev Simplified](https://www.youtube.com/@WebDevSimplified) | Beginner-friendly JavaScript and Node tutorials |
| [Matt Pocock](https://www.youtube.com/@MattPocockUk) | TypeScript in depth |

---

## Projects by Level

| Level | Project | Skills |
|---|---|---|
| Beginner | CLI to-do app that stores data in a JSON file | `fs`, `process.argv`, `util.parseArgs` |
| Beginner | Static file server using only `node:http` | HTTP, streams, MIME types, path traversal protection |
| Beginner | Weather CLI using `fetch` and a public API | Async, error handling, env vars |
| Intermediate | REST API for notes with PostgreSQL, validation and tests | Express/Fastify, SQL, testing |
| Intermediate | URL shortener with Redis caching and rate limiting | Caching, performance, analytics |
| Intermediate | Real-time chat with WebSockets and rooms | WebSockets, state, auth |
| Intermediate | Image upload and resize service with a job queue | Streams, BullMQ, workers |
| Advanced | Multi-tenant SaaS API with sessions, roles, audit logs | Auth, authorization, data modeling |
| Advanced | Webhook delivery system with retries, signatures and idempotency | Reliability, crypto, queues |
| Advanced | Observability-instrumented microservice pair with OpenTelemetry traces | Distributed tracing, ops |
| Advanced | Contribute a fix or docs improvement to [Node.js core](https://github.com/nodejs/node) or a popular package | Real-world codebases |

---

## Interview Preparation

Topics frequently covered in Node.js backend interviews:

- Event loop phases; `process.nextTick` vs `setImmediate` vs promises; predicting output order.
- Why Node is single-threaded for JavaScript but not for I/O; the libuv thread pool.
- How to handle CPU-heavy work (worker threads, separate services).
- Streams and backpressure; when to use `pipeline`.
- Error handling in async code; unhandled rejections; operational vs programmer errors.
- ESM vs CommonJS differences.
- Securing an API: auth, input validation, rate limiting, OWASP risks.
- Database topics: indexes, transactions, N+1, connection pooling.
- Scaling: statelessness, caching, queues, load balancing.
- System design: design a URL shortener, a notification service, a rate limiter.
- Live coding: build an endpoint, implement a debounce or a promise pool, write tests.

---

## Common Mistakes

1. Learning frameworks before JavaScript and async fundamentals.
2. Blocking the event loop with synchronous or CPU-heavy work in request handlers.
3. Forgetting to `await` promises, or swallowing errors in `catch` blocks.
4. No timeouts on outbound HTTP or database calls.
5. Building SQL strings by concatenation (SQL injection).
6. Storing JWTs in `localStorage` and never expiring them.
7. Installing a package for every small task; ignoring `npm audit` and abandoned dependencies.
8. Running end-of-life Node versions in production.
9. Not handling `SIGTERM`, so deploys drop in-flight requests.

---

## FAQ

### How long does it take to learn Node.js?
If you already know JavaScript, 2-3 months to build solid APIs and 6+ months to be comfortable with production concerns. From zero, plan for 8-11 months at about 10 hours per week.

### Do I need to learn JavaScript before Node.js?
Yes. Node.js is a runtime for JavaScript, so JavaScript fundamentals, especially async programming, come first.

### Is Node.js good for backend development in 2027?
Yes. It is a mainstream choice for APIs, real-time systems and serverless functions. For heavy CPU-bound computation, other languages (Go, Rust, Java, C#) may fit better, or you can offload that work.

### Should I learn TypeScript for Node.js?
Yes, after you are comfortable with JavaScript. Many professional Node.js codebases use TypeScript, and Node can now run many TypeScript files directly with type stripping.

### Express or Fastify or NestJS?
Express to learn and for broad job compatibility; Fastify for new high-performance APIs; NestJS when a team wants a strongly opinionated, structured framework.

### Is Node.js single-threaded?
Your JavaScript runs on a single main thread per process, but Node uses a thread pool and OS async I/O under the hood, and you can create worker threads for CPU-bound tasks.

### Node.js, Deno or Bun?
Learn Node.js first; it has the largest ecosystem and the most jobs. Deno and Bun are good to know about and share most concepts.

### Which database should I learn with Node.js?
PostgreSQL as your main skill, Redis for caching and queues, and MongoDB if your target jobs use it.

### Will AI coding tools make Node.js developers unnecessary?
AI assistants write a lot of route handlers and boilerplate. Teams still need developers who understand the event loop, security, data modeling, performance and failure handling well enough to review and own that code.

---

## Where to Go Next

- Read *Node.js Design Patterns* cover to cover.
- Study distributed systems and system design for backend interviews.
- Learn a second backend language (Go is a popular complement) to broaden your perspective.
- Follow Node.js releases on the [Node.js blog release notes](https://nodejs.org/en/blog/release/v26.0.0) and the [Release repository](https://github.com/nodejs/Release).
- Contribute to [Node.js](https://github.com/nodejs/node); the project labels good first issues.

---

## Contributing

Pull requests and issues are welcome: broken links, outdated version info (please cite the official source), better free resources, or project ideas you have built. Keep content in your own words, mark paid resources as paid, and avoid affiliate links.

If this helped you, a star helps others find it.

## License

This guide is licensed under [CC BY 4.0](LICENSE).

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
