# Coal Carbon Zero (CCZ)

Audit-grade emissions **Measurement, Reporting & Verification (MRV)** software for Indian coal mines.

Turns operational data a mine already collects (diesel, electricity, explosives, production) into trustworthy Scope 1 + Scope 2 greenhouse-gas inventories — with fugitive-methane estimation, BRSR-ready reporting, an AI drafting/anomaly agent, and a tamper-evident hash-chained audit ledger.

## Docs

- [Vision & strategy](docs/VISION.md) — what we're building, for whom, and why the moat is trust
- [Calculation engine spec](docs/CALCULATION-SPEC.md) — formulas, emission factors (with sources), data model, validation plan

## Status

Pre-code. Currently: founding docs ✅ → next: ground-truth data collection (CDM PDDs + CIL BRSR reports) → calculation engine.

## Stack (v1)

Next.js (full-stack) · PostgreSQL · Claude API. Deliberately no more than that — see "Constraints & principles" in the vision doc.
