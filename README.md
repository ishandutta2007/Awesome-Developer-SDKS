<p align="center">
  <img src="assets/banner.svg" alt="Awesome Developer SDKs — Curated Cloud, AI, and Open-Source SDKs" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Developer-SDKS/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Developer SDKs

> **Curated List of SaaS/Cloud Platform SDKs & Open-Source GitHub Projects**  
> *Focused on Cloud & AI SDKs, Typed API Clients, SDK Code Generators, OpenTelemetry Instrumentation & Cross-Platform Development Toolkits*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/cloud platform SDKs** and **open-source projects** for **Developer SDKs**. These Software Development Kits and SDK-generation frameworks provide idiomatic, strongly typed client libraries, automated retries and pagination, authentication/token refreshing, streaming responses, and OpenAPI/Protobuf code generation across TypeScript, Python, Go, Rust, Java, C#, and mobile runtimes.

**Examples** include Google Cloud SDK, Firebase SDK, AWS SDK, OpenAI SDK, Palantir Ontology SDK (OSDK), Databricks SDK, Stripe SDK, Snowflake SDK, Twilio SDK, and Supabase SDK.

**Open-source emphasis**: Heavily expanded with major active projects for open-source AI/LLM client SDKs, BaaS & database SDKs, OpenAPI/gRPC multi-language SDK generators, OpenTelemetry instrumentation SDKs, and type-safe RPC toolkits — ideal for full-stack developers, platform engineers, SDK authors, and API architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Developer SDK, Cloud API, and API Management ecosystem is estimated at **$15B–$25B+ in annual software and tooling spend** (part of the broader $100B+ cloud developer tools and API economy), growing rapidly alongside AI/LLM orchestration and multi-cloud adoption. The market is **moderately concentrated at the infrastructure layer**—dominated by hyperscalers (Google Cloud, AWS) and category leaders (Stripe, OpenAI, Databricks)—while remaining **healthy and fragmented in specialized developer tooling** such as BaaS, observability, and SDK code generation.

## ☁️ SaaS/Hosted Platforms

