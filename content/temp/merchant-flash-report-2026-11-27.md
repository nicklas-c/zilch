<u>**Merchant**</u>

**Semantic Search**
* Rolled out to 100% of users.  Latency stable; p50 uplift from ~100ms to ~400ms as expected.
* OpenSearch 2.19 Automatic Semantic Enrichment identified as a potential simplification — would eliminate the need for Bedrock embedding calls and vector generation.  PoC suggested.

**CMP (AdTech)**
* Line item API extended with attribute/audience targeting rules, placement management, and campaign-scoped creative assignment.
* Creative asset metadata API completed — registers CDN URLs, MIME types and dimensions for ad creatives.
* Ad service decision event capture to Kinesis Firehose completed — every slot opportunity (served and no-fill) now recorded for downstream reporting.
* Customer data record schema agreed for the steel thread — DPO sign-off needed on PII fields.
* Campaign-service / OpenSearch workshop held for the team — covering line item sync, outbox pattern, and percolator index.
* **In Progress:** OpenSearch serving index build and sync.
* **In Progress:** OpenSearch endpoint publishing to ad-service and campaign-service.
* **In Progress:** FE ad slot on Storefront behind feature flag.
* **In Progress:** Booking tool webapp walking skeleton with Okta login.

**Sponsored Search: Images**
* A/B test launched — comparing richer sponsored content (images and offer copy) against current minimalistic sponsored results.
* Existing sponsored campaigns migrated to images.

**Storefront**
* Hero Banner rolled out to 90%.

**Sponsored Search: AdMarketplace**
* FE rendering of AdMarketplace and house ads in the sponsored search row in testing.
* BE endpoint for AdMarketplace ads in dev.
* Admin Portal offer copy fallback in testing.

**KTLO**
* Storefront layout distortion with incident banner fixed.
* Retailer logo defect in Search Home suggestions fixed.
* **In Progress:** Affiliate-integration-service monitoring and replay, JWT expiry logic removal (in PR — scope grew wider than initially estimated).

**Retailer Pages**
* **In Progress:** Designs and product scope nearing completion.  Refinement expected to begin next sprint.
