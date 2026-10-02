# Trust-Governed Adaptive Multi-Agent SOC for IT Cyber Defense
## Master Project Context, System Design, Architecture, Implementation Status and Development Roadmap

This document is intended to be supplied to other AI tools for architecture review, code review, research improvement and implementation planning.

## 1. Project Identity

Project Title: Trust-Governed Adaptive Multi-Agent SOC for IT Cyber Defense
Project Type: BE Artificial Intelligence & Data Science Final Year Project
Academic Year: 2026–27
Institution: SPVP’s S.B. Patil College of Engineering, Indapur
Department: AI & DS Engineering
Group ID: 04

## 2. Executive Summary

The project proposes an IT-focused Security Operations Center that combines endpoint telemetry, local threat detection, evidence fusion, MITRE ATT&CK context, specialized multi-agent reasoning, evidence verification, trust assessment, risk assessment and deterministic response governance.

The central research principle is that AI-assisted security decisions should be evidence-supported, trust-assessed, risk-aware and governed before response actions are executed. The adaptive component extends this principle by requiring threat knowledge and candidate detection models to pass validation before becoming trusted operational knowledge or active models.

The original synopsis identifies alert overload, manual investigation, limited adaptability, unsupported AI conclusions, unreliable autonomous decisions and unsafe autonomous response as key problems. The proposed architecture addresses these through local detection, evidence correlation, specialized agents, verification, trust/risk scoring, governance, threat memory, drift detection and validation-gated learning.

## 3. Problem Statement

Traditional SOC environments depend heavily on predefined rules, individual ML models and manual investigation. This can produce large numbers of alerts and makes adaptation to changing behaviour difficult.

Multi-agent AI can automate investigation, but agents may generate unsupported conclusions, misinterpret incomplete evidence, learn from incorrect feedback or recommend unsafe actions. Therefore, the project requires a SOC in which AI reasoning is placed inside an evidence and governance pipeline rather than being allowed to directly control security response.

## 4. Goals and Objectives

Goals:
• Develop a trust-governed adaptive Multi-Agent SOC for IT cyber defense.
• Improve detection and investigation of known, anomalous and evolving threats.
• Provide evidence-supported security decision-making using specialized agents.
• Enable risk-aware and controlled response.
• Support controlled improvement using validated threat knowledge and adaptive learning.

Objectives:
• Collect and normalize heterogeneous telemetry.
• Detect suspicious activity using rules, XGBoost and Isolation Forest.
• Correlate events using an Evidence Fusion Engine.
• Add MITRE ATT&CK context.
• Verify agent conclusions against available evidence.
• Calculate trust and risk.
• Apply deterministic response governance.
• Maintain auditable decisions.
• Implement threat memory, drift detection and validation-gated adaptive learning in the later phase.

## 5. Core Research Idea

The architecture separates the security decision into multiple questions:

1. Is the behaviour suspicious? — local rules, XGBoost and Isolation Forest.
2. Do events belong to the same incident? — Evidence Fusion.
3. Does the evidence support the interpretation? — specialized agents and verification.
4. How trustworthy and risky is the incident? — Trust and Risk Engines.
5. What response is permitted? — deterministic Governance Engine.
6. Should the knowledge be remembered? — validated Threat Memory.
7. Should a new model replace the existing one? — Drift Detection and Candidate Model Validation.

## 6. Final Conceptual Architecture

Architecture name:
Hybrid Decentralized Multi-Agent Architecture with Centralized Coordination & Governance.

Endpoint layer:
IT Server / Linux Employee / Windows Employee endpoints collect telemetry and perform local detection.

Central SOC:
Evidence Fusion → MITRE Context → Multi-Agent Reasoning → Evidence Verification → Trust → Risk → Governance → Response/Management → Audit/Dashboard.

Advanced feedback:
Analyst feedback → Threat Memory Validation and Drift Detection → Candidate Model → Validation → Controlled Model Update.

The central SOC does not perform primary attack detection for every raw endpoint event. Endpoints perform local detection and forward important events/detections.

## 7. Physical/Lab Topology

Target lab topology:

Router
├── PC 1 [Windows Employee]
├── PC 2 [Ubuntu Server] IT Server
├── PC 3 [Ubuntu Employee]
├── PC 4 [SOC Agent]
└── PC 5[SOC Server + SOC Analyst Dashboard]




The project network should remain isolated from the college production network and all attack demonstrations must be authorized and contained.

