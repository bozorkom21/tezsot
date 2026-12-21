# Composer package map & implementation rules

> **Purpose:** this file is project guidance for Codex, Claude Code, and other coding agents. Read it before designing or implementing a feature. The goal is to use the capabilities already installed in this project instead of rebuilding them from scratch.
>
> **Source of truth:** the dependency names and version constraints below are taken from this project's `composer.json`. A constraint such as `^13.48.0` is not necessarily the exact installed version. Check `composer.lock` and `composer show <package>` before relying on version-specific APIs.

## 1. Project baseline

- Composer project: `laravel/blank-react-starter-kit`
- PHP constraint: `^8.6`
- Laravel constraint: `^13.48.0`
- Application packages are in `require`; development and QA tools are in `require-dev`.
- The Composer file includes `inertiajs/inertia-laravel` and `laravel/wayfinder`. These are Laravel-side packages. The actual frontend adapter, JavaScript dependencies, and build setup must be confirmed from `package.json`, the lockfile, and `vite.config.*`; do not infer them from Composer alone.
- `danog/madelineproto` is licensed `AGPL-3.0-only`. Before embedding it in a proprietary/commercial hosted product, have the project's legal/compliance owner review the license implications. Do not silently replace or remove it.

## 2. Mandatory rules for coding agents

1. **Inspect before implementing.** First inspect `composer.json`, `composer.lock`, existing application code, migrations, routes, config, tests, and the installed package version. Do not assume that a package is configured just because it is installed.
2. **Use native Laravel first.** Before creating a helper, service, table, middleware, queue dashboard, auth flow, file manager, audit log, search engine, or API documentation generator, check Laravel's built-in capabilities and the packages in this document.
3. **Prefer the installed package's public API.** Read documentation matching the version in `composer.lock`. Then inspect the package's own README, config, commands, tests/examples, and source under `vendor/` when necessary. Do not invent class names, facades, methods, config keys, or Artisan commands.
4. **Do not duplicate package responsibilities.** Follow the overlap rules in Section 5. In particular, choose the correct auth package, AI stack, media pipeline, search method, and monitoring tool instead of implementing parallel systems.
5. **Do not add dependencies casually.** A package for the same capability is already installed in most areas. Add another dependency only when the existing tools demonstrably cannot meet a requirement; explain the gap and check PHP/Laravel compatibility, maintenance, license, and security first.
6. **Keep wrappers thin.** Application services may coordinate package features with business rules. Do not rebuild the package's underlying functionality or create a second abstraction layer that hides its useful options.
7. **Respect production boundaries.** `require-dev` tools are not application features. Do not expose Telescope, Tinker, debug endpoints, test fixtures, or development credentials publicly. Protect dashboards and internal APIs with authorization.
8. **Protect tenant boundaries.** Roles, permissions, feature flags, search indexes, media, activity logs, AI conversations, and tokens do not automatically enforce organization/tenant isolation. Apply explicit tenant scoping and authorization on every read and write.
9. **Avoid unintended external side effects.** Tests must fake or mock email, notifications, queues, storage, HTTP, AI providers, Telegram, and other external services. Do not send real messages, charge users, modify remote files, or call production providers during tests.
10. **Validate the result.** Add or update Pest tests, run the narrowest relevant test first, and then use the project's Composer quality scripts described in Section 7. Never claim a feature is tested if the tests were not run.
11. **Do not perform destructive operations without explicit authorization.** This includes `migrate:fresh`, `db:wipe`, dropping/rewriting production data, restoring backups over live data, deleting S3 objects, revoking real tokens, and sending bulk Telegram messages.
12. **Preserve existing conventions.** Follow the project's current directory structure, naming, response format, frontend stack, and patterns. Do not migrate Blade/Inertia/React/Vue/Vanilla JS or change the authentication architecture just because another option exists.

## 3. Runtime dependencies (`require`)

### Laravel core and application architecture

#### `laravel/framework` — `^13.48.0`

**Use for:** the default foundation of the application: routing, middleware, controllers, request validation, Eloquent, database transactions, migrations, policies/gates, API Resources, queues, events, scheduling, notifications, mail, cache, filesystem, HTTP client, broadcasting, and Artisan commands.

**Agent rules:**
- Prefer Laravel's built-in feature before writing custom infrastructure.
- Use Form Requests for reusable request validation; Policies/Gates for authorization; API Resources for API response shape; Jobs/Queues for deferred work; Events/Listeners for decoupled reactions; Scheduler for recurring tasks; `Storage` for files; `Http` for outbound HTTP; `Cache` for caching.
- Use database transactions for multi-step database changes that must succeed or fail together.
- Use Laravel's testing fakes (`Queue::fake`, `Bus::fake`, `Event::fake`, `Mail::fake`, `Notification::fake`, `Storage::fake`, `Http::fake`) where appropriate.
- Do not create custom replacements for these facilities without a demonstrated limitation.

Docs: <https://laravel.com/php/docs/13.x>

#### `inertiajs/inertia-laravel` — `^3.8`

**Use for:** the Laravel server adapter for Inertia's server-driven SPA approach. Controllers return Inertia pages and props; Inertia coordinates navigation and page data with the frontend adapter without requiring a separate REST API for every internal page.

**Agent rules:**
- For existing Inertia pages, use `Inertia::render(...)`, shared props, redirects, validation errors, partial reloads, and the conventions already present in the project.
- Do not create duplicate JSON endpoints solely to feed an Inertia page unless the feature genuinely needs a public/independent API.
- Do not assume the frontend adapter is React, Vue, or Svelte based only on this Composer package. Inspect `package.json`, frontend entry points, and existing pages first.

Docs: <https://inertiajs.com/> · Laravel adapter: <https://inertiajs.com/server-side-setup>

#### `laravel/wayfinder` — `^0.1.14`

**Use for:** generating typed TypeScript helpers for Laravel routes and controller actions so frontend code can call backend endpoints without hard-coded URL strings or manually duplicated route parameters.

