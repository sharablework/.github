<div align="center">
  <a href="https://sharable.work">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sharablework/.github/main/assets/sharable-lockup-dark.svg"/>
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sharablework/.github/main/assets/sharable-lockup-light.svg"/>
      <img alt="Sharable" src="https://raw.githubusercontent.com/sharablework/.github/main/assets/sharable-lockup-light.svg" width="280"/>
    </picture>
  </a>

  <h3>Your work, sharable.</h3>
  <p>
    Build real, governed business apps from reusable building blocks - ready for your team, Slack, mobile, and AI agents via MCP. No piles of mystery code. No surprise token bills.
  </p>

  <p>
    <a href="https://sharable.work"><img alt="Website" src="https://img.shields.io/badge/sharable.work-a8329b?style=for-the-badge&logoColor=white"/></a>
    <a href="https://app.sharable.work/sign-up"><img alt="Start building free" src="https://img.shields.io/badge/Start_Building_Free-5d2182?style=for-the-badge&logoColor=white"/></a>
    <a href="https://github.com/sharablework/.github/blob/main/MANIFESTO.md"><img alt="Manifesto" src="https://img.shields.io/badge/Manifesto-ffc45e?style=for-the-badge&logoColor=280f32"/></a>
    <a href="https://sharable.work/docs"><img alt="Docs" src="https://img.shields.io/badge/Docs-2ccdf5?style=for-the-badge&logoColor=280f32"/></a>
    <a href="https://sharable.work/security"><img alt="Security Scanner" src="https://img.shields.io/badge/Security_Scanner-ff5c8a?style=for-the-badge&logoColor=white"/></a>
    <a href="https://x.com/sharablework"><img alt="X @sharablework" src="https://img.shields.io/badge/@sharablework-280f32?style=for-the-badge&logo=x&logoColor=white"/></a>
  </p>
</div>

---

## What is Sharable?

> **New to Sharable?** Read [**The Sharable Manifesto**](https://github.com/sharablework/.github/blob/main/MANIFESTO.md) (or view it at [sharable.work/manifesto](https://sharable.work/manifesto)) for why we exist, our mission, and what makes Sharable, Sharable.

First-wave AI app builders make it easy to generate a prototype, then hand your team 40,000 lines of fragile code that IT won't approve, teammates can't maintain, and AI agents can't safely operate.

**Sharable** takes a different approach:

- **Reusable, self-documenting building blocks** - apps are assembled from maintained primitives backed by open-standard YAML, so they stay sharp and upgrade automatically over time.
- **Ready everywhere your team works** - web, native mobile & App Store publishing, and Slack out of the box (rich unfurls, interactive approvals, Slack Lists).
- **Build from your AI, run with your AI** - BYO-LLM from Claude, ChatGPT, Codex, or Gemini, plus an **MCP server on every app** with human-in-the-loop write proposals.
- **Guardrails without bottlenecks** - platform-enforced Row-Level Security, SSO/SCIM 2.0, policy-based sharing, 3D Spatial Inspect, and an inspectable core you can self-host.
- **Zero token math** - transparent, fixed service pricing for what you actually turn on.

---

## Repositories

| Repository | What it does | License |
| :--- | :--- | :--- |
| [**`sharablework/platform`**](https://github.com/sharablework/platform) | The Sharable platform: governed data plane, Hono API, Builder & App MCP servers, Slack extension, 3D Inspect runtime, CLI, and OpenTofu AWS deploy. | **Fair Source (`FSL-1.1-ALv2`)** core + **`Apache-2.0`** SDKs, schemas & CLI |
| [**`sharablework/scanner`**](https://github.com/sharablework/scanner) | Free standalone security scanner (CLI, Web UI, API & GitHub Action) for vibe-coded apps built with **Lovable, Bolt, v0, Replit, Base44 & Supabase**. Outputs SARIF for GitHub Code Scanning. | **`Apache-2.0`** |
| [**`sharablework/connectors`**](https://github.com/sharablework/connectors) | Official data connectors for **Salesforce, Google Sheets, Airtable, Snowflake & Supabase** with live sync and deterministic local fakes. | **`Apache-2.0`** |
| [**`sharablework/company`**](https://github.com/sharablework/company) | Plain-English guides, API reference, competitor comparisons, `llms.txt`, static site build kit, and `sharable.work`. | **`CC BY-SA 4.0`** docs + **`MIT`** build kit |

---

## Evaluating Sharable alongside other tools?

Different tools win at different jobs. Here is the honest trade-off:

| Tool | Great when you want... | Pick Sharable when you want... | Deep dive |
| :--- | :--- | :--- | :--- |
| **Lovable** | A fast React + Supabase codebase you own and keep prompting | Maintained building blocks, platform-enforced roles, Slack/mobile sharing, and fixed service pricing (no build/run credit burn) | [Sharable vs. Lovable](https://sharable.work/compare/lovable) |
| **Base44** | An all-in-one hosted app builder on its own backend | Apps on the live business data and tools your team already runs, shared in Slack, mobile, and MCP | [Sharable vs. Base44](https://sharable.work/compare/base44) |
| **v0** | Frontend UI and Next.js codebases deployed to Vercel | Governed business apps non-developers can operate safely without owning a frontend repo | [Sharable vs. v0](https://sharable.work/compare/v0) |
| **Retool** | Engineer-owned internal tools with custom React & TypeScript | Reusable building blocks a business team can run itself without per-builder/per-user/AI-credit sprawl | [Sharable vs. Retool](https://sharable.work/compare/retool) |
| **Replit** | A general-purpose cloud IDE for custom software builds | Governed operational apps with open-standard YAML, policy-based sharing, and predictable costs | [Sharable vs. Replit](https://sharable.work/compare/replit) |

Already have a Lovable, Bolt, v0, Replit, or Supabase app in the wild? Audit its RLS policies, exposed endpoints, and auth config in 30 seconds with [**`sharablework/scanner`**](https://github.com/sharablework/scanner) (100% free, Apache-2.0).

---

## Get involved

We love contributions, feedback, and real-world workflow stories:

- **Build a connector (`Apache-2.0`):** Want Stripe, Shopify, HubSpot, Notion, or Linear? Browse [`good first issue` in `sharablework/connectors`](https://github.com/sharablework/connectors/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
- **Add a security check (`Apache-2.0`):** Help make vibe-coded apps safer in [`sharablework/scanner`](https://github.com/sharablework/scanner/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
- **Ask questions or show what you built:** Jump into [GitHub Discussions on `sharablework/platform`](https://github.com/sharablework/platform/discussions).
- **Explore docs & APIs:** [Guides](https://sharable.work/docs/guides) · [Feature Reference](https://sharable.work/docs/reference) · [API & MCP Reference](https://sharable.work/docs/api) · [`llms.txt`](https://sharable.work/llms.txt)
- **Say hello:** [`hello@sharable.work`](mailto:hello@sharable.work) · [`@sharablework`](https://x.com/sharablework)
