# Domain 16 — Reliability, learning curves & hardware service life

Backings: spacecost `reference/operational_costs.csv` rows `Launch vehicle reliability`, `Spacecraft mean time between failures`, the three `Mining system` / `Mining reliability` rows, `Mining rig service life`, `Mining rig maximum trips` and `Rig salvage fraction`, and spacemission `spacemission/settings.py` `learning_curve_rate`.

Created in Round 75 (2026-09-27). Blocks are appended one per round, newest last.

## R75 - Domain opened (2026-09-27; no sources yet)

Read at economicspace@1f470d4 and spacecost@e831245.

| cell | current value | upstream's stated basis |
|---|---|---|
| `Launch vehicle reliability` | 0.97 [0.90, 0.99] | Falcon 9 ">99% success over 300+ flights", a first-flight vehicle "near 0.90"; no source |
| `Spacecraft mean time between failures` | 30 yr [15, 60], P = exp(-T/MTBF) | examples (Voyager 1/2, New Horizons, Dawn, Akatsuki, Hayabusa); no failure dataset |
| `Mining system first-of-kind success probability` | 0.85 [0.70, 0.95] | a tally of flown regolith-contact mechanisms; no source |
| `Mining reliability growth exponent` | alpha = 0.30 [0.10, 0.60] (Duane / AMSAA) | MIL-HDBK-189: 0.3-0.6 active, 0.1-0.2 passive |
| `Mining system mature success probability` | 0.95 [0.85, 0.99] | "solar-array and antenna deployments run ~97-99% across the fleet record"; no source |
| `Mining rig service life` | 15 yr [5, 30] | "ISS-class hardware is rated 15-30 years"; no source |
| `Mining rig maximum trips` | 5 [2, 12] | "JUDGEMENT, and there is no flight heritage for it" |
| `Rig salvage fraction` | 0.5 [0.0, 0.8] of remaining book value | "a deliberately unheroic haircut"; no source |
| `calc.py` `learning_curve_rate` | 0.85 per doubling; `model_learning_curve` False since v1.22.0 | "Wright's law at 85% is standard for aerospace serial production"; no source |

**What a source has to supply:** launch success statistics that handle small samples; spacecraft lifetime-distribution fits; mechanism success rates by type; fitted growth parameters and measured learning slopes; regolith-abrasion wear life; residual value of used heavy mining equipment.

**Boundary:** domain 10 holds engine certified life; domain 17 insurance.

## R77 - Sources moved in (2026-09-27)

`mil_hdbk_189c_reliability_growth_management` and `duane_1964_learning_curve_reliability_monitoring` moved here from domain 5 (earlier write-up: R74 there; no files).

## R86 - Launch reliability (2026-09-30)

Both NTRS, hosted:

- **cross_vesely_2018_lv_first_flight_failure_probability** (PSAM 2018): from every failure on the first two flights of each vehicle model 1980-2017, first-flight failure probability 0.134 (success ~0.866), 0.0898 (~0.910) with heritage credit (solid propulsion, upper-stage engines, TVC); per element-launch: upper-stage liquid engines 2.03E-02, avionics 1.32E-02, stage separation 1.36E-02, TVC 1.95E-03. New vehicles have "significantly higher average failure probability than mature launch vehicles" (p11).
- **al_hassan_novack_2015_bayesian_reliability_data_applicability** (SRE RAM VIII): lognormal priors per block weighted by data applicability over NPRD/EPRD/NUCLARR and MIL-HDBK-217F, Monte Carlo combined; "Higher data applicability improves certainty of estimates" (p16). The method for small-sample estimates here.

The note's "near 0.90" for a first flight now has 0.866 raw / 0.910 credited; 0.97 is consistent with the mature series. `extracted_data/r86_launch_reliability_key_numbers.csv`. No candidate.

## R90 - Fleet failure rates; a measured learning curve (2026-09-30)

Both hosted:

- **jacklin_2019_small_satellite_mission_failure_rates** (NASA/TM—2018–220034): 41.3% of small satellites launched 2000-2016 failed totally or partly (launch vehicle 6.1%, partial 11%, total 24.2%; p17); yearly success ~71% (2000-08) -> ~57% (2009-16), from ~95% (2006) to just over 40% (2009, 2012) (p15); Table 2 counts launch failures 1957-2017 (p10). Failures "can be kept more private", so lower bounds (p12). Small craft, not the deep-space MTBF population.
- **chen_mclennan_2004_learning_curve_impact_three_identical_spacecraft**: an exponential improvement model d(Ct-C0)/dt = -k(Ct-C0) fitted to three identical ST-5 spacecraft at Goddard: constant percentage reduction per unit toward a floor, diminishing returns (p8-9). Confirms the form of `learning_curve_rate`; n=3 cannot pin 0.85.

`extracted_data/r90_reliability_learning_key_numbers.csv`.

## R93 - Lifetime-distribution fits (2026-10-01)

- **navard_1993_modelling_early_failures_space_station_freedom** (JSC faculty fellowship report, hosted): a Heydorn mixture of exponentials fitted to Kaplan-Meier survival of electronics on 28 satellites since 1976 (165 observations, 14 failures, the 82 largest times truncated). "a mixture of exponential distributions does not adequately explain electronic failures seen in previously flown satellites. In particular, it does not model the early failures very well." (p8). The 30-year scale is not tested.
- **vitali_lutomski_2004_derivation_failure_rates_probability_failures_iss_pra** (PAM, hosted): ISS PRA lognormal priors from MADS and NPRD/EPRD updated with on-orbit failures; Table 2 six-month probability of failure: Electronics 6.10E-03, Electrical 7.00E-03, Electro-Mechanical 2.50E-02, Mechanical 2.80E-02 (from a page render).
- **fox_salazar_habib_agahi_dubos_2013_satellite_mortality_study** (IEEE Aerospace 2013, DOI 10.1109/aero.2013.6497352; open_not_pulled, NTRS 20150008736 has no file): Weibull vs exponential on operating life / design life across a large public dataset, Kaplan-Meier survival and bootstrap uncertainty. The direct source for the MTBF cell once read.

`extracted_data/r93_lifetime_distribution_fits_key_numbers.csv`. No candidate (later rc-090).

## R94 - Regolith wear; used-equipment resale (2026-10-01)

- **kunneparambil_et_al_2026_radiation_conditioned_ti_hbn_space_mechanisms** (hosted): rod-slot, ball-socket and hinge joints in Al6061 and Ti6Al4V abraded with JSC-1A under vacuum: "over 80% reduction in wear depth compared to uncoated components", uncoated showing "severe abrasion, and regolith-induced gouging"; no wear rates (p5).
- **sukumaran_et_al_2024_ti_hbn_wear_neutron_shielding_sct** (Surf. Coat. Technol. 492:131185; Elsevier, read only): "90-95 % reduction in wear rate compared to the Ti CM substrates"; regolith raises wear rate.
- **stein_et_al_2025_icacc_abrasive_effects_of_lunar_regolith_on_material_wear** (read only): ASTM D4060-19 Taber: bare Al6061-T6 3.29 (CS-17) vs 3.64 mg/1000 cycles (LMS-1 wheels, ~10% more); APS alumina 5.19-5.39; 8YSZ 9.20, "nearly twice as much as the alumina".
- **mas_2007_nber13138_labor_unrest_equipment_resale_market** (NBER w13138; read only): >48,000 used construction machines at auction 1994-2002; a quality shock moves resale prices ~5%. A liquid market, unlike an asteroid rig's "market of approximately one buyer".

Service life, trips and salvage stay judgement with a component-level evidence base. `extracted_data/r94_regolith_wear_resale_key_numbers.csv`.

## R95 - Mechanism success rates by type (2026-10-01)

- **shapiro_murray_howarth_fusaro_1995_space_mechanisms_lessons_learned_vol1_summary** (TM-107046, hosted): "Based upon a detailed study of the performance records of almost 400 satellites between 1958 and 1983, it was established that about 10% of the successfully launched satellites had some type of deployment anomaly, the majority of which were mechanical"; "35 out of 84 (42%) of the failures were caused by lack of understanding"; ">2000 units are needed to establish a 99.99% reliability at a 95% confidence level" while tests run on "as few as six assemblies or less".
- **shapiro_murray_howarth_fusaro_1995_space_mechanisms_lessons_learned_vol2_literature_review** (TM-107047, hosted): the same study by type (deployable appendages, rotating, oscillating systems).
- **fusaro_nasa_space_mechanisms_handbook_lessons_learned_documented** (hosted): ~30 mechanism failures 1964-1977: microswitches (Voyager boom, Magellan latch), cold welding (Galileo HGA), lubricant (Voyager scan platform), thermal binding (Hubble, Galileo), harness and blanket interference (Skylab, CRRES).
- **kinnett_green_klein_lin_2022_drill_feed_msl_in_flight_failure_ams** (Caltech copyright, read only): Curiosity's drill feed stalled on sol 1536 (2016-11-30), unreliable by June 2017; feed-extended drilling recovered sampling on sol 2057, "521 sols after the initial feed stall".