Current development Linux endpoint is Ubuntu 24.04.5 through WSL2 on Windows 11. It is a development/test endpoint, not a replacement for the future physical Ubuntu Employee PC.

## 8. End-to-End System Flow

IT/Employee Endpoint
→ Telemetry Collection
→ Normalization
→ Local Detection
→ Rules / XGBoost / Isolation Forest
→ Important Event Filter
→ SOC Event API
→ Evidence Store
→ Evidence Fusion
→ Unified Incident
→ MITRE ATT&CK
→ Multi-Agent Analysis
→ Evidence Verification
→ Trust
→ Risk
→ Governance
→ Auto/Human/Hold/Reject
→ Response/Management
→ Endpoint ACK
→ Audit
→ Dashboard.

Advanced path:
Incident/analyst feedback → validated Threat Memory.
Behaviour monitoring → Drift Detection → Candidate Model → Offline Validation → Accept/Reject → controlled deployment.

## 9. Endpoint Detection Architecture

Every endpoint follows the same conceptual pipeline:

Raw Telemetry
→ Collection/Normalization
→ Local Detection
   ├── Rule Engine
   ├── XGBoost
   └── Isolation Forest
→ Important Event Filter
→ SOC.

The purpose of local detection is to reduce unnecessary central traffic and allow endpoint-specific detection before central correlation.

## 10. Linux EMP-01 — Current Development Environment

Current development endpoint:
Hostname: NIKHIL
OS: Ubuntu 24.04.5 LTS
Environment: WSL2 on Windows 11
Python: 3.12.3
WSL IP: 172.24.89.68
SOC Server: 192.168.29.216:8001

Connectivity to the SOC API was confirmed. A root-path HTTP 404 is expected because the SOC API does not expose a root endpoint; the response still confirms that Uvicorn was reachable.

## 11. Linux EMP-01 — Implemented Files

Directory:

/opt/soc-telemetry/
├── agent/
├── collector/
├── config/
├── detection/models/
├── logs/
├── normalizer/
├── state/
└── testing/

Implemented:
collector/linux_auth_collector.py
collector/linux_process_collector.py
collector/linux_network_collector.py
collector/linux_dns_collector.py
normalizer/linux_normalizer.py
config/agent_config.json
config/dns_test_targets.txt

Raw logs:
raw_auth_events.jsonl
raw_process_events.jsonl
raw_network_events.jsonl
raw_dns_events.jsonl

## 12. Linux Telemetry Status

Authentication collector: implemented. Reads /var/log/auth.log and maintains a file-position state.
Process collector: implemented using ps.
Network collector: implemented using ss -tunap.
DNS collector: implemented as controlled DNS test telemetry using dig because WSL did not provide useful passive DNS query logging through systemd-resolved.

Important limitation: the WSL DNS collector is controlled/test-generated telemetry, not passive DNS monitoring. A proper passive DNS observation mechanism should be evaluated for the physical Ubuntu endpoint.

## 13. Linux Normalization

Linux normalization converts authentication, process, network and DNS records into a common event schema.

Common fields:
event_id, timestamp, source_host, agent_id, os, event_type, event_category, severity, username, source_ip, destination_ip, destination_port, pid, ppid, process_name, command_line, query, record_type, resolver, raw_message, metadata.

Current test:
Authentication: 644
Process: 74
Network: 48
DNS: 3
Total: 769 normalized events.

Authentication parsing is being improved so username, authentication service, target user, terminal and source IP/rhost are extracted where the source log provides them.

## 14. Windows EMP-01 — Current Implementation

Endpoint root: C:\soc-telemetry
Agent ID: WIN-EMP-01
Python: 3.12.7

Implemented:
• Windows Security/System/Application telemetry.
• Process telemetry.
• Network telemetry.
• Normalization.
• Rule engine.
• XGBoost detector.
• Isolation Forest detector.
• Important event filter.
• Pipeline Supervisor.
• Health state.
• Management client.
• Heartbeat.
• Remote status/configuration.
• Controlled component restart.

Models:
windows_auth_xgboost.joblib
windows_auth_isolation_forest.joblib.

## 15. Windows Detection Results

Windows brute-force rule:
5 failed authentication attempts from a source within 60 seconds can generate a high-severity brute-force detection.

