# Domain 10 — Launch vehicle & engine hardware / propellant performance (R64)

Backings: engine-level measured or tested ground truth for spacecost `reference/launch_vehicles.csv` and `reference/propellants.csv`.

## R64 - Domain opened with three NTRS engine documents, hosted

- **baumeister_2015_rl10_atlas_to_shuttle_centaur** (NASA/TM—2015-218736) p9: "Each Centaur RL10A-3-3A engine at space vacuum conditions produced a rated thrust of 16,500 lb and a 444.4±2.5 sec nominal specific impulse at a nominal propellant oxidizer to fuel mixture ratio of 5.0:1." (the ± is U+F0B1 in the text layer). The hydrolox row's "Vac Isp 452 s per RS-25 / RL-10 datasheets" is +1.71% above this measurement: a family-level figure, consistency anchor. 16,500 lb = 73.4 kN. p18 RL10A-3-3B changes: "Reduce thrust level, 15,000 lb instead of 16,500 lb"; "Operate at a higher nominal mixture ratio (O/F) of 6.0:1 instead of 5.0:1".
- **vetcha_2018_rs25_adaptation_hotfire_sls** p2: RS-25 flew "successfully on all 135 Space Shuttle flights"; on SLS it starts at sea level and shuts down "after approximately 500 seconds of operation at a primary thrust level of 512,000 pounds (109 percent of rated thrust)"; the plan "called for a minimum of seven starts and 3500 seconds of hot-fire operation on one development engine"; "almost 9,000 seconds of hot-fire test time were accumulated". Supports the SLS Block 1 row.
- **ballard_2017_rs25_nextgen_sls** p2: "the system was designed to be reusable, providing a certified service life of 55 starts and 27,000 seconds": SLS is an expendable vehicle with reusable-class engines.

None gives an RS-25 vacuum Isp in text (but see R70), and NTRS "Raptor"/"BE-4" hits were false positives, so the methalox row's "SpaceX Raptor public data" stays secondary-sourced. `extracted_data/r64_engine_performance_key_numbers.csv`.

## R65 - NERVA 1968 status documents, hosted

- **nerva_development_status_1968** (NTRS 19700004945) p4: the engine "delivers approximately 75,000 lb of thrust at a specific impulse of 825 sec/lbm" (printed '825 1bf-sec/lbm'); "The reactor produces 1575 Mw of power"; ~91 lb/sec LH2 to the nozzle plenum. p6: "25 starts" across KIWI B4D, B4E, NRX-A2, -A3, Phoebus 1A, NRX/EST (10), NRX-A5, Phoebus 1B, NRX-A6 (the breakdown sums to 25). p12: demonstrations "were at specific impulses when corrected for vacuun conditions of about 800 sec".
- **nerva_program_status_1968** (NTRS 19680011933) p12: the upgraded model "will permit a vacuum thrust of 75,000 lbs. and a vacuum specific impulse of approximately 825 seconds" at 1560 MW / 4500 R (technology baseline 1100 MW / 4090 R).

Both give ~825 s as a rating or plan and ~800 s as demonstrated; XE tests were still "forthcoming" (see the 2026-09-26 correction). The row's `isp_vac_s = 900` is the DRACO target. ETS-1 (NTRS 19670020629, image-only) and the NTP ground-test history (NTRS 20140008771, abstract only) were not usable.

## R66 - BE-4 / Raptor NTRS sweep: none exist

Every NTRS hit for BE-4 (13), Raptor, Blue Origin (48), Commercial Propulsion Development (68) and methalox (2) is unrelated (legacy designations, a "Raptor-Like Codes" paper, KSC ISRU); Blue Origin's only record is a descent/landing report (20210026314). Neither engine has a NASA test campaign.

## Maintenance (2026-09-26) - R65 verdict reversed (rc-042)

R65 read the NERVA documents as backing the note "NERVA's NRX/XE ran on a test stand at 825 s in 1968". They do not: 825 s is the rated or planned figure, ~800 s (vacuum-corrected) was demonstrated by early 1968, and the XE-1/XE-2 series was "forthcoming" (program status p12; development status p11-12). **rc-042** (wording) records it; the registry rows and `r64_engine_performance_key_numbers.csv` say so.

