# MCCCD Cybersecurity

**Information Technology Security | Maricopa County Community College District**

---

Centralized security engineering, detection development, and incident response infrastructure for one of the largest community college systems in the United States, serving 150,000+ students and staff across 10 campuses and the District Office.

## What We Do

We build and operate the detection, response, and automation capabilities that protect the district. Our work spans endpoint detection engineering, SIEM architecture, threat intelligence operations, incident response, and security governance across a multi-campus higher education environment.

## Repository Guide

| Repository | Description |
|---|---|
| **detections** | Sigma detection rules with CI/CD validation, hypothesis-driven detection backlog, adversary profiles, and MITRE ATT&CK coverage tracking |
| **playbooks** | Incident response playbooks for campus and district analysts, advanced hunting notebooks, and the SOC Analyst Operational Runbook series |
| **automation** | Scripts and tooling organized by platform for policy auditing, health checks, reporting, and operational workflows |
| **incident-response** | IR frameworks, escalation matrices, regulatory notification procedures, evidence templates, and response action cards |
| **threat-intel** | IOC management, MISP configuration, and higher education threat sharing community resources |
| **governance** | Security policies, operational standards, vendor assessments, AI governance, and campus ISO materials |
| **hardening** | CIS benchmark baselines and endpoint configuration standards for Windows, macOS, Linux, and browsers |
| **adversary-simulation** | Atomic Red Team and CALDERA configurations for detection validation in isolated lab environments |
| **lab-infrastructure** | Terraform and Ansible infrastructure-as-code for the detection engineering testing VPC |
| **docs** | Architecture diagrams, environment maps, onboarding guides, and the canonical repository structure reference |

## How We Build Detections

```
Adversary Simulation (lab)  →  Telemetry Capture  →  Sigma Rule Development
        →  CI Validation  →  PR Review  →  Deploy to Production SIEM
                →  Coverage Matrix Update  →  ATT&CK Navigator Layer
```

Every detection rule follows a hypothesis-driven engineering lifecycle. Rules are written in Sigma for vendor-neutral portability, validated with synthetic test fixtures, compiled to platform-native formats via CI/CD, and tracked against the MITRE ATT&CK framework with quality scoring.

## Standards

All repositories enforce branch protection on `main`, require pull request review, and run CI status checks before merge. Detection rule changes are routed to the detection engineering team via CODEOWNERS. GitHub Actions are pinned to commit SHAs to prevent supply chain compromise. No credentials, API keys, tokens, or PII are committed to any repository.

## Frameworks

Our incident response and detection engineering programs are mapped to the cybersecurity frameworks applicable to higher education including NIST CSF 2.0, NIST SP 800-61 Rev 3, GLBA Safeguards Rule, FERPA, HIPAA, PCI DSS 4.0, CMMC 2.0, CIS Controls v8, ISO 27001/27035, and MITRE ATT&CK.

---

**Maricopa County Community College District** · Information Technology Security · Tempe, Arizona
