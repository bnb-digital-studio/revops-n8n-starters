# Credential & Environment Variable Mapping Guide

This guide lists every credential, environment variable, and webhook route used across the **RevOps n8n Production Pack** (3 Free Atomic Workflows + 12 Pro Workflows).

> **Zero Hardcoded Secrets:** All workflow JSON files reference placeholder credential IDs (`REPLACE_WITH_*_CREDENTIAL_ID`) and `$env.*` variables. After importing into n8n, open each workflow, select your created credential in the node dropdown, and set the environment variables below.

---

## 1. Required & Optional n8n Credentials

| Credential Name (in Pack) | n8n Credential Type | Used By | Setup Notes |
| --- | --- | --- | --- |
| **Slack RevOps Bot** | `slackApi` | Free 01–03, Pro 01–12 | Bot Token Scopes: `chat:write`, `channels:read`, `groups:read`. Add the bot to your alerts/wins channels (`/invite @RevOpsBot`). |
| **OpenAI RevOps API** | `openAiApi` | Free 02, Pro 03, Pro 08, Pro 11 | Standard OpenAI API Key (`gpt-4o-mini` default). Works with OpenAI or any OpenAI-compatible base URL configured in credential settings. |
| **HubSpot OAuth2** | `hubspotOAuth2Api` | Free 03, Pro 04, Pro 09, Pro 10, Pro 11 | Scopes: `crm.objects.contacts.read/write`, `crm.objects.companies.read/write`, `crm.objects.deals.read/write`. |
| **Pipedrive API** | `pipedriveApi` | Pro 05 | Personal API token or OAuth2 app token from Pipedrive Settings -> Personal preferences -> API. |
| **Notion RevOps Integration** | `notionApi` | Free 03, Pro 06, Pro 10 | Internal integration token; share both your **CRM Database** and **Revenue Ledger Database** with the integration. |
| **Gmail RevOps OAuth2** | `gmailOAuth2` | Pro 08, Pro 09 | Google Cloud OAuth2 client with Gmail `gmail.compose` / `gmail.modify` scope. Creates drafts by default for human-in-the-loop safety. |

---

## 2. Environment Variables (`$env.*`)

> **n8n Cloud vs Self-Hosted:**
> - **Self-Hosted (Docker / PM2 / Kubernetes):** Add these to your `.env` or container environment and ensure `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` (default in most setups; if restricted, replace `$env.VAR` with workflow Variables on n8n Pro/Enterprise or static config in a Set node).
> - **n8n Cloud:** Custom `$env.*` variables are available via **Settings -> Variables** (`$vars.*`) on Pro+ plans, or you can paste the channel/database IDs directly into the respective node fields (every `$env.*` expression has a safe fallback literal).

