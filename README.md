# RevOps n8n Starters by B&B Digital Studio

Production-hardened **free n8n workflow templates** for B2B RevOps teams—built with SHA-256 webhook deduplication, zero-cost DNS/MX domain enrichment, rate-limited CRM batching, and native `Error Trigger` branches.

## Included Free Workflows (`free-templates/`)

1. **`01-webhook-schema-validator-dedup.json`** — Validates incoming lead webhook payloads, computes a native SHA-256 idempotency hash, deduplicates retries for 24h, and returns clean `200`/`400` responses.
2. **`02-domain-mx-enrichment-icp-scorer.json`** — Filters consumer/free-mail domains, performs Cloudflare DoH MX record verification + homepage metadata extraction, and runs structured ICP scoring with deterministic fallback.
3. **`03-crm-rate-limited-upsert-slack-alert.json`** — Batches CRM updates via `SplitInBatches` + `Wait` throttling (HubSpot / Notion), isolates per-record failures, and posts a formatted Slack summary.

See [docs/CREDENTIAL_MAPPING_GUIDE.md](docs/CREDENTIAL_MAPPING_GUIDE.md) and [docs/SAMPLE_PAYLOADS.json](docs/SAMPLE_PAYLOADS.json) to test locally in under 5 minutes.

## Full 12-Workflow Pro Production Pack

Need the complete end-to-end B2B pipeline (HubSpot, Pipedrive, Notion CRM sync, Slack interactive approvals, calendar no-show recovery, payment revenue attribution, weekly digests, and dead-letter replay)?

- **Storefront & Pricing:** [https://n8n-revops.pages.dev/](https://n8n-revops.pages.dev/)
- **Support:** `support.bnbdigitalstudio@gmail.com`
- **Maintained by:** B&B Digital Studio (`https://github.com/bnb-digital-studio`)
