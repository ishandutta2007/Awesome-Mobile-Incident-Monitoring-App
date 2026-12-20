<p align="center">
  <img src="assets/banner.svg" alt="Awesome Mobile Incident & Monitoring Apps Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Focus-On--Call%20%26%20SRE-0EA5E9?style=flat-square" alt="Focus: On-Call & SRE" />
  <img src="https://img.shields.io/badge/Updated-December%202026-22C55E?style=flat-square" alt="Updated December 2026" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚨 Awesome-Mobile-Incident-Monitoring-App

## 📱 Top Mobile Incident & Monitoring App Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on On-Call Paging, Critical Alert Overrides, Mobile Incident Triage, Uptime Monitoring & Status Pages*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Incident & Monitoring Apps**. These tools alert on-call SREs and DevOps engineers on iOS and Android—bypassing Do Not Disturb / Silent mode for critical pages, enabling one-tap alert acknowledgment and escalation, displaying live infrastructure dashboards, and publishing real-time public status updates during outages.

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source on-call paging servers, Flutter/mobile uptime and status page companions, self-hosted push notification gateways (ntfy, Gotify), Kubernetes failure watchers, and AI-powered root-cause incident response platforms — ideal for SREs, DevOps engineers, and platform teams building self-hosted incident response stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The core **IT Incident Management & On-Call Software** market is valued at approximately **$2.5 billion in 2025–2026**, with projections reaching **$4.3 billion to $6.2+ billion** over the next decade (8%–11% CAGR). The market is **moderately concentrated at the enterprise ITSM/observability top**—led by giants like Cisco (Splunk), Atlassian, Datadog, and PagerDuty—while remaining **highly fragmented and fiercely competitive** at the modern DevOps, chat-native, and AI-powered on-call layer (e.g., incident.io, Better Stack, Grafana Cloud IRM).

## ☁️ SaaS/Hosted Platforms

Sorted by **Company Size (Revenue / Valuation)** descending:

