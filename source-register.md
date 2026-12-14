# Source and claim verification register

Public sources were checked on 14 December 2026. The claim dispositions refer to material assertions in the supplied drafts. Confidence applies to the scope described in each row.

## Inputs

| Input | File | Review status | SHA-256 |
| --- | --- | --- | --- |
| I1 | Telecommunications Threat Intelligence Assessment - 2027 Outlook (Word).docx | Received and reviewed | dd992f961c2839e2b28f5057c1cb348b9f6ee6db0de0eb03d96aab25a3e93ec5 |
| I2 | Ransomware and Cybercrime Trends - Executive Briefing.pdf | Received and reviewed | 80bff5f20aeed63ad019b888891d6086454e1f8842fa8d10d0a4e8bd842074a4 |
| I3 | Earlier telecommunications Perplexity PDF | Unavailable for comparison |  |

## Public sources

| Source | Publisher / title | Locator | Evidence type | Verified scope | Limit | Checked |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | [Joint communications hardening guidance](https://www.cisa.gov/sites/default/files/2024-12/joint-guidance-enhanced-visibility-hardening-guide-for-comms-infrastructure-508c.pdf) | pp. 2, 4–5 | Joint agency guidance | Historic compromise and management isolation | May overlap with S2/S7 investigations | 2026-12-14 |
| S2 | [AA25-239A global espionage advisory](https://www.cisa.gov/sites/default/files/2025-08/CSA_COUNTERING_CHINA_STATE_ACTORS_COMPROMISE_OF_NETWORKS.pdf) | Initial Access and Appendix A Tables 10, 12 | Joint agency advisory, Sep 2025 rev. 1.1 | Known weaknesses, trusted relationships, local account creation | Selected investigations, not prevalence | 2026-12-14 |
| S3 | [Joint StopRansomware Guide](https://www.cisa.gov/sites/default/files/2025-03/StopRansomware-Guide%20508.pdf) | Part 1, p. 5 | Joint agency guidance | Offline encrypted backups and restore tests | Control effectiveness requires local validation | 2026-12-14 |
| S4 | [2025 FBI IC3 Annual Report](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf) | pp. 14, 25 | Agency complaint data | 3,611 ransomware complaints and reported losses above $32M | Voluntary and incomplete reporting | 2026-12-14 |
| S5 | [AA24-038A Volt Typhoon](https://media.defense.gov/2024/Feb/07/2003389935/-1/-1/0/CSA-PRC-COMPROMISE-US-CRITICAL-INFRASTRUCTURE.PDF) | Summary and victim overview, pp. 2–6 | Joint agency advisory, Feb 2024 | Agency assessment of pre-positioning and multiyear access in some cases | Historical access, future disruption uncertain | 2026-12-14 |
| S6 | [Lumen Black Lotus Labs Silent Train](https://www.lumen.com/blog/en-us/silent-train-volt-typhoon-operational-framework) | Key findings and victimology | Primary vendor research, Oct 2026 | Four confirmed and one likely zero-day campaigns as reported by Lumen | Single vendor view, no telecom denominator | 2026-12-14 |
| S7 | [FBI Salt Typhoon alert](https://www.fbi.gov/investigate/cyber/alerts/2025/fbi-seeking-tips-about-prc-targeting-of-us-telecommunications) | Opening description | Agency investigation notice | Call data logs and limited private communications stolen | Historic scope only | 2026-12-14 |
| S8 | [FCC 25-81 Order on Reconsideration](https://docs.fcc.gov/public/attachments/FCC-25-81A1.pdf) | Introduction and ordering clauses | Official agency order, Nov 2025 | Rescission and withdrawal of the cited ruling and proposal | Does not establish all applicable obligations or effects | 2026-12-14 |
| S9 | [Senator Cantwell letter to Senator Cruz](https://www.commerce.senate.gov/wp-content/uploads/media/doc/26.02.03%20Cantwell%20to%20Cruz.pdf) | p. 1 | Official correspondence, Feb 2026 | Oversight hearing request | Request only | 2026-12-14 |
| S10 | [Check Point State of Ransomware Q3 2026](https://research.checkpoint.com/2026/the-state-of-ransomware-q3-2026/) | Key observed findings | Primary vendor count | 2,830 Q3 postings, top ten share 71% Q1 and 49% Q3 | Claims and collection bias | 2026-12-14 |
| S11 | [Travelers Q3 2026 Cyber Threat Report](https://www.travelers.com/cyber-knowledge/cyber-threat-reports/q3-2026-cyber-threat-report.pdf) | p. 4, Activity reaches a new high | Primary insurer research | 2,882 Q3 postings, series high | Potential overlap with S10 and S12 | 2026-12-14 |
| S12 | [Flashpoint 2026 Year-End Analysis](https://flashpoint.io/blog/the-cyber-threat-landscape-2026-year-end-analysis/) | Ransomware Victim Claims Rise 41% Year Over Year | Primary vendor count | 11,894 public claims through Nov 30, 41% increase vs same 2025 period | Partial year and claimed victims | 2026-12-14 |
| S13 | [AA26-222A Gunra](https://www.ic3.gov/CSA/2026/260810.pdf) | p. 2, Executive Summary and technical details | Joint agency advisory, Aug 2026 | Encryption and threats to publish stolen data | Group-specific evidence | 2026-12-14 |
| S14 | [AA26-293A SafePay](https://www.ic3.gov/CSA/2026/261020.pdf) | Technical Details and ATT&CK tables | Joint agency advisory, Oct 2026 | Credential and edge exposure, encryption and recovery interference | Group-specific evidence | 2026-12-14 |
| S15 | [Zscaler ThreatLabz 2026 ransomware findings](https://ir.zscaler.com/news-releases/news-release-details/new-zscaler-report-reveals-ai-assisted-attackers-move-massive) | Release summary and reporting window | Primary publisher summary, Apr 2025–Mar 2026 data | Data theft and extortion leverage in observed activity | Publisher telemetry, no universal ranking | 2026-12-14 |
| S16 | [Verizon 2026 DBIR](https://www.verizon.com/business/resources/T1c0/reports/2026-dbir-data-breach-investigations-report.pdf) | Executive summary and Fig. 46 | Primary multi-contributor research | 48% of breaches, 69% nonpayment (n=400), $139,875 median paid | Different denominators and sampled population | 2026-12-14 |
| S17 | [MITRE ATT&CK Enterprise](https://attack.mitre.org/techniques/) | Linked technique definitions in mapping | Primary taxonomy | Behavior labels and tactic scope | Mapping does not establish attribution or local coverage | 2026-12-14 |

## Claim decisions

| Claim | Input location | Original claim | Sources | Disposition | Confidence | Verification decision |
| --- | --- | --- | --- | --- | --- | --- |
| T01 | Telecom §1 / judgment 1 | Actor activity through 2027 | S1, S2, S6, S7 | Qualified | Moderate | Likely continued targeting. Current access and carrier-specific outcomes unresolved. |
| T02 | Telecom §3, Salt Typhoon | Targets, collection and overlapping names | S2, S7 | Qualified | High for documented collection | FBI naming retained. Omitted one-to-one alias implications and unnecessary identity details. |
| T03 | Telecom §3, Volt Typhoon | Pre-positioning and five years of access | S5 | Verified with scope | High for agency assessment | Attributes intent to U.S. agencies and limits dwell time to some victims. |
| T04 | Telecom §3–4 / judgment 2 | Silent Train, four zero-days and victim notifications | S6 | Qualified | Moderate | Primary vendor confirmed four campaigns and assessed one likely. Omitted notification count from assessment to avoid implying telecom-specific scale. |
| T05 | Telecom §4 / judgments 2 and 4 | Main access vector and detection difficulty | S1, S2, S6 | Qualified | Moderate | Known weaknesses recur in reported cases. No future majority ranking or sector-wide monitoring claim. |
| T06 | Telecom §3 and §5 / judgment 3 | Salt Typhoon disruption intent and future outage | S2, S5, S7 | Removed / narrowed | Low for outage scenario | Salt Typhoon disruption intent omitted. Volt Typhoon scenario is conditional. No categorical claim that outages have never occurred. |
| T07 | Telecom §5 | Customer exposure and oversight | S7, S9 | Verified with scope | High for observed facts | Limits affected data to FBI description. Senate correspondence establishes a request only. |
| T08 | Telecom judgment 5 | FCC reversal and voluntary model | S8 | Qualified | High for order | Verified a specific rescission and withdrawal. Removed sector-wide compliance and predicted effectiveness claims. |
| T09 | Telecom §4 ATT&CK table | Provider pivot and persistence labels | S2, S17 | Corrected | High for retained mappings | T1199 is Initial Access for downstream victim. Selected T1136.001 for local account creation. Omitted broad ACL, port and SSH grouping. |
| T10 | Telecom §5 and §7 | Business impacts and recommendations | S1, S2, S3, S5 | Retained as analysis | Moderate | No measured costs or tested control claims. Proposed operational measures and named evidence. |
| R01 | Ransomware judgment 1 | Record volume and H1 persistence | S10, S11, S12 | Qualified | Moderate for forecast | Record within vendor series only. Forecast assumes continuing elevated claims, not verified incidents. |
| R02 | Ransomware judgment 2 | Top ten share 71% to 49% | S10 | Verified with scope | High for reported data | Q1 to Q3 in Check Point’s series. Brands and victim postings can be ambiguous. |
| R03 | Ransomware judgment 3 | Data theft matters more than encryption | S13, S15 | Qualified | High for existence of both pathways | Removed universal ranking. Retained data exposure as a required response branch. |
| R04 | Ransomware judgment 4 | Credentials and edge likeliest sector-wide entry | S14 | Qualified | High for advisory cases | SafePay cases support access priorities. Removed ecosystem ranking. |
| R05 | Ransomware judgment 5 | 48%, 69% and $139,875 | S16 | Verified with scope | High for reported data | Added sample scope and n=400 for nonpayment series. No population-wide payment inference. |
| R06 | Ransomware limits | Travelers 2,882 vs Check Point 2,830 | S10, S11 | Verified with scope | High for reported data | Kept each value with its tracker. No average or combined total. |
| R07 | Ransomware source list | Unspecified Ransomnews 2026 tracker | — | Omitted | Unrated | No URL, dated snapshot, or unique claim attributable from supplied PDF. |

Independent public-source portfolio work. AI assisted with research, drafting and formatting. Author review pending. No employer endorsement.
