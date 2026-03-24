# AI Endpoint Observability & Governance

**A new platform feature + marketplace content for Cylerian**

---

## Problem

Employees and automated workflows are increasingly using AI tools like ChatGPT, Copilot, Claude, coding assistants, internal LLM-powered apps from managed endpoints. MSPs managing these environments currently have a lack of visbility into:

Artifical intelligence is currently one of the biggest innovations that companies want to leverage, whether it be through tools like ChatGPT, Gemini, Copilot, Claude, and internal tools that might be on managed endpoints. Numerous MSPs do not have visiblity into looking at the following inside their environment:

- Which AI tools are running across client endpoints
- Whether sensitive data is being sent to AI providers
- How much AI usage is costing the organization
- Whether AI tool usage complies with industry regulations

## Why This Matters for MSPs

- **New service offering** — "AI Usage Monitoring & Governance" is a line item MSPs can sell to clients today
- **No new tooling** — it's built into the agent and platform they've already deployed
- **Compliance readiness** — industries are starting to regulate AI usage; MSPs can get ahead of it
- **Cost visibility** — clients want to know what AI is costing them; nobody is aggregating this across endpoints yet (could be done across multiple tools)
- **One Integration** — Integration for all AI tools within one unified dashboard

---

## Challenges

- **Encrypted traffic** — agent-side monitoring sees destinations and volumes, not content. Content inspection requires the proxy layer
- **Browser-based AI usage** — the agent sees DNS/SNI for `chat.openai.com` but not what's typed. Full browser monitoring would require extensions, which is a different product surface
- **Rapidly evolving landscape** — new AI tools launch constantly; the marketplace content pack needs regular updates to stay current
- **Latency** — the proxy adds a network hop. Negligible for most use cases but worth measuring for latency-sensitive streaming applications
- **External AI Usage** — this doesn't consider the stance of any potential actors using AI externally, potentially leaking data

Some other things to consider would be that some companies could be running their own models locally, and this would be something that could be another challenge.

---

## Proposal

Extend Cylerian's existing endpoint agent and cloud platform to **detect, monitor, and govern AI tool usage** across managed endpoints. Three layers, each building on the last, that would allow MSPs to provide clients security in AI:

### Layer 1 — Agent-Side Detection (Passive)

Uses the existing Cylerian agent to detect AI activity on endpoints, no new agent required.

**What the agent can already see:**
- **Process monitoring** — detect known AI desktop apps (`chatgpt.exe`, `copilot.exe`, `cursor.exe`, etc.) the same way Application Blocking identifies unapproved software
- **Network destination monitoring** — DNS queries and TLS SNI headers reveal connections to `api.openai.com`, `api.anthropic.com`, `api.mistral.ai`, etc. without decrypting traffic
- **Request/response volume** — packet sizes provide directional estimates of token usage


This layer catches tools the organization doesn't know about or hasn't sanctioned.

### Layer 2 — API Proxy Gateway

For **sanctioned** AI tools, Cylerian offers a proxy service that sits between the organization's applications and AI providers. The organization points their apps at the Cylerian proxy and provides their API keys.

```python
# API endpoint for a custom observability layer
client = OpenAI(api_key="sk-...", base_url="https://proxy.cylerian.com/v1")
```

Because the proxy has plaintext access to requests and responses, it enables:

- **Full prompt and output logging** for audit trails
- **Input scanning** — flag or block prompts containing PII, credentials, prompt injection or internal data before they reach the provider
- **Output scanning** — detect hallucinated credentials, vulnerable code patterns, or sensitive content in responses
- **Exact token counts and cost tracking** per user, per department, per model
- **Rate limiting and budget enforcement** — cap spending by team or client

The proxy can run as a **cloud endpoint** (full visibility) or as a **local service on the customer's infrastructure** (metadata-only telemetry for stricter data residency requirements).

Possible implementation details could be:
- Request arrives at proxy API
- extraction of prompt text, model, temperature, user ID, timestamp
- Scan prompt with possible options
    - spaCy NER for classifying real world objects in text
    - Keyword matching
    - Potential lightweight classifier
    - Regex for things like secrets
    - Prompt injection detection?
- Forward to LLM provider
- Stream response
- Log everything
- Send telemetry to Cylerian

### Layer 3 — Cloud API Integrations

For organizations using managed AI services, Cylerian integrates directly with provider admin/billing APIs:

- **OpenAI** — admin API for token usage and cost per API key
- **Microsoft Copilot** — M365 admin center reporting
- **Anthropic** — usage tracking via console/API
- **Google Vertex AI** — Cloud billing and usage APIs

This provides exact, provider-confirmed usage data without any traffic interception.

### Architecture Flow Diagram
![](architecture.svg)
---

## Dashboard

A unified dashboard aggregating all three layers:

- **AI Discovery** — which unapproved AI tools are running across endpoints (Layer 1)
- **Per-endpoint and per-user usage** — which tools, how often, when
- **Token consumption breakdowns** — by application, user, department, client
- **Estimated and actual cost tracking** — based on published API pricing or exact billing data
- **Org-wide trends** — is AI usage growing? Which departments are heaviest users?
- **Flagged events** — prompts containing PII, policy violations, blocked requests
- **MSP multi-tenant view** — roll up across all managed clients from one dashboard

---

## Marketplace Content

The agent-side detection rules ship as a **marketplace content pack**:

- Detection rules for known AI tool processes and network destinations
- Pre-built dashboard templates for AI usage monitoring
- Alert rules for policy violations (unauthorized AI tools, budget overruns, sensitive data flags)
- Updated regularly as new AI tools emerge

---


## Summary

 AI tools are an uncontrolled surface. This feature extends the same agent architecture and platform philosophy to give MSPs complete visibility and governance over AI usage. It extends on the existing platform, and gives companies unified visiblity over this uncontrolled surface.
