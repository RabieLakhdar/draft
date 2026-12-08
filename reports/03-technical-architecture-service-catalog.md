# Technical Architecture, Stack Evaluation & Top 15 AI Automation Service Catalog

**Author:** Agent 3 — AI Solutions Architect (`worker-agency-a3-architect-r2`)  
**Mission:** Launching an AI Automation & Integration Agency Targeting Moroccan TPE/PME  
**Date:** December 8, 2026  
**FX Convention (per Charter):** `1 USD ≈ 10.0 MAD` | `1 EUR ≈ 10.8 MAD`  
**Evidence Labels:** `[Verified]` = sourced from 2025–2026 official pricing pages, legal texts, or technical documentation | `[Assumption / Estimate]` = engineering/commercial estimate explicitly modeled.

---

## Executive Summary & Architectural Verdict

Launching a high-margin AI automation agency for Moroccan TPE/PMEs does **not** require frontier R&D or expensive enterprise SaaS bloat. It requires a **repeatable, low-COGS, CNDP-compliant integration factory** engineered around three non-negotiable Moroccan realities:

1. **Multilingual & Voice-First Reality:** Moroccan business communication mixes French, Modern Standard Arabic (MSA), Moroccan Darija (in both Arabic script and Latin *Arabizi*), and **WhatsApp voice notes**. Architectures built only on English-centric text prompts fail in production.
2. **Meta's October 1, 2026 WhatsApp Pricing Shock `[Verified]`:** Meta replaced conversation-based pricing with per-message delivery billing in July 2025 and **removed unlimited free 24-hour service replies on October 1, 2026** (Morocco now gets 1,000 free service messages/month per phone number, then **$0.0230 / ~0.23 MAD** per delivered service or utility message, and **$0.0414 / ~0.41 MAD** per marketing message). Naive chatty bots destroy retainer margins; our architecture enforces **consolidated structured replies** and **client direct-billed WABA accounts**.
3. **CNDP Law 09-08 & n8n Licensing Boundaries `[Verified]`:** Sharing one multi-tenant n8n Community instance across clients violates n8n's Sustainable Use License (SUL) if clients get editor access and creates unacceptable cross-client data-leakage risk under Law 09-08. Therefore, our recommended blueprint is a **Silo-per-Client EU/Sovereign Docker Stack** built with **Google Antigravity** as our internal agency build accelerator, **self-hosted n8n + MIT LangGraph** for orchestration, **PostgreSQL + `pgvector`** (via Hetzner EU Docker or Supabase Paris `eu-west-3`) for unified transactional/hybrid-RAG storage, **standardized MCP servers** (Odoo, Sage 100 bridge, YouCan/Shopify, Google/M365), and a **tiered multi-LLM router** (`Gemini 2.5/3.5 Flash` for Darija voice & high-volume extraction, `Mistral Small 4 / Large 3–4 EU` for strict EU residency, and `Claude Sonnet 5.5` for complex French/compliance reasoning).

**Bottom-Line Economics `[Assumption / Estimate]`:**
- **Standard Agency Client Stack COGS (VPS + DB + LLM + Observability):** **300–800 MAD/month** ($30–$80), excluding direct client pass-through Meta WhatsApp fees.
- **Delivery Velocity:** **1.5–3 weeks** per deployment by reusing 75%–90% of standardized n8n templates, LangGraph HITL graphs, and Moroccan MCP connectors built in Antigravity.
- **Technical Gross Margin (Monthly Retainers):** **87%–90%** before engineer support-hour allocation (~65%–75% fully loaded after 2–3 hrs/mo maintenance).

---

## 1. Section 8 — Technical Stack Evaluation

### 1.1 Primary Development Environment: Google Antigravity

| Criterion | Evaluation | Status |
| :--- | :--- | :--- |
| **Role in Architecture** | **Internal Agency Engineering & Delivery Accelerator ONLY** — never used as a client production runtime. | `[Assumption / Estimate]` |
| **Core Capabilities** | Agent-first VS Code-derived IDE + Antigravity 2.0 Manager Desktop (parallel background agents across branches/repos) + `agy` CLI/SDK + built-in Chromium Browser Sub-Agent for automated E2E UI/webhook testing + native MCP server integration. | `[Verified]` |
| **Pricing (Dec 2026)** | Personal Free ($0/mo, weekly quota); **Google AI Pro (~$19.99/mo ≈ 200 MAD/mo)** with 5-hour rolling frontier quotas; **Google AI Ultra (~$99–$199/mo ≈ 990–1,990 MAD/mo)** for sustained parallel multi-agent builds. | `[Verified]` |
| **Agency Leverage** | Allows 1 senior AI Architect + 1 junior integration engineer to scaffold custom MCP connectors, n8n custom nodes, FastAPI/LangGraph microservices, and Next.js HITL approval portals in days instead of weeks — directly enabling **1–3 week delivery SLAs**. | `[Assumption / Estimate]` |
| **Key Risk / Caveat** | Full Pro/Ultra quotas currently tie primarily to personal Google accounts rather than mature Workspace/enterprise org billing & centralized DLP governance. **Mitigation:** Never paste raw client PII/production credentials into Antigravity prompts; always develop against anonymized Moroccan synthetic fixtures (fake ICE/IF/CIN datasets) and store client secrets strictly in per-client vaults. | `[Verified]` (account model) / `[Assumption / Estimate]` (mitigation) |

**Verdict:** **ADOPT as Primary Internal Build Environment** (Google AI Pro at ~200 MAD/seat/mo at launch, upgrading to Ultra only when running 4+ parallel client deliveries).

---

### 1.2 Workflow Orchestration: n8n vs. Make (Self-Hosted vs. Cloud)

| Dimension | n8n Self-Hosted (Community SUL) | n8n Cloud (Frankfurt EU) | Make.com (Core / Pro / Teams) |
| :--- | :--- | :--- | :--- |
| **Pricing `[Verified]`** | **$0 software** + Hetzner CX23/CX33 VPS (€5.49–€8.99/mo ≈ **59–97 MAD/mo**) | Starter: **€20–€24/mo** (216–259 MAD, 2.5k execs); Pro: **€50–€60/mo** (540–648 MAD, 10k execs) | Free (1k credits); Core: **$9–$16/mo** (90–160 MAD); Pro: **$16–$28/mo** (160–280 MAD); Teams: **$29–$51/mo** (290–510 MAD) — base **10k credits/mo** |
| **Billing Meter `[Verified]`** | Unlimited executions (bounded only by VPS CPU/RAM) | **Per workflow execution** (1 run of a 20-node flow = 1 execution) | **Per credit/module op** (1 run of a 20-module flow = 20 credits; empty polling triggers also burn credits!) |
| **Cost at 500 leads/day (15 steps each = 225k ops/mo)** | **~97 MAD/mo** (CX33 8GB RAM VPS) `[Assumption / Estimate]` | ~€100–€120/mo (~1,080–1,296 MAD) (15,000 workflow execs/mo) `[Assumption / Estimate]` | **$250–$400+/mo (~2,500–4,000+ MAD/mo)** for 250k+ credits `[Assumption / Estimate]` |
| **AI / Code / MCP Support `[Verified]`** | Native AI Agent nodes, **MCP Client Tool node**, custom JS/Python code nodes, local file/PDF handling | Identical feature set, managed in EU Frankfurt | Visual routers (0 credits), strong SaaS connectors, weaker custom Python/MCP/vector flexibility |
| **Data Residency & CNDP `[Verified]`** | 100% controlled (EU Frankfurt/Paris or Moroccan Tier III cloud) | Hosted in Frankfurt, Germany (EU — CNDP adequacy list) | EU/US zones available, SaaS multi-tenant |
| **Agency Licensing Trap `[Verified]`** | **Sustainable Use License (SUL):** Agencies CAN build/operate workflows for clients as a hidden backend or on client-owned servers, but **CANNOT** sell multi-tenant SaaS access, white-label n8n, or give clients login access to edit workflows on a shared agency instance. | Compliant when each client owns their n8n Cloud org (agency invited as collaborator) | Compliant per client org; high per-seat/credit scaling cost |

