<u>**DevOps**</u>

**Observability Platform Migration**
* Grafana Alloy deployed alongside OTel collectors.
* Kubernetes state metrics collection configured.
* Node collectors deployed to EC2 clusters.
* Grafana PoC milestone: acquisition-tracking-service deployed in an ephemeral environment with logs, traces, and metrics flowing to Grafana Cloud.  Dual-write to Datadog confirmed working.
* Call with Engineering Manager at Thredd who has previously managed a migration to Grafana.
* Coralogix PoC gaining momentum: workshop sessions scheduled with four teams (Merchant & DevOps, Platform, Incident Management, Security).
* **In Progress:** Lambda monitoring via OTel layer (in QA).

**Ephemeral Environments**
* ZOE outage earlier in the week — ephemeral VPC NAT gateway needs upgrading; cluster lost internet access temporarily.
* Removed the `eu-ew1-eph` flavour in ZOE; it now tracks latest/main branch builds, matching dev-ci.
* Zephyr index fix addressing SQL Server deadlocks on customer settings during parallel deploy-tests - user contribution.
* Collecting Zephyr usage feedback from the wider engineering org.
* **In Progress:** ZOE versioning (deploy-ephemeral tagged releases), populating retailers and retailer images in Zephyrs.

**Infrastructure**
* ArgoCD ApplicationSet GitHub rate-limiting caused repeated promotion delays on Monday (SCM provider generator hitting API limit).
* DEVOPS-60 raised: NGINX2Root CVE affecting non-prod resources.
* Cloudflare/CloudFront incident switchover procedure ready for sign-off.
* Submitted AFD (pay-at-pump) monitors and dashboard for the Issuer team.
* Created FCK-NAT troubleshooting notes on Confluence.
* **In Progress:** External Secrets Operator upgrade to 2.14.0 (manifest migration across repos), Terraform workspace fix for qa-sit.
