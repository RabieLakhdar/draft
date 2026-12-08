# Phase 2A Adjudication Memo: Commercial, Legal Timing & Financial Reconciliation

**Prepared by:** P2A — Commercial & Finance Cross-Exam (`worker-agency-p2-redteam`)  
**Work Item:** `HAG-14` (Phase 2 Inter-Agent Cross-Challenge & Contradiction Resolution)  
**Date:** December 2026  
**Scope:** Independent cross-examination and quantitative adjudication of all 7 Phase 1 specialist reports (`reports/01` through `reports/07`), with primary resolution across A1, A2, A4, A5, A6, and A7.  
**FX & Tax Convention:** `1 USD ≈ 10.0 MAD` | `1 EUR ≈ 10.8 MAD` | Moroccan B2B TVA = `20%` (`0%` export exemption under CGI Art. 92-I-1° for foreign-consumed services).  
**Evidence Standard:** Every external claim is tagged **`[Verified]`** (cross-checked live against 2025–2026 Moroccan legal/institutional/press sources in Section 5) vs. **`[Modeled / Python-Verified]`** (computed programmatically from Phase 1 inputs).

---

## Executive Adjudication Dashboard (CEO Summary)

| # | Contradiction Adjudicated | Core Collision Across Phase 1 | Hard Finding | **Binding CEO Ruling Recommendation** |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Pricing & Margin Collision** *(A2 vs. A4 vs. A5)* | A4's `9,500 MAD` Founding-5 + `2,500 MAD/mo` **incl. Meta API** + `15%/10%` partner fees vs. A2's `279–8,500 MAD` floors & A5's `12k/28k/65k` model (where `-20%` price cuts EBITDA `88%`). | A4's unedited Founding-5 collapses Partner-Adjusted MRR GM to **`21.6%–41.6%`**, violates A7's `50%` margin veto, and blows the `50k MAD` IGOC FX cap in 3–5 clients. | **Adopt Harmonized Pricing (`15k+3k` / `30k+6k` / `65k+14k` MAD HT)**; cap Founding-5 at **`12,000 + 2,500 MAD`** (Direct-Only, `0%` partner fee = A5 Base floor); mandate **Client-Pays-Direct (BYOK) Meta WABA** on all tiers. |
| **2** | **Financial Stress Test & Hybrid Barbell** *(A5 vs. A7 vs. A1)* | A5's 100% domestic Base Case (`+281k` EBITDA, `88k` cash trough) vs. A7's harsh stress (`75d DSO`, `10–15%` bad debt, `35%` churn, `25%` data overrun) & IGOC `50k MAD` FX wall. | Under A7 stress, **100% Domestic goes cash-insolvent in M10 (`-80k` to `-111k MAD`)** despite positive EBITDA, needs `250k–281k MAD` capital, and breaches IGOC FX by `-96k MAD`. | **Mandate Hybrid Dual-Market Barbell from Month 1** (80% Domestic PE/ME + 20% Francophone EU/MRE EUR retainers). Even **2–3 EU clients** turn cash trough positive (`+73k–74k MAD`) and **eliminate the 50k IGOC FX wall legally via 70% *compte en devises* retention**. |
| **3** | **DGI e-Facture & Maroc PME Subsidies** *(A6/A2 vs. A7/A1)* | A6/A2 frame DGI e-Facture as a "2026–2027 mandatory SME wave" and pitch Go Siyaha (`90%`) / AMDL (`80%`) / Mouwakaba (`80–90%`) as Year-1 sales levers vs. A7/A1 skepticism. | **PLF 2027 (Dec 2026) made DGI e-Facture initially OPTIONAL**; **Go Siyaha 2026 applications are CLOSED**; AMDL *PME Supply Chain* standard rate is **65% HT** (CA `10–200M`), and all Maroc PME grants require **accredited providers**. | **Anchor Year-1 compliance sales strictly on Law 69-21** (already mandatory `>2M MAD` CA since Jan 2025, quarterly SIMPL filings). **Zero direct subsidy revenue in Year-1 forecast**; access AMDL/Mouwakaba solely via accredited partner subcontracting. |
| **4** | **30-Day Validation Gate** *(A4 vs. A7)* | A4's `30–60d` First-5-Clients sales playbook (BNI/events/ads, `9.5k` promo, no kill switch) vs. A7's `≤15k MAD` 30-day validation sprint (dual MA/EU test, 3 binary Veto Gates). | A4's tactical phone-demo motion is far superior for closing Moroccan Gérants, but lacks capital/solvency/margin protection; A7's veto gates prevent premature burn. | **Merge into a Two-Stage Gate:** Run A7's **`≤15,000 MAD` 30-Day Dual-Track Sprint** (`115` MA + `35` EU leads) using A4's live-phone demo & harmonized pricing. Unlock A4's Days 31–60 scale & A5's `150k` SARL budget **only if all 4 Day-30 Veto Gates pass**. |

---

## 1. Pricing & Margin Collision (`A2` vs. `A4` vs. `A5`)

