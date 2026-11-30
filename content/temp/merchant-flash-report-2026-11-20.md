<u>**Merchant**</u>

**Semantic Search**
* OpenSearch data nodes scaled up and performance-tested ahead of Black Friday — capacity confirmed.  Semantic search now rolling out to 100% of users.

**CMP (AdTech)**
* Creative CRUD API and Line-item CRUD API both completed.  FE ad slot on Storefront now in PR.
* Okta edge-auth gateway proposed for campaign-service authentication — pending architect and security sign-off.
* PII sign-off raised with InfoSec — customer attributes will sit in DynamoDB and flow through the ad-serving hot path.
* **In Progress:** Building the OpenSearch serving index that will power real-time ad selection
* **In Progress:** Line-item targeting rules, placement configuration, and creative assignment for the campaign manager
* **In Progress:** Creative asset metadata API
* **In Progress:** Ad service decision events to Firehose

**Sponsored Search: Images**
* Admin Portal Selenium tests completed.
* AB test launch deferred to 1 December — blocked on Admin Portal headline field and avoids running during Black Friday week.
* **In Progress:** Campaign migration to images.
* **In Progress:** Campaign image support for new retailers in Admin Portal.

**Post Purchase Offers**
* Backend change for retailer companyName and category on upcoming instalments completed.
* OTA release (mobile-3.0.3) shipped, including post-purchase changes.

**Intelligent Commerce**
* Brand defence restriction to full IC members confirmed fully rolled out in production.

**KTLO**
* data-consistency-service upgraded to Spring Boot 4.1 with two high-severity vulnerability fixes.
* Retailer visit link audit: ~487 confirmed broken out of ~9,000 active links.  Results handed to Commercial for remediation.
* Storefront carousel mid-list positioning fix completed.
* **In Progress:** Affiliate-integration-service monitoring and replay.
* **In Progress:** Storefront layout distortion with incident banner.

**Black Friday**
* Semantic search capacity confirmed — no remaining Merchant-side risks identified.
* Sponsored Search AB tests deferred to 1 December to keep Black Friday week clean.
