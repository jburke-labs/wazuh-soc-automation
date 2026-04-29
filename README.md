# Wazuh SOC Automation Pipeline

**Project Cerberus Homelab · SIEM-to-Response Pipeline · Active Build**

> **Status:** In progress. Wazuh is deployed and actively receiving telemetry from multiple endpoints. The promotion logic, orchestration and incident handling layers are currently being built out. This document reflects the current state and the full target architecture.

---

## Overview

This project is focused on building a practical, staged detection and response pipeline in the homelab , moving beyond basic log collection toward a structured workflow where meaningful security events are detected, promoted, orchestrated, and recorded in a way that mirrors how a real security operations environment should work.

The long-term objective is a clean pipeline where:

```
Wazuh detects
  → Promotion logic filters meaningful events
    → Shuffle orchestrates the response workflow
      → DFIR-IRIS records the incident
        → Teams / Freshdesk provide operational visibility (later phase)
```

The project is not yet complete. But the foundation is live, the architecture is defined, and the next implementation stages are clearly mapped. This document covers all of it.

---

## Why This Was Designed This Way

The most important decision made early in this project was to avoid making one tool do everything.

A common mistake in homelab SIEM builds is to connect Wazuh directly to a notification or ticketing tool and call it done. The result is alert noise , every raw event generates a ticket or a Teams message, the volume becomes unmanageable, and the whole setup gets ignored.

The architecture here is deliberately staged so that each platform owns one function well:

| Layer | Tool | Responsibility |
|---|---|---|
| Detection | Wazuh | Log ingestion, agent telemetry, rule matching, initial alerting |
| Promotion | Custom logic | Filter noise, apply thresholds, decide what is actually actionable |
| Orchestration | Shuffle | Workflow execution, runbook automation, response coordination |
| Case Handling | DFIR-IRIS | Incident records, observables, analyst workflow, investigation tracking |
| Operational Visibility | Teams / Freshdesk | Formatted alerts and ticket creation , later phase only |

This separation keeps alert fatigue low, makes each layer independently tuneable, and produces a workflow that can be explained clearly , which matters as much as whether it works.

---

## Current State

### What Is Live

- Wazuh SIEM deployed in the homelab on a dedicated Proxmox LXC
- Wazuh agents deployed to multiple endpoints , Windows and Linux
- Telemetry flow validated from endpoints into Wazuh
- FortiGate syslog ingestion configured , firewall events feeding into the SIEM
- Initial dashboard and alerting review completed
- Architecture and phased rollout plan defined

### What Is Being Built Next

- Indexed alert promotion logic , threshold-based filtering before anything goes downstream
- Shuffle deployment and webhook-driven workflow testing
- DFIR-IRIS deployment and alert-to-case ingestion validation
- First end-to-end automation test using the SSH brute-force use case
- One safe, reversible containment action via Wazuh Active Response

---

## Environment

| Component | Detail |
|---|---|
| Wazuh Host | Proxmox LXC on DEKU |
| Wazuh Version | Current stable |
| Agents Deployed | Multiple , Windows and Linux endpoints |
| FortiGate Syslog | Configured and feeding into Wazuh |
| Orchestration | Shuffle (planned , deployment in progress) |
| Case Management | DFIR-IRIS (planned , deployment in progress) |
| Future Integration | Microsoft Teams, Freshdesk (later phase) |

---

## Target Architecture , Full Pipeline

### Stage 1 , Detection (Wazuh)

Wazuh handles all log ingestion, agent telemetry, rule matching and initial alerting. It is the only tool in this stack that talks directly to the endpoints and infrastructure.

Planned log sources:

| Source | Data Type |
|---|---|
| Windows Servers | Security logs, Sysmon, PowerShell events |
| Windows Clients | Endpoint telemetry, logon events |
| Linux Servers | Auth logs, audit logs, package changes |
| FortiGate | Firewall policy, traffic, VPN, security events |
| Proxmox | Host admin events, login activity |
| AdGuard Home | DNS query visibility |
| Suricata / Zeek | Network detection and metadata (future phase) |