### Contradiction
Three incompatible pricing and margin architectures emerged from Phase 1:
* **Agent 2 (Competitor Intel)** verified aggressive local low-end price floors (`[Verified]`): *SAWT IA* SaaS at **`279–779 MAD HT/mo`**, *Artificial.ma* WhatsApp/OCR installs at **`3,000 / 8,000 / 15,000 MAD`**, *DigitalSY* WhatsApp bot at **`8,500 MAD + 1,500 MAD/mo`** (jumping to `50k–200k MAD` for ERP agents), and *Nelozia* Odoo Start from **`20,000 MAD`**. Local senior AI TJM sits at **`1,800–3,200 MAD/day`** (A2) / `1,000–1,800 MAD/day` local vs. `3,500–5,500 MAD/day` nearshore (A7).
* **Agent 4 (Sales Strategist)** designed a Founding-5 entry wedge at **`9,500 MAD HT` setup** (`12,000 MAD` standard) + **`2,500 MAD HT/mo` explicitly including Meta WhatsApp API usage up to 1,500 conversations/month**, while simultaneously offering Odoo/Sage partners **`15%` setup + `10%` 12-month MRR** commissions.
* **Agent 5 (Financial Analyst)** built the Base Case around **`12,000 / 28,000 / 65,000 MAD HT` setup** + **`2,500 / 6,000 / 14,000 MAD HT/mo`**, **strictly excluding Meta WhatsApp API fees (Client-Pays-Direct / BYOK)**, budgeting only **`2%` blended referral fees on setups (`0%` on MRR)**, and proving under **Shock C** that a `-20%` price cut collapses Year-1 EBITDA by **87.5%** (`281,433 MAD` → `35,224 MAD`).

### Evidence (`[Verified]` + `[Modeled / Python-Verified]`)
Programmatic unit-economics stress-testing exposes **three fatal margin leaks** in A4's unedited Founding-5 structure (modeled at A5's verified **`130 MAD/hr`** loaded engineering cost, `25h` Starter build, `2h/mo` support, `450 MAD/mo` base EU VPS/LLM/obs):

