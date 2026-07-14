# Coal Carbon Zero — Calculation Engine Specification (v1)

*Last updated: 14 July 2026. All factors below were verified against public sources on this date; each carries its source and must be re-verified annually. Values marked ⚠️ need final confirmation before the engine ships.*

Method basis: **Greenhouse Gas (GHG) Protocol Corporate Standard** + **IPCC 2006 Guidelines (2019 Refinement), Volume 2 Chapter 4 (Fugitive Emissions)**, using India-specific factors where they exist.

---

## 1. Units and conversions

- All results in **tonnes of CO₂ equivalent (tCO₂e)**.
- **Global Warming Potential (GWP)** for methane (CH₄, fossil origin): configurable per report.
  - IPCC Fifth Assessment Report (AR5): **28** (default — matches most Indian inventory practice) ⚠️ confirm what BRSR assurers currently expect
  - IPCC Sixth Assessment Report (AR6): **29.8**
- Methane density for volume→mass: **0.67 kg/m³** (IPCC convention, 20 °C, 1 atm).

## 2. Scope 1 — direct emissions

### 2.1 Diesel combustion (mining equipment, haul trucks, DG sets)
```
tCO2e = litres_diesel × EF_diesel / 1000
```
- `EF_diesel ≈ 2.65–2.68 kg CO₂/litre` ⚠️ derive precisely: IPCC energy basis is 74,100 kg CO₂/TJ × net calorific value 43.0 TJ/Gg × density 0.832 kg/L ≈ **2.65 kg CO₂/L**; add minor CH₄/N₂O terms. Pin one canonical value + source in the factor table before launch.
- Input source: fuel purchase invoices / depot issue registers (mines already keep these).

### 2.2 Fugitive methane — mining (THE big one for underground mines)
IPCC Tier 1, by mine type and depth:

| Mine type | Condition | EF (m³ CH₄ / tonne coal produced) |
|---|---|---|
| Underground | depth < 200 m | 10 |
| Underground | 200–400 m | 18 |
| Underground | > 400 m | 25 |
| Surface (opencast) | overburden < 25 m | 0.3 |
| Surface | 25–50 m | 1.2 |
| Surface | > 50 m | 2.0 |

```
tCO2e = production_t × EF_m3_per_t × 0.67 (kg/m³) / 1000 × GWP_CH4
```

### 2.3 Fugitive methane — post-mining (handling, transport, stockpiles)
IPCC Tier 1: underground coal **0.9–4.0, default 2.5 m³/t**; surface coal **0–0.2, default 0.1 m³/t**. Same formula as 2.2.

**Tier 2 upgrade path (important for India):** India classifies underground mines by **degree of gassiness** (Degree I/II/III, per Directorate General of Mines Safety — DGMS). CMPDI and published Indian studies provide degree-wise factors that beat the depth-based Tier 1 defaults; research shows Tier 1 deviates badly for Indian underground mines. The engine's factor table must support **per-mine factor overrides with citation**, so a Degree-I mine isn't over-reported by a generic 18 m³/t. This is also our credibility feature in demos.

### 2.4 Explosives (blasting)
Minor but visible: ~0.17 t CO₂e per tonne of ANFO-type explosive ⚠️ confirm factor + source. Input: explosives consumption register (mines keep this for DGMS anyway).

### 2.5 Land clearing / other
Out of scope for v1. Listed as "not estimated" in reports (honesty principle — never silently omit).

## 3. Scope 2 — purchased electricity

```
tCO2e = MWh_purchased × EF_grid
```
- `EF_grid = 0.710 tCO₂/MWh` — **Central Electricity Authority (CEA) CO₂ Baseline Database v21.0 (Nov 2025), weighted-average, FY 2024-25**. This is the authoritative factor for BRSR and CCTS Scope 2 in India.
- Factor table must be **versioned by fiscal year** (v20 → FY 2023-24, v21 → FY 2024-25, …) so historical reports stay reproducible when CEA updates.
- Input source: monthly electricity bills / DISCOM invoices.

## 4. Intensity metrics (what BRSR Core and any future GEI target want)

- tCO₂e per tonne of coal produced (the headline)
- tCO₂e per rupee of turnover (BRSR Core format)
- Scope 1 vs Scope 2 split; source-wise breakdown

## 5. Data model (PostgreSQL)

```
organizations ─< mines ─< reporting_periods (fiscal years)
mines: type (underground/opencast), depth_band, gassiness_degree, state
activity_records: (mine, period, activity_type, quantity, unit,
                   evidence_ref, entered_by, entered_at)   -- append-only
emission_factors: (factor_key, value, unit, source_citation, valid_fy_range,
                   tier, scope)                            -- versioned, never mutated
calculations: (activity_record_id, factor_id, gwp_basis, result_tco2e,
               formula_snapshot, computed_at)              -- full lineage
ledger: (seq, record_hash, prev_hash, payload_type, payload_id, ts)
        -- SHA-256 hash chain over every insert to activity_records,
        -- emission_factors, calculations, and generated reports.
        -- Genesis row fixed; any retroactive edit breaks the chain.
        -- Phase 2: periodically anchor latest record_hash on-chain.
```

Rules:
- **No UPDATE/DELETE** on activity_records or calculations — corrections are new records referencing the superseded one (`corrects_id`), mirroring how auditors expect restatements.
- Every report snapshot stores the factor versions and GWP basis used.

## 6. Validation plan (no mine access needed)

1. Pull 3–4 UNFCCC CDM Project Design Documents for Indian coal-mine-methane projects (Moonidih, Sudamdih area) → real production + gas data → test methane module.
2. Pull 2 CIL-subsidiary BRSR/annual reports with disclosed Scope 1/2 → enter their published activity data → target reproduction within ±10%, document every divergence and its reason.
3. Unit-test every formula against hand-calculated fixtures.

## 7. Explicit non-goals for v1

- Scope 3, carbon-credit pricing, reduction-project modelling, IoT ingestion, blockchain anchoring, multi-tenancy hardening. All designed-for (the ledger and factor versioning are the hooks) but not built.