| Environment Variable | Default / Example Value | Used In | Description |
| --- | --- | --- | --- |
| `REVOPS_WEBHOOK_SECRET` | `""` (empty disables check) | Pro 01 | Shared bearer token expected in `x-revops-token` or `Authorization: Bearer <token>`. |
| `REVOPS_PAYMENT_WEBHOOK_SECRET` | `""` (empty disables check) | Pro 10 | Enables signature header presence validation (`stripe-signature` / `webhook-signature`). |
| `REVOPS_SLACK_ALERTS_CHANNEL` | `C000REVOPS` | Free 01–03, Pro 01–12 | Slack channel ID for error alerts and batch audit summaries. |
| `REVOPS_SLACK_HOT_LEADS_CHANNEL` | `C000HOTLEADS` | Pro 07, Pro 08, Pro 09 | Slack channel ID for interactive Tier-A approval cards & demo recovery alerts. |
| `REVOPS_SLACK_WINS_CHANNEL` | `C000REVENUE` | Pro 10 | Slack channel ID for Closed-Won Stripe/Dodo payment notifications. |
| `REVOPS_SLACK_LEADERSHIP_CHANNEL` | `C000EXEC` | Pro 11 | Slack channel ID for Monday 08:30 weekly pipeline digests. |
| `REVOPS_AE_SLACK_IDS` | `U01AEPRIMARY,U02AESECONDARY` | Pro 07 | Comma-separated Slack User IDs for persistent round-robin AE lead assignment. |
| `REVOPS_CRM_TARGET` | `hubspot` | Free 03 | Default CRM branch (`hubspot` or `notion`). |
| `REVOPS_NOTION_CRM_DB_ID` | `REPLACE_WITH_NOTION_DB_ID` | Free 03, Pro 06 | Notion database ID containing `Name` (title), `Email` (email), `Domain` (url), `ICP Score` (number), `Tier` (select), `Stage` (select). |
| `REVOPS_NOTION_REVENUE_DB_ID` | `REPLACE_WITH_NOTION_DB_ID` | Pro 10 | Notion database ID containing `Name` (title), `Email` (email), `Amount` (number). |
| `REVOPS_ICP_TARGET_INDUSTRIES` | `B2B SaaS, FinTech, DevTools...` | Pro 03 | Comma-separated target industries injected into the AI qualification prompt. |
| `REVOPS_COMPANY_VALUE_PROP` | `automating inbound lead enrichment...` | Pro 08 | Core value proposition used by the 3-step AI email sequence drafter. |
| `REVOPS_RESCHEDULE_URL` | `https://cal.com/team/revops/demo` | Pro 09 | Reschedule booking link sent in 15-minute no-show recovery emails. |
| `REVOPS_PRO_02_WORKFLOW_ID` | `REPLACE_WITH_PRO_02_WORKFLOW_ID` | Pro 01 | Workflow ID of imported Pro 02 workflow. |
| `REVOPS_PRO_03_WORKFLOW_ID` | `REPLACE_WITH_PRO_03_WORKFLOW_ID` | Pro 02 | Workflow ID of imported Pro 03 workflow. |
| `REVOPS_PRO_04_WORKFLOW_ID` | `REPLACE_WITH_PRO_04_WORKFLOW_ID` | Pro 03 | Workflow ID of imported Pro 04 workflow. |
| `REVOPS_PRO_07_WORKFLOW_ID` | `REPLACE_WITH_PRO_07_WORKFLOW_ID` | Pro 03 | Workflow ID of imported Pro 07 workflow. |
| `REVOPS_PRO_08_WORKFLOW_ID` | `REPLACE_WITH_PRO_08_WORKFLOW_ID` | Pro 07 | Workflow ID of imported Pro 08 workflow. |
| `REVOPS_PIPEDRIVE_STAGE_QUALIFIED` | `1` | Pro 05 | Numeric Pipedrive Stage ID for `qualified`. |
| `REVOPS_PIPEDRIVE_STAGE_DEMO` | `2` | Pro 05 | Numeric Pipedrive Stage ID for `demo_scheduled`. |
| `REVOPS_PIPEDRIVE_STAGE_PROPOSAL` | `3` | Pro 05 | Numeric Pipedrive Stage ID for `proposal_sent`. |
| `REVOPS_PIPEDRIVE_STAGE_WON` | `4` | Pro 05 | Numeric Pipedrive Stage ID for `closed_won`. |
| `REVOPS_PIPEDRIVE_STAGE_LOST` | `5` | Pro 05 | Numeric Pipedrive Stage ID for `closed_lost`. |
| `REVOPS_DEFAULT_REPLAY_URL` | `""` | Pro 12 | Fallback webhook URL for DLQ replay if incident payload omits `replayUrl`. |

---

## 3. Webhook Endpoints Reference

| Workflow | Method | Path |
| --- | --- | --- |
| Free 01 | `POST` | `/webhook/revops/inbound-validate` |
| Free 02 | `POST` | `/webhook/revops/enrich-score` |
| Free 03 | `POST` | `/webhook/revops/crm-batch-upsert` |
| Pro 01 | `POST` | `/webhook/revops/pro/inbound-lead` |
| Pro 02 | `POST` | `/webhook/revops/pro/enrich-company` |
| Pro 03 | `POST` | `/webhook/revops/pro/qualify-icp` |
| Pro 04 | `POST` | `/webhook/revops/pro/hubspot-sync` |
| Pro 05 | `POST` | `/webhook/revops/pro/pipedrive-sync` |
| Pro 06 | `POST` | `/webhook/revops/pro/notion-sync` |
| Pro 07 (Alert) | `POST` | `/webhook/revops/pro/hot-lead-alert` |
| Pro 07 (Slack Callback) | `POST` | `/webhook/revops/pro/slack-interaction` |
| Pro 08 | `POST` | `/webhook/revops/pro/draft-sequence` |
| Pro 09 | `POST` | `/webhook/revops/pro/calendar-events` |
| Pro 10 | `POST` | `/webhook/revops/pro/payment-webhook` |
| Pro 11 | `POST` | `/webhook/revops/pro/weekly-digest` |
| Pro 12 (Ingest) | `POST` | `/webhook/revops/pro/dlq-ingest` |
| Pro 12 (Replay) | `POST` | `/webhook/revops/pro/dlq-replay` |

---

## 4. Import Order & Global Error Workflow Setup

1. Import **Pro 12** first and note its numeric/string Workflow ID in n8n.
2. Import **Pro 08 -> Pro 07 -> Pro 04 -> Pro 03 -> Pro 02 -> Pro 01** (reverse dependency order so each `Execute Workflow` node maps cleanly to its downstream workflow ID).
3. Import **Pro 05, Pro 06, Pro 09, Pro 10, Pro 11**.
4. In Workflows 01–11, open **Workflow Settings -> Error Workflow** and select **Pro 12 - Global Error Trigger, Dead-Letter Queue & Exponential Replay**.
5. Test with `docs/SAMPLE_PAYLOADS.json` using `curl`.
