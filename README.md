# Awesome Monitoring

A curated list of amazingly awesome tools, services and other shiny things for monitoring and analyze everything.

## Servers

Complex infrastructure software

- [Zabbix](http://www.zabbix.com) - Real-time monitoring of millions of metrics collected from tens of thousands of servers, virtual machines and network devices
- [Nagios](http://www.nagios.org/) - Computer system, network and infrastructure monitoring software application.
- [check_mk](http://mathias-kettner.com/check_mk.html) - Collection of extensions for Nagios.
- [Opsview](https://www.opsview.com/products/opsview-atom) - Based on Nagios 4, Opsview Core is ideal for small IT and test environments.
- [Centreon](http://www.centreon.com) - IT infrastructure and application monitoring for service performance.
- [Naemon](http://www.naemon.org/) - Network monitoring tool based on the Nagios 4 core with performance enhancements and new features.
- [Icinga 2](https://www.icinga.com/) - A Nagios like monitoring system, rewritten and expanded.
- [openITCOCKPIT](https://openitcockpit.io/) - Powerful open-source monitoring tool built upon Naemon or Nagios, featuring seamless integration with Grafana, an array of comprehensive reports, and visualizations.
- [Sematext Cloud](https://sematext.com/) - Infrastructure and log monitoring with service and log auto-discovery.  Basic plan is free.
- [Middleware](https://middleware.io/) - Full-stack observability platform with infrastructure monitoring, Kubernetes monitoring, APM, logs, distributed tracing, real user monitoring, synthetic monitoring, and AI-assisted incident investigation.
- [Fivenines](https://fivenines.io) - Server, uptime, cron and network monitoring. One platform. 5 first monitors are free.
- [server-spy](https://lennart-rth.github.io/server-spy/) - A monitoring tool for multi-run experiments on shared servers. It tracks congestion (PSI, scheduler wait) and shows how much specific runs got slowed down by other users' jobs, helping researchers identify skewed experiment comparisons.
- [exit1.dev](https://exit1.dev) - Uptime monitoring for websites, APIs and servers over HTTP, TCP, UDP, WebSocket and ICMP, with SSL and domain expiry alerts and status pages. 50 monitors are free.
- [Opservo](https://getopservo.com) - Linux server monitoring that explains each problem in plain English and proposes the fix. Free for 2 servers.
- [Monitorable](https://monitorable.io/) - Hosted Linux server monitoring with an open-source OpenTelemetry agent. Host and Docker metrics, systemd services and SMART disk health, with built-in alerting. Free for up to 3 servers.
- [Nizlo](https://nizlo.com) - Windows-first remote monitoring and management for MSPs and IT teams, with endpoint health, inventory, alerting, patching, scripting, and remote support.

Dashboards

- [Grafana](https://grafana.com) - The first really good dashboard for displaying metrics.
- [Dash](https://github.com/afaqurk/linux-dash) - A low-overhead monitoring web dashboard for a GNU/Linux machine.
- [Munin](http://munin-monitoring.org/) - Networked resource monitoring tool.
- [Adagios](http://adagios.org/) - Web based Nagios configuration interface.
- [Thruk](http://www.thruk.org/) - Multibackend monitoring web interface with support for Naemon, Nagios, and Icinga.
- [Uchiwa](https://uchiwa.io) - Simple dashboard for the Sensu monitoring framework.
- [Monit](http://mmonit.com/monit/#home) - Small Open Source utility for managing and monitoring Unix systems.
- [Netdata](https://www.netdata.cloud/agent/) - Troubleshoot slowdowns and anomalies in your infrastructure with thousands of metrics, interactive visualizations, and insightful health alarms.
- [HomeLab Monitor](https://github.com/SikamikanikoBG/homelab-monitor) - Self-hosted homelab dashboard in a single Docker container - per-container GPU/VRAM attribution, Docker health, systemd service status, and host vitals across multiple machines over SSH.
- [KubeStellar Console](https://github.com/kubestellar/console) - Multi-cluster Kubernetes monitoring dashboard with AI-powered operations and real-time observability across edge and cloud clusters.
- [Kula](https://github.com/c0m4r/kula) - Lightweight, self-contained Linux server monitoring tool
- [StatLite](https://github.com/PVRLabs/statlite) - Lightweight self-hosted metrics dashboard for Spring Boot Actuator and StatLite-compatible JSON metrics endpoints, with SQLite storage and no Prometheus or Grafana required.
- [dpad](https://github.com/spar/dpad) - Terminal UI and docker CLI companion for watching containers: per-second CPU, memory, network and disk rates with sparklines, Compose project rollups, multi-container logs and a live Docker events timeline.

Uptime and Synthetic Monitoring

External checks that request your endpoints from outside your own infrastructure

- [Beamfar](https://beamfar.com) - EU-hosted website uptime, SSL, DNS, SEO-risk and external security monitoring with two-region confirmation, multi-step HTTP checks, public status pages and a hosted MCP server. Permanent Free tier.
- [Better Stack](https://betterstack.com/uptime) - Uptime monitoring bundled with log management and incident response, with on-call scheduling.
- [Checkmate](https://github.com/bluewave-labs/checkmate) - Open-source, self-hosted uptime and infrastructure monitoring with status pages, incident tracking and alerting (formerly BlueWave Uptime).
- [Freshping](https://www.freshworks.com/website-monitoring) - Free for 50 monitors, checked every 1 minutes, supports websocket monitoring
- [MCP Canary](https://mcpcanary.com) - Synthetic monitoring for remote MCP servers: calls a real tool on a schedule, asserts on the JSON result, flags tool contract changes, and alerts by email or webhook. Set up from a CLI.
- [Monitive](http://monitive.com) - Free for 1 service, checked every 10 minutes with unlimited email & twitter alerts
- [Oack](https://oack.io) - HTTP monitoring with TCP kernel telemetry, 6-phase latency breakdown, Server-Timing header capture, Cloudflare CDN enrichment, and built-in incident management with on-call scheduling.
- [Checkly](https://www.checklyhq.com/) - Code-first synthetic monitoring for modern DevOps. Monitor your APIs and apps at a fraction of the price of legacy providers. Powered by a Monitoring as Code workflow and Playwright.
- [Cronitor](https://cronitor.io) - Cron job and heartbeat monitoring alongside uptime checks, with schedule-aware alerting.
- [Pingdom](https://www.pingdom.com) - Synthetic and real user monitoring with transaction checks from 100+ probe locations.
- [Pulsetic](https://pulsetic.com) - Uptime monitoring and status pages, checks run from 15 global locations.
- [Safeship](https://safeship.app) - Endpoint monitoring that validates the JSON body against a schema rather than only the status code, billed per check performed. Configurable from an AI editor over MCP.
- [Status Harbor](https://www.statusharbor.io) - Uptime checks (HTTP, TCP, UDP, SSL, DNS) plus host and Kubernetes cluster metrics from a single agent; monitors services behind the firewall over outbound HTTPS with no VPN or inbound ports. Free tier.
- [StatusCake](https://www.statuscake.com) - Uptime, page speed, server and SSL monitoring with Lighthouse data on standard plans.
- [Uptime.com](https://uptime.com) - 30+ check types including transaction monitoring and private location probes, with SLA reporting.
- [UptimeRobot](https://uptimerobot.com) - Free for 50 monitors, checked every 5 minutes
- [UpTime.onl](https://uptime.onl) - Free for 10 URLs, checked every 5 minutes
- [UpTime360](https://uptime360.net) - checked every 5 minutes. Monitor server, website, blacklist, custom services and publish status pages
                                       Get notified instantly on popular notification channels like - Slack, Twitter, Email, SMS (Twillo) and Pushover
- [Kapient](https://kapient.com) - Website monitoring for small businesses covering uptime, SSL, DNS, email deliverability, security, SEO, ADA compliance, and Google Business Profile, with AI-generated fix instructions tailored to your tech stack.
- [elmah.io](https://elmah.io/features/uptime-monitoring/) - Uptime monitoring combined with application error logging
- [StatusList.app](https://statuslist.app) - Uptime monitoring with debug details and hosted status page in one dashboard
- [ePulz.io](https://epulz.io) - EU-hosted, GDPR-friendly uptime monitoring with public status pages, SSL and domain expiry, heartbeats, visual checks and alerts via email/Telegram/Slack/MS Teams. 14 languages.
- [Sematext Synthetics](https://sematext.com/synthetic-monitoring) - Website uptime, API, and SSL certificate monitoring.  Includes status pages and scriptable multi-page user transaction monitoring, etc.
- [Tianji](https://github.com/msgbyte/tianji) - All-in-One Insight Hub
- [site-care-check](https://github.com/digital-ayns-de/site-care-check) - Free MIT bash script that generates a monthly website maintenance report (HTTP status, response time, SSL expiry) in Markdown or JSON.
- [SSL Certificate Monitor](https://github.com/brancogao/ssl-certificate-monitor) - Open-source SSL/TLS certificate expiry monitoring tool with web UI and REST API. Checks certificate validity and days until expiration.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) - An easy-to-use self-hosted monitoring tool.
- [Phare](https://phare.io/products/uptime) - Free 100k monitoring events per months, 30s intervals, unlimited users, incident management, and sleek status pages.
- [Oh Dear](https://ohdear.app) - Monitoring for uptime, performance, SSL certificates, broken links, and DNS, with hosted status pages
- [DevHelm](https://devhelm.io) - Developer-first uptime monitoring (HTTP, DNS, TCP, ICMP, heartbeat) with dependency intelligence for 80+ providers, hosted status pages, and config-as-code. Free tier: 50 monitors.
- [Waitcher](https://waitcher.dev) - Website, API, certificate and heartbeat checks on a schedule, plus API and browser tests from your repository run as monitors with screenshots, traces and logs. Free plan available.
- [Uptimeify.io](https://uptimeify.io) - Reliable and simple website and API monitoring with instant alerts and status pages.
- [VisualSentinel](https://visualsentinel.com) - Website monitoring with uptime, visual change detection (screenshot diff of the live site), SSL, DNS, performance, and content checks. Paid plans from $15/month with a 7-day trial, checks from EU and US. Alerts via Slack, Discord, WhatsApp, Telegram, PagerDuty and webhooks.
- [Crontiq](https://crontiq.io) - Free cron job monitoring with automatic JSON metric extraction and zero-config anomaly detection. 20 monitors free forever.
- [Spork](https://sporkops.com) - Uptime monitoring with built-in status pages, CLI, and Terraform provider. Multi-region consensus checks from $4/mo.
- [FlareWarden](https://flarewarden.com) — Uptime, content, dependency, and SSL monitoring with multi-region verification and status pages. Free plan includes 15 monitors, 5-minute checks, and 90 days of history.
- [Hyperping](https://hyperping.com) - Uptime, API, cron, and server monitoring from 18 locations, with Playwright browser checks, on-call scheduling, and hosted status pages.
- [UpWatchr](https://upwatchr.io) - Free native Windows desktop app for uptime monitoring of websites and services. Local-first: checks run from your own machine, no cloud and no account.
- [sunwatch](https://sunwatch.sunfamily.xyz) - Crypto-paid uptime monitoring for side projects. Pay per monitor with USDC on Base; webhook alerts on down/up state changes.
- [Drumbeats](https://drumbeats.io) - Cron, heartbeat, and uptime monitoring with incident management and status pages. Free for up to 50 monitors, 200K Beats/mo, 1-minute checks, no credit card. One curl ping to instrument a job, no agent or SDK.
- [TestCLIX](https://testclix.com) - No-code synthetic monitoring: record and replay browser scenarios, with uptime checks and Core Web Vitals tracking. Alerts via Slack, Telegram, and Jira. Free tier for 5 projects with daily monitoring.
- [Checkmeup](https://checkmeup.net) - Cron, uptime, SSL, domain expiry, TCP port and DNS record monitoring with alerts via email, Telegram, Slack, webhooks and SMS, and client-facing status pages for freelancers and agencies. Free for 10 monitors, no card.
- [Superhighway](https://superhighway.walls.sh) - Web API whose `/scrape` endpoint turns any URL into clean Markdown, useful for building your own content/page-change monitoring (e.g. competitor pricing, changelogs, pages without an RSS feed). See the [change-detection tutorial](https://superhighway.walls.sh/guides/web-change-detection-agent): scrape, SHA-256 hash comparison, LLM-summarize what changed, and schedule with cron or GitHub Actions. Free API key or pay-per-call.
- [CronAlive](https://cronalive.com) - Heartbeat monitoring for cron jobs and scheduled tasks, plus HTTP uptime checks confirmed from a second region and TLS expiry warnings in the same dashboard. A Laravel package creates checks from the scheduler. Free for 10 checks, no credit card.
- [Merlonix](https://merlonix.com) - Uptime, DNS, and SSL/TLS certificate-expiry monitoring with alerts, plus AI-agent-readiness and MCP-server health checks. Free tier and free public tools (SSL check, domain health, agent-readiness scan), no credit card.
- [Watchgoose](https://watchgoose.com) - Heartbeat monitoring and status pages for cron jobs, backups, Kubernetes jobs and scheduled tasks. Jobs ping a URL or send an email when they run; alerts fire when a run is late or reports failure. Supports cron and systemd OnCalendar schedules. Free plan available. Open Source support program for qualifying OS projects.
- [Nightlamp Health Recipes](https://github.com/ryabinski-labs/nightlamp-health-recipes) - Open-source health-check recipes for no-code and AI-built apps: copyable monitor definitions, diagnostic checklists, and incident runbooks (Stripe webhooks, magic-link emails, cron jobs, SSL). By Nightlamp — monitoring for no-code apps (nightlamp.app).
- [SolidPing](https://github.com/fclairamb/solidping) - Open-source, self-hosted uptime monitoring in a single Go binary: HTTP, TCP, DNS, SSL, ICMP and browser checks, multi-region workers, status pages and on-call escalation. Free hosted tier at [solidping.io](https://www.solidping.io).
- [Tá Rodando](https://tarodando.com.br) - HTTP uptime monitoring with a public status page and incidents, in Portuguese. Alerts by email, Telegram, web push and Slack/Discord/Google Chat webhooks, and a remote MCP server for AI agents. Free for 10 monitors, checked every 5 minutes, no credit card.
- [gha-deadman](https://github.com/GeiserX/gha-deadman) - Dead-man's switch that runs on free GitHub Actions: probes a URL on a schedule from GitHub-hosted runners and sends a Telegram alert when it goes down, hourly while it stays down, and on recovery.
- [Relvato](https://www.relvato.com) - Real-browser website monitoring: uptime from two regions, SSL and domain expiry, checkout and login flows, security, lab and real-visitor Core Web Vitals, SEO and visual changes. Monitors run again after WordPress/WooCommerce updates and GitHub deploys. Free plan: 1 site, 100 runs/month.
- [RivalSweep](https://rivalsweep.com) - Monitors competitors' public pricing, changelog and product pages, diffs each change and keeps the before/after text as evidence.
- [CheckoutAlarm](https://checkoutalarm.com/) - Page checks plus Stripe health for small web apps: emails you when Stripe webhook events go undelivered, an endpoint is disabled, or sales stall, using a read-only restricted key. Free for 1 site checked daily; Pro $19/mo for 3 sites checked hourly.
- [moon](https://github.com/yasaricli/moon) - Self-hosted website and API uptime monitor with a live dashboard, per-check DNS/TCP/TLS/server timing, SSL expiry tracking and a public status page.
- [Seitendiff Watcher](https://github.com/peppe1337/seitendiff) - GitHub Actions template that watches a CSS-selected fragment of a public page and opens an issue in a repository you own when that fragment changes. Runs entirely on GitHub Actions; no server and no account elsewhere. MIT.
- [AnalyticsProof](https://analyticsproof.com) - Synthetic monitoring for analytics tracking: replays recorded journeys (e.g. product, cart, checkout) and alerts when a step's dataLayer event or GA4 hit changes; also checks tracking before cookie consent. Free for 1 website checked every 2 weeks; daily checks and Slack alerts from €49/mo.
- [Upcheck](https://upcheck.so) - Website monitoring that checks uptime over HTTPS every 5 minutes (an outage is confirmed by a second probe before alerting), SSL certificates twice a day, DNS record changes every 6 hours and domain expiry daily over RDAP, with optional keyword, page change and TCP port checks. Alerts by email, Slack, Discord, Microsoft Teams or webhook; REST API and a hosted MCP server. $10/month plus $1 per site.
- [Connecty](https://connecty.nl/en) - Ask your AI how your websites are doing: daily checks for up to 5 sites, plus a free status page.
- [ZoneBI](https://zonebi.com/en/?src=awesomemonitoring-en-01) - External monitoring for domain expiry, DNS, SSL certificates, uptime, SPF/DKIM/DMARC and Spamhaus blocklists, with status pages. Free for 3 domains.
- [SiteWatcher](https://github.com/NikKurkov/sitewatcher) - Self-hosted website monitoring with uptime, TLS certificate and domain expiry checks, public status pages, and alerts.
- [12happy](https://www.12hpy.com/?utm_source=awesome-monitoring&utm_medium=list&utm_campaign=listings-2026-11) - Free for 50 monitors, checked every 5 minutes. HTTP, keyword, ping and TCP checks, each failure confirmed from a second location before alerting, with status pages and alerts by email, Slack, Telegram and push (SMS and webhooks on paid plans).
- [Supadomain](https://github.com/halitsever/supadomain) - Self-hosted domain expiry monitor that reads expiration dates over RDAP, checks them hourly and sends Slack alerts before a domain expires.

## Cron and Workflow Monitoring

Checks based on receipts sent by scheduled jobs and workflows

- [Keptick](https://keptick.aifirm.app/?utm_source=github&utm_medium=directory&utm_campaign=e08_awesome_monitoring) - Detects missing runs, reported failures, and output counts below a configured minimum. One free monitor with up to 500 outcome receipts per day; optional email alerts.
- [SilenceWatch](https://silencewatch.com) - Heartbeat monitoring for cron jobs and scheduled tasks, alerts when a job stops running ([source](https://github.com/liliang-dev/SilenceWatch)).
- [cronpulse-lite](https://github.com/alessio1999xx-debug/cronpulse-lite) - Open-source single-file Python wrapper for cron jobs: records exit code, duration and output, kills hung jobs after a timeout, and alerts Slack, Discord or any webhook on failure. No dependencies.
- [Pingtastic](https://www.pingtastic.net) - Heartbeat monitoring for cron jobs and scheduled tasks plus active HTTP uptime checks, with Slack, Discord and webhook alerts and white-label client portals. From $5/mo.

## APM
*Application Performance monitoring*

- [NewRelic](https://newrelic.com) - Complex service for both application and infrastructure monitoring
- [Last9](https://last9.io/) - OpenTelemetry-native observability platform for APM, metrics, logs, and traces, built to handle high-cardinality data at scale.
- [Uptrace](https://uptrace.dev) - OpenTelemetry-native APM. 
- [DataDog](https://www.datadoghq.com) - Complex service for both application and infrastructure monitoring
- [OverOps](https://www.overops.com) - OverOps provides Automated Root Cause (ARC) analysis to reduce the time to identify and fix critical production application errors.
- [AppSignal](https://appsignal.com) - Catch errors, track performance, monitor hosts, detect anomalies — all in one tool.
- [BitDive](https://bitdive.io/) - APM for Java/Kotlin with distributed tracing, method-level profiling, and performance metrics.
- [Middleware](https://middleware.io) - Middleware's APM helps you troubleshoot issues in real-time, optimize performance, improve user experience, and reduce downtime.
- [PerfScope](https://github.com/sattyamjjain/perfscope) - Advanced Python performance profiler with decorator-based setup, call tree visualization, memory tracking, and multi-format report export.
- [Muscula](https://muscula.com/) - Lightweight application monitoring platform for developers with AI-native error reporting and debugging.
- [groundcover](https://www.groundcover.com/) - eBPF-based observability platform for Kubernetes with logs, metrics, traces, and APM; deployed inside the user's own cloud (BYOC).
- [CoreDash](https://coredash.app) - Real user monitoring for Core Web Vitals (LCP, INP, CLS, TTFB, FCP) with element level attribution, request waterfalls, LoAF data, and a built in MCP server so AI agents can query live performance data. EU hosted, GDPR compliant.

## Web Analytics

- [Matomo](https://matomo.org/) - Take back control with Matomo – a powerful web analytics platform that gives you 100% data ownership.
- [Heap Analytics](https://heap.io/) - Easy event tracking without coding
- [Screpy](https://screpy.com) - Screpy is a web analyzer and monitoring tool. Its powered by Google Lighthouse.
- [PageGuard](https://pageguard.org) - Free all-in-one website health scanner powered by Lighthouse. Monitors performance, SEO, accessibility, and best practices with AI-generated action plans and a free REST API.
- [Shynet](https://github.com/milesmcc/shynet) - Modern, privacy-friendly, and cookie-free web analytics.
- [Tianji](https://github.com/msgbyte/tianji) - All-in-One Insight Hub
- [Betterloop](https://betterloopai.com) - One script tag that records rage clicks, dead clicks and JS errors and ranks what to fix first, plus a free speed, SEO and security check for any URL.

## API Status Aggregation

- [API Status Check](https://apistatuscheck.com) - Real-time status dashboard aggregating 285 third-party API status pages across 29 categories, including AI platforms (OpenAI, Anthropic), cloud providers (AWS, Vercel), payments (Stripe, PayPal), and developer tools (GitHub, Supabase). Includes embeddable status badges.
- [DownStatus](https://isitdownstatus.com) - Free JSON API providing real-time status for GitHub, AWS, Discord, Cloudflare, Stripe, and 90+ popular services.
- [IncidentHub](https://incidenthub.cloud) - Status page aggregator for monitoring SaaS and cloud providers.
- [OpenChainBench](https://openchainbench.com) - Open live benchmarks of blockchain infrastructure APIs and RPC providers (latency p50/p90/p99, success rate, multi-region), built on a public Prometheus; all data CC-BY-4.0.
- [OutageDeck](https://outagedeck.com/?utm_source=github&utm_medium=awesome_list&utm_campaign=awesome_monitoring) - Normalized vendor-published status for cloud and SaaS providers, with a keyless REST API, MCP server, alerts, CLI, Home Assistant integration, and Prometheus/Grafana tooling.
- [Some Systems Operational](https://github.com/thumsl/somesystemsoperational) - Open source status page for the whole internet: aggregates the official status pages of 250+ services, with 90-day incident history and a keyless JSON API.
- [StatusGator](https://statusgator.com) - Cloud service monitoring, aggregating status pages of cloud services into a single dashboard.
- [Voidly Check](https://github.com/voidly-ai/voidly-check-action) - GitHub Action that verifies your services aren't blocked in target countries (Iran, China, Russia, etc.) using real OONI measurements. Backed by `api.voidly.ai` (19.6M samples).
- [ClaudeDown](https://claudedown.com) - Real-time Claude AI complaint tracker using Twitter/X sentiment data to detect outages before official status pages.
- [Datvero Automation Status](https://datvero.com/automation-status/) - Zapier and Make official status feeds republished with observation timestamps, plus a log of recent incidents and a machine-readable data.json, updated about every 15 minutes.

- [NextReset](https://nextreset.ai/) - AI-focused status resource with source-linked OpenAI and Anthropic incidents plus Codex reset history.


## API Analytics

- [Apitally](https://apitally.io) - Analytics, request logging and monitoring for REST APIs with a focus on simplicity and data privacy.
- [BurnRate](https://getburnrate.io) - AI coding cost analytics CLI that tracks usage and spend across Claude Code, Cursor, Copilot, Windsurf, Aider, Cline, and Codex. Includes optimization rules and rate limit monitoring.
- [ReqKey](https://www.reqkey.com) - API key authentication, usage credits, rate limiting, and request analytics for REST APIs via a single verify call. SDKs for Python, Node.js, Go, Rust, PHP, .NET, and Java, with a free tier of 100,000 requests per month.
- [UsageRail](https://usagerail.com/api-analytics) - API usage analytics per customer and endpoint, with request outcomes shown next to each customer's quota and billing. One middleware for Express, Fastify, Hono, Next.js, FastAPI and Django.

## Bug Tracking

- [Honeybadger](https://www.honeybadger.io) - Monitor application errors, performance, uptime, and logs in one simple tool for developers.
- [Sentry](https://sentry.io) - Application monitoring, event logging and aggregation.
- [Bugsnag](https://bugsnag.com) - Application monitoring, event logging and aggregation.
- [Epure](https://github.com/epure-sh/epure) - Error tracking that keeps your Sentry SDK (change the DSN). Errors only, two containers with Postgres.
- [LogBrew](https://logbrew.co) - Error tracking with the logs, traces and metrics around each error in one place. Accepts OpenTelemetry data and has an MCP server so coding agents can read issues. Generous free tier, no card needed.
- [Runheed](https://runheed.com/?ref=awesome-monitoring) - Error tracking with an MCP server so coding agents can read stack traces, fix the code and resolve errors. Paid, Node and Python SDKs.
- [KittyTrace](https://kittytrace.com/) - Self-hosted error tracking compatible with the Sentry SDK, running on Cloudflare Workers and D1 or with Docker, plus a CLI for coding agents.

## Anomalies

- [Banshee](https://github.com/facesea/banshee) - Real-time anomalies(outliers) detection system for periodic metrics

## Logging

- [Brubeck](https://github.com/github/brubeck) - Statsd-compatible stats aggregator written in C
- [Denpex](https://denpex.com) - GPU log diagnostics for training and inference failures across CUDA, PyTorch, NCCL, and vLLM workloads.
- [Loggly](https://loggly.com) - Aggregate & analyze logs from any source
- [Last9](https://last9.io/) - OpenTelemetry-native observability platform with log collection, search, and analysis.
- [Logit.io](https://logit.io) - Centralise logs and metrics using the ELK Stack, Grafana & Open Distro.
- [Sematext Logs](https://sematext.com/logsene) - Log monitoring with log auto-discovery and alerting; comes with out of the box dashboards, pipelines for transforming, masking, dropping, sampling log events and more.  Basic plan is free.

## Alerting

- [Moira](https://github.com/moira-alert) - Most powerful alerting system, backed by Graphite.
- [Alerta](https://github.com/guardian/alerta) - Distributed, scaleable and flexible monitoring system.
- [Flapjack](http://flapjack.io/) - Monitoring notification routing & event processing system.
- [Seyren](https://github.com/scobal/seyren) - An alerting dashboard for Graphite.
- [Nightingale](https://github.com/ccfos/nightingale) - Self-hosted alerting engine for metrics, logs, and databases, including Prometheus, VictoriaMetrics, Elasticsearch, and ClickHouse.

## Database

Tools for databases

- [Anemometer](https://github.com/box/Anemometer) - MySQL Slow Query Monitor
- [QuerySharp](https://querysharp.com) - AI-Powered PostgreSQL performance monitoring. Slow query analysis, index recommendations, query rewriting.

Databases

- [Graphite](https://graphiteapp.org) - More, than a time series database. And so awesome using with Grafana.
- [Prometheus](https://prometheus.io) - Time series database for real-time monitoring and alerting
- [InfluxDB](https://github.com/influxdata/influxdb) - Time-series database built from the ground up to handle high write and query loads
- [Levitate](https://last9.io/levitate-tsdb) - A Managed Time Series Metrics and Events Warehouse built to handle High Cardinality data.
 
## Network
- [Kilobat CLI](https://github.com/seifip/kilobat-cli) - GPL-3.0-only macOS CLI and terminal monitor for network activity and diagnostics.
- [Nexus Shell](https://nexusshell.app/?utm_source=github&utm_medium=awesome_list&utm_campaign=awesome_monitoring) - Native macOS SSH workspace with server metrics, ping, UDP loss and jitter, TCP bandwidth, and route diagnostics.

- [Cacti](http://www.cacti.net) - Web-based network monitoring and graphing tool.
- [dish](https://github.com/thevxn/dish) -  A lightweight monitoring service that efficiently checks socket connections and can be configured remotely. 
- [NetHawk](https://github.com/Flowtriq/nethawk) - Real-time network traffic analysis TUI built in Go. Features bandwidth monitoring, protocol breakdown, top talkers, and DDoS attack detection.
- [Observium](http://www.observium.org/) - SNMP monitoring for servers and networking devices. Runs on linux.
- [Smokeping](https://oss.oetiker.ch/smokeping/) - SmokePing is a deluxe latency measurement tool.
- [LibreNMS](https://github.com/librenms/librenms/) - Fork of Observium.
- [Fluere](https://github.com/SkuldNorniern/fluere) - Versatile network interface monitoring and analysis tool, capable of capturing network packets in pcap format, NetFlow data. supports lua based plugins
- [Flowtriq](https://github.com/Flowtriq/flowtriq-pfsense-opnsense) - DDoS detection for firewalls and routers (pfSense, OPNsense, VyOS) via NetFlow/sFlow export. Detects volumetric floods, SYN floods, amplification attacks, and provides real-time alerting with automated mitigation.
- [prt](https://github.com/rekurt/prt) - Terminal network port inspector for macOS and Linux with process details, connection change tracking, and JSON/CSV export.
- [VPS Provider Network Report](https://vpshostreview.com/vps-provider-network-report) - Weekly IPv6, DNSSEC, HTTP/3 and TLS readings for the websites of VPS hosting providers.
- [DNS Notify](https://dnsnotify.com/) - Hosted DNS record and nameserver change monitoring, with SSL certificate and domain expiry alerts. Records before-and-after values without DNS-provider credentials; paid service with a seven-day trial.
- [Whilo Trace](https://github.com/Whilo-Labs/whilo-trace) - Desktop network path monitor: per-hop packet loss and latency for several hosts at once, a timeline from 5 minutes to 24 hours, local history and a report for the ISP.

## Related

- [Awesome Performance Engineering](https://github.com/be-next/awesome-performance-engineering) - Observability and performance testing tools for performance engineering.
- [UptimeCompare](https://uptimecompare.com) - Price comparison of 26 uptime monitoring tools: entry price, monitors included, cost per monitor and check interval, quoted from each vendor's page.

# License

[![CC4](https://i.creativecommons.org/l/by/4.0/88x31.png)](http://creativecommons.org/licenses/by/4.0/)