1. **Meta Oct 1, 2026 Morocco Rate-Card Shock (`[Verified]`):** Effective Oct 1, 2026, Meta moved Morocco (`+212`) to standalone per-delivered-message pricing: **`$0.0414` (~0.41 MAD)** Marketing, **`$0.0230` (~0.23 MAD)** Utility/Auth, and **`$0.0230`** Service above 1,000 free monthly service messages (utility templates inside the 24h window are also billed). Bundling "1,500 commercial conversations/month" (typically 2–3 outbound utility/follow-up/marketing messages per active lead = ~3,000–4,500 billable msgs) exposes the agency to **`500–1,000+ MAD/mo`** in raw USD Meta pass-through fees per client—destroying retainer gross margin and burning `10.8k–17.4k MAD/yr` of the `50,000 MAD/yr` IGOC FX cap per Starter client (**3–5 Starter clients exhaust the entire company's annual FX cap**).
2. **Discount + Commission Double-Compression (`[Modeled]`):** Dropping Starter setup `-20.8%` to `9,500 MAD` while paying `15%` setup / `10%` MRR partner commissions breaks A7's `50%` Veto Gate:

| Unedited Offer Audit (MAD HT) | Setup Loaded GM % | Setup Partner-Adj GM % | MRR Tech GM % | MRR Loaded GM % | **MRR Partner-Adj GM %** | Verdict |
| :--- | :-: | :-: | :-: | :-: | :-: | :--- |
| **A4 Founding-5 (`9.5k + 2.5k`)** — Direct, Bundled Meta Low (`500 MAD`) | 63.2% | 63.2% | 62.0% | 51.6% | **51.6%** *(1,290 GP)* | **Margin-Thin + FX Bleed** |
| **A4 Founding-5 (`9.5k + 2.5k`)** — Partner (`15%/10%`), Bundled Meta Low (`500`) | 63.2% | **48.2%** *(4,575 GP)* | 62.0% | 51.6% | **41.6%** *(1,040 GP)* | **FAILS A7 50% Veto Gate** |
| **A4 Founding-5 (`9.5k + 2.5k`)** — Partner (`15%/10%`), Bundled Meta High (`1,000`) | 63.2% | **48.2%** *(4,575 GP)* | 42.0% | 31.6% | **21.6%** *(540 GP)* | **CATASTROPHIC (Kills Agency)** |
| **A4 Standard (`12k + 2.5k`)** — Partner (`15%/10%`), Bundled Meta (`600`) | 70.8% | 55.8% *(6,700 GP)* | 58.0% | 47.6% | **37.6%** *(940 GP)* | **FAILS Retainer Floor** |
| **A5 Base Starter (`12k + 2.5k`)** — `2%` Ref, BYOK Meta *(Understates Partner Cost)* | 70.8% | 68.8% *(8,260 GP)* | 78.0% | 67.6% | **67.6%** *(1,690 GP)* | **Under-budgets A4 Partner Channel** |

3. **Market Positioning Gap vs. A2 Floors:** Pricing Standard Starter at **`15,000 MAD HT + 3,000 MAD HT/mo`** cleanly separates the agency from commodity template bots (*SAWT IA* 279–779 MAD, *Artificial.ma* 3k–8k, *DigitalSY* 8.5k bot) while remaining **25% below** *Nelozia*'s `20,000 MAD` Odoo Start pack and **<40% of a junior Casablanca commercial assistant's loaded monthly payroll** (`7,200–10,800 MAD/mo` `[Verified]`). Keeping **Founding-5 (Direct-Only, zero partner commission)** at **`12,000 MAD HT + 2,500 MAD HT/mo`** delivers A4's psychological `-20%` give-get launch discount (`15k → 12k` in exchange for a named case study + 2 warm intros) **without ever dropping 1 dirham below A5's Base Case price floor**.

### CEO Ruling Recommendation — Harmonized Defensible Pricing & Margin Table
**Binding Rules:**
1. **Ban `9,500 MAD` setups and ban bundled Meta WhatsApp API delivery fees.** Every tier operates strictly on **Client-Pays-Direct (BYOK)** for Meta Business Portfolio billing (if a TPE lacks an international corporate card on Day 1, use a pre-funded client-owned Moroccan debit card with 20k personal/50k corporate e-commerce dotation or exclude high-volume outbound marketing blasts from Starter).
2. **Harmonize Partner Commissions:** Pay **`15%` Setup + `10%` MRR (capped at 12 months)** exclusively on **Standard-priced, non-OEC commercial partner deals** (independent Odoo/Sage resellers, IT MSPs). **Zero commission stacking on Founding-5 promo**, and **zero cash kickbacks to OEC *Experts-Comptables*** (per OEC Law 15-89 independence ethics — reward fiduciaires via discounted internal OCR/Law 69-21 deployment + co-hosted client workshops, keeping portfolio-wide blended partner cost at `~4%–5%` of total revenue).
3. **Adopt the Harmonized Package Matrix below (`[Modeled / Python-Verified]`):**

| Package / Tier | Setup HT (MAD) | Setup TTC (+20% TVA) | MRR HT (MAD/mo) | MRR TTC (+20% TVA) | USD / EUR Equiv. (HT) | Dev Hrs / Sup Hrs | Agency Monthly Tech COGS* | **MRR Tech GM %** | **Fully-Loaded Delivery GM %** *(Setup / MRR)* | **Partner-Adj. GM %** *(15% Setup / 10% MRR)* | Y1 Client Loaded GM % *(Direct / Partner)* |
| :--- | ---: | ---: | ---: | ---: | :--- | :-: | ---: | :-: | :-: | :-: | :-: |
| **Paid Diagnostic** *(5d, 100% credited)* | **4,500** | 5,400 | — | — | `$450 / €417` | 12h / — | — *(100 setup)* | — | **63.1%** / — | 63.1% *(0% comm)* | **63.1%** / — |
| **Founding-5 Starter** *(Direct-Only, Cap 5)* | **12,000** | 14,400 | **2,500** | 3,000 | `$1.2k + $250/m` | 25h / 2h | 450 MAD | **82.0%** | **70.8% / 71.6%** | **N/A** *(0% stacked)* | **71.4%** / N/A |
| **Pack Starter** *(Standard TPE/Fast-Win)* | **15,000** | 18,000 | **3,000** | 3,600 | `$1.5k + $300/m` | 25h / 2h | 450 MAD | **85.0%** | **76.7% / 76.3%** | **61.7% / 66.3%** | **76.4% / 64.9%** |
| **Pack Business** *(Flagship PE/ME)* ★ | **30,000** | 36,000 | **6,000** | 7,200 | `$3.0k + $600/m` | 55h / 6h | 950 MAD | **84.2%** | **74.5% / 71.2%** | **59.5% / 61.2%** | **72.2% / 60.6%** |
| **Pack Advanced** *(ME / ERP / CNDP)* | **65,000** | 78,000 | **14,000** | 16,800 | `$6.5k + $1.4k/m` | 115h / 15h | 2,400 MAD | **82.9%** | **75.2% / 68.9%** | **60.2% / 58.9%** | **70.8% / 59.3%** |
| **Nearshore EU/MRE** *(EUR, 0% Export TVA)* | **37,800** *(€3.5k)* | **37,800** *(0% TVA)* | **21,600** *(€2.0k)* | **21,600** *(0% TVA)* | `€3.5k + €2.0k/m` | 50h / 12h | 1,200 MAD | **94.4%** | **81.5% / 87.2%** | **71.5% / 77.2%** *(10%)* | **86.4% / 76.4%** |

*\*Agency Monthly Tech COGS covers isolated EU Hetzner VPS + Postgres/Supabase slice + tiered EU LLM tokens (Gemini Flash / Mistral EU / Claude Sonnet) + Langfuse monitoring. Meta WhatsApp Cloud API delivery fees are **100% Client-Pays-Direct (BYOK)** across all tiers. Loaded delivery labor = `130 MAD/hr` (A5 verified Casablanca CDI loaded rate).*

---

## 2. Financial Stress Test & Hybrid Nearshore Barbell (`A5` vs. `A7` vs. `A1`)

### Contradiction
* **Agent 5 (Finance)** models a **100% Domestic Morocco Base Case** (`29` deals signed, `150,000 MAD` launch capital = `116,000 MAD` starting cash after `34k` M0 setup) generating `1,257,500 MAD` Y1 revenue, `+281,433 MAD` EBITDA (`22.4%`), `+88,100 MAD` minimum cash trough (M2), and `+240,538 MAD` Net Free Cash—assuming `40d` DSO, `1%` bad debt, `~2.8%/mo` churn, and `0%` delivery hour overrun. However, A5's own model flags a **`162,100 MAD` foreign-currency (FX) spend** breaching the **`50,000 MAD/yr` Office des Changes IGOC cap** by Month 5–7.
* **Agent 7 (Validator)** and **Agent 1 (Market)** challenge whether a 100% domestic agency survives real Moroccan SME solvency (`15,307–15,658` bankruptcies/yr, `1-in-3` zombie firms, `76–199d` DSO, legacy Sage/Excel data chaos) and propose a **Hybrid Dual-Market Barbell** combining domestic Moroccan PE/ME wedges with **Francophone EU / MRE Nearshore retainers billed in EUR**.

### Evidence (`[Verified]` + `[Modeled / Python-Verified]`)
We replicated A5's exact 12-month monthly engine in Python (matching A5's exact 2026 capped CNSS formula `0.0898*min(Gross, 6000) + 0.1211*Gross`, quarterly cash-basis TVA remittances in M4/M7/M10, 20% CGI 2026 IS, `150,000 MAD` launch capital, and `225 MAD/hr` freelance overflow above `85%` capacity), then applied **A7's exact 4-factor domestic stress simultaneously** (`75-day` blended DSO, `10%–15%` bad debt, `35%` annual retainer churn, `25%` legacy data-cleanup hour overrun, plus realistic `35%` partner-sourced commission load) across 100% Domestic vs. Hybrid Dual-Market Barbell models.

