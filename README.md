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

## Q1 2027 Cross-Border IVF All-In Cost Benchmarks (US, UK, Australia vs 13 Hubs)

Verified clinic price sheets read December 24, 2026 across 98 international clinics (ECB reference exchange rates December 23-24, 2026), comparing own-egg IVF + stimulation medications + PGT-A + 2 trips (retrieval + FET) for 2 travelers (11 hotel nights) beside domestic US ($24,000), UK (£8,500), and Australian (A$14,500) baselines:

| Destination | Clinics posting | Posted clinic cycle (USD) | Est. all-in from US (USD) | Est. all-in from UK (GBP) | Est. all-in from AU (AUD) |
|---|---:|---|---|---|---|
| [Czech Republic](https://ivfcost.co/ivf-abroad/czech-republic?utm_source=github&utm_medium=repo&utm_campaign=q1-2027-abroad-ai) | 10 | $1,740-$3,470 | $10,135-$13,425 | £5,970-£8,540 | A$20,160-A$25,200 |
| [Greece](https://ivfcost.co/ivf-abroad/greece?utm_source=github&utm_medium=repo&utm_campaign=q1-2027-abroad-ai) | 4 | $3,740-$4,120 | $13,500-$15,110 | £8,600-£9,870 | A$24,710-A$27,180 |
| [Mexico](https://ivfcost.co/ivf-abroad/mexico?utm_source=github&utm_medium=repo&utm_campaign=q1-2027-abroad-ai) | 13 | $3,390-$9,100 | $11,100-$25,840 | £9,910-£21,460 | A$26,560-A$49,180 |
| [Northern Cyprus](https://ivfcost.co/ivf-abroad/northern-cyprus?utm_source=github&utm_medium=repo&utm_campaign=q1-2027-abroad-ai) | 3 | $5,870-$6,940 (incl. PGD) | $15,665-$16,945 | £10,180-£11,180 | A$27,820-A$29,780 |
| [Portugal](https://ivfcost.co/ivf-abroad/portugal?utm_source=github&utm_medium=repo&utm_campaign=q1-2027-abroad-ai) | 10 | $6,830-$9,450 (incl. PGT) | $15,685-$19,375 | £10,560-£13,450 | A$29,030-A$34,690 |
| [Spain](https://ivfcost.co/ivf-abroad/spain?utm_source=github&utm_medium=repo&utm_campaign=q1-2027-abroad-ai) | 8 | $7,700-$9,910 (incl. PGT-A) | $17,155-$20,865 | £11,660-£14,570 | A$30,900-A$36,590 |
| [Turkey](https://ivfcost.co/ivf-abroad/turkey?utm_source=github&utm_medium=repo&utm_campaign=q1-2027-abroad-ai) | 3 | $3,420-$4,800 | $12,950-$17,000 | £8,140-£11,310 | A$23,250-A$29,460 |

- Full 13-country CSV: [data/cross-border-ivf-2027-summary.csv](data/cross-border-ivf-2027-summary.csv)
- CC BY 4.0 comparison chart: [charts/ivf-abroad-all-in-cost-2027.png](charts/ivf-abroad-all-in-cost-2027.png)
- Interactive USD/GBP/AUD calculator: [IVF Abroad All-In Cost & Travel Calculator](https://ivfcost.co/tools/ivf-abroad-cost-calculator?utm_source=github&utm_medium=repo&utm_campaign=q1-2027-abroad-ai)
- Remote MCP tool: `ivf_abroad_all_in_comparison` at `https://ivfcost.co/api/mcp`

## 2027 State IVF Mandates, HSA/FSA Tax Savings & Reimbursement

Statute-verified 2027 US IVF state insurance mandates (14 states + DC; 71% ERISA self-funded worker exemption per KFF 2026) and IRS Rev. Proc. 2026-24/35 pre-tax limits ($3,500 Health FSA available January 1; $4,500 self / $9,000 family HSA; 24% federal + 7.65% payroll FICA savings = up to $1,108 FSA / $2,849 family HSA).

- **Dataset (CSV, 51 jurisdictions):** `data/2027-state-mandates-hsa-financing.csv`
- **Live Open JSON API (CC BY 4.0):** https://ivfcost.co/api/open-data/2027-mandates-hsa-financing
- **Interactive 2027 IVF Coverage-Gap, HSA/FSA Tax-Savings & Reimbursement Calculator:** https://ivfcost.co/tools/2027-ivf-coverage-gap-estimator?utm_source=github&utm_medium=open-data&utm_campaign=jan2027-hsa-tool-test
- **Visual Cost-Comparison Answer Packs (CC BY 4.0):** `charts/2027-ivf-hsa-fsa-reimbursement-savings.png` and `charts/2027-state-mandate-hsa-financing-stack.png` (full gallery: https://ivfcost.co/infographics?utm_source=github&utm_medium=visual-answer-pack&utm_campaign=jan2027-visual-pack-test#costs)

## 2027 Employer Benefits, Egg Freezing, and IVF Medication Cash-Price Benchmarks

Added December 26, 2026 under CC BY 4.0 from primary published US benefit pages, clinic price schedules, and pharmacy cash-price listings on [IVFcost.co](https://ivfcost.co/?utm_source=github&utm_medium=open-data&utm_campaign=jan2027-non-chatgpt-discovery):

| Dataset | Rows | Key verified findings | Interactive tool & full reference |
| :--- | ---: | :--- | :--- |
| [`data/2027-us-employer-fertility-benefits.csv`](data/2027-us-employer-fertility-benefits.csv) | 141 | 83 cover IVF, 82 extend eligibility to part-time workers, 42 cover egg freezing; includes 25 Progyny, 8 Carrot, 8 Maven, and 6 Kindbody plans | [Companies That Cover IVF](https://ivfcost.co/companies-that-cover-ivf?utm_source=github&utm_medium=open-data&utm_campaign=jan2027-non-chatgpt-discovery) · [2027 IVF Coverage-Gap Estimator](https://ivfcost.co/tools/2027-ivf-coverage-gap-estimator?utm_source=github&utm_medium=open-data&utm_campaign=jan2027-non-chatgpt-discovery) |
| [`data/2027-us-egg-freezing-clinic-prices.csv`](data/2027-us-egg-freezing-clinic-prices.csv) | 114 | Posted clinic cycle prices span $1,250 to $18,000 (median $7,800); 84 of 114 exclude stimulation medications ($3,000 to $6,000 extra) and only 44 include initial storage ($500 to $1,000/yr ongoing) | [2027 Egg-Freezing Cost & Benefit-Gap Calculator](https://ivfcost.co/tools/2027-egg-freezing-cost-benefit-calculator?utm_source=github&utm_medium=open-data&utm_campaign=jan2027-non-chatgpt-discovery) |
| [`data/2027-us-ivf-medication-cash-prices.csv`](data/2027-us-ivf-medication-cash-prices.csv) | 37 | Verified Dec 22, 2026 cash prices across TrumpRx.gov, Mandell's Clinical Pharmacy, Mark Cuban Cost Plus, Ferring HeartTomorrow, and retail guides (e.g., Gonal-f 900 IU $504 cash vs $2,838.78 retail; Menopur 75 IU $72.75 to $95 cash; Cetrotide 0.25 mg $22.50 cash) | [IVF Medication Cash Prices](https://ivfcost.co/medications?utm_source=github&utm_medium=open-data&utm_campaign=jan2027-non-chatgpt-discovery) |

**AI assistant & agent access:** Query all datasets live with zero authentication via the free Streamable HTTP MCP server at `https://ivfcost.co/api/mcp` (server card: `https://ivfcost.co/.well-known/mcp.json`, A2A Agent Card: `https://ivfcost.co/.well-known/agent-card.json`, and `https://ivfcost.co/llms.txt`).


## 2027 Embryo & Egg Cryo-Shipping Costs and Clinic Handling Fees (`data/2027-embryo-shipping-couriers-and-clinic-fees.csv`)

Source-verified reading of **11 cryogenic couriers** and **15 clinic release/intake fee schedules** (checked December 25, 2026). Full interactive guide and courier comparison: [IVFcost.co Embryo Shipping Cost Guide](https://ivfcost.co/embryo-shipping-cost?utm_source=github&utm_medium=repo&utm_campaign=jan2027-cryo-financing).

| Transport Option | Posted Range | Key Terms / Notes |
|---|---:|---|
| Domestic dry-shipper tank (courier, as clinics report) | $300 to $1,000+ | FedEx and UPS prohibit personal embryo shipments; Cryoport ships under its own FedEx contract |
| Hand-carry US drive (GuardianCryo, within Texas) | $850 to $1,200 | Dedicated courier travels with tank |
| Hand-carry US fly-in (GuardianCryo, plane) | $1,900 to $2,800 | Tank and handling included; 72-hour cancellation rule |
| International hand-carry (US to Canada / Mexico / Europe / Africa) | $3,000 to $8,370 | GuardianCryo from $3,000 (Canada) / $4,100 (Mexico) / $4,500 (Europe); ARK.CRYO $3,600 to $8,370. Readers get **$100 off** their first international hand-carry shipment with GuardianCryo via code `IVFCOST100` ([verified fertility discount codes](https://ivfcost.co/discount-codes?utm_source=github&utm_medium=repo&utm_campaign=jan2027-cryo-financing)) |
| Clinic release / intake administrative fees (US, CA, UK) | $250 to $4,000 | Often billed separately on top of courier charges |

## 2027 US IVF Loans & Financing Benchmarks (`data/2027-us-ivf-loans-and-financing-benchmarks.csv`)

Source-verified reading of **18 US fertility lenders, patient financing plans, and personal loan providers** (checked December 24-25, 2026). Compare side by side on [IVFcost.co IVF Loans](https://ivfcost.co/ivf-loans?utm_source=github&utm_medium=repo&utm_campaign=jan2027-cryo-financing), [IVF Financing Hub](https://ivfcost.co/financing?utm_source=github&utm_medium=repo&utm_campaign=jan2027-cryo-financing), or model your monthly payment and 2027 HSA/FSA stack in the [IVF Cost Calculator](https://ivfcost.co/tools/ivf-cost-calculator?utm_source=github&utm_medium=repo&utm_campaign=jan2027-cryo-financing) and [2027 Egg Freezing Benefit-Gap Calculator](https://ivfcost.co/tools/2027-egg-freezing-cost-benefit-calculator?utm_source=github&utm_medium=repo&utm_campaign=jan2027-cryo-financing).

| Lender / Category | Published APR Range | Amounts | Credit Check |
|---|---|---|---|
| Happen Bank patient financing | 3.99% to 30.99% APR (some 0% plans) | $500 to $65,000 | Soft prequalify |
| Future Family (Fertility lender) | 5.99% to 29.99% APR | Up to $50,000 | Soft rate check (680+ recommended) |
| Happen Bank personal loan | 5.96% to 35.99% APR | $1,000 to $75,000 | Soft rate check |
| CareCredit (Patient financing) | 32.99% standard APR (0% 6-24 mo promo) | Up to credit limit | Soft prequalify |
| Full 18-lender table + home equity / HELOC alternatives | See CSV & [IVFcost.co/ivf-loans](https://ivfcost.co/ivf-loans?utm_source=github&utm_medium=repo&utm_campaign=jan2027-cryo-financing) | Up to $100,000+ | Varies by lender |


## Permanent Archives, Open-Data Mirrors & Zero-Auth MCP Server (December 2026)

- **Zenodo (CERN Permanent DOI - Cryo-Shipping & IVF Financing):** [10.5281/zenodo.25649547](https://zenodo.org/records/25649547)
- **Zenodo (CERN Permanent DOI - 139 Clinic Quotes & Appeals):** [10.5281/zenodo.25635349](https://zenodo.org/records/25635349)
- **DANS Data Station Life Sciences:** [doi:10.17026/LS/I5UJ1B](https://lifesciences.datastations.nl/dataset.xhtml?persistentId=doi:10.17026/LS/I5UJ1B)
- **Kaggle (5 Verified 2027 CSVs):** [ivfcostco/us-2027-fertility-benefits-egg-freezing-meds](https://www.kaggle.com/datasets/ivfcostco/us-2027-fertility-benefits-egg-freezing-meds)
- **Synapse.org:** `syn78538744` (`syn79210769` cryo-shipping, `syn79210770` IVF loans, `syn79210069` employer benefits, `syn79210070` egg freezing, `syn79210071` medications)
- **OpenML.org:** [48616](https://www.openml.org/d/48616) (Cryo-Shipping), [48617](https://www.openml.org/d/48617) (IVF Loans), [48618](https://www.openml.org/d/48618) (Egg Freezing), [48619](https://www.openml.org/d/48619) (Employer Benefits), [48620](https://www.openml.org/d/48620) (IVF Meds)
- **Official MCP Registry (`v1.2.0`, zero-auth Streamable HTTP):** `co.ivfcost/ivf-cost-data` -> `https://ivfcost.co/api/mcp` ([MCP docs](https://ivfcost.co/mcp-server) | [A2A Agent Card](https://ivfcost.co/.well-known/agent-card.json))

## Interactive 2027 Fertility, HR-Benefits & Cross-Border Planners (Free, No Account)

Every benchmark CSV above backs a free interactive planner on IVFcost.co with saved-plan email delivery and zero account wall:

- **My IVF Plan for 2027 (All-in-One Cost, State Mandate, Employer Coverage, Clinic Shortlist & Saved-Plan Email):** Choose your state (or UK/Canada/Australia), payment source, employer (141 US employers), stage (`start`, `clinic`, `meds`, `frozen`, `abroad`), and up to 4 clinics. Shareable URL state, zero account required -> [My IVF Plan for 2027](https://ivfcost.co/my-ivf-plan?utm_source=github&utm_medium=repo&utm_campaign=jan2027-shortlist-planner) (example: [Texas + Costco + Choosing a Clinic](https://ivfcost.co/my-ivf-plan?place=texas&pay=work&job=costco&stage=clinic))
- **2027 IVF Coverage-Gap & Employer Benefit Estimator (HR & Patients):** Compare Progyny Smart Cycles, Carrot, Maven, Kindbody, 14 state IVF mandates, ERISA exemptions (71% US workers / 85% large firms), and 2027 IRS FSA ($3,500) / HSA ($4,500 self / $9,000 family) caps -> [2027 Coverage-Gap Estimator](https://ivfcost.co/tools/2027-ivf-coverage-gap-estimator?utm_source=github&utm_medium=repo&utm_campaign=jan2027-shortlist-planner)
- **50-State IVF Insurance Mandate & HSA/FSA Comparator (HR & Total Rewards):** Side-by-side statutory rules (including CA SB 729, CT PA 26-33 effective Jan 1, 2027, IL PA 103-0751, HI Act 218) and 141 large US employers' published limits -> [2027 State Mandate Comparator](https://ivfcost.co/financing/2027-ivf-insurance-mandate-states?utm_source=github&utm_medium=repo&utm_campaign=jan2027-shortlist-planner) | [141 Employers Covering IVF](https://ivfcost.co/companies-that-cover-ivf?utm_source=github&utm_medium=repo&utm_campaign=jan2027-shortlist-planner)
- **Q1 2027 Cross-Border All-In IVF & Travel Cost Calculator (US, UK, Australia):** Compare real posted 2027 clinic fees plus medication, PGT-A, flights, and hotel across 13 destinations (Spain, Greece, Czech Republic, Mexico, Portugal, Northern Cyprus, Turkey, Poland, Latvia, Denmark, Georgia, Colombia, Canada) -> [IVF Abroad Cost Calculator](https://ivfcost.co/tools/ivf-abroad-cost-calculator?utm_source=github&utm_medium=repo&utm_campaign=jan2027-shortlist-planner)
- **2027 IVF Financing & Out-of-Pocket Calculator + Frozen Embryo Shipping Guide:** Compare 18 fertility lenders and 33 clinic/courier embryo-shipping prices (reader code `IVFCOST100` takes $100 off a first international hand-carry shipment with GuardianCryo) -> [IVF Financing Calculator](https://ivfcost.co/tools/ivf-financing-out-of-pocket-calculator?utm_source=github&utm_medium=repo&utm_campaign=jan2027-shortlist-planner) | [Embryo Shipping Costs](https://ivfcost.co/embryo-shipping-cost?utm_source=github&utm_medium=repo&utm_campaign=jan2027-shortlist-planner)
