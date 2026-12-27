# Domain 17 — Cost of capital, contingency & insurance

Backings: spacecost `reference/operational_costs.csv` rows `Cost of capital (WACC)`, `Contingency reserve`, `Launch insurance` and `Third-party liability insurance`, and spacemission `spacemission/settings.py` `contingency_fraction`, `apply_wacc_compounding` and `charge_insurance`.

Created in Round 75 (2026-09-27). Blocks are appended one per round, newest last.

## R75 - Domain opened (2026-09-27; no sources yet)

Read at economicspace@1f470d4 and spacecost@e831245.

| cell | current value | upstream's stated basis |
|---|---|---|
| `Cost of capital (WACC)` | 0.10 [0.075, 0.15] per year | Boeing 7.5% and Howmet 8.3% (ValueInvesting.io 2026) as the industrial floor; a "startup risk premium to ~10-15%" attributed to Damodaran's industry tables |
| `Contingency reserve` and `calc.py` `contingency_fraction` | 20% [15, 50] of total mission cost; applied after every other line and before WACC | "Industry-standard; first-of-kind missions carry the upper end"; no source |
| `calc.py` `apply_wacc_compounding` | False since v1.22.0 | scope decision: "a discount rate is a statement about whose money this is" |
| `Launch insurance` | 10% [5, 15] of launch + payload value | Gallagher "Plane Talking" Q1 2024: ~6% in early 2023, ~10% after the Intelsat 33e loss |
| `Third-party liability insurance` | $1.5M [0.5M, 3M] per launch | MPL caps cited; the premium has no source |
| `calc.py` `charge_insurance` | False since v1.20.0 | scope decision |

**What a source has to supply:** discount rates used for early-stage space ventures and remote mining; cost growth of first-of-kind missions and agency reserve policy; space insurance premiums by vehicle maturity and loss history; third-party liability premium levels.

**Boundary:** domain 18 holds the regulatory requirement (licence, how MPL is set); this domain what the cover and capital cost. Reliability is domain 16.

## R77 - Sources moved in (2026-09-27)

| id | from | earlier write-ups | files moved here |
|---|---|---|---|
| `damodaran_cost_of_capital_by_industry` | domain 5 | `05_inspace_operations/FINDINGS.md`: Round 44 addition | `extracted_data/r47_damodaran_cost_of_capital_key_numbers.csv`, `extracted_data/r47_damodaran_cost_of_capital_full_table_96_industries.csv` |
| `valueinvesting_io_2026_boeing_howmet_wacc` | domain 5 | `05_inspace_operations/FINDINGS.md`: R74 | none |
| `gallagher_plane_talking_space_market_updates` | domain 5 | `05_inspace_operations/FINDINGS.md`: Round 44 addition; Round 57 addition | `extracted_data/r57_plane_talking_series_key_numbers.csv` |

rc-031 (open, Launch insurance) is written up in domain 5.

## R89 - MPL methodology behind third-party liability (2026-09-30)

- **faa_2017_report_to_congress_updated_mpl_method** [T3, hosted] (2017-04-21, PL 114-90 Sec. 102): the risk-profile method (since April 2015) with thresholds 1-in-10,000,000 third party and 1-in-100,000 government property (p20); MPL = casualties x cost of casualty + property damage; cost of a casualty fixed at $3 million since the first licence in 1988 (p14/p17); STPI's study "suggested that the FAA should adjust its cost of casualty value upward, to approximately double its current value. The FAA is currently reviewing the study" (p17).
- **gao_2018_commercial_space_launch_insurance_mpl_methodology** [T3] (GAO-18-57, 2018-01-16): same thresholds and $3M; property-damage factor 50% -> 25% of casualty cost; federal indemnification above MPL up to $3.1 billion in 2017 (= $1.5B in 1988), the source of CRS R48582's figure; four recommendations, DOT concurred. Hosted since R144.

