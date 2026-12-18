# Strategic Threat Intelligence Weekly

Issue 01 · Week of December 14, 2026 · Arley Alexandre

## Can we account for the last network change?

For this week’s operations meeting, I’d bring one change ticket and one recovery record. Both can tell us where we’re relying on assumptions.

### Network operations · Pick one critical device

[Lumen’s Silent Train research](https://www.lumen.com/blog/en-us/silent-train-volt-typhoon-operational-framework) describes targeting of systems that administrators use to manage other infrastructure. That makes the source of a change record important.

Take the last privileged change on a critical device. Can you match the account, timestamp and actual configuration change to an approved ticket using a log stored outside the device? If the timestamps disagree, check clock settings and emergency maintenance records before treating it as an incident. [Joint communications guidance](https://www.cisa.gov/sites/default/files/2024-12/joint-guidance-enhanced-visibility-hardening-guide-for-comms-infrastructure-508c.pdf)

### Service owners · Check when the recovery clock stopped

Look at the most recent restore report for a customer-facing service. Did the team stop timing when the backup finished loading or when someone confirmed that a customer transaction worked?

If the report only records the first milestone, ask the service owner to demonstrate the second at the next exercise. Include the privacy lead so someone can assess the possibility of stolen data while IT works on recovery. [Ransomware brief](ransomware.md)

**Bring back next week** — One change the team could independently verify and the elapsed time to a working service. If either answer is missing, identify who can close the gap and when.

[Portfolio](README.md) · [Telecom outlook](telecommunications.md)