| Platform / SDK | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Client Libraries & SDK](https://google.com)** | Idiomatic, gRPC- and REST-backed client libraries for Python, Go, Node.js, Java, C#, and Rust with built-in Application Default Credentials (ADC) and long-running operation helpers. | Pay-as-you-go (e.g., Compute Engine `e2-micro` ~$6.11/mo, Cloud Storage Standard ~$0.020/GB/mo) | **$300 free credits for 90 days**; Always Free tier: 1 `e2-micro` VM/mo (US), 5 GB Cloud Storage, 1 TiB BigQuery queries/mo, 2M Cloud Run requests/mo | Alphabet Market Cap: **~$3.0T–$3.8T** (Alphabet FY25 Rev: $402.8B; GCP >$70B run rate) |
| **[Firebase SDKs (Web, iOS, Android, Admin)](https://google.com)** | Cross-platform client and server SDKs offering real-time Firestore/Realtime Database synchronization, offline persistence, authentication state listeners, and push messaging. | **Blaze Plan**: $0 base + pay-as-you-go (Firestore ~$0.03–$0.06/100K reads, ~$0.15–$0.18/GiB storage) | **Spark Plan (Free Forever)**: 50K Firestore reads/day, 20K writes/day, 1 GiB storage, 50K Auth MAUs, 10 GB Hosting storage | Alphabet Market Cap: **~$3.0T–$3.8T** (Google/Alphabet subsidiary) |
| **[AWS SDKs (Boto3, AWS SDK for JS/Go/Java/Rust)](https://amazon.com)** | Comprehensive suite of official cloud SDKs providing modular service clients, credential provider chains, exponential backoff retries, and paginators across all AWS services. | Pay-as-you-go (e.g., EC2 `t3.micro` ~$0.0104/hr, S3 Standard ~$0.023/GB/mo) | **6-mo Free Plan ($100–$200 credits)** + **12-mo Free Tier** (750 hrs/mo EC2/RDS micro, 5 GB S3) + **Always Free** (1M Lambda reqs/mo, 25 GB DynamoDB) | AWS Annual Revenue: **$128.7B** (FY25; ~$184B run rate in 2026) |
| **[OpenAI Official SDKs (Python, TypeScript, Go, Java, .NET)](https://openai.com)** | Typed official client SDKs for interacting with chat completions, Responses API, structured outputs, realtime audio WebSockets, embeddings, and fine-tuning endpoints. | Prepaid token-based billing (starting at $5 minimum credit purchase; per-1M-token rates vary by model) | **No ongoing free API tier** (prepaid credits required, expire after 1 year; startup credits available via cloud/VC partner programs) | Valuation: **$852B–$1.25T** (2026 Rev Run-Rate: ~$50B–$70B) |
| **[Palantir Ontology SDK (OSDK)](https://palantir.com)** | Type-safe developer SDKs generated directly from Palantir Foundry ontologies, enabling applications in TypeScript, Python, and Java to query enterprise objects, links, and actions securely. | Enterprise contracts starting around **$250,000–$500,000/year** | **Developer Tier (Free Forever)**: Self-serve sandbox with limited compute/storage, ontology object types, and user seats for prototyping | Market Cap: **~$400B–$420B** (FY25 Rev: $4.48B; FY26 guided ~$8.15B) |
| **[Databricks SDKs (Python, Go, Java, R)](https://databricks.com)** | Unified official SDKs for programmatically orchestrating Databricks Lakehouse jobs, clusters, Unity Catalog governance, SQL warehouses, and Delta Live Tables. | Pay-as-you-go DBU pricing starting at **$0.069/DBU** (Serverless) and **$0.07/DBU** (AI/Model Serving) | **Databricks Free Edition** (serverless, quota-limited, non-commercial) + **14-day commercial free trial** with limited credits | Valuation: **$236B** (2026 Rev Run-Rate: >$8B) |
| **[Stripe SDKs](https://stripe.com)** | Official multi-language client libraries for Node.js, Python, Go, Ruby, Java, .NET, PHP, and mobile platforms featuring automatic idempotency keys, webhook signature verification, and typed resources. | **$0/mo** + **2.9% + $0.30** per successful domestic card transaction (+1.5% international) | **No free processing tier** ($0 setup/monthly fees; sandbox/test mode is free forever for development) | Valuation: **$159B–$200B+** (2025 TPV: $1.9T) |
| **[Snowflake Connectors & Snowpark SDKs](https://snowflake.com)** | Official Python, Java, Scala, Node.js, and Go SDKs enabling developers to execute SQL, stream high-throughput rows via Snowpipe Streaming, and run DataFrame pipelines inside Snowflake. | **Standard Edition**: **~$2.00 per credit** + ~$23/TB/mo storage (Enterprise ~$3.00/credit) | **30-day free trial** with **$400 in free usage credits** (ends when credits or 30 days expire) | Market Cap: **~$94B–$116B** (FY26 Rev: ~$4.68B) |
| **[Twilio Helper Libraries & SDKs](https://twilio.com)** | Official server-side and client-side SDKs (Voice, Video, Conversations, Verify) simplifying programmable communications, real-time WebRTC media, and webhook validation. | Pay-as-you-go: **$1.15/mo** US local number, **$0.0083/SMS**, **$0.014/min** outbound voice | **30-day free trial** with **100 SMS, 100 WhatsApp msgs, 75 voice mins, 3,000 emails, 10,000 video mins** | Market Cap: **~$25B–$31B** (FY25 Rev: $5.07B) |
| **[Supabase Client SDKs (`supabase-js`, Python, Flutter, Swift)](https://supabase.com)** | Isomorphic developer SDKs wrapping PostgREST, GoTrue authentication, Realtime WebSockets, Storage, and Edge Functions with end-to-end TypeScript database schema type generation. | **Pro Tier**: **$25/month** per project (8 GB DB, 100K MAUs, 100 GB storage, 250 GB egress) | **Free Tier (Free Forever)**: 2 projects, 500 MB DB, 50K MAUs, 1 GB storage, 5 GB egress, 500K Edge Function invocations/mo (pauses after 1 wk inactivity) | Valuation: **$10.5B** (2026 ARR: ~$170M–$251M) |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[LangChain (`langchain-ai/langchain`)](https://github.com/langchain-ai/langchain)** [![GitHub_Stars](https://img.shields.io/github/stars/langchain-ai/langchain?style=social&color=white)](https://github.com/langchain-ai/langchain/stargazers)  
  Extensible open-source AI orchestration SDK in Python and TypeScript providing standardized interfaces for vector stores, tool calling, embeddings, and retrieval pipelines.

- **[LiteLLM (`BerriAI/litellm`)](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Open-source Python SDK and proxy gateway allowing developers to call 100+ LLM APIs (OpenAI, Bedrock, Vertex AI, Anthropic, Ollama) using the standard OpenAI SDK format with unified fallbacks and cost tracking.

- **[Prisma Client (`prisma/prisma`)](https://github.com/prisma/prisma)** [![GitHub_Stars](https://img.shields.io/github/stars/prisma/prisma?style=social&color=white)](https://github.com/prisma/prisma/stargazers)  
  Type-safe open-source TypeScript database SDK and ORM offering zero-overhead query generation, relational queries, and schema migrations.

- **[gRPC (`grpc/grpc`)](https://github.com/grpc/grpc)** [![GitHub_Stars](https://img.shields.io/github/stars/grpc/grpc?style=social&color=white)](https://github.com/grpc/grpc/stargazers)  
  High-performance, open-source universal RPC framework and multi-language SDK generator powered by HTTP/2 and Protocol Buffers.

- **[tRPC (`trpc/trpc`)](https://github.com/trpc/trpc)** [![GitHub_Stars](https://img.shields.io/github/stars/trpc/trpc?style=social&color=white)](https://github.com/trpc/trpc/stargazers)  
  End-to-end typesafe API and client SDK toolkit for TypeScript full-stack applications enabling instant client autocompletion and inference without code generation steps.

- **[OpenAI Python SDK (`openai/openai-python`)](https://github.com/openai/openai-python)** [![GitHub_Stars](https://img.shields.io/github/stars/openai/openai-python?style=social&color=white)](https://github.com/openai/openai-python/stargazers)  
  Open-source official Python client library generated via Stainless, widely adopted as the de-facto standard SDK interface across local and self-hosted LLM servers.

- **[Vercel AI SDK (`vercel/ai`)](https://github.com/vercel/ai)** [![GitHub_Stars](https://img.shields.io/github/stars/vercel/ai?style=social&color=white)](https://github.com/vercel/ai/stargazers)  
  Leading open-source TypeScript toolkit for building AI-powered applications and streaming UIs with a unified provider-agnostic interface across OpenAI, Anthropic, Google, Ollama, and vLLM.

- **[OpenAPI Generator (`OpenAPITools/openapi-generator`)](https://github.com/OpenAPITools/openapi-generator)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenAPITools/openapi-generator?style=social&color=white)](https://github.com/OpenAPITools/openapi-generator/stargazers)  
  Flagship open-source code generation engine that automatically generates strongly typed API client SDKs, server stubs, and documentation in 50+ languages from OpenAPI v2/v3 specs.

- **[ky (`sindresorhus/ky`)](https://github.com/sindresorhus/ky)** [![GitHub_Stars](https://img.shields.io/github/stars/sindresorhus/ky?style=social&color=white)](https://github.com/sindresorhus/ky/stargazers)  
  Tiny, elegant open-source HTTP client based on the browser/Node Fetch API featuring automatic retries, timeouts, and JSON hooks—frequently used as the core transport for custom JS SDKs.

- **[Google APIs Node.js Client (`googleapis/google-api-nodejs-client`)](https://github.com/googleapis/google-api-nodejs-client)** [![GitHub_Stars](https://img.shields.io/github/stars/googleapis/google-api-nodejs-client?style=social&color=white)](https://github.com/googleapis/google-api-nodejs-client/stargazers)  
  Official open-source Google APIs client library for Node.js supporting OAuth 2.0, service accounts, and Discovery-based typed endpoints.

- **[Sentry JavaScript SDK (`getsentry/sentry-javascript`)](https://github.com/getsentry/sentry-javascript)** [![GitHub_Stars](https://img.shields.io/github/stars/getsentry/sentry-javascript?style=social&color=white)](https://github.com/getsentry/sentry-javascript/stargazers)  
  Open-source error monitoring, performance profiling, and session replay SDKs supporting React, Next.js, Node.js, and browser runtimes.

- **[Octokit (`octokit/octokit.js`)](https://github.com/octokit/octokit.js)** [![GitHub_Stars](https://img.shields.io/github/stars/octokit/octokit.js?style=social&color=white)](https://github.com/octokit/octokit.js/stargazers)  
  Official open-source GitHub REST and GraphQL SDK suite for building GitHub Apps, Actions, and automation bots.

- **[Orval (`orval-labs/orval`)](https://github.com/orval-labs/orval)** [![GitHub_Stars](https://img.shields.io/github/stars/orval-labs/orval?style=social&color=white)](https://github.com/orval-labs/orval/stargazers)  
  Popular open-source TypeScript SDK generator transforming OpenAPI specifications into type-safe Fetch/Axios clients, React Query / TanStack Query hooks, and Zod validation schemas.

- **[Hey API (`hey-api/openapi-ts`)](https://github.com/hey-api/openapi-ts)** [![GitHub_Stars](https://img.shields.io/github/stars/hey-api/openapi-ts?style=social&color=white)](https://github.com/hey-api/openapi-ts/stargazers)  
  Fast, modern open-source OpenAPI-to-TypeScript SDK generator producing zero-dependency Fetch clients, TypeScript interfaces, and data transformers.

- **[Supabase JS (`supabase/supabase-js`)](https://github.com/supabase/supabase-js)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase-js?style=social&color=white)](https://github.com/supabase/supabase-js/stargazers)  
  Open-source isomorphic TypeScript client library providing fluent query builders, auth management, storage uploads, and real-time database subscriptions.

- **[Anthropic Python SDK (`anthropics/anthropic-sdk-python`)](https://github.com/anthropics/anthropic-sdk-python)** [![GitHub_Stars](https://img.shields.io/github/stars/anthropics/anthropic-sdk-python?style=social&color=white)](https://github.com/anthropics/anthropic-sdk-python/stargazers)  
  Official open-source Python SDK for the Anthropic Claude API featuring streaming, tool use, and typed request/response models.

- **[Kiota (`microsoft/kiota`)](https://github.com/microsoft/kiota)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/kiota?style=social&color=white)](https://github.com/microsoft/kiota/stargazers)  
  Modern open-source command-line SDK generator built by Microsoft that produces lightweight, strongly typed, fluent API clients from OpenAPI descriptions without heavy runtime bloat.

- **[AWS SDK for Go v2 (`aws/aws-sdk-go-v2`)](https://github.com/aws/aws-sdk-go-v2)** [![GitHub_Stars](https://img.shields.io/github/stars/aws/aws-sdk-go-v2?style=social&color=white)](https://github.com/aws/aws-sdk-go-v2/stargazers)  
  High-performance, modular open-source Go cloud SDK engineered with minimal memory allocations, pluggable HTTP transports, and full compatibility with LocalStack and MinIO.

- **[AWS SDK for JavaScript v3 (`aws/aws-sdk-js-v3`)](https://github.com/aws/aws-sdk-js-v3)** [![GitHub_Stars](https://img.shields.io/github/stars/aws/aws-sdk-js-v3?style=social&color=white)](https://github.com/aws/aws-sdk-js-v3/stargazers)  
  Modularized, TypeScript-first official AWS SDK for Node.js, browsers, and React Native with tree-shakeable service packages.

- **[OpenTelemetry JS (`open-telemetry/opentelemetry-js`)](https://github.com/open-telemetry/opentelemetry-js)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-js?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-js/stargazers)  
  CNCF vendor-neutral open-source instrumentation SDK for capturing and exporting distributed traces, metrics, and logs across microservices and cloud platforms.

- **[MinIO Go SDK (`minio/minio-go`)](https://github.com/minio/minio-go)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio-go?style=social&color=white)](https://github.com/minio/minio-go/stargazers)  
  Open-source S3-compatible object storage SDK for Go supporting multipart uploads, presigned URLs, and server-side encryption.

- **[PocketBase JS SDK (`pocketbase/js-sdk`)](https://github.com/pocketbase/js-sdk)** [![GitHub_Stars](https://img.shields.io/github/stars/pocketbase/js-sdk?style=social&color=white)](https://github.com/pocketbase/js-sdk/stargazers)  
  Lightweight, zero-dependency open-source client SDK for PocketBase supporting real-time SSE record subscriptions, OAuth2 flows, and file uploads.

- **[ConnectRPC (`connectrpc/connect-es`)](https://github.com/connectrpc/connect-es)** [![GitHub_Stars](https://img.shields.io/github/stars/connectrpc/connect-es?style=social&color=white)](https://github.com/connectrpc/connect-es/stargazers)  
  Modern, browser- and gRPC-compatible open-source RPC framework generating clean, idiomatic TypeScript SDKs directly from Protocol Buffers.

- **[PostHog JS (`PostHog/posthog-js`)](https://github.com/PostHog/posthog-js)** [![GitHub_Stars](https://img.shields.io/github/stars/PostHog/posthog-js?style=social&color=white)](https://github.com/PostHog/posthog-js/stargazers)  
  Open-source product analytics, feature flag evaluation, A/B testing, and session recording SDK for self-hosted and cloud product engineering stacks.

- **[Appwrite Web SDK (`appwrite/sdk-for-web`)](https://github.com/appwrite/sdk-for-web)** [![GitHub_Stars](https://img.shields.io/github/stars/appwrite/sdk-for-web?style=social&color=white)](https://github.com/appwrite/sdk-for-web/stargazers)  
  Open-source client SDK for interacting with self-hosted and cloud Appwrite backends across web applications.

- **[OpenFeature JS SDK (`open-feature/js-sdk`)](https://github.com/open-feature/js-sdk)** [![GitHub_Stars](https://img.shields.io/github/stars/open-feature/js-sdk?style=social&color=white)](https://github.com/open-feature/js-sdk/stargazers)  
  CNCF open-source, vendor-agnostic feature flagging SDK specification and client library enabling dynamic runtime configuration without vendor lock-in.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Developer-SDKS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Developer-SDKS&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Developer SDKs**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new SDKs via Pull Request
- 📢 **Sharing** it with your developer network

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)
