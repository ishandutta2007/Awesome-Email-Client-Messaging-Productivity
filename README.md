# Awesome-Email-Client-Messaging-Productivity

## Top Email Client & Messaging Productivity Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Keyboard-First Triage, Shared Inboxes & Self-Hosted AI Email Clients*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Email Client & Messaging Productivity**. These tools help teams and individuals process email faster—covering everything from AI-powered assistants that pre-draft replies and organize inboxes to shared-inbox platforms that turn email into a collaborative workspace.

**Examples** include Superhuman, Front, Missive, Spark Mail, Proton Mail, Fastmail, Hey, Shortwave, Gmail, and Microsoft Outlook (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted email productivity, open-source AI email assistants, and community-driven shared inboxes—ideal for teams seeking data sovereignty, avoiding per-seat AI add-on fees, and maintaining full control over their inbox data. The open-source landscape is genuinely functional: **Inbox Zero** provides a complete AI email assistant and client with self-hosting via CLI , **Macro Mail** offers a keyboard-first workspace combining email, chat, tasks, and AI agents , and **Chatwoot** delivers an MIT-licensed shared inbox for teams moving off Front .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Front](https://front.com/)** | **Shared inbox platform for team email.** Turns shared mailboxes into collaborative workspaces with assignment, internal comments, @mentions, and SLAs. **Starter tops out at 10 seats and Professional at 50**—a friction point as teams grow. Native WhatsApp costs Meta's fees plus an admin charge, and Copilot is a per-seat add-on below Enterprise. | Starter from $25/seat/mo (annual) or $35/mo; Professional from $65/seat/mo (annual) | 14-day free trial (no permanent free plan) | $100M+ ARR; $1.7B valuation (Series D) |
| **[Superhuman](https://superhuman.com/)** | **The keyboard-first email client benchmark.** Built for speed with AI-powered triage, instant replies, and follow-up reminders. Positioned for professionals who live in their inbox and want to move fast without touching the mouse. | Starter from $25/mo (annual) or $30/mo; Business from $33/mo (annual) | No free plan; 1-on-1 onboarding evaluation / refund policy | ~$35M ARR; $825M–$850M peak valuation (acquired by Grammarly in 2025) |
| **[Spark Mail](https://sparkmailapp.com/)** | **Smart email client with AI and team features.** Prioritizes important emails, offers smart inbox categorization, and supports team collaboration on drafts. **No Linux or web version**—Mac, Windows, Android, and iOS only. | Plus from $8.25/user/mo ($99/yr) or $10/mo; Pro from $16.58/user/mo ($199/yr) | Free forever: unlimited accounts, 1-month AI search history, 5 lifetime AI meeting notes, 2 co-authors | ~$15M–$36M+ est. annual revenue (Readdle, bootstrapped) |
| **[Missive](https://missiveapp.com/)** | **Collaborative email and chat for teams.** Combines shared inboxes, internal chat, and task management. Positioned for teams wanting email and messaging in one workspace. | Starter from $14/user/mo (annual) or $18/mo; Productive from $24/user/mo (annual) | 30-day free trial of Productive plan (up to 25 users; no permanent free plan) | ~$5M+ est. ARR (bootstrapped) |
| **[Shortwave](https://www.shortwave.com/)** | **AI-powered email client for Gmail.** Uses AI to summarize threads, draft replies, and organize inboxes. Positioned for individuals and teams wanting AI assistance without switching email providers. | Pro from $18/seat/mo; Business from $30–$45+/seat/mo | Free forever: 90-day search history, limited daily AI quota, max 15 threads/search, branded signature | ~$1.9M est. ARR ($9M raised) |

## Open-Source GitHub Projects

- **[Inbox Zero](https://github.com/elie222/inbox-zero)**  
  **The most complete open-source AI email assistant and client.** **Open source** with a hosted version at getinboxzero.com . **Two parts**: an AI email assistant that works on Gmail or Outlook accounts, and an email client . **AI Personal Assistant** organizes inbox and pre-drafts replies in your tone and style . **AI Rules**: explain in plain English how the AI should handle your inbox . **Reply Zero** tracks emails to reply to and those awaiting responses . **Bulk Unsubscriber** and **Bulk Archiver** for inbox cleanup . **Cold Email Blocker** auto-blocks cold emails . **Email Analytics** tracks activity and trends . **Meeting Briefs** pull context from email and calendar before every meeting . **Smart Filing** saves attachments to Google Drive or OneDrive . **Slack & Telegram Integration** lets you manage your inbox from those apps . **Email client**: fast, split inbox, multiple accounts, team comments; web and desktop open source (Electron), iOS native Swift app (not open source yet but can connect to self-hosted server), Android React Native . **Self-hosting**: `npx @inbox-zero/cli setup` then `start`—requires Docker and Node.js v24+ . **Best for teams wanting a self-hosted AI email assistant** with full control over data and customizable rules.

- **[Macro Mail](https://github.com/macro-inc/macro)**  
  **The most complete open-source workspace combining email, chat, tasks, and AI agents.** **AGPL-3.0**, **5,337 GitHub stars** and growing . **Keyboard-first design**: navigate, triage, and act on messages without touching the mouse . **@mention anything**: people, docs, tasks, channels can be referenced in email and opened in the Macro ecosystem . **Built-in chat**: all communication in one place . **Task management**: tied directly to the inbox for creating actionable items from email . **AI agents**: can take actions inside the workspace—email drafting, automations, tag labeling . **Positioned as an open-source alternative to Superhuman** but with a broader workspace scope . **Best for professionals and teams** who find standard email clients too passive and want AI woven into drafting, summarization, and agent actions throughout the product .

- **[Chatwoot](https://github.com/chatwoot/chatwoot)**  
  **The most mature open-source shared inbox for teams moving off Front.** **MIT licensed** for the core, **37k+ GitHub stars** . **Shared inbox with assignment, internal comments, @mentions**—keeps Front's workflow without plan tiers that cap headcount . **Live chat, email, WhatsApp, Instagram, Facebook, TikTok, Telegram, LINE, and SMS** in a single inbox on every paid plan . **Captain** AI agent and copilot with monthly AI credit allowance instead of per-resolution fees . **Self-hosted Community Edition** runs free on your own servers without AI, voice, or SSO . **Paid plans from $19 per agent** for email, WhatsApp, social channels, and AI . **Best for support and operations teams** wanting a shared inbox with multi-channel coverage and self-hosting options.

- **[Thunderbird](https://github.com/mozilla/releases-comm-central)**  
  **The most mature open-source desktop email client.** **MPL-2.0 licensed**, **free** . **Cross-platform** on Windows, Mac, Linux, and Android; iPhone/iPad in public beta on TestFlight . **Unified inbox** for multiple accounts, **tags** (Important, Work, Personal, To-Do, Later plus custom), **calendar and task integration** with a dedicated Today pane . **Extensions and themes** ecosystem with Add-ons manager . **Thunderbird v128 Nebula** update brought a redesigned card view, accent colors, refreshed icons, streamlined navigation, and improved context menu . **No AI bloat**—privacy-focused, no account required at an editor . **Best for individuals and teams** wanting a proven, privacy-respecting desktop client with no vendor lock-in.

- **[Meron](https://github.com/meron-app/meron)**  
  **Open-source email client with kanban and chat views.** **AGPL-3.0**, **114 GitHub stars** . **Fast and secure** with kanban-style email organization and built-in chat . **Best for teams wanting a visual, kanban-based email workflow** in a lightweight open-source client.

- **[Flectar Mail](https://github.com/flectar/mail)**  
  **Open-source email client built for speed.** **AGPL-3.0**, **1.9k GitHub stars** . **Native performance, instant startup, as little as 20 MB of RAM** . **Best for users wanting a fast, lightweight desktop client** without AI or team features.

### Additional Strong Open-Source Options

- **GizTUI** (MIT) — **AI-powered Gmail terminal client** in Go. Full email operations, AI summarization with Ollama/Bedrock, deterministic rules engine (`:rules`), Slack forwarding, Obsidian ingestion, calendar RSVP . **Privacy-first**: no data leaves your machine except to Gmail and configured integrations . **Best for terminal-centric users** wanting AI email management with local AI options .
- **Nmail** (MIT) — **AI-powered local email client** with IMAP/SMTP, AI sorting/filtering/pre-drafting, daily AI morning brief, CLI agent channel . **All data stays on your machine**; AI uses your own OpenAI-compatible API key or local Ollama . **Trade-off**: UI and docs currently Chinese-only . **Best for privacy-focused users** wanting local AI email management .
- **Agent-Native Mail** (open source) — **Agent-native alternative to Superhuman** for Gmail. Keyboard-first triage, multiple accounts, natural-language auto-triage rules, open/click tracking, Slack queue for teammate review . **Best for developers** wanting a hackable, agent-powered Gmail client .
- **Metis Suite** (AGPL-3.0) — **Open-source mail, calendar, and drive client** connecting Gmail, Microsoft 365, Zoho, IMAP/SMTP, CalDAV, S3, WebDAV, FTP, SFTP with AI assistant, automations, and phishing warnings . **Best for users wanting an all-in-one PIM client** with self-hosting options .
- **Hylki** (AGPL-3.0) — **Fast GNOME-native email client** with three-pane layout, unified inbox, OAuth support . **Best for Linux/GNOME users** wanting a lightweight native client .

**Frameworks for building custom systems**: Choose **Inbox Zero** for a self-hosted AI email assistant with customizable rules , **Macro Mail** for a keyboard-first workspace combining email, chat, tasks, and AI agents , or **Chatwoot** for a shared inbox with multi-channel support . For a proven desktop client without AI, **Thunderbird** remains the mature standard .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Email clients handle sensitive communications and credentials; **self-hosted options keep email data on your infrastructure**, while SaaS platforms transmit data to third parties. Review OAuth scopes and data handling policies before connecting accounts.
- **Tool choice depends on whether you need AI assistance, shared inbox collaboration, or a proven desktop client.** **Inbox Zero is the most complete self-hosted AI email assistant** with customizable rules and a full client . **Macro Mail is the most ambitious workspace** combining email, chat, tasks, and AI agents—but it's a different category from pure email clients . **Chatwoot is the shared-inbox standard** for teams moving off Front, with MIT licensing and self-hosting . **Thunderbird is the mature desktop client** with no AI bloat and strong privacy . **Missive and Front are quote-only SaaS** with seat caps that create friction as teams grow . **Validate whether you need AI triage (Inbox Zero, Shortwave), shared inbox (Chatwoot, Front), or a fast desktop client (Thunderbird, Flectar)** before committing.

---

**Made for professionals, support teams, and organizations building email productivity infrastructure.**  
Let's make email clients and messaging productivity more open, AI-assisted, and privacy-respecting.
