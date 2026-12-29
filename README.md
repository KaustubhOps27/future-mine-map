# Future Mine Map

Working datasets and source notes for our CSIR-NEERI Sustainovate AI 2026 project (Waste to Wealth and Circularity track). Built by a team of four B.Tech Production Engineering students at NIT Trichy.

The idea is simple: estimate when and where electric two-wheeler (E-2W) batteries will retire across India, figure out roughly what metals are inside them, and pair that with basic pack tracking and scanning so fewer batteries leak to unapproved scrap buyers.

## What's in each file

All files right now are under `data/`:

- **`e2w_national_totals.csv`** (4 rows)
  India-wide E-2W sales/registrations per year from FY 2022-23 (about 7.2 lakh) to FY 2025-26 (about 14.0 lakh). We use this to cross-check our state numbers and line up with the 70% collection rule kicking in from FY 2026-27.

- **`e2w_state_registrations_seed.csv`** (16 rows)
  Starter state-level numbers: top 8 states for FY 2022-23 from the PIB release, top 7 rough ranges for FY 2024-25 from Vahan trackers, plus a placeholder row showing Telangana was missing in the older central data. This feeds the India map until we export the full 36-state monthly CSV from Vahan or Dataful.

- **`metal_intensity_per_kwh.csv`** (28 rows)
  Low, mid, and high estimates (in kg per kWh) for lithium, nickel, cobalt, manganese, graphite, copper, and aluminium across LFP, NMC 523, NMC 811, and an NMC average. Used to turn battery counts into rough metal weights.

- **`indian_e2w_bom_table.csv`** (11 rows)
  A basic specs sheet for common Indian electric scooters (Ather 450X, Ather Rizta, Ola S1 Pro, Ola S1 Z, TVS iQube, TVS iQube ST, Bajaj Chetak, Hero Vida V2 Pro, River Indie, Simple One). Lists kWh, confirmed battery chemistry, and rough metal estimates per pack. Powers the closed-pack workshop lookup (read the sticker, match the model, estimate what's inside).

- **`cpcb_recyclers_seed.csv`** (9 rows)
  Starter list of known lithium-ion recyclers (LOHUM, Attero, Rubamin, Gravita, Tata Chemicals, Recyclekaro, LICO, Sungeel, Ziptrax). Any plant city, capacity, or exact R1 to R4 code we haven't pulled straight from the CPCB portal is left as `VERIFY_ON_PORTAL` instead of guessing.

- **`DATA_SOURCES.md`**
  Links to every source, corrections we found while double-checking, and the list of bigger files we still need to download manually.

`data/raw/` is just an empty folder for dropping large raw downloads later. It's ignored by git so the repo stays small.

## Labels used in the CSVs

- `Verified`: taken straight from an official release or confirmed OEM spec.
- `Inferred`: calculated from published ratios (like kWh times kg/kWh midpoint) or tracker ranges.
- `Missing` / `VERIFY_ON_PORTAL`: left blank on purpose until we pull the exact number from the portal.

## A few things we fixed while checking sources

1. **Battery chemistry:** Our earlier notes put TVS iQube and Bajaj Chetak under LFP. Checking OEM specs showed TVS iQube, Bajaj Chetak, Hero Vida, and Ather 450X all use NMC. LFP shows up in newer split models like certain Ather Rizta variants and Ola's S1 Z.
2. **Rs 720 vs Rs 2,400 per kg lithium:** Both numbers from our decks refer to the same rule (BWM Rules 2022, Rule 10). Rs 2,400/kg is the environmental compensation cap for lithium, and the EPR credit floor price is 30% of that, which is Rs 720/kg.
3. **Registered recyclers:** A Rajya Sabha reply on 24 Dec 2026 gave 166 registered recyclers on the CPCB portal for FY 2025-26: 134 lead only, 16 lithium only, and 16 handling both (so 32 total for lithium-ion).
4. **Telangana data:** Telangana moved from its state RTA portal to central Vahan 4.0 in March 2026. There was a short gap in March and April, backfilled by May 2026.
5. **PIB PRID 2084148:** That release actually covers cumulative EV registrations from April 2019 to March 2024, not FY 2024-25 or FY 2025-26 state-wise E-2W data.

## Still left to download (drop into `data/raw/`)

Links are in `data/DATA_SOURCES.md`:

- Full 36-state/UT monthly E-2W CSV from Vahan 4, Dataful, or Solentra
- Exact active R2, R3, and R4 rows from `eprbattery.cpcb.gov.in`
- Battery ageing datasets (Deng et al. 2023 taxi CSVs, NASA cycle-level CSV, Mendeley temperature SOH)
- Open-pack teardown image dataset (`EV-Battery-Components` on Roboflow)
