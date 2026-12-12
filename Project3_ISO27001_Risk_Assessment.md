# ISO 27001:2022 Risk Assessment and SIEM Evidence Mapping

A risk assessment, treatment plan and Statement of Applicability sample for a fictional company, "Acme Labs" (50 employees, Azure and Microsoft 365, remote-first). The project shows how SIEM monitoring supports ISO 27001 controls as audit evidence.

> Acme Labs is fictional. All findings are simulated for learning.

## Method
1. **Scope:** cloud workloads, identities, endpoints and the SaaS tools Acme Labs uses.
2. **Asset list:** identify assets and owners.
3. **Risk assessment:** score likelihood (1-5) and impact (1-5); risk score = likelihood x impact.
4. **Risk levels:** 1-6 low, 7-14 medium, 15-25 high. Accept low risks, treat medium and high.
5. **Treatment:** choose reduce, avoid, transfer or accept, with the Annex A control and an owner.
6. **SoA:** list the controls, whether each is applicable, and why.
7. **Evidence mapping:** link SIEM detections from Projects 1 and 2 to the controls they support.

## Key takeaways
- Detections only count as evidence if they are tested and reviewed.
- Logging and monitoring controls (8.15, 8.16) give the strongest link between SOC work and compliance.

## Next steps
Add a one-page risk summary for management and an internal audit checklist.

Note: control references follow ISO/IEC 27001:2022 Annex A. Check the numbering against the standard before publishing.

---

## Risk Register

| ID | Asset | Threat | Vulnerability | Likelihood (1-5) | Impact (1-5) | Score | Level | Treatment | Annex A control | Owner |
|---|---|---|---|---|---|---|---|---|---|---|
| R01 | Entra ID accounts | Password spray or brute force | No conditional access on legacy sign-ins | 4 | 5 | 20 | High | Reduce: enforce MFA and block legacy authentication | 8.5 Secure authentication | IT Lead |
| R02 | Privileged accounts | Misuse or takeover of admin roles | Standing Global Admin assignments | 3 | 5 | 15 | High | Reduce: use just-in-time access and review roles monthly | 8.2 Privileged access rights | IT Lead |
| R03 | Microsoft 365 mailboxes | Phishing leading to credential theft | Limited user awareness training | 4 | 4 | 16 | High | Reduce: quarterly phishing training and simulation | 6.3 Awareness and training | Security Lead |
| R04 | Azure VMs | Unpatched vulnerabilities exploited | No regular patch cycle | 3 | 4 | 12 | Medium | Reduce: monthly patching and vulnerability scans | 8.8 Management of technical vulnerabilities | Ops Lead |
| R05 | Customer data in cloud storage | Data exposure through misconfiguration | Public access not restricted by policy | 3 | 5 | 15 | High | Reduce: Azure Policy to block public storage and review quarterly | 5.23 Cloud services security | Cloud Lead |
| R06 | Endpoints | Malware infection | No EDR on contractor devices | 3 | 4 | 12 | Medium | Reduce: deploy EDR and require device compliance | 8.7 Protection against malware | IT Lead |
| R07 | Security logs | Attacker clears or tampers with logs | Logs stored only on the host | 2 | 5 | 10 | Medium | Reduce: forward logs to SIEM with restricted access | 8.15 Logging | Security Lead |
| R08 | SOC monitoring | Delayed detection of attacks | No tested alert rules or on-call process | 3 | 4 | 12 | Medium | Reduce: tune detections and define escalation runbooks | 8.16 Monitoring activities | Security Lead |
| R09 | Incident handling | Slow or inconsistent response | No documented incident response plan | 3 | 4 | 12 | Medium | Reduce: write and test an incident response plan | 5.24 Incident management planning | Security Lead |
| R10 | Backups | Data loss from ransomware | Backups not tested or isolated | 2 | 5 | 10 | Medium | Reduce: immutable backups and quarterly restore tests | 8.13 Information backup | Ops Lead |
| R11 | Third-party SaaS | Supplier breach affecting Acme data | No supplier security review | 3 | 3 | 9 | Medium | Reduce: supplier questionnaire and contract clauses | 5.19 Supplier relationships | Procurement |
| R12 | Laptops | Lost or stolen device | Disk encryption not enforced | 2 | 3 | 6 | Low | Accept after enabling encryption policy | 8.1 User endpoint devices | IT Lead |

## Statement of Applicability (sample)

| Control | Name | Applicable | Implemented | Justification |
|---|---|---|---|---|
| 5.1 | Policies for information security | Yes | Planned | Required to set direction and management commitment |
| 5.15 | Access control | Yes | Partial | Role-based access across Entra ID and Microsoft 365 |
| 5.24 | Information security incident management planning | Yes | Planned | No documented plan exists yet (R09) |
| 5.23 | Information security for use of cloud services | Yes | Partial | Core business runs on Azure and Microsoft 365 |
| 6.3 | Information security awareness education and training | Yes | Planned | Phishing risk is high (R03) |
| 8.2 | Privileged access rights | Yes | Partial | Admin roles require review (R02) |
| 8.5 | Secure authentication | Yes | Partial | MFA enforced for staff but not legacy protocols (R01) |
| 8.8 | Management of technical vulnerabilities | Yes | Planned | No patch cycle defined (R04) |
| 8.13 | Information backup | Yes | Partial | Backups exist but restores are untested (R10) |
| 8.15 | Logging | Yes | Implemented | Sign-in, audit and Windows security logs go to Sentinel |
| 8.16 | Monitoring activities | Yes | Partial | Detection rules exist (Project 1) but need tuning |
| 7.4 | Physical security monitoring | No | No | Remote-first company with no office premises |

## SIEM Evidence Map

| Annex A control | Evidence source | Related detection | How it supports the control |
|---|---|---|---|
| 8.15 Logging | Sentinel data connectors and AMA/DCR configuration | All | Shows logs are collected centrally |
| 8.16 Monitoring activities | Sentinel analytics rules and incidents | Projects 1 and 2 | Shows suspicious activity is detected and reviewed |
| 8.5 Secure authentication | Password spray and MFA fatigue rules | Project 1 rules 1-3 | Shows authentication attacks are monitored |
| 8.2 Privileged access rights | Privileged role assigned rule | Project 1 rule 4 | Shows admin role changes are alerted |
| 5.26 Response to information security incidents | Incident reports and closed Sentinel incidents | Project 1 | Shows incidents are investigated and documented |
| 8.17 Clock synchronization | Log timestamps checked across sources | All | Shows event timelines can be trusted |
