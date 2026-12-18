# Espionage risks for U.S. telecom providers

**2027 outlook** · Arley Alexandre · December 14, 2026

## Where I would focus first

I would ask network operations to reconstruct the last privileged change on a critical router using records held outside the device. A carrier can meet its uptime targets while an intruder collects sensitive information. That makes the ability to account for administrative access a priority even when customers see no interruption.

I assess that state-linked groups are **likely to continue targeting U.S. telecom infrastructure in 2027**. My confidence is moderate. Public investigations document several ways to gain access, but they give little indication of how many carriers remain exposed or how much their defenses have changed.

## Why I separate espionage from disruption

The [FBI’s Salt Typhoon notice](https://www.fbi.gov/investigate/cyber/alerts/2025/fbi-seeking-tips-about-prc-targeting-of-us-telecommunications) describes theft of call records and some private communications. For a carrier, the immediate question is whether investigators could identify whose information was accessed and over what period. Service availability alone would tell them very little.

The [joint Volt Typhoon advisory](https://www.cyber.gov.au/advisory/prc-state-sponsored-actors-compromise-and-maintain-persistent-access-to-us-critical-infrastructure) addresses a different concern. U.S. agencies assessed that the group sought access to critical infrastructure that could support disruption in a crisis. That judgment concerns intent. Predicting a carrier outage in a particular year would also require evidence about current access, operational dependencies and recovery options.

I give espionage more weight because investigators have documented the collection of telecom data. I have **low confidence in predicting disruption in 2027**, but the potential consequences justify a recovery exercise. A useful scenario is losing access to the usual management platform while engineers are trying to restore a service.

## A change ticket is only part of the evidence

[Joint communications guidance](https://www.cisa.gov/sites/default/files/2024-12/joint-guidance-enhanced-visibility-hardening-guide-for-comms-infrastructure-508c.pdf) recommends keeping configuration records independently and isolating management access. [Lumen’s Silent Train research](https://www.lumen.com/blog/en-us/silent-train-volt-typhoon-operational-framework) describes targeting of management and orchestration platforms. Together, those reports raise a practical question about how much trust to place in a single administrative system.

Consider a routine maintenance window. The ticket authorizes an engineer to change a routing policy. The device history also shows a new local account. The ticket explains the timing, but does it explain the account?

I would compare the approved scope with the identity log, the configuration difference and any emergency authorization. If the independent collector stopped reporting during maintenance, I would record that gap and look for another source before attributing the change. This is an illustrative scenario.

[See the related ATT&CK mapping](attack-mapping.md)

## The partner access tradeoff

The [2025 joint espionage advisory](https://www.cisa.gov/sites/default/files/2025-08/CSA_COUNTERING_CHINA_STATE_ACTORS_COMPROMISE_OF_NETWORKS.pdf) describes how trusted provider connections were used to move between networks. The same connection a responder wants to suspend may be the route a vendor needs to help restore service.

For one critical partner, I would review a recent support session against the named user, approved window and destination. Then I would ask the service owner who can end that session, how the team would verify that access stopped and which support route would still work. A shared IP address alone would be weak evidence of who initiated the activity.

## First 90 days

| When | Who | Evidence to bring to the review |
| --- | --- | --- |
| Days 1–30 | Network engineering and SOC | An inventory of critical devices showing which management paths are approved and which devices actually send authentication and change logs. |
| Days 31–60 | Identity team and network operations | One approved change reconstructed from independent records, plus an exercise showing how an unexplained change reaches the incident lead. |
| Days 61–90 | Service owner and vendor manager | A timed test of partner access revocation and a service recovery exercise using alternate administrative access. |

I would report how many critical devices passed the logging check out of the full inventory. For recovery, I would time the exercise through the first verified customer transaction. The team should know how long customers would be affected even if the technical restore finishes sooner.

## What would change my priorities?

If the carrier can consistently reconstruct sensitive changes but cannot identify who owns active vendor sessions, I would put partner access ahead of more monitoring tools. If an exercise shows that backup administrators depend on the same unavailable identity service, I would prioritize that recovery dependency.

Those findings would change the plan for that carrier. Revising the sector outlook would require broader evidence, such as independent investigations showing a sustained change in how providers are being targeted.

*This assessment uses public reporting available for the December 2026 review. The 90-day plan is a proposal. I had no access to a carrier’s internal telemetry or exercise results.*

[Portfolio](README.md) · [Sources and judgments](source-register.md#claim-decisions) · [Weekly update](newsletter-01.md)