XGBoost:
Features include failed_attempts, unique_users and event_frequency.
Synthetic dataset: 600 rows.
Recorded synthetic validation: Accuracy 1.0000, Precision 1.0000, Recall 1.0000, F1 1.0000.

These perfect values validate the current synthetic pipeline only. They must not be presented as real-world or production generalization.

Isolation Forest:
A synthetic normal baseline was trained and anomaly tests succeeded. It remains a prototype requiring representative evaluation.

## 16. Important Event Filter

The endpoint filter follows the principle:
• High/Critical → forward.
• Medium + sufficient confidence → forward.
• Low-confidence/low-value anomaly → filter.

This prevents every raw telemetry record from becoming a central SOC incident.

## 17. Windows Supervisor and Management

The Windows Supervisor monitors the eight endpoint components and restarts missing components.

Components:
1. Security Collector
2. Process Collector
3. Network Collector
4. Normalizer
5. Rule Engine
6. XGBoost
7. Isolation Forest
8. Important Event Filter

Management allowlist:
GET_STATUS
GET_HEALTH
GET_CONFIG
RESTART_COMPONENT

The endpoint sends heartbeats, receives commands, validates the allowlist, executes permitted commands, acknowledges them and writes command audit records.

## 18. SOC Server

Central SOC location:
C:\soc-server
FastAPI + Uvicorn
Port: 8001
SOC IP: 192.168.29.216

Current API capabilities include incidents, trust, risk, governance, audit, agents, response state, analyst approve/reject and endpoint management.

## 19. Evidence Fusion

Evidence Fusion correlates related security events into a unified incident. The current prototype uses source identity and a time window.

Current correlation concept:
same source host + source IP + temporal proximity.

Important future improvement:
use the original event timestamp rather than only storage time, and introduce stronger entity-based correlation as multiple endpoints are added.

## 20. MITRE ATT&CK

Current deterministic mappings include:
brute_force → T1110
phishing → T1566
malware → T1204
ransomware → T1486
dos → T1498
sql_injection → T1190
dns_tunneling → T1071.004

MITRE context is used to enrich the incident before/around agent reasoning.

## 21. Multi-Agent Layer

A prototype specialized-agent layer exists.

Conceptual agents:
• Correlation Agent — incident/event relationship.
• Context Agent — security context.
• Evidence Verification Agent — checks support and consistency.

The central research design requires agents to support conclusions with available evidence. Full LangGraph/local-LLM orchestration and stronger experimental evaluation remain future work; do not describe the current prototype as a fully autonomous LLM SOC.

## 22. Trust Engine

Conceptual trust function:
T = f(E, V, R, H)

E = Evidence Quality
V = Evidence Verification
R = Source/Agent Reliability
H = Historical Consistency

Current prototype weights:
Evidence Quality 0.30
Evidence Verification 0.30
Reliability 0.20
Historical Consistency 0.20

These are prototype values. The synopsis states that final weights and thresholds should be determined experimentally.

## 23. Risk Engine

Conceptual risk function:
Risk = f(S, A, I, C)

S = Threat Severity
A = Asset Criticality
I = Potential Impact
C = Threat Context

Current prototype weights:
Severity 0.30
Asset Criticality 0.25
Potential Impact 0.25
Context 0.20

These values require experimental calibration.

## 24. Governance Engine

Governance is deterministic and currently supports:
AUTO-APPROVE
HUMAN APPROVAL
HOLD
REJECT

The governance decision uses evidence verification, trust, risk and severity. High-impact or insufficiently trusted responses are prevented or escalated rather than being directly controlled by an LLM.

Current response execution remains controlled/simulated.

## 25. Response, Audit and Dashboard

The response workflow supports analyst approval/rejection, response-state tracking and audit logging.

The current simulator explicitly does not perform uncontrolled real system changes.

Dashboard stack:
React + Vite + Tailwind CSS + Axios.

Dashboard features:
• incident history
• active incident
• detection type
• source host/IP
• severity
• evidence
• MITRE
• agent assessment
• trust
• risk
• governance
• analyst approve/reject
• endpoint health
• endpoint command history.

## 26. Endpoint Management Status

SOC-side management supports:
register endpoint
get endpoint
heartbeat
queue command
pending command retrieval
command acknowledgement
command history

WIN-EMP-01 has been registered and tested with health/status/configuration commands and controlled component restart.

A full governed bridge from approved SOC governance → allowlisted management command → endpoint execution → ACK → final audit is still pending full end-to-end validation.

