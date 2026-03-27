---
name: api-gateway
description: "Connect to 100+ APIs (Google Workspace, Microsoft 365, GitHub, Notion, Slack, Airtable, Stripe, Salesforce, HubSpot, Jira, and more) through a unified API gateway. Requires MATON_API_KEY."
---

# API Gateway

Connect to 100+ APIs through a unified gateway via [Maton](https://maton.ai/).

## Quick Start

1. Get your API key at https://maton.ai/settings
2. Set environment variable: `MATON_API_KEY=your_key`
3. Make requests to the gateway

## Base URL

```
https://api.maton.ai/v1/{service}/{endpoint}
```

**IMPORTANT**: URL path MUST start with the connection's app name.

## Authentication

```bash
curl https://api.maton.ai/v1/slack/chat.postMessage \
  -H "Authorization: Bearer $MATON_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"channel":"C123","text":"Hello"}'
```

## Supported Services (100+)

**Productivity**: Notion, Slack, Jira, Linear, Asana, Monday, Trello, Todoist, ClickUp, Airtable, Coda, Confluence, Google Docs/Sheets/Calendar/Drive

**Communication**: Gmail, Outlook, Microsoft Teams, Twilio, Telegram, WhatsApp Business, Mailchimp, Resend, SendGrid

**CRM & Sales**: Salesforce, HubSpot, Pipedrive, Zoho CRM, Stripe, QuickBooks, Square, WooCommerce

**Development**: GitHub, GitLab, Vercel, Netlify, Sentry, PostHog, Datadog

**AI & Search**: Tavily, Exa, Firecrawl, Brave Search

**Media**: YouTube, Vimeo, Figma

## Examples

**Slack - Post Message:**
```bash
curl -X POST https://api.maton.ai/v1/slack/chat.postMessage \
  -H "Authorization: Bearer $MATON_API_KEY" \
  -d '{"channel":"general","text":"Hello from API Gateway!"}'
```

**GitHub - List Issues:**
```bash
curl https://api.maton.ai/v1/github/repos/owner/repo/issues \
  -H "Authorization: Bearer $MATON_API_KEY"
```

## Rate Limits

- 10 requests per second per account
- Target API rate limits also apply
