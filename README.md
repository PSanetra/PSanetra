# Hi, I'm Philip Sanetra 👋

Software engineer at **[codecentric](https://github.com/codecentric)**, working on the .NET, Go, TypeScript and Java ecosystems, with a strong interest in **Kubernetes, cloud infrastructure, identity (OIDC/Keycloak/Entra ID), event streaming (Kafka/MQTT)** and developer tooling.
I like fixing things upstream instead of working around them. Below is a summary of my open-source contributions since 2015.

## 📊 Overview

| | |
|---|---|
| 🗓️ **Active on GitHub since** | 2014 |
| 🔀 **Pull requests to external projects** | **58** in 45 repositories / 38 organizations (**39 merged**, plus 1 landed as co-authored commit) |
| 🐛 **Issues reported to external projects** | **122** in 79 repositories (100 resolved/closed) |
| 🌍 **External repositories contributed to** | **108** (PRs or issues) |
| 🏢 **codecentric** | **89 commits** · 2 PRs · 11 issues in 3 repositories |
| 🛠️ **Own projects** | **1,000+ commits** · 16 public repositories |

<sub>Numbers are taken from the GitHub API (default branches, December 2026). Mirrors and copies of upstream repositories are excluded.</sub>

## 🌍 Open Source Contributions

### ✨ Highlights

- **[Apache Avro](https://github.com/apache/avro)** ([#1357](https://github.com/apache/avro/pull/1357)): Discovered and fixed [CVE-2021-43045](https://www.cve.org/CVERecord?id=CVE-2021-43045), a denial-of-service vulnerability in the C# Avro library: invalid input could cause a `StackOverflowException` or `OutOfMemoryException` (AVRO-3225, AVRO-3226, fixed in Avro 1.11.0).
- **[Keycloak](https://github.com/keycloak/keycloak)** ([`65bdf1a`](https://github.com/keycloak/keycloak/commit/65bdf1a60474aef735c8fd7dda3fc53185758a76)): Realm names are now URL-encoded in console URIs, which made client redirect URIs valid again (co-authored, from [#25808](https://github.com/keycloak/keycloak/pull/25808)).
- **Temporary Postgres replication slots across the CDC stack**: [PostgreSQL JDBC Driver #1306](https://github.com/pgjdbc/pgjdbc/pull/1306) extended the replication slot builder DSL, and [Debezium #648](https://github.com/debezium/debezium/pull/648) uses it with Postgres ≥ 10 (DBZ-934).
- **Testcontainers resource reaper for .NET**: added Ryuk support to [Testcontainers for .NET #413](https://github.com/testcontainers/testcontainers-dotnet/pull/413) and hardened [Moby Ryuk](https://github.com/testcontainers/moby-ryuk) itself: signal handling ([#22](https://github.com/testcontainers/moby-ryuk/pull/22)), thread safety ([#24](https://github.com/testcontainers/moby-ryuk/pull/24)), prune logic refactoring ([#33](https://github.com/testcontainers/moby-ryuk/pull/33)).
- **[MQTTnet](https://github.com/dotnet/MQTTnet)** ([#891](https://github.com/dotnet/MQTTnet/pull/891)): Introduced asynchronous message processing.
- **[OpenFeature Providers for .NET](https://github.com/open-feature/dotnet-sdk-contrib)** ([#652](https://github.com/open-feature/dotnet-sdk-contrib/pull/652)): Added an Unleash provider for OpenFeature .NET.
- **[GraphQL .NET](https://github.com/graphql-dotnet/graphql-dotnet)** ([#3913](https://github.com/graphql-dotnet/graphql-dotnet/pull/3913)): Introduced an optional `IGraphTypeFactory`.
- **[RxJS](https://github.com/ReactiveX/rxjs)** ([#4434](https://github.com/ReactiveX/rxjs/pull/4434)): Fixed `Observable.subscribe` so the operator teardown logic is added to the returned subscription.
- **[Terraform provider for Keycloak](https://github.com/keycloak/terraform-provider-keycloak)** ([#170](https://github.com/keycloak/terraform-provider-keycloak/pull/170)): PKCE support for OIDC clients.
- **[Kafka Connect JDBC Connector](https://github.com/confluentinc/kafka-connect-jdbc)** ([#477](https://github.com/confluentinc/kafka-connect-jdbc/pull/477)): Support for UUID columns.

### 📦 By Project

| Area | Project | PRs (merged) | Issues | Notable work |
|---|---|:-:|:-:|---|
| 🧪 Testing | [Testcontainers for .NET](https://github.com/testcontainers/testcontainers-dotnet) | 5 (3) | – | Ryuk resource reaper, remote Docker host fixes |
| | [Moby Ryuk](https://github.com/testcontainers/moby-ryuk) | 3 (3) | 2 | Signal handling, thread safety, prune logic |
| | [Playwright](https://github.com/microsoft/playwright) | 1 (1) | 2 | Generic Linux support in browser registry |
| 🔐 Identity | [Keycloak](https://github.com/keycloak/keycloak) | 2 (1 co-authored) | 1 | URL-encoding of realm names, safe path segments |
| | [Terraform provider for Keycloak](https://github.com/keycloak/terraform-provider-keycloak) | 2 (2) | 2 | PKCE, SAML IdP `entity_id` |
| | [oidc-client-ts](https://github.com/authts/oidc-client-ts) · [react-oidc-context](https://github.com/authts/react-oidc-context) | 2 (2) | 2 | Correct sign-out event handling |
| | [Turborepo Remote Cache](https://github.com/ducktors/turborepo-remote-cache) | 1 (1) | 2 | JWT role and scope claim checks |
| 🌊 Data & Messaging | [Debezium](https://github.com/debezium/debezium) · [PostgreSQL JDBC Driver](https://github.com/pgjdbc/pgjdbc) | 2 (2) | 1 | Temporary replication slots |
| | [Apache Avro](https://github.com/apache/avro) | 1 (1) | – | Fix for CVE-2021-43045 (malformed input) |
| | [Kafka Connect JDBC Connector](https://github.com/confluentinc/kafka-connect-jdbc) | 1 (1) | – | UUID column support |
| | [MQTTnet](https://github.com/dotnet/MQTTnet) | 1 (1) | 1 | Async message processing |
| | [VerneMQ Docker image](https://github.com/vernemq/docker-vernemq) | 2 (2) | 3 | Secure WebSockets, `externalTrafficPolicy` |
| | [Pyzeebe](https://github.com/camunda-community-hub/pyzeebe) | 1 (1) | 2 | Standard environment variable support |
| | [CloudEvents JavaScript SDK](https://github.com/cloudevents/sdk-javascript) | 1 (1) | 2 | Immutable, enumerable `data` field |
| ☸️ Kubernetes & Cloud | [Kubernetes C# Client](https://github.com/kubernetes-client/csharp) | 2 (1) | 2 | `LeaderElector` API, resource leak fix |
| | [KubeOps (.NET Kubernetes Operator SDK)](https://github.com/dotnet/dotnet-operator-sdk) | 2 | 7 | Multi-target SDK support |
| | [Terraform Provider for Azure](https://github.com/hashicorp/terraform-provider-azurerm) | – | 7 | Bug reports |
| | Azure ([AKS](https://github.com/Azure/AKS), [AAD Pod Identity](https://github.com/Azure/aad-pod-identity), [Azure SDK for .NET](https://github.com/Azure/azure-sdk-for-net), …) | 1 | 17 | Bug reports across AKS, SDKs, Functions |
| ⚙️ .NET & Frontend | [GraphQL .NET](https://github.com/graphql-dotnet/graphql-dotnet) | 1 (1) | – | `IGraphTypeFactory` |
| | [OpenFeature Providers for .NET](https://github.com/open-feature/dotnet-sdk-contrib) · [Unleash .NET Client](https://github.com/Unleash/unleash-dotnet-sdk) | 2 (2) | 1 | Unleash provider, bootstrap NRE fix |
| | [RxJS](https://github.com/ReactiveX/rxjs) | 1 (1) | – | Subscription teardown fix |
| 🚀 Release tooling | [semantic-release-cli](https://github.com/semantic-release/cli) | 2 (1) | – | npm OTP login |

### 🐛 Issues & Bug Reports

Besides PRs, I have reported **122 issues** to **79 external repositories**, mostly detailed bug reports with reproductions. The most frequent targets:
`Azure` (17) · `dotnet` (10) · `hashicorp` (9) · `DataDog` (9) · `vernemq` (5) · `keycloak` (3) · `confluentinc` (3) · `projectcontour` (3), plus projects like [Envoy](https://github.com/envoyproxy/envoy), [Moby](https://github.com/moby/moby), [Ingress NGINX](https://github.com/kubernetes/ingress-nginx), [curl](https://github.com/curl/curl) ([credited](https://github.com/curl/curl/commit/39bbd1cafb2056ee349946073b86da5a7c9c4600)), [CPython](https://github.com/python/cpython), [Nixpkgs](https://github.com/NixOS/nixpkgs) and [K9s](https://github.com/derailed/k9s).

<details>
<summary>📜 All 58 pull requests to external projects</summary>

| Year | Pull Request | Title | Status |
|---|---|---|---|
| 2026 | [Planning-Poker-Teams/planning-poker#103](https://github.com/Planning-Poker-Teams/planning-poker/pull/103) | fix(frontend): load consensus cat from thecatapi v1 search endpoint | 🟢 open |
| 2026 | [open-feature/dotnet-sdk-contrib#652](https://github.com/open-feature/dotnet-sdk-contrib/pull/652) | feat(Unleash): add Unleash provider | 🟣 merged |
| 2026 | [Unleash/unleash-dotnet-sdk#347](https://github.com/Unleash/unleash-dotnet-sdk/pull/347) | fix: prevent NullReferenceException in ToggleBootstrapFileProvider when using UseBootstrapFileProvider() | 🟣 merged |
| 2025 | [ducktors/turborepo-remote-cache#620](https://github.com/ducktors/turborepo-remote-cache/pull/620) | feat(jwt-auth): support check on roles claim and support alternative scope claim name | 🟣 merged |
| 2024 | [camunda-community-hub/pyzeebe#509](https://github.com/camunda-community-hub/pyzeebe/pull/509) | feat: Support standard environment variables | 🟣 merged |
| 2024 | [graphql-dotnet/graphql-dotnet#3913](https://github.com/graphql-dotnet/graphql-dotnet/pull/3913) | Introduce optional IGraphTypeFactory | 🟣 merged |
| 2024 | [keycloak/keycloak#26343](https://github.com/keycloak/keycloak/pull/26343) | For resource fields, which are included in HTTP paths, allow only a character subset, which is safe for HTTP URL path segments | ⚪ closed |
| 2024 | [authts/oidc-client-ts#1342](https://github.com/authts/oidc-client-ts/pull/1342) | Fix too early `UserManager.events().unload()` event before user is actually signed out | 🟣 merged |
| 2024 | [authts/react-oidc-context#1087](https://github.com/authts/react-oidc-context/pull/1087) | fix: Handle USER_SIGNED_OUT event the same like USER_UNLOADED | 🟣 merged |
| 2023 | [keycloak/keycloak#25808](https://github.com/keycloak/keycloak/pull/25808) | Encode realm name in console URIs | ⚪ closed |
| 2023 | [dotnet/dotnet-operator-sdk#686](https://github.com/dotnet/dotnet-operator-sdk/pull/686) | fix: Add support for net6.0 and net7.0 in KubeOps.Cli | ⚪ closed |
| 2023 | [kubernetes-client/csharp#1468](https://github.com/kubernetes-client/csharp/pull/1468) | Improve docs and naming of `LeaderElector` methods. | 🟣 merged |
| 2023 | [kubernetes-client/csharp#1449](https://github.com/kubernetes-client/csharp/pull/1449) | Fix possible resource leak on `KubernetesClientConfiguration` without introducing `IDisposable` | ⚪ closed |
| 2023 | [dotnet/dotnet-operator-sdk#641](https://github.com/dotnet/dotnet-operator-sdk/pull/641) | Support any dotnet 7.x SDK version | ⚪ closed |
| 2023 | [hashicorp/terraform-provider-azuread#1052](https://github.com/hashicorp/terraform-provider-azuread/pull/1052) | Fix api permission docs on azuread_application resource | 🟣 merged |
| 2022 | [cloudevents/sdk-javascript#516](https://github.com/cloudevents/sdk-javascript/pull/516) | fix: Make CloudEvent data field immutable and enumerable | 🟣 merged |
| 2022 | [testcontainers/testcontainers-dotnet#450](https://github.com/testcontainers/testcontainers-dotnet/pull/450) | Add resource reaper diagnostics | ⚪ closed |
| 2022 | [conventional-commits/conventionalcommits.org#445](https://github.com/conventional-commits/conventionalcommits.org/pull/445) | docs(about): Add git-semver cli tool | 🟣 merged |
| 2022 | [thomasdarimont/helm-charts#1](https://github.com/thomasdarimont/helm-charts/pull/1) | [keycloakx] Replace postgres specific configuration with generic database configuration | 🟣 merged |
| 2022 | [microsoft/playwright#13129](https://github.com/microsoft/playwright/pull/13129) | fix(registry): Fix support for generic-linux | 🟣 merged |
| 2022 | [testcontainers/testcontainers-dotnet#426](https://github.com/testcontainers/testcontainers-dotnet/pull/426) | Fix ResourceReaper connection to non-localhost | 🟣 merged |
| 2021 | [testcontainers/moby-ryuk#33](https://github.com/testcontainers/moby-ryuk/pull/33) | Refactor waiting for prune condition | 🟣 merged |
| 2021 | [testcontainers/testcontainers-dotnet#413](https://github.com/testcontainers/testcontainers-dotnet/pull/413) | Add support for ryuk resource reaper | 🟣 merged |
| 2021 | [johnny-mh/rxjs-shell#24](https://github.com/johnny-mh/rxjs-shell/pull/24) | Add procCallback to spawn and exec functions | 🟣 merged |
| 2021 | [eclipse-packages/packages#314](https://github.com/eclipse-packages/packages/pull/314) | Hawkbit: Use networking.k8s.io/v1 for Ingress if available | ⚪ closed |
| 2021 | [apache/avro#1357](https://github.com/apache/avro/pull/1357) | AVRO-3225 & AVRO-3226: Fix possible StackOverflowException and OutOfMemoryException on invalid input | 🟣 merged |
| 2021 | [oauth2-proxy/oauth2-proxy#1318](https://github.com/oauth2-proxy/oauth2-proxy/pull/1318) | Refresh session automatically before token expires | ⚪ closed |
| 2021 | [keycloak/terraform-provider-keycloak#512](https://github.com/keycloak/terraform-provider-keycloak/pull/512) | keycloak_saml_identity_provider: support entity_id as required field | 🟣 merged |
| 2021 | [testcontainers/moby-ryuk#24](https://github.com/testcontainers/moby-ryuk/pull/24) | Make DeathNote thread safe | 🟣 merged |
| 2021 | [kubernetes-client/java#1567](https://github.com/kubernetes-client/java/pull/1567) | Add option to prevent LeaderElector from getting elected | ⚪ closed |
| 2021 | [Azure/azure-sdk-for-net#18313](https://github.com/Azure/azure-sdk-for-net/pull/18313) | Fix MsiUnavailableError when IMDS endpoint availability is delayed. | ⚪ closed |
| 2021 | [testcontainers/moby-ryuk#22](https://github.com/testcontainers/moby-ryuk/pull/22) | Prune on signals SIGINT and SIGTERM | 🟣 merged |
| 2021 | [testcontainers/testcontainers-dotnet#355](https://github.com/testcontainers/testcontainers-dotnet/pull/355) | Add KafkaTestcontainer | ⚪ closed |
| 2020 | [vernemq/docker-vernemq#260](https://github.com/vernemq/docker-vernemq/pull/260) | Support setting externalTrafficPolicy on VerneMQ service | 🟣 merged |
| 2020 | [vernemq/docker-vernemq#233](https://github.com/vernemq/docker-vernemq/pull/233) | Support secure websocket listener | 🟣 merged |
| 2020 | [hashicorp/terraform#25086](https://github.com/hashicorp/terraform/pull/25086) | Support whitelisting log lines via regular expressions | 🟢 open |
| 2020 | [dotnet/MQTTnet#891](https://github.com/dotnet/MQTTnet/pull/891) | Introduce asynchronous message processing | 🟣 merged |
| 2020 | [testcontainers/testcontainers-dotnet#193](https://github.com/testcontainers/testcontainers-dotnet/pull/193) | Default HostedServiceContainer hostname to DockerEndpoint hostname if possible | 🟣 merged |
| 2019 | [keycloak/terraform-provider-keycloak#170](https://github.com/keycloak/terraform-provider-keycloak/pull/170) | feat: Support PKCE on OIDC Clients | 🟣 merged |
| 2018 | [ReactiveX/rxjs#4434](https://github.com/ReactiveX/rxjs/pull/4434) | fix(Observable): Fix Observable.subscribe to add operator TeardownLogic to returned Subscription | 🟣 merged |
| 2018 | [goreleaser/goreleaser#855](https://github.com/goreleaser/goreleaser/pull/855) | feat: Add support for templates in build targets | ⚪ closed |
| 2018 | [togglz/togglz#302](https://github.com/togglz/togglz/pull/302) | Add support for context-aware ActivationStrategies | ⚪ closed |
| 2018 | [semantic-release/cli#241](https://github.com/semantic-release/cli/pull/241) | Fix npm otp login | 🟣 merged |
| 2018 | [pgjdbc/pgjdbc#1306](https://github.com/pgjdbc/pgjdbc/pull/1306) | feat: Extend ReplicationCreateSlotBuilder DSL to support temporary replications slots | 🟣 merged |
| 2018 | [debezium/debezium#648](https://github.com/debezium/debezium/pull/648) | DBZ-934 Temporary replication slots with Postgres >= 10 | 🟣 merged |
| 2018 | [confluentinc/kafka-connect-jdbc#477](https://github.com/confluentinc/kafka-connect-jdbc/pull/477) | Add support for uuid columns | 🟣 merged |
| 2018 | [influxdata/influxdata-docker#244](https://github.com/influxdata/influxdata-docker/pull/244) | init-influxdb.sh: Fix #224 and support keywords as database name | 🟢 open |
| 2018 | [semantic-release/cli#199](https://github.com/semantic-release/cli/pull/199) | fix(npm): use parsed body in case response.body is gzip encoded | ⚪ closed |
| 2018 | [ArneVogel/concat#18](https://github.com/ArneVogel/concat/pull/18) | Fix #5 by using #EXTINF duration information | 🟣 merged |
| 2017 | [influxdata/influxdata-docker#102](https://github.com/influxdata/influxdata-docker/pull/102) | Added the possibility to initialize influxdb | ⚪ closed |
| 2016 | [bytefish/FcmJava#3](https://github.com/bytefish/FcmJava/pull/3) | Fix https://github.com/bytefish/FcmJava/issues/2 | 🟣 merged |
| 2016 | [Eric-Carlton/PokemonGoReader#7](https://github.com/Eric-Carlton/PokemonGoReader/pull/7) | Added Dockerfile and fixed https://github.com/Eric-Carlton/PokemonGoReader/issues/6 | 🟣 merged |
| 2016 | [michaelbromley/ngx-pagination#36](https://github.com/michaelbromley/ngx-pagination/pull/36) | Fix https://github.com/michaelbromley/ng2-pagination/issues/35 | 🟣 merged |
| 2015 | [atesgoral/hrm-solutions#152](https://github.com/atesgoral/hrm-solutions/pull/152) | Year 19: 10/107 | 🟣 merged |
| 2015 | [tidev/titanium-sdk#6948](https://github.com/tidev/titanium-sdk/pull/6948) | Android: Removed unnecessary cast in onPageFinished of TiWebViewClient | ⚪ closed |
| 2015 | [viezel/NappJockey#9](https://github.com/viezel/NappJockey/pull/9) | Fix https://github.com/viezel/NappJockey/issues/8 | 🟣 merged |
| 2015 | [facebook-csharp-sdk/http-helper#22](https://github.com/facebook-csharp-sdk/http-helper/pull/22) | Fixed: HttpHelper.UrlEncode didn't encode long strings. | 🟣 merged |
| 2015 | [facebook-csharp-sdk/facebook-csharp-sdk#327](https://github.com/facebook-csharp-sdk/facebook-csharp-sdk/pull/327) | Fixed: HttpHelper.UrlEncode didn't encode long strings. | 🟣 merged |

</details>

## 🏢 codecentric

**89 commits** · **2 PRs** (2 merged) · **11 issues** · **3 repositories** · active **2020 – 2026**

| Repository | Role | Commits | PRs | Issues | Description |
|---|---|:-:|:-:|:-:|---|
| [Single Page Application Server](https://github.com/codecentric/single-page-application-server) | Creator & maintainer | 72 | 1 | 11 | Hardened base image and Helm chart for serving SPAs |
| [Microsoft Entra ID Playground](https://github.com/codecentric/microsoft-entra-id-playground) | Author | 16 | – | – | Demo of service-to-service auth with Microsoft Entra ID |
| [codecentric Helm Charts](https://github.com/codecentric/helm-charts) | Contributor | 1 | 1 | – | `keycloakx` chart fix |

**Single Page Application Server: notable work**
- Runtime configuration for SPAs (`window.spaConfig`, `/config/default.yaml`) and correct caching of hashed and chunked resources
- Content Security Policy handling (automatic WebSocket `connect-src`), source maps disabled by default, TLS hardening
- Supply chain security: cosign-signed images, SBOM and provenance attestations
- Kubernetes-ready: official Helm chart ([#14](https://github.com/codecentric/single-page-application-server/pull/14)), read-only root filesystem, numeric non-root user, `nginx-unprivileged` base image
- Automated image rebuilds on new nginx releases, plus examples for Angular, React and Parcel

Related: generic database configuration for the `keycloakx` chart ([#1](https://github.com/thomasdarimont/helm-charts/pull/1) in Thomas Darimont's Helm charts), the upstream of codecentric's Keycloak.X chart.

## 🛠️ Own Projects

**1,000+ commits** · **16 public repositories**

| Project | Language | Description |
|---|---|---|
| [git-semver](https://github.com/PSanetra/git-semver) | Go | CLI that calculates semantic versions from git history and tags ([listed on conventionalcommits.org](https://www.conventionalcommits.org/en/about/)) |
| [kfee](https://github.com/PSanetra/kfee) | Go | Kafka TUI client, a feature fork of [ktea](https://github.com/jonas-grgt/ktea). Adds Avro and schemaless Protobuf decoding, jq transformations, a live record preview, topic-wide search, configurable key bindings, a Confluent Cloud setup wizard and a Nix flake |
| [git-semver-actions](https://github.com/PSanetra/git-semver-actions) | Shell | GitHub Actions for git-semver |
| [bind-observable](https://github.com/PSanetra/bind-observable) | TypeScript | Decorator that binds class properties to observable companion properties |
| [demo-pod](https://github.com/PSanetra/demo-pod) | TypeScript | Demo service showing various aspects of Kubernetes Pods |
| [http-db](https://github.com/PSanetra/http-db) | Go | Simple key-value database |
| [entity-cache-js](https://github.com/PSanetra/entity-cache-js) | TypeScript | Manages JavaScript data in caches |

## 📅 Timeline

| Year | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| PRs | 5 | 3 | 2 | 10 | 1 | 5 | 12 | 7 | 6 | 6 | 1 | 9 |
| Issues | 1 | 4 | 3 | 3 | 6 | 18 | 12 | 29 | 38 | 14 | 7 | 2 |
