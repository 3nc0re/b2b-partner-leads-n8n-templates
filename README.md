# B2B Partner Leads Datasets & n8n Automation Templates (Klaviyo, Stripe, Shopify, SaaS Outages)

Free sample B2B datasets + ready-to-import **n8n workflow JSON templates** powered by lightweight, browserless (256 MB RAM) Apify Actors.

---

## Free Sample Datasets Included

| Sample File | Preview Rows | Full Directory Size | Full Export + Email Enrichment |
|---|---:|---:|---|
| [`samples/klaviyo_sample_30_agencies.csv`](samples/klaviyo_sample_30_agencies.csv) | 30 agencies | **680+ agencies** | [Klaviyo Partners Directory Scraper + Email Enricher](https://apify.com/instrumental_bin/klaviyo-partners-scraper) |
| [`samples/stripe_sample_30_partners.csv`](samples/stripe_sample_30_partners.csv) | 30 partners | **790+ partners** | [Stripe Partner Ecosystem Scraper + Email Enricher](https://apify.com/instrumental_bin/stripe-partners-scraper) |

### What You Get in the Full Export
- **Klaviyo Partners**: Official partner tier (`Platinum Master`, `Gold Master`, `Elite`), Shopify / Shopify Plus / WooCommerce expertise, regions, industries, ratings, AND optional live website email, phone, and LinkedIn enrichment.
- **Stripe Partners**: Official Stripe certification titles & certified developer headcounts (`totalCertificationsCount`), categories/callouts, supported languages, regions, AND optional live website email, phone, LinkedIn, and GitHub enrichment.

---

## Ready-to-Import n8n Workflows

Import either JSON file directly in n8n (**Workflows -> Import from File**) and set your `APIFY_TOKEN` environment variable:

1. **[`workflows/klaviyo-partners-lead-pipeline.json`](workflows/klaviyo-partners-lead-pipeline.json)**
   - Pulls Shopify Plus Klaviyo agencies in the US with enriched business emails, filters for records with verified emails, and formats rows ready for Google Sheets, HubSpot, Airtable, or Clay.
   - Tip: Swap the actor slug to `instrumental_bin~stripe-partners-scraper` to run the exact same pipeline for Stripe-certified FinTech partners!
2. **[`workflows/saas-outage-alerts-slack.json`](workflows/saas-outage-alerts-slack.json)**
   - Polls OpenAI, Anthropic Claude, GitHub, Cloudflare, Vercel, and Supabase every 15 minutes using [`saas-statuspage-monitor`](https://apify.com/instrumental_bin/saas-statuspage-monitor) (`activeIncidentsOnly: true`) and sends Markdown incident alerts to Slack.

---

## Full Suite of Browserless B2B & AI Data Actors (256 MB RAM)

| Actor | Best For | Link |
|---|---|---|
| **Klaviyo Partners Scraper + Email Enricher** | E-commerce / Shopify agency outreach | https://apify.com/instrumental_bin/klaviyo-partners-scraper |
| **Stripe Partner Ecosystem Scraper + Email Enricher** | FinTech / SaaS partner & integrator leads | https://apify.com/instrumental_bin/stripe-partners-scraper |
| **Shopify Leads, Contacts & Tech Stack Scraper** | Enriching Shopify stores with emails & 35+ apps | https://apify.com/instrumental_bin/shopify-leads-tech-stack-scraper |
| **B2B Website Lead, Contact & Tech Stack Enricher** | Enriching any company domain list (emails, socials, 24+ tools, ATS) | https://apify.com/instrumental_bin/b2b-website-lead-enricher |
| **SaaS Statuspage & Incident Monitor** | Monitoring 21+ AI/Cloud/DevTools statuspages + MTTR | https://apify.com/instrumental_bin/saas-statuspage-monitor |
| **MCP Registry & AI Server Intelligence** | Exporting official MCP Registry servers to JSON/Markdown | https://apify.com/instrumental_bin/mcp-registry-intel |

---

## Quick Python Example

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("instrumental_bin/klaviyo-partners-scraper").call(
    run_input={"platform": "Shopify Plus", "enrichWebsite": True, "maxItems": 100}
)
leads = client.dataset(run["defaultDatasetId"]).list_items().items
print(f"Fetched {len(leads)} enriched Klaviyo Partner agencies")
```

## License

MIT
