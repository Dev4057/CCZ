# Coal Carbon Zero — Vision & Strategy

*Founding document. Last updated: 14 July 2026.*

---

## One-liner

**Coal Carbon Zero (CCZ) is audit-grade emissions Measurement, Reporting & Verification (MRV) software for Indian coal mines** — it turns operational data a mine already collects into trustworthy, compliance-ready greenhouse-gas inventories, with a tamper-evident audit trail that regulators and auditors can verify.

## The core insight

The moat is **trust**, not dashboards. Hundreds of companies sell carbon calculators. Nobody has solved *verifiable* emissions data for coal mining — today it is self-reported spreadsheets, sampled annually, easy to fudge, and expensive to audit. Our three technology pillars each serve that one problem:

| Pillar | Role in trust | Phase |
|---|---|---|
| Structured data ingestion + calculation engine | Correct, traceable **measurement** | v1 |
| AI agent (Claude API) | Automated **reporting**, anomaly detection | v1 |
| Hash-chained audit ledger | Tamper-evident **verification** | v1 |
| IoT sensors (methane, fuel, power) | Fudge-proof measurement at the source | Phase 2 |
| Blockchain anchoring (e.g. Polygon) | Third-party-verifiable ledger | Phase 2, only when an auditor/registry cares |

Dashboards, roadmaps, and credit estimation are features on top of this moat — not the moat.

## Market: India first

- **Business Responsibility and Sustainability Reporting (BRSR)** — the Securities and Exchange Board of India (SEBI) mandates it for the top 1,000 listed companies: 98 mandatory "essential indicators" including Scope 1 and Scope 2 greenhouse-gas emissions under Principle 6. **BRSR Core** (a subset of key indicators, including Scope 1/2) additionally requires *reasonable assurance* — i.e. an auditor must sign off, which is exactly the pain our audit trail addresses. Coal India Limited (CIL) and its listed subsidiaries are in scope. **This is the today-pain we sell against.**
- **Carbon Credit Trading Scheme (CCTS)** — India's compliance carbon market, administered by the Bureau of Energy Efficiency (BEE). As of FY 2025-26, ~490 entities across nine notified sectors (aluminium, cement, chlor-alkali, fertiliser, iron & steel, pulp & paper, petrochemicals, petroleum refining, textiles) carry Greenhouse-gas Emission Intensity (GEI) targets; first compliance filing was due 31 July 2026 and certificate trading launches mid-2026.
  - ⚠️ **Honest status: coal *mining* is not yet an obligated CCTS sector.** The CCTS angle for us is (a) mines' parent conglomerates and customers *are* obligated, (b) the offset mechanism of the Indian Carbon Market — where coal-mine-methane capture projects can earn credits (our Phase 2), and (c) positioning for when mining is added, as the sector list is expanding. Do not pitch CCTS compliance to a mine as a current legal obligation.
- **Coal India's public net-zero commitments** and Ministry of Coal sustainability push create top-down demand inside subsidiaries.

## Product phases

### v1 — Emissions MRV + reporting (the wedge, ~90 days part-time)
A mine's environment/ESG (Environmental, Social & Governance) officer enters or uploads data the mine already has — diesel purchases, electricity bills, explosives, coal production, mine characteristics — and gets:
1. **Scope 1 + Scope 2 inventory** computed with Indian factors (see `CALCULATION-SPEC.md`), every number traceable to its input and emission factor, including **estimated fugitive methane** via Intergovernmental Panel on Climate Change (IPCC) Tier 1 factors.
2. **BRSR Principle-6-shaped output** — the emissions section pre-filled and assurance-ready.
3. **Tamper-evident audit trail** — append-only hash-chained ledger of every input, factor, and calculation.
4. **One AI agent** — drafts the report narrative and flags anomalies ("diesel up 40%, production flat — explain").

### Phase 2 — Methane measurement + monetization
Coal Mine Methane (CMM) is typically the largest single emission source of a gassy underground mine and where the credit money is. Requires a mine partner (earned via v1): IoT methane sensing at ventilation/degasification points, capture-project baselining, offset-methodology alignment, blockchain-anchored ledger for registry/auditor verification.

### Phase 3 — Platform
Multi-mine benchmarking, reduction roadmaps, marketplace integrations.

## Go-to-market with zero industry access (current reality)

1. **Build with public ground truth**: United Nations Framework Convention on Climate Change (UNFCCC) Clean Development Mechanism (CDM) Project Design Documents for Indian coal-mine-methane projects (e.g. Moonidih, Sudamdih) contain real mine data; CIL subsidiary annual/BRSR reports contain real emissions figures to validate against.
2. **Demo with their own data**: rebuild a subsidiary's published inventory inside CCZ — that is the cold email that gets answered.
3. **Outreach**: ESG/environment officers at CIL subsidiaries (SECL, MCL, NCL, WCL…) on LinkedIn; professors at IIT-ISM Dhanbad (Indian Institute of Technology – Indian School of Mines); Central Mine Planning & Design Institute (CMPDI) contacts.
4. **Goal for day 90**: five conversations with people who touch mine ESG reporting; one design partner.

## Constraints & principles

- **Solo, part-time.** Scope is king: one framework (Next.js full-stack), one database (PostgreSQL), one AI integration (Claude API). No microservices, no Kubernetes, no blockchain until Phase 2.
- **Every claim traceable.** If the app shows a number, a click must reveal formula + factor + source document.
- **Boring tech for trust-critical parts.** Hash-chained Postgres table before any chain; anchor later in a weekend if demanded.
- **Honesty over hype.** We never call an estimate a measurement; Tier 1 estimates are labelled as such.

## Success criteria for v1

- [ ] Reproduce a published CIL-subsidiary Scope 1+2 inventory within ±10% and explain every divergence.
- [ ] Generate a BRSR Principle 6 emissions section an assurance provider would accept as a working paper.
- [ ] Full input→report lineage demonstrable in one click.
- [ ] 5 industry conversations; 1 design-partner commitment.
