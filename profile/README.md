**Mzinga** is an open source **Data API platform**: a backend that turns the collections and fields you define into REST and GraphQL APIs, with authentication, access control, an admin panel, real-time updates and event-driven integration through RabbitMQ and webhooks. It serves websites (as a headless CMS), mobile apps, internal tools and integrations from the same API, and is built for SaaS and enterprise environments.

Mzinga started from [Payload CMS](https://payloadcms.com/) version 2: Newesis srl forked it as [Mzinga Core](https://github.com/mzinga-io/mzinga-core) and maintains it independently.

📖 **Documentation: [docs.mzinga.io](https://docs.mzinga.io)**

## 🚀 Key features

- **APIs from your data model:** collections become REST and GraphQL APIs, managed in an admin panel.
- **API documentation built in:** every instance describes its API in [OpenAPI](https://docs.mzinga.io/rest-api/openapi), custom entities included, and shows it in Swagger UI in the admin panel.
- **TypeScript SDK:** [`@mzinga/sdk`](https://docs.mzinga.io/rest-api/sdk) is a typed client that generates the types of your instance.
- **Custom entities without a release:** new collections are defined in the admin panel or through the API and registered on every instance without a restart. From 2.7, every definition is [checked in full](https://docs.mzinga.io/administration/custom-entities) when it is saved.
- **Access control:** roles and capabilities, per-entity access (closed by default), access rules that restrict access without a release.
- **Audit log:** who changed what in every collection, logins and password changes, with an optional output for a SIEM.
- **Single sign-on:** OpenID Connect login (Zitadel, Keycloak and other providers), bearer tokens and service accounts; API clients for applications.
- **Protected accounts** (from 2.6): [a second step at login](https://docs.mzinga.io/administration/account-security) for Mzinga's own users, password rules, accounts that expire, and a page that shows and ends open sessions. Optional privileged identity management: administrators confirm each change with a code, and all of them hear about it.
- **AI assistants** (from 2.6): Claude, ChatGPT and others [work in Mzinga](https://docs.mzinga.io/administration/ai-assistants) through the Model Context Protocol, with a person's own account and never with more rights. Optional.
- **Event-driven integration:** event subscriptions to RabbitMQ and HTTP webhooks, CloudEvents envelopes, guaranteed delivery through a transactional outbox.
- **Pipelines:** [move and transform data and files](https://docs.mzinga.io/administration/pipelines) between Mzinga and other systems without code, run by [Kestra](https://kestra.io). Events, schedules, RabbitMQ or Kafka start them. Optional, from Mzinga 2.3; an official feature from 2.5. Steps can:
  - transform data, loop over lists and call any HTTP API;
  - work with Jira, Azure DevOps, GitLab and GitHub, in the cloud or on your own server, with Slack and Microsoft Teams, connected step by step from 2.6, with Salesforce, HubSpot, Dynamics 365 and ServiceNow, connected step by step from 2.7, and with Jira Service Management;
  - read and write files in the storage of AWS, Google Cloud, Azure and Alibaba Cloud;
  - query and load data lakes: BigQuery, Athena, MaxCompute, Databricks, Microsoft Fabric and Trino;
  - translate documents with DeepL or an AI, and ask AI models such as Gemini, OpenAI, Anthropic or your own Ollama.
- **Contents in several languages,** [each published on its own](https://docs.mzinga.io/administration/publishing-languages), with optional automatic translation.
- **Help inside the admin panel:** pages with samples for custom entities, access rules, pipelines and the rest of the administration.
- **Real-time updates:** Socket.IO clients receive changes filtered by their own access.
- **Scheduled tasks**, **cloud file storage** with signed URLs, and **operations** ready for Kubernetes: health probes, structured logs, OpenTelemetry tracing, rolling restarts. From 2.7, [container images](https://docs.mzinga.io/run/container-images) that run without root, for amd64 and arm64.

## 📦 Repositories

| Repository | What it is |
|---|---|
| [mzinga-core](https://github.com/mzinga-io/mzinga-core) | The engine: the `mzinga` and `@mzinga/*` npm packages, and the documentation site |
| [mzinga-apps](https://github.com/mzinga-io/mzinga-apps) | The application to run: container images `ghcr.io/mzinga-io/mzinga-api` and `ghcr.io/mzinga-io/mzinga-backoffice` |
| [helm-charts](https://github.com/mzinga-io/helm-charts) | The `mzinga` Helm chart to deploy Mzinga on Kubernetes |
| [mzinga-kestra-plugin](https://github.com/mzinga-io/mzinga-kestra-plugin) | The Kestra image that runs the pipelines, `ghcr.io/mzinga-io/mzinga-kestra`, and its Mzinga plugin |
| [mzinga-tools](https://github.com/mzinga-io/mzinga-tools) | Plugins and tools: OpenAPI, Swagger, API docs, RBAC |

## 🏁 Getting started

- **Run it:** [Run Mzinga](https://docs.mzinga.io/run/overview) with Docker Compose or the Helm chart.
- **Build on it:** the packages are on npm ([`mzinga`](https://www.npmjs.com/package/mzinga)); start from the [documentation](https://docs.mzinga.io).
- **Connect to it:** use the [TypeScript SDK](https://docs.mzinga.io/rest-api/sdk) ([`@mzinga/sdk`](https://www.npmjs.com/package/@mzinga/sdk)), or import the [OpenAPI description](https://docs.mzinga.io/rest-api/openapi) into the tool you use.
- **Upgrade to 2.0:** [Versions and support](https://docs.mzinga.io/upgrading/versions-and-support), then the guide for [running instances](https://docs.mzinga.io/upgrading/upgrading-mzinga-apps-2.0) or for [projects on the packages](https://docs.mzinga.io/upgrading/migrating-to-2.0).

## 🗓️ Versions and support

Mzinga 2.0 released core, apps and the Helm chart together as **2.0.0**; from then on they share the major version.

| Line | Status |
|---|---|
| **2.x** | Current: features, bug fixes and security fixes |
| **1.x** | End of support (22 December 2026): no updates, security fixes included. Upgrade to 2.x |
| **0.x** (apps and chart) | No updates. Upgrade to 2.x |

## 🤝 Community

Everything in this organization is open source under OSI-approved licences (MIT, with some plugins under Apache-2.0). Questions and ideas: [GitHub Discussions](https://github.com/mzinga-io/mzinga-core/discussions). Report security issues privately to [contact@mzinga.io](mailto:contact@mzinga.io), as described in each repository's `SECURITY.md`.