| Product | Description | Starting Paid Tier | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Splunk Mobile & Splunk On-Call (VictorOps)](https://splunk.com)** | Mobile incident triage and observability apps delivering live Splunk dashboards, alert annotations, and on-call escalation management. | **$9–$29/user/month** (Essentials / Getting Started tiers) | **14-day free trial** (no permanent free tier) | **$63.33B** FY26 rev (Cisco, >$370B mcap) |
| **[Opsgenie Mobile (Atlassian / JSM)](https://atlassian.com)** | Mobile alerting and on-call scheduling app supporting Do Not Disturb overrides, alert routing, and incident war-room coordination *(sunsetting Apr 2027 → JSM)*. | **$9.45/user/month** (Essentials, annual; $11.55 monthly) | **Up to 5 users** forever free + unlimited free Stakeholder users | **$6.57B** FY26 rev (Atlassian, ~$35B–$45B mcap) |
| **[Atlassian Statuspage](https://atlassian.com)** | Dedicated incident communication and status page platform keeping customers updated via web, SMS, email, and webhook feeds. | **$29/month** (Hobby plan for public pages; $79/mo private) | **100 subscribers**, 2 team members, 25 components, 2 metrics (Public pages only) | **$6.57B** FY26 rev (Atlassian, ~$35B–$45B mcap) |
| **[Datadog Mobile App](https://datadoghq.com)** | Mobile observability and incident response companion featuring live dashboards, monitors, Watchdog alerts, on-call paging, and incident timelines. | **$15/host/month** (Infrastructure Pro, annual; $18 on-demand) | **Up to 5 hosts**, core dashboards, 1,000+ integrations, **1-day metric retention** | **~$4.3B–$4.4B** TTM rev (~$55B–$60B mcap) |
| **[Dynatrace Mobile App](https://dynatrace.com)** | AI-powered mobile monitoring app pushing Davis causal root-cause problem notifications, service health scores, and impact summaries. | **$0.04/host-hour** (~$29/mo infra) or **$0.01/GiB-hour** (~$58/mo full-stack) | **30-day free trial** (no permanent free tier) | **$2.02B** FY26 rev |
| **[New Relic Mobile App](https://newrelic.com)** | Mobile observability app delivering real-time anomaly alerts, APM/infrastructure health views, and distributed trace inspection. | **$0.40/GB** data ingest + **$49/user/month** (Core user) | **100 GB/month** free ingest, **1 full-platform user**, unlimited basic users, 8-day retention | **~$850M–$1B** rev (~$6.5B buyout valuation) |
| **[Grafana Mobile](https://grafana.com/docs/grafana-cloud/platform/mobile-app/)** | Official mobile companion for Grafana Cloud and Grafana IRM enabling responders to declare incidents, acknowledge alerts, and inspect dashboards. | **$19/month** (Pro platform fee, includes 3 active users + $6.50/1k active series) | **10,000 active metric series**, 50 GB logs, 50 GB traces, **14-day retention**, 3 users | **$600M+** ARR ($9B valuation) |
| **[PagerDuty Mobile](https://pagerduty.com)** | Industry-standard on-call incident management app delivering high-urgency push/SMS/voice alerts, one-tap acknowledge/resolve, and escalation overrides. | **$21/user/month** (Professional, annual; $25 monthly) | **Up to 5 users**, 1 on-call schedule, 1 escalation policy, **100 SMS/phone notifications/mo** | **$492.5M** FY26 rev (~$1.1B mcap) |
| **[Incident.io Mobile](https://incident.io)** | Modern incident response and on-call mobile app allowing engineers to acknowledge pages, update statuses, and coordinate Slack war rooms. | **$15/user/month** (Team, annual; $19 monthly) + $10–$12/user/mo on-call add-on | **1 on-call schedule**, 1 workflow, 1 public status page, 1 custom field, 2 integrations | **~$10M–$20M+** ARR ($400M valuation) |
| **[Better Stack Mobile](https://betterstack.com)** | Uptime monitoring, incident management, and log tailing mobile app offering critical push alerts, on-call schedules, and status page updates. | **$24–$29/month** (Basic / Pay-as-you-go) | **10 monitors** (3-min checks), basic on-call, 1 status page, **1 GB/mo logs** | **~$10M** est. ARR (Private) |

## 🛠️ Open-Source GitHub Projects

Sorted by **GitHub Stars** (descending):

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![GitHub stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Self-hosted, mobile-responsive monitoring tool supporting HTTP(S), TCP, Ping, DNS, Docker, and Push monitors with 90+ notification integrations and status pages.

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, per-second infrastructure and application monitoring agent with zero-configuration anomaly alerts and mobile-accessible cloud dashboards.

- **[Grafana](https://github.com/grafana/grafana)** [![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Open-source observability and data visualization platform powering unified alerting, dashboards, and mobile companion workflows.

- **[Sentry](https://github.com/getsentry/sentry)** [![GitHub stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers)  
  Open-source error tracking and performance monitoring platform with real-time mobile/web crash alerts and issue triage.

- **[ntfy](https://github.com/binwiederhier/ntfy)** [![GitHub stars](https://img.shields.io/github/stars/binwiederhier/ntfy?style=social&color=white)](https://github.com/binwiederhier/ntfy/stargazers)  
  Simple HTTP-based pub-sub notification service with native open-source Android and iOS apps delivering instant, priority-override incident alerts via curl or webhooks.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source OpenTelemetry-native APM, logs, metrics, and alerting platform with incident notification routing.

- **[Upptime](https://github.com/upptime/upptime)** [![GitHub stars](https://img.shields.io/github/stars/upptime/upptime?style=social&color=white)](https://github.com/upptime/upptime/stargazers)  
  Serverless uptime monitoring and status pages powered entirely by GitHub Actions, Issues, and Pages.

- **[Gotify](https://github.com/gotify/server)** [![GitHub stars](https://img.shields.io/github/stars/gotify/server?style=social&color=white)](https://github.com/gotify/server/stargazers)  
  Self-hosted push notification server and open-source Android client for routing real-time Prometheus, Alertmanager, and server incident alerts to mobile devices.

- **[Gatus](https://github.com/TwiN/gatus)** [![GitHub stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers)  
  Automated developer-oriented health dashboard and status page in Go with conditional alerting, incident notifications, and mobile-friendly UI.

- **[Keep](https://github.com/keephq/keep)** [![GitHub stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Open-source AIOps and alert management platform deduplicating, correlating, and enriching alerts across Datadog, Prometheus, Sentry, and PagerDuty into unified incidents.

- **[Checkmate](https://github.com/bluewave-labs/Checkmate)** [![GitHub stars](https://img.shields.io/github/stars/bluewave-labs/Checkmate?style=social&color=white)](https://github.com/bluewave-labs/Checkmate/stargazers)  
  Self-hosted open-source infrastructure, server hardware, uptime, and incident monitoring platform with real-time alerts and multi-language UI.

- **[OpenStatus](https://github.com/openstatusHQ/openstatus)** [![GitHub stars](https://img.shields.io/github/stars/openstatusHQ/openstatus?style=social&color=white)](https://github.com/openstatusHQ/openstatus/stargazers)  
  AGPL-3.0 open-source synthetic uptime monitoring, incident response, and status page platform with global checks, Terraform support, and MCP AI tools.

- **[Prometheus Alertmanager](https://github.com/prometheus/alertmanager)** [![GitHub stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)  
  Industry-standard alert router for grouping, inhibiting, silencing, and routing critical alerts to mobile push gateways like ntfy and GoAlert.

- **[OneUptime](https://github.com/OneUptime/oneuptime)** [![GitHub stars](https://img.shields.io/github/stars/OneUptime/oneuptime?style=social&color=white)](https://github.com/OneUptime/oneuptime/stargazers)  
  Complete open-source observability, uptime monitoring, on-call duty scheduling, incident management, and public status page platform.

- **[Cabot](https://github.com/arachnys/cabot)** [![GitHub stars](https://img.shields.io/github/stars/arachnys/cabot?style=social&color=white)](https://github.com/arachnys/cabot/stargazers)  
  Self-hosted Python/Django infrastructure monitoring and phone/SMS/chat on-call alerting service.

- **[Kener](https://github.com/rajnandan1/kener)** [![GitHub stars](https://img.shields.io/github/stars/rajnandan1/kener?style=social&color=white)](https://github.com/rajnandan1/kener/stargazers)  
  Modern SvelteKit and Node.js status pages with built-in uptime checks and incident timelines.

- **[Grafana OnCall OSS](https://github.com/grafana-cold-storage/oncall)** [![GitHub stars](https://img.shields.io/github/stars/grafana/oncall?style=social&color=white)](https://github.com/grafana-cold-storage/oncall/stargazers)  
  Developer-friendly open-source incident response and on-call rotation platform with native Android and iOS mobile apps, phone/SMS/Slack alerts, and automated escalations.

- **[GoAlert](https://github.com/target/goalert)** [![GitHub stars](https://img.shields.io/github/stars/target/goalert?style=social&color=white)](https://github.com/target/goalert/stargazers)  
  Open-source on-call scheduling, automated escalation, and multi-channel notification platform (voice, SMS, Slack, webhooks) with a mobile-first web UI.

- **[Karma (Alertmanager Dashboard)](https://github.com/prymitive/karma)** [![GitHub stars](https://img.shields.io/github/stars/prymitive/karma?style=social&color=white)](https://github.com/prymitive/karma/stargazers)  
  Mobile-friendly open-source alert dashboard and deduplication UI aggregating alerts across multiple Prometheus Alertmanager instances.

- **[Statping-ng](https://github.com/statping-ng/statping-ng)** [![GitHub stars](https://img.shields.io/github/stars/statping-ng/statping-ng?style=social&color=white)](https://github.com/statping-ng/statping-ng/stargazers)  
  Lightweight Go status page and uptime monitoring server paired with free iOS and Android mobile apps for instant downtime push alerts and QR pairing.

- **[kwatch](https://github.com/abahmed/kwatch)** [![GitHub stars](https://img.shields.io/github/stars/abahmed/kwatch?style=social&color=white)](https://github.com/abahmed/kwatch/stargazers)  
  Lightweight Go Kubernetes failure watcher monitoring clusters for `CrashLoopBackOff`, `OOMKilled`, and pod crashes with instant Slack/Discord/webhook incident alerts.

- **[NudgeBee](https://github.com/nudgebee/nudgebee)** [![GitHub stars](https://img.shields.io/github/stars/nudgebee/nudgebee?style=social&color=white)](https://github.com/nudgebee/nudgebee/stargazers)  
  Open-source agentic ops platform for SRE and DevOps teams automating incident investigation and approval-gated runbooks across Kubernetes and multi-cloud stacks.

- **[ScreenApp Uptime Monitor (Web + Flutter Mobile)](https://github.com/screenappai/uptime-monitor)** [![GitHub stars](https://img.shields.io/github/stars/screenappai/uptime-monitor?style=social&color=white)](https://github.com/screenappai/uptime-monitor/stargazers)  
  Open-source uptime monitoring and alerting suite featuring a Next.js dashboard, phone-call alerts, public status pages, and native iOS/Android Flutter apps.

**Frameworks for building custom systems**: Combine **Prometheus + Alertmanager** or **Uptime Kuma / OpenStatus** with **GoAlert / OneUptime** (for on-call schedules) and **ntfy / Gotify** (for native iOS/Android critical push alerts) for a complete, zero-lock-in mobile incident response stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile incident response and on-call alerting platforms must implement redundant notification channels (push, SMS, voice fallback) and adhere to SOC 2, ISO 27001, and SLA escalation policies.
- Self-hosted open-source monitoring and alerting servers should run on isolated infrastructure separate from monitored production clusters so outages do not silence critical alerts.

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Mobile-Incident-Monitoring-App&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Mobile-Incident-Monitoring-App&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-Incident-Monitoring-App&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-Incident-Monitoring-App&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Mobile-Incident-Monitoring-App**! 🙌  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools
- 📢 **Sharing** it with your SRE, DevOps, and engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for site reliability engineers (SREs), DevOps teams, on-call responders, and open-source builders.**
