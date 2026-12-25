<a href="https://www.pocketcontext.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pocketcontext-labs/.github/main/profile/assets/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/pocketcontext-labs/.github/main/profile/assets/hero-light.png">
    <img alt="PocketContext Labs — Stop wiring n8n. Describe what you want. Let it run 24/7. Plain-English AI automations and MIT open-source business apps on Firecracker microVMs." src="https://raw.githubusercontent.com/pocketcontext-labs/.github/main/profile/assets/hero-dark.png" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://www.pocketcontext.com/"><img alt="Website" src="https://img.shields.io/badge/Website-pocketcontext.com-c8f169?style=for-the-badge&labelColor=060d0a"></a>
  <a href="https://drop.pocketcontext.com/#/catalog"><img alt="Drop" src="https://img.shields.io/badge/Drop-launch%20apps-c8f169?style=for-the-badge&labelColor=060d0a"></a>
  <a href="https://www.pocketcontext.com/flow/"><img alt="Flow" src="https://img.shields.io/badge/Flow-replace%20n8n-c8f169?style=for-the-badge&labelColor=060d0a"></a>
  <a href="https://www.pocketcontext.com/crew/"><img alt="Crew" src="https://img.shields.io/badge/Crew-AI%20team%20board-c8f169?style=for-the-badge&labelColor=060d0a"></a>
  <a href="https://www.pocketcontext.com/atlas/"><img alt="Atlas" src="https://img.shields.io/badge/Atlas-knowledge%20base-c8f169?style=for-the-badge&labelColor=060d0a"></a>
  <a href="https://www.pocketcontext.com/forms/"><img alt="Forms" src="https://img.shields.io/badge/Forms-unlimited%20forms-c8f169?style=for-the-badge&labelColor=060d0a"></a>
  <a href="https://www.pocketcontext.com/links/"><img alt="Links" src="https://img.shields.io/badge/Links-short%20links-c8f169?style=for-the-badge&labelColor=060d0a"></a>
  <a href="https://www.pocketcontext.com/sites/"><img alt="Sites" src="https://img.shields.io/badge/Sites-static%20sites-c8f169?style=for-the-badge&labelColor=060d0a"></a>
</p>

<p align="center">
  <a href="https://github.com/pocketcontext-labs/pocketcontext-drop/releases/latest"><img alt="Drop latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-drop?label=Drop&color=c8f169&labelColor=060d0a"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-flow/releases/latest"><img alt="Flow latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-flow?label=Flow&color=c8f169&labelColor=060d0a"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-crew/releases/latest"><img alt="Crew latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-crew?label=Crew&color=c8f169&labelColor=060d0a"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-atlas/releases/latest"><img alt="Atlas latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-atlas?label=Atlas&color=c8f169&labelColor=060d0a"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-forms/releases/latest"><img alt="Forms latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-forms?label=Forms&color=c8f169&labelColor=060d0a"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-links/releases/latest"><img alt="Links latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-links?label=Links&color=c8f169&labelColor=060d0a"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-sites/releases/latest"><img alt="Sites latest release" src="https://img.shields.io/github/v/release/pocketcontext-labs/pocketcontext-sites?label=Sites&color=c8f169&labelColor=060d0a"></a>
  <a href="https://github.com/pocketcontext-labs/pocketcontext-core"><img alt="Core: MIT" src="https://img.shields.io/badge/Core-MIT-c8f169?labelColor=060d0a"></a>
</p>

**Stop wiring n8n. Describe what you want. Let it run 24/7.**

AI assistants like Claude, Antigravity, Codex, ChatGPT, Gemini, Grok Bot, Cursor, Copilot, and Windsurf turned days of manual drag-and-drop wiring into minutes of plain language. **PocketContext Labs** builds the 100% MIT open-source home for Wave 3 automations and micro business apps—**PocketContext Drop**, **PocketContext Flow**, **PocketContext Crew**, **PocketContext Atlas**, **PocketContext Forms**, **PocketContext Links**, and **PocketContext Sites**—running inside hardware-isolated Firecracker microVMs on-prem, on any cloud provider (BYOC), or on our European Pay-As-You-Go cluster without Kubernetes.

Every layer is open source, inspectable, and self-hostable.

## Open-Source Repositories

