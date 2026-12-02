# Tasks

## Next

| Task | Project | Notes |
|---|---|---|
| Ensure a Jira ticket exists for documenting the CMP OpenSearch decision record (alternatives and tradeoffs) | Commerce Media Platform | Abhishek's condition for approval. [Thread](https://payzilch.slack.com/archives/C0A9H4JPWP8/p1794588332261499) |
| Add more CMP tickets to Mindaugas's sprint | Commerce Media Platform | He overestimated effort on campaign-service and ran out of work. [DM](https://zilch.enterprise.slack.com/archives/D0C7K1QECFJ/p1795709162011409) |
| Decide whether to roll `mobile-gabd-simplification` to 100% now that BF is live, and respond to Kieran | | Held off for BF; Kieran asked about risk during sponsored test. [Thread](https://zilch.enterprise.slack.com/archives/C07JKP2E080/p1795705659077869) |
| Discuss Christmas cover plan with Merchant team | | |
| Discuss Christmas cover plan with DevOps team | | |
| Chase product decisions on stale LD flags found during backlog grooming | | `rotating-search-tiles`: fully on since Mar 2025 — confirm safe to remove (may be kept as incident kill-switch). `curated-shop-again-retailers`: stuck at 50% since Apr — forgotten experiment, need a conclusion. `categories-rotating-banner`: off, unchanged 8 months, but being evaluated — investigate why. `personalize-sdk-enabled`: off, unchanged 6 months, being evaluated — investigate why. `search-home-auto-keyboard-disabled`: experiment turned off due to UJ impact — need keep/kill decision. |
| Raise an epic for writing runbooks and get it ready for a sprint | | |
| Review the Chainguard PoV with DevOps team | | Requested by Oliver Hamilton in exchange for CMP security architecture review. [Source](https://zilch.enterprise.slack.com/archives/D07HKGJMFMW/p1795687808724309) |
| Complete DevOps Jira issue review exercise (31 issues) | | Confirmed still needed by Parry. [Source](https://zilch.enterprise.slack.com/archives/D07K34P546S/p1795623255660579) |
| Review Mindaugas's CMP glossary table in Confluence (within Steel Thread Architecture Overview) | Commerce Media Platform | [Source](https://zilch.enterprise.slack.com/archives/C0A9H4JPWP8/p1795687541849509) |
| Raise a Jira ticket for preparing CMP architecture diagrams for security review call with InfoSec | Commerce Media Platform | Julien Morvan advised having diagrams ready and going over them in a call.  [Thread](https://zilch.enterprise.slack.com/archives/C03P6E95QV7/p1795779106058779) |
| Review Stefan's High Street epics (ZILCH-58689, 58690, 58691, 58692) | High Street | Stefan will refine further and schedule a 3 amigos session.  [Group DM](https://zilch.enterprise.slack.com/archives/C0CN0P510L9/p1796031932492659) |
| Fix Slack sweep DM reliability gap — search API silently drops DM/group DM results | SitRep Improvements | Wildcard search reported pagination exhausted but missed a group DM.  Proposed fix: use search for discovery only, then read each discovered channel directly with `slack_read_channel`.  Also spot-check whether 1:1 DMs are affected.  Needs sweep skill update. |
| Investigate staging-affiliate event enricher calling api.stage.payzilch.com (blocked by firewall) — decide whether to allow, reroute via private API GW, or leave degraded | | Paul Batey flagged; 1,365 blocked connections over 7 days, running degraded since before Aviatrix migration.  [DM](https://zilch.enterprise.slack.com/archives/D09TG5U611R/p1796047764975019) |
| Review Grafana PoC findings for acquisition-tracking | Observability Platform Migration | David Rodriguez Vazquez says it's essentially done — deployed to ephemeral and dev CI with logs, traces, and metrics flowing.  [Message](https://zilch.enterprise.slack.com/archives/C0C9ZHJAFB2/p1796205394740389) |
| Fix the broken planning meeting calendar link (Stefan and Amr both hitting it — goes to wrong meeting on 8 Dec) | | [Thread](https://zilch.enterprise.slack.com/archives/C07JKP2E080/p1796117516335909) |
| Raise a Jira ticket for the support time changes | | |
| Revisit CMP milestones and progress — find a way to give Kieran better visibility on where things stand | Commerce Media Platform | |


## Soon

| Task | Project | Notes |
|---|---|---|
| Review ZILCH-57916 (audit AI tool usage across FE teams) — Stefan pointed to Rory's docx comment | | [Source](https://zilch.enterprise.slack.com/archives/D0AP1RR8BB2/p1795607382480919) |
| Review and respond to Grzegorz Ziemiański's market expansion plan — explicit acknowledgement requested | Global Market Readiness | [Thread](https://zilch.enterprise.slack.com/archives/C028GA4CW80/p1790154268384269) |
| Review competency matrix and consider next career move | | Steve wants a walk-through conversation discussing where I think I stand on each point vs where he thinks I stand. Andrzej is making the matrix more EM-specific — can wait for that or use as-is. Ball is in my court. |
| Discuss ZILCH-56520 (Investigate FE tooling) with Stefan Amarie before triaging — needs parent and competency labels | Frontend Module Federation | Skipped during backlog grooming 2026-11-11 pending this conversation |
| Check where ZILCH-53737 (Storefront: Search Bar Configurability) stands with Kieran Patel when he's back from leave | | Passed over for i14 and i15 planning. 3 open PBIs, epic in unusual "Ready for development" status. May be a quiet abandon candidate. |
| Chase Tom McKenzie for a ticket on the RewardsBag impression inflation issue | | RewardsBag counting ~20% more impressions than ROKT on purchase receipts due to duplicate counting. Needs quantifying before drawing comparison conclusions. [Source](https://zilch.enterprise.slack.com/archives/C07JKP2E080/p1794485140649299) |
| Capture Grafana functional gaps against PoC Success Criteria document — vuln management, SQL Server blocking chain view, SQL Server trace-to-query linkage, post-mortem Google Docs dependency, per-query IO metrics and disk throughput visibility | Observability Platform Migration | Gaps surfaced across IRM demo (2 Oct), DB observability (9 Nov), and PII discussion (9 Nov) |
| Schedule KPI review (rotation app says it's your turn) | | Parry says Steve wants EMs to do this autonomously. [DM](https://zilch.enterprise.slack.com/archives/D07K34P546S/p1795690303984799) |
| Set up a conversation with Chris Kay (Automation team lead) about AI enablement strategy and boundaries with proposed DevEx AI tooling ownership | DevOps to DevEx Strategy | Chris authored a comprehensive AI Enablement Strategy for Zilch.  Three-way overlap emerging between Platform, Automation, and proposed DevEx on AI tooling governance. |
| Raise a Jira ticket to set up storage for Coralogix | Observability Platform Migration | |

## Later

| Task | Project | Notes |
|---|---|---|

## Waiting On

| Task | Project | Chase date | Notes |
|---|---|---|---|
| Tom McKenzie to provide write-up on affiliate-integration-service test strategy and coverage | | 7 Aug | Promised to George Sharpe. Chased again 7 Aug — he said he'd raise a Jira ticket but hasn't. Pattern of deferring until things get forgotten. [DM](https://zilch.enterprise.slack.com/archives/D0825CH1AK0/p1786101755786929) |
| Tom McKenzie to introduce gate on PR-merge builds so no merge can turn a Maestro test red | | 23 Jul | Tests now stable and passing. Gate expected within a couple of weeks. |
| BE engineers to estimate Spring Boot security password logging fix in retailer-service | | | Jira ticket raised. [Source](https://zilch.enterprise.slack.com/archives/C028GA4CW80/p1794922344896349) |
| Giedrius Rudzianskas to email HR about Deel approval configuration (me on CC) | | | Parental leave (24 Nov) and health checkup expense stuck in Deel with no manager configured. [DM](https://zilch.enterprise.slack.com/archives/D0CAH1D6YEQ/p1795186554511499) |


## Reminders

| Reminder | Trigger | Project | Notes |
|---|---|---|---|
| Ask Nick Gilbert for referrals for L4 replacement — Łukasz and Piotr done | 1:1 with Nick Gilbert | DevOps L4 Replacement 2026 | Steve Rayko requested. [Source](https://zilch.enterprise.slack.com/archives/C0CHABFQJPN/p1794498088418779) |

## Recurring

| Task | Recurrence | Playbook | Notes |
|---|---|---|---|
| Create flash report for Merchant team | Every Friday | | |
| Create flash report for DevOps team | Every Friday | | |