Premiums track vehicle-specific risk profiles at these thresholds; the caps are unchanged. `extracted_data/r89_mpl_methodology_key_numbers.csv`. No re-pin.

## R108 - Contingency and venture cost of capital (2026-10-03)

| cell | backing (both NTRS, hosted) |
|---|---|
| `Contingency reserve` / `contingency_fraction` | whitley_shinn_2012_economics_nasa_mission_cost_reserves (CADRe): "only one mission had total cost increase within the value of the reserves reported at PDR. All twelve other missions spent as much or more than their reserves"; no evidence that cost growth slows as reserves run out; "strong positive correlation between total mission cost increases and total dollars reserved"; recommends reserves "calculated as a function of overall mission risk rather than setting reserves at a fixed percentage of total costs". The 20% [15, 50] stays a defensible default with its failure mode documented. |
| `Cost of capital (WACC)` | scottoline_coleman_1999_loan_guarantees_tax_incentives_launch_ventures: "Without Loan Guarantees: Interest Rate = 14% or More - With Loan Guarantees: Interest Rate : 7%"; Kelly, Rotary and Pioneer had raised only 5% of their required capital by May 1999. The 0.10 centre sits between the two. |

No candidate.

## R114 - Space-resource hurdle rates; NASA cost growth (2026-10-04)

- `mckeown_2024_hurdle_rate_commercial_space_resource_projects` (abstract; CC BY): hurdle rates "in the range of 25%" and a standard 10% discount rate for comparing projects; the 10% matches upstream's WACC, the 25% is a different quantity.
- `nrc_2010_controlling_cost_growth_nasa_earth_and_space_science_missions` (Summary): prior studies' average NASA cost growth 23-77%, mostly after CDR.
- `parkinson_1999_hidden_costs_of_reliability_and_failure_in_launch_systems`: record only ("up to 20% of launch cost" unchecked).
- `valueinvesting_io_2026_boeing_howmet_wacc` (read live, re-classed): Boeing WACC low/high "10.2%" / "6.6%", range "6.3% - 8.6%", selected "7.5%"; growth 2.0-4.0% (3.0% selected).

`extracted_data/r114_gr_links_key_numbers.csv`.

## R144 - GAO-18-57 hosted and re-verified (2026-10-09)

The full report (24 pp) was reachable this round. Re-checked against R89: $3M per casualty and the 50% -> 25% factor (p9); thresholds "no less than 1 in 10 million" for third parties and "no less than 1 in 100,000" for **government property or personnel** (p11, broader than the R89 paraphrase); "Not doing so could understate the amount of insurance launch companies are required to purchase" (p2); cap "up to $3.1 billion in 2017 (the equivalent to $1.5 billion in 1988)" (p6). No re-pin.

## R153 - Third-party liability premium: two GAO reports (2026-10-12)

- **gao_2012_commercial_space_launches_faa_liability_risk_assessment** (GAO-12-899): "the cost of third party liability insurance for launch companies has been about 1 percent of the dollar amount of coverage they purchased", against an average MPL of "about $99 million" (range ~$23-267 million), so ~$0.99M per launch, inside [0.5, 3]M near the 1.5M centre; "The insurance market is generally willing and able to provide up to $500 million per launch".
- **gao_2017_commercial_space_launch_insurance_faa_calculation_weakness** (GAO-17-366): five active licences in 2016 averaged "about $51 million" MPL ($10-99 million), so ~$0.5M per launch at 1%; the $3M casualty value is "likely too low", and STPI recommended $5-6M (premiums would rise by about a third).

gao.gov refused this machine again, so both are registered from GAO's published summaries. The band covers both points. `extracted_data/r153_liability_premium_key_numbers.csv`.

## R164 - Candidates (2026-10-14)

rc-098 (WACC citation: Damodaran backs the floor only), rc-099 and rc-124 (contingency citations: Whitley & Shinn, NRC 2010), rc-107 (liability premium ~$1.0M per GAO). Texts in `revision_candidates.csv` (open) and `revision_candidates_closed.csv`.

