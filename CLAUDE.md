# kisiseltufe.com — Claude Code Context

## What this project is
Personal inflation calculator for Turkey. Users enter their monthly household spending across 9 categories → the tool calculates their personal inflation rate using official TÜİK price indices → compares it to the headline TÜFE.

Academic context: Ceteris Research. The calculator is also the Phase 2 RCT treatment instrument — users see their personal TÜFE, then answer expectation questions (reference frame intervention, D'Acunto et al. 2021).

## Full specification
Everything you need — methodology, data layer, UX decisions, income quintile thresholds, imputation matrix — is in:

**`docs/spec.md`** — read this before writing any calculator code.

## Current file structure
- `index.html` — landing page (done, do not break the design system)
- `metodoloji.html` — methodology page (needs content update to spec v0.6)
- `hesapla.html` — **main calculator file** (active development, will be deployed)
- `hesaplayici.html` — older prototype, ignore
- `docs/spec.md` — full technical specification

## Design system (do not deviate from this)
- Fonts: Playfair Display (headings), Source Serif 4 (body), JetBrains Mono (labels/code)
- Colors: `--ink` #1a1a18, `--ink-mid` #3d3d39, `--ink-light` #6b6b65, `--ink-faint` #9a9a94, `--paper` #faf9f6, `--paper-warm` #f3f1eb, `--rule` #dddbd4, `--accent` #c0392b
- Style: editorial/newspaper aesthetic, serif-heavy, academic
- No frameworks — pure HTML/CSS/JS
- Responsive breakpoint: ~740px
- Scroll reveal: IntersectionObserver, already in index.html

## MVP scope (current phase)
- Single data source: TÜİK only (Mart 2026 data)
- ITO (Istanbul-only index) is out of scope for MVP
- TL input mode only — user enters monthly amounts, system normalizes to weights
- 9 spending categories (see spec §3)
- Onboarding screen → spending form → results screen
- No backend, no data storage — all calculations in browser

## Calculator logic (spec §5)

KişiselTÜFE = Σ_i [ w_i × Σ_k (split_ik × π_k) ]

- Normalize user inputs → weights w_i
- Apply TÜİK sub-category splits (spec §4.1)
- Weighted sum of price changes = personal inflation rate
- Cost impact: previous_year_estimate = current_spend ÷ (1 + personal_rate)

## Imputation (spec §5.4 and §9)
If user leaves categories blank AND selected region + income bracket:
- Fill missing weights from HBA 2024 regional data (spec §9)
- Mark imputed categories as "tahmini" in results
- If no region/income selected: blank categories get zero weight

## Income brackets (spec §10.4, Mart 2026)
- 1st quintile: ≤ 45,000 TL/month
- 2nd quintile: 45,000 – 71,000 TL
- 3rd quintile: 71,000 – 105,000 TL
- 4th quintile: 105,000 – 164,000 TL
- 5th quintile: > 164,000 TL

## Current status
`hesapla.html` already includes: full calculator, imputation logic, 5-step expectation survey (Phase 2 RCT), Google Sheets integration via `sepetSheetsGonder()`, basket save/load. Deploy target.

## Roadmap (do not build these in MVP)
- ITO support (when region = Istanbul)
- Monthly tracking with localStorage
- Basket comparison visualization