Shapiro's ~10% per-satellite anomaly rate (complement ~90%) sits below upstream's 97-99% but measures a different population. Every item of the opening brief now has a source; remaining work is pulling Fox 2013. `extracted_data/r95_mechanism_success_rates_key_numbers.csv`.

## R114 - Deployables, salvage, repair, ISS life (2026-10-04)

`nasa_oig_2014_ig-14-031_iss_operational_life_extension`: ISS "designed and tested for a 15-year life span", may run 26 years, ~$75B invested. `rivera_stewart_2021_study_of_spacecraft_deployables_failures`: about one deployment failure or anomaly a year since 1961 (one every two years lately); a $146M claim on a $245M policy. `nasa_cr_3349_1980_sps_salvage_and_disposal_alternatives`: salvage 5-10% of a power satellite's capital cost (~$500M-1B), 60-90% for a demonstration unit, the closest anchor for the salvage fraction. `katzberg_garrison_1995_selv_based_in_space_operations_workshop`: replace success 85%, repair 80%, median insured spacecraft $31.6M. Abstract or opening only: `nakamura_2025_sample_return_missions_rosetta_stones_small_bodies`, `hirschmann_1964_profit_from_the_learning_curve`. The owner's "97-99%, $800M claims" and "$150M AMC-14 payout" were not found. `extracted_data/r114_gr_links_key_numbers.csv`.

## R120 - nakamura_2025_sample_return_missions_rosetta_stones_small_bodies hosted (CC BY; 2026-10-05)

Hosted as full_texts/nakamura_et_al_2025_sample_return_missions_rossetta_stones_small_bodies_ssr22144_ccby.pdf (Space Sci. Rev. 221:44): review of sample-return missions; context.

## R132 - MIL-HDBK-189C hosted; rc-084 (2026-10-07)

All 149 pages pulled from the reliabilityanalytics.com page library (ASSIST and DOT&E refuse this machine) and merged (33,567,638 B; "Approved for public release; distribution is unlimited"). The Duane framework (C(t)=A t^a, §5.2.6) is there; the handbook defines a growth rate in (0,1) but has no active/passive split. **rc-084** (citation).

**Correction (applying rc-084):** the handbook does give a band, printed "0.27-0.64": Table II "Historical Growth Rate Estimates" (§5.2.6.2, p32), one-shot systems 0.27-0.64 (median 0.47), time-based 0.23-0.53 (median 0.32), with Duane's universal 0.5 rejected; the 0.1-0.2 passive band is absent. spacecost 0.6.1 cites Table II and keeps alpha = 0.30. Probe sweeps should search for the quantity's name and table captions, not just the claimed number.

Extracted data: `extracted_data/r132_mil_hdbk_189c_growth_rate_key_numbers.csv`.

## R163 - The MTBF row's exponential form (rc-090; 2026-10-14)

spacecost@0b716ad uses P = exp(-T/MTBF). Navard 1993's fitted survival "initially drops at a much faster rate than the theoretical one" and the model "does not model the early failures very well"; Jacklin's 41.3% points the same way. rc-090 (method) asks for an infant-mortality term or a note that the constant hazard is an assumption. The 30-year scale is untested.

## R164 - Candidates (2026-10-14)

rc-093 (cite Cross & Vesely; 0.90 is the credited case), rc-094 (cite Kinnett and Shapiro Vol 2 for the tally), rc-095 (Shapiro's ~10% is per satellite; 97-99% needs a source), rc-096 (cite CR-3349's 5-10% / 60-90% salvage), rc-127 (cite Chen & McLennan; 0.85 is a judgement; Hirschmann's 80% not found). Texts in `revision_candidates_closed.csv`.

## R220 - Wright 1936 registered: the original learning-curve article now backs the beta_LC trail in-corpus (2026-10-20)

economicspace published a six-commit batch (origin/main 675f0cf to 31fb355): starred-repos split out, quietlaunch launcher split, worksheet extension on other architectures. Their CITATIONS.md gained the block quote Wright, T. P. (1936). Factors affecting the cost of airplanes. Journal of the Aeronautical Sciences 3(4), 122-128 with the learning-curve gloss each doubling of units built costs a fixed fraction of the last, and campaign/verification_sheet.py registers the citation mapping that prints Wright 1936 for any step whose formula is log2(b_LC) or k ^ beta_LC. The registry held duane_1964 (T1), hirschmann_1964 (T4 context) and chen_mclennan_2004 (T2 measured anchor) but never the 1936 original; now registered T1 with Crossref-verified volume/issue/pages.

Near-miss documented, NOT registered: MIL-HDBK-189 appears in the same worksheet diff only inside planted-case test scaffolding (a fixture proving the sheet can recognize standards cited by number), not as a source claim of any model value. All three open RC targets re-checked at the new HEAD and untouched: rc-175 documented tank-fraction pair count==1, rc-176 1.2 GB README claim count==1, rc-183 winner-table section present.

## R309 - Rig calendar life omits the idle gaps between campaigns (2026-11-01)

`economicspace_spacecost_rig_calendar_cadence_record_2026`: economicspace
`modules/calc.py:4539-4541` at 54e30b0ae82be71c987f08feb95630502b7f54f0 says the
15-year rig life "is a calendar figure"; spacecost `spacecost/operations.py:899-901`
at 860bef9902aa67fec705875cd52fdb8e6def159f calls it a "CALENDAR bound". The table
holds 15 years and an independent five-campaign duty limit.

`rig_trips_per_ship` divides 15 by `stay_yr` (L4564), but the same body can have
`campaign_cadence_yr=max(stay_yr,synodic_yr)` (L4600-4604). Its call site computes
rig trips before cadence (L6886-6894), and `programme_options` enumerates every
campaign count up to that trip bound (L4951), without checking elapsed rig age.
The wait already included in each stay is half the synodic period (L5917);
there can still be additional idle time between stays.

Executing the pinned helper functions with the actual table values and dataclass defaults
(`capacity_cap`, programme search on, eight fleet rungs, both rig limits on) gives:

| case | stay (yr) | cadence (yr) | permitted campaigns per rig | final completion from first start (yr) | campaigns within 15 yr |
|---|---|---|---|---|---|
| 0.5 yr dig, 4 yr synodic | 2.5 | 4 | 5 | 18.5 | 4 |
| 1.25 yr dig, a=1.05 AU | 6.25 | 10 | 2 | 16.25 | 1 |
| 1.25 yr dig, a=1.13 AU | 4.235009 | 5.970019 | 3 | 16.175047 | 2 |
| stay-bound control | 4.5 | 4.5 | 3 | 13.5 | 3 |
| windows-off control | 0.5 | 0.5 | 5 | 2.5 | 5 |

The 1.05 AU example respects the code's 10-year synodic cap. In the first case,
starts are 0, 4, 8, 12 and 16 years, so the fifth campaign begins after the calendar
life has already expired. Each failing case admits eight over-life coarse programme
options, one per fleet rung. Both controls admit none. Enumerating completion times
independently reproduces `1+floor((life-stay)/cadence)` as the calendar count for
`stay<=life`; the five-cycle cap still applies.

Verdict: the implemented count is a cumulative-stay budget, whereas its stated
meaning is a calendar budget. `rc-239`: include inter-campaign idle time in the rig
life constraint, or explicitly redefine the estimate as duty time. This comparison
starts the age clock at the first stay and omits outbound transit; it does not assign
a new empirical rig lifetime or quantify a change to any full-catalog winner.
`extracted_data/r309_rig_lifetime_vs_campaign_cadence.csv`.

## R320 - Partially filled fleets underallocate rig procurement and credits (2026-11-02)

Source `economicspace_nonrectangular_rig_cost_allocation_record_2026`:
economicspace@54e30b0ae82be71c987f08feb95630502b7f54f0 `modules/calc.py`, with
spacecost@860bef9902aa67fec705875cd52fdb8e6def159f original reference rows and
spacevalue@873b91c1ce51fd2f5fe9ead63ce171d755e73011 cargo helpers. The source
claims "Non-rectangular programmes stop being mis-booked" (L4822), using
seven missions on two ships as its example (L4823-4825). The fixed-N path
sets F=ceil(N/trips), W=ceil(N/F) (L4931-4938), but each mission is then
charged `(rig_cost-credit_at_W)/W` (L5592-5603). Across N missions this buys
N/W rig equivalents, which is less than F when the final fleet is not full.

Ten complete original-evaluator cases use actual Falcon 9 reusable, kerolox
and all 46 ops rows. Main synthetic inputs: 1e9 kg body, density 2 g/cm3,
no water, 1.2 AU, raw silicate cargo at 100 USD/kg and a nonbinding market;
caller delta-v 1,000 m/s per leg, no ISRU or aerocapture. Windows, refinery,
water liberation, containment and boil-off are off for isolation. WACC and
learning remain off by default. Each mission returns 17,794.394348 kg and
the 0.25-year minimum stay binds; every case fits body, rig-calendar and
launch limits.

With programme search off and N=7, the original five-cycle rig limit gives
F=2, W=4. The 2,000 kg rig at 300,000 USD/kg costs 600M USD. The code uses
the four-cycle credit of 60M, charging (600M-60M)/4 = 135M per mission, or
945M for the programme. Seven missions under a four-campaign maximum require
actual rig uses 4+3. Their credits are 60M+120M under the same rules, so the
two rigs cost 1,200M-180M = 1,020M net. The code underallocates 75M before
contingency, or 90M of programme total cost with the original 20% contingency.

| case | rig campaign counts | reported rig cost (M USD/programme) | integer rig cost (M USD/programme) | difference (M USD) |
|---|---|---|---|---|
| N=7 | 4+3 | 945 | 1,020 | 75 |
| N=9 | 5+4 | 1,080 | 1,140 | 60 |
| N=11 | 4+4+3 | 1,485 | 1,560 | 75 |
| N=13 | 5+4+4 | 1,560 | 1,680 | 120 |
| N=7, salvage fraction set to zero | 4+3 | 1,050 | 1,200 | 150 |
| N=6 | 3+3 | 960 | 960 | 0 |
| N=8 | 4+4 | 1,080 | 1,080 | 0 |
| N=10 | 5+5 | 1,200 | 1,200 | 0 |
| single mission | 1 | 600 | 600 | 0 |
| searched one-ship programme | 5 | 600 | 600 | 0 |

The zero-salvage control isolates fractional procurement independently of
any residual-value estimate. Separate calls to the original cost tail, using
each actual rig's campaign count and the unchanged global N for NRE and
learning, reproduce the integer totals when weighted by missions served.
An independent sum of F full procurement costs minus individual credits
agrees. Launch, return fuel, capsule, NRE and operations remain unchanged.
The balanced 5+4+4 allocation is not essential here: the short-stay cycle
credit is linear in campaigns, so the total depends on N and integer F.

Verdict: using the maximum W as every mission's divisor does not buy the
integer fleet required for a partially filled fixed programme. `rc-250`:
aggregate procurement and credits per actual rig before averaging over N,
while retaining global programme terms. Equal-use searched and single-mission
controls match; current-population incidence and ranking effects were not
measured. `extracted_data/r320_nonrectangular_rig_cost_allocation.csv`.

## R321 - Learning-curve family label differs from the implemented unit-cost mean (2026-11-02)

Source `delionback_1975_guidelines_learning_cost_improvement_curves`, NASA
TM X-64968 (1975): Wright's ordinate is "cumulative average cost" (printed p6,
PDF p10); Crawford's ordinate uses "unit values as opposed to a cumulative
average" (p6, continued p7). Appendix B (p31, PDF p34) explains that the same
rate/quantity gives a common line for Wright cumulative average and Crawford
unit cost, while Crawford cumulative average lies above it. These are model
definitions, not a spacecraft slope measurement.

