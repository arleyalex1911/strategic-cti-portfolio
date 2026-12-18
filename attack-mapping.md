# From threat reporting to SOC review

I selected five behaviors from two advisories. The validation column shows what I would ask a defender to check. These are proposed checks for a team with access to local logs.

For example, a new local account during a maintenance window may be legitimate. I would compare the account creation event with the approved work and the configuration history before escalating it.

[Telecom advisory, S2](https://www.cisa.gov/sites/default/files/2025-08/CSA_COUNTERING_CHINA_STATE_ACTORS_COMPROMISE_OF_NETWORKS.pdf) · [SafePay advisory, S14](https://www.ic3.gov/CSA/2026/261020.pdf)

| Evidence scope | Technique | Observable behavior | Defensive validation | Qualification |
| --- | --- | --- | --- | --- |
| Telecom, S2 Table 10 | [T1190 Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/) | Compromise of an exposed service through known weaknesses | Reconcile exposed management services with approved inventory and review incident logs with network engineering | Exposure alone does not establish compromise |
| Telecom, S2 Table 10 | [T1199 Trusted Relationship](https://attack.mitre.org/techniques/T1199/) | Trusted provider link used to access another network | Compare provider access and flow records with approved boundaries, time windows and device logs | Initial Access in the downstream network |
| Telecom, S2 Table 12 | [T1136.001 Create Account: Local Account](https://attack.mitre.org/techniques/T1136/001/) | New device-local accounts created for persistence | Compare administrative log events and configuration versions with approved account changes | Approved maintenance and emergency access can be benign |
| Ransomware, S14 p. 6 | [T1486 Data Encrypted for Impact](https://attack.mitre.org/techniques/T1486/) | Files encrypted in SafePay incidents | Check endpoint and storage telemetry for widespread unexpected changes and correlate with service health | Validate using a benign exercise dataset |
| Ransomware, S14 p. 6 | [T1490 Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/) | Access to recovery mechanisms degraded or removed | Review backup audit events against tickets and confirm protected restore capability | Maintenance actions can look similar |

[Portfolio](README.md) · [Source register](source-register.md) · [Telecom assessment](telecommunications.md)