---

### Stage 2 , Promotion Logic

Not every Wazuh alert should go downstream. This layer exists specifically to filter noise and decide what is genuinely actionable before anything triggers a workflow or creates a case record.

The promotion logic is intended to apply:

- Threshold counts , how many times did this event occur?
- Time windows , did this happen repeatedly within a short period?
- Host criticality , does this affect a more important system?
- Source-based exclusions , is this from a known internal scanner or monitoring tool?
- Deduplication , is this the same event firing repeatedly?
- Confidence scoring , is there enough signal to justify escalating?

Only events that pass this layer move forward to Shuffle. Everything else stays in Wazuh for review.

---

### Stage 3 , Orchestration (Shuffle)

Shuffle receives promoted alerts via webhook and handles workflow execution.

Planned Shuffle responsibilities:

- Receive the promoted alert payload
- Parse and normalise the event fields
- Branch into the appropriate runbook based on event type
- Create the case record in DFIR-IRIS
- Trigger Wazuh Active Response where appropriate
- Prepare notification content for Teams or Freshdesk (later phase)

The goal is to keep all orchestration logic in one place. Scattered scripts across multiple systems make workflows hard to maintain and impossible to audit.

---

### Stage 4 , Incident Handling (DFIR-IRIS)

DFIR-IRIS is the system of record for every promoted and actioned event. The intention is to turn alerts into proper investigation records rather than letting them disappear into chat messages or notification queues.

Minimum record structure per incident:

| Field | Purpose |
|---|---|
| Title | Short description of the incident |
| Severity | Risk rating |
| Source | Detection source , Wazuh rule, event type |
| Hostname | Affected system |
| Source IP | Originating address where relevant |
| Event Summary | What happened |
| Action Taken | What was done in response |
| Next Analyst Step | What needs to happen next |
| Observables | IPs, hashes, usernames, domains associated with the event |
| Timeline | Chronological record of the investigation |

---

### Stage 5 , Controlled Response (Wazuh Active Response)

Automation in security should be cautious and reversible before it is fast and broad.

The first response action planned is a time-bound IP block for high-confidence brute-force behaviour , a safe, targeted containment action that can be rolled back easily and audited clearly.

The criteria before any Active Response fires:

- High-confidence event type , SSH brute-force is the first candidate
- Threshold exceeded , not a single failed login but repeated failures across a short window
- Source IP is external , internal addresses are excluded to avoid blocking legitimate admin activity
- Time-bound block , automatic expiry, not a permanent rule

This is intentionally narrow. Getting one safe, reversible response action working correctly is more valuable than building a broad automation that fires incorrectly and causes more problems than it solves.

---

## First Use Case , SSH Brute-Force Detection and Containment

The first end-to-end test for the pipeline is built around SSH brute-force activity. This was chosen because it is realistic, high-confidence, testable safely, and a strong first automation candidate.

**Intended flow:**

```
Linux server receives repeated SSH authentication failures from external IP
  ↓
Wazuh detects repeated failed auth events , rule fires
  ↓
Promotion logic evaluates: threshold exceeded, external source, high confidence
  ↓
Shuffle receives promoted alert via webhook
  ↓
Shuffle creates incident record in DFIR-IRIS with full event context
  ↓
Wazuh Active Response fires , temporary IP block applied on the target host
  ↓
DFIR-IRIS record updated with action taken and expiry time
  ↓
(Later) Teams receives formatted alert , Freshdesk ticket created
```

This use case is simple enough to validate the full pipeline cleanly, complex enough to prove the architecture works end to end, and safe enough that the containment action carries no real risk in a homelab environment.

---

## Phased Rollout Plan

### Phase 0 , Foundation ✅ Complete
- Wazuh deployed and operational
- Agents deployed to multiple endpoints
- Telemetry flow validated
- FortiGate syslog feeding into Wazuh
- Architecture and pipeline design defined

### Phase 1 , Indexing and Search Layer 🔄 In Progress
- Verify alert storage and searchability in OpenSearch
- Identify useful fields for promotion logic
- Confirm structured data is available for rule building