**Verified IGOC 2026 Regulatory Mechanics (`[Verified — Office des Changes IGOC 2026]`):**
* A newly incorporated domestic-only SARL (without ADD Startup Label) receives a guaranteed minimum corporate e-commerce FX dotation of just **`50,000 MAD/year`** (`~$5,000/yr`). Obtaining the ADD *Jeune Entreprise Innovante* label raises this to `2,000,000 MAD/year`, but takes months and is not guaranteed on Day 1.
* **The Exporter Legal Escape Hatch:** Under **IGOC 2026**, Moroccan service exporters are legally entitled to retain **`70%` of repatriated export FX receipts** (`85%` if categorized) in a **`compte en devises` / `compte en dirhams convertibles`** and freely pay foreign cloud, LLM, SaaS, and API vendors directly from that account—completely bypassing the `50,000 MAD/yr` e-commerce ceiling! Furthermore, services exported and consumed outside Morocco qualify for **`0%` export TVA** (CGI Art. 92-I-1°).

#### Quantitative 12-Month Stress-Test & Hybrid Barbell Comparison (`[Modeled / Python-Verified]`)

| Scenario (`150,000 MAD` Launch Capital; `116,000 MAD` M1 Cash) | Y1 Total Rev (MAD) | EU Rev Share | Y1 EBITDA (MAD) | EBITDA Margin | **Cash Trough (Month)** | M12 Net Free Cash* | 12M FX Spend | **IGOC 70% Legal FX Cap** | **FX Surplus / (Deficit)** | Solvency & FX Verdict |
| :--- | ---: | :-: | ---: | :-: | ---: | ---: | ---: | ---: | ---: | :--- |
| **0. Reference: A5 Unstressed Domestic Base** *(40d DSO, 1% BD, 29% ch, 0% ov)* | 1,260,297 | 0.0% | +267,479 | 21.2% | **+88,410** (M2) | +229,506 | 148,287 | 50,000 *(cap)* | **-98,287** | Cash OK; **FX ILLEGAL / BLOCKED** |
| **1A-Low. 100% Dom + A7 Stress (`10%` Bad Debt)** *(75d, 35% ch, 25% ov, Fixed)* | 1,245,590 | 0.0% | +105,829 | 8.5% | **-80,110** (M10) | **-77,556** | 145,860 | 50,000 *(cap)* | **-95,860** | **INSOLVENT (M10) + FX BLOCKED** |
| **1A-Mid. 100% Dom + A7 Stress (`12.5%` Bad Debt)** *(75d, 35% ch, 25% ov, Fixed)* | 1,245,590 | 0.0% | +74,689 | 6.0% | **-95,441** (M10) | **-94,740** | 145,860 | 50,000 *(cap)* | **-95,860** | **INSOLVENT (M10) + FX BLOCKED** |
| **1A-High. 100% Dom + A7 Stress (`15%` Bad Debt)** *(75d, 35% ch, 25% ov, Fixed)* | 1,245,590 | 0.0% | +43,549 | 3.5% | **-110,773** (M10) | **-111,923** | 145,860 | 50,000 *(cap)* | **-95,860** | **INSOLVENT (M10) + FX BLOCKED** |
| **1B. 100% Dom + A7 Stress (`12.5%` BD) + Mitigated** *(Harm. Price + MRR-Gated + BYOK)* | 1,306,145 | 0.0% | +200,374 | 15.3% | **-5,376** (M10) | **-6,697** | 118,679 | 50,000 *(cap)* | **-68,679** | **Razor-Thin Insolvency + FX BLOCKED** |
| **2C. Min-Viable Barbell (~80/20 Rev: 23 Dom + 2 EU)** *(Full A7 Dom Stress 12.5% BD)* | 1,445,228 | 24.2% | **+285,727** | **19.8%** | **+74,426** (M2) | **+105,673** | 138,329 | **232,482** | **+94,153** | **SOLVENT + FX FULLY SOLVED** |
| **2D. Light Barbell (23 Dom + 3 EU @ €2k/m)** *(Full A7 Dom Stress 12.5% BD, Gated)* | 1,616,097 | 32.2% | **+388,085** | **24.0%** | **+72,941** (M2) | **+178,014** | 146,447 | **344,212** | **+197,765** | **STRONG CASH + FX SOLVED** |
| **2A. Target 80/20 Logo Barbell (23 Dom + 5 EU)** *(Full A7 Dom Stress 12.5% BD)* ★ | **1,897,506** | **42.3%** | **+686,831** | **36.2%** | **+72,941** (M2) | **+401,015** | 157,638 | **528,031** | **+370,393** | **HIGH-MARGIN + MASSIVE FX SURPLUS** |
| **2B. Target 80/20 Logo Barbell (23 Dom + 5 EU)** *(Worst Dom Stress `15%` BD)* | **1,897,506** | **42.3%** | **+659,439** | **34.8%** | **+72,519** (M2) | **+385,530** | 157,638 | **528,031** | **+370,393** | **BULLETPROOF EVEN AT 15% DOM BD** |

*\*M12 Net Free Cash = Gross Ending Cash minus accrued Q4 DGI TVA remittance and 20% CGI 2026 IS reserve. Domestic clients in Scenarios 2A–2D bear 100% of A7's harsh stress (`75d` DSO, `12.5%–15%` bad debt, `35%` annual churn, `25%` delivery overrun, `35%` partner commissions). EU/MRE clients (`€3,500` setup + `€1,800–€2,000/mo`) modeled at `30d` SEPA DSO (`60%/40%`), `1%` bad debt, `15%` annual churn, `10%` overrun.*