## R70 - Full extraction (2026-09-27)

Files in `extracted_data/`: `r70_ballard_2017_rs25_nextgen_sls.csv` (17), `r70_baumeister_2015_rl10_atlas_to_shuttle_centaur.csv` (14), `r70_baumeister_2015_table1_rl10_performance_upgrades.csv` (5), `r70_baumeister_2015_table3_centaur_vehicle_engine_characteristics.csv` (3), `r70_nerva_development_status_1968.csv` (20), `r70_nerva_program_status_1968.csv` (8), `r70_nerva_program_status_1968_fig6_nrx_reactor_test_comparisons.csv` (5), `r70_vetcha_2018_rs25_adaptation_hotfire_sls.csv` (15).

- RL10: Table 1 upgrades RL10A-1 to A-3-3A, 424 -> 446.4 s, 300 -> 465 psia, 40:1 -> 61:1; thrust / flow gives 443.5 and 438.6 s at O/F 5.0 and 6.0. Kept as printed: Table 1's 446.4 s vs 444.4 +/- 2.5 s in the text and Table 3.
- RS-25 (Vetcha p3): rated vacuum thrust 470,000 +/- 6,000 lbf, minimum vacuum Isp 451.3 s at 109%, mass 8,280 lbm (3,756 kg), 94 x 167 in, 65-109% throttle, life 6 starts / 2,500 s. The Fig. 9 bars sum to ~7,900 s vs "almost 9,000 s".
- Ballard: restart RS-25 cost-reduction targets: MCC -60%; injector, preburners, hot-gas manifold, nozzle -30%; turbopumps -25%; low-pressure pumps and valves -20%; overall one-third.
- NERVA Figure 6: endurance x power reproduces integrated power for all five reactors (NRX-A6 62.9 min at 1,150 MW = 4.3e6 MW-s); 75,000 / 91 lb/s = 824 s. Kept as printed: the starts table totals 24 vs 25 in the text (NRX-A6 1 vs 2); NRX-A2 0.8 min at full power vs "about two minutes".

## R96 - Methalox test anchors; no peer-reviewed Raptor/BE-4 report exists (2026-10-01)

Crossref title search ('Raptor' 20 hits, all unrelated; 'BE-4 engine' 0; JPP methane queries 0) confirms no indexed peer-reviewed report on either engine: their public figures are grey by construction. Registered (`registered_not_pulled`):

| source | what it carries |
|---|---|
| ueda_et_al_2013_methane_fueled_engine_altitude_hot_fire_jpc (AIAA JPC) | altitude-simulated LOX/methane hot fire |
| judd_et_al_2006_lox_methane_combustion_performance_stability_durability (AIAA) | combustion, stability and durability of a LOX/methane engine |
| engelen_souverein_twigt_deimos_methane_oxygen_engine_test_results_jbis (JBIS 62:211-218) | DEIMOS CH4/LOX campaign: design point 1800 N / 287 s at 40 bar; provisional tests averaged 3.8% of design thrust; reusability assessment |

The methalox `isp_vac_s = 380` stays as is.

## R114 - Methalox and rotating-detonation sources (2026-10-04; +9)

NASA MSFC ECI RDRE report: best hot fire ~5,300 lbf at ~740 psia, Isp 246 s (p32). ISECG review: ASI MIRA 100 kN LOX/LCH4 expander (11+ tests, 600+ s, p7); IHI/JAXA 30 kN at ~350 s (p11). JAXA/IHI injectors reached the equivalent of 370 s at 30 kN (EUCASS 2019). Tan 2024: LOX/kerosene theoretical Isp ~3% below LOX/methane, LOX/LH2 density Isp ~10% below. Abstracts: Smith & Stanley 2021 (RDRE at 68-85% of ideal deflagration Isp), Hemming 2024 (RDE meta-analysis), Meyer 2012. Teasley 2025 and Morehead 2017 give hardware scale only. None sets the methalox row. `extracted_data/r114_gr_links_key_numbers.csv`.

## R119 - meyer_2012_lox_lch4_reaction_control_thruster_altitude_combustion_stand hosted (2026-10-05)

