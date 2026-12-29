# Future Mine Map

> **CSIR-NEERI Sustainovate AI 2026** | Track: Waste to Wealth & Circularity (`WCR`)  
> Team: B.Tech. Production Engineering, NIT Tiruchirappalli

Future Mine Map forecasts **when and where electric two-wheeler (E-2W) batteries will retire across India**, estimates the **recoverable metals inside them** (lithium, nickel, cobalt, manganese, graphite, copper, aluminium), and pairs forecasting with **battery tracking & scanning** to flag informal-sector leakage early.

---

## Repository Structure

```text
future-mine-map/
├── README.md
├── .gitignore
└── data/
    ├── e2w_national_totals.csv
    ├── e2w_state_registrations_seed.csv
    ├── metal_intensity_per_kwh.csv
    ├── indian_e2w_bom_table.csv
    ├── cpcb_recyclers_seed.csv
    └── DATA_SOURCES.md
```

---

## What Each File Is For

| File | Rows | What It Contains | Why We Need It |
| --- | ---: | --- | --- |
| `data/e2w_national_totals.csv` | 4 | India-wide annual E-2W sales/registrations from **FY 2022–23 (`7.2 L`)** to **FY 2025–26 (`14.0 L`)**, with source notes and confidence tags. | Sanity-checks state totals and anchors the **70% BWMR collection target** triggered starting FY 2026–27. |
| `data/e2w_state_registrations_seed.csv` | 16 | State-wise E-2W registrations: exact FY 2022–23 top 8 states (PIB Feb 2024), FY 2024–25 top 7 tracker bands, and a Telangana gap marker. | Feeds the **India map and retirement forecast** (more scooters sold → more retiring batteries 4–7 years later). Starter seed until full 36-state × month Vahan/Dataful CSV is exported. |
| `data/metal_intensity_per_kwh.csv` | 28 | Low / mid / high **kg per kWh** estimates for `LFP`, `NMC_523`, `NMC_811`, and `NMC_AVG` across Li, Ni, Co, Mn, graphite, Cu, and Al. | Converts *"number of retiring batteries"* into **estimated tonnes of recoverable metals** ("urban mining"). |
| `data/indian_e2w_bom_table.csv` | 11 | Bill-of-Materials cheat sheet for popular Indian E-2Ws (Ather 450X / Rizta, Ola S1 Pro / S1 Z, TVS iQube / ST, Bajaj Chetak, Hero Vida V2 Pro, River Indie, Simple One) with confirmed chemistry, kWh, and inferred metal weights. | Powers **Stage A scanning** (sticker OCR → OEM lookup → estimated chemistry & metals inside a sealed pack, without claiming camera X-ray). |
| `data/cpcb_recyclers_seed.csv` | 9 | Major formal lithium-ion recyclers (LOHUM, Attero, Rubamin, Gravita, Tata Chemicals, Recyclekaro, LICO, Sungeel, Ziptrax). Unverified `R1–R4` codes, cities, and capacities are marked `VERIFY_ON_PORTAL`. | Maps tracked packs to **CPCB-approved recyclers** without guessing registration codes or plant capacities. |
| `data/DATA_SOURCES.md` | — | Fact-check sheet with citations, 5 data/legal corrections caught during verification, and direct links for remaining raw bulk downloads. | Single reference for pitch deck, submission `.docx`, and judge Q&A. |

### Quick Mental Model
- **How many batteries?** → `e2w_national_totals.csv`, `e2w_state_registrations_seed.csv`
- **What metals are inside?** → `metal_intensity_per_kwh.csv`, `indian_e2w_bom_table.csv`
- **Who can legally recycle them?** → `cpcb_recyclers_seed.csv`
- **Where did these numbers come from?** → `DATA_SOURCES.md`

---

## Data Confidence Convention

Every row in the CSVs is honestly separated so estimates are never mixed up with official counts:
- **`Verified`** — directly reported by an official release or confirmed OEM spec.
- **`Inferred`** — derived from published ranges/ratios (e.g. `kWh × kg/kWh midpoint`) or tracker bands.
- **`Missing` / `VERIFY_ON_PORTAL`** — intentionally left blank rather than invented; fill from primary portals.

---

## Key Verified Corrections Logged

1. **OEM chemistry fix:** Older project notes listed *TVS iQube* and *Bajaj Chetak* as LFP. Confirmed OEM specs show **TVS iQube, Bajaj Chetak, Hero Vida, and Ather 450X use NMC**. LFP appears in newer split models (*Ather Rizta* LFP variants, *Ola S1 Z* Bharat Cell).
2. **₹2,400 vs ₹720/kg Li:** Under BWM Rules 2022 (Rule 10), **₹2,400/kg** is the lithium **Environmental Compensation (EC)** cap; the **EPR credit floor price** is **30% of EC = ₹720/kg**.
3. **CPCB recycler count (Rajya Sabha reply, 24 Dec 2026):** For FY 2025–26, **166** registered recyclers on the EPR portal = **134** lead only, **16** lithium only, **16** both (**32** authorized for lithium-ion).
4. **Telangana Vahan migration:** Telangana moved from its state RTA portal to **central Vahan 4.0 in March 2026** (brief Mar–Apr gap, backfilled by May 2026).
5. **PIB PRID 2084148 scope:** Covers cumulative EV registrations **Apr 2019 – Mar 2024**, not FY 2024–25 / FY 2025–26 state-wise E-2Ws.

---

## Still To Download (Manual Bulk Files)

Drop raw bulk downloads into `data/raw/` (git-ignored) — full links are in [`data/DATA_SOURCES.md`](data/DATA_SOURCES.md):
- Full 36-state/UT × month E-2W CSV from **Vahan 4** / **Dataful** / **Solentra**
- Active CPCB `R2` / `R3` / `R4` recycler directory rows from **`eprbattery.cpcb.gov.in`**
- Battery ageing datasets (**Deng et al. 2023** taxi CSVs, **NASA** cycle-level CSV, **Mendeley** temperature-grouped SOH)
- Stage B open-pack teardown CV dataset (**Roboflow `EV-Battery-Components`**)