### Phase 2 , Promotion Logic 🔄 In Progress
- Define threshold and time window rules
- Build exclusion logic for internal sources
- Test event deduplication behaviour
- Validate that only meaningful events pass through

### Phase 3 , Shuffle Deployment ⏭️ Planned
- Deploy Shuffle instance
- Configure webhook intake from Wazuh
- Build first workflow for SSH brute-force use case
- Test payload parsing and normalisation
- Validate DFIR-IRIS case creation via Shuffle

### Phase 4 , DFIR-IRIS Deployment ⏭️ Planned
- Deploy DFIR-IRIS instance
- Configure Shuffle integration
- Validate alert-to-case creation
- Test observable ingestion and timeline recording

### Phase 5 , Active Response Testing ⏭️ Planned
- Configure Wazuh Active Response for SSH brute-force containment
- Test time-bound IP block in controlled lab conditions
- Validate rollback and expiry behaviour
- Document evidence of test and outcome

### Phase 6 , End-to-End Validation ⏭️ Planned
- Simulate SSH brute-force activity in a controlled context
- Confirm detection in Wazuh
- Confirm promotion logic triggers correctly
- Confirm Shuffle workflow fires
- Confirm DFIR-IRIS case record created
- Confirm containment action applied and expired cleanly
- Document full evidence trail with screenshots and notes

### Phase 7 , Corporate Integration Planning ⏭️ Future
- Teams alert integration , formatted, meaningful notifications
- Freshdesk ticket creation for IT visibility
- Documented as an operational enhancement only after the core pipeline is proven stable

---

## Technical Thinking Demonstrated

Even at this stage of the build, the work so far demonstrates several things worth noting from a technical perspective.

**Understanding the difference between raw alerting and actionable detection.** Installing a SIEM and having it generate alerts is not the same as having a detection capability. The promotion layer exists specifically to close that gap.

**Deliberate separation of duties between tooling layers.** Each tool in this stack has a defined boundary. Wazuh does not try to orchestrate. Shuffle does not try to store cases. DFIR-IRIS does not try to make firewall decisions. That separation makes the system easier to troubleshoot, easier to explain, and easier to expand.

**Cautious approach to automation.** Automating a wrong decision at machine speed is worse than not automating at all. The containment action was chosen specifically because it is reversible, time-bound, and targeted. Broader automation comes later, after the narrow case is proven.

**Auditability as a design requirement.** Every stage of the pipeline produces a record. The DFIR-IRIS case captures what happened, what was done, and what the next step is. That is what separates a security workflow from a black box.

---

## Skills Demonstrated

- Wazuh SIEM deployment and agent management
- Endpoint telemetry ingestion , Windows and Linux
- FortiGate syslog integration
- Security alert workflow design
- Detection logic and alert promotion thinking
- Orchestration architecture using Shuffle
- Incident case management design using DFIR-IRIS
- Wazuh Active Response planning and safe containment design
- Phased implementation planning for a multi-component security stack
- MITRE ATT&CK awareness , SSH brute-force maps to T1110 (Brute Force)
- Technical documentation of an in-progress security engineering project

---

## Full Documentation

The complete project writeup including full architecture context, use case design, and phase-by-phase implementation notes is available in the [Project Cerberus Notion workspace](https://dent-trampoline-c53.notion.site/Project-Cerberus-Public-Portfolio-351fe4fa7fd3816384c5d06cabbc1a9d?source=copy_link).

---

## Related Projects

- [Project Cerberus , Infrastructure Overview](https://jburke-labs.github.io/project-cerberus)
- [NGINX Proxy Manager + AdGuard + Wildcard Certificate](https://github.com/jburke-labs/nginx-proxy-wildcard-cert)
- [WireGuard VPN , Double NAT Deployment](https://github.com/jburke-labs/wireguard-vpn-deployment)
- [Snipe-IT Replatform , Docker Host Migration](https://github.com/jburke-labs/snipe-it-replatform)