#### Three Decisive Quantitative Findings
1. **The "Profitable Bankruptcy" Trap of 100% Domestic:** Under A7's stress, 100% Domestic still reports positive P&L EBITDA (`+43.5k` to `+105.8k MAD`), **yet runs out of cash in Month 10 (`-80.1k` to `-110.8k MAD`)** because 75-day DSO traps working capital while payroll, quarterly TVA, and FX SaaS bills hit in cash. Surviving 100% domestic stress with a minimal `20,000 MAD` cash floor requires **`250,110 – 280,773 MAD` in launch capital** (nearly **2× A5's `150,000 MAD`**).
2. **Minimum Export Break-Even to Destroy the IGOC `50,000 MAD` Cap:**
   * At **70% IGOC 2026 export FX retention**, covering **`145,860 – 162,100 MAD`** of Year-1 agency FX spend requires only **`208,371 – 231,571 MAD` (`€19,294 – €21,442/year` = `€1,608 – €1,787/month`)** of repatriated export revenue — literally **ONE SINGLE Francophone EU/MRE retainer client**!
   * Under A5's BYOK FX spend (`87,902 MAD`), break-even drops to **`€969/month`** (`125,574 MAD/yr`).
3. **Asymmetric Barbell Power:** Even if every Moroccan client performs at A7's bleakest stress assumptions (`15%` bad debt, `75d` DSO, `35%` churn, `25%` data overrun), replacing just `5` low-margin domestic deals with **`5` Francophone EU/MRE Nearshore retainers (`18%` of logos)** multiplies Year-1 EBITDA by **15× (`+43.5k → +659.4k MAD`)**, flips cash trough by **`+183,292 MAD` (`-110.8k → +72.5k MAD`)**, keeps launch capital at **`150,000 MAD`**, and generates a **`+370,393 MAD` legal IGOC FX surplus**.

### CEO Ruling Recommendation
* **REJECT** a 100% Domestic Morocco financial plan at `150,000 MAD` capital—it is mathematically fragile on both working capital and IGOC FX compliance.
* **MANDATE the 80/20 Hybrid Dual-Market Barbell** from Day 1: keep **`~80%` of client slots (`~20–23` logos)** focused on high-liquidity Moroccan PE/ME vertical wedges (building defensible Darija/Law 69-21/COD IP), while locking **`2–5` Francophone EU/MRE Nearshore retainers (`€1,800–€2,000/mo`)** billed in EUR into a Moroccan *compte en devises* (70% retention). Retain A5's **`150,000 MAD`** launch capital, **strict MRR-gated hiring** (`22k / 42k / 75k MAD` MRR triggers), and **apply for the ADD Startup Label in parallel** as a secondary FX belt-and-suspenders buffer.

---

## 3. DGI e-Facture & Maroc PME Subsidy Fact Check (`A6`/`A2` vs. `A7`/`A1`)

### Contradiction
* **Agent 6 (Industries)** and **Agent 2 (Competitors)** positioned **"DGI Mandatory E-Invoicing (Clearance / UBL 2.1, 2025–2027)"** as an urgent Year-1 SME buying catalyst, and cited **Go Siyaha (`90%` tourism TA)**, **AMDL + Maroc PME "PME Supply Chain" (`80%` logistics grant)**, and **Maroc PME *Mouwakaba* (`80%–90%`)** as strong Year-1 deal accelerators.
* **Agent 7 (Validator)** and **Agent 1 (Market)** warned that **PLF 2027 DGI e-invoicing starts optional**, and that Maroc PME subsidies face severe **provider-accreditation and DGI/CNSS compliance barriers** blocking Year-1 revenue.

### Evidence (Live 2025–2026 Moroccan Legal & Institutional Verification — `[Verified]`)