Upstream: economicspace@54e30b0ae82be71c987f08feb95630502b7f54f0,
`learning_curve_factor` (calc.py L4440-4456), configuration comments L423-450
and MODEL.md L721-733. The helper describes a Wright cumulative-average
multiplier but calculates `sum(k**b for k in 1..N)/N`, where
`b=log(rate)/log(2)`. It is a cumulative mean of Crawford unit costs. Under
Wright cumulative-average theory the corresponding normalized mean is
`N**b`, without averaging those already cumulative-average values again.

Twenty-one unchanged original-helper cases cover rates 0.80 and 0.85 at
N=1,2,4,8,10,16,32,64,100,320, plus rate 1.0 at N=100. Independent 50-digit
Decimal unit-power sums match the original helper; Wright means agree with
the telescoping sum of marginal total costs. At the current 0.85 judgement:

| N | implemented Crawford-unit mean | same-rate Wright cumulative average |
|---|---|---|
| 1 | 1.000000000 | 1.000000000 |
| 2 | 0.925000000 | 0.850000000 |
| 4 | 0.836353709 | 0.722500000 |
| 10 | 0.711606273 | 0.582820402 |
| 100 | 0.437538671 | 0.339679621 |
| 320 | 0.335746969 | 0.258600509 |

The N=100 learned recurring-cost factor differs by 28.8092%; this is a
comparison of model families, not a measured error in actual factory cost.
MODEL.md's rounded 0.44 is consistent with the existing calculation. The
unit costs obey the 0.85 doubling rate, while their cumulative mean does not:
the first doubling changes that mean from 1.0 to 0.925. Both models agree at
N=1 and with no learning. The default flag remains False, resolving the
cost model's learning rate to 1.0 (calc.py L5470).

Verdict: the implementation's family label and its cumulative-average
interpretation conflict with the formal Wright/Crawford distinction.
`rc-251`: identify the existing calculation as the cumulative mean of a
Crawford unit curve, preserving its arithmetic and the 0.85 judgement. A
switch to Wright cumulative-average theory would be a separate numerical
model decision requiring its own justification. Neither family is shown
empirically superior for asteroid spacecraft, and population/ranking effects
were not measured. `extracted_data/r321_learning_curve_model_identity.csv`.

## R351 - Parallel first-flight growth has no specified feedback schedule (2026-11-03)

`mil_hdbk_189c_reliability_growth_management`, printed p8 (PDF p16),
section 4.9.1 describes a "feedback loop": discovery, problem feedback,
analysis, approval and implementation of corrective actions. It permits
improvement in product or manufacturing-process design, including preflight
work. Printed p9 (PDF p17), sections 4.9.3/4.9.5 link growth to corrections
and their turnaround, including "physical implementation of approved
corrective actions". These passages do not supply a new mining success
probability, growth exponent or maturity ceiling.

`economicspace_parallel_reliability_growth_record_2026` reads economicspace
54e30b0ae82be71c987f08feb95630502b7f54f0. calc.py L4405-4437 correctly
averages the adopted curve over missions 1..N and describes designed-out
failure modes from flight heritage. Its cache (L4515-4524) and revenue
consumer (L7232-7235) use N without fleet, wave or corrective-action timing.
The source ladder (L4944-4951) permits W=1, F=N; all those missions share a
single mission-duration programme span. MODEL.md L908-930 uses the same
growth/heritage interpretation. Reliability is disabled by default (L568).

The declared counterexample has no additional preflight analytical/test
maturation and no in-cohort corrective changes. Twenty-one constructed
fixtures run original, repeat, a scoped first-wave diagnostic and its repeat:
84 complete evaluate_asteroid consumers using current reference-only Stage 2,
real source vehicles/kerolox, geometric transfers, raw cislunar cargo and
capacity caps. Each chosen (N,F,W) is asserted present in the original
ladder before selecting that single tuple. This tests the cohort mechanism,
not an unrestricted programme optimum or an observed asteroid population.
The diagnostic uses the unchanged original helper at N=1 only for parallel
W=1 cohorts; it changes no source probability, alpha, ceiling or unit rate.

