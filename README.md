<p align="center">
  <img src="assets/banner.svg" alt="Awesome IT Event Management & Correlation Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-IT-Event-Management-Correlation/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-IT-Event-Management-Correlation?style=flat-square&color=gold" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-IT-Event-Management-Correlation/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-IT-Event-Management-Correlation?style=flat-square&color=blue" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚨 Awesome-IT-Event-Management-Correlation

## ⚡ Top IT Event Management & Correlation Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on AIOps Event Correlation, Alert Deduplication & Noise Suppression, Topology Root-Cause Analysis, Incident War Rooms & On-Call Escalation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Event Management & Correlation**. These systems ingest high-velocity alerts across infrastructure, APM, logs, and cloud providers—applying pattern clustering, topology dependency mapping, deduplication, alert noise suppression, AI root-cause enrichment, and automated on-call incident orchestration to turn alert storms into prioritized, actionable incidents.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global AIOps & IT Event Management market is valued at approximately **$18.9B–$19.8B in 2026** (up from ~$15.5B in 2025, growing at ~15% CAGR). The sector is **moderately fragmented with an oligopolistic core**: the top 5 enterprise platform vendors (Datadog, Dynatrace, Cisco/Splunk, ServiceNow, and IBM) command roughly 40%–60% of enterprise spend, while a vibrant long tail of specialized SaaS startups and open-source tools competes on chat-native workflows, agentic AI root-cause analysis, and noise suppression.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Moogsoft (Dell Technologies)](https://moogsoft.com)** | AI-driven observability and event correlation platform clustering anomalous alerts into unified situations with automated probable root-cause detection. | Starts around **$833/month** (historical baseline; enterprise quotes via Dell) | **14–30 day free trial** (self-service onboarding; event/metric caps apply) | **~$205B–$221B** market cap (Dell Technologies; ~$113.5B annual revenue; acquired Moogsoft in 2023) |
| **[Datadog Event Management](https://datadoghq.com)** | Unified event correlation and alert aggregation engine consolidating signals across Datadog monitors, CloudWatch, Prometheus, and third-party tools into single correlated incidents. | **$15/host/month** (Infra Pro, annual) + **~$0.10/event** evaluated by correlation pattern | **14-day free trial** with full Event Management access (permanent Free Tier is Infra-only: max 5 hosts, 1-day retention) | **~$70B–$98B** market cap (~$3.43B–$4.28B annual/TTM revenue) |
| **[ServiceNow Event Management (ITOM Health)](https://servicenow.com)** | Enterprise ITOM platform binding infrastructure monitoring events to CMDB service maps to pinpoint business-service impact and auto-create correlated incidents. | Starts around **$10,000–$18,000+/year** (node/CI-based enterprise licensing) | **No self-service free tier or public trial**; gated behind sales-led **Proof-of-Concept (PoC)** demo environments | **~$78B–$83B** market cap (multi-billion annual subscription revenue) |
| **[Opsgenie (Atlassian / Jira Service Management)](https://atlassian.com)** | Alerting and on-call event routing platform supporting deduplication rules, maintenance windows, escalation policies, and incident war-room coordination. *(Migrating to JSM; standalone Opsgenie EOL April 5, 2027)* | **$21.50/agent/month** (JSM Standard) / **$55.28/agent/month** (JSM Premium) | **Free forever for up to 3 agents** (includes basic alerts, on-call schedules, and 1,250 automation steps/month) | **~$32B–$36B** market cap (Atlassian; $6.57B FY2026 revenue) |
| **[Splunk IT Service Intelligence (ITSI)](https://splunk.com)** | AIOps and service monitoring solution featuring Event Analytics, adaptive thresholding, predictive health scores, and automated alert aggregation episodes. | **Enterprise quote** (ingest GB/day or vCPU workload-based add-on) | **14-day Splunk Cloud free trial** or **500 MB/day** Splunk Enterprise developer tier (ITSI add-on requires sales eval key) | **$28B** acquisition by Cisco in 2024 (~$4B ARR at acquisition) |
| **[Dynatrace (Davis AI Event Correlation)](https://dynatrace.com)** | AI-powered event management and causal root-cause analysis engine correlating millions of infrastructure, APM, and log events using real-time Smartscape dependency topology. | **$0.04/host-hour** (~$29/mo/host Infra) or **$0.01/GiB-hour** (~$58/mo for 8 GiB Full-Stack) | **15-day free trial** with OneAgent + public **Dynatrace Playground** (no permanent free production tier) | **~$14.3B–$14.8B** market cap (~$2.02B annual revenue) |
| **[PagerDuty AIOps](https://pagerduty.com)** | Real-time event intelligence and noise-reduction platform applying machine learning alert grouping, change correlation, and automated runbook triggers. | **~$700–$800/month** (AIOps add-on baseline; up to 10,000 events/min/key) | **Free forever for up to 5 users** (1 schedule, 1 escalation policy, ~100 SMS/phone notifications/mo; excludes AIOps) | **~$1.15B–$1.3B** market cap (~$493M annual revenue) |
| **[BigPanda](https://bigpanda.io)** | Enterprise AIOps event correlation and automation platform ingesting alerts from fragmented monitoring tools to suppress alert noise and accelerate root-cause triage. | Starts around **$6,000/user/year** (20,000+ Universal Credits, 1–3 yr commitment) | **No self-service free tier or public trial**; gated behind sales-led **Proof-of-Value (POV)** assessment | **$1.2B** private valuation (~$67M–$80M+ est. annual revenue) |
| **[Incident.io](https://incident.io)** | Slack-native incident response and on-call platform streamlining alert correlation, escalation schedules, status updates, and automated incident workflows. | **$15/user/month** (Team, billed annually) / **$25/user/month** (Pro) | **Free forever** Basic plan (1 on-call schedule, 1 workflow, 1 custom field, 2 integrations, no API access) | **~$400M** private valuation (~$10M–$15M est. annual revenue) |
| **[Rootly](https://rootly.com)** | Modern incident management and on-call automation platform orchestrating Slack/Teams war rooms, alert grouping, automated timelines, and AI post-mortems. | **$20/user/month** (Incident Response or On-Call Essentials, billed annually) | **14-day free trial** (3,000 API req/min, 50 alerts/min; no permanent free tier) | **~$50M–$150M** private valuation (~$7.9M–$27M est. annual revenue) |

---

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub_Stars, descending)*

- **[Uptime Kuma (`louislam/uptime-kuma`)](https://github.com/louislam/uptime-kuma)** [![Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  MIT-licensed self-hosted monitoring and alerting tool supporting HTTP(s), TCP, Ping, DNS, and Docker health checks with multi-channel notifications (Slack, Discord, PagerDuty, webhooks).

- **[Netdata (`netdata/netdata`)](https://github.com/netdata/netdata)** [![Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  GPL-3.0 real-time, per-second infrastructure and application monitoring with built-in anomaly detection, machine-learning-assisted alert correlation, and zero-config dashboards.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Apache-2.0 open-source AIOps and alert correlation platform deduplicating, clustering, and enriching events across Prometheus, Datadog, Sentry, Grafana, and PagerDuty via declarative YAML workflows.

- **[Prometheus Alertmanager (`prometheus/alertmanager`)](https://github.com/prometheus/alertmanager)** [![Stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)  
  Apache-2.0 CNCF industry-standard alert router handling grouping, deduplication, inhibition (suppressing downstream symptoms during root-cause outages), silencing, and webhook dispatch.

- **[OneUptime (`oneuptime/oneuptime`)](https://github.com/oneuptime/oneuptime)** [![Stars](https://img.shields.io/github/stars/oneuptime/oneuptime?style=social&color=white)](https://github.com/oneuptime/oneuptime/stargazers)  
  Apache-2.0 all-in-one observability, event alerting, on-call duty rotation, incident management, and public status page platform.

- **[Zabbix (`zabbix/zabbix`)](https://github.com/zabbix/zabbix)** [![Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  AGPL-3.0 enterprise-grade distributed monitoring solution with built-in event correlation rules, root-cause problem suppression, and automated remediation actions.

- **[StackStorm (`StackStorm/st2`)](https://github.com/StackStorm/st2)** [![Stars](https://img.shields.io/github/stars/StackStorm/st2?style=social&color=white)](https://github.com/StackStorm/st2/stargazers)  
  Apache-2.0 event-driven automation platform wiring infrastructure monitoring events and webhooks to automated enrichment, correlation rules, and self-healing remediation workflows.

- **[Dispatch (`Netflix/dispatch`)](https://github.com/Netflix/dispatch)** [![Stars](https://img.shields.io/github/stars/Netflix/dispatch?style=social&color=white)](https://github.com/Netflix/dispatch/stargazers)  
  Apache-2.0 crisis and incident management orchestration framework created by Netflix automating Slack channels, Jira tickets, Google Docs, Zoom bridges, and on-call participant paging.

- **[Riemann (`riemann/riemann`)](https://github.com/riemann/riemann)** [![Stars](https://img.shields.io/github/stars/riemann/riemann?style=social&color=white)](https://github.com/riemann/riemann/stargazers)  
  EPL-1.0 high-throughput event stream processor written in Clojure for real-time alert aggregation, state correlation, and threshold evaluation across distributed systems.

- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com/robusta-dev/holmesgpt)** [![Stars](https://img.shields.io/github/stars/robusta-dev/holmesgpt?style=social&color=white)](https://github.com/robusta-dev/holmesgpt/stargazers)  
  MIT-licensed open-source AI troubleshooting and correlation agent investigating Prometheus alerts, Kubernetes events, and cloud logs to deliver automated root-cause analysis inside Slack and Alertmanager.

- **[Grafana OnCall OSS (`grafana/oncall`)](https://github.com/grafana/oncall)** [![Stars](https://img.shields.io/github/stars/grafana/oncall?style=social&color=white)](https://github.com/grafana/oncall/stargazers)  
  AGPL-3.0 developer-friendly incident response and event grouping platform supporting alert deduplication, escalation chains, Slack/Telegram/phone alerts, and mobile apps.

- **[Robusta (`robusta-dev/robusta`)](https://github.com/robusta-dev/robusta)** [![Stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers)  
  MIT-licensed Kubernetes observability and event-driven automation platform enriching Prometheus alerts with pod logs, resource graphs, and automated remediation playbooks.

- **[GoAlert (`target/goalert`)](https://github.com/target/goalert)** [![Stars](https://img.shields.io/github/stars/target/goalert?style=social&color=white)](https://github.com/target/goalert/stargazers)  
  Apache-2.0 open-source on-call scheduling, automated escalation, and multi-channel event notification system (voice, SMS, Slack, webhooks) built in Go by Target.

- **[Karma (`prymitive/karma`)](https://github.com/prymitive/karma)** [![Stars](https://img.shields.io/github/stars/prymitive/karma?style=social&color=white)](https://github.com/prymitive/karma/stargazers)  
  Apache-2.0 alert dashboard and aggregation UI uniting multiple Prometheus Alertmanager clusters with smart label grouping, silence management, and noise filtering.

- **[Alerta (`alerta/alerta`)](https://github.com/alerta/alerta)** [![Stars](https://img.shields.io/github/stars/alerta/alerta?style=social&color=white)](https://github.com/alerta/alerta/stargazers)  
  Apache-2.0 distributed monitoring event aggregator consolidating and deduplicating alerts from Nagios, Zabbix, Prometheus, Sentry, and cloud webhooks into a unified NOC console.

- **[Sensu Go (`sensu/sensu-go`)](https://github.com/sensu/sensu-go)** [![Stars](https://img.shields.io/github/stars/sensu/sensu-go?style=social&color=white)](https://github.com/sensu/sensu-go/stargazers)  
  MIT-licensed observability pipeline for multi-cloud monitoring, event filtering, deduplication, and automated alert routing.

- **[Aurora (`Arvo-AI/aurora`)](https://github.com/Arvo-AI/aurora)** [![Stars](https://img.shields.io/github/stars/Arvo-AI/aurora?style=social&color=white)](https://github.com/Arvo-AI/aurora/stargazers)  
  Open-source AI-powered agentic incident management and root-cause analysis platform using LangGraph agents to correlate and investigate AWS, Azure, GCP, and Kubernetes events.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IT-Event-Management-Correlation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IT-Event-Management-Correlation&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome-IT-Event-Management-Correlation**! 🙏  
If you find this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and open a PR to add or update tools
- 📢 **Share** it with your SRE, DevOps, and NOC teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-IT-Event-Management-Correlation&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-IT-Event-Management-Correlation_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-IT-Event-Management-Correlation_growth.svg">
  </picture>
</a>