| Policy / Program | Phase 1 Claim | **Live Verified Legal / Program Reality (Dec 2026)** `[Verified]` | Year-1 Agency Usability Verdict |
| :--- | :--- | :--- | :--- |
| **DGI e-Facture (*Facturation Électronique*, CGI Art. 145-IX)** | A6/A2: "Mandatory UBL 2.1 Clearance wave rolling out to SMEs in 2026–2027." | **A1/A7 WIN.** In early **December 2026**, the Chamber of Councillors Finance Committee amended **PLF 2027** (modifying CGI Art. 145-IX) to make electronic invoicing **initially OPTIONAL (*facultative*)**, opening progressively by CA thresholds to be set via future implementing decrees (*décrets d'application*). Public-sector suppliers may opt in regardless of CA. **Zero mandatory general SME deadline in 2026–2027.** *(Médias24 Dec 2026, Upsilon, Aafir)* | **NOT a Year-1 forcing function.** Pitch strictly as *"future-proof architecture ready for DGI UBL 2.1"*, never as an imminent legal penalty. |
| **Law 69-21 (*Délais de Paiement*)** | A1/A4/A6/A7: Mandatory `>2M MAD` CA, quarterly SIMPL filings & BAM fines. | **100% CONFIRMED LIVE & ENFORCED.** Effective **Jan 1, 2025**, mandatory for all firms with **CA HT > 2M MAD** (`<10k MAD` invoice exemption abolished). **60d** default / **120d** written max; **generalized quarterly SIMPL-DGI filings** (required even with zero delays!) with mandatory **Expert-Comptable / Comptable Agréé visa** (CAC if `>50M MAD`); non-deductible fines (`2.25%` BAM rate + `0.85%/mo`) + **`5,000–250,000 MAD`** late-filing fines (`5,000 MAD` per missing/erroneous invoice). *(Finances.gov.ma, Aafir, Upsilon)* | **#1 LIVE REGULATORY CATALYST IN YEAR 1.** Directly drives urgent demand from both PE/MEs (`>2M MAD`) and *fiduciaires*. |
| **Maroc PME — *Go Siyaha* (Tourism 2023–2026)** | A1/A6: Up to `90%` TA subsidy; `1M MAD` floor abolished July 22, 2025 → "strongest immediate Year-1 wedge." | **CRITICAL CORRECTION (MISSED BY ALL PHASE 1 AGENTS):** While the `1M MAD` investment floor was indeed abolished on **July 22, 2025** and TA covered up to `90%`, **Maroc PME officially CLOSED *Go Siyaha* applications for the 2026 cycle** once target project quotas were reached (only pre-submitted dossiers remain under review). Moreover, TA strictly required **Maroc PME–accredited providers (*prestataires référencés* on *Jisr L'Mokawala*)**. *(Maroc PME, MTAESS, Médias24, Mokawala)* | **UNUSABLE IN YEAR 1 (CLOSED).** Sell hotels/riads strictly on **direct EUR/MAD OTA-commission payback (1–2 mos)**, not state grants. |
| **AMDL + Maroc PME — *PME Supply Chain* (2025–2029)** | A6: Late-2025, `20M MAD/yr`, "up to `80%` subsidy" for logistics SMEs. | **PARTIALLY CORRECTED:** Officially launched **Dec 2, 2025** (`100M MAD` over 5 years = `20M MAD/yr`). **Two crucial limits:** (1) Standard official co-financing rate on *Offre 1 (Digital Consulting / Cloud Logistics WMS/TMS/FFS/DMS/YMS)* is **`65% HT`** (cap **`130,000 MAD`** per project—not blanket `80%`); (2) Strictly limited to private logistics/freight/3PL/last-mile firms with **CA `10M–200M MAD`** AND **strictly requires an accredited provider (*prestataire référencé* via AMI on *Jisr*)**. *(Maroc PME, LesEco, L'Opinion, Charika)* | **INDIRECT YEAR-1 UPSIDE ONLY (Months 5–12).** Cannot be sold directly by a new SARL; accessible **only by subcontracting under an already-accredited logistics/IT consulting partner**. |
| **Maroc PME — *Mouwakaba* / *Pacte TPME*** | A1/A5/A7: `80%` PME / `90%` TPE co-financing; strict eligibility & accreditation gates. | **A1/A7 WIN.** High co-financing (`80%–90%`), but strictly requires (a) **industrial or industry-linked** SME scope, (b) spotless DGI & CNSS clearance, (c) **Maroc PME *prestataire référencé* accreditation** (unavailable to a Day-1 SARL lacking multi-year references), and (d) multi-month committee review/reimbursement lags. *(Maroc PME)* | **ZERO DIRECT YEAR-1 REVENUE.** Subcontract under an accredited Odoo/industrial partner in H2; apply for direct AMI accreditation in Year 2. |

### CEO Ruling Recommendation
1. **Rewrite all GTM & Finance copy immediately:** Replace every reference to *"mandatory 2026 DGI e-Facture"* with **Law 69-21 quarterly SIMPL-DGI compliance & overdue receivables (*recouvrement*)**—the only legally enforceable SME tax-penalty trigger live today.
2. **Enforce a `0 MAD` Direct State-Subsidy Floor in Year-1 Financial Forecasts:** Do **not** pitch *Go Siyaha* (2026 quota closed) or direct *Mouwakaba* grants to close Month 1–6 deals—it creates false expectations and 4–6 month buyer paralysis (validating A4's Objection #8 script). Treat **AMDL *PME Supply Chain* (`65% HT`, cap `130k MAD`, active 2025–2029)** solely as a **Month 5–12 co-delivery channel** via an already-accredited Casablanca/Tangier logistics consultancy.

---

## 4. 30-Day Validation Gate Reconciliation (`A4` vs. `A7`)

### Contradiction
* **Agent 4 (Sales Playbook)** lays out an energetic **30–60 day First-5-Clients execution calendar** (`180` domestic targets: `40` warm, `40` fiduciaires/Odoo partners, `100` mystery-shopper calls; live Darija demo on the Gérant's phone; `3` clients by Day 30, `5` by Day 45–60), but includes **premature fixed-spend items** (BNI annual dues `~10k MAD`, Café-Démo events, Meta Ads), discounts to `9,500 MAD` with bundled Meta API, tests **0% Nearshore EU leads**, and has **no binding Day-30 Kill Switch**.
* **Agent 7 (Strategy & Validator)** enforces a ruthless **`≤ 15,000 MAD` 30-day pre-build validation sprint** (`120` solvency-screened leads = `90` MA + `30` EU control, 50-clip Darija + 30-invoice technical accuracy test before pitching, Data/IGOC readiness screening, and **3 binary Veto Gates + 100-Point Scorecard** at Day 30), but quotes a steeper domestic entry price (`25k–35k MAD`) that risks stalling early TPE/PE discovery without A4's lower-friction `12k MAD` Founding-5 / live-phone demo wedge.

### Evidence & Structural Synthesis
* **Keep from A4:** (1) The **live interactive demo on the Gérant's own phone** (defeats Moroccan "PowerPoint fatigue"); (2) the **Mystery-Shopper Phone → Opt-in WhatsApp 45s Video** sequence (100% CNDP Law 09-08 Art. 10 compliant); (3) **warm alumni + fiduciaire/Odoo partner coffees**; (4) **two-tier offer friction reduction** (`4,500 MAD` credited diagnostic + `12,000 MAD` Founding-5 direct-only sprint).
* **Keep from A7:** (1) **`≤ 15,000 MAD` hard 30-day cash cap** (`0` hires, `0` office lease, `0` BNI dues, `0` Meta ads during Days 1–30); (2) **100% Charika/Inforisk solvency pre-screening** (kills zombie-firm exposure); (3) **Dual-Track A/B Test** (testing Domestic PE/ME vs. Francophone EU/MRE Nearshore empirically in the same 30 days); (4) **Day-10 technical accuracy gate** (`50` real Darija voice clips + `30` real Moroccan invoices); (5) **Binding Day-30 Cash & Hygiene Veto Gates**.
* **Legal Invoicing Nuance Resolved:** Because formal Moroccan PE/MEs (`>2M MAD` CA) require a valid **ICE + TVA invoice** to wire a `50%` deposit, founders must either invoice Week 3–4 pilot deposits via an existing SARL/portage partner (strictly holding cash burn **`≤ 15,000 MAD`**) OR trigger bare `SARL-AU` incorporation (`6,900 MAD`) **only after holding a signed *devis*** (never pre-spending A5's `34,000 MAD` M0 CAPEX before Day-30 GO!).

### CEO Ruling Recommendation — Reconciled 30-Day Validation Sprint & Hard Veto Gates

#### Unified Week 1–4 Measurable KPI Schedule (`Hard Burn Cap: ≤ 15,000 MAD`)
*Budget Allocation: LLM/EU VPS/Supabase test stack `2,500 MAD` | Meta WABA sandbox & SIMs `1,000 MAD` | Charika/Inforisk solvency checks & Sales Nav `2,500 MAD` | 1-page FR/EN landing + legal template review `3,000 MAD` | Casa/Rabat coffees & TGV transport `3,000 MAD` | Contingency `3,000 MAD` = **`15,000 MAD` max**.*

| Week | Reconciled Execution Deliverables (A4 Tactics + A7 Discipline) | Quantitative Activity KPIs | Conversion & Quality KPIs | Early Kill / Course-Correct Trigger |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** *(Days 1–7)* | Lock **2 domestic verticals** (e.g., *Mid-Market D2C COD / Hospitality* + *Fiduciaires / Law 69-21 PE Distribution*) + **1 Nearshore EU/MRE cohort**. Build **150 solvency-screened leads** (`35` warm network + `20` fiduciaires/Odoo partners + `60` mystery-shopper Casa/Rabat/Tangier PE/MEs + **`35` EU/MRE Nearshore**). Lock harmonized offers (`4.5k` audit / `12k+2.5k` Founding-5 / `30k+6k` Business / `€3.5k+€2k` EU). | `10` warm discovery calls; `150` named targets (`115` MA + `35` EU); `100%` MA list screened on Charika/Inforisk (`>2 yrs` active, clean RC). | `≥7/10` calls confirm `>10 hrs/wk` or `>10k MAD/mo` leak; `6–8` Week-2 coffee demos booked. | `<4/10` confirm measurable pain OR `<50%` pass digital tooling check → **Swap vertical on Day 6**. |
| **Week 2** *(Days 8–14)* | Build **2 live EU-hosted demos**: **Demo A** (WhatsApp Darija/FR voice-to-Sheet + 18h30 Gérant Digest on phone) & **Demo B** (Moroccan Invoice Photo/PDF → ICE/IF/TVA + Law 69-21 60d alert). Publish 1-page FR/EN site + ROI/Meta calculator + CNDP EU-adequacy sheet. Launch outreach (`08h30` mystery-shopper calls + LinkedIn + EU outbound + partner coffees). | Test Demo A on **`50` noisy Darija clips** & Demo B on **`30` real MA invoices**; `75+` outbound touches; `6–8` partner coffees; `8–10` live demos delivered. | **Day-10 Tech Gate:** Demo A accuracy **`≥85%`**, Demo B ICE/TVA accuracy **`≥90%`**; reply rate `≥12%` (warm/WA) / `≥5%` (EU cold). | Tech accuracy `<85%` (Darija) or `<88%` (OCR) → **Freeze broken wedge before pitching**; reply `<3%` → **Rewrite hook**. |
| **Week 3** *(Days 15–21)* | Complete all **`150` touches**; run clustered Casa/Rabat on-phone demos & EU video demos. Apply A7's **15-min Data & IGOC Card Readiness checklist** in every call. Issue 2-page fixed-scope proposals within 24h (50/50 *virement*, BYOK Meta, Background IP retention, 7-day expiry). | **`18–24` cumulative live demos** (`≥14` MA + `≥4` EU); **`8–12` written proposals** sent; `2–3` partner MoUs drafted. | Demo-to-proposal **`≥40%`**; **`≥60%`** pass Data/IGOC check; **`≥50%`** accept retainer + `50%` upfront wire in principle. | `<10` total demos OR `>70%` fail Data Readiness OR `>80%` demand `60–90d` *chèque* → **Trigger Pivot Review Day 20**. |
| **Week 4** *(Days 22–30)* | Closing sprint on all `8–12` proposals (down-sell hesitant PEs to `4,500 MAD` Paid Diagnostic—**never discount below `12k` Founding-5 or waive 50% upfront**). Begin immediate 10-day delivery for Client #1. Run **Day-28 MA vs. EU Cohort Audit** & **Day-30 Binary Scorecard Gate**. | Close sprint across all open proposals; `1–2` signed partner MoUs; full MA vs. EU unit-economics comparison. | **`≥2` paying clients** with **`≥15,000 MAD` cleared cash** (*virement* in bank) & **`≥30,000 MAD` contracted**; **`≥1` retainer committed** (`≥2,500 MAD/mo` MA or `≥€1,800/mo` EU); 30d burn **`≤15,000 MAD`**. | **ANY Veto Gate failed → HARD STOP or PIVOT on Day 30.** |

#### 4 Binding Day-30 Go / Pivot / No-Go Veto Gates (Zero Exceptions)
1. **Veto Gate 1 — Cleared Cash Proof:** Cleared cash deposits in bank by Day 30 `< 15,000 MAD` (or `0` signed contracts with `50%` wire cleared) → **AUTOMATIC NO-GO** (verbal interest and post-dated checks count as `0 MAD`).
2. **Veto Gate 2 — Payment & FX Hygiene:** `0%` of closing domestic buyers accept `≥50%` upfront *virement* + Client-Pays-Direct (BYOK) Meta WABA → **NO-GO on Domestic TPE/PME** (pivot strictly to Nearshore EU if EU cohort passed).
3. **Veto Gate 3 — Retainer & Loaded Margin Floor:** `0` committed recurring retainers (`≥2,500 MAD/mo` domestic or `≥€1,800/mo` EU) OR post-discovery re-estimated **Loaded Delivery GM `< 55%`** (due to legacy Sage/Excel cleanup bloat) → **AUTOMATIC PIVOT**.
4. **Veto Gate 4 — Technical Production Gate (Day 10):** Real-world noisy Darija voice accuracy `< 85%` or Moroccan invoice OCR `< 88%` → **Halt affected service line immediately**.

#### Post-Gate Handoff into A4's Days 31–60 Scale Playbook
* **`GO` (All 4 Veto Gates PASSED + A7 Scorecard `≥ 75/100`):** Release A5's **`150,000 MAD`** SARL capitalization, execute A4's **Days 31–60 Playbook** (deliver Founding Clients #1–#3 live → trigger Day-21 Forwardable WhatsApp Referrals → close Founding Clients #4–#5 → graduate Client #6 to **`15,000 MAD + 3,000 MAD/mo`** Standard pricing → activate `1,500 MAD` Click-to-WhatsApp ads & partner joint workshops), while maintaining **at least 1–2 active EU/MRE EUR retainers** to protect working capital and IGOC FX capacity.
* **`PIVOT` (`50–74/100` or Domestic fails while EU passes):** Shift to **Nearshore France/EU/MRE AI Automation Studio** (`€1,800–€2,500/mo` retainers, 70% IGOC FX retention) or single-vertical micro-SaaS if domestic buyers strictly refuse retainers.
* **`NO-GO` (`< 50/100` or Veto Gate 1/2 FAILED):** Shut down cleanly on Day 30 with maximum loss strictly capped at **`≤ 15,000 MAD`**.

---

## 5. Verified Sources & Canonical References (Live Fact-Checked Dec 2026)

1. **DGI e-Facture PLF 2027 (Initially Optional — CGI Art. 145-IX Amendment, Dec 2026):**
   * Médias24 (Dec 2, 2026 — *PLF 2027 : la facturation électronique sera d'abord facultative*): https://medias24.com/2026/12/02/plf-2027-la-facturation-electronique-sera-dabord-facultative-1797609/
   * Upsilon Consulting & Aafir Expertise (CGI Art. 145-IX framework & implementing decree status): https://upsilon-consulting.com / https://www.aafir.ma
2. **Law 69-21 (*Délais de Paiement* — Mandatory `>2M MAD` CA Since Jan 1, 2025, Quarterly SIMPL Filings & Fines):**
   * Ministry of Economy & Finance (DGI): https://www.finances.gov.ma/fr/pages/detail-actualite.aspx?fiche=7218
   * Aafir Expertise (Law 69-21 thresholds, visa & fines): https://www.aafir.ma/loi-69-21-un-tournant-pour-les-delais-de-paiement-au-maroc/
   * Bank Al-Maghrib Policy Rate (`2.25%` held 2025–2026): https://www.bkam.ma
3. **Office des Changes — IGOC 2024–2026 (FX Retention `70%`, `50,000 MAD` New SARL Floor, `2M MAD` ADD Startup Label):**
   * Office des Changes Official Portal & IGOC FAQ: https://www.oc.gov.ma
   * Upsilon Consulting (IGOC 2026 `70%` / `85%` export *compte en devises* rules): https://upsilon-consulting.com
4. **Maroc PME Subsidies (*Go Siyaha* 2026 Closure, *AMDL PME Supply Chain* `65% HT` Rate, *Mouwakaba* Accreditation):**
   * Maroc PME Official Portal (*Go Siyaha* 2026 application closure & *prestataires référencés*): https://marocpme.gov.ma
   * MTAESS / Médias24 (July 22, 2025 abolition of `1M MAD` floor on *Go Siyaha*): https://mtaess.gov.ma
   * Maroc PME / LesEco / L'Opinion (Dec 2, 2025 launch of *PME Supply Chain* 2025–2029, `100M MAD` / `20M MAD/yr`, CA `10M–200M MAD`, `65% HT` Offre 1 co-financing up to `130k MAD`, accredited providers via AMI): https://marocpme.gov.ma / https://leseco.ma / https://lopinion.ma
5. **Market, Competitor, Meta WhatsApp & Tax Baselines (Cross-Verified from Phase 1):**
   * OMTPME 6th Annual Report (Jan 2026, FY2024): `380,230` EPMA, `2,628.1B MAD` CA, `94% <10M MAD` — https://medias24.com/2026/01/07/omtpme-publie-la-sixieme-edition-de-son-rapport-annuel-1608061/
   * Inforisk Corporate Failures (`15,658` in 2024 → `15,307` in 2025, `>99%` TPME, `~1 in 3` zombie firms): https://fnh.ma/articles/defaillances-entreprises-baisse-faillites
   * Meta WhatsApp Cloud API Morocco (`+212`) Oct 1, 2026 Rate Card (`$0.0414` Mktg / `$0.0230` Util/Auth/Service): https://developers.facebook.com/docs/whatsapp/pricing
   * Live Competitor Anchors (HTTP-200 verified Dec 8, 2026): *SAWT IA* (`https://sawtia.ma/pricing`), *Artificial.ma* (`https://artificial.ma`), *DigitalSY* (`https://www.digitalsy.ma/`), *Nelozia* (`https://www.nelozia.com/tarif-odoo-maroc`).
