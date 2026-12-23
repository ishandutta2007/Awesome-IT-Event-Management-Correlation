# Awesome-IT-Event-Management-Correlation

# Awesome-IT-Event-Management-Correlation

# Top IT Event Management & Correlation Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on AIOps Event Correlation, Alert Deduplication & Noise Suppression, Topology Root-Cause Analysis, Incident War Rooms & On-Call Escalation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Event Management & Correlation**. These systems ingest high-velocity alerts across infrastructure, APM, logs, and cloud providers—applying pattern clustering, topology dependency mapping, deduplication, alert noise suppression, AI root-cause enrichment, and automated on-call incident orchestration to turn alert storms into prioritized, actionable incidents.

**Examples** include Datadog Event Management, BigPanda, Moogsoft, PagerDuty AIOps, Rootly, Incident.io, ServiceNow Event Management, Splunk IT Service Intelligence (ITSI), Dynatrace, and Opsgenie (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source AIOps alert correlation and deduplication (`Keep`, `Alerta`, `Prometheus Alertmanager`, `Karma`, `Riemann`), AI root-cause investigation agents (`HolmesGPT`, `Aurora`, `NudgeBee`), incident response and war-room automation (`Dispatch`, `OneUptime`, `Grafana OnCall OSS`, `GoAlert`), and event-driven auto-remediation (`StackStorm`, `Robusta`, `Zabbix`) — ideal for SREs, NOC engineers, DevOps teams, and AIOps architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Event Management](https://datadoghq.com)**  
  Unified event correlation and alert aggregation engine consolidating signals across Datadog monitors, CloudWatch, Prometheus, and third-party tools into single correlated incidents.

- **[BigPanda](https://bigpanda.io)**  
  Enterprise AIOps event correlation and automation platform ingesting alerts from fragmented monitoring tools to suppress alert noise and accelerate root-cause triage.

- **[Moogsoft (Dell Technologies)](https://moogsoft.com)**  
  AI-driven observability and event correlation platform clustering anomalous alerts into unified situations with automated probable root-cause detection.

- **[PagerDuty AIOps](https://pagerduty.com)**  
  Real-time event intelligence and noise-reduction platform applying machine learning alert grouping, change correlation, and automated runbook triggers.

- **[Rootly](https://rootly.com)**  
  Modern incident management and on-call automation platform orchestrating Slack/Teams war rooms, alert grouping, automated timelines, and AI post-mortems.

- **[Incident.io](https://incident.io)**  
  Slack-native incident response and on-call platform streamlining alert correlation, escalation schedules, status updates, and automated incident workflows.

- **[ServiceNow Event Management (ITOM Health)](https://servicenow.com)**  
  Enterprise ITOM platform binding infrastructure monitoring events to CMDB service maps to pinpoint business-service impact and auto-create correlated incidents.

- **[Splunk IT Service Intelligence (ITSI)](https://splunk.com)**  
  AIOps and service monitoring solution featuring Event Analytics, adaptive thresholding, predictive health scores, and automated alert aggregation episodes.

- **[Dynatrace (Davis AI Event Correlation)](https://dynatrace.com)**  
  AI-powered event management and causal root-cause analysis engine correlating millions of infrastructure, APM, and log events using real-time Smartscape dependency topology.

- **[Opsgenie (Atlassian / Jira Service Management)](https://atlassian.com)**  
  Alerting and on-call event routing platform supporting deduplication rules, maintenance windows, escalation policies, and incident war-room coordination.

## Open-Source GitHub Projects

- **[Keep (`keephq/keep`)](https://github.com)**  
  Apache-2.0 open-source AIOps and alert correlation platform deduplicating, clustering, and enriching events across Prometheus, Datadog, Sentry, Grafana, and PagerDuty via declarative YAML workflows.

- **[Alerta (`alerta/alerta`)](https://github.com)**  
  Apache-2.0 distributed monitoring event aggregator consolidating and deduplicating alerts from Nagios, Zabbix, Prometheus, Sentry, and cloud webhooks into a unified NOC console.

- **[Prometheus Alertmanager (`prometheus/alertmanager`)](https://github.com)**  
  Apache-2.0 CNCF industry-standard alert router handling grouping, deduplication, inhibition (suppressing downstream symptoms during root-cause outages), silencing, and webhook dispatch.

- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com)**  
  MIT-licensed open-source AI troubleshooting and correlation agent investigating Prometheus alerts, Kubernetes events, and cloud logs to deliver automated root-cause analysis inside Slack and Alertmanager.

- **[Aurora (`Arvo-AI/aurora`)](https://github.com)**  
  Open-source AI-powered agentic incident management and root-cause analysis platform using LangGraph agents to correlate and investigate AWS, Azure, GCP, and Kubernetes events.

- **[Dispatch (`Netflix/dispatch`)](https://github.com)**  
  Apache-2.0 crisis and incident management orchestration framework created by Netflix automating Slack channels, Jira tickets, Google Docs, Zoom bridges, and on-call participant paging.

- **[OneUptime (`oneuptime/oneuptime`)](https://github.com)**  
  Apache-2.0 all-in-one observability, event alerting, on-call duty rotation, incident management, and public status page platform.

- **[Grafana OnCall OSS (`grafana/oncall`)](https://github.com)**  
  AGPL-3.0 developer-friendly incident response and event grouping platform supporting alert deduplication, escalation chains, Slack/Telegram/phone alerts, and mobile apps.

- **[GoAlert (`target/goalert`)](https://github.com)**  
  Apache-2.0 open-source on-call scheduling, automated escalation, and multi-channel event notification system (voice, SMS, Slack, webhooks) built in Go by Target.

- **[Karma (`prymitive/karma`)](https://github.com)**  
  Apache-2.0 alert dashboard and aggregation UI uniting multiple Prometheus Alertmanager clusters with smart label grouping, silence management, and noise filtering.

- **[StackStorm (`StackStorm/st2`)](https://github.com)**  
  Apache-2.0 event-driven automation platform wiring infrastructure monitoring events and webhooks to automated enrichment, correlation rules, and self-healing remediation workflows.

- **[Robusta (`robusta-dev/robusta`)](https://github.com)**  
  MIT-licensed Kubernetes event and alert automation engine intercepting Prometheus alerts to enrich them with pod logs/graphs and run automated remediation playbooks.

- **[Riemann (`riemann/riemann`)](https://github.com)**  
  EPL-1.0 low-latency event stream processor aggregating, correlating, and sliding-window filtering distributed system events in real time using Clojure.

- **[Zabbix (`zabbix/zabbix`)](https://github.com)**  
  GPL-2.0 enterprise infrastructure monitoring platform featuring native event correlation rules, root-cause dependency trees, anomaly detection, and automated escalations.

- **[NudgeBee (`nudgebee/nudgebee`)](https://github.com)**  
  Open-source agentic ops platform for SRE and DevOps teams automating event triage, root-cause diagnostics, and approval-gated runbooks across Kubernetes and multi-cloud stacks.

- **[Incidental (`incidentalhq/incidental`)](https://github.com)**  
  Open-source incident management and response platform built with Python and React integrating directly with Slack war rooms and event timelines.

- **[Benthos / Redpanda Connect (`redpanda-data/connect`)](https://github.com)**  
  Apache-2.0 declarative stream processor and connector bridge used to normalize, deduplicate, and route high-volume monitoring events between Kafka, NATS, webhooks, and AIOps engines.

### Additional Strong Open-Source Options

- **[Apache Kafka (`apache/kafka`)](https://github.com)** for a distributed event streaming backbone buffering and correlating high-throughput telemetry and alert streams at scale.
- **[kwatch (`abahmed/kwatch`)](https://github.com)** for a lightweight Go Kubernetes event watcher monitoring clusters for `CrashLoopBackOff` and `OOMKilled` events with instant webhook alerts.
- **[ntfy (`binwiederhier/ntfy`)](https://github.com)** and **[Gotify (`gotify/server`)](https://github.com)** for self-hosted push notification gateways delivering critical Do-Not-Disturb alert overrides to Android and iOS devices.
- **[Cabot (`arachnys/cabot`)](https://github.com)** for a self-hosted Python/Django infrastructure monitoring and telephone/SMS/Slack incident alerting service.
- **[OpenTelemetry Collector (`open-telemetry/opentelemetry-collector`)](https://github.com)** for vendor-neutral ingestion, enrichment, and routing of logs, metrics, and trace events into correlation pipelines.
