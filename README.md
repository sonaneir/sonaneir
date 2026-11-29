<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ADD8,100:1E3A8A&height=200&section=header&text=Yevhenii%20Pron&fontSize=48&fontColor=ffffff&fontAlignY=35&desc=Go%20Backend%20Developer&descSize=20&descAlignY=55" alt="Yevhenii Pron — Go Backend Developer" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=00ADD8&center=true&vCenter=true&width=640&lines=Go+Backend+Developer;REST+%C2%B7+gRPC+%C2%B7+event-driven+microservices;PostgreSQL+%C2%B7+Redis+%C2%B7+Kafka+%C2%B7+Kubernetes;Currently+building%3A+uptime+%E2%80%94+a+monitor+in+Go" alt="Typing intro" />
</p>

<p align="center">
  I build backend services in <b>Go</b>: REST and gRPC APIs, event-driven microservices,<br>
  and the boring-but-important parts around them — tests, CI/CD, metrics, traces and alerts.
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
    <td align="right"><b>Quality</b></td>
    <td><img src="https://skillicons.dev/icons?i=githubactions,git" alt="GitHub Actions, Git" height="40" /></td>
    <td><sub>testing · testify · gomock · testcontainers · golangci-lint · CI/CD</sub></td>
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

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E3A8A,100:00ADD8&height=120&section=footer" alt="" width="100%" />
</p>