**Verdict:** **STANDARDIZE on Self-Hosted n8n (1 dedicated Docker container/VPS per client, billed to or owned by the client)** for 90% of builds. It delivers **10×–30× lower operational COGS** than Make at SME volumes, preserves clean CNDP isolation, and strictly complies with n8n's SUL because clients never access the n8n editor (they interact only via WhatsApp, Email, ERP, or our lightweight custom HITL approval portal). Use **n8n Cloud Starter (€20/mo)** only for micro-TPE pilots wanting zero DevOps; reserve **Make** strictly for legacy clients who already pay for it.

---

### 1.3 LLM & Speech Stack Evaluation (OpenAI vs. Claude vs. Gemini vs. Open-Weight)

#### Verified December 2026 API Pricing Comparison (Standard Tier, Per 1M Tokens)

| Provider & Model | Input (USD / MAD) | Cached Input (USD / MAD) | Output (USD / MAD) | Batch / Flex Discount | Data Residency / CNDP Fit |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Google Gemini 2.5 Flash-Lite** `[Verified]` | $0.10 / **1.00 MAD** | ~$0.01 / 0.10 MAD | $0.40 / **4.00 MAD** | 50% off | US default; EU via Vertex AI (`europe-west9` Paris) |
| **Google Gemini 2.5 Flash** `[Verified]` | $0.30 / **3.00 MAD** | ~$0.03 / 0.30 MAD | $2.50 / **25.00 MAD** | 50% off | Native audio tokens (~32 tok/sec = ~1,920/min) |
| **Google Gemini 3.5 Flash-Lite** `[Verified]` | $0.30 / **3.00 MAD** | $0.03 / **0.30 MAD** | $2.50 / **25.00 MAD** | 50% off | High-volume extraction & classification |
| **Google Gemini 3.8 Flash** `[Verified]` | $0.75 intro* (**7.50 MAD**) → $1.50 Jan 2027 | $0.075 (**0.75 MAD**) | $3.75 intro* (**37.50 MAD**) → $7.50 Jan 2027 | 50% off | *Introductory pricing ends Dec 31, 2026 |
| **Google Gemini 3.1 Pro Preview** `[Verified]` | $2.00 / **20.00 MAD** (≤200K) | $0.20 / **2.00 MAD** | $12.00 / **120.00 MAD** | 50% off | Complex multimodal PDF/CPS tender analysis |
| **OpenAI GPT-4o-mini** `[Verified]` | $0.15 / **1.50 MAD** | $0.075 / **0.75 MAD** | $0.60 / **6.00 MAD** | 50% off | US default; EU regional endpoint (+10% uplift) |
| **OpenAI GPT-4.1-mini** `[Verified]` | $0.40 / **4.00 MAD** | ~$0.10 / 1.00 MAD | $1.60 / **16.00 MAD** | 50% off | Strong structured JSON / function calling |
| **OpenAI GPT-4.1** `[Verified]` | $2.00 / **20.00 MAD** | $0.50 / **5.00 MAD** | $8.00 / **80.00 MAD** | 50% off | Strong coding & multi-tool orchestration |
| **OpenAI GPT-4o** `[Verified]` | $2.50 / **25.00 MAD** | $1.25 / **12.50 MAD** | $10.00 / **100.00 MAD** | 50% off | Legacy flagship; largely superseded by 4.1/5 |
| **OpenAI o4-mini** `[Verified]` | $1.10 / **11.00 MAD** | $0.275 / **2.75 MAD** | $4.40 / **44.00 MAD** | 50% off | Reasoning tasks (reconciliation, math) |
| **OpenAI GPT-5 nano / 5.4** `[Verified]` | $0.05–$0.10 / **$2.00** | $0.50 (5.4) | $0.40–$0.50 / **$10–$15** | 50% off | +10% regional residency surcharge |
| **Anthropic Claude Haiku 5.5** `[Verified]` | $0.10 / **1.00 MAD** (≤100K) | $0.01 / **0.10 MAD** | $0.50 / **5.00 MAD** | 50% off | Ultra-fast routing; +10% geo lock |
| **Anthropic Claude Sonnet 5.5** `[Verified]` | $2.00 / **20.00 MAD** | **$0.10 / 1.00 MAD** (95% off!) | $10.00 / **100.00 MAD** | 50% off | Best French formal prose & complex compliance |
| **Anthropic Claude Opus 5.5** `[Verified]` | $4.00 / **40.00 MAD** | $0.20 / **2.00 MAD** | $20.00 / **200.00 MAD** | 50% off | Overkill for TPE/PME daily ops; reserve for audits |
| **Mistral Small 4 (EU Paris)** `[Verified]` | $0.15 / **1.50 MAD** | $0.015 / **0.15 MAD** | $0.60 / **6.00 MAD** | 50% off | **Native EU/Paris residency (+10% strict EU)** |
| **Mistral Large 3 / Large 4 (EU)** `[Verified]` | $0.50 / ~$0.70 (**5–7 MAD**) | $0.05–$0.07 | $1.50 / ~$2.10 (**15–21 MAD**) | 50% off | Best price-performance EU-sovereign frontier |
| **DeepSeek V3/R1 (API)** `[Verified]` | ~$0.14–$0.55 | Lower cached | ~$0.28–$2.19 | N/A | **CNDP RED FLAG via China API**; self-host EU only |
| **Atlas-Chat 9B / 27B (Open-Weight)** `[Verified]` | $0 API (GPU host ~€250–€600/mo) | N/A | $0 API | N/A | Top open-weight Darija (`DarijaMMLU` leader) |

#### French + Darija/Arabic Accuracy, Voice Notes & Latency Benchmark Analysis

1. **Formal French Business Workflows (Invoices, Emails, Devis, DGI/CGNC, Legal):**
   - **Winner:** `Claude Sonnet 5.5` (superior diplomatic business French tone, zero anglicisms, rock-solid JSON schema adherence, 95% prompt-cache savings on long SOPs) closely followed by `Mistral Large 3/4` (Paris-native French mastery at 4×–5× lower output cost and native EU residency) `[Assumption / Estimate]` informed by `[Verified]` model capabilities.
2. **Moroccan Darija, Arabizi (`3/7/9`) & Code-Switching (WhatsApp Text):**
   - **Reality Check `[Verified]`:** Global frontier models (`Gemini`, `Claude`, `GPT-4.1/5`) understand French and MSA well, but degrade on dense colloquial Darija idioms and Arabizi unless guided by a **Moroccan Lexicon + 5–8 Few-Shot Prompt Block** cached in the system prompt.
   - **Specialized Open-Weight Option `[Verified]`:** `Atlas-Chat` (9B/27B, Gemma-2 based, built by MBZUAI Paris + AtlasIA) leads open-weight Darija benchmarks (`DarijaMMLU`, `DarijaBench`, `Darija Chatbot Arena`). However, self-hosting a dedicated GPU (24–48GB VRAM) costs **3,000–7,000 MAD/month** `[Assumption / Estimate]`, making it economically irrational for an SME sending <50,000 messages/month. **Use frontier APIs + cached Darija few-shot prompts for TPE/PMEs; reserve self-hosted Atlas-Chat / Mistral Voxtral for sovereign enterprise/telecom contracts.**
