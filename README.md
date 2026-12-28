# Automated Phishing Triage Pipeline (SOAR)

An end-to-end Security Orchestration, Automation, and Response (SOAR) pipeline built in **Shuffle**, integrated with **VirusTotal v3**, **AbuseIPDB v2**, and **Slack Incoming Webhooks** to automate Tier-1 phishing email triage, Indicator of Compromise (IOC) extraction, threat intelligence enrichment, and SOC analyst alerting.

## Architecture & Workflow
1. **Ingest & IOC Parsing (`Shuffle Tools`):** Ingests suspicious email payloads (headers, sender, subject, body) and automatically extracts domains, URLs, email addresses, and IPv4 indicators.
2. **Parallel Threat Intelligence Enrichment:**
  - **VirusTotal v3:** Queries extracted domains against VirusTotal's threat intelligence API.
  - **AbuseIPDB v2:** Queries extracted sender IPv4 addresses for historical abuse confidence scores and geolocation data.
3. **Automated SOC Alerting (`Slack Webhook`):** Formats extracted IOCs, enrichment verdicts, and recommended containment actions into a structured alert posted directly to `#all-soc-alerts`.

## Screenshots

### 1. Shuffle SOAR Workflow Graph
![Shuffle Workflow Architecture](assets/screenshot-1.png)

### 2. Execution Debugger & Parsed IOCs
![Shuffle Execution Output](assets/screenshot-2.png)

### 3. Automated Slack SOC Alert (`#all-soc-alerts`)
![Slack SOC Alert](assets/screenshot-3.png)

## Tech Stack
- **SOAR Engine:** Shuffle (Docker / Docker Swarm)
- **Threat Intelligence APIs:** VirusTotal API v3, AbuseIPDB API v2
- **Alerting & ChatOps:** Slack Incoming Webhooks (`POST` JSON payload)