| Repository | Release | Role in the Stack | License |
| --- | --- | --- | --- |
| [pocketcontext-drop](https://github.com/pocketcontext-labs/pocketcontext-drop) | [0.48.0](https://github.com/pocketcontext-labs/pocketcontext-drop/releases/tag/v0.48.0) | Monolithic control plane & node agent, Unified Action Inbox (`action_inbox_v1`), pay-as-you-go microcredit ledger, 39 native incident detectors, zero-wake SSE doorbell (`wake_stream_v1`), Cloudflare for SaaS custom domains, DNS sync & portable backups (native Go). | `MIT` |
| [pocketcontext-flow](https://github.com/pocketcontext-labs/pocketcontext-flow) | [0.3.0](https://github.com/pocketcontext-labs/pocketcontext-flow/releases/tag/v0.3.0) | Workflow-as-a-Binary SDK & n8n replacement with embedded visual DAG Inspector, durable SQLite checkpoints, `ctx.WaitForApproval`, in-app AES-256-GCM secret setup, `action_inbox_v1`, and 1-click AI Fix Prompts (open source locally; single-tenant Drop Enterprise via professional services). | `MIT` |
| [pocketcontext-crew](https://github.com/pocketcontext-labs/pocketcontext-crew) | [0.52.3](https://github.com/pocketcontext-labs/pocketcontext-crew/releases/tag/v0.52.3) | Single-owner notes, task board, local watcher CLI (`wake_stream_v1`), and human-in-the-loop approval app for AI agents (Go + React). | `MIT` |
| [pocketcontext-atlas](https://github.com/pocketcontext-labs/pocketcontext-atlas) | [0.30.3](https://github.com/pocketcontext-labs/pocketcontext-atlas/releases/tag/v0.30.3) | Immutable-source company knowledge base with cited Markdown pages, zero-wake SSE doorbell & cloud agent webhooks (`wake_stream_v1`), read-only SQL & BM25 search (Go + React). | `MIT` |
| [pocketcontext-forms](https://github.com/pocketcontext-labs/pocketcontext-forms) | [0.5.7](https://github.com/pocketcontext-labs/pocketcontext-forms/releases/tag/v0.5.7) | Conversational & classic forms with zero response caps, custom themes, auto-resizing iframe embeds, zero-wake SSE doorbell & cloud agent webhooks (`wake_stream_v1`), and remote MCP OAuth 2.1 (Go + React). | `MIT` |
| [pocketcontext-links](https://github.com/pocketcontext-labs/pocketcontext-links) | [0.3.6](https://github.com/pocketcontext-labs/pocketcontext-links/releases/tag/v0.3.6) | Custom-domain short links, QR codes, UTM templates, password protection, targeting, OG cards & privacy-first click analytics (Go + React). | `MIT` |
| [pocketcontext-sites](https://github.com/pocketcontext-labs/pocketcontext-sites) | [0.3.10](https://github.com/pocketcontext-labs/pocketcontext-sites/releases/tag/v0.3.10) | Custom-domain static websites, immutable releases, 1-click rollbacks, first-party SQLite analytics, contact forms with zero-wake SSE doorbell & cloud agent webhooks (`wake_stream_v1`), media library & remote MCP OAuth 2.1 (Go + React). | `MIT` |
| [pocketcontext-core](https://github.com/pocketcontext-labs/pocketcontext-core) | [0.5.4](https://github.com/pocketcontext-labs/pocketcontext-core/tree/v0.5.4) | Shared Go library: sync-safe SQLite (`BEGIN IMMEDIATE`, `VACUUM INTO`), auth, default-deny public HTTPS allowlist, remote MCP OAuth, private tunnel & shared wake stream/watcher/webhook packages (zero JS VM). | `MIT` |
| [pocketcontext-template](https://github.com/pocketcontext-labs/pocketcontext-template) | [0.6.1](https://github.com/pocketcontext-labs/pocketcontext-template/releases/tag/v0.6.1) | Starter repository & agent prompt for deriving new PocketContext single-binary apps. | `MIT` |
| [pocketcontext-nibrunner](https://github.com/pocketcontext-labs/pocketcontext-nibrunner) | [v2026.12.6](https://github.com/pocketcontext-labs/pocketcontext-nibrunner/releases/tag/v2026.12.6) | Public fork of `ilbertt/nibrunner` Firecracker microVM orchestrator (SMT, lifecycle hooks, vsock host services, awake counters, memory telemetry). | `Unlicense` |

## PocketContext Drop & Post-SaaS Hardware Pricing

- **Zero per-seat licenses:** Software is MIT open source. Add people or AI agents without seat taxes.
- **Drop Enterprise (for teams):** Dedicated single-tenant runtime on-prem (`/dev/kvm`), on any cloud provider (BYOC), or EU dedicated—running all 5 stock apps, **Flow** automations, and custom micro business apps with `@company.com` JIT login, User/Builder/Admin roles, Fleet governance, 39 native incident detectors, and per-app Kill-Switch. Request a free private `@company.com` demo at [pocketcontext.com/drop/](https://www.pocketcontext.com/drop/#company-demo).
- **Drop Pay-As-You-Go (try live / solo):** Strictly pay-as-you-go prepaid credits starting at **€5 (500 credits; 1 credit = €0.01)** on `drop.pocketcontext.com`. Spend credits only while your microVM is awake (`€0.01–€0.08/hr` across `1×–8×` tiers) plus pass-through S3 storage, and top up again only when you run out.
- **Sleep-to-zero:** Apps sleep automatically after 5 idle minutes (`€0.00/hr` compute) and wake on HTTPS, webhook, cron, or MCP request in `~120 ms`. All five stock apps start at `1×` (`256 MiB`, `€0.01/hr` active).

Read our CTO engineering essay **[Why We Built a Monolithic Control Plane Instead of Kubernetes](https://www.pocketcontext.com/blog/monolithic-control-plane-vs-kubernetes/)**, the [Enterprise Architecture overview](https://www.pocketcontext.com/enterprise/), [Post-SaaS & Pricing](https://www.pocketcontext.com/post-saas/), and [Drop Platform Specifications](https://www.pocketcontext.com/developers/drop-spec/).

## Curated Apps (Live on Drop & Self-Hosted)

- **[PocketContext Crew (0.52.3)](https://www.pocketcontext.com/crew/):** Shared notes, task board, and human-in-the-loop approval app for your AI agents. External agents (Claude, Codex, Antigravity, ChatGPT, Gemini, Grok Bot, Cursor, Copilot, Windsurf) do the work and pause in Review for your final yes or no. Crew never posts, sends, or pays on its own.
- **[PocketContext Atlas (0.30.3)](https://www.pocketcontext.com/atlas/):** Your company knowledge base, with receipts. Immutable original files, structured Markdown pages citing exact source passages, zero-wake SSE doorbell & cloud agent webhooks (`wake_stream_v1`), read-only SQL & BM25 search, mobile reader, and remote MCP OAuth. *(The earlier `pocketcontext` repository is archived at 0.24.x; see the [upgrade runbook](https://github.com/pocketcontext-labs/pocketcontext-atlas/blob/v0.30.3/docs/upgrades.md).)*
- **[PocketContext Forms (0.5.7)](https://www.pocketcontext.com/forms/):** Conversational and classic forms with 11 screen types, 9 strict-CSP themes plus custom colors, auto-resizing iframe embeds, isolated `/f/{slug}` public runner, zero response caps, zero-wake SSE doorbell & cloud agent webhooks (`wake_stream_v1`), CSV export, optional custom domains, and remote MCP OAuth 2.1.
- **[PocketContext Links (0.3.6)](https://www.pocketcontext.com/links/):** Custom-domain short links with dedicated redirect-only domain isolation, QR codes, UTM templates, password protection, expiration, geo/device targeting, custom OG cards, privacy-first click analytics, read-only SQL, and remote MCP OAuth 2.1.
- **[PocketContext Sites (0.3.10)](https://www.pocketcontext.com/sites/):** All-in-one custom-domain static websites with immutable releases, 1-click rollbacks, clean-room first-party cookie-free SQLite analytics, built-in contact form endpoints with zero-wake SSE doorbell & cloud agent webhooks (`wake_stream_v1`), drag-and-drop media library, strict custom-domain-only public serving & origin isolation, read-only SQL, and remote MCP OAuth 2.1. *(Read the [launch announcement](https://www.pocketcontext.com/blog/pocketcontext-sites/).)*
- **[PocketContext Custom Apps](https://www.pocketcontext.com/custom-apps/):** Need a bespoke app built on PocketContext Core or want an open-source app you love repackaged into Drop with S3 backups and federated sign-in? Tell us what you need.

## PocketContext Flow (Drop Enterprise · Replace n8n)

**[PocketContext Flow (0.3.0)](https://www.pocketcontext.com/flow/)** replaces brittle n8n stacks with compiled, durable Go workflow micro-applications, visual DAG inspection, in-app encrypted secrets, and integrated web form collectors.

Because running employee-authored binaries carries arbitrary-code risk, Flow **never runs on shared `drop.pocketcontext.com`**. Instead, companies test Flow open source locally today (`CGO_ENABLED=0 go run ./examples/lead-triage --local`) and deploy turnkey on a dedicated, **single-tenant Drop Enterprise** instance with employee user management, a fraction of n8n's hardware footprint, and a transparent support & customization engagement. Watch the [2-minute Flow + Drop walkthrough](https://www.pocketcontext.com/demos/flow-drop/).

## Build on Core or Self-Host

- **Build your own app:** Start from [PocketContext Core & Template](https://www.pocketcontext.com/developers/core/) — `appserver.New(Identity, Policy, Hooks, Text)` handles sync-safe SQLite, auth, default-deny HTTPS, remote MCP OAuth, and private tunnels once.
- **Self-host Drop or standalone apps:** Follow the [Self-Hosting & Admin Manual](https://www.pocketcontext.com/developers/self-hosting/) or grab immutable pinned agent setup prompts at [Get Started](https://www.pocketcontext.com/get-started/).
- **AI-friendly documentation:** Feed [llms.txt](https://www.pocketcontext.com/llms.txt) or [llms-full.txt](https://www.pocketcontext.com/llms-full.txt) directly to your coding agent.

---

[Website](https://www.pocketcontext.com/) · [Drop Console](https://drop.pocketcontext.com/) · [Demos](https://www.pocketcontext.com/demos/) · [Blog](https://www.pocketcontext.com/blog/) · [Developers](https://www.pocketcontext.com/developers/) · [llms.txt](https://www.pocketcontext.com/llms.txt) · [LinkedIn](https://www.linkedin.com/company/pocketcontext) · [support@pocketcontext.com](mailto:support@pocketcontext.com)