**Agent rules:**
- In TypeScript frontend code, use generated Wayfinder route/action helpers when configured; regenerate definitions after relevant route/controller changes.
- Check the frontend package and Vite configuration for the Wayfinder Vite plugin. The Composer package alone does not prove that the frontend integration is installed.
- Do not hand-maintain a second route map when Wayfinder is already configured.
- This package is in the `0.x` line; verify APIs against the installed version before using examples from a newer release.

Docs: <https://github.com/laravel/wayfinder>

### Authentication, identity, and authorization

#### `laravel/fortify` — `^1.45`

**Use for:** the backend routes and actions for first-party authentication: login, registration, logout, password reset, email verification, password confirmation, and two-factor authentication when enabled.

**Agent rules:**
- Use Fortify's actions, routes, features, and validation pipeline for authentication flows instead of creating a parallel login/password-reset implementation.
- Fortify is frontend-agnostic and does **not** provide the visual UI. Build the UI using the project's existing frontend stack.
- Check `config/fortify.php` and enabled features before adding or changing auth screens. Do not assume every feature is enabled.

Docs: <https://laravel.com/php/docs/13.x/fortify>

#### `laravel/sanctum` — `^4.0`

**Use for:** first-party SPA authentication with Laravel session cookies and CSRF protection, plus simple personal API tokens for users or mobile clients.

**Agent rules:**
- Prefer Sanctum for a first-party SPA, mobile client, or straightforward user-issued API tokens when full OAuth 2.0 is not required.
- Use token abilities to limit what a personal access token may do.
- For a first-party SPA, follow Sanctum's cookie/session flow; do not replace it with long-lived bearer tokens without a concrete reason.
- Sanctum is not an OAuth 2.0 authorization server.

Docs: <https://laravel.com/php/docs/13.x/sanctum>

#### `laravel/passport` — `^13.0`

**Use for:** a full OAuth 2.0 authorization server when third-party applications need delegated access, registered OAuth clients, authorization flows, scopes, and token lifecycle management.

**Agent rules:**
- Use Passport only when the product requirement explicitly needs OAuth 2.0. For simple SPA/mobile auth or personal API tokens, use Sanctum instead.
- Keep OAuth clients, redirect URIs, scopes, consent, refresh-token behavior, and token expiry explicit and secure.
- Do not create custom OAuth endpoints or token signing when Passport covers the requirement.

Docs: <https://laravel.com/php/docs/13.x/passport>

#### `laravel/socialite` — `^5.33`

**Use for:** logging users into this application through external OAuth providers such as Google, GitHub, Facebook, LinkedIn, Slack, and supported community providers.

**Agent rules:**
- Use Socialite for the OAuth **client** role ("Sign in with Google" or connect an external account).
- Do not confuse it with Passport: Socialite connects to another provider; Passport issues OAuth access to this application's API.
- Verify provider callback, state/CSRF validation, account-linking rules, and email trust rules. Never link accounts solely by an unverified email address.

Docs: <https://laravel.com/php/docs/13.x/socialite>

#### `spatie/laravel-permission` — `^8.6`

**Use for:** database-backed roles and permissions for users and other models, integrated with Laravel's Gate/`can()` authorization checks.