3. **WhatsApp Voice Notes (Critical Moroccan Differentiator — 40%–60% of TPE Inbound Traffic `[Assumption / Estimate]`):**
   - **Recommended Production Pattern:**
     - *Primary (Lowest Latency & Cost):* **Gemini 2.5 Flash / 3.5 Flash-Lite native multimodal audio ingestion** (`~1,920 audio tokens/min` `[Verified]` → a 60-second Darija+French voice note costs `<$0.0006` = **0.006 MAD**!) directly returning structured JSON intent + French summary + Darija reply in a single hop (~1.5–2.5s latency).
     - *Sovereign / High-Accuracy ASR Fallback:* **Mistral Voxtral** (actively partnered with Morocco's *Maroc Digital 2030* initiative specifically for Arabic dialect + French/English code-switched ASR `[Verified]`) or fine-tuned **Whisper (`Darija-C`)** `[Verified]` deployed on an EU GPU endpoint when strict EU-only processing is required.

**Verdict — Mandatory Multi-Model Tiered Routing Strategy:**
- **Never hard-code one LLM vendor.** Route through a lightweight **LiteLLM / internal FastAPI Model Gateway**:
  - **Tier 1 (80% of traffic — triage, WhatsApp voice notes, OCR, extraction):** `Gemini 2.5 Flash` (or `Mistral Small 4 EU` when strict EU residency is required).
  - **Tier 2 (15% of traffic — formal French *devis*, RFP/CPS analysis, complex tool orchestration):** `Claude Sonnet 5.5` (with prompt caching) or `Mistral Large 3/4 EU`.
  - **Tier 3 (5% of traffic — batch nightly analytics, evals):** `Batch/Flex API` (50% discount across Gemini/OpenAI/Claude/Mistral).

---

### 1.4 LangChain & LangGraph

- **LangChain (Core Wrappers) — DO NOT USE FOR SIMPLE WORKFLOWS:** Adds heavy dependency bloat, frequent breaking changes, and opaque debugging for linear automations that n8n or direct official SDKs (`google-genai`, `anthropic`, `openai`, `mistralai`) with Pydantic structured outputs execute 3× faster and cleaner `[Assumption / Estimate]`.
- **LangGraph (MIT Open-Source, $0) — ADOPT SELECTIVELY FOR STATEFUL AGENTS `[Verified]`:**
  - Use **self-hosted LangGraph (MIT)** inside a lightweight Python FastAPI microservice **only** when a workflow requires:
    1. Multi-step cyclic reasoning (e.g., *search ERP stock → detect missing SKU → ask sales rep on WhatsApp → wait 4 hours → resume graph → generate PDF devis*).
    2. Durable state persistence using PostgreSQL (`PostgresSaver` checkpointer on the client's existing Postgres DB — $0 extra software license `[Verified]`).
    3. Native **Human-in-the-Loop (`interrupt()`) pauses** for high-stakes actions (issuing invoices, committing ERP stock, replying to angry <3-star reviews).
- **Observability — Langfuse MIT vs. LangSmith `[Verified]`:**
  - **Reject LangSmith Plus ($39/seat/mo + $2.50–$5.00/1k trace overages; self-hosting locked behind Enterprise contracts `[Verified]`)** at agency launch — per-seat pricing penalizes client reviewers and US cloud storage complicates CNDP compliance.
  - **Adopt Self-Hosted Langfuse (MIT Open-Source Core, $0 license, unlimited seats, OpenTelemetry native `[Verified]`)** running on our EU agency operations VPS (strictly separated project keys per client, PII-scrubbed traces).

---

### 1.5 RAG Architectures (Moroccan Bilingual Reality)

Naive "chunk PDF → OpenAI embed → cosine top-5" RAG fails miserably on Moroccan PME documents (CGNC accounting plans, supplier catalogs with SKU codes, DGI tax circulars, scanned PDFs with rubber stamps/*cachets* and bilingual French/Arabic tables).

**Agency Standard Hybrid-RAG Pipeline:**
1. **Multimodal Ingestion & OCR:** Route scanned PDFs, WhatsApp photos of invoices/*bons de livraison*, and Arabic/French tables through **Gemini 2.5 Flash Vision** or **Mistral OCR** into clean Markdown preserving table structure and extracting metadata (`doc_type`, `ice_number`, `date`, `language`, `acl_role`).
2. **Structure-Aware Chunking:** Semantic/markdown-header chunking (400–600 tokens, 15% overlap) + parent-document retrieval so the LLM always sees full pricing tables or contract clauses.
3. **Embeddings Benchmark `[Verified]`:**
   - **French-Dominant Budget Tier:** OpenAI `text-embedding-3-small` (`$0.02 / 1M tokens` ≈ **0.20 MAD/1M**, truncated via Matryoshka MRL to `512` dims to cut Postgres RAM by 66%).
   - **Bilingual Arabic + French / Sovereign Tier (Recommended Default for RAG Services):** **`BAAI/bge-m3`** (MIT open-weight, 568M params, 8,192-token window, native **dense + sparse + ColBERT** retrieval, $0 API token fees, strong Semitic root morphology + French alignment `[Verified]`) hosted on a shared EU CPU/light-GPU inference container, or `mistral-embed` / `gemini-embedding-001` when zero-ops managed API is preferred.
4. **Hybrid Search + Reranking in PostgreSQL:** Combine `pgvector` HNSW cosine similarity + PostgreSQL `tsvector` BM25-style full-text search (for exact ICE, invoice numbers, SKU codes) via **Reciprocal Rank Fusion (RRF)**, followed by a lightweight cross-encoder reranker and mandatory **strict citation grounding** (if top chunk score < threshold, refuse to guess and escalate to human).

---

### 1.6 PostgreSQL + `pgvector` & Supabase

| Stack Option | Verified 2026 Pricing | Best Fit | Architectural Notes |
| :--- | :--- | :--- | :--- |
| **Self-Hosted PostgreSQL 16 + `pgvector`** (Docker on Client Hetzner/OVH/Inwi VPS) | **$0 DB license** (included inside client's €5.49–€16.49/mo VPS ≈ **59–178 MAD/mo**) `[Verified]` | **Default for 75% of TPE/PME clients** (Services #1–#5, #8, #13) | Single database handles operational state, `pgvector` HNSW embeddings, `tsvector` hybrid search, AND LangGraph `PostgresSaver` checkpoints. Eliminates Pinecone/Qdrant sprawl. |
| **Supabase Pro (Managed EU — Paris `eu-west-3` or Frankfurt `eu-central-1`)** | **$25/mo (~250 MAD/mo)** per org (includes $10 credit covering Micro 1GB RAM; Small 2GB = +$5/mo; Medium 4GB = +$50/mo; 8GB disk, 100K MAU, 7-day daily backups; Team = $599/mo) `[Verified]` | **Business/Advanced clients needing a Web Portal + Auth/RBAC + Storage** (Services #6, #11, #12, #14) | **Paris `eu-west-3`** delivers ~35–45ms RTT from Casablanca `[Assumption / Estimate]`, native EU residency, built-in `pgvector`, Row-Level Security (RLS), Auth/JWT, and instant REST/Realtime APIs for Next.js HITL approval portals. |

**Critical Anti-Pattern to Avoid:** Never place 15 different regulated Moroccan clients inside one shared $25 Supabase Pro database relying solely on application-layer `WHERE tenant_id = ?` filters. Always enforce **separate databases/containers per client** (or dedicated Supabase projects per Business/Advanced client) plus PostgreSQL RLS as defense-in-depth.

---

### 1.7 WhatsApp Business API (Morocco Rate Card & Engineering Strategy)

Meta transitioned from 24-hour conversation billing to **per-message delivery pricing** on July 1, 2025, and tightened free tiers **effective October 1, 2026** `[Verified]`. Morocco (`+212`) operates on a standalone country rate card:

| Message Category | Use Case | Meta Morocco Rate (USD) `[Verified]` | Approx. MAD (`10 MAD/USD`) | October 1, 2026 Billing Rule `[Verified]` |
| :--- | :--- | :---: | :---: | :--- |
| **Inbound (User → Business)** | Customer texts, voice notes, photos | **$0.0000** | **0.00 MAD** | Always 100% free |
| **Service (Free-Form Reply)** | Replies inside 24h customer window | **$0.0230** *(after free tier)* | **~0.23 MAD** | **First 1,000 delivered/month per phone number are FREE**; billed per message thereafter! |
| **Utility Template** | Order confirmations, RDV reminders, invoice alerts | **$0.0230** *(volume discounts >100k: 5%–25%)* | **~0.23 MAD** | **Billable even inside an open 24h window** since Oct 1, 2026 |
| **Authentication Template** | OTP verification | **$0.0230** | **~0.23 MAD** | Billed per delivered message |
| **Auth — International** | OTPs from eligible foreign businesses | **$0.0811** | **~0.81 MAD** | Avoid by registering Moroccan legal entity WABA |
| **Marketing Template** | Promos, reactivation campaigns | **$0.0414** | **~0.41 MAD** | Always billed per delivered message |
| **Click-to-WhatsApp Ad Entry** | Leads from FB/IG Click-to-WhatsApp ads | **Exempt (72h window)** | **0.00 MAD** | 72-hour free entry window for ad-initiated chats |

**4 Mandatory Engineering Rules for WhatsApp in Morocco:**
1. **Direct Meta Cloud API Only (Zero BSP Markup):** Connect n8n/FastAPI directly to Meta's Cloud API Graph endpoint. Avoid WATI/Respond.io/360dialog markups ($39–$150+/mo ≈ 390–1,500 MAD/mo) unless a client specifically demands a 10-agent human team inbox (in which case deploy self-hosted **Chatwoot MIT** on the client VPS for 0 MAD license fee!).
2. **Client-Owned WABA & Direct Billing:** Every client connects their own Meta Business Portfolio + corporate card (*carte affaires* / *dotation technologique* / e-commerce card) so Meta charges are a **direct pass-through**, never an uncapped agency COGS liability.
3. **Message Consolidation Pattern:** Never emit 4 separate chat bubbles ("Salam!", "Let me check...", "Here is the price...", "Would you like to book?"). Buffer rapid customer messages (5–8 second debounce window) and reply with **1 consolidated message + interactive reply buttons/list** — cutting post-1,000 Meta fees by **70%–80%** `[Assumption / Estimate]`.
4. **Click-to-WhatsApp Ad Synergy:** For Real Estate (#5), Clinics (#4), and Hospitality (#7), trigger automation off Meta Click-to-WhatsApp ads to exploit the **72-hour free messaging window** `[Verified]`.

---

### 1.8 Model Context Protocol (MCP) Integrations

MCP (now stewarded by the Agentic AI Foundation under the Linux Foundation `[Verified]`) acts as the standardized "USB-C" bridge between our AI orchestrators (n8n's native *MCP Client Tool* node and LangGraph MCP adapters `[Verified]`) and Moroccan SME software.

**Our Agency's Strategic IP — The Reusable Moroccan SME MCP Server Library `[Assumption / Estimate]`:**
Instead of writing brittle point-to-point webhooks for every client, we build 5 standardized, containerized MCP servers once in Antigravity and reuse them across all 15 services:
1. **`mcp-odoo`:** Connects to Odoo 18/19/20 via modern JSON-2 REST API `[Verified]` (`res.partner`, `sale.order`, `account.move`, `crm.lead`, `stock.quant`) with strict `READ_ONLY` vs. `DRAFT_WRITE` scoped API keys and 100KB payload pagination guards.
2. **`mcp-sage100-bridge`:** Moroccan PME game-changer. Because legacy on-premise **Sage 100c / Sage Comptabilité** lacks modern REST APIs `[Verified]`, we deploy a lightweight outbound-only WireGuard agent on the client's Windows server exposing **read-only SQL Server views + validated staging CSV/import queues** via MCP (never direct unvalidated SQL writes into Sage ledger tables!).
3. **`mcp-morocco-ecom`:** Standardized connector for **YouCan**, Shopify, WooCommerce, plus Moroccan Cash-on-Delivery couriers (Cathedis, Ozons, Amana, CTM Messagerie).
4. **`mcp-workspace-m365`:** Scoped OAuth2 connector for Google Workspace (Gmail, Drive, Sheets, Calendar) and Microsoft 365 (Outlook, SharePoint, Excel).
5. **`mcp-dgi-compliance`:** Deterministic validation tools (non-LLM Python logic!) verifying Moroccan **ICE** (15-digit format), **IF**, **TVA rates (0%/7%/10%/14%/20%)**, and **Law 69-21** 60/120-day overdue penalty math (`BAM policy rate + 0.85%/month`).

---

### 1.9 Cloud vs. Self-Hosted Deployment Matrix

| Deployment Tier | Target Moroccan Segment | Infrastructure Stack | Verified / Est. Monthly Infra Cost | Latency from Casablanca | CNDP Posture |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Tier A: Lean EU Self-Hosted (Default — 75% of clients)** | TPE & Standard PMEs (E-com, Real Estate, B2B, Hospitality) | Dedicated **Hetzner Cloud** (`fsn1`/`nbg1` Germany) or **OVHcloud/Scaleway** (Paris) CX23–CX33 VPS + Docker Compose (n8n + FastAPI/LangGraph + Postgres/`pgvector` + Caddy + Restic backup) | **€5.49–€16.49/mo (~59–178 MAD/mo)** `[Verified]` + ~20 MAD encrypted S3 backup | ~35–55 ms `[Assumption / Estimate]` | **EU Adequacy Country** (CNDP Délib. 236-2015, Art. 43) + Client F118 filing |
| **Tier B: Managed EU PaaS (15% of clients)** | Growth PMEs wanting Web Portals + zero DB ops | **Supabase Pro Paris (`eu-west-3`)** ($25/mo) + **n8n Cloud Frankfurt** (€20–€50/mo) or Coolify on OVH Paris | **470–850 MAD/mo** `[Verified]` | ~35–45 ms `[Assumption / Estimate]` | **EU Adequacy Country** + SOC2/ISO 27001 managed DB + Client F118 filing |
| **Tier C: Moroccan Sovereign Cloud / On-Prem (10% — Regulated)** | Medical Clinics, Labs, Legal/Notaries, Financial Services, Public Sector | **Inwi Business Sovereign Cloud**, **Orange Maroc Business Cloud**, or **N+ONE Datacenters** (Tier III Casablanca/Nouaceur/Rabat, ISO 27001 `[Verified]`) + EU Mistral or local open-weight GPU | **1,200–3,500+ MAD/mo** (custom enterprise quote `[Verified]`; price `[Assumption / Estimate]`) | **<10 ms** `[Assumption / Estimate]` | **100% In-Country Data Residency** — eliminates cross-border storage transfer under Art. 43/44! |

---

## 2. Reference Architecture, Security & CNDP Law 09-08 Blueprint

### 2.1 End-to-End Reusable Reference Architecture

```mermaid
flowchart TB
    subgraph CH["1. Client Channels (Morocco +212)"]
        WA["WhatsApp Cloud API<br/>(Text + Darija Voice Notes + Invoice Photos)"]
        EM["Email / IMAP & Web Forms<br/>(Mubawab, Avito, YouCan, Shopify)"]
        PORTAL["Lightweight Client Portal<br/>(Next.js + Supabase Auth / HITL Queue)"]
    end

    subgraph EDGE["2. Edge Security & CNDP Privacy Gateway (Per-Client Isolated Container)"]
        TLS["Caddy / Cloudflare TLS 1.3 + Webhook HMAC Verify + Rate Limiter"]
        PII["Deterministic PII Redaction & Tokenization Proxy<br/>(Masks CIN, IBAN, Phone, Full Name before any non-EU API)"]
    end

    subgraph ORCH["3. Hybrid Orchestration Plane (Client Silo)"]
        N8N["Self-Hosted n8n (SUL Compliant — Headless)<br/>Triggers, Debounce, Crons, Webhooks, Simple Flows"]
        LG["FastAPI + LangGraph (MIT)<br/>Stateful Multi-Turn Agents, Interrupt() HITL, Eval Checks"]
    end

    subgraph MCP["4. Standardized MCP Tool Plane (RBAC Scoped)"]
        M_ODOO["mcp-odoo<br/>(JSON-2 API)"]
        M_SAGE["mcp-sage100-bridge<br/>(WireGuard Read/Stage)"]
        M_ECOM["mcp-morocco-ecom<br/>(YouCan/Shopify/Couriers)"]
        M_DGI["mcp-dgi-compliance<br/>(ICE/TVA/Law 69-21 Math)"]
    end

    subgraph AI["5. Tiered Model Router & Cost Circuit Breaker"]
        ROUTER["LiteLLM / Internal Router<br/>Per-Client Monthly Budget Hard Cap + Fallback"]
        T1["Tier 1: Gemini 2.5/3.5 Flash<br/>(Darija Voice + OCR + Fast JSON)"]
        T2["Tier 2: Claude Sonnet 5.5<br/>(95% Cached French/Complex Logic)"]
        T3["Tier 3: Mistral Small 4 / Large 3–4 EU<br/>(Strict EU Paris Residency / Voxtral ASR)"]
    end

    subgraph DATA["6. Client-Isolated Data & Hybrid RAG Plane"]
        PG["PostgreSQL 16 + pgvector (HNSW) + tsvector<br/>Operational State + Hybrid RAG + LangGraph Checkpoints + RLS"]
        EMB["BGE-M3 (AR/FR) / text-embedding-3-small"]
        BKP["Encrypted Daily Restic Backups (AES-256 EU/MA Object Storage)"]
    end

    subgraph OBS["7. Observability, Audit & HITL Governance"]
        LF["Self-Hosted Langfuse (MIT)<br/>Traces, Latency, Cost/Client, Eval Scores"]
        ALERT["Uptime Kuma + WhatsApp/Slack Ops Alerts"]
        HITL["Human Approval Gate<br/>(Writes > 5,000 MAD, External Legal/Invoice Commits, Conf < 0.80)"]
    end

    WA & EM & PORTAL --> TLS --> PII
    PII --> N8N
    N8N <--> LG
    N8N & LG <--> M_ODOO & M_SAGE & M_ECOM & M_DGI
    N8N & LG --> ROUTER --> T1 & T2 & T3
    LG & N8N <--> PG
    EMB --> PG
    PG --> BKP
    N8N & LG --> LF & ALERT
    LG -.->|"Interrupt() Pause"| HITL
    HITL -.->|"Approve / Edit"| PORTAL & WA
```

#### ASCII Reference Diagram (Terminal-Safe Summary)

```text
[WhatsApp Voice/Text | Email | YouCan/ERP | Client HITL Portal]
                         │
                         ▼ (TLS 1.3 + HMAC + Rate Limit)
┌─────────────────────────────────────────────────────────────────────────┐
│ DEDICATED CLIENT SILO (1 Docker Stack / VPS per Client — EU or Morocco) │
│                                                                         │
│  [PII Redaction Proxy] ──► [n8n Headless] ◄──► [LangGraph FastAPI MIT]  │
│         (Strips CIN/IBAN)        │                       │              │
│                                  ▼                       ▼              │
│                        [MCP Tool Servers]      [Tiered LLM Router]      │
│                        • mcp-odoo (RBAC)       • T1: Gemini Flash (Audio│
│                        • mcp-sage (WireGuard)  • T2: Claude Sonnet 5.5  │
│                        • mcp-ecom / mcp-dgi    • T3: Mistral EU (Paris) │
│                                  │             [Budget Circuit Breaker] │
│                                  ▼                                      │
│            [PostgreSQL 16 + pgvector (HNSW) + tsvector + RLS]           │
│            (Operational DB + Hybrid RAG + LangGraph Checkpoints)        │
└──────────────────────────────────┬──────────────────────────────────────┘
                                   │ (PII-Scrubbed OTel Traces)
                                   ▼
      [Agency Ops Plane: Self-Hosted Langfuse MIT + Uptime Kuma + Alerts]
```

---

### 2.2 Multi-Client Isolation, Security & RBAC Controls

1. **Silo-per-Client Isolation (Mandatory Default):**
   - Each client runs on an isolated **Hetzner/OVH VPS (or dedicated Docker network + separate PostgreSQL instance + separate AES-256 encryption key)** managed via GitOps/Terraform + Coolify/Docker Compose.
   - **Why this beats shared multi-tenant SaaS for a Moroccan agency:** (a) Zero risk of cross-client RAG chunk leakage between competing Moroccan companies; (b) 100% compliant with n8n's Sustainable Use License; (c) Clean CNDP legal boundary (client owns/controls their dedicated instance); (d) Instant offboarding via 1-command encrypted archive & `docker volume rm`.
2. **Granular RBAC & Least-Privilege MCP Scopes:**
   - **3-Tier Tool Permission Model:**
     - `L0 — READ_ONLY`: Search stock, read invoice status, query RAG SOPs (autonomous).
     - `L1 — WRITE_DRAFT`: Create draft *Devis*, draft Sage/Odoo journal entries, draft Google review replies (autonomous, non-binding).
     - `L2 — WRITE_COMMIT`: Send binding quotes/invoices, execute payments, modify posted accounting entries, send bulk WhatsApp marketing templates (**HARD-BLOCKED without Human-in-the-Loop approval**).
   - **Secrets Management:** Per-client environment secrets stored in self-hosted **Infisical** or encrypted `.env` KMS — never hardcoded in n8n JSON exports or Git repos.
   - **On-Premise ERP Tunneling:** Outbound-only **WireGuard VPN** (no open inbound firewall ports at the client's Casablanca/Tangier office!) for Sage 100c / local SQL bridges.
3. **Observability, Guardrails & Human-in-the-Loop (HITL):**
   - **Cost Circuit Breaker:** Hard monthly LLM & WhatsApp spend alerts at **75%** and automatic graceful degradation (fall back to human handoff / Tier-1 Flash-Lite) at **100%** so a WhatsApp spam flood or prompt loop can never generate a surprise 10,000 MAD API invoice.
   - **Confidence & Hallucination Guardrails:** Every financial calculation (TVA, totals, Law 69-21 penalties) is executed by **deterministic Python tools (`mcp-dgi-compliance`)**, NEVER by LLM mental math. RAG responses enforce source-chunk citation checks and escalate to human staff if retrieval similarity < `0.72` or LLM self-assessed confidence < `0.80`.
   - **Immutable Audit Trail:** Every AI decision, input hash, tool call, human approval timestamp, and approver ID is logged in `audit_events` (PostgreSQL append-only table) + Langfuse traces for 12 months.

---

### 2.3 Moroccan Law 09-08 & CNDP Compliance Blueprint `[Verified]`

Moroccan **Law n° 09-08** (Dahir n° 1-09-15 of February 18, 2009), enforced by the **CNDP** (*Commission Nationale de Contrôle de la Protection des Données à Caractère Personnel*), carries **criminal and financial penalties** for undeclared processing or unauthorized cross-border transfers `[Verified]`. Our agency builds CNDP compliance into our architecture as a **competitive moat** against amateur freelancers:

| Law 09-08 Requirement | Legal Rule `[Verified]` | Our Technical & Contractual Implementation |
| :--- | :--- | :--- |
| **Role Split (Art. 1, 23–24)** | Client is *Responsable du Traitement* (Data Controller); Agency is *Sous-Traitant* (Data Processor). | Mandatory **Data Processing Addendum (*Contrat de Sous-Traitance*)** signed before kickoff defining security measures, confidentiality, and data deletion on termination. |
| **Prior Declaration vs. Prior Authorization (Art. 12)** | Standard commercial/CRM/HR files require *Déclaration préalable*; **Sensitive data (health/medical clinics, biometric, genetic, legal offenses)** requires **Prior Authorization (*Autorisation préalable*)**. | Onboarding gate: Agency supplies a pre-filled technical architecture annex (`Annexe Technique CNDP`) so the client (or their legal counsel) submits/updates their CNDP declaration before production go-live. |
| **Cross-Border Transfers — Adequacy List (Art. 43 & Délib. 236-2015)** | EU member states (France, Germany, etc.) are recognized on CNDP's adequacy list, **BUT transferring data to EU clouds STILL requires prior CNDP notification (Formulaire F118)** tied to an approved base processing file. | Default hosting in **France (Paris) or Germany (Frankfurt)** + **Formulaire F118 technical pack** handed to client. |
| **Cross-Border Transfers — Non-Adequate Countries e.g. US / China (Art. 44)** | Transfers to non-adequate countries (US LLM APIs, China DeepSeek API) are **prohibited by default** unless covered by: (a) express consent of the data subject, (b) contract execution necessity, or (c) express CNDP authorization with contractual safeguards. | **3-Layer Defense:** (1) Ban China-hosted APIs completely; (2) Route PII-heavy workloads to **Mistral AI EU (Paris)** or **Vertex AI `europe-west9` (Paris)** / **Azure OpenAI France Central** with Zero-Data-Retention (ZDR); (3) For US-hosted Claude/OpenAI calls, pass payloads through our **deterministic PII Redaction Proxy** (replacing names, CIN, phone, IBAN with synthetic tokens `[PII_1]` locally in EU/Morocco before inference, re-hydrating locally after response!). |
| **Regulated / Health Verticals (Clinics, Finance, Public)** | Highest CNDP enforcement risk (sensitive health data under Art. 1 & 12). | Deploy **Tier C Moroccan Sovereign Cloud (Inwi / Orange Maroc / N+ONE)** for database + WhatsApp logs, paired with zero-PII anonymized prompts or EU Mistral ZDR endpoints. |

---

## 3. Section 6 — Top 15 Prioritized AI Automation Services Catalog

### Positioning & Pricing Methodology
- **Anti-Chatbot Positioning:** Every service is sold as a **revenue-generating, cash-accelerating, or headcount-saving operational system** — never a generic "FAQ widget."
- **Delivery Target:** All 15 services are engineered for **1–3 week deployment** using our reusable Antigravity + n8n + LangGraph + MCP templates.
- **Cost & Margin Definitions `[Assumption / Estimate]`:**
  - *Infra & LLM Costs (MAD/mo):* Agency-borne monthly technical COGS (dedicated EU VPS/DB slice + LLM API tokens + OCR/embeddings + Langfuse ops share). **Meta WhatsApp Cloud API delivery fees are billed directly to the client's own WABA card (pass-through)** — estimated client pass-through is noted in footnotes so Agent 5 has full transparency.
  - *Gross Margin %:* Pure monthly recurring technical margin = `(Monthly Maintenance MAD − Monthly Infra & LLM Cost MAD) ÷ Monthly Maintenance MAD`. *(Note: Loaded margin after ~2–3 hrs/mo engineer support is modeled in Section 4 challenges.)*
  - *Potential Recurring Revenue:* Shown as **Annual Recurring Revenue (ARR) per client** and **10-client vertical ARR potential** (`Monthly × 12 × 10`).

### Master Catalog Table (Ranked by Commercial Viability, Speed-to-Cash & Reusability)

| # | Service Name & Wave | Customer Problem | Proposed Solution (Measurable Outcome) | Target Industry | Dev Time | Impl. Price (MAD) | Monthly Maint. (MAD) | Infra & LLM Cost (MAD/mo) | Gross Margin % (Tech) | Potential Recurring Revenue | Reusability Across Clients |
| :-: | :--- | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :-: |
| **1** | **COD Order Confirmation & RTO Delivery Recovery Engine** *(Wave 1)* | Moroccan e-com suffers 30%–45% Cash-on-Delivery returns/fake orders and high manual call-center cost. | Automated Darija/FR WhatsApp text + voice-note confirmation within 60s of order, GPS/address verification, courier sync (Cathedis/Ozons/Amana), and failed-delivery rescheduling. *Outcome: +10–15 pts delivery rate.* | E-Commerce (YouCan, Shopify, WooCommerce) | **1.5–2 wks** | **15,000 MAD** ($1.5k) | **3,500 MAD** ($350) | **350 MAD*** | **90%** | **42k MAD/yr** per client (**420k MAD/yr** @ 10 clients) | **95%** *(Plug-and-play YouCan/Shopify MCP)* |
| **2** | **Supplier Invoice OCR, ICE/IF Validator & Sage/Odoo Pre-Accounting** *(Wave 1)* | Fiduciaires & PMEs waste 15–30 hrs/wk manually keying French/Arabic invoices & fixing TVA/ICE errors before SIMPL-TVA. | WhatsApp/Email/Drive invoice capture → Gemini Vision OCR → deterministic `mcp-dgi-compliance` ICE/IF/TVA/duplicate check → auto-export to Odoo/Sage 100 staging (HITL review for exceptions). *Outcome: -75% entry time.* | Fiduciaires (Accounting Firms) & Distribution PMEs | **2 wks** | **22,000 MAD** ($2.2k) | **4,500 MAD** ($450) | **550 MAD** | **88%** | **54k MAD/yr** per client (**540k MAD/yr** @ 10 clients) | **85%** *(Standard CGNC & Sage/Odoo schemas)* |
| **3** | **Law 69-21 Accounts Receivable & Payment-Term Compliance Engine** *(Wave 1)* | Late B2B payments crush SME cash flow and trigger non-deductible DGI fines (BAM rate + 0.85%/mo) on mandatory quarterly 2026 declarations `[Verified]`. | Syncs aging ledger from Odoo/Sage/Excel; runs graduated FR/Darija WhatsApp + Email dunning (J-7, J+1, J+15, J+30); flags >60/120-day Law 69-21 exposure; drafts quarterly SIMPL declaration pack for *expert-comptable*. *Outcome: -15 to -25 days DSO.* | B2B Wholesale, Import-Export, BTP, Industrial PMEs (CA > 2M MAD) | **2 wks** | **20,000 MAD** ($2.0k) | **4,000 MAD** ($400) | **400 MAD*** | **90%** | **48k MAD/yr** per client (**480k MAD/yr** @ 10 clients) | **90%** *(Universal Moroccan Law 69-21 rules)* |
| **4** | **Real Estate Lead Qualification, Darija Voice Intake & Visit Scheduler** *(Wave 1)* | Agencies lose 40%+ of Mubawab/Avito/Meta leads due to >2-hour response delays and unscreened tire-kickers. | <60s WhatsApp response to portal/ad leads (72h free ad window `[Verified]`), qualifies budget/city/bank mortgage vs. cash via FR/Darija voice & text, logs structured CRM lead, books viewing slot. *Outcome: 2×–3× qualified visits.* | Real Estate Agencies & *Promoteurs Immobiliers* | **1.5 wks** | **15,000 MAD** ($1.5k) | **3,500 MAD** ($350) | **380 MAD*** | **89%** | **42k MAD/yr** per client (**420k MAD/yr** @ 10 clients) | **90%** *(Standard Mubawab/Meta/CRM flow)* |
| **5** | **Clinic & Dental Appointment Booking, Voice Triage & No-Show Killer** *(Wave 1 — CNDP Tier C option)* | Receptionists drown in WhatsApp voice notes; 20%–30% patient no-shows leave costly doctor chairs empty. | 24/7 WhatsApp Darija/FR booking & FAQ (non-clinical triage), automated J-1 & H-3 reminders with 1-tap confirm/reschedule, automatic waitlist backfill on cancellations. *Outcome: -40% no-shows.* | Private Medical/Dental Clinics, Labs, Aesthetic Centers | **1.5–2 wks** | **16,000 MAD** ($1.6k) | **3,500 MAD** ($350) | **450 MAD*** *(+800 MAD if Tier C MA cloud)* | **87%** | **42k MAD/yr** per client (**420k MAD/yr** @ 10 clients) | **88%** *(Calendar + WA booking template)* |
| **6** | **B2B RFQ / *Devis* Generation & Catalog Pricing Assistant** *(Wave 2)* | Sales teams take 24–48h to quote messy WhatsApp/email/PDF item lists across 1,000+ SKUs, losing deals to faster rivals. | Parses messy FR/Darija item requests, hybrid-RAG matches SKUs & live stock/margin rules in Postgres/Odoo, outputs branded PDF *Devis* into 1-click LangGraph manager HITL approval queue. *Outcome: Quote time 48h → 5 min.* | BTP Materials, Industrial Supply, Auto Parts, Print/Packaging | **2.5–3 wks** | **28,000 MAD** ($2.8k) | **5,500 MAD** ($550) | **650 MAD** | **88%** | **66k MAD/yr** per client (**660k MAD/yr** @ 10 clients) | **75%** *(Reusable RAG+PDF engine; custom price rules)* |
| **7** | **Riad, Boutique Hotel & Surf Camp Direct-Booking Concierge** *(Wave 2)* | Moroccan hospitality pays 15%–18% OTA commissions (Booking/Airbnb) and misses late-night multilingual inquiries. | 24/7 FR/EN/ES/AR/Darija WhatsApp + IG DM + Email responder synced to PMS/Calendar; sends instant availability + direct CMI/Stripe payment link; upsells airport transfers & excursions. *Outcome: +15%–25% direct bookings.* | Riads, Boutique Hotels, Surf Camps, Tour Operators | **2 wks** | **18,000 MAD** ($1.8k) | **4,000 MAD** ($400) | **480 MAD*** | **88%** | **48k MAD/yr** per client (**480k MAD/yr** @ 10 clients) | **85%** *(Standard PMS/Beds24/Cloudbeds sync)* |
| **8** | **WhatsApp Field-Sales & *Hanout* Voice Order-to-ERP Pipeline** *(Wave 2)* | Field reps (*commerciaux*) and B2B retailers send voice notes/handwritten photos of orders causing 10%+ picking/billing errors. | Transcribes Darija voice notes & order photos via Gemini Flash/Voxtral, maps to client SKUs, checks Odoo/Sage credit limit, creates draft *Bon de Commande* for 1-click back-office approval. *Outcome: -80% order errors.* | FMCG Distributors, Agro-Food, Pharma/Cosmetics Wholesale | **2–3 wks** | **25,000 MAD** ($2.5k) | **5,000 MAD** ($500) | **600 MAD*** | **88%** | **60k MAD/yr** per client (**600k MAD/yr** @ 10 clients) | **80%** *(Reusable voice-to-SKU MCP)* |
| **9** | **Public Tender (*Marchés Publics*) Radar, Scoring & CPS Checklist Engine** *(Wave 2)* | SMEs miss relevant tenders on `marchespublics.gov.ma` or waste 8–12 hrs reading 80-page CPS PDFs only to discover disqualification clauses. | Daily scraper + filter by sector/region/budget; downloads RC/CPS PDFs; Gemini 3.1 Pro / Claude extracts eligibility, *caution provisoire*, deadlines & technical specs; scores 0–100 fit & generates submission checklist. *Outcome: 5× tender coverage.* | BTP Contractors, IT Integrators, Engineering Bureaus, Equipment Suppliers | **2 wks** | **25,000 MAD** ($2.5k) | **5,000 MAD** ($500) | **650 MAD** | **87%** | **60k MAD/yr** per client (**600k MAD/yr** @ 10 clients) | **92%** *(Same national portal across all clients!)* |
| **10** | **Executive Daily Cash-Flow, Sales & Stock Anomaly WhatsApp Briefing** *(Wave 2)* | Moroccan PME owners fly blind between monthly accountant reports and don't log into complex BI dashboards. | Nightly scheduled MCP/SQL query across Odoo/Sage/POS/Bank CSVs; sends crisp 08:00 French executive summary on WhatsApp/Email flagging cash balance, overdue clients, margin drops & stockouts. *Outcome: Instant CEO visibility.* | Multi-Branch Retail, Wholesale, Restaurants, Manufacturing | **1.5–2 wks** | **16,000 MAD** ($1.6k) | **3,000 MAD** ($300) | **300 MAD** | **90%** | **36k MAD/yr** per client (**360k MAD/yr** @ 10 clients) | **82%** *(Standard KPI SQL templates)* |
| **11** | **Bilingual CV Screening, WhatsApp Pre-Qualification & Interview Scheduler** *(Wave 3)* | High-turnover SMEs & BPOs drown in 300+ unformatted FR/AR CVs per role and suffer 50% interview no-shows. | Parses PDF/Word CVs from Rekrute/Email against rubric, runs 3-question FR/Darija WhatsApp pre-screen (shifts, language level, salary), books top 15% into HR calendar. *Outcome: -75% screening hours.* | BPO/Call Centers, Retail Chains, Staffing Agencies, Hotels | **2 wks** | **18,000 MAD** ($1.8k) | **3,500 MAD** ($350) | **420 MAD*** | **88%** | **42k MAD/yr** per client (**420k MAD/yr** @ 10 clients) | **88%** *(Universal HR pipeline)* |
| **12** | **Import-Export & Customs Document Extraction + Shipment Exception Alerts** *(Wave 3)* | Transitaires & importers face costly port demurrage (*surestaries*) from manual typos across Bills of Lading, Packing Lists & EUR.1 certs. | Multimodal extraction of BoL, Commercial Invoices & Packing Lists; automated cross-document weight/HS-code/value mismatch check before PortNet entry; automated client WhatsApp milestone updates. *Outcome: Fewer customs holds.* | Freight Forwarders (*Transitaires*), Tanger Med/Casa Importers-Exporters | **2.5–3 wks** | **32,000 MAD** ($3.2k) | **6,500 MAD** ($650) | **800 MAD** | **88%** | **78k MAD/yr** per client (**780k MAD/yr** @ 10 clients) | **75%** *(Standard trade doc schemas; custom ERP)* |
| **13** | **Role-Scoped Internal SOP, Policy & Legal Hybrid-RAG Copilot** *(Wave 3)* | Multi-site staff repeatedly call HQ/managers for pricing rules, HR/CNSS procedures, technical specs, or insurance clauses. | Private Supabase/Postgres `pgvector` + `tsvector` + BGE-M3 hybrid RAG over company PDFs with strict RBAC (branch/role permissions) and mandatory page-level citations via Web/WhatsApp. *Outcome: -60% internal support interruptions.* | Franchises, Insurance Brokers, Law/Tax Cabinets, Manufacturing | **2–3 wks** | **24,000 MAD** ($2.4k) | **4,500 MAD** ($450) | **550 MAD** | **88%** | **54k MAD/yr** per client (**540k MAD/yr** @ 10 clients) | **85%** *(Core RAG platform reused)* |
| **14** | **Private Education Admissions Funnel & Tuition Follow-Up Automation** *(Wave 3)* | Schools & training centers lose prospects during peak June–Sept enrollment spikes and waste admin hours chasing monthly tuition. | Captures Meta/Web/WhatsApp parent inquiries, answers curriculum/fee questions via official brochure RAG, collects CIN/transcript PDFs, books campus tours, automates monthly tuition reminders. *Outcome: +20% enrollment conversion.* | Private Schools, Language Institutes, Executive/OFPPT Training Centers | **1.5–2 wks** | **16,000 MAD** ($1.6k) | **3,500 MAD** ($350) | **400 MAD*** | **89%** | **42k MAD/yr** per client (**420k MAD/yr** @ 10 clients) | **90%** *(Identical enrollment lifecycle)* |
| **15** | **Google Reviews, IG/FB DM Lead Capture & Multi-Channel Support Triage** *(Entry / Land-and-Expand)* | Consumer businesses lose high-intent Instagram/WhatsApp buyers and ignore negative Google Maps reviews hurting local SEO. | Unified n8n triage across Google Business Profile, IG/FB DMs & WhatsApp; drafts brand-aligned FR/Darija replies (HITL required for <4-star complaints); extracts hot buyer DMs into CRM/Sheets. *Outcome: <2-min response + rating lift.* | Restaurants, Auto Dealerships, Aesthetic/Retail Brands | **1–1.5 wks** | **12,000 MAD** ($1.2k) | **2,500 MAD** ($250) | **320 MAD*** | **87%** | **30k MAD/yr** per client (**300k MAD/yr** @ 10 clients) | **95%** *(Ultra-fast starter wedge)* |

*\*WhatsApp Pass-Through Note: Services marked with `*` assume Meta WhatsApp Cloud API delivery fees are billed directly to the client's WABA card. Typical client direct Meta spend after the 1,000 free monthly service messages `[Verified]` is **0–300 MAD/mo** for TPEs (Clinics, Real Estate, Schools) and **600–2,000 MAD/mo** for high-volume E-Commerce/COD stores (3,000–9,000 consolidated outbound messages/mo @ 0.23 MAD utility/service) `[Assumption / Estimate]`.*

### Recommended Productization Sequence (Architect's Cut)
Do **not** launch all 15 services on Day 1. Build **3 foundational blueprints** in Week 1–2 using Antigravity that unlock our **Wave 1 Top 5** with 85%+ shared code:
1. **Blueprint A — "WhatsApp Voice-to-Action Kit"** (n8n + Gemini 2.5 Flash audio + Debounce/Consolidation + Postgres): Immediately powers **#1 COD Recovery**, **#4 Real Estate Lead Qualifier**, and **#5 Clinic No-Show Killer** (plus #7, #14, #15 later).
2. **Blueprint B — "Moroccan Finance & DGI Compliance Kit"** (Vision OCR + `mcp-dgi-compliance` + `mcp-odoo` / `mcp-sage100-bridge` + LangGraph HITL): Immediately powers **#2 Invoice Pre-Accounting** and **#3 Law 69-21 AR Compliance** (plus #6, #10, #12 later).
3. **Blueprint C — "Moroccan Document & Tender Hybrid-RAG Kit"** (`pgvector` + `tsvector` + BGE-M3 + Claude Sonnet 5.5): Unlocks **#9 Public Tenders (*Marchés Publics*)** and **#13 Internal SOP Copilot** in Wave 2.

---

## 4. Peer Challenges & Open Questions (For Phase 2 Cross-Challenge)

1. **To Agent 5 (Financial Analyst) & Agent 4 (Sales Strategist) — The October 1, 2026 Meta WhatsApp Pricing Trap & Card-Payment Friction:**
   Meta eliminated unlimited free 24-hour WhatsApp service replies on October 1, 2026 (now capped at 1,000 free/month, then **$0.0230 / ~0.23 MAD per message** in Morocco, and utility templates inside the 24h window are also billed `[Verified]`). If we bundle WhatsApp usage into a flat 2,500–3,500 MAD/mo retainer for an active e-commerce brand sending 10,000–15,000 messages/month, Meta fees alone reach **2,070–3,220 MAD/mo**, destroying gross margin. Conversely, making the client pay Meta directly requires an international corporate card (individual *dotation e-commerce* is capped, and many traditional TPEs dislike foreign-currency USD recurring billing). **Challenge:** Does Agent 5's financial model treat Meta WABA fees as strict client pass-through or agency COGS, and how will Agent 4 overcome traditional TPE resistance to putting a corporate card on Meta Business Manager?

2. **To Agent 4 (Sales Strategist) & Agent 7 (Strategy & Validator) — CNDP Law 09-08 Approval Timelines vs. Our 1–3 Week Delivery Promise:**
   Technically, we can deploy an EU-hosted stack in 10 days. Legally, Moroccan **Law 09-08** requires an approved base CNDP declaration/authorization *plus* **Formulaire F118** for cross-border transfers (even to EU adequacy countries like France/Germany), and **Prior Authorization (*Autorisation préalable*)** for sensitive health data in private clinics `[Verified]`. CNDP processing can take weeks to months. **Challenge:** Should our 30-day launch pilots explicitly **exclude medical clinics (#5) and HR/CV screening (#11)** in Month 1–2 in favor of lower-PII B2B workflows (**#2 Supplier Invoices, #3 Law 69-21 AR, #9 Public Tenders, #10 CEO Cash Briefing**) until a Moroccan data-privacy lawyer signs off on our standardized CNDP template pack?

3. **To Agent 6 (Industry Specialist) — Cloud-API Readiness vs. On-Premise Sage 100c / Excel Chaos:**
   Our 1.5–3 week delivery estimates and 80%–95% reusability assume modern APIs (YouCan, Shopify, Odoo 18/19, Google Workspace, PMS, HubSpot). In reality, a huge fraction of Moroccan traditional PMEs and fiduciaires run **on-premise Windows Sage 100c / local SQL Server with no REST API**, or messy unstandardized spreadsheets `[Verified]`. **Challenge:** In Agent 6's top-ranked industries, what percentage of real Moroccan buyers actually run API-accessible software vs. legacy on-premise Windows systems that would turn a "2-week productized build" into an unprofitable 6-week bespoke integration?

4. **To Agent 5 (Financial Analyst) — Technical Gross Margin (88%) vs. Fully-Loaded Agency Margin & DevOps Ceiling:**
   Silo-per-client Docker containers (required for n8n SUL compliance and CNDP isolation) keep pure infra+LLM COGS at **300–800 MAD/mo** (87%–90% technical gross margin). However, maintaining 20 isolated client VPSs, handling WhatsApp template rejections, updating broken `marchespublics.gov.ma` scrapers, and tuning Darija edge cases consumes an estimated **2–4 hours of engineering support per client per month** `[Assumption / Estimate]`. **Challenge:** At how many recurring clients does a 1–2 engineer agency hit a maintenance wall requiring a dedicated DevOps/Support hire, and what is the **true loaded gross margin** in Agent 5's 6-month and 12-month projections after factoring in support labor?

5. **To Agent 7 (Strategy & Validator) — Defensibility of the Technical Stack & Antigravity Governance:**
   Any sharp Moroccan freelancer can adopt Antigravity + n8n + Gemini Flash within a weekend. Furthermore, Antigravity Pro/Ultra paid plans currently anchor primarily to personal Google accounts rather than enterprise Workspace org governance `[Verified]`. **Challenge:** From a venture/agency strategy standpoint, is our reusable **Moroccan MCP Connector Library + Law 69-21/CGNC Deterministic Validators + CNDP Turnkey Compliance Pack** sufficient technical defensibility, or will pricing power inevitably commoditize unless Agent 4 locks in exclusive distribution channels (e.g., *fiduciaire* and Odoo integrator rev-share partnerships)?

---

## 5. Verified Sources & Canonical References

- **OpenAI API Pricing:** [https://openai.com/api/pricing/](https://openai.com/api/pricing/) `[Verified]`
- **Anthropic Claude API Pricing:** [https://www.anthropic.com/pricing](https://www.anthropic.com/pricing) `[Verified]`
- **Google Gemini API Pricing & Gemini 3.8 Flash Docs:** [https://ai.google.dev/gemini-api/docs/pricing](https://ai.google.dev/gemini-api/docs/pricing) `[Verified]`
- **Mistral AI API Pricing & EU Residency:** [https://mistral.ai/pricing](https://mistral.ai/pricing) `[Verified]`
- **Meta WhatsApp Business Platform Pricing (Morocco Rate Card & Oct 2026 Rules):** [https://developers.facebook.com/docs/whatsapp/pricing](https://developers.facebook.com/docs/whatsapp/pricing) `[Verified]`
- **n8n Pricing & Sustainable Use License (SUL):** [https://n8n.io/pricing/](https://n8n.io/pricing/) & [https://docs.n8n.io/sustainable-use-license/](https://docs.n8n.io/sustainable-use-license/) `[Verified]`
- **Make.com Pricing (Credits / Operations Model):** [https://www.make.com/en/pricing](https://www.make.com/en/pricing) `[Verified]`
- **Supabase Pricing, Compute & EU Regions:** [https://supabase.com/pricing](https://supabase.com/pricing) `[Verified]`
- **Hetzner Cloud EU VPS Pricing:** [https://www.hetzner.com/cloud](https://www.hetzner.com/cloud) `[Verified]`
- **LangChain / LangSmith Pricing & LangGraph Open Source:** [https://www.langchain.com/pricing](https://www.langchain.com/pricing) `[Verified]`
- **Langfuse Self-Hosted MIT & Cloud Pricing:** [https://langfuse.com/pricing](https://langfuse.com/pricing) `[Verified]`
- **Model Context Protocol (MCP) Specification:** [https://modelcontextprotocol.io/](https://modelcontextprotocol.io/) `[Verified]`
- **CNDP Morocco — Law 09-08, Délibération 236-2015 & Transfer Form F118:** [https://www.cndp.ma/](https://www.cndp.ma/) `[Verified]`
- **Ministry of Economy & Finance / DGI — Law 69-21 Payment Terms (*Délais de Paiement*):** [https://www.finances.gov.ma/](https://www.finances.gov.ma/) `[Verified]`
- **Atlas-Chat Darija Open-Weight Models (MBZUAI Paris / AtlasIA):** [https://huggingface.co/MBZUAI-Paris/Atlas-Chat-9B](https://huggingface.co/MBZUAI-Paris/Atlas-Chat-9B) `[Verified]`
- **Moroccan Sovereign Cloud & Tier III Data Centers:** [https://nplusone.africa/](https://nplusone.africa/), [https://www.inwi.ma/entreprises](https://www.inwi.ma/entreprises), [https://www.orange.ma/entreprises](https://www.orange.ma/entreprises) `[Verified]`