Extracted data: `extracted_data/r164_liability_premium_vs_upstream.csv`.

## R205 - near-miss: Slingshot Aerospace pairing (2026-10-19)

spacecost CITATIONS.md section 4 pairs 'Plane Talking (Gallagher) / Slingshot Aerospace, 2024' for the launch-insurance market rate. Live search on 2026-10-19 found no separate Slingshot artifact: Plane Talking issues are hosted at specialty.ajg.com (Q1/Q3/Q4-2024 located; the Q1-2024 issue is what the insurance row's cell cites), and spacecost/operations.py names only Plane Talking in the row note itself. The registered gallagher_plane_talking_space_market_updates already covers the cited cell; per R96 convention this pairing is documented as a near-miss, not registered.

## R244 - WACC floor anchored on registered Damodaran table (rc-188) (2026-10-23)

Upstream row at b5eb32a: Cost of capital (WACC) value 0.1, range_low 0.075, range_high 0.15; notes open with "Boeing 7.5% / Howmet 8.3% WACC (ValueInvesting.io 2026) as the industrial floor" and then quote Damodaran sector averages Aerospace/Defense 7.60 percent and Metals & Mining 8.20 percent Jan 2026.

In-repo institutional evidence: r47_damodaran_cost_of_capital_full_table_96_industries.csv (extracted live at R47 from the registered page and XLS twin, both hosts byte-identical) carries Aerospace/Defense n=79 Cost of Capital 7.60 percent with delta -10 bps against range_low, Metals & Mining n=73 at 8.20 percent; value 0.10 sits +240 bps above the aerospace anchor per the same file.

Attribution seam: CITATIONS.md line reads "| Damodaran (NYU Stern), Cost of Capital by Industry Sector (Jan 2026); Boeing and Howmet filings | cost-of-capital floor: industry averages, with no startup premium |" - but a sweep of sources.csv id and title fields finds no SEC filing for either company anywhere in the registry; the upstream note itself says those two figures come from ValueInvesting.io model output. The INDEX Sources to replace flag (R240) names price-page class with Damodaran replacement sought, which the note already quotes.

Verdict: open candidate rc-188 (citation; values untouched); upstream untouched. Extracted data: extracted_data/r244_wacc_floor_damodaran_anchor_key_numbers.csv.

## R331 - Terminal salvage still receives the launch-to-sale carry factor (2026-11-02)

Source `economicspace_terminal_salvage_timing_record_2026` (economicspace@54e30b0, spacecost@860bef9, spacevalue@873b91c). calc.py L4648-4649 says "The rig's salvage credit is received once, at the END of the programme", and MODEL.md L1130-1133 rejects compounding a refund forward; the prologue's end bucket has multiplier 1 and the upfront bucket Q=(1+r)^T (L5425-5453). But the tail nets terminal value against rig procurement (L5592-5594), putting it in upfront hardware, and its calendar delta is then multiplied by Q (L5676-5680). The credit becomes `(S/W)*cal_credit*(1+contingency)*Q`, not `(S/W)*cal_credit*(1+contingency)`; under per-sale averaging T cancels from the discount exponent, so nothing justifies the extra Q.

Eighteen `mission_cost_usd` cases, each paired with salvage zero (Falcon 9 reusable kerolox, all 46 operational rows). Principal case: two rigs, one campaign each, 1-year stay, 5-year mission, 10% WACC, 600M USD per rig, 0.50 salvage, utilisation 1/5, so 240M USD terminal value per rig:

| per-mission terminal credit | before contingency USD | with unchanged 20% contingency USD |
|---|---|---|
| receipt at the stated year 5 date | 240,000,000 | 288,000,000 |
| original credit multiplied by 1.1^5 | 386,522,400 | 463,826,880 |
| excess credit / total-cost undercharge | 146,522,400 | 175,826,880 |

Other cases span 1-12 years and 10-20% rates; 50-digit Decimal sums of dated receipts isolate the same extra Q, and turning the calendar flag off does not remove it while WACC is on. In the full evaluator (1e9 kg body, raw silicates at 100 USD/kg, 1,000 kg cap, 1,000 m/s per leg), one rig serving two campaigns (mission 1.25 yr, cadence 0.25 yr, receipt at 1.50) reports 937,819,491.876605 USD/mission with a 120,232,353.131616 USD credit against 106,728,520.842521 at the stated dates; corrected, 951,323,324.165700 USD/mission (+13,503,832.289095). Ten direct and two full pairs show the excess; eight direct and four full controls are inert. WACC is off by default (calc.py L1017), so the default run is unaffected.

Verdict: the end receipt is valued as if received at launch. `rc-262`: keep the terminal credit's date in the cost buckets and calendar. Salvage rule, rate, contingency and averaging unchanged; no ranking effect measured. `extracted_data/r331_terminal_salvage_timing.csv`.

## R376 - Q3 2026 launch-insurance market outlook (2026-11-08)

Gallagher Specialty, *Space Insurance Market Update Q3 2026* (published 2026-10-07), reports that depressed 2026 premium income has led underwriters to increase appetite for heritage launch-vehicle risks, and says competition may create more favourable buyer pricing for well-presented risks. The outlook is conditional and gives no premium-rate percentage.

The pinned spacecost row at `spacecost@19e1a31`, `reference/operational_costs.csv`, remains 10% of launch plus payload value (range 5–15%); its note cites the Q1 2024 Plane Talking issue. The 2026 commentary postdates that anchor and is directionally different from a simple carry-forward of the 2023–24 hardening, but does not quantify a replacement or prove the 10% point is wrong.

Verdict: `rc-294` requests a current, cohort-matched review of the point and range. Keep the estimate unchanged until numerical rate evidence is available. `extracted_data/r376_gallagher_q3_2026_launch_insurance_market.csv`.

## R401 - Aon launch-plus-one-year rate chart (2026-11-08)

**aon_q1_2026_space_insurance_market_report**: Aon’s chart “Theoretical
Capacity and Estimated Rates” plots estimated minimum, typical and maximum
satellite launch-plus-12/16-month rates normalized to launch plus one year
(printed p. 11). Chart readings for 2026 are approximately 5%, 13% and 25%.
Aon says “Premium rates have remained elevated throughout 2024 and 2025 and
are expected to persist into 2026” (p. 11). The spacecost `Launch insurance`
row remains 10%, range 5–15%, at `spacecost@19e1a31`: the point is below the
plotted typical rate but within the broad market spread; the range does not
cover the plotted maximum. Aon does not provide vehicle-heritage or individual
risk cohorts in this chart, so it does not set a replacement value. `rc-294`
remains open for a cohort-matched point and range review. Extracted data:
`extracted_data/r401_aon_launch_insurance_rate_chart.csv`.

## R947 - Spacecost contingency configuration wording (2026-11-18)

- **whitley_shinn_2012_economics_nasa_mission_cost_reserves**: “All twelve other missions spent as much or more than their reserves” (p. 6). The study documents reserve consumption; it does not state that 20% is a typical or standard reserve.
- **nrc_2010_controlling_cost_growth_nasa_earth_and_space_science_missions**: prior studies calculated average cost growth “ranging from 23 percent to 77 percent,” with “a majority of cost growth” after CDR (Summary, printed p. 10). This is historical growth evidence, not a 20% contingency standard or a first-of-kind percentage band.
- **spacecost_contingency_default_code_current_2026**: `spacecost/config.py` calls 20% “typical” for a well-characterised flight programme and says “35-50% for first-of-kind,” then sets `contingency_fraction=0.20`; `spacecost/query.py` applies that fraction to subtotal. The current `Contingency reserve` reference row is 20.0% [15.0, 50.0]% and says no registered source states that 20% is a standard.

Verdict: `rc-813` requests that the active configuration comment match the evidence limits in the reference row, or that cohort-matched evidence be provided for the 20% typical point and the 35-50% first-of-kind guidance. Values remain unchanged; no numeric replacement inferred. Extracted: `extracted_data/r947_spacecost_contingency_default_code.csv`.

## R954 — Spacecost contingency default no longer described as a standard (2026-11-19)

At Spacecost main 868f42890ac97ee40a50d79f7b33863046edb0ff, `SpacecostConfig.contingency_fraction = 0.20` remains the model default. Its comment no longer calls 20% an industry standard or 35–50% first-of-kind guidance; Whitley & Shinn 2012 and NRC 2010 are identified as comparators, not evidence for those contingency bands (`spacecost_contingency_default_code_current_2026`; `whitley_shinn_2012_economics_nasa_mission_cost_reserves`; `nrc_2010_controlling_cost_growth_nasa_earth_and_space_science_missions`; rc-813).

Verdict: the unsupported standard claim is removed; the model default is unchanged. Extracted data: none new.

## R1042 — Launch premium manifest and archived market citation (2026-11-23)

- **economicspace_launch_insurance_manifest_and_archive_record_2026** pins Economicspace main 15c629b7b827d5a382c8c09f5f2702b839b99d71 and Spacecost main 64e51d5197fa5ebb8dd1d910565c000a2b0b86e9. In the insurance-on worksheet, the replacement value is described as “what is launched” (verification_sheet.py L5133–5140). The calculator and worksheet reduce mean launch and tank costs for repeat flights, where the rig stays at the asteroid, and still apply the full rig build value to every campaign (calc.py L6130–6138 and L6354–6377, worked_calculation.py L4391–4407 and L4470–4475).
- The component fixture uses the installed 10% premium, USD 300,000/kg mining hardware and USD 6,000/kg tank rows, a 1,000 kg rig, USD 30M other payload and the original repeat savings on synthetic mass and launch inputs. For four campaigns with one rig the original calculator and worksheet each give USD 34.73M/campaign, versus USD 12.23M under the same rate with the rig on its first manifest. With two rigs the figures are USD 34.84M and USD 19.84M. Single campaign, all first flights, repeat off and insurance off controls agree. **munich_re_space_satellite_launch_insured_value** describes a pre-agreed “replacement value of the satellite” under Launch insurance, with in-orbit cover described separately. **rc-916** addresses the rig contribution to the launch premium and its worksheet trace.
- The top-level, 0.4.0 and 0.5.0 frozen Stage 3 Launch insurance rows store 10% [5%, 15%] and attribute the increase to “post-Intelsat 33e loss.” **intelsat_2024_annual_report_33e_loss** dates the total loss to “October 2024” (printed p. 4). **gallagher_plane_talking_space_market_updates** describes a 2023 “rating re-set” after reports of losses including Viasat-3 and Inmarsat 6-F2 (Q4 2023, published 3 January 2024). Its 4 April 2024 Q1 issue describes the prior increases and gives no matched rate bracket. The installed Spacecost note carries the corrected chronology from rc-031 and the frozen worksheet can show it alongside the older note. The Stage 3 provenance ledger has no entry for this conflict. **rc-917** records the chronology and source scope in the provenance and verification note while preserving frozen inputs.

Extracted data in extracted_data/r1042_launch_insurance_manifest_and_citation.csv.

## R1202 — Spacecost candidates applied and declined (2026-12-02)

At spacecost branch rc-round-17 commit a570bbf203ff89db1538de2a71aaf4c3859f3986 (0.22.0, data contract 1.31.0): launch insurance 10% [5, 15] labelled a market scenario dated to Q1 2024; Gallagher kept as a comparator; value kept (rc-294).

Verdict: rc-294 closed as applied. Extracted data: none new.
