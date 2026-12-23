# Executive SOC Readiness Checklist (NIST CSF 2.0 & ISO/IEC 27001:2022)

Use this baseline checklist to align Security Operations Center (SOC) engineering with executive governance, audit readiness, and measurable risk reduction.

## 1. NIST CSF 2.0 Function Alignment

- [ ] **Govern (GV):** Documented SOC charter, escalation authority, risk tolerance thresholds, RACI matrix, and vendor/third-party telemetry expectations.
- [ ] **Identify (ID):** Maintained asset inventory with business criticality tags, network segmentation map, and log source coverage matrix across endpoints, identities, cloud, and perimeter firewalls.
- [ ] **Protect (PR):** Baseline hardening standards, least-privilege IAM/RBAC for security platforms, MFA/SSO enforcement, and change control on detection logic.
- [ ] **Detect (DE):** Version-controlled detection rules (e.g., Sigma/SPL/Suricata), scheduled ingestion-health monitors, documented false-positive tuning cadence, and alert fidelity KPIs.
- [ ] **Respond (RS):** Severity-tiered IR playbooks, evidence preservation chain-of-custody procedures, out-of-band communication channels, and tabletop exercise calendar.
- [ ] **Recover (RC):** Tested backup/restore drills for SIEM and critical infrastructure, post-incident lessons-learned loop feeding directly back into detection engineering.

## 2. ISO/IEC 27001:2022 Annex A Theme Touchpoints

- [ ] **Organizational:** Security policies reviewed annually, incident reporting workflows defined, threat intelligence intake formalized, and Statement of Applicability (SoA) aligned with real controls.
- [ ] **People:** Role-based SOC analyst onboarding, phishing/escalation awareness, access revocation workflows on role change/offboarding, and NDA coverage.
- [ ] **Physical:** Server room/network sensor access logs reviewed, secure disposal procedures for retired storage media, and protected out-of-band management consoles.
- [ ] **Technological:** Centralized logging with synchronized time (NTP), tamper-evident audit trails, vulnerability scanning SLAs, network telemetry (IDS/NSM), and encrypted secrets storage.
