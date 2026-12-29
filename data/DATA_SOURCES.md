# Future Mine Map — Verified Data Sources & Corrections (as of 29 Dec 2026)

## Critical Corrections Caught While Fetching Data
1. **Chemistry fix (important before judges see it!):** The older HTML cheat sheet listed *TVS iQube* and *Bajaj Chetak* as LFP. Live OEM specs confirm:
   - **TVS iQube:** NMC
   - **Bajaj Chetak:** NMC
   - **Hero Vida (V1/V2):** NMC
   - **Ather 450X:** NMC (while **Ather Rizta** splits LFP + NMC by variant)
   - **Ola S1 range:** Split — **NMC** on premium S1 Pro, **LFP** on newer mass-market S1 Z (Bharat Cell)
2. **₹2,400 / ₹720 statutory reconciliation (resolved!):**
   - **Environmental Compensation (EC)** cap for lithium-ion non-compliance = **₹2,400/kg** (vs ~₹18/kg lead-acid).
   - **EPR Credit Floor Price** (Rule 10, BWM Rules 2022) = **30% of EC** = **₹720/kg**!
   - Both decks were right — pitch deck cited EC ceiling, China deck cited EPR credit band (`₹720–₹2,400/kg`).
3. **CPCB Parliament Reply (Rajya Sabha, 24 Dec 2026) — Verified FY 2025–26 counts:**
   - **166** total registered recyclers = **134 Lead only**, **16 Lithium only**, **16 Both Lead & Lithium** (**32** authorized for lithium-ion total).
   - Note why industry reports cite `675+` lead-acid recyclers: different cumulative/SPCB vs active CPCB EPR portal cohorts. Keep that footnote explicit.
4. **Telangana Vahan migration (2026):**
   - Telangana transitioned from its independent state RTA portal to **central Vahan 4.0 in March 2026** (brief Mar–Apr blackout, backfilled by May 2026). Pre-2026 PIB tables exclude Telangana & Lakshadweep.
5. **PIB PRID 2084148 scope correction:**
   - PRID 2084148 (13 Dec 2024) contains **cumulative EV registrations Apr 2019 – Mar 2024**, *not* FY 2024–25 / FY 2025–26 state-wise E-2W tables.

## Starter Files Already Generated in This Folder
- `e2w_national_totals.csv` — Verified FY 2022–23 to FY 2025–26 E-2W national benchmarks
- `e2w_state_registrations_seed.csv` — Exact FY 2022–23 top 8 (PIB) + FY 2024–25 top 7 tracker bands
- `metal_intensity_per_kwh.csv` — LFP, NMC 523, NMC 811, NMC_AVG low/mid/high kg/kWh
- `indian_e2w_bom_table.csv` — 11 popular Indian E-2W variants with verified chemistries + inferred pack metals
- `cpcb_recyclers_seed.csv` — 9 major verified lithium-ion recyclers (exact R-code/capacity/city left as `VERIFY_ON_PORTAL` — never fabricated)

## Direct Links for Raw Bulk Downloads (10-Minute Browser Checklist)
These portals are interactive, huge, or require captcha/account export, so grab them manually and drop into `data/raw/`:

1. **Full 36-state/UT × Month E-2W CSV (incl. FY 2024–25, FY 2025–26 & Telangana 2026):**
   - Official PIB FY 2022–23 & YTD 2023–24 annexure: https://pib.gov.in/PressReleaseIframePage.aspx?PRID=2004449
   - MoRTH Vahan 4 Dashboard: https://vahan.parivahan.gov.in/vahan4dashboard/ (filter: Vehicle Category = Two Wheeler, Fuel = Electric(BOV), Y-axis = State, X-axis = Month/Year)
   - Clean downloadable alternative: https://dataful.in/ and live tracker https://solentra.in/
2. **Exact CPCB Registered Recycler Table (R1–R4 codes, cities, capacities):**
   - https://eprbattery.cpcb.gov.in/user/recyclerview → export/copy active `R2`, `R3`, `R4` lithium-ion rows into `cpcb_recyclers_seed.csv`
3. **Battery Ageing Datasets (for Kaustubh's AI model):**
   - **Deng et al. 2023 (20 NMC EV taxis, ~29 months):** https://github.com/BatICM/battery-charging-data-of-on-road-electric-vehicles
   - **NASA PCoE Li-ion Aging (CSV):** Search Kaggle for `"NASA Battery Degradation Dataset cycle-level CSV"` (~625 KB cleaned version; skip raw `.mat`)
   - **Temperature-Grouped SOH (Mendeley):** Search Mendeley Data for `"EV Lithium Ion Battery State of Health temperature"`
4. **Stage B Open-Pack Computer Vision Dataset:**
   - **Roboflow Universe `EV-Battery-Components`:** Search `universe.roboflow.com` for `EV-Battery-Components` (classes: casing, modules, BMS, connectors, busbars, cables, fasteners)
