# Awesome-Mobile-Incident-Monitoring-App

# Top Mobile Incident & Monitoring App Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on On-Call Paging, Critical Alert Overrides, Mobile Incident Triage, Uptime Monitoring & Status Pages*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Incident & Monitoring Apps**. These tools alert on-call SREs and DevOps engineers on iOS and Android—bypassing Do Not Disturb / Silent mode for critical pages, enabling one-tap alert acknowledgment and escalation, displaying live infrastructure dashboards, and publishing real-time public status updates during outages.

**Examples** include Datadog Mobile App, PagerDuty Mobile, Opsgenie Mobile, Grafana Mobile, New Relic Mobile, Dynatrace Mobile, Incident.io Mobile, Better Stack Mobile, Splunk Mobile, and Atlassian Statuspage (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source on-call paging servers, Flutter/mobile uptime and status page companions, self-hosted push notification gateways (ntfy, Gotify), Kubernetes failure watchers, and AI-powered root-cause incident response platforms — ideal for SREs, DevOps engineers, and platform teams building self-hosted incident response stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Mobile App](https://datadoghq.com)**  
  Mobile observability and incident response companion featuring live dashboards, monitors, Watchdog alerts, on-call paging, and incident timelines on iOS and Android.

- **[PagerDuty Mobile](https://pagerduty.com)**  
  Industry-standard on-call incident management app delivering high-urgency push/SMS/voice alerts, one-tap acknowledge/resolve, and escalation overrides.

- **[Opsgenie Mobile (Atlassian / Jira Service Management)](https://atlassian.com)**  
  Mobile alerting and on-call scheduling app supporting Do Not Disturb overrides, alert routing, on-call roster swaps, and incident war-room coordination.

- **[Grafana Mobile](https://grafana.com/docs/grafana-cloud/platform/mobile-app/)**  
  Official mobile companion for Grafana Cloud and Grafana IRM enabling responders to declare incidents, acknowledge alerts, and inspect dashboards on the go.

- **[New Relic Mobile App](https://newrelic.com)**  
  Mobile observability app delivering real-time anomaly alerts, APM/infrastructure health views, and distributed trace inspection from iOS and Android.

- **[Dynatrace Mobile App](https://dynatrace.com)**  
  AI-powered mobile monitoring app pushing Davis causal root-cause problem notifications, service health scores, and impact summaries to responders.

- **[Incident.io Mobile](https://incident.io)**  
  Modern incident response and on-call mobile app allowing engineers to acknowledge pages, update incident statuses, and coordinate Slack war rooms from anywhere.

- **[Better Stack Mobile](https://betterstack.com)**  
  Uptime monitoring, incident management, and log tailing mobile app offering critical push alerts, on-call schedules, and status page updates.

- **[Splunk Mobile & Splunk On-Call (VictorOps)](https://splunk.com)**  
  Mobile incident triage and observability apps delivering live Splunk dashboards, alert annotations, and on-call escalation management.

- **[Atlassian Statuspage](https://atlassian.com)**  
  Dedicated incident communication and status page platform keeping customers and internal stakeholders updated via web, SMS, email, and webhook feeds.

## Open-Source GitHub Projects

- **[Grafana OnCall OSS](https://github.com/grafana-cold-storage/oncall)**  
  Developer-friendly open-source incident response and on-call rotation platform with native Android and iOS mobile apps, phone/SMS/Slack alerts, and automated escalations.

- **[GoAlert](https://github.com)**  
  Open-source on-call scheduling, automated escalation, and multi-channel notification platform (voice, SMS, Slack, webhooks) with a mobile-first web UI.

- **[OneUptime](https://github.com)**  
  Complete open-source observability, uptime monitoring, on-call duty scheduling, incident management, and public status page platform.

- **[OpenStatus](https://github.com/openstatusHQ/openstatus)**  
  AGPL-3.0 open-source synthetic uptime monitoring, incident response, and status page platform with global checks, Terraform support, and MCP AI tools.

- **[ScreenApp Uptime Monitor (Web + Flutter Mobile)](https://github.com/screenappai/uptime-monitor)**  
  Open-source uptime monitoring and alerting suite featuring a Next.js dashboard, phone-call alerts, public status pages, and native iOS/Android Flutter apps.

- **[Statping / Statping-ng](https://github.com/statping/statping)**  
  Lightweight Go status page and uptime monitoring server paired with free iOS and Android mobile apps for instant downtime push alerts and QR pairing.

- **[Uptime Kuma](https://github.com)**  
  Self-hosted, mobile-responsive monitoring tool supporting HTTP(S), TCP, Ping, DNS, Docker, and Push monitors with 90+ notification integrations and status pages.

- **[Gatus](https://github.com)**  
  Automated developer-oriented health dashboard and status page in Go with conditional alerting, incident notifications, and mobile-friendly UI.

- **[Checkmate](https://github.com)**  
  Self-hosted open-source infrastructure, server hardware, uptime, and incident monitoring platform with real-time alerts and multi-language UI.

- **[ntfy](https://github.com)**  
  Simple HTTP-based pub-sub notification service with native open-source Android and iOS apps delivering instant, priority-override incident alerts via curl or webhooks.

- **[Gotify](https://github.com)**  
  Self-hosted push notification server and open-source Android client for routing real-time Prometheus, Alertmanager, and server incident alerts to mobile devices.

- **[Keep](https://github.com)**  
  Open-source AIOps and alert management platform deduplicating, correlating, and enriching alerts across Datadog, Prometheus, Sentry, and PagerDuty into unified incidents.

- **[Aurora](https://github.com)**  
  Open-source AI-powered agentic incident management and root-cause analysis platform using LangGraph agents to investigate AWS, Azure, GCP, and Kubernetes outages.

- **[NudgeBee](https://github.com)**  
  Open-source agentic ops platform for SRE and DevOps teams automating incident investigation and approval-gated runbooks across Kubernetes and multi-cloud stacks.

- **[kwatch](https://github.com)**  
  Lightweight Go Kubernetes failure watcher monitoring clusters for `CrashLoopBackOff`, `OOMKilled`, and pod crashes with instant Slack/Discord/webhook incident alerts.

- **[Incidental](https://github.com)**  
  Open-source incident management and response platform built with Python and React integrating directly with Slack channels and timelines.

- **[Karma (Alertmanager Dashboard)](https://github.com)**  
  Mobile-friendly open-source alert dashboard and deduplication UI aggregating alerts across multiple Prometheus Alertmanager instances.

### Additional Strong Open-Source Options

- **[Kener](https://github.com)** for modern SvelteKit and Node.js status pages with built-in uptime checks and incident timelines.
- **[Upptime](https://github.com)** for serverless uptime monitoring and status pages powered entirely by GitHub Actions, Issues, and Pages.
- **[CABot / Cabot](https://github.com)** for self-hosted Python/Django infrastructure monitoring and phone/SMS/chat on-call alerting.
- **[Zabbix & Nagios Mobile Clients (aNag / Zabbkit)](https://github.com/topics/incident-management)** for mobile push alerting and acknowledgment over self-hosted infrastructure monitors.
- **[Prometheus Alertmanager](https://github.com)** for grouping, inhibiting, silencing, and routing critical alerts to mobile push gateways like ntfy and GoAlert.

**Frameworks for building custom systems**: Combine **Prometheus + Alertmanager** or **Uptime Kuma / OpenStatus** with **GoAlert / OneUptime** (for on-call schedules) and **ntfy / Gotify** (for native iOS/Android critical push alerts) for a complete, zero-lock-in mobile incident response stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile incident response and on-call alerting platforms must implement redundant notification channels (push, SMS, voice fallback) and adhere to SOC 2, ISO 27001, and SLA escalation policies.
- Self-hosted open-source monitoring and alerting servers should run on isolated infrastructure separate from monitored production clusters so outages do not silence critical alerts.

---

**Made for site reliability engineers (SREs), DevOps teams, on-call responders, and open-source builders.**
