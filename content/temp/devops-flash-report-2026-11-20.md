<u>**DevOps**</u>

**Ephemeral Environments**
* Thredd WSID duplication issue identified on pool-claimed zephyrs — all pool instances start with the same WSID range, causing 59% test failure rate vs 3% on qa-sit.  Under investigation.
* **In Progress:** Populating retailers and retailer images in zephyrs.

**Infrastructure**
* Quen production environment completed — ArgoCD app, Dex client, Aurora Postgres cluster, and promotion pipeline all in place.
* CVE-2026-114938 (java4shell) mitigation applied across dev environments.
* **In Progress:** External Secrets Operator upgrade to 2.14.0 — manifest migration across repos.
* **In Progress:** Terraform workspace fix for qa-sit.

**Observability Platform Migration**
* Grafana Cloud PoC workshop held on Monday — kick-off, Adaptive Telemetry, Notebooks & Workflows, AI demo.
* Logs and traces now flowing from dev/ephemeral clusters to the Grafana trial instance.  Immediately hit the trial logs rate limit (~1.7 MB/s); Crossplane debug logs excluded as a workaround.
* Zero-code instrumentation investigation and DD trace agent OTel export exploration both completed.
* Coralogix NDA signed both sides.  Chasing Coralogix on Technical Feasibility Workshop dates.
* **In Progress:** Deploying Grafana Alloy alongside OTel collectors.
* **In Progress:** Lambda monitoring via OTel layer for Grafana.
* **In Progress:** Deploying node collectors to EC2 clusters.

**Black Friday**
* GitHub/Cloudflare connectivity issues on Wednesday disrupted deployments, image pulls, and ephemeral environments — all resolved without lasting impact.
* No other new risks identified.

**Recruitment**
* L4 vacancy formally approved.  JD finalised and going live today.