`meyer_2012_lox_lch4_reaction_control_thruster_altitude_combustion_stand` (NASA/TM-2012-217643) hosted as full_texts/meyer_arrington_kleinhenz_marshall_2012_lox_lch4_rcs_altitude_combustion_stand_ntrs20120009210.pdf: Glenn's Altitude Combustion Stand (activated 2009, up to 2000 lbf / 8.9 kN) ran the LOX/LCH4 RCS programme 2009-2010 and "delivered up to 24 hot fire tests in a single test day". Context only.

## R419 — Raptor 2 RVAC modeled performance comparison (2026-11-09)

Herberhold et al. (2026), Table 2, reports DLR RPA-calculated Raptor 2 RVAC vacuum Isp of 368.5 s at O/F 3.4 and 365.9 s at O/F 3.6. Section 2.1.1 says precise Raptor 2 performance is unpublished and describes assumptions including 300 bar chamber pressure and an approximately 100 expansion ratio. The upstream methalox row uses 380 s from a 2013 Raptor upper-stage development figure. The modeled values are 3.0% and 3.7% lower, respectively, but differ in engine generation and evidence basis; they do not establish that the stored family-level value is wrong. rc-329 records a scoped reconciliation review. `extracted_data/r419_raptor2_rvac_isp.csv`.

## R430 — Raptor 3 modeled vacuum-Isp generation cross-check (2026-11-09)

Herberhold et al. (2026), §2.1.1, says its 350-bar Raptor 3 performance estimate raises thrust while vacuum specific impulse “remain[s] almost constant” relative to Raptor 2. The paper does not state a standalone numeric Raptor 3 RVAC Isp in that passage; it says the announced 350 s for the Raptor 3 sea-level variant is in line with calculations under realistic assumptions. The Raptor 2 RVAC calculations in Table 2 are 368.5 s at O/F 3.4 and 365.9 s at O/F 3.6. This makes it less likely that the newer engine generation alone explains the upstream 380 s family reference, but remains model-based and does not give an exact Raptor 3 vacuum value. rc-329 remains open for engine-variant and source-basis reconciliation. Extracted: `extracted_data/r430_raptor3_isp_generation_context.csv`.

R492 — NASA Glenn’s ‘Propulsion Options: RL10B-2…’ slide (slide 7) gives the RL10B-2 an LO₂/LH₂ mixture ratio of 5.88:1 and “Specific Impulse (Isp): ~465.5 s.” Current spacecost `spacecost/delivery.py` uses `TUG_ISP_S = 465.0` and describes it as an upper-stage figure, while its hydrolox propellant table separately uses 452 s. The RL10B-2 result supports 465 s as a rounded upper-stage-engine analogue, but does not establish that every generic tug stage has this performance. `rc-358` records the missing attribution and proxy mapping; no numeric change inferred. Extracted: `extracted_data/r492_rl10b2_tug_isp_benchmark.csv`.

## R493 - Generic tug dry-mass fraction analogue

- **nasa_2022_sls_reference_guide_icps_masses** (printed p. 9): NASA lists the Interim Cryogenic Propulsion Stage (ICPS), a modified Delta Cryogenic Second Stage, at 32.7 t fueled and 3.7 t unfueled. Their ratio is 0.11315 dry/fueled mass, close to `spacecost`’s cited DCSS ~0.11 comparison; the guide says values are approximate. NASA describes ICPS modifications including a lengthened LH2 tank, so this is not an exact DCSS configuration match. No primary Centaur V source for the code comment’s ~0.08 value was located. The generic `TUG_DRY_MASS_FRAC=0.10` midpoint is not contradicted; rc-359 records the source and analogue gap. `extracted_data/r493_icps_tug_dry_mass_fraction_analogue.csv`.

## R494 - Apollo LM lander dry fraction

- **nasa_1969_apollo10_press_kit_lm4_mass** (printed p. 44): NASA lists LM-4’s descent stage at 4,703 lb dry and its loaded descent propulsion system at 18,134 lb. The derived dry/(dry+propellant) fraction is 0.20599, close to `spacecost`’s `LANDER_DRY_MASS_FRAC=0.20` and its approximate Apollo LM benchmark. This is an Apollo lunar LM configuration; the same generic constant is used in other powered-descent chains. rc-360 records the source and scope gap; no numeric replacement inferred. `extracted_data/r494_apollo10_lm4_lander_dry_fraction.csv`.