**Agent rules:**
- Use `HasRoles`, roles, permissions, permission assignment/synchronization, and the package's middleware/directives instead of inventing role/permission tables.
- Use permissions for capability checks (e.g. `orders.view`, `users.manage`). Use Laravel Policies for resource-specific rules (e.g. whether this user may view *this tenant's* order).
- Keep tenant scoping separate. A user having `orders.view` must not gain access to another tenant's records.
- Respect configured guards and, if enabled, the package's teams feature. Do not add a second authorization package without a demonstrated need.

Docs: <https://spatie.be/docs/laravel-permission/v8>

### API, documentation, and web metadata

#### `dedoc/scramble` — `^0.13.55`

**Use for:** automatically generating OpenAPI 3.1 API documentation by analysing Laravel routes, controllers, request validation, resources, and related code. It provides a documentation UI and an OpenAPI JSON document.

**Agent rules:**
- Keep API routes, Form Requests, response Resources, and type declarations accurate so Scramble can infer the contract.
- Do not manually maintain a duplicate OpenAPI file for endpoints Scramble can infer.
- Add descriptions/customisation only where inference is insufficient or a business rule needs explanation.
- Scramble documents the API; it does not execute endpoint tests or prove runtime correctness.
- Protect documentation routes in non-local environments. Do not expose internal APIs or schemas publicly by default.

Docs: <https://scramble.dedoc.co/> · <https://github.com/dedoc/scramble>

#### `laravel/head` — `^0.3.0`

**Use for:** centralised HTML document-head metadata: title, description, canonical URL, robots directives, Open Graph, social preview metadata, structured data, favicons, theme colors, and resource hints.

**Agent rules:**
- Use Laravel Head for page metadata instead of manually duplicating `<title>` and meta-tag logic across layouts.
- Define site-wide defaults, then override per page/resource where needed.
- Apply `noindex` to private/account pages where appropriate, but remember that robots metadata is not access control; protect pages with authentication and authorization.
- Ensure canonical URLs and social preview images are correct for public pages.

Docs: <https://laravel.com/php/docs/13.x/head>

### Search, files, and content processing

#### `laravel/scout` — `^11.11`

**Use for:** driver-based full-text search over Eloquent models. Scout can keep external/search indexes synchronised with models and includes a database engine; supported external engines include Algolia, Meilisearch, Typesense, and Turbopuffer (check the installed version and driver requirements).

**Agent rules:**
- Use Scout for indexed text search, ranking, filtering, and external search-engine integration rather than hand-building a search index or repeating `LIKE` queries across large datasets.
- Define searchable data through the model's Scout configuration and keep indexing lifecycle/queue behavior explicit.
- Choose the engine based on real product requirements; do not add an external search service when the database engine is sufficient.
- Scout full-text search is not the same as embedding/vector similarity search. Use the AI SDK and pgvector for semantic retrieval when required.

Docs: <https://laravel.com/php/docs/13.x/scout>

#### `pgvector/pgvector` — `^0.2.2`

**Use for:** PostgreSQL vector column types and similarity operations for embeddings and semantic search.

**Agent rules:**
- Use the package's Laravel migration/type support and query/casting integration rather than inventing vector serialization, SQL operators, or distance calculations.
- Use PostgreSQL with the `vector` extension enabled. Confirm the extension, index type, dimensions, distance metric, and embedding model are consistent.
- Pair with Laravel AI SDK embeddings/vector-store features when they fit. Do not confuse vector similarity with Scout's ordinary full-text index.
- Never compare embeddings produced by incompatible models or dimensions.

Docs: <https://github.com/pgvector/pgvector-php>

#### `spatie/laravel-medialibrary` — `^11.25.0`

**Use for:** attaching uploaded files to Eloquent models, named media collections, metadata/custom properties, generated conversions (thumbnails, banners, previews), responsive images, and storage through Laravel filesystem disks.

**Agent rules:**
- When a file belongs to a model (user avatar, company logo, product image, document attachment), use Media Library collections and conversions instead of inventing custom attachment tables and conversion pipelines.
- Define collection constraints, accepted MIME types, size limits, conversion names, and queue behavior deliberately.
- Use Laravel's filesystem disks (including S3) for storage configuration.
- For generic temporary files that do not belong to an Eloquent model, Laravel `Storage` may be enough; do not force every file into Media Library.
- Media Library uses `spatie/image` internally for manipulations; do not assume it automatically uses the separately installed Intervention Image package.

Docs: <https://spatie.be/docs/laravel-medialibrary/v11>

#### `intervention/image` — `^4.4.4`

**Use for:** direct image decoding, resizing/scaling, cropping, orientation, compositing, watermarking, drawing/text, animation handling, and encoding across supported image drivers (GD, Imagick, libvips where installed).

**Agent rules:**
- Use Intervention Image for custom image-processing workflows that are not already handled by Media Library conversions.
- Choose/configure the image driver and verify the matching PHP extension/system library is available.
- Avoid handwritten GD/Imagick pipelines when Intervention provides the operation.
- This Composer file contains `intervention/image`, not `intervention/image-laravel`. Do not assume Laravel's separate facade/service-provider integration package is installed; use the documented `ImageManager` API unless the integration package is deliberately added.

Docs: <https://image.intervention.io/v4>

#### `league/flysystem-aws-s3-v3` — `^3.35`

**Use for:** the S3 adapter for Laravel's Flysystem/filesystem layer, allowing S3-compatible object storage to be used through Laravel disks.

**Agent rules:**
- Use `Storage` / configured Laravel filesystem disks for uploads, reads, deletes, visibility, URLs, and temporary URLs.
- Configure an `s3` disk in `config/filesystems.php` and environment variables; do not hard-code credentials or call the AWS SDK directly for ordinary storage operations.
- Keep bucket, region, endpoint, path-style settings, visibility, and IAM permissions environment-specific.
- S3 object keys are not local filesystem paths. Do not use `file_exists()` or local `unlink()` on remote objects.

Docs: <https://laravel.com/php/docs/13.x/filesystem> · <https://flysystem.thephpleague.com/docs/adapter/aws-s3-v3/>

#### `symfony/html-sanitizer` — `^8.2`

**Use for:** sanitising untrusted HTML (for example, rich text submitted from an editor) with an explicit allowlist of permitted elements, attributes, and URL hosts/protocols.

**Agent rules:**
- Use the sanitizer before rendering user-authored HTML. Define a conservative policy and allow only the markup the product needs.
- Do not treat sanitisation as a substitute for output escaping. For plain text, use normal Blade escaping (`{{ ... }}`); do not render untrusted HTML with `{!! ... !!}` unless it has passed the approved sanitizer.
- Do not use a broad allowlist or assume malformed HTML will be safely repaired into the desired format. Test malicious inputs.

Docs: <https://symfony.com/doc/current/html_sanitizer.html>

#### `visus/cuid2` — `^6.0`

**Use for:** generating secure, URL-safe, collision-resistant CUID2 identifiers.

**Agent rules:**
- Use the library's generator/validator instead of inventing a custom ID algorithm.
- Decide column length, uniqueness index, API exposure, and migration strategy before adopting CUID2 for a model's primary key.
- Do not silently change existing integer/UUID primary keys or mix identifier formats in the same field.

Docs: <https://github.com/visus-io/php-cuid2>

### Storage audit, backups, and operational safety

#### `spatie/laravel-activitylog` — `^5.1.8`

**Use for:** audit/activity history, manual business activity entries, and automatic logging of selected Eloquent model events and changed attributes.

**Agent rules:**
- Use Activitylog for meaningful audit history (who performed what action, on which subject, and relevant safe properties) instead of inventing an activity-log schema.
- Configure log names, descriptions, causer/subject, and only the attributes that are appropriate to retain.
- Exclude passwords, tokens, secrets, payment credentials, and unnecessary personal data. Activity logs are not a replacement for application logs, security monitoring, or domain events.
- Do not automatically log every model field without reviewing privacy and retention requirements.

Docs: <https://spatie.be/docs/laravel-activitylog/v5>

#### `spatie/laravel-backup` — `^10.5.7`

**Use for:** scheduled database and file backups to configured Laravel filesystem disks, with cleanup/retention, backup health monitoring, and notifications.

**Agent rules:**
- Use the package's `backup:run`, `backup:clean`, `backup:list`, and `backup:monitor` commands and configuration instead of writing a custom backup ZIP/dump system.
- Configure at least one remote/off-host backup destination for production; do not rely on the same server/disk as the only copy.
- Set exclusions and retention deliberately; schedule backup and cleanup using Laravel Scheduler.
- A successful backup job is not proof that recovery works: document and test restore procedures separately. Never restore over live data without explicit authorization.

Docs: <https://spatie.be/docs/laravel-backup/v10>

#### `sentry/sentry-laravel` — `^4.32.0`

**Use for:** production error monitoring and (when configured) performance tracing/profiling and release/environment context in Sentry.

**Agent rules:**
- Use Sentry's Laravel integration for captured exceptions and diagnostics instead of building a custom error-reporting transport.
- Configure DSN, environment, release, tracing sample rates, and privacy/data scrubbing through environment/configuration.
- Never send secrets, credentials, full payment data, or unnecessary personal data as event context.
- Preserve normal Laravel logging; Sentry complements logs and does not replace them.

Docs: <https://docs.sentry.io/platforms/php/guides/laravel/>

### AI, agents, and integrations

#### `laravel/ai` — `^1.7`

**Use for:** Laravel's provider-agnostic AI API for text generation, agents, tools, structured output, image generation, audio synthesis/transcription, embeddings, reranking, file operations, and vector stores/RAG where supported.

**Agent rules:**
- This is the default first-party AI layer for new Laravel AI features. Use its provider/model abstractions, agents, tool definitions, structured output, and testing facilities before writing raw provider HTTP clients.
- Keep provider/model selection in configuration or explicit application settings; do not hard-code model IDs throughout business logic.
- Validate structured outputs and tool arguments server-side. Treat model output as untrusted input.
- Use queues/timeouts/retries and explicit cost limits for long-running or expensive AI operations.
- Persist conversation or agent state using the SDK's documented facilities when appropriate instead of inventing another conversation engine.

Docs: <https://laravel.com/php/docs/13.x/ai-sdk>

#### `openai-php/laravel` — `^0.22.0`

**Use for:** the Laravel integration/facade for the OpenAI-specific PHP client. It gives direct access to OpenAI API endpoints and client features.

**Agent rules:**
- Prefer `laravel/ai` for provider-agnostic agents and common AI capabilities.
- Use this package only when a required OpenAI-specific API/option is not exposed by the Laravel AI SDK, or when maintaining existing code already built on this client.
- Do not build two competing AI abstractions for the same operation. Keep API keys in environment/config, use supported response APIs, and mock provider calls in tests.
- This is a community-maintained OpenAI PHP Laravel integration, not the first-party Laravel AI SDK.

Docs: <https://github.com/openai-php/laravel>

#### `laravel/converse` — `^1.1`

**Use for:** connecting Laravel AI agents to conversational channels such as Slack, Telegram, GitHub, Microsoft Teams, and the application's web chat. Converse handles channel connections, webhooks, threading/context, message formatting, streaming, and tool approvals according to its supported drivers.

**Agent rules:**
- Use Converse when the feature is a multi-channel conversational bot/agent. It requires and works with `laravel/ai`.
- Put the agent's business behavior in the AI Agent/tools; let Converse handle channel transport and conversation plumbing.
- Use tool approval/authorization for actions that modify data, send messages, create records, or trigger payments.
- Converse's Telegram bot integration is not the same as a logged-in Telegram user account over MTProto. Use MadelineProto only when the requirement specifically needs MTProto/user-account capabilities.

Docs: <https://laravel.com/php/docs/13.x/converse>

#### `laravel/mcp` — `^1.4`

**Use for:** implementing Model Context Protocol servers, tools, resources, and prompts so MCP-compatible AI clients can interact with this application; it can also support MCP client workflows as documented by the installed version.

**Agent rules:**
- Use MCP when an external AI client must call controlled application capabilities or read approved resources. Do not create ad-hoc JSON endpoints that merely imitate MCP.
- Keep tools narrow, validated, tenant-scoped, authorized, auditable, and idempotent where possible. Require approval for high-impact actions.
- Protect web MCP routes with middleware and an appropriate auth strategy. Passport can provide OAuth 2.1; Sanctum can provide token authentication. Do not expose internal tools anonymously.
- Distinguish product MCP servers (`laravel/mcp`) from coding-agent assistance (`laravel/boost`).

Docs: <https://laravel.com/php/docs/13.x/mcp>

#### `danog/madelineproto` — `^8.24.4`

**Use for:** an asynchronous PHP client for Telegram's MTProto protocol. It can work with Telegram user accounts and bot tokens through MTProto, exposing functionality beyond the standard Bot API in supported cases.

**Agent rules:**
- Use only when the requirement specifically needs MTProto, a logged-in Telegram user session, or another capability unavailable through the normal Bot API/Converse integration.
- For ordinary bot commands, notifications, support chats, and channel integrations, prefer Laravel Converse (for AI conversations) or a conventional Bot API integration when suitable. Do not use user accounts as a shortcut around Bot API limits or Telegram rules.
- Treat session files/keys, phone numbers, auth codes, and 2FA passwords as secrets. Store persistent sessions securely, restrict filesystem permissions, and never commit them or log their contents.
- Run long-lived MTProto update handling in a dedicated supervised worker/service, not inside a normal web request. Respect rate limits, `FLOOD_WAIT`, consent, privacy, and Telegram terms.
- **License review required:** the package declares `AGPL-3.0-only`; get legal review before using it in a closed-source/commercial hosted product.

Docs: <https://docs.madelineproto.xyz/> · <https://github.com/danog/MadelineProto>

### Queues, realtime, performance, and observability

#### `laravel/horizon` — `^5.52`

**Use for:** dashboard and code-driven worker configuration/monitoring for Laravel queues running on Redis. It reports throughput, runtime, failures, and worker status.

**Agent rules:**
- Use Laravel Jobs/Queues for background work; Horizon supervises and monitors Redis-backed queue workers.
- Horizon requires Redis queues. Do not assume it manages database/SQS queues, and verify current Redis Cluster limitations before designing around clusters.
- Configure queues, balancing, retries, timeouts, supervisors, and dashboard authorization. Make jobs idempotent where they can be retried.
- Do not write a custom queue dashboard or worker supervisor when Horizon covers the requirement.

Docs: <https://laravel.com/php/docs/13.x/horizon>

#### `laravel/reverb` — `^1.0`

**Use for:** Laravel's first-party WebSocket server for real-time broadcasting: live notifications, status changes, chat updates, dashboards, and presence/private channels.

**Agent rules:**
- Use Laravel Events/Broadcasting and Reverb rather than implementing raw WebSocket servers or polling loops when true realtime delivery is needed.
- Authenticate private/presence channels and authorise every channel subscription.
- The browser client (usually Laravel Echo and its frontend dependencies) is installed through the JavaScript package manager, not Composer; inspect `package.json` and Vite config.
- Use queued broadcasts where appropriate and configure Reverb process supervision/scaling separately from the HTTP server.

Docs: <https://laravel.com/php/docs/13.x/reverb>

#### `laravel/octane` — `^2.28`

**Use for:** running Laravel on persistent high-performance application servers such as FrankenPHP, Swoole, or RoadRunner (supported drivers vary by installed version), keeping the application booted between requests.

**Agent rules:**
- Do not introduce custom server loops or runtime servers; use Octane's supported server and lifecycle hooks if Octane is an intentional deployment choice.
- Persistent workers change the lifecycle: never store request/user/tenant data in static properties, global state, or long-lived singletons. Avoid leaking one request's state into another.
- Use Octane only when benchmarks justify it and the application is safe for long-lived workers. Test memory growth, concurrency, and worker reload behavior.

Docs: <https://laravel.com/php/docs/13.x/octane>

#### `laravel/pulse` — `^1.12`

**Use for:** at-a-glance application performance and usage metrics, including slow endpoints/jobs and high-activity users, plus custom recorders/cards.

**Agent rules:**
- Use Pulse for aggregated operational visibility and trends.
- For detailed inspection of an individual request, SQL query, exception, or job, use Telescope; for production exception alerting/tracing, use Sentry.
- Secure the Pulse dashboard and avoid collecting sensitive request data.

Docs: <https://laravel.com/php/docs/13.x/pulse>

#### `laravel/telescope` — `^5.29`

**Use for:** detailed debugging/inspection of incoming requests, exceptions, logs, SQL queries, jobs, mail, notifications, cache operations, scheduled tasks, and other framework events.

**Agent rules:**
- Use Telescope to diagnose individual development/staging behavior instead of adding ad-hoc debug tables or `dd()` calls.
- Treat Telescope data as sensitive. Keep it local/development by default; if enabled elsewhere, use strict authorization, filtering, pruning, and sensitive-data hiding.
- Remove temporary `dump()`/`dd()` calls and do not make Telescope publicly accessible.

Docs: <https://laravel.com/php/docs/13.x/telescope>

### Feature management, CLI, and developer workflow

#### `laravel/pennant` — `^1.28`

**Use for:** feature flags, targeted rollouts, gradual releases, A/B experiments, and per-user/per-tenant feature availability.

**Agent rules:**
- Use Pennant for rollout/availability decisions rather than hard-coded booleans or custom feature-flag tables.
- Define flags centrally and choose a clear scope (user, tenant, or another supported scope). Add tests for enabled/disabled states.
- A feature flag is **not** an authorization rule. Always enforce permissions/policies independently.

Docs: <https://laravel.com/php/docs/13.x/pennant>

#### `laravel/prompts` — `^0.3.29`

**Use for:** interactive terminal prompts inside Artisan commands: text, password, select, multiselect, search, confirmation, forms, progress, and console messaging.

**Agent rules:**
- Use Prompts for developer/operator CLI workflows instead of building terminal interaction manually.
- Do not use it for browser forms, API request validation, or frontend UI.
- Keep commands usable non-interactively where they may run in CI/scheduled deployment; provide flags/defaults or a clear non-interactive path.

Docs: <https://laravel.com/php/docs/13.x/prompts>

#### `laravel/tinker` — `^3.2`

**Use for:** an interactive REPL to inspect and work with the running Laravel application, Eloquent models, services, events, jobs, and configuration.

**Agent rules:**
- Use Tinker for safe local inspection, prototypes, and one-off diagnostics rather than creating throwaway controller routes.
- Do not use it to make unreviewed production data changes. Avoid exposing Tinker or its access route in production.
- Prefer committed migrations, seeders, commands, and tests for repeatable operations.

Docs: <https://laravel.com/php/docs/13.x/artisan#tinker-repl>

## 4. Development dependencies (`require-dev`)

#### `laravel/boost` — `^2.11`

**Use for:** giving AI coding agents (including Claude Code and Codex) Laravel-aware MCP tools, project context, version-matched documentation search, database/schema/log visibility, and generated coding guidelines.

**Agent rules:**
- On first setup, use `php artisan boost:install` to install the MCP server and coding-agent guidance for the selected agents. When Boost is configured, use its documentation search and project-inspection tools before relying on memory or generic web examples.
- Use the project's live schema, routes, logs, and installed package versions when the relevant Boost tools are available.
- Follow existing `AGENTS.md` / `CLAUDE.md` guidance and preserve user-authored content. Run `php artisan boost:update` only when needed and inspect any generated changes.
- Boost helps the coding agent; it is not the product's public MCP API. Use `laravel/mcp` for MCP capabilities exposed by the application.

Docs: <https://laravel.com/php/docs/13.x/boost>

#### `larastan/larastan` — `^v3.16.0`

**Use for:** PHPStan static analysis with Laravel/Eloquent-aware type resolution and framework integration.

**Agent rules:**
- Run the project's `composer types:check` script after PHP changes.
- Fix the underlying type/model/relationship issue rather than disabling rules or adding broad `ignoreErrors` entries.
- Use precise PHPDoc generics and return types where needed. Add narrow, documented suppressions only when a real false positive is established.

Docs: <https://github.com/larastan/larastan>

#### `pestphp/pest` — `^5.5`

**Use for:** the project's PHP testing framework: unit, feature, integration, architecture, dataset, and browser tests where the corresponding browser tooling is installed.

**Agent rules:**
- Write new tests in Pest style, consistent with the existing test suite.
- Prefer feature tests for Laravel behavior and use factories, `RefreshDatabase`, Laravel assertions, and package fakes.
- Cover success, validation failure, authorization denial, tenant isolation, and important edge cases.
- Do not add PHPUnit-style test classes unless existing project conventions or a specific interoperability need requires them.

Docs: <https://pestphp.com/docs>

#### `pestphp/pest-plugin-laravel` — `^5.0`

**Use for:** Laravel-specific Pest integration: application test case, Artisan helpers, factories, authentication helpers, database refresh behavior, and Laravel assertions.

**Agent rules:**
- Use the plugin's Laravel testing helpers rather than manually bootstrapping the framework in each test.
- Reuse existing `tests/Pest.php` setup and base test case.

Docs: <https://pestphp.com/docs/plugins#laravel>

#### `fakerphp/faker` — `^1.24`

**Use for:** generating realistic synthetic data for factories, seeders, fixtures, load tests, and test scenarios.

**Agent rules:**
- Use Laravel factories and `fake()`/Faker for test and demo data instead of hand-written random-data utilities.
- Keep seeded data deterministic when a test depends on exact values; do not rely on random values for brittle assertions.
- Never treat generated data as real customer data. Do not copy production personal data into development fixtures.

Docs: <https://fakerphp.org/>

#### `mockery/mockery` — `^1.6`

**Use for:** creating test doubles and defining expected interactions with collaborators when an isolated unit test needs mocks/stubs.

**Agent rules:**
- Prefer Laravel's purpose-built fakes for framework boundaries (`Http::fake`, `Queue::fake`, `Mail::fake`, `Storage::fake`, etc.). Use Mockery for application interfaces or collaborators where interaction expectations matter.
- Do not mock Eloquent internals or every method in a test; favor behavior-focused tests.
- Close/verify mocks through the project's Pest/PHPUnit integration and existing conventions.

Docs: <https://docs.mockery.io/en/stable/>

#### `nunomaduro/collision` — `^v8.10.0`

**Use for:** readable, contextual exception output in CLI/test runs.

**Agent rules:**
- This is developer tooling. Do not write application code against Collision or use it as production exception monitoring.
- Use Sentry for remote error monitoring and Laravel's exception handling/logging for runtime behavior.

Docs: <https://github.com/nunomaduro/collision>

#### `laravel/pint` — `^1.33`

**Use for:** automatic PHP code-style fixing using Laravel's opinionated formatting rules.

**Agent rules:**
- Use `composer lint` to fix formatting and `composer lint:check` to verify formatting.
- Do not hand-format PHP differently or introduce another formatter without a project-level decision.
- Avoid formatting unrelated files in a focused change.

Docs: <https://laravel.com/php/docs/13.x/pint>

#### `laravel/dusk` — `^8.9`

**Use for:** browser automation tests using ChromeDriver/Selenium-compatible drivers, particularly for an existing Dusk test suite or requirements not covered by the chosen Pest browser tooling.

**Agent rules:**
- Laravel's current documentation recommends Pest browser testing for new projects; Pest's browser testing requires the separate Pest Browser plugin and Playwright setup. Check whether that tooling exists before assuming it is available.
- This project already includes Dusk, so preserve existing Dusk tests and use Dusk when the project deliberately relies on it. Do not create two competing browser-test suites for the same flows.
- Never register Dusk in production. Keep browser drivers and credentials out of production runtime.

Docs: <https://laravel.com/php/docs/13.x/dusk> · <https://pestphp.com/docs/browser-testing>

#### `laravel/envoy` — `^2.13`

**Use for:** defining repeatable remote-server tasks over SSH using Blade-style task definitions (deployment steps, Artisan commands, maintenance operations, and notifications).

**Agent rules:**
- Use Envoy for scripted remote task orchestration when the project has an approved Envoy deployment flow; do not invent a second SSH task runner.
- Inspect `Envoy.blade.php`, target hosts, and variables before running any task. Do not deploy, migrate, restart services, or run destructive remote commands without authorization.
- Envoy does not provision infrastructure or replace CI/CD, secrets management, or rollback strategy.

Docs: <https://laravel.com/php/docs/13.x/envoy>

#### `laravel/pail` — `^v1.3.0`

**Use for:** tailing Laravel log output from the terminal with filters and verbosity options; it supports configured log drivers beyond simply reading one local file.

**Agent rules:**
- Use `php artisan pail` (and its filters) when inspecting logs interactively instead of building a custom log viewer or repeatedly dumping logs.
- Use `-v` / `-vv` when more detail/stack traces are needed.
- Pail requires the PCNTL extension. Do not mistake it for persistent production alerting; use Sentry for that.

Docs: <https://laravel.com/php/docs/13.x/logging#tailing-log-messages-using-pail>

#### `laravel/pao` — `^v1.1.7`

**Use for:** compact, agent-optimised structured output for supported PHP tools such as Pest/PHPUnit, PHPStan, Rector, and Artisan when an AI coding agent is detected. It reduces noisy terminal formatting and makes diagnostic output easier for agents to parse.

**Agent rules:**
- Let PAO work automatically; do not build custom output parsers or wrappers solely to strip terminal decoration.
- In Docker/Sail environments, ensure the relevant agent-detection environment variables are forwarded if compact output is not activated.
- PAO changes tool output, not application behavior or test semantics.

Docs: <https://github.com/laravel/pao>

#### `laravel/sail` — `^1.72`

**Use for:** the project's Docker Compose-based local development environment and CLI wrapper for its configured services (PHP, database, Redis, etc.).

**Agent rules:**
- Use Sail commands only if this repo's `compose.yaml` and Sail setup are present/configured. Do not assume Docker services exist just because the Composer package is installed.
- Prefer the project's established local environment (Sail, Herd, Valet, or another documented setup); do not switch environments or regenerate Compose files without a requirement.
- Use `./vendor/bin/sail` to run project commands inside the configured containers when appropriate.

Docs: <https://laravel.com/php/docs/13.x/sail>

## 5. Package boundaries — choose the right tool

| Requirement | Default choice | Do **not** confuse it with |
|---|---|---|
| Laravel business logic, validation, queues, events, filesystem | `laravel/framework` | A custom framework layer |
| Inertia page delivery | `inertiajs/inertia-laravel` | A requirement to build a separate REST API |
| Typed frontend route/action calls | `laravel/wayfinder` | Manually duplicated URL strings |
| Login/register/password reset/2FA backend | `laravel/fortify` | A visual UI kit or an OAuth server |
| First-party SPA sessions/simple API tokens | `laravel/sanctum` | Full OAuth 2.0 |
| OAuth 2.0 server for third-party apps | `laravel/passport` | Social login |
| Sign in with Google/GitHub/etc. | `laravel/socialite` | Passport authorization server |
| Roles and named capabilities | `spatie/laravel-permission` | Tenant/resource ownership policies |
| Release toggles and gradual rollout | `laravel/pennant` | Authorization/security permissions |
| OpenAPI API documentation | `dedoc/scramble` | API implementation or API testing |
| HTML page metadata/SEO tags | `laravel/head` | Authentication or search ranking |
| Full-text search on Eloquent models | `laravel/scout` | Semantic vector similarity |
| Embedding storage/similarity in PostgreSQL | `pgvector/pgvector` + AI SDK as needed | Ordinary text search |
| Files attached to Eloquent models | `spatie/laravel-medialibrary` | A general-purpose local/S3 disk API |
| Generic file storage | Laravel `Storage` + S3 adapter | A custom S3 client |
| Direct image manipulation | `intervention/image` | Media Library's own conversion engine |
| Untrusted rich HTML | `symfony/html-sanitizer` | Plain-text escaping |
| Audit trail of business changes | `spatie/laravel-activitylog` | Debug/application logs or domain events |
| Database/files backup and retention | `spatie/laravel-backup` | S3 versioning or a tested restore plan by itself |
| Cross-provider AI generation/agents | `laravel/ai` | A raw HTTP client for every provider |
| OpenAI-only API features not covered by AI SDK | `openai-php/laravel` | A second default AI architecture |
| Multi-channel AI chat transport | `laravel/converse` | MTProto user-account automation |
| Application's MCP tools/resources/prompts | `laravel/mcp` | Coding-agent project context |
| Claude Code/Codex Laravel project context | `laravel/boost` | The product's public MCP interface |
| Telegram MTProto/user sessions | `danog/madelineproto` | Ordinary Bot API messaging |
| Redis queue worker management/metrics | `laravel/horizon` | General performance monitoring |
| WebSocket broadcasting | `laravel/reverb` | Queue workers or browser-side Echo package |
| Persistent high-performance HTTP server | `laravel/octane` | A default requirement for every app |
| Aggregated performance/usage insight | `laravel/pulse` | Per-request deep debugging |
| Detailed request/query/job debugging | `laravel/telescope` | Production error alerting |
| Production exception monitoring | `sentry/sentry-laravel` | Application audit trail |
| Interactive terminal input | `laravel/prompts` | Browser form components |
| Local interactive app inspection | `laravel/tinker` | Repeatable migrations/commands |
| PHP tests | `pestphp/pest` + Laravel plugin | Hand-written test harness |
| Browser tests | Pest browser tooling or existing Dusk suite | Two overlapping browser suites |
| PHP static analysis | `larastan/larastan` | Runtime validation |
| PHP formatting | `laravel/pint` | Static analysis or tests |
| AI-friendly CLI output | `laravel/pao` | Business logic |
| Remote SSH task scripts | `laravel/envoy` | Infrastructure provisioning / CI pipeline |
| Docker local development | `laravel/sail` | Production orchestration by default |

## 6. Important implementation patterns

### Authentication and authorization

- Use Fortify for first-party auth workflows, Socialite for external identity providers, and choose Sanctum **or** Passport per API use case.
- Use Spatie Permission for roles/permissions, but still use Laravel Policies/Gates and tenant scoping for each resource.
- Never treat a hidden UI button, feature flag, token ability, or role name as the only server-side authorization check.

### AI and messaging

- Default to Laravel AI SDK for model calls, agents, tools, structured outputs, embeddings, and multimodal features.
- Use Converse for supported chat channels; use MCP for controlled tools/resources exposed to MCP clients; use Boost for the coding agent's development-time context.
- Use OpenAI PHP directly only for an OpenAI capability that the AI SDK does not currently expose or for established code already using it.
- Use MadelineProto only for MTProto requirements; isolate its persistent event loop/session from HTTP request handling. Review its AGPL license before proprietary deployment.

### Search and retrieval

- Use Scout for lexical/full-text search and index synchronisation.
- Use embeddings + pgvector for semantic similarity/RAG. Record embedding model, vector dimension, and preprocessing version with the indexed content.
- Do not implement a home-grown search engine, vector distance function, or embedding storage format where these packages already provide the primitives.

### Files and images

- Use Media Library for files that belong to a model; use Laravel Storage for general files; use the configured S3 disk for remote object storage.
- Use Media Library conversions for standard attached-media variants. Use Intervention Image for bespoke processing not covered by that pipeline.
- Validate MIME type, file size, ownership, tenant, and access level. Do not trust file extensions or client-provided paths.

### Realtime and background work

- Put slow or retryable work in Laravel Jobs/Queues; use Horizon to operate Redis-backed workers.
- Use Reverb + Laravel broadcasting for real-time browser updates. The JS client is configured separately in the frontend.
- Use Octane only after measurement and audit for long-lived worker safety.

### Monitoring and audit

- Use Sentry for external exception reporting/diagnostics, Pulse for aggregate health/performance, Telescope for detailed debugging, and Activitylog for business audit events.
- These tools are complementary, not interchangeable. Configure retention, access, sampling, and data scrubbing before production use.

## 7. Existing Composer scripts — use these instead of inventing new workflows

The current `composer.json` defines these scripts:

| Script | What it runs | Agent usage |
|---|---|---|
| `composer setup` | Composer install, `.env` creation, app key, migrations with `--force`, npm install/build | Initial local setup only; inspect before running because it executes migrations |
| `composer dev` | Disables process timeout and runs `php artisan dev` | Preferred project development command if the Artisan `dev` command and local services are configured |
| `composer lint` | `pint --parallel` | Fix PHP formatting |
| `composer lint:check` | `pint --parallel --test` | Verify formatting without modifying files |
| `composer types:check` | `phpstan analyse` | Run Larastan/PHPStan analysis |
| `composer test` | Clears config cache, checks Pint, runs PHPStan, then `php artisan test` | Main backend quality gate |
| `composer ci:check` | npm checks/types check, then Composer test flow | Full project CI gate; confirm the matching npm scripts exist in `package.json` |

**Recommended agent loop:**

1. Inspect relevant code, existing tests, routes, migrations, and installed package docs.
2. Implement the smallest change using existing framework/package capabilities.
3. Add/update Pest tests, including failure and authorization/tenant cases.
4. Run the focused test file/test name.
5. Run `composer lint:check` and `composer types:check` (or `composer test` when appropriate).
6. Run `composer ci:check` for a full validation when frontend changes or a full CI check is required.
7. Report exactly which commands ran and any failures not resolved.

## 8. Setup and repository facts agents must verify

- Check whether `composer.lock` exists and use its exact installed versions; do not upgrade packages as part of an unrelated feature.
- Check whether Laravel Boost has been initialised (`boost:install` artifacts/MCP configuration). If available, use its project-aware documentation and inspection tools.
- Check `package.json`, `package-lock.json`/other JS lockfile, `vite.config.*`, and `resources/js` before modifying the frontend. Composer alone does not define the client-side Inertia adapter, Tailwind version, Echo, Wayfinder Vite plugin, or browser-test tooling.
- Check `config/queue.php`, `config/filesystems.php`, `config/auth.php`, `config/scramble.php`, `config/sentry.php`, `config/horizon.php`, `config/reverb.php`, `config/octane.php`, `config/pennant.php`, and package-published configs before assuming a service is wired.
- Check database engine/extensions before using PostgreSQL-specific features such as pgvector.
- Check the PHP extensions and external services required by a package before relying on it (Redis, S3-compatible storage, image driver, PCNTL, browser/Playwright driver, and Telegram session storage are examples).
- Do not publish every package config or run every install command by default. Publish/install only the package features that the current task needs, and review generated files before committing.

## 9. Instruction bootstrap for Codex and Claude Code

A file named `composer.md` is not guaranteed to be loaded automatically by every coding agent. Add the following short instruction to the repository's root `AGENTS.md` (Codex and other agents) and `CLAUDE.md` (Claude Code):

> Before implementing or changing application code, read `composer.md`. Treat its package map, overlap rules, and validation workflow as mandatory project guidance. Prefer installed Laravel/package capabilities over custom implementations, and verify APIs against the versions in `composer.lock`.

If both instruction files exist, keep the instruction in both so the guidance is not dependent on which agent is being used.

---

## Primary documentation index

- Laravel 13: <https://laravel.com/php/docs/13.x>
- Laravel AI SDK: <https://laravel.com/php/docs/13.x/ai-sdk>
- Laravel Converse: <https://laravel.com/php/docs/13.x/converse>
- Laravel Boost: <https://laravel.com/php/docs/13.x/boost>
- Laravel MCP: <https://laravel.com/php/docs/13.x/mcp>
- Laravel Fortify: <https://laravel.com/php/docs/13.x/fortify>
- Laravel Sanctum: <https://laravel.com/php/docs/13.x/sanctum>
- Laravel Passport: <https://laravel.com/php/docs/13.x/passport>
- Laravel Socialite: <https://laravel.com/php/docs/13.x/socialite>
- Laravel Scout: <https://laravel.com/php/docs/13.x/scout>
- Laravel Reverb: <https://laravel.com/php/docs/13.x/reverb>
- Laravel Horizon: <https://laravel.com/php/docs/13.x/horizon>
- Laravel Octane: <https://laravel.com/php/docs/13.x/octane>
- Laravel Pulse: <https://laravel.com/php/docs/13.x/pulse>
- Laravel Telescope: <https://laravel.com/php/docs/13.x/telescope>
- Laravel Pint: <https://laravel.com/php/docs/13.x/pint>
- Laravel Pail: <https://laravel.com/php/docs/13.x/logging#tailing-log-messages-using-pail>
- Laravel Envoy: <https://laravel.com/php/docs/13.x/envoy>
- Laravel Sail: <https://laravel.com/php/docs/13.x/sail>
- Laravel Prompts: <https://laravel.com/php/docs/13.x/prompts>
- Laravel Dusk: <https://laravel.com/php/docs/13.x/dusk>
- Laravel Head: <https://laravel.com/php/docs/13.x/head>
- Laravel Wayfinder: <https://github.com/laravel/wayfinder>
- Scramble: <https://scramble.dedoc.co/>
- Spatie Activitylog: <https://spatie.be/docs/laravel-activitylog/v5>
- Spatie Backup: <https://spatie.be/docs/laravel-backup/v10>
- Spatie Media Library: <https://spatie.be/docs/laravel-medialibrary/v11>
- Spatie Permission: <https://spatie.be/docs/laravel-permission/v8>
- Intervention Image: <https://image.intervention.io/v4>
- pgvector PHP: <https://github.com/pgvector/pgvector-php>
- Symfony HTML Sanitizer: <https://symfony.com/doc/current/html_sanitizer.html>
- OpenAI PHP Laravel: <https://github.com/openai-php/laravel>
- MadelineProto: <https://docs.madelineproto.xyz/>
- Laravel PAO: <https://github.com/laravel/pao>
- Larastan: <https://github.com/larastan/larastan>
- Pest: <https://pestphp.com/docs>
- Faker: <https://fakerphp.org/>
- Mockery: <https://docs.mockery.io/en/stable/>
- Sentry Laravel: <https://docs.sentry.io/platforms/php/guides/laravel/>