For the 1-km synthetic magnetite body (3 g/cm3, a=1.2 AU, e=i=0,
10 h spin), Falcon 9 reusable/kerolox with (N,F,W)=(25,25,1) spans
1.8008760870758898 years, exactly one mission. Native p_mining is
0.9227022785808684 versus the adopted first-of-kind 0.85 in the declared
no-added-maturation scenario. p_success is 0.842874617849371 versus
0.7764621826596845; expected gross per mission is 2,960,936.0673144935
versus 2,727,635.6801548093 USD, an 8.553209% uplift. Per-mission cost
671,509,402.7011702 USD is exact. All fields outside the five risk/revenue/
profit/ROI metrics are exact. Ten cases change, including N=2..100 and
distance, vehicle and mineral sensitivities. Eleven full-book controls are
exact: N=1, risk off, growth off and four serial cases. The serial cases are
outside the conditional diagnosis; unchanged output does not certify their
feedback timing. Both repeated pairs match native types/values/float.hex
fingerprints, and returned books pass the source checks exercised by the
harness. All examples remain unprofitable.

Verdict: `rc-286`, qualify growth by available cohort feedback or explicitly
justify additional preflight maturation and its resource/calendar basis.
The existing curve arithmetic and defaults need not change. No universal
absence of preflight learning, newly measured probability, current-population
incidence or ranking effect is asserted. Twenty-four source blobs match
pinned metadata; all four live main comparisons are identical.
`extracted_data/r351_parallel_reliability_growth.csv` includes complete
inputs, books, fingerprints and the self-contained reproduction harness.

## R470 — Current rig calendar-cadence option

At economicspace main commit `0c9e1bb49fe5d6c48b76e94c7bc135ca70d91939`, `CalcConfig.model_rig_calendar_cadence` defaults to `False` (modules/calc.py:678). With it enabled, `rig_trips_per_ship` replaces the stay-only calendar bound with `1 + floor((life - stay) / cadence)` only when a cadence is present and `stay_yr <= life_yr`; if one stay exceeds life, it retains the legacy `max(1, floor(life / stay))` bound, permitting one campaign whose stay itself outlives the stated calendar life (lines 4841-4858). Cost calculation receives the flag and cadence (5796-5799). The release note reports the intended idle-time correction: at stay 2.5 yr/cadence 4 yr the cap falls 6 to 4, eight of 40 over-life programme options are removed, and 18 of 24 sampled rows in the narrow 1.02-1.35 AU/capital-cost sample move. `rc-239` remains open: the normal consumer leaves the cadence correction off, and the enabled helper preserves a one-campaign exception for stay greater than life; the release-note sample does not establish full consumer coverage outside its stated cases. Extracted: `extracted_data/r470_rig_calendar_cadence_flag_current.csv`.

## R499 — Terrestrial mining-equipment rebuild intervals (2026-11-09)

- **sandvik_2019_mining_equipment_rebuild_intervention_intervals**: Sandvik describes major-rebuild intervention timing as equipment-specific (printed p. 6): boom surface drills 14,000–18,000 operation hours; underground drills 18,000–25,000 operation hours; mass-mining loaders and trucks 12,000–18,000 operation hours; narrow-vein/low-profile loaders and trucks 10,000–16,000 operation hours; pedestal surface drills 6,000–12,000 drilling hours. The brochure describes rebuilds as mid-life services that extend operational life (pp. 2, 6); it does not give a universal 15,000–25,000 hour band, a count of rebuilds before frame retirement, or asteroid campaign life. Thus it supports citing the terrestrial maintenance analogue with machine-type scope, but does not directly establish the model’s 5-trip point or [2,12] band. Extracted: extracted_data/r499_sandvik_mining_rebuild_intervals.csv.

## R509 — Rig salvage fraction evidence boundary (2026-11-09)

Mas’s study reports that construction equipment produced during the Caterpillar labor dispute sold at an approximately 5% discount in the resale market (abstract, p. 4); its data description reports more than 48,000 used-equipment auction sales and condition ratings (p. 8). This measures a price effect associated with a quality shock in a liquid terrestrial market, not residual value as a fraction of remaining book value. NASA CR-3349 reports satellite salvage at 5–10% of capital cost (p. 20) and 60–90% of on-orbit cost for a demonstration satellite (p. 43), also different denominators. The current spacecost `Rig salvage fraction` value remains 0.5 [0, 0.8] of remaining book value. **rc-375 remains open** for a same-basis residual-value estimate; these analogues do not establish a numeric replacement. Existing extractions: `extracted_data/r94_regolith_wear_resale_key_numbers.csv`; `extracted_data/r114_gr_links_key_numbers.csv`.

## R519 — Space launch within-family learning comparator (2026-11-10)

Terzi and Nicoli report that average launch costs within rocket families declined “roughly 6% for each doubling of cumulative payload,” rising to 8% after the Cold War (Results, PNAS Nexus e-page pgag217). Their unit-flyaway cost basis includes direct and indirect manufacturing, recurring engineering, sustaining tooling and quality control, but excludes vehicle design R&D (Materials and methods, e-page pgag217). economicspace `CalcConfig.learning_curve_rate` remains 0.85 for the optional Crawford nth-unit production curve, with `model_learning_curve=False` by default. The study’s average dollars per kilogram against cumulative payload is not the same measure as nth-unit spacecraft cost against unit count, and does not establish a mining-rig rate. **rc-385** records the evidence as a scope comparator; no numeric replacement is inferred. Extracted: `extracted_data/r519_space_launch_learning_curve_comparator.csv`.

## R530 — Hayabusa2 mechanism outcomes in the first-of-kind tally (2026-11-10)

`nakamura_2025_sample_return_missions_rosetta_stones_small_bodies`: the review says the Hayabusa2 SCI impactor produced an artificial crater “with a diameter >10 m” (§4.3, p. 12), and that “the sample collection of Hayabusa2 was performed twice without problems” (§4.4, p. 13). It reports 5.4 g of returned samples (p. 13).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its tally includes the Hayabusa2 sampler and SCI impactor as successes, while the note says the other mission entries remain uncited. Verdict: the review directly supports those two Hayabusa2 outcome entries, but does not source the other outcomes or establish the 0.85 probability. `rc-396`. Extracted: `extracted_data/r530_hayabusa2_mechanism_outcomes.csv`.

## R531 — OSIRIS-REx TAGSAM outcome citation (2026-11-10)

`lauretta_2024_bennu_in_the_laboratory`: in “Sample Collection and Delivery,” the article reports that 70.3 g had been recovered, “exceeding the mission requirement of 60 g,” and gives the final returned amount as “at least 121.6 g” (p. 2459).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its OSIRIS-REx TAGSAM success entry states 121.6 g against a 60 g requirement without citing the article. Verdict: the article supports this sample-collection outcome only; it does not establish the 0.85 probability or source the other mission outcomes. `rc-397`. Extracted: `extracted_data/r531_osirisrex_tag_sample_mass_outcome.csv`.

## R532 — Stardust sample-return outcome citation (2026-11-10)

`nakamura_2025_sample_return_missions_rosetta_stones_small_bodies`: Table 1 gives Stardust’s Earth-return date as 2006/1/15, reports “many small particles” recovered, and lists “aerogel capture” as the sampling method (printed p. 44).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its Stardust aerogel success entry has no cited source in the row note. Verdict: the table supports this sample-return outcome only; it does not establish the 0.85 probability or source the other mission outcomes. `rc-398`. Extracted: `extracted_data/r532_stardust_sample_return_outcome.csv`.

## R533 — Perseverance coring outcome citation (2026-11-10)

`nasa_2021_perseverance_first_mars_rock_sample`: NASA Release 21-117 states Perseverance “completed the collection of the first sample of Martian rock” (“First Sample” section, ¶1), then reports the core tube was hermetically sealed and stored (¶3).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its Perseverance coring-drill success entry has no cited source in the row note. Verdict: the release supports this coring outcome only; it does not establish the 0.85 probability or source the other mission outcomes. `rc-399`. Extracted: `extracted_data/r533_perseverance_first_core_outcome.csv`.

## R534 — Apollo drill-core outcome citation (2026-11-10)

`carrier_1974_apollo_drill_core_depth_relationships`: the NTRS record abstract identifies “Apollo 15, 16, and 17 drill core samples” and reports original core bulk densities of 1.76, 1.59, and 1.87 g/cm³, respectively (abstract; no page in record).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; the note counts Apollo 15–17 drills and scoops as successful without a source. Verdict: the record supports the three drill-core outcomes only; it does not document the scoop outcomes, other missions, or the 0.85 probability. `rc-400`. Extracted: `extracted_data/r534_apollo_drill_core_outcomes.csv`.

## R535 — Chang’e 5 and 6 sampling-outcome citations (2026-11-10)