## 27. Target Technology Stack

Operating systems:
Windows 11, Ubuntu 24.04 LTS.

Programming:
Python, PowerShell, JavaScript.

Backend:
FastAPI, Uvicorn.

Frontend:
React, Vite, Tailwind CSS, Axios.

ML:
XGBoost, scikit-learn, Isolation Forest.

AI/Agents:
LangGraph and local LLM are target technologies; the current multi-agent implementation is a prototype.

Cybersecurity:
MITRE ATT&CK, rules, evidence verification, trust/risk and governance.

Target storage:
PostgreSQL + pgvector.
Current prototype storage:
JSONL evidence/state files.

Simulation:
Docker/Docker Compose, Linux containers/VMs, optional OpenPLC/PyModbus for OT simulation.

Network/telemetry:
Windows Event Logs, Linux auth logs, process/socket telemetry, DNS test telemetry and Scapy where packet-level telemetry is required.

## 28. Current vs Target Stack

Current:
Windows endpoint detection, Linux telemetry/normalization, FastAPI SOC, React dashboard, JSONL persistence, deterministic MITRE mapping, prototype agents/trust/risk/governance, endpoint management.

Target:
PostgreSQL/pgvector, full LangGraph/LLM orchestration, physical Linux endpoint, WIN-EMP-02, IT Server integration, threat graph, threat memory, drift detection, candidate-model validation and controlled adaptive deployment.

## 29. Threat Memory — Pending

Planned flow:
Incident → Evidence Verification → Trust Assessment → Memory Validation → Accept/Hold/Reject.

Only validated threat knowledge should become long-term memory. Unverified agent conclusions should not automatically become trusted memory.

## 30. Drift Detection and Adaptive Learning — Pending

Planned flow:
Live Detection → Behaviour Monitoring → Drift Detection → validated data collection → Candidate Model → Offline Validation → Compare with Existing Model → Safety/Regression Checks → Accept or Reject → Controlled Deployment → Monitor → Rollback if necessary.

The system must not replace an existing trusted model merely because a candidate performs better on one test set.

## 31. Threat Graph — Planned/Target

NetworkX is part of the target architecture.

Possible nodes:
Host, User, Process, IP, Domain, Detection, MITRE Technique, Incident.

Possible relationships:
user-logged-in-to-host, process-ran-on-host, host-connected-to-IP, queried-domain, detection-supported-incident, incident-mapped-to-technique.

This graph can support attack-chain reasoning and evidence correlation.

## 32. Planned Attack Scenarios

Controlled lab scenarios discussed for the project:
1. Phishing
2. Brute force
3. Malware/ransomware simulation
4. DoS simulation
5. SQL injection
6. DNS tunneling
7. Unknown behavioural scenario

Only authorized isolated simulations should be used. No real malware/ransomware or attacks against external/college production systems.

## 33. Current Project Status

Approximate engineering status: 55–60% of the core architecture is implemented/prototyped. This is not a scientific performance percentage.

Strongly implemented:
Windows telemetry, local detection, XGBoost prototype, Isolation Forest prototype, filtering, SOC API, evidence fusion, MITRE, agent assessment prototype, verification, trust prototype, risk prototype, governance, response/audit, endpoint management, dashboard, Linux telemetry and Linux normalization.

Partially implemented:
multi-agent orchestration, Linux detection pipeline, multi-endpoint deployment, governed response-to-management integration, final storage architecture.

Pending:
threat memory, drift detection, candidate model validation, validation-gated adaptive learning, final physical lab deployment and full end-to-end response integration.

## 34. Current Module Status Table

LINUX-EMP-01:
Auth Collector — COMPLETE
Process Collector — COMPLETE
Network Collector — COMPLETE
DNS Test Collector — COMPLETE
Normalizer — COMPLETE
Auth field parsing — BEING IMPROVED
Rule Engine — NEXT
XGBoost — PENDING
Isolation Forest — PENDING
Important Filter — PENDING
SOC registration — PENDING
Management client — PENDING
End-to-end incident — PENDING

WIN-EMP-01:
Telemetry — COMPLETE
Normalization — COMPLETE
Rules — COMPLETE
XGBoost — COMPLETE
Isolation Forest — COMPLETE
Filter — COMPLETE
Supervisor — COMPLETE
Management — COMPLETE
SOC registration — COMPLETE
Dashboard — COMPLETE

