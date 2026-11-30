<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img src="assets/header-dark.svg" alt="Yevhenii Pron — Go backend developer, AI-assisted engineering. Currently building uptime, a self-hosted monitor in Go." width="100%">
  </picture>
</p>

<p align="center">
  I build backend services in <b>Go</b>: REST and gRPC APIs, event-driven microservices,<br>
  and the boring-but-important parts around them — tests, CI/CD, metrics, traces and alerts.<br>
  I work with AI agents every day and build LLM features the engineering way: contracts, evals, guardrails.
</p>

<h2 align="center">🔭 Currently building</h2>

<h3 align="center"><code>uptime</code> — a self-hosted uptime monitor in Go</h3>

<p align="center">
  Checks websites and APIs (HTTP, TCP, DNS, TLS expiry) on a schedule, opens incidents,<br>
  alerts to Telegram and Slack, and serves a public status page. One static binary for a home server —<br>
  distributed workers across regions when you need more. Open source, first release in progress.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/uptime-architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/uptime-architecture-light.svg">
    <img src="assets/uptime-architecture-dark.svg" alt="uptime architecture: REST API, scheduler, worker pool and notifier in one Go binary; checks HTTP, TCP, DNS and TLS targets; stores results in PostgreSQL; exposes metrics to Prometheus and Grafana; sends alerts to Telegram and Slack" width="100%">
  </picture>
</p>

<div align="center">
<table>
  <tr>
    <th align="left">Milestone</th>
    <th align="left">Scope</th>
  </tr>
  <tr>
    <td>⏳ <b>v0.1</b></td>
    <td>HTTP / TCP / DNS / TLS checks · min-heap scheduler · worker pool · incidents · Telegram alerts</td>
  </tr>
  <tr>
    <td>⬜ <b>v0.2</b></td>
    <td>REST API + OpenAPI · monitors as YAML + CLI · public status page</td>
  </tr>
  <tr>
    <td>⬜ <b>v0.3</b></td>
    <td>Prometheus metrics · Grafana dashboard · OpenTelemetry · releases with goreleaser</td>
  </tr>
  <tr>
    <td>⬜ <b>v1.0</b></td>
    <td>distributed workers across regions on NATS JetStream · Helm chart · Terraform module</td>
  </tr>
</table>
</div>

<p align="center">
  <sub>Workflow: GitHub Issues → small PRs → CI (golangci-lint, <code>go test -race</code>, integration tests) → staging → SemVer releases</sub>
</p>

<h2 align="center">🛠️ Stack</h2>

<div align="center">
<table>
  <tr>
    <td align="right"><b>Language</b></td>
    <td><img src="https://skillicons.dev/icons?i=go" alt="Go" height="40" /></td>
    <td><sub>goroutines · channels · <code>context</code> · generics · <code>net/http</code></sub></td>
  </tr>
  <tr>
    <td align="right"><b>Data</b></td>
    <td><img src="https://skillicons.dev/icons?i=postgres,redis,mongodb" alt="PostgreSQL, Redis, MongoDB" height="40" /></td>
    <td><sub>pgx · <code>database/sql</code> · migrations · transactions & indexes</sub></td>
  </tr>
  <tr>
    <td align="right"><b>APIs</b></td>
    <td><img src="https://skillicons.dev/icons?i=graphql" alt="GraphQL" height="40" /></td>
    <td><sub>REST · gRPC + Protobuf · GraphQL · chi / gin · JWT · OIDC</sub></td>
  </tr>
  <tr>
    <td align="right"><b>Messaging</b></td>
    <td><img src="https://skillicons.dev/icons?i=kafka,rabbitmq" alt="Kafka, RabbitMQ" height="40" /></td>
    <td><sub>Kafka · RabbitMQ · NATS · idempotent consumers · DLQ</sub></td>
  </tr>
  <tr>
    <td align="right"><b>Infra</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,linux,nginx" alt="Docker, Kubernetes, AWS, Linux, nginx" height="40" /></td>
    <td><sub>Docker Compose · Kubernetes + Helm · AWS · OpenTofu · systemd</sub></td>
  </tr>
  <tr>
    <td align="right"><b>Observability</b></td>
    <td><img src="https://skillicons.dev/icons?i=prometheus,grafana" alt="Prometheus, Grafana" height="40" /></td>
    <td><sub>Prometheus · Grafana · OpenTelemetry + Jaeger · zap / slog · pprof</sub></td>
  </tr>
  <tr>
    <td align="right"><b>AI</b></td>
    <td><img src="https://skillicons.dev/icons?i=python,fastapi" alt="Python, FastAPI" height="40" /></td>
    <td><sub>LLM APIs · agents & tool use · MCP · RAG · evals · Claude Code</sub></td>
  </tr>
  <tr>
    <td align="right"><b>Quality</b></td>
    <td><img src="https://skillicons.dev/icons?i=githubactions,git" alt="GitHub Actions, Git" height="40" /></td>
    <td><sub>testing · testify · gomock · testcontainers · golangci-lint · CI/CD</sub></td>
  </tr>
</table>
</div>

<h2 align="center">🤖 AI engineering</h2>

<div align="center">
<table>
  <tr>
    <th align="center">Building with LLMs</th>
    <th align="center">Engineering with AI agents</th>
  </tr>
  <tr>
    <td valign="top"><sub>
      • LLM APIs: structured output, streaming, tool use<br>
      • agents: tool loops, planning, traces<br>
      • RAG: chunking, embeddings, hybrid search<br>
      • MCP servers & tools, Claude Code skills<br>
      • evals: golden sets, LLM-as-judge, pass@k<br>
      • security: prompt injection, least privilege, rate limits<br>
      • responsible release: risk register, bias tests, privacy
    </sub></td>
    <td valign="top"><sub>
      • coding agents (Claude Code) in daily work<br>
      • context engineering: CLAUDE.md, rules, memory<br>
      • spec-driven development: OpenAPI as the contract<br>
      • tests first — the spec the agent must pass<br>
      • agent PRs go through the same CI and review<br>
      • frontends generated from API contracts<br>
      • model selection by task, cost and latency
    </sub></td>
  </tr>
</table>
</div>

<h2 align="center">🗺️ Next up</h2>

<div align="center">
<table>
  <tr>
    <th align="center">📅 Booking platform</th>
    <th align="center">📈 Paper trading</th>
    <th align="center">📊 Web analytics</th>
  </tr>
  <tr>
    <td align="center" valign="top"><sub>SaaS · REST + GraphQL<br>Clean Architecture · DDD<br>PostgreSQL · RabbitMQ · AWS</sub></td>
    <td align="center" valign="top"><sub>fintech · microservices<br>gRPC · Kafka · sagas<br>order matching · Kubernetes</sub></td>
    <td align="center" valign="top"><sub>high-load ingest<br>Kafka → ClickHouse<br>privacy-first analytics</sub></td>
  </tr>
</table>
</div>