`jia_etal_2021_change5_regolith_properties`: §1.1 reports the Chang’e-5 “scooping device performed surface sample collections” and “drilling device conducted a core tube sampling”; it reports 1.731 kg returned (§1.1). `wang_etal_2024_change6_lunar_farside_samples_astronomical_journal`: §1 describes sampling “both scooping and drilling” and ~1,935.3 g returned.

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its Chang’e 5 and 6 drill-and-scoop success entries have no cited sources in the row note. Verdict: the papers support those two mission outcomes only; they do not establish the 0.85 probability or source other mission outcomes. `rc-401`. Extracted: `extracted_data/r535_change5_change6_sampling_outcomes.csv`.

## R536 — Luna drill-core outcome citations (2026-11-10)

`shearer_etal_2023_luna_sample_return_drill_cores_jgr_planets`: §2 states the Luna sample-return program “collected drill cores” from Luna 16, 20, and 24, with approximately 101 g, 50 g, and 170 g returned, respectively (§2, ¶1–2).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its Luna 16/20/24 drill successes have no cited sources in the row note. Verdict: the paper supports the three Luna drill-core outcomes only; it does not establish the 0.85 probability or source other mission outcomes. `rc-402`. Extracted: `extracted_data/r536_luna_drill_core_returns.csv`.

## R537 — Phoenix robotic-arm outcome citation (2026-11-10)

`bonitz_etal_2009_phoenix_mars_lander_robotic_arm`: §§ 3–4 report 17 soil-sample deliveries to TEGA/MECA (p. 7). After two icy samples congealed in the scoop, “a third icy sample was acquired and successfully delivered”; TEGA confirmed water ice (p. 8). A fourth attempted icy-sample delivery failed because the TEGA cell doors did not completely open (p. 8).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its Phoenix robotic-arm success entry notes sticky soil but has no cited source. Verdict: the paper supports successful arm sampling and delivery despite sticky-soil difficulty; it does not establish the 0.85 probability or source other mission outcomes. `rc-403`. Extracted: `extracted_data/r537_phoenix_arm_sample_delivery.csv`.

## R538 — Apollo scoop outcome citation (2026-11-10)

`graf_1993_nasa_rp1265_apollo_soil_scoop_procedures`: Apollo 15 soil was collected with the adjustable scoop; Apollo 16 used “the same tools and procedures” as Apollo 15, and Apollo 17 used the same soil-collection methods as Apollo 15 and 16 (p. 3).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; Apollo 15–17 drills and scoops are counted successful without a cited source. Verdict: NASA RP-1265 supports the scoop outcomes only; drill-core evidence is covered separately, and this report does not establish the 0.85 probability or source other mission outcomes. `rc-404`. Extracted: `extracted_data/r538_apollo_scoop_outcomes.csv`.

## R539 — Hayabusa partial sample-collection outcome citation (2026-11-10)

`nakamura_etal_2012_hayabusa_partial_sample_collection`: the Introduction says “no projectile was fired,” but material was collected by “gentle flicking by the tip of the sampler horn”; the sample capsule returned to Earth on June 13, 2010 (pp. E624–E625).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its note classifies Hayabusa as partial because the projectile did not fire but contact dust was collected and returned. Verdict: the article supports this partial flight outcome only; it does not establish the 0.85 probability or other mission outcomes. `rc-405`. Extracted: `extracted_data/r539_hayabusa_partial_sample_collection.csv`.

## R540 — Philae and InSight failed-mechanism outcome citations (2026-11-10)

`esa_2024_philae_harpoon_failure_landing_review`: ESA reports Philae’s “harpoons hadn’t fired” after touchdown, after which the lander took flight again (“Welcome to a comet”). This supports the harpoon failure outcome only (`rc-406`). `nasa_2020_insight_hp3_mole_soil_friction_failure`: the InSight team says the mole “has been unable to dig because the soil doesn’t provide enough friction,” and explains that the soil must counter recoil from the hammer (“Why can’t you pick up the mole?”; “What do you suspect is preventing the mole from digging further?”). This supports the HP3 failure mechanism only (`rc-407`).

Upstream: spacecost `reference/operational_costs.csv` “Mining system first-of-kind success probability” = 0.85; its failed tally names Philae harpoon pyrotechnics and the InSight HP3 mole, with no citations in that note. Verdict: these mission sources document the two failure outcomes and the stated HP3 soil-friction mechanism; neither source establishes the 0.85 probability or other mission outcomes. Extracted: `extracted_data/r540_philae_hp3_failed_mechanisms.csv`.

## R564 — Rig-life and sample-outcome notes are now individually sourced (2026-11-10)

At spacecost@d3e594fe0968eeaee4f2c02dd2c76334eab8bb2c, Sandvik’s equipment-specific intervention intervals are separated by machine and measure while the five-trip rig value remains a scenario (rc-365); Mas’s resale-market evidence is explicitly distinguished from an asteroid rig’s residual-value fraction (rc-375). The success-tally notes now cite each outcome separately: Hayabusa2 SCI and sampling, OSIRIS-REx TAGSAM, Stardust, Perseverance coring, Apollo drill and scoop operations, Chang’e 5/6, Luna 16/20/24, Phoenix, Hayabusa’s partial collection, Philae’s harpoon failure, and InSight HP3’s soil-friction failure (rc-396–407). These outcome citations do not establish the 0.85 first-of-kind probability.

## R587 — First-of-kind mining probability tally scope (2026-11-11)

The spacecost note groups 13 mission/mechanism categories as 10 successful, one partial, and two failed. Counting the partial Hayabusa collection as success gives 11/13 (0.846); counting it as unsuccessful gives 10/13 (0.769). The groups do not use a uniform event unit: some entries combine several missions, and Hayabusa2 combines sampler and impactor outcomes. The cited missions document one-shot or short-campaign sampling, not sustained autonomous asteroid excavation and beneficiation. The tally therefore does not by itself establish a first-of-kind mining reliability probability or its [0.70, 0.95] range. No replacement inferred. `rc-451`. Extracted: `extracted_data/r587_first_of_kind_mining_reliability_tally.csv`.

## R630 - Mature mining-success ceiling has no numeric basis (2026-11-11)

- **spacecost_mining_mature_success_probability_current_2026**: The current spacecost row stores 0.95 with range 0.85-0.99 as an asymptotic ceiling on rig success probability. The row note calls the 97-99% figure an estimate without a source and distinguishes it from Shapiro et al.'s per-satellite deployment-anomaly statistic. **evans_gallo_kaminskiy_2012_bayesian_spacecraft_deployment_reliability**: NASA's Bayesian deployment paper models deployable subsystems as one-shot events and estimates failure probability from historical event counts with a beta prior and credibility limits (PDF pp. 2-5). Its JWST prior example reports 19 anomalies among 123 NASA GSFC missions (PDF pp. 8-9); anomalies include mission-ending, mission-degrading, and contingency outcomes. This is a useful denominator and uncertainty-method comparator, not a mining-rig success sample. At current economicspace main, `modules/calc.py` reads the spacecost value as `p_mature` and caps the Duane growth curve; the fleet-average mission-success output depends on that cap. rc-095 (closed/applied) changed the note attribution while explicitly leaving the numeric value untouched. Verdict: request a derivation or define 0.95 [0.85,0.99] as scenario assumptions with an event denominator and sensitivity; existing deployment records do not justify a numeric replacement. **rc-493**. Extracted: `extracted_data/r630_mining_mature_success_probability_basis.csv`.

## R631 - Spacecraft MTBF scale and interval lack a fitted basis (2026-11-11)

- **spacecost_spacecraft_mtbf_current_2026**: The current Spacecost row 37 stores 30 years [15,60] and uses exponential survival, while the note supports the value with selected mission examples and supplies no fitted population or numeric derivation. **grile_bettinger_2024_deep_space_satellite_reliability**: The article abstract describes Kaplan-Meier survival estimation followed by Weibull parameterization for deep-space satellites launched and operated in 1991-2020, including general, deployable, and design-life-normalized cohorts. It reports infant mortality in the general cohort and short-period reliability for deployables; the abstract provides no fitted estimates or intervals. The paper is a close-population lifetime-analysis comparator, but its abstract does not establish a 30-year exponential MTBF or the [15,60] range. This is distinct from rc-090, which questioned the constant-hazard form and explicitly left the 30-year scale untested. Verdict: request the derivation or evaluate the deep-space cohort with failure definitions, exposure time, censoring, and fitted uncertainty; retain 30 [15,60] only as a labeled scenario if no matched estimate is available. No replacement inferred. **rc-494**. Extracted: `extracted_data/r631_spacecraft_mtbf_basis.csv`.

