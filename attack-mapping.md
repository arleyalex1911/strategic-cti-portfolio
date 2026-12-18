# Enterprise ATT&CK mapping

| Evidence scope | Technique | Observable behavior | Defensive validation | Qualification |
| --- | --- | --- | --- | --- |
| Telecom, S2 Table 10 | [T1190 Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/) | Compromise of an exposed service through known weaknesses | Reconcile exposed management services with approved inventory and review incident logs with network engineering | Exposure alone does not establish compromise |
| Telecom, S2 Table 10 | [T1199 Trusted Relationship](https://attack.mitre.org/techniques/T1199/) | Trusted provider link used to access another network | Compare provider access and flow records with approved boundaries, time windows and device logs | Initial Access in the downstream network |
| Telecom, S2 Table 12 | [T1136.001 Create Account: Local Account](https://attack.mitre.org/techniques/T1136/001/) | New device-local accounts created for persistence | Compare administrative log events and configuration versions with approved account changes | Approved maintenance and emergency access can be benign |
| Ransomware, S14 p. 6 | [T1486 Data Encrypted for Impact](https://attack.mitre.org/techniques/T1486/) | Files encrypted in SafePay incidents | Check endpoint and storage telemetry for widespread unexpected changes and correlate with service health | Validate using a benign exercise dataset |
| Ransomware, S14 p. 6 | [T1490 Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/) | Access to recovery mechanisms degraded or removed | Review backup audit events against tickets and confirm protected restore capability | Maintenance actions can look similar |

Behavior evidence and ATT&CK definitions support the selected mappings. Defensive checks are proposed coverage validations. Historical observations and generic taxonomy do not establish actor presence in any particular network. Sources and limitations are in the [register](source-register.md).

---

[Portfolio](README.md) · [Review the sources](source-register.md)

*Independent public-source analysis. AI assisted with research, drafting and formatting.*