## R564 — Tug and lander mass proxies now name their bases (2026-11-10)

At spacecost@d3e594fe0968eeaee4f2c02dd2c76334eab8bb2c, the 465 s tug Isp is identified as an RL10B-2 representative proxy distinct from the 452 s hydrolox row (rc-358); the 0.10 tug dry fraction cites the ICPS/DCSS analogue and removes the unsupported Centaur V comparison (rc-359); and the 0.20 generic lander proxy cites Apollo 10 LM-4 masses and narrows its scope (rc-360). Numeric values remain unchanged.

## R713 — Delivery-chain worksheet inputs omit existing source citations (2026-11-12)

The live economicspace worksheet flags I17 (`TUG_ISP_S=465.0 s`) and I18 (delivery-stage dry fraction `0.10`) as NEED BACKING. **economicspace_tug_parameters_verification_sheet_code_current_2026** (T4) reads `campaign/verification_sheet.py` lines 1274–1281: it names Spacecost’s `TUG_ISP_S` and `DELIVERY_CHAINS` but does not name the citations in the underlying code. **borowski_ryan_mccurdy_2019_rl10b2_performance_nasa_presentation** (T2) reports “~465.5 s” for the RL10B-2 (NASA GRC NTRS 20200002036, slide 7); Spacecost uses 465.0 s as an upper-stage analogue, distinct from the 452 s hydrolox row. **nasa_2022_sls_reference_guide_icps_masses** (T2) lists the ICPS at 3.7 t unfueled and 32.7 t fueled (printed p. 9), yielding 0.11315 dry fraction by calculation here; Spacecost describes 0.10 as a scenario midpoint. These comparators do not establish generic tug specifications. Verdict: **rc-582** records the separate worksheet attribution gap; no model value changes. Extracted: `extracted_data/r713_tug_parameters_worksheet_citation_gap.csv`.

## R821 — Delivery-chain worksheet citation gap rechecked (2026-11-16)

At economicspace main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, `campaign/verification_sheet.py` lines 1274–1281 still identify the leg Isp through `TUG_ISP_S` and the dry fraction through `DELIVERY_CHAINS`, without the supporting citation or analogue scope. Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/delivery.py` lines 241–245, names the RL10B-2 result (~465.5 s at O/F 5.88; NASA GRC NTRS 20200002036, slide 7) behind the rounded 465.0 s upper-stage proxy; lines 257–262 identify the ICPS masses (3.7 t unfueled / 32.7 t fueled; NASA SLS Reference Guide 2022, printed p. 9) behind the 0.10 scenario midpoint. Neither is a generic tug measurement. Verdict: **rc-582** remains open for the distinct worksheet attribution gap; no model values changed. The R713 NEED BACKING rendering is historical; this round did not rerun the live winner. Extracted: `extracted_data/r713_tug_parameters_worksheet_citation_gap.csv`.

## R825 — Live delivery-chain stage inputs (2026-11-17)

The current worksheet flags I18=465 s and I21=465 s for `TUG_ISP_S`, I19=0.20 for `LANDER_DRY_MASS_FRAC`, and I22=0.10 for `TUG_DRY_MASS_FRAC`. Spacecost's current comments scope 465 s to an RL10B-2 analogue, 0.20 to Apollo LM-4, and 0.10 to a modified-DCSS ICPS analogue; none is a universal generic-stage measurement. The worksheet source path points to `DELIVERY_CHAINS` but does not carry these citations and limits. **rc-582** remains open for I18/I19/I21/I22; the separate 4,050 m/s I20 component trail is tracked by **rc-697**. Extracted: `extracted_data/r825_live_sheet_delivery_chain_inputs_i18_i22.csv`.

## R1202 — Spacecost candidates applied and declined (2026-12-02)

At spacecost branch rc-round-17 commit a570bbf203ff89db1538de2a71aaf4c3859f3986 (0.22.0, data contract 1.31.0): methalox keeps 380 s; DLR's modelled 365.9 s at O/F 3.6 is added to the note as a model comparator (rc-329, declined).

Verdict: rc-329 closed as declined, the value kept. Extracted data: none new.