## R632 - Operational launch reliability point and range remain scenario-like (2026-11-11)

- **spacecost_launch_vehicle_reliability_current_2026**: Spacecost row 55 stores launch success probability 0.97 [0.90,0.99]. Its note cites Cross & Vesely for a first-flight estimate and describes 0.97 as fleet-representative for an operational booster on a high-value payload, but does not derive that point or specify whether the range is a confidence interval, vehicle-family spread, or scenario envelope. The previously read Cross & Vesely figures support a new-vehicle/heritage case only; closed/applied rc-093 updated that attribution and left the numeric point and range untouched. **spacex_2026_eu_prospectus_falcon_heavy_payload**: SpaceX's June 2026 prospectus states “approximately 620 orbital space launches” and an “over 99% mission success rate” for Falcon 9 (printed p. 58). This is a current first-party fleet comparator, but the statement provides no launch-level numerator, confidence interval, definition of success, or estimate conditioned on high-value payloads; it does not independently establish the generic 0.97 point or [0.90,0.99] range. In economicspace, the row value is read as `p_launch` and multiplies cruise and mining reliability in the mission-success calculation. Verdict: document an estimator and cohort for 0.97 and define the range, or label both as scenario assumptions and expose sensitivity by launch-vehicle maturity and mission class. Do not substitute SpaceX's fleet rate as a universal launch probability. **rc-495**. Extracted: `extracted_data/r632_launch_reliability_fleet_basis.csv`.

## R634 — IPEx actuator life test as mining-success context (2026-11-11)

`nasa_2024_ipex_trl5_actuator_life_test` describes NASA’s 30 kg-class IPEx lunar excavator and a notional 11-day mission profile targeting 10,000 kg of regolith (PDF p. 2). For its wheel actuator, the paper says the ConOps requires 5.7 million input revolutions; the accelerated test recorded 6,547,036 before axial rotor movement caused a bearing failure, and the authors state that further testing and design changes are required (PDF p. 8, §III.B). These are component-level qualification results from one actuator, not a mature whole-mining-rig success rate. They do not replace the 0.95 [0.85, 0.99] ceiling and range in spacecost’s `Mining system mature success probability` row. Keep `rc-493` open; the source supplies an operationally relevant failure-mode comparator, not a probability estimate. Extracted: `extracted_data/r634_ipex_actuator_life_test.csv`.

## R658 — economicspace learning-rate candidate rechecked (2026-11-12)

At economicspace main `c1a6333e6e50e0e3658d05e47128a94ce4f07831` (calc 1.45.0), `CalcConfig.learning_curve_rate` remains 0.85 and `model_learning_curve` remains `False`; the default change did not enable the feature or add a mining-hardware learning-rate basis. **rc-385** remains open. Existing comparator: `extracted_data/r519_space_launch_learning_curve_comparator.csv`.

## R757 — Rig-salvage source scope missing from the verification sheet (2026-11-15)

`economicspace_rig_salvage_verification_sheet_current_2026`: economicspace main calls `cite_ops` for “Rig salvage fraction” at `campaign/verification_sheet.py` lines 4501–4503. The current best-case 2018 DT `--check` flags I118 = 0.5 NEED BACKING because the frozen Stage 3 row’s notes name no published source. `economicspace_rig_salvage_stage3_frozen_row_2026` records the consumed value 0.5 [0.0, 0.8] and the note “Half of remaining book value is a deliberately unheroic haircut.”

`spacecost_rig_salvage_current_row_2026`: the current Spacecost row retains 0.5 [0.0, 0.8], cites NASA CR-3349 and Mas (2007), and says “no source gives a residual fraction of book value”; this source/scope note was applied under `rc-375`. NASA CR-3349 reports average solar-power-satellite salvage at “5 to 10 percent of the satellite capital cost” (p. 20) and a demonstration satellite at 60–90% of on-orbit cost (p. 43). Mas (2007) reports an approximately 5% condition-related resale-price change in a terrestrial equipment auction market (abstract, p. 4). Neither comparator measures an asteroid rig’s residual fraction of remaining book value. Verdict: carry the current row’s citation and denominator limits into the historical verification worksheet; retain 0.5 [0.0, 0.8], with no numeric replacement inferred. `rc-624`. Extracted: `extracted_data/r757_rig_salvage_worksheet_citation_gap.csv`.

## R760 — Mining-rig trip-limit worksheet citation gap (2026-11-15)

The current economicspace verification-sheet check flags I97=5 mining-rig campaigns [2, 12] NEED BACKING. The sheet reads the frozen `Mining rig maximum trips` row in `campaign/stage3/spacecost-0.5.0/operational_costs.csv`.

The current Spacecost row contains the source note applied under rc-365. It cites `sandvik_2019_mining_equipment_rebuild_intervention_intervals` (Rebuild Solutions brochure B15-1183ENG, p. 6) for equipment-specific overhaul intervals, separates those terrestrial intervals from asteroid flight heritage, and labels five campaigns an engineering judgement. The frozen row’s older note lacks that current source-and-scope passage. This worksheet gap is distinct from open `rc-347`, which reviews the separate calendar service-life input.

Open `rc-628` for the frozen-row citation carry-through; the 5 [2, 12] campaign selection is unchanged. Extracted: `extracted_data/r760_mining_rig_trip_limit_verification_gap.csv`.

## R776 — Reliability evidence scope missing from frozen worksheet (2026-11-15)

`economicspace_mining_reliability_verification_sheet_current_2026`: the cislunar worksheet flags I65, I66 and I68 NEED BACKING. `economicspace_frozen_stage3_mining_reliability_rows_current_2026`: frozen rows 55, 56 and 63 store 30 years [15, 60], 0.85 [0.70, 0.95] and 0.95 [0.85, 0.99], with older notes that omit current source and scenario limits. `spacecost_mining_reliability_rows_current_2026`: current row 56 says “not fitted to a cohort”; row 57 says “none is sustained mining”; row 64 says “no data set or elicitation.” The current notes describe the 11/13 tally as selected outcomes and the deployment and actuator results as comparators; none is a whole-rig reliability estimate.

The frozen Stage 3 copy is the source of worksheet I65, I66 and I68. Verdict: carry current source attribution and scope into the frozen rows and verification sheet; preserve all three values and ranges. Applied `rc-494`, `rc-451` and `rc-493` updated current Spacecost row notes but did not cover the frozen economicspace copy. Open `rc-646`; no numeric replacement inferred. Extracted: `extracted_data/r776_mining_reliability_worksheet_citation_scope.csv`.

## R782 — Launch-reliability citation scope missing from frozen worksheet (2026-11-15; rc-652)

The economicspace `cislunar__raw__search-off` verification check flags I64=0.97 launch-success probability NEED BACKING. The worksheet reads frozen `campaign/stage3/operational_costs.csv` row 52 (Spacecost 1.15.0): 0.97 [0.90,0.99], with an older note saying “a first-flight or low-cadence vehicle sits near 0.90.”

Current Spacecost row 55 cites Cross & Vesely’s new-vehicle estimates (0.866 first-flight success; 0.910 with heritage credit, printed pp. 8 and 10) and SpaceX’s reported “over 99% mission success” across about 620 Falcon 9 launches (prospectus, printed p. 58). Cross & Vesely state that “new launch vehicles have historically had a significantly higher average failure probability than mature launch vehicles” (p. 11). The current row says 0.97 is not fitted to a cohort and [0.90,0.99] is a scenario envelope, not a confidence interval; neither comparator derives the 0.97 operational-fleet point. **Verdict:** carry the source scope and scenario limits into the historical worksheet; retain the value and range, with no numeric replacement inferred. `rc-652`. Extracted: `extracted_data/r782_launch_reliability_frozen_worksheet_citation_gap.csv`.

## R818 — Frozen launch-reliability worksheet recheck (2026-11-16)

At fetched economicspace origin/main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, the historical Stage 3 row still stores launch success 0.97 [0.90, 0.99], and the verification worksheet still routes I64 through the launch-reliability citation path. The 0.97 fleet point and scenario envelope remain without a fitted operational cohort; **rc-652** remains open. Existing extraction: `extracted_data/r782_launch_reliability_frozen_worksheet_citation_gap.csv`.

## R825 — Current mining-rig trip-limit worksheet row (2026-11-17)

