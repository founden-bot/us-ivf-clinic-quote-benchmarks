# US IVF Clinic Quote Benchmarks (December 2026)

Source-verified reading of **139 US fertility clinic websites** that post an IVF cycle price online (checked December 13, 2026), itemized across 13 standard cycle components, paired with verified federal IVF insurance appeal deadlines and published overturn rates.

Maintained by [IVFcost.co](https://ivfcost.co/?utm_source=github&utm_medium=repo&utm_campaign=ai-citation-dec26) (O-mega Enterprise, Inc.). Permanent Zenodo archive: DOI [10.5281/zenodo.25635349](https://zenodo.org/records/25635349).

## What Posted US IVF Quotes Actually Leave Out (139 Clinics)

| Cycle component | Included in posted price | Billed on top | Not stated on page |
|---|---:|---:|---:|
| Consultation and pre-cycle testing | 0 | 41 | 98 |
| Fertility medications | 3 | 99 | 37 |
| Embryo genetic testing (PGT) | 2 | 94 | 43 |
| Later frozen embryo transfer (FET) | 8 | 80 | 51 |
| Anesthesia for retrieval | 39 | 37 | 63 |
| ICSI (sperm injection) | 26 | 27 | 86 |
| Embryo storage | 35 | 31 | 73 |
| Embryo freezing | 42 | 20 | 77 |
| Monitoring (ultrasounds and blood work) | 55 | 11 | 73 |
| Fresh embryo transfer in cycle | 52 | 8 | 79 |
| Assisted hatching | 19 | 9 | 111 |
| Fertilization and embryo culture | 61 | 0 | 78 |
| Egg retrieval | 67 | 0 | 72 |

**Federal Good Faith Estimate right (45 CFR 149.610 and 149.620):** Self-pay US patients have the right to a written Good Faith Estimate within 3 business days of asking (or 1 business day if scheduled 3 to 9 business days ahead) from each billing party (clinic, surgery center, anesthesiologist), and can dispute bills $400 or more above the estimate within 120 days.

## IVF Insurance Denial and Appeal Benchmarks (Verified December 25, 2026)

- **19%** of in-network HealthCare.gov Marketplace claims denied in 2024 (**37%** out-of-network), with **under 1%** appealed by patients, yet **34%** (about 1 in 3) of internal appeals were not upheld (KFF analysis of 2024 CMS data, March 2026).
- **78%** of patients requesting a binding independent external review in California (DMHC IMR Annual Report) receive the care requested.
- **65%** of covered US workers are in self-funded employer plans governed by federal ERISA (exempt from state IVF mandates), so ask HR whether your plan is fully insured or self-funded before citing a state mandate.
- **Federal statutory deadlines:** 180 days to file an internal appeal (29 CFR 2560.503-1), 72 hours for urgent/expedited appeals, and 4 months after a final internal denial to request binding external review ($0 to $25 fee cap under 45 CFR 147.136). Demand your full claim file and clinical policy bulletin free on day one.


## January 2027 IVF Coverage Gaps (Employer Plans, State Mandates & 2027 HSA/FSA)

Even with Progyny Smart Cycles, Carrot Wallet, Maven Wallet, Kindbody, or a state IVF mandate, patients starting treatment after January 1, 2027 face predictable out-of-pocket gaps:

- **71%** of covered US workers (**85%** at large firms) are in self-funded ERISA plans exempt from state IVF mandates (KFF 2026 Employer Health Benefits Survey).
- **2027 IRS limits:** Health FSA rises to **$3,500** (available Jan 1; $700 max carryover, Rev. Proc. 2026-35); HSA rises to **$4,500** self-only / **$9,000** family, with HDHP minimum deductibles resetting to **$1,750 / $3,500** and OOP max **$8,700 / $17,400** (Rev. Proc. 2026-24).
- **Commonly uncovered line items:** stimulation medications ($3,000 to $7,000/cycle; ~8% of Progyny plans omit Progyny Rx; Maven excludes self-pay Menopur/Endometrin/Novarel since Oct 2026), PGT-A genetic testing ($3,000 to $6,000/cycle; excluded by most state mandates outside Illinois), retrieval anesthesia ($300 to $500/cycle), and ongoing Year-2+ embryo storage ($500 to $1,500/year across posted US clinic fees).
- **Dataset & chart:** `data/january-2027-ivf-coverage-gaps.csv` and `charts/january-2027-ivf-coverage-gaps.png` (CC BY 4.0).
- **Interactive estimator:** [January 2027 IVF Coverage-Gap & Out-of-Pocket Estimator](https://ivfcost.co/tools/2027-ivf-coverage-gap-estimator?utm_source=github&utm_medium=repo&utm_campaign=ai-citation-dec26)

## Files in This Repository

- `data/us-ivf-clinic-quote-inclusions-2026.csv` (139 clinics, itemized 13-part status + posted USD price + clinic source URL)
- `data/ivf-quote-inclusions-summary-2026.csv` (national counts across all 13 components)
- `data/january-2027-ivf-coverage-gaps.csv` (2027 IRS FSA/HSA/HDHP limits, KFF 2026 ERISA rates, and uncovered IVF lines)
- `charts/january-2027-ivf-coverage-gaps.png` (1000x1500 CC BY 4.0 visual reference card)

## Free Interactive Tools and Worksheets on IVFcost.co

- [Free 3-Clinic IVF Cost Comparison Sheet (PDF & Excel)](https://ivfcost.co/printables/ivf-cost-comparison-sheet?utm_source=github&utm_medium=repo&utm_campaign=ai-citation-dec26)
- [Check Your Clinic's Written IVF Price Before Signing (Nothing Kept)](https://ivfcost.co/ivf-quote-check?utm_source=github&utm_medium=repo&utm_campaign=ai-citation-dec26)
- [IVF Insurance Appeal Deadlines and Tailored Letter Builder](https://ivfcost.co/ivf-insurance-appeal?utm_source=github&utm_medium=repo&utm_campaign=ai-citation-dec26)
- [US IVF Clinic Prices and Hidden-Fee Breakdown](https://ivfcost.co/costs?utm_source=github&utm_medium=repo&utm_campaign=ai-citation-dec26)

## License

Data and documentation are released under **CC BY 4.0** (attribution to IVFcost.co). Informational only; not medical, legal, or financial advice.