SOC:
FastAPI — COMPLETE
Evidence Fusion — COMPLETE
MITRE — COMPLETE
Agent assessments — PROTOTYPE
Evidence verification — PROTOTYPE/IMPLEMENTED
Trust — PROTOTYPE
Risk — PROTOTYPE
Governance — COMPLETE
Response state — COMPLETE
Audit — COMPLETE
Endpoint management — COMPLETE
Dashboard — COMPLETE
Governance-to-endpoint bridge — PENDING.

## 35. Recommended Next Development Order

1. Finish Linux authentication parser.
2. Linux brute-force Rule Engine.
3. Linux process/network/DNS rules.
4. Linux XGBoost.
5. Linux Isolation Forest.
6. Linux Important Event Filter.
7. Linux pipeline supervisor.
8. Register LINUX-EMP-01 with SOC.
9. Forward important Linux detections.
10. Run complete Linux incident through Evidence Fusion → MITRE → Agents → Trust → Risk → Governance.
11. Deploy WIN-EMP-02.
12. Deploy physical Ubuntu Employee PC.
13. Add IT Server.
14. Complete Governance → Management → Endpoint → ACK → Audit.
15. Implement Threat Memory.
16. Implement Drift Detection.
17. Implement Candidate Model Validation.
18. Implement controlled adaptive deployment and rollback.
19. Perform final evaluation and ablation studies.

## 36. Evaluation Plan

Detection metrics:
Accuracy, Precision, Recall, F1, false-positive rate, false-negative rate, detection latency.

SOC metrics:
correlation latency, investigation latency, response-decision latency, event reduction.

Evidence/agents:
evidence traceability, verification rate, unsupported-conclusion rate, analyst correction rate.

Trust/risk/governance:
calibration, decision consistency, escalation rate, unsafe-response prevention.

Adaptive learning:
pre/post-drift performance, regression rate, false-positive change, false-negative change, candidate acceptance/rejection.

Operational:
CPU, RAM, network overhead, central SOC processing load and scalability across endpoints.

## 37. Research Questions

Potential research questions:
1. Does local filtering reduce unnecessary SOC traffic?
2. Does evidence fusion improve incident-level interpretation?
3. Does evidence verification reduce unsupported agent conclusions?
4. Can trust/risk provide consistent response governance?
5. Does deterministic governance reduce unsafe autonomous response?
6. Can validated threat memory improve repeated incident investigation?
7. Can drift detection identify meaningful behaviour changes?
8. Can validation-gated adaptation improve post-drift detection without unacceptable regression?
9. What is the trade-off between local and central processing?
10. How does the architecture scale as endpoint count increases?

## 38. Important Limitations

Do not claim production readiness or enterprise-grade autonomy yet.

Important limitations:
• Windows ML datasets are currently synthetic.
• Perfect synthetic metrics do not establish real-world generalization.
• WSL DNS collection is controlled test telemetry, not passive DNS monitoring.
• WSL networking is not equivalent to the final physical Linux endpoint.
• Current central persistence is JSONL rather than final PostgreSQL/pgvector.
• Multi-agent orchestration is a prototype and requires stronger evaluation.
• Trust/risk weights are prototype values.
• Final governance thresholds require experimentation.
• Threat memory, drift detection and adaptive model validation are not yet implemented.
• Governance-to-real-endpoint response is not fully integrated.


## 39. Suggested AI Review Prompt

You are reviewing a BE final-year cybersecurity research project titled “Trust-Governed Adaptive Multi-Agent SOC for IT Cyber Defense.”

Study the complete project context. Do not assume planned modules are implemented.

Identify:
1. architecture inconsistencies,
2. missing modules,
3. security weaknesses,
4. data-flow problems,
5. scalability issues,
6. ML evaluation weaknesses,
7. multi-agent reliability risks,
8. trust/risk design issues,
9. governance weaknesses,
10. adaptive-learning risks,
11. research gaps,
12. implementation risks.

Separate recommendations into Must Fix, Should Improve and Optional Enhancement.

For every recommendation provide:
problem, why it matters, proposed solution, implementation impact, research impact and testing method.

Preserve the core project concept unless there is a strong technical reason to change it.

## 40. One-Line Project Definition

A trust-governed, evidence-driven, multi-agent Security Operations Center that performs local threat detection, central incident reasoning, evidence verification, trust/risk assessment, deterministic response governance and eventually validation-gated adaptive learning for IT cyber defense.