The current worksheet reads the live Spacecost mining-rig maximum-trips row at I98=5 campaigns per rig [2,12] and flags it NEED BACKING. Its note cites Sandvik's underground mining rebuild intervals as a comparator, distinguishes rebuilds from total life, and calls five campaigns an engineering judgment because no asteroid-mining flight heritage exists. This supplies the current source-and-scope passage previously missing from the frozen Stage 3 I97 row; **rc-628** is applied for that worksheet-propagation issue, with the numeric limit still an explicit scenario. Current I66 is the eclipse/night-side dark fraction, not the earlier frozen reliability input I66=0.85 in **rc-646**. Extracted: `extracted_data/r825_live_sheet_rig_limit_and_input_id_scope.csv`.

## R827 - Flight-history citations in the mining-rig trip-limit note (2026-11-17)

The current Spacecost “Mining rig maximum trips” row retains 5 campaigns [2, 12] as an engineering judgement and cites Sandvik’s terrestrial rebuild intervals under applied **rc-365**. It also names four flight-history examples without identifying the sources in that row. Current economicspace best-case worksheet input I97 remains marked NEED BACKING; **rc-628** carried the current judgement scope into the worksheet but did not add citations for these event examples.

**berry_et_al_2021_contact_with_bennu_osirisrex_tag_sample_collection**: NASA NTRS 20210025295 says “a sample was successfully collected on the first attempt” (abstract, printed p. 1); §I (p. 2) describes the contact-triggered nitrogen-bottle firing, and the conclusion (p. 8) reports one six-second TAGSAM-head contact. **esa_2024_philae_harpoon_failure_landing_review** reports Philae’s “harpoons hadn’t fired” after touchdown (section “Welcome to a comet”). **nasa_2020_insight_hp3_mole_soil_friction_failure** says the mole “has been unable to dig because the soil doesn’t provide enough friction” (NASA Science Q&A). **kinnett_green_klein_lin_2022_drill_feed_msl_in_flight_failure_ams** documents Curiosity’s feed stall at sol 1536; the authors report the “first feed-extended drilling sample was successfully collected on Sol 2057, 521 sols after the initial feed stall” (pp. 1, 13). These are one-event or failure-mode comparators, not repeated asteroid-mining campaigns or a measured rig lifetime.

**Verdict:** cite the four flight examples in the trip-limit row or linked source documentation. Keep 5 [2, 12] as an explicit scenario; no numeric replacement inferred. **rc-698**. Extracted: `extracted_data/r827_rig_trip_limit_flight_analogues.csv`.

## R862 — Salvage and reliability worksheet locator check (2026-11-17)

- **economicspace_current_bestcase_verification_sheet_2026**: p. 29 maps rig salvage to I114=0.5. Its note cites NASA CR-3349 and Mas 2007 with denominator and market limits, then says “no source gives a residual fraction of book value”; the value and range are scenario inputs. The reliability section says all three factors are 1.0, so reliability is not charged on this run.
- **economicspace_rig_salvage_stage3_frozen_row_2026**: the frozen `spacecost-0.5.0` row still has only the generic haircut note. **economicspace_launch_reliability_stage3_frozen_row_current_2026**: frozen Spacecost 1.15.0 row 52 remains 0.97 [0.90,0.99] without an estimator for that point or envelope.
- Verdict: current salvage is I114, not I118; the old I64 reliability locator is not a current p_launch input. Keep **rc-624** and **rc-652** open for their archived rows. Extracted: `extracted_data/r862_salvage_reliability_current_sheet_locator_check.csv`.

## R875 — Spacecost MTBF bibliography and source scope (2026-11-18)

At Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, the “Spacecraft mean time between failures” row stores 30 years [15, 60]. Its note says the value is “not fitted to a cohort,” calls constant hazard an assumption, and cites Navard (1993) and Jacklin (2019) for early-life failure evidence.

**navard_1993_modelling_early_failures_space_station_freedom**: the NASA/ASEE report’s fitted electronics-survival model “does not model the early failures very well” (NTRS 19940020890, p. 8). **jacklin_2019_small_satellite_mission_failure_rates** reports small-satellite mission failure rates for 2000–2016, including 41.3% total or partial mission failures (NASA/TM-2018-220034, p. 17) and annual success rates for 2000–2008 and 2009–2016 (p. 15). These are distinct populations and evidence types.

**spacecost_mtbf_citations_section_current_2026**: CITATIONS.md §4 lists Grile & Bettinger (2024) among the reliability comparators, but has no entry for Navard (1993) or Jacklin (2019), although both are named in the current row note. Verdict: add their full bibliographic entries and distinguish their scopes; retain 30 [15, 60] years as the stated scenario. No numeric replacement inferred. **rc-753**. Extracted: extracted_data/r875_spacecost_mtbf_bibliography_gap.csv.

## R925 — Spacecost 0.17.1 grouped comparator bibliography detail (2026-11-18)

At Spacecost main commit `a401930efe30aaad01aafd2b3cb332ad0438c841`, `CITATIONS.md` §4 line 228 groups nine works from the 0.17.1 operational-cost notes: Evans et al. (NTRS 20120013705), Schuler et al. on IPEx (NTRS 20240008162), Grile and Bettinger (2024), SpaceX’s June 2026 EU prospectus, the Stardust press kit, NASA’s SHIIVER report (NTRS 20205008233), Johnson and Stephens (NTRS 20190000305), and NASA’s vacuum and microwave sintering work (NTRS 20230008596 and 20205010871). The group gives abbreviated names, report numbers or document shorthand rather than complete titles and direct links.

The registered source records identify each work and its existing comparator scope. Verdict: open **rc-805** to complete the bibliography. This is distinct from rc-489, rc-492, rc-493 and rc-494, which review the comparator evidence and scenario values. No numeric replacement proposed. Extracted: `extracted_data/r925_spacecost_0171_comparator_bibliography.csv`.

## R1024 — Launch-window switch omitted from worksheet campaign cadence (2026-11-22)

- `economicspace_launch_window_cadence_worksheet_code_2026`: `campaign_cadence_yr` returns the stay with windows off (calc.py lines 5236–5239). `derive_periods` sets the window wait to zero while keeping the synodic period (worked_calculation.py lines 4098–4126), and `mass_and_clock` uses the latter unconditionally in `max(stay, DV["synodic"])` (lines 4044–4053). The worksheet prints “max(t_stay, S_syn)” and, when synodic binds, “the window paces it” (verification_sheet.py lines 4118–4123).
- Executing those pinned paths with the 2026-11-18 2018 DT worksheet’s three-year dig and 3.875393-year synodic period (S117 and S154) and a 15-year rig with a 5-campaign cap gives 3 years and 5 campaigns in the calculator with windows off. The worksheet gives 3.875393 years and 4 campaigns. With windows on both give 4.937696 years and 3 campaigns. **rc-889** asks the worksheet to apply and cite the switch in the cadence and downstream rig count.

Extracted data in `extracted_data/r1024_launch_window_cadence_worksheet.csv`.

## R1029 — Learning-curve worksheet citation and original run rate (2026-11-22)

- wright_1936_factors_affecting_cost_airplanes, printed pp. 124–125 and Figure 3, defines its 80% slope on “the average labor cost” at twice the production. delionback_1975_guidelines_learning_cost_improvement_curves, printed pp. 6–7 and Appendix B p. 31, distinguishes Wright cumulative-average cost from Crawford individual-unit cost. economicspace_learning_curve_worksheet_and_run_rate_code_2026 labels a mean of individual-unit terms “Wright’s-law exponent” and maps it to Wright 1936. The calculator and worksheet both give 0.437539 at N = 100 and rate 0.85. A Wright cumulative-average formula at the same rate gives 0.339680. **rc-896** records the worksheet citation and model-label gap.
- economicspace_learning_curve_worksheet_and_run_rate_code_2026 determines whether the learning factor affected a row from its stored factor and reads the rate from the live config (worked_calculation.py lines 721–726, 2587 and 4354–4358). The ordinary Stage 4 manifest lists code and CSV identifiers. At N = 10 a fixture produced at 0.90 has factor 0.799448. The derivation at 0.85 gives 0.711606 and the factor comparison flags a 10.99% difference. The comparison passes at 0.90. **rc-897** records the missing original rate in worksheet replay.

Extracted data in extracted_data/r1029_learning_curve_worksheet_model_and_rate.csv.

## R1037 — Mining reliability growth in verification worksheets (2026-11-23)

