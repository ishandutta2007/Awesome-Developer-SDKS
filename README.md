# Awesome-Developer-SDKS

# Top Developer SDKs Ecosystem

**Curated List of SaaS/Cloud Platform SDKs & Open-Source GitHub Projects**  
*Focused on Cloud & AI SDKs, Typed API Clients, SDK Code Generators, OpenTelemetry Instrumentation & Cross-Platform Development Toolkits*  
**Last updated: December 2026**

This repository tracks notable **SaaS/cloud platform SDKs** and **open-source projects** for **Developer SDKs**. These Software Development Kits and SDK-generation frameworks provide idiomatic, strongly typed client libraries, automated retries and pagination, authentication/token refreshing, streaming responses, and OpenAPI/Protobuf code generation across TypeScript, Python, Go, Rust, Java, C#, and mobile runtimes.

**Examples** include Palantir Software Development Kits (SDKs), Stripe SDK, Twilio SDK, AWS SDK, Google Cloud SDK, Firebase SDK, Supabase SDK, Databricks SDK, Snowflake SDK, and OpenAI SDK (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source AI/LLM client SDKs, BaaS & database SDKs, OpenAPI/gRPC multi-language SDK generators, OpenTelemetry instrumentation SDKs, and type-safe RPC toolkits — ideal for full-stack developers, platform engineers, SDK authors, and API architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Palantir Ontology SDK (OSDK)](https://palantir.com)**  
  Type-safe developer SDKs generated directly from Palantir Foundry ontologies, enabling applications in TypeScript, Python, and Java to query enterprise objects, links, and actions securely.

- **[Stripe SDKs](https://stripe.com)**  
  Official multi-language client libraries for Node.js, Python, Go, Ruby, Java, .NET, PHP, and mobile platforms featuring automatic idempotency keys, webhook signature verification, and typed resources.

- **[Twilio Helper Libraries & SDKs](https://twilio.com)**  
  Official server-side and client-side SDKs (Voice, Video, Conversations, Verify) simplifying programmable communications, real-time WebRTC media, and webhook validation.

- **[AWS SDKs (Boto3, AWS SDK for JS/Go/Java/Rust)](https://amazon.com)**  
  Comprehensive suite of official cloud SDKs providing modular service clients, credential provider chains, exponential backoff retries, and paginators across all AWS services.

- **[Google Cloud Client Libraries & SDK](https://google.com)**  
  Idiomatic, gRPC- and REST-backed client libraries for Python, Go, Node.js, Java, C#, and Rust with built-in Application Default Credentials (ADC) and long-running operation helpers.

- **[Firebase SDKs (Web, iOS, Android, Admin)](https://google.com)**  
  Cross-platform client and server SDKs offering real-time Firestore/Realtime Database synchronization, offline persistence, authentication state listeners, and push messaging.

- **[Supabase Client SDKs (`supabase-js`, Python, Flutter, Swift)](https://supabase.com)**  
  Isomorphic developer SDKs wrapping PostgREST, GoTrue authentication, Realtime WebSockets, Storage, and Edge Functions with end-to-end TypeScript database schema type generation.

- **[Databricks SDKs (Python, Go, Java, R)](https://databricks.com)**  
  Unified official SDKs for programmatically orchestrating Databricks Lakehouse jobs, clusters, Unity Catalog governance, SQL warehouses, and Delta Live Tables.

- **[Snowflake Connectors & Snowpark SDKs](https://snowflake.com)**  
  Official Python, Java, Scala, Node.js, and Go SDKs enabling developers to execute SQL, stream high-throughput rows via Snowpipe Streaming, and run DataFrame pipelines inside Snowflake.

- **[OpenAI Official SDKs (Python, TypeScript, Go, Java, .NET)](https://openai.com)**  
  Typed official client SDKs for interacting with chat completions, Responses API, structured outputs, realtime audio WebSockets, embeddings, and fine-tuning endpoints.

## Open-Source GitHub Projects

- **[Vercel AI SDK (`vercel/ai`)](https://github.com)**  
  Leading open-source TypeScript toolkit for building AI-powered applications and streaming UIs with a unified provider-agnostic interface across OpenAI, Anthropic, Google, Ollama, and vLLM.

- **[LiteLLM](https://github.com)**  
  Open-source Python SDK and proxy gateway allowing developers to call 100+ LLM APIs (OpenAI, Bedrock, Vertex AI, Anthropic, Ollama) using the standard OpenAI SDK format with unified fallbacks and cost tracking.

- **[OpenAI Python & Node SDKs (Open-Source Clients)](https://github.com)**  
  Open-source official client libraries generated via Stainless, widely adopted as the de-facto standard SDK interface across local and self-hosted LLM servers.

- **[Supabase JS (`supabase/supabase-js`)](https://github.com)**  
  Open-source isomorphic TypeScript client library providing fluent query builders, auth management, storage uploads, and real-time database subscriptions.

- **[Appwrite SDKs (`appwrite/sdk-for-web` & Multi-Language SDKs)](https://github.com)**  
  Open-source client and server SDK suite across Web, Flutter, Apple, Android, Node.js, Python, Go, and Rust for interacting with self-hosted Appwrite backends.

- **[PocketBase JS & Dart SDKs](https://github.com)**  
  Lightweight, zero-dependency open-source client SDKs for PocketBase supporting real-time SSE record subscriptions, OAuth2 flows, and file uploads.

- **[OpenAPI Generator](https://github.com)**  
  Flagship open-source code generation engine that automatically generates strongly typed API client SDKs, server stubs, and documentation in 50+ languages from OpenAPI v2/v3 specs.

- **[Kiota (Microsoft)](https://github.com)**  
  Modern open-source command-line SDK generator built by Microsoft that produces lightweight, strongly typed, fluent API clients from OpenAPI descriptions without heavy runtime bloat.

- **[Orval](https://github.com)**  
  Popular open-source TypeScript SDK generator transforming OpenAPI specifications into type-safe Fetch/Axios clients, React Query / TanStack Query hooks, and Zod validation schemas.

- **[Hey API (`@hey-api/openapi-ts`)](https://github.com)**  
  Fast, modern open-source OpenAPI-to-TypeScript SDK generator producing zero-dependency Fetch clients, TypeScript interfaces, and data transformers.

- **[ConnectRPC / Buf (`connectrpc/connect-es` & `connect-go`)](https://github.com)**  
  Modern, browser- and gRPC-compatible open-source RPC framework generating clean, idiomatic TypeScript, Go, Swift, and Kotlin SDKs directly from Protocol Buffers.

- **[tRPC](https://github.com)**  
  End-to-end typesafe API and client SDK toolkit for TypeScript full-stack applications enabling instant client autocompletion and inference without code generation steps.

- **[OpenTelemetry SDKs (`open-telemetry/opentelemetry-js` & Multi-Language)](https://github.com)**  
  CNCF vendor-neutral open-source instrumentation SDKs for capturing and exporting distributed traces, metrics, and logs across microservices and cloud platforms.

- **[Sentry SDKs (`getsentry/sentry-javascript` & Multi-Language)](https://github.com)**  
  Open-source error monitoring, performance profiling, and session replay SDKs supporting React, Next.js, Python, Go, Rust, iOS, and Android.

- **[PostHog SDKs (`posthog/posthog-js` & Server SDKs)](https://github.com)**  
  Open-source product analytics, feature flag evaluation, A/B testing, and session recording SDKs for self-hosted and cloud product engineering stacks.

- **[OpenFeature SDKs](https://github.com)**  
  CNCF open-source, vendor-agnostic feature flagging SDK specification and multi-language client libraries enabling dynamic runtime configuration without vendor lock-in.

- **[AWS SDK for Go v2 / Rust (Open Source)](https://github.com)**  
  High-performance, modular open-source cloud SDKs engineered with minimal memory allocations, pluggable HTTP transports, and full compatibility with LocalStack and MinIO.

- **[MinIO Client SDKs (`minio/minio-go` & `minio-py`)](https://github.com)**  
  Open-source S3-compatible object storage SDKs for Go, Python, Java, JavaScript, and .NET supporting multipart uploads, presigned URLs, and server-side encryption.

- **[Prisma Client / Drizzle ORM (Database Query SDKs)](https://github.com)**  
  Type-safe open-source TypeScript database SDKs and query builders offering zero-overhead SQL generation, relational queries, and schema migrations.

- **[LangChain & LlamaIndex SDKs](https://github.com)**  
  Extensible open-source AI orchestration SDKs in Python and TypeScript providing standardized interfaces for vector stores, tool calling, embeddings, and retrieval pipelines.

### Additional Strong Open-Source Options

- **[ky](https://github.com)** — Tiny, elegant open-source HTTP client based on the browser/Node Fetch API featuring automatic retries, timeouts, and JSON hooks—frequently used as the core transport for custom JS SDKs.
- **[Octokit (`octokit/octokit.js`)](https://github.com)** — Official open-source GitHub REST and GraphQL SDK suite for building GitHub Apps, Actions, and automation bots.