- economicspace_mining_reliability_worksheet_replay_code_2026 pins Economicspace main `15c629b7b827d5a382c8c09f5f2702b839b99d71`. Calculator lines 5007–5049 and 8249–8257 use a common heritage index for a launch wave and use the first-of-kind success rate when `model_reliability_growth` is off. The worked calculation at lines 4308–4334 and 4529–4537 averages serial mission indices on every risk-on run. Worksheet lines 4758–4777 show those serial terms.
- The pinned Stage 3 rows give launch probability 0.97, MTBF 30 yr, first-of-kind mining success 0.85, growth exponent 0.30 and mature success 0.95. At 25 simultaneous launches, the worksheet gives mining success 0.922702279 and the calculator gives 0.850000000. With a fixed 3 yr mission and USD 100M capped gross revenue, expected revenue is USD 80.985M and USD 74.604M respectively. Five waves of five give 0.912768970 in the calculator and 0.922702279 in the worksheet. The serial 25-mission case also differs when growth is disabled. The single-mission, serial growth-on and risk-off controls match.
- mil_hdbk_189c_reliability_growth_management, printed p. 8, §4.9.1, describes an “iterative design process” that includes “Feedback of problems identified” and “Approval and implementation of proposed corrective action.” **rc-910** records replay of the calculator's fleet-wave logic and archived growth switch.

Extracted data in `extracted_data/r1037_worksheet_mining_reliability_replay.csv`.

## R1053 — Rig utilisation and terminal credit in verification (2026-11-23)

- economicspace_rig_utilisation_and_uneven_fleet_worksheet_2026, verification_sheet.py lines 4911–4929, displays the duty-cycle term even when the resolved trip cap is off. With three campaigns, a 0.7-year stay, 1.2-year cadence and the installed 15-year rig life, calendar-aged utilisation is 0.206667. The displayed expression gives 0.60 using the installed 5-campaign cap. Under the active-stay clock the corresponding values are 0.14 and 0.142857. The calculator and replay give the same terminal credits in both cases. **rc-935** records the display and citation mismatch.
- For a fixed seven-mission programme with trips capped at five, calc.py lines 5598–5609 returns two rigs with a maximum of four campaigns per rig. Lines 6354–6379 price the four- and three-campaign cohorts separately. The calculator gives USD 90 million average terminal credit and USD 145.714 million net rig cost per mission. worked_calculation.py lines 4362–4383 and 4502–4525 yield USD 60 million and USD 135 million. At 20% contingency and zero WACC the calculator total is USD 12.857 million higher per mission. An eight-mission two-rig control gives equal results. **rc-936** records the unequal-cohort replay gap.

Extracted data in extracted_data/r1053_rig_utilisation_and_uneven_fleet.csv.

## R1098 — Cumulative reliability growth and configuration failure probability (2026-11-24)

- mil_hdbk_189c_reliability_growth_management, printed p. 31 §5.2.6.1, defines C(t) as the “average failure rate” over cumulative test time. Printed pp. 88–90 §§6.2.4.5–6.2.4.6 use cumulative expected failures proportional to T^β and derive the “probability of failure on a configuration basis” from the increment between adjacent configurations divided by the configuration’s trial count. The single-trial equation uses adjacent cumulative counts with one trial per configuration.
- economicspace_mining_growth_configuration_probability_basis_2026, calc.py lines 5044–5088 and MODEL.md reliability-growth section, applies the power law directly to each wave's failure probability. The calculator and discrete-law comparison give mean mining success of 0.902431 and 0.924822 for ten serial missions, and 0.905588 and 0.892117 for three waves of ten. Both use the pinned 0.85 first-wave success, 0.30 exponent and 0.95 cap, with configuration changes between waves in the comparison. One first wave gives 0.85 in both. The source distinguishes the cumulative and configuration measures. **rc-1013** records that distinction for the formula and its citation.

Extracted data in extracted_data/r1098_mining_reliability_cumulative_and_configuration_basis.csv.

## R1102 — Synodic scheduling cap and repeat dispatch cadence (2026-11-24)

- economicspace_synodic_cap_and_repeat_window_clock_2026, calc.py lines 2712–2730 and worksheet S_syn, caps the computed period at 10 years and uses half the result for mean initial wait. The MODEL.md 1.05 AU case is about 14.2 years before the cap. asteroidcatalog_release_data_2026_11_13, installed Stage 1, gives 0.977483 AU for 2000 SG344, or 28.776 years by the same uncapped two-body relation with Earth. Both cases use 5 years of expected wait in the model. A Stage 1 pass yields 2,753 cap-binding rows among 43,043 near-Earth rows in the function’s semimajor-axis domain. jpl_nhats_nea_dv_oracle obtains trajectories across departure dates, flight times and stay times under delta-v and entry constraints. **rc-1017** records the separation of physical period and effective scheduling input.
- economicspace_synodic_cap_and_repeat_window_clock_2026, calc.py lines 5181–5277, uses max(stay, synodic period) for campaign cadence and that cadence for the rig life bound. With a 3-year dig and 2.8-year recurrence, the current 4.4-year cadence fits three campaigns within the 15-year life. With the first dispatch fixed at 4.4 years and one narrow usable departure epoch per period, a serial dig dispatches every 5.6 years and fits two campaigns. The third dispatch dates are 13.2 and 15.6 years. nasa_jpl_2015_insight_missed_2016_launch_window, mission release and statistics, records the March 4–30, 2016 launch period and the actual May 5, 2018 launch. wibben_etal_2022_osiris_rex_bennu_departure_trajectory, Post-TAG trajectory design, identifies May 2021 as the “Δv-optimal asteroid departure date” month. **rc-1018** records the recurring-window schedule assumption.

Extracted data in extracted_data/r1102_synodic_cap_and_repeat_window_cadence.csv.

## R1216 — economicspace's 48 open candidates re-checked in the repositories that hold their code (2026-12-24)

Read at spacemission eca217ed6b96acfb7e7de9dee4441a5b410d1a3b (calc 1.50.0), spacesheet cd8880e89c227da07f97697bbb52979b6112c0c8 (0.2.2), spacecost aac3ea6414686c5bfe335c388d4a921413967b51 (0.24.0), spaceruns fb1d3f4ad77b9a4036e28937649789eb1825b2cc and spacevalue 90d201f2e261ad54ec01d59b8a6f62d3c1672c7a. The rows were last read at economicspace e48fdd8815b82e3c678deed0bac261d8dcfda5f5 (calc 1.49.0). Each now names the repository, file and function that holds its cell; none is left on economicspace. No source added.

- Applied and closed, nine. In this domain: rc-385, `learning_curve_rate` keeps 0.85 as a scenario beside `terzi_nicoli_2026_space_launch_experience_curve` (6% and 8% falls in launch cost against payload), a label earlier rounds had read and kept open, closed by the rule used since R1204; rc-896, the worksheet names the unit-cost (Crawford) form and cites Delionback beside Wright; rc-935, rig use without a cap on campaigns is years alone. The others are in the R1216 blocks of domains 11 (rc-944), 19 (rc-867) and 26 (rc-915, rc-926, rc-992, rc-993).
- Open in spacemission (25): rc-091, rc-244, rc-285, rc-288, rc-309, rc-330, rc-459, rc-498, rc-574, rc-916, rc-942, rc-959, rc-970, rc-972, rc-974, rc-983, rc-984, rc-985, rc-986, rc-1004, rc-1009, rc-1013, rc-1017, rc-1018, rc-1026.
- Open in spacesheet (13): rc-736, rc-737, rc-872, rc-879, rc-880, rc-889, rc-897, rc-905, rc-910, rc-917, rc-934, rc-936, rc-966.
- Open in spacecost (1): rc-651. The frozen FEEP rows now have their entry in spacesheet's PROVENANCE.md; the current $250/kg is spacecost's.
- Partly applied since the last check, still open: rc-736, rc-737, rc-872, rc-880, rc-910, rc-917, rc-966, rc-984, rc-1017. What is left of each is in its row.
- Not re-checked, only re-pointed: rc-279 and rc-1027 name the new paths of their consumer code. AsteroidCatalog's history was rewritten after R1213, so 20 commits that 144 closed rows cite are mapped in upstream_commit_map.csv, and the 12 open AsteroidCatalog rows cite 37603300606fc4cf877ff1e25e1f6f34b8da5491 for 4b59223ad636c3c9a8a34efb188be8b54405721e. Each pair has the same file tree and subject.

Verdict: rc-385, rc-896, rc-935 closed as applied; the 39 above open. Extracted data: none new.
