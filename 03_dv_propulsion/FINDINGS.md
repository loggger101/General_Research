# Domain 3 Findings — Δv budgets and propulsion performance tables

## R1 - NEA Δv anchors (both un-hosted 2026-09-26, arXiv default licence) (2026-09-17)

**elvis2011** [T1] (Planetary and Space Science 59(13):1408-1412; arXiv:1105.4152), the paper the easy-NEA row cites:

| segment | our value | elvis2011 | verdict |
|---|---|---|---|
| LEO → easy NEA | 4500 m/s | ultra-low threshold <4.5 km/s (65/6699 NEOs, ~1%) | agrees; citation correct |
| LEO → average NEA | 6500 m/s | distribution peaks at 6.65 km/s (Benner compilation, Shoemaker-Helin formalism; Sec 4 p4, the plot captioned Figure 3) | value agrees, citation wrong |
| LEO → hard NEA | 8500 m/s | upper tail, below main belt | defensible |

Payload-gain formula e^((Δv−<Δv>)/v_ex) with v_ex = 4.4 km/s (Isp ≈ 449 s), the rocket-equation logic of Module 4.

**ieva2014** [T1] (A&A 569:A59; arXiv:1406.5027): NEOSURFACE survey of 13 objects (all Δv < 10.5 km/s; 11 S-complex, 2 C-complex), with no median or mean Δv. The average-NEA note ("Median NEA Δv per low-Δv NEA survey (arXiv:1406.5027)") should cite elvis2011 and say peak, not median. R71 files: `r71_elvis2011_key_numbers.csv`, `r71_elvis2011_table1_lowest_dv_neos.csv`, `r71_ieva2014_key_numbers.csv`, `r71_ieva2014_table3_mineralogy.csv`, `r71_ieva2014_tables1_2_low_dv_nea_targets.csv`.

Key numbers for both: `extracted_data/delta_v_segments_key_numbers.csv`.

## R3 - shoemaker_helin_1978 [T2, hosted] (2026-09-18)

NASA CP-2053 (NTRS 19780021079), the root of Asterank's `dv`: rendezvous impulse ~1 km/s for low-Δv Amors/Apollos; sample-return round trip 2–3 km/s to easy targets vs 5–6+ km/s for typical main-belt objects; dV = 30F + 0.5 km/s (Eq. 11 p4, Fig. 1 p5; corrected in R70 from "3.0F"). The outbound leg dominates the 6500 m/s row; the belt is 2-3x harder than NEAs. `extracted_data/shoemaker_helin_delta_v_key_numbers.csv`.

taylor2018 (Acta Astronautica 146, DOI 10.1016/j.actaastro.2018.02.014), behind the 10500 m/s main-belt row, is paywalled: context-only.

## R5 - nextc_protoflight_2021 [T2, hosted] (2026-09-18)

NEXT-C flight thruster SN001 (NTRS 20210018563): Isp 1400–4160 s, thrust 25–235 mN at up to 6.85 kW; delivered for DART. The Xenon row's 3000 s is a mid-envelope throttle point of flown hardware. With nextc_ppu_2020 (d05), both thruster and PPU rest on flight-article tests. `extracted_data/nextc_flight_thruster_key_numbers.csv`; R72 Tables 2-8 (320 rows: `r72_nextc_protoflight_2021_tables2_8_component_performance.csv`; the 0.69 sccm margin and 1267 V limit print under TL09 in Tables 3-4 but TL05 in Tables 7-8, kept as printed).

## R12 - sanna_2024 [T1, hosted, CC BY] (2026-09-18)

Gateway (NRHO) → LLO bi-impulsive transfers, ≤48 h: lowest total 666 m/s (polar LLO, free RAAN; Table 1 p10), fixed-RAAN polar 671-851 m/s (Table 4), up to ~1253 m/s at i = 20°. (R12's 648 m/s was a single burn of the 738 m/s RAAN = 0 case; corrected R70, with rc-018's text.) The 730 row cites Whitley & Martinez instead (R49). `r72_sanna_2024_tables2_3_method1_transfers.csv`.

## R13-R31 - Isp anchors for propellants.csv

| row (our Isp) | source | what it gives |
|---|---|---|
| hydrolox (452 s) | **bowles_dawson_2004** [T2, hosted] (SP-4176, Centaur/RL-10 history) | narrative only |
| hydrolox (452 s) | **jue_2003** [T2, hosted] (RS-25, AIAA JPC) | vac thrust 2190 kN, SL 1770 kN, vac Isp 452 s, SL 366 s, 69:1, O/F 6.0, 3530 kg: exact (it is the hydrolox row, not kerolox) |
| hydrolox | **ssme_rs25_adaptation_2015** [T2, hosted] | ~3000 ground tests, >1M s hot fire; no Isp table |
| methalox (380 s) | **kim_2013** [T1] (KSPE 17(6):120; un-hosted) | Raptor 2nd stage 380 s vac at 2940 kN: exact; RD-192 356 s vs RD-191 kerolox 337 s |
| several | **thapa_2023** [T1, hosted, CC BY] | Shuttle LOX/LH2 453 s, Saturn V LOX/RP-1 304 s, OMS NTO/MMH 313 s, Shuttle SRB APCP 268 s |
| Solid (285-286 s, kick motors) | **thiokol_sts33r_1990** [T2, hosted] (TWR-17546-1) | RSRM 268.2 s (LH) / 267.6 s (RH) vs predicted 268.5; burn rate 0.368/0.369 ips. R72: propellant mass fraction 0.881, inerts 13.5% (a booster, context only; `r72_thiokol_sts33r_rsrm_mass_properties.csv`) |
| MMH/NTO (336 s) | **yim_2014** [T2, hosted] (Orion ESM) | OMS-E 26.7 kN at 55:1, eight R-4D 490 N, twenty-four 220 N RCS; no Isp. A companion paper quotes 27.7 kN; NASA says 26.7 |
| Hydrazine monoprop (220 s) | **jpl_1968** [T2, hosted] (TR 32-7227) | measured 235 lbf-s/lbm (~97% of theoretical) at 50-55% NH3 dissociation, 44:1; Fig. 3 curve |
| HTP monoprop (165 s) | **hitt_2001** [T1, hosted] | theoretical ~185 s for 98% H2O2; ~140 s at 80% efficiency (1955) |
| Hydrazine arcjet (600 s) | **morren_curran_1991** [T2, hosted] (TM-105149) | SOA ~530 s at 1.6 kW; 300 h at 550 s / 2.0 kW; 600 s at 2-5 kW the goal. `r70_morren_curran_1991_table2_arcjet_performance.csv` |
| NTP (900 s) | **borowski_2012** [T2, hosted] | "~900 seconds or more"; DRA 5.0 ~875-950 s; MCNP ~894-940 s |
| NTP | **robbins_1991** [T2, hosted] (CR-187154) | flight-baseline engine rated 75,000 lbf / 825 s; twenty reactor tests and two engine tests (p11) |
| UDMH/NTO (318 s) | **schoenman_1992** [T2, abstract only] | NTO/MMH 490 N: 309 s at 44:1, 321 lbf-s/lbm at 286:1 |
| Solar thermal (~800 s) | **woodcock_byers_2003** [T2, hosted] | H2 at 2500-3000 K "in excess of 800 seconds"; design case 811 s |
| Solar thermal | **boddy_1980** [T2, hosted] (AFRPL TR-79-7g) | "a specific impulse of 680 seconds was achieved" (the only measured value); 500-1100 s range |
| Aerozine-50/NTO (320 s) | **cuffe_jacobs_1970** [T2, hosted] | SM injector #115 312.8 / 311.4 s; AEDC uncertainty 0.2 s |
| Aerozine-50/NTO | **boyce_aj10_oral_history** [T2, hosted] | AJ10-137 SPS: 20,000 lbf, 100 psi, Isp 314.5, 62.5:1, NTO/A-50 |
| Green monoprop (235 s) | **spores_2013** [T2, hosted] (GPIM, 50th JPC 2014) | GR-1 vac Isp 235 s: exact; GR-1 0.4–1.1 N, GR-22 8–25 N |
| Water resistojet | **asakawa_aquarius_onorbit_2024** [T1, hosted] (EQUULEUS) | Table 3: 91.7 ± 1.0 s (DV1), 90.3 ± 3.0 s (TCM1), ground 68.5 ± 5.5 s; ~6.0 mN, <14 W; CF 1.53 / 1.51 (p5). Low end of the row's 150-220 s |
| Water resistojet | **komurasaki_aquarius_ground_2018** [T1] (JSASS, all rights reserved; un-hosted) | 4.0 mN (Δv thruster) / 2.0 mN (RCS) at 70 s; measured 1.6 mN |
| HTP/RP-1 (320 s, O/F 7) | **krishnan_2010_h2o2_rp1_upper_stage** [T2; un-hosted] | RD-161P 3128 N-s/kg (~319 s) at Phi 5.9; Gamma-2 2599 (~265 s); BA-44/BA-810 2941/2765; Table 2: maximum frozen 3268 at O/F 6.26, O/F 7.38 gives 3407 equilibrium / 3236 frozen; efficiencies 0.90-0.94 |
| HTP/RP-1 | **pietrobon_1999_h2o2_kero_shuttle_boosters** [T1; un-hosted] (JBIS 52) | 98% H2O2/kero at MR 7.30: ve 3017 m/s (~308 s), Id 3940 Ns/l vs LOX/kero 3305 m/s, 3388 Ns/l |
| ALICE (210 s) | **risha_2014_alice_jpp** [T1; un-hosted] (JPP 30(1):133-142) | ideal 207 s SL / 230 s vac; Table 7 motors deliver 56 / 83 / 133 s (1.91 / 3.81 / 7.62 cm). 210 s is an ideal figure, not hardware-realistic: **rc-044** (wording) |
| ALICE | **pourpoint_2012_alice_feasibility** [T1, abstract only, CC BY] | the flight paper; CEA >300 s at O/F ~1.2, ε 100 |
| CO/LOX (260 s) | **hepp_landis_kubiak_1991_mars_co2** [T2, hosted] (TM-103728) | "Mars-derived carbon monoxide can be used directly as a fuel, at a specific impulse of about 300 seconds."; contains no Earth-derived hydrogen |
| CO/LOX | **linne_1996_co_ox_ignition** [T2, hosted] (TM-107267) | chilled CO/O2 combustion at O/F 0.55 (stoichiometric ≈ 1.14). R72: the printed lower-boundary model's cross term (0.0000683) gives O/F 64 at the test point; a refit gives 6.6e-6 (kept as printed). `r72_linne_1996_table1_ignition_boundaries.csv` |

tirila_2023 [T1] (Hall thruster database) is context-only. kim_2013 R40 Table 2 vs our rows: N2H4 240 vs 220; MMH/NTO 323 vs 336 (+4%); LH2/LOX 455 vs 452; LCH4/LOX 364 generic / 380 Raptor; costs ~$10^3 (hypergols), ~$10^1 (LH2/LOX), <$10^1 (LCH4/LOX) per kg; Table 1 at 6.89 MPa, 40:1: kerolox max 358.2 s, methalox 368.9 s. `extracted_data/r40_kim2013_propellant_isp_cost_key_numbers.csv`; R71 `r71_kim_2013_table3_methalox_engines.csv`.

## R35 - Cislunar and Mars Δv (four hosted) (2026-09-21)

**sp4029_apollo_by_the_numbers** (SP-2000-4029), burn tables by word coordinates:

| segment | our value | SP-4029 | verdict |
|---|---|---|---|
| LEO → TLI | 3150 (note 3.05–3.20 km/s) | S-IVB 2nd-burn cutoff A8 9,974 / A11 10,008 / A12 10,515 / A13 10,039 / A14 10,367 / A15 10,415 / A16 10,390 / A17 10,376 ft/s = 3.04–3.20 km/s | agrees |
| TLI → LLO | 900 | LOI cutoff A8 2,997 / A10 2,982 / A11 2,918 / A14 3,022 / A15 3,000 / A17 2,988 ft/s = 889–922 m/s (A16 column-shifted, excluded) | agrees |
| LLO → surface | 1870 (now 2050) | descent A15 6,813 / A16 6,703 / A17 6,698 ft/s = 2.04–2.08 km/s | was 9–11% low; fixed upstream (R134) |
| surface → LEO | 5900 | LM ascent A14 6,066.1 / A15 6,059 / A17 6,075.7 ft/s ≈ 1.85 km/s component | consistent |

Lunar TEI A8 3,519 / A11 3,279 / A17 3,046 ft/s.

**dra5_2009_human_exploration_of_mars** (SP-2009-566) p62: conjunction class "the average total delta-V was approximately 7 km/s ± 1 km/s" (our TMI 3,600 + MOI 900 + TEI 2,100 ≈ 6.6 km/s); opposition class "10 km/s ± 3.7 km/s". EDL mass chain 110.2 → 56.8 → 40.4 t (R70).

**qu_merrill_chai_aas19_225_hybrid_mars_e2e_optimization** (AAS 19-225): "A direct burn from LDHEO during its Earth close approach is needed for Earth departure/arrival V∞ greater than 2 km/s". **chai_merrill_pfrang_qu_aas19_226_landing_site_accessibility** (AAS 19-226): SEP effective ΔV "from 7.5 – 8.5 km/s in 2033 to 6.5 – 7.5 km/s in 2041"; ±20° latitude access 2033–2052.

`extracted_data/r35_cislunar_mars_delta_v_key_numbers.csv`.

## R37 - DRA Fig 4-2 per burn; the MOI v∞ (2026-09-21)

Fig 4-2 is vector: 51 bars on a 0.5 km/s grid. Crew (2031–2046): TMI 3.95–4.10, MOI 0.97 (2035) – 1.79 (2031), TEI 1.563 constant; totals 6.27–7.38 km/s, mean 7.17 (inside DRA's 7 ± 1). Cargo (2028–2045): TMI 3.55–4.01, propulsive MOI 0.82–1.35. Our 0.9 MOI is at the low end.

"arrival v∞ of 2.65 km/s (NASA DRA 5.0)" is not in DRA 5.0; Hohmann gives V∞ = 2.6489 km/s and MOI into 250 × 33,793 km = 0.918 km/s, so the value is computed, not sourced.

AAS 19-225 Table 3 (2035): MOI 121.31/122.04 m/s, TEI 121.37/127.21, outbound SEP 3624.05/3615.80; Table 4 (2039, 50° latitude): MOI 367.72/368.16, reorientation 135.27/127.11, TEI 279.35/281.16 (hybrid architecture: context, not our pure-chemical rows). AAS 19-226 Figs 8/10 at |lat| ≈ 50°: MOI ≈ 0.33–0.39 + reorient 0.07–0.11 + TEI 0.08–0.24 km/s; tank capacity 58 t; power at TMI 675/624/574 kW. `extracted_data/r37_mars_per_burn_key_numbers.csv`.

## R42 - ssoBFT per-body Δv (berthier_2023_ssodnet, d1) (2026-09-23)

`delta_v.delta_v` = "Best total velocity range (Delta-V) that a spacecraft must undergo from Earth orbit to match orbit and rendezvous with a target" [km/s].

| population | n | p05 | median | mean | p95 |
|---|---|---|---|---|---|
| whole table | 1,563,628 | — | 10.156 | 10.293 | — (min 3.459, max 37.582) |
| NEA (q<1.3 au) | 42,379 | 5.539 | 8.877 | 10.071 | 18.334 |
| MBA | 1,467,308 | 8.492 | 10.129 | 10.249 | 12.506 |
| other | 53,941 | 8.213 | 11.797 | 11.656 | 14.915 |

The 10,500 m/s main-belt row sits just above the MBA median (p75 = 10.89). Only 0.219% of NEAs (93) are below 4 km/s, 2.2% below 5, 9.1% below 6: the easy/average rows price the accessible tail. Bennu 7.368, Ryugu 6.985, Eros 7.643, Didymos 6.139 km/s (transfer times 233–382 days, 2–3 burns). Join on `number`: (69230) is Hermes, Bennu is 101955. `extracted_data/r42_sso_bft_delta_v_key_numbers.csv`.

## R49 - whitley_martinez_2015_nro_staging_orbits [T2, hosted] (2026-09-23)

IEEE Aerospace 2015 (NTRS 20150019648), behind both cislunar depot rows. Table 3 one-way staging orbit → LLO (m/s): NRO polar 730, NRO equatorial 898, ELO 515, PCO 700, Frozen polar 556 + 252, Frozen equatorial 556 + 408, EM-L2 halo 800, DRO 830. Table 2: NRO round trips 840 m/s (21 d) and 751 m/s (60 d).

- `NRHO → low lunar orbit` = 730: exact (Table 3 and Table 6).
- `TLI → NRHO insertion` = 450: Figure 2 splits the 840 m/s round trip into flyby 178 + NRO insertion 250.5 = 428.5 m/s from TLI (R72); 450 is 5% above. Agrees.

R72: Table 6 gives ELO → polar LLO 953 m/s vs Table 3's 515 + 478 = 993 (kept as printed). `extracted_data/r49_whitley_martinez_nro_staging_orbits_key_numbers.csv`, `r72_whitley_martinez_2015_tables1_6_staging_orbits.csv`.

## R55 - LANDER_DRY_MASS_FRAC = 0.20 (SP-4029) (2026-09-24)

delivery.py's comment "Apollo LM descent stage flew 2,134 kg dry on 8,200 kg of propellant = 0.21" is Apollo 10: dry 4703 lb = 2133.2 kg (+0.04%), loaded 18218.7 lb = 8263.9 kg (−0.77%); 2134/(2134+8200) = 0.2065, so "0.21" rounds up. Fleet δ (p287 press-kit dry, p305 as-flown propellant): A9 0.1912, A10 0.2052, A11 0.1978, A12 0.2092, A13 0.2014, A16 0.2372; median 0.2033. 0.20 is inside the band. `extracted_data/r55_sp4029_lm_stage_mass_key_numbers.csv`.

## R56 - TUG_DRY_MASS_FRAC = 0.10 (SP-4029 p294) (2026-09-24)

S-IVB 'Ground Ignition Weights' (A7–A17; components sum to the printed total within 0.5 lb in 9 of 11): δ structure-only [0.0857, 0.0989], median 0.0963 (A7, the first S-IVB, lowest: 21852 lb dry vs fleet median ~25089); 'other' hardware ~1432–1873 lb; including 'other' hardware [0.0908, 0.1044], median 0.1021. 0.10 is inside (−2.01% vs median), between Centaur V ~0.08 and DCSS ~0.11. `extracted_data/r56_sp4029_sivb_stage_mass_key_numbers.csv`.

## Maintenance (2026-09-26)

Un-hosted: elvis2011, ieva2014, kim_2013, komurasaki_aquarius_ground_2018, krishnan_2010_h2o2_rp1_upper_stage, pietrobon_1999_h2o2_kero_shuttle_boosters, risha_2014_alice_jpp. Tiers: krishnan_2010_h2o2_rp1_upper_stage, spores_2013, borowski_2012 and whitley_martinez_2015_nro_staging_orbits are conference papers (T2). Venue, value and attribution fixes are folded into the text above. 44 rows for 20 hosted sources in `extracted_data/backfill_2026-09-26_key_numbers.csv`.

## R70 / R71 / R72 - Extraction (2026-09-27)

- R70: `r70_asakawa_aquarius_onorbit_2024.csv`, `r70_boddy_1980.csv`, `r70_borowski_2012.csv`, `r70_bowles_dawson_2004.csv`, `r70_boyce_aj10_oral_history.csv`, `r70_chai_merrill_pfrang_qu_aas19_226_landing_site_accessibility.csv`, `r70_cuffe_jacobs_1970.csv`, `r70_dra5_2009_human_exploration_of_mars.csv`, `r70_hepp_landis_kubiak_1991_mars_co2.csv`, `r70_hitt_2001.csv`, `r70_jpl_1968.csv`, `r70_jue_2003.csv`, `r70_linne_1996_co_ox_ignition.csv`, `r70_morren_curran_1991.csv`, `r70_morren_curran_1991_table2_arcjet_performance.csv`, `r70_nextc_protoflight_2021.csv`, `r70_nextc_protoflight_2021_table1_throttle_performance.csv`, `r70_qu_merrill_chai_aas19_225_hybrid_mars_e2e_optimization.csv`, `r70_robbins_1991.csv`, `r70_sanna_2024.csv`, `r70_shoemaker_helin_1978.csv`, `r70_sp4029_apollo_budget_appropriations.csv`, `r70_sp4029_apollo_by_the_numbers_vehicle_summary.csv`, `r70_sp4029_entry_and_key_facts.csv`, `r70_sp4029_ground_ignition_weights.csv`, `r70_sp4029_launch_vehicle_propellant_usage.csv`, `r70_sp4029_lm_ascent_propellant_status.csv`, `r70_sp4029_selected_mission_weights.csv`, `r70_spores_2013.csv`, `r70_ssme_rs25_adaptation_2015.csv`, `r70_thapa_2023.csv`, `r70_thiokol_sts33r_1990.csv`, `r70_woodcock_byers_2003.csv`, `r70_yim_2014.csv`. SP-4029 appropriations: the NASA-total row's years sum to 41,625,782 vs the printed 56,661,332 (kept as printed).
- R71 (un-hosted PDFs restored from git `5dd58d5`): `r71_kim_2013_key_numbers.csv`, `r71_kim_2013_table5_energomash_kerolox_vs_methalox.csv`, `r71_komurasaki_aquarius_ground_2018_key_numbers.csv`, `r71_krishnan_2010_key_numbers.csv`, `r71_krishnan_2010_table1_propellant_properties.csv`, `r71_krishnan_2010_table2_theoretical_performance.csv`, `r71_krishnan_2010_table3_sample_upper_stage_engines.csv`, `r71_krishnan_2010_table4_stage_performance.csv`, `r71_pietrobon_1999_key_numbers.csv`, `r71_pietrobon_1999_table2_engine_performance.csv`, `r71_pietrobon_1999_table3_shuttle_liftoff_masses.csv`, `r71_pietrobon_1999_table4_h2o2_properties.csv`, `r71_risha_2014_key_numbers.csv`, `r71_risha_2014_table4_composite_baselines.csv`, `r71_risha_2014_table7_alice_motor_performance.csv`, `r71_risha_2014_tables5_6_motor_tests.csv` (plus the elvis, ieva and kim files above).
- R72: `r72_kim_2013_table4_aerojet_methane_experience.csv`, `r72_risha_2014_tables1_3_nano_al_characterization.csv`, `r72_woodcock_byers_2003_table2_mission_payloads.csv`, `r72_yim_2014_table2_plume_heat_flux.csv` (plus the files named above).

## R74 - Upstream citations registered (+6)

`nasa_sp125_huzel_huang_design_liquid_rocket_engines` (ascent Δv), `curtis_orbital_mechanics_engineering_students`, `rafalskyi_2021_iodine_ep_in_orbit` (iodine row), `astronautix_encyclopedia_propellant_engine_pages`, `nasa_std_5019_fracture_control_spaceflight_hardware` (COPV factor).

## R76 / R82 - Low-thrust penalty and thrusting duration

| cell | value | upstream basis |
|---|---|---|
| spacecost `_LOW_THRUST_DV_PENALTY` (`propellants.csv` `dv_penalty_factor`, every electric row) | 1.5 x impulsive Δv | "1.5 is a mid-range figure"; no source |
| economicspace `calc.py` `ep_target_thrust_yr` | 3.0 yr | none |

R82 (three NTRS-hosted):

- **woodcock_dankanich_2006_sep_applications_near_earth**: lunar spiral "40% more than the chemical lunar orbit insertion" (~1.4x); "a unit of launch vehicle delta V was "worth" 70% more than a unit of SEP delta V" (1.7x); GEO "a 35 kWe SEP starting from a 400 x 10,000 orbit could deliver 3600 kg to GEO in about 130 days". 1.5 is bracketed.
- **sjauw_mcguire_freeh_2016_hat_emc_cargo_mars_sep**: Mars cargo from C3 = +2.0 km2/s2 to Vinf 5.2 km/s, "E-M trip= 975 days" (~89% of 3 yr).
- **johnson_castillo_rogez_dervan_mcnutt_2017_nea_scout**: "two year-long cruise".

No candidate. Dawn flight records remain unreachable (R148 below). `extracted_data/r82_low_thrust_dv_penalty_and_duration.csv`.

## R103 - STD-5019A and SP-125 (2026-10-02)

- `nasa_std_5019_fracture_control_spaceflight_hardware` hosted at NASA-STD-5019A w/Change 4 (2024-07-29): §7.2.2 covers fracture-critical COPVs and defers to ANSI/AIAA S-081-2000. The 392 kJ/kg figure is a material property; context only.
- `nasa_sp125_huzel_huang_design_liquid_rocket_engines` read (47.8 MB, too large to host): engine design only, no ascent or Δv content (for rc-060).

`extracted_data/r103_sp125_content_check.csv`.

Extracted data: `extracted_data/r103_std_5019a_copv_key_numbers.csv`.

## R115 - DRA 5.0 vs five more Mars rows (rc-070 to rc-074)

- 1-sol orbit → Earth 900 m/s vs DRA's constant TEI 1.563 km/s (p36): rc-070.
- TMI note 3.6-4.3 km/s vs the bars' 3.545-4.103: rc-071.
- Mars entry → surface 800 m/s vs DRA Table 4-3 descent 595 + 15 deorbit: rc-072.
- Low Mars orbit → Earth 2,100 (rc-073) and surface → low Mars orbit 4,100 (rc-074) cite DRA 5.0, which gives neither.

`extracted_data/r115_dra5_vs_spacecost_mars_rows.csv`.

## R120 - rafalskyi_2021_iodine_ep_in_orbit hosted (CC BY in file)

Nature 599:411-415, the NPT30-I2 flight behind the iodine row. Also verified live: `astronautix_encyclopedia_propellant_engine_pages` (use the letter-index paths, e.g. /m/mmh.html).

## R129 - Orion nuclear pulse (two hosted)

The `Nuclear pulse (Orion)` row (10,000 s, "Designed in full engineering detail by General Atomics 1958-1965") had no source.

- **general_dynamics_1964_nuclear_pulse_vehicle_study_ga4891** (GA-4891, NTRS 19760065935): "Technical studies on nuclear pulse propulsion were initiated in 1957 ... Early governmental support was awarded in 1958"; direct-launch vehicles of 4,000 tons at 4,000 to 6,000 sec; "a specific impulse between 10,000 and 20,000 sec is predicted for vehicles somewhat larger than the 20-m vehicle"; the Test Ban Treaty "precludes the final development and or operation".
- **schmidt_bonometti_morton_2000_nuclear_pulse_orion_and_beyond** (AIAA 2000-3856): external pusher-plate Isp limits "approximately 3.000 to 10,000 seconds"; NASA ended funding in December 1964; "approximately $11 million had been spent on Orion over nearly seven years".

10,000 s is a range endpoint, not a pin; the "meganewton thrust" clause is unread (GA-4891 Fig 2). `extracted_data/r129_orion_nuclear_pulse_key_numbers.csv`. Meanwhile economicspace@09814da applied rc-030, rc-050, rc-051, rc-052 and rc-057; rc-016 and rc-022 stayed open. Every other swept claim was already registered (`johnson_castillo_rogez_dervan_mcnutt_2017_nea_scout`, `pielke_byerly_2011_shuttle_programme_lifetime_cost`).

## R134 - Lunar descent re-pin verified

spacecost 0.9.0 re-pins `LLO → lunar surface (descent)` 1,870 → 2,050 m/s (mean of 6,813, 6,703, 6,698 ft/s) and adds `Lunar surface → LLO (ascent)` 1,850 m/s (6,066, 6,059, 6,076). All six match SP-4029 (A17 ascent prints 6,075.7). R35's discrepancy closes with no candidate. `extracted_data/r134_spacecost_v090_lunar_repin_verification.csv`.

## R148 - Dawn flight records (queue) (2026-10-10)

NTRS's Dawn IPS records are metadata-only and the EPAG handbook domains are NXDOMAIN. Registered `registered_not_pulled`: `brophy_2011_dawn_ips` (Space Sci Rev 163), `rayman_mase_2014_dawn_cruise_acta` (Acta 103), `garner_rayman_2013_jpc_cruise_yr1`, `garner_rayman_2015_jpc_orbit_ops`, `garner_rayman_2016_jpc_lamo`, `garner_rayman_2018_jpc_final_orb`. They need a library route (DOWNLOADS.md).

## R164 / R165 - Candidates (2026-10-14)

rc-111 (hydrazine: cite JPL 1968), rc-112 (HTP: cite Hitt 2001), rc-113 (arcjet: cite Morren & Curran), rc-114 (NTP: cite Borowski 2012), rc-116 (Orion: 1957-1965, 10,000 s as the upper bound), rc-117 (CO/LOX: cite Hepp and Linne), rc-118 (water resistojet: cite AQUARIUS), rc-138 (cite the 975-day SEP cargo study for `ep_target_thrust_yr`), rc-155 (MMH/NTO 336 s above the measured 309-321), rc-156 (Aerozine-50 to 314.5 s), rc-157 (UDMH/NTO family anchor), rc-158 (kerolox: RD-191 337 s), rc-159 (hydrolox: Jue 2003 and `baumeister_2015_rl10_atlas_to_shuttle_centaur`: RL10A-3-3A 444.4 s), rc-160 (methalox: Kim 2013, `ukai_2019_eucass_jaxa_ihi_lox_methane_full_expander_component_tests`), rc-161 (green monoprop: Spores 2013), rc-162 (solar thermal: 680 s measured, 800-811 s design), rc-163 (xenon: NEXT-C envelope; Hall lower), rc-164 (lunar surface → LEO by flown parts, ~5,930-6,120 m/s). Texts in `revision_candidates.csv` (open) and `revision_candidates_closed.csv`.

## R189 - Thruster mass per newton

The EP sizing columns (`thruster_kg_per_n`, `thrust_scaling`, 16 devices) had no coverage beyond the NEXT-C files cited by rc-102 and rc-104.

- Xenon 54 kg/N: at NEXT-C's 235 mN, a ~12.7 kg head; consistent.
- PPT 5000 kg/N: **zalawski_benson_smernan_hoskins_2002_eo1_ppt_on_orbit_testing** [T2, hosted]: EO-1 PPT 4.95 kg at 860 µN mean thrust gives approximately 5756 kg/N for the complete unit. The rendered table gives µN·s per pulse. See R1062 and `extracted_data/r189_eo1_ppt_kg_per_newton_key_numbers.csv`.
- FEEP, MPD, electrospray and exotic rows: no measurements found; their notes name no source.

No candidate.

## R190 - Non-thruster propellant columns (no candidate)

All 41 rows of `isp_vac_s`, `density_kg_per_L`, `ref_cost_usd_per_kg`, `boiloff_pct_per_day`: Xenon 3000 s mid NEXT-C envelope; argon 0.3 kg/L supercritical at 18 MPa (PM/RT ~0.29), krypton 0.55 at 16-17 MPa, xenon 2.0 needs cold near-critical storage (Tc 165 K), iodine 4.93; krypton $794 is the centre of the rc-059 band ($300-$2,100); hydrazine 75 and green monoprop 500 have no price series. The ssoBFT item is closed by R42.

## R192 - The two dead un-hosted file references re-pointed (hygiene)

- After the 2026-10-18 re-clone, `validate.py` failed both `<sha>:<path>` refs in `access_status`
  (`krishnan_2010_h2o2_rp1_upper_stage`, `pietrobon_1999_h2o2_kero_shuttle_boosters`) at commit
  5dd58d5: the object survives only in the pre-re-clone copy and is not in origin's history.
- Re-pointed to 89b6f5f, whose tree (e46be5a3da568b365e262e470dea7cc2535f47b6) is IDENTICAL to
  the orphan's: same maintenance commit survived a history rewrite under a new id. `git show`
  at that state returns exactly what each cell records - krishnan 268,620 B sha256 0641a5e9...,
  pietrobon 89,348 B sha256 31e72bb5... - so the refs now resolve in every fresh clone.
- The bare prose mentions "restored from git 5dd58d5" (the R71 re-extraction anchor) are left as
  history: they record what was fetched at the time and are not checked references.

No source changed; this round's candidate is rc-172, recorded in `02_composition_value/FINDINGS.md`.

## R197 - MODEL.md tank-fraction list audited against live pinned rows; rc-175 opened (2026-10-19)

The economicspace model reference documents eight propellant-tank fractions as a fraction of contained propellant mass. That is exactly the ratio the runtime computes (`tank_kg_per_L / density_kg_per_L`, worked_calculation.py line 2409; master.py line 8523 reads the row fields verbatim), so each entry must equal the pinned spacecost v0.12.0 row division. Recomputed all eight live: iodine 0.23, xenon 1.91, APCP solid motor 6.94, hydrolox 9.73, krypton 12.52, cold gas GN2 45.92, bare LH2 (nuclear-thermal row) 52.97 - all seven round to the documented figures; **kerolox is the exception: live rows give 0.027326 / 1.0153 = 2.69 percent while MODEL.md says "xenon 1.9%, kerolox 2.5%"** (quote unique in the file at time of writing; not repeated in README or CITATIONS). Provenance: spacecost propellants.py _STORAGE_CLASS_TANK_MULT comment for mild_cryogen reads 'LOX at 1.141 kg/L -> 2.5%' - the pure-LOX class fraction (0.02875 / 1.141 = 2.52) - and base plus all multipliers are identical between economicspace@260d536, which wrote the sentence on 2026-08-08, and v0.12.0; a class anchor was mislabelled as the blend figure from day one rather than drifting later. Opened **rc-175** (value): change to 2.7 percent or state both figures with their semantics. Documentation-only impact - model output already correct - but it breaks the invariant that MODEL.md can be read as an oracle for what verification_sheet.py prints, understating kerolox tankage by about 0.19 percentage points per kilogram of propellant (+7.6 percent relative) for a reader working from prose.

Same sweep, two consistency results recorded without RCs: (a) the GCAT claim "613 active geostationary satellites (McDowell's GCAT, Jan 2026; 550 until mineral_value 1.13.0)" agrees with registered source mc_dowell_2025_space_activities_gcat - rc-057 was applied upstream and the model re-pinned exactly as the registry predicted; (b) MODEL.md quotes Mars entry survival derivations "MSL landed 899 kg of a 3,153 kg entry mass" and "Perseverance 1,026 of 3,369" - internally consistent with the documented fractions (28.5 percent / 30.5 percent) but spacecost stores only the flat MARS_LANDED_MASS_FRACTION = 0.3; no registered GR source carries institutional entry masses for either mission, so no candidate can be opened on them yet - if a future pull lands JPL mission factsheets with entry masses, re-check this line first (899 kg landed matches r139_edl_mass_budget_key_numbers.csv).

## R203 - rc-177: the GEO coplanar-burn context figure contradicts exact two-body arithmetic and upstream's own docs (2026-10-19)

While sweeping economicspace MODEL.md delivery-table claims against the pinned spacecost v0.12.0 delta-v table, one prose-vs-code seam opened onto a three-way contradiction on the same manoeuvre:

- **Exact two-body** at the geometry upstream itself prints (mu = 398600.4418 km^3/s^2; r_p = 6578 km — fixed by the table's own perigee-burn note, which prints v_LEO 7.784 and v_p(GTO) 10.239, values that only hold for R_E = 6378 + 200; r_a = 42,164 km): GTO apogee speed **1597.4 m/s**, GEO circular **3074.67 m/s**, coplanar circularisation **1477.29 -> "1,477"**, combined burn at 28.5 deg **1836.50** (row value 1,836 is within rounding either way), inclination cost **359.21 -> "359"**.
- **economicspace MODEL.md L191**: "Those are two different numbers for the same manoeuvre, 1,730 and 1,836 m/s against 1,477 coplanar, and the model keeps them apart on purpose." (sentence joined across its line wrap) — matches exact math. The Module 4 docstring (master.py at d77f1ce) agrees: "Coplanar the same burn would be 1.477, so the inclination is worth 253 m/s on arrival and 359 on launch."
- **The consumed constant** `_GEO_COPLANAR_GTO_BURN_M_S = 1_478.0` (master.py L988; duplicated verbatim at modules/mineral_value.py L502) prints "Coplanar that burn would be 1,478, so 358 m/s of this price is the latitude of the launch site" — off by one against both docs and the exact value.
- **spacecost delta_v_segments.csv** GTO->GEO note carries the same pair: "Coplanar it would be 1,478; the 358 m/s difference is what an equatorial launch site is worth" (count==1).

The constant's own comment marks these figures as comparisons and context rather than terms in the price, and `plane_change` feeds only note strings — no pricing chain moves. But three sites print a coplanar figure that does not reproduce under upstream's stated geometry, contradicting MODEL.md and Module 4 within economicspace itself. rc-177 proposes setting it to 1_477 (or deriving from constants) and restating the spacecost note so its coplanar figure reads 1,477 and its equatorial-site difference figure reads 359.

Boundary case recorded for completeness: Module 4's arrival-plane-change figure of 253 m/s recomputes to ~252 from unrounded inputs (arrival combined burn at 23.44 deg = 1729.2; minus coplanar 1477.3) — the same rounded-intermediate family; deliberately not part of the proposal.

Source: curtis_orbital_mechanics_engineering_students (T4, d03), the textbook spacecost's own delta_v_segments header cites for ascent-line values and covering Hohmann transfers with inclined plane change by law of cosines.

## R205 - Sutton & Biblarz registered as RELATIONS-register context (2026-10-19)

economicspace CITATIONS.md section 4 names Sutton and Biblarz (Rocket Propulsion Elements, 9th ed., Wiley 2017) for the rocket equation, exhaust velocity, thrust and jet power relations that campaign/verification_sheet.py prints in its RELATIONS register. No registry row carried it; registered this round as sutton_biblarz_2017_rocket_propulsion_elements_ninth_edition [T4; registered_not_pulled], textbook class alongside curtis_orbital_mechanics_engineering_students (d03) and vallado_fundamentals_astrodynamics_applications (d13). Context-only: no cell pins a figure to it.

## R206 - drift audit of economicspace #150-#153 and provenance correction (2026-10-19)

economicspace moved d77f1ce -> **36bc858** (four commits: verification-worksheet backing part "Backing, row by row", layout fixes, retired-$50-ISRU-rate naming, text pass; no engine or reference-table changes). Audit results:
- The new CITATIONS.md section "Textbook relations the verification worksheet cites" names exactly three works - Sutton & Biblarz 2017 (registered R205), Vallado 4th ed. 2013 (row updated this round, see d13 FINDINGS) and Fowler & Chillemi 1992 in Tedesco et al., PL-TR-92-2049 (hosted since R70). No new registration needed; the inline "(SpaceNews 2024)" and "per Reuters analyst consensus" attributions surfaced by their source-splitter audit are already registered (`spacenews_launch_reporting_2024_2026`, `reuters_2026_gold_analyst_consensus`).
- **Provenance correction (this round):** the R205 Sutton row pinned CITATIONS.md section 4 to @d77f1ce, but both that section and the RELATIONS register of verification_sheet.py arrived with #153 at 36bc858 - `git show d77f1ce:CITATIONS.md` has no Sutton line and its verification_sheet.py contains zero RELATIONS tokens. The sweep had read the parallel session's dirty working tree while HEAD was still d77f1ce. access_status now carries the dated correct pin; registration itself stands unchanged (the source is genuinely cited upstream at HEAD).
- Money-Mass-ematics: their versions.md records that the frozen spacecost 0.5.0 table cited "NASA Money-Mass-ematics 2023" for beneficiation energy and the installed release withdrew it - verified genuine (`spacecost a4cb4fc` "Cut 0.5.1: withdraw two dead citations"). GR never registered or cited it (zero hits in sources.csv); the current beneficiation cell self-declares as an unsourced engineering estimate and its anchor space is already claimed by open rc-097 (doe_2007 mining-energy bandwidth) - no candidate from this seam.
- Open candidates unaffected: MODEL.md tank-fraction text (rc-175), README "~1.2 GB" line (rc-176, root README untouched by the drift; campaign/README.md gained only feature prose) and the GEO coplanar strings (rc-177) all still read as recorded.

**Delta-v backing seam closed (Round 221, do not re-derive):** economicspace campaign/verification_sheet.py DERIVATION_ROWS maps four worked_calculation constants to spacecost delta_v_segments rows and its self-test enforces equality at metre-per-second tolerance. Hand-verified against spacecost@29a7ced: TLI to NRHO insertion 450 = DV_NRHO; NRHO to low lunar orbit 730 plus LLO to lunar surface descent 2,050 = DV_NRHO_TO_LUNAR_SURFACE (constant written as the expression `0.730 + 2.050` — evaluate right-hand sides arithmetically); Mars entry to surface retropropulsion 800 = DV_MARS_RETROPROP; NEA to LEO delivery aerobraked 100 = DV_AEROBRAKE_TRIM. MIL-HDBK-189C (reliability growth) is registered in this repo and cited upstream for its row. Skip until a pin moves or the register gains entries.

**NEA delta-v anchors are dated by design; skip any live-NHATS staleness chase (Round 229):** at spacecost `29a7ced` the LEO-to-NEA rows of delta_v_segments.csv (easy 4500, average 6500, hard 8500 m/s) each carry catalog_date 2026-09-23 and name their sources in-row (Elvis et al. 2011 arXiv:1105.4152 for the ultra-low class ~65 of 6699; Benner compilation peak 6.65 km/s for average). Because the reference population is stamped, drift in the live NHATS service does not stale these rows and no update candidate applies unless upstream re-pulls without re-dating.

## R234 - three identifiers corrected from the page images; 36 spacecost candidates applied (2026-10-21)

The spacecost releases 0.12.1-0.12.4 (merged to main at `7b40d5b`) applied 36 candidates; their rows in `revision_candidates_closed.csv` record what landed. Re-reading the sources before the upstream edits found three identifiers in this domain's registry rows wrong. Each was read from a rendered page image, because the text layer is what misled:

- **bowles_dawson_2004** is NASA **SP-2004-4230** (title page, p2; cataloging data "NASA-SP-2004-4230", p3), by Dawson & Bowles. The registry, INDEX and rc-170 had SP-4176. The hosted file is renamed to match; bytes unchanged.
- **jpl_1968** is JPL **Technical Report 32-1227**, "The Status of Monopropellant Hydrazine Technology", by T. W. Price and D. D. Evans (cover; page iii footer "JPL TECHNICAL REPORT 32-1227"). The cover's text layer reads 32-7227, which the registry, INDEX and rc-111 carried. The hosted file is renamed; bytes unchanged.
- **boddy_1980** is **AFRPL-TR-79-79** (p1 footnote: "Contract F04611-79-C-0007, Final Report, AFRPL-TR-79-79"). The text layer gives 79-7g.

Corrections to candidate proposals, each recorded in its row: rc-101 (Hoffman's ~62 W/kg is array-level, not the system halving), rc-104 (the PPE is "60-kilowatt power generation", IG-21-004 p11), rc-105 (IG-23-010 Table 2 gives $223k-263k per mission watt; no GAO figure or 110 We conversion), rc-159 (the delivery chains fly a typed 465 s, not the RL10's 444 s) and rc-182 ($68,800/kg is not in IG-18-016; p27 gives $63,200 CRS-1 and $71,800 projected CRS-2).

## R283 - rafalskyi_2021_iodine_ep_in_orbit - cost comparison extracted (rc-226 trail) (2026-10-27)

The hosted Methods section carries a propellant cost comparison: total iodine propellant cost approximately US$60 at 99.5% purity, xenon US$1,275 for the same mass, iodine-related hardware below US$200 against xenon hardware about 100 times higher, qualification just under US$4,000 versus about US$9,000 (spans in r283_rafalskyi_propellant_cost_key_numbers.csv). No propellant load mass is printed anywhere in the article body or Methods; the system total mass including propellant is 1.2 kg. The figures are therefore totals of unknown quantity - usable for relative statements only. See d14 FINDINGS and rc-226 for the spacecost-side defect.

## R285 - delta_v_segments.csv notes-to-CITATIONS sweep (spacecost@860bef9) (2026-10-28)

Swept all 34 rows against the self-citation contract. One seam opened as rc-228: row LEO to GTO stores 2,440 m/s attributed to a nonexistent handbook; bisection on two-body perigee burn (mu=398600.4418, R_E=6378) reproduces 2,440 exactly at parking altitude 250.4 km and gives 2,455 at the table-wide 200-km convention - an undocumented orbit-convention difference against the perigee-burn row whose printed constants (v_p(GTO) 10.239 minus v_LEO 7.784) give 2,455; delivery.py consumes only that derived row.
Closure without RC: rows naming Curtis / Taylor et al. 2018 / Elvis et al. 2011 (Benner compilation reaches via Elvis per R209) / DRA 5.0 Fig 4-2 and Table 4-3 / Orloff SP-4029 lunar phase tables / Whitley & Martinez 2016 / Lyons JPL and Long et al. 2007 all resolve to CITATIONS.md section 3 entries with registry rows; composites (NRHO depot, GEO depot, Mars 1-sol depot) are arithmetic on own rows; the two-body rows state their derivation explicitly including honest DRA departures; self-declared estimates follow R282 documented-by-design.
Recorded for a future round: row LEO to hard NEA stores 8,500 m/s with no document named - an upper-decile class figure where the registered hosted ssoBFT table (already cited by the average-NEA note for its 8.88 km/s median) could supply a recomputed decile value; row Asteroid station-keeping cites an OSIRIS-REx budget with no document.

## R287 - hard-NEA upper-decile label contradicted by the cited distribution (2026-10-28)

The row LEO -> hard NEA at spacecost@860bef9 stores a single-point value of 8500 m/s whose payload_note reads, verbatim and count==1 in the committed blob: "Upper-decile NEA (inclined or eccentric); approaches MBA territory." No document is named for either figure - uncited under the self-citation contract standing rule (R282). The only quantitative accessibility distribution in the corpus is ssoBFT, registered and hosted as berthier_2023_ssodnet; the R42 extraction in this domain (r42_sso_bft_delta_v_key_numbers.csv) records NEA perihelion q<1.3 au population n=42,379 with median delta_v 8.877 km/s (p05 5.539, p95 18.334), and MBA p05 = 8.492 km/s. Membership of an upper decile requires a value at or above the 90th percentile, which necessarily exceeds the median - so under the very distribution the sibling LEO -> average NEA row cites verbatim (puts the NEA median at 8.88 km/s), labeling 8,500 m/s as upper-decile is contradicted: it sits below the NEA median. The stored figure instead coincides with MBA p05 to rounding, which is exactly what the second clause of the note describes - an MBA accessibility boundary wearing an NEA decile label.

The exact NEA p90 needed for a re-anchor value was not read: ssoBFT is served only from ssp.imcce.fr, which was unavailable on 2026-10-28. No new source rows were required: berthier_2023_ssodnet is already registered hosted, and the R42 extraction carries the statistics used here.

rc-230: restate the payload_note to what ssoBFT supports, or raise the value toward the recomputed NEA 90th percentile. Text in `revision_candidates.csv`.

## R288 - Asteroid station-keeping row cites a document class that does not exist in the record (2026-10-28)

The row Asteroid station-keeping at spacecost@860bef9 stores dv_m_per_s = 200 with duration_yr = 0.5, and its note reads verbatim and count==1 in the committed blob: "Proximity ops, sample retrieval — OSIRIS-REx station-keeping budget." No document is named - uncited under the self-citation contract standing rule (R282). The attribution was then tested against the institutional record. NTRS full-corpus searches for Bennu station keeping and for OSIRIS-REx delta-V requirements both return zero records (probed 2026-10-28); the twenty-three proximity-operations hits are navigation-performance papers, none of which publishes a station-keeping budget figure. A live sweep of CITATIONS.md confirms no entry covers the leg: OSIRIS-REx appears only for mission cost (PEBD) and Bennu physical properties (Lauretta et al. 2019), while station hits are ISS berthing and geostationary-eclipse context.

The nearest institutional document to what the note gestures at is Antreasian et al., OSIRIS-REx Proximity Operations and Navigation Performance at (101955) Bennu (NTRS 20210025471, conference paper, PUBLIC_USE_PERMITTED), now registered as a witness read via the NTRS machine-extracted fulltext endpoint. It reports momentum-desaturation imparted delta-V that "could be around 0.5 mm/sec" at the three-day cadence and states that from start of Orbital A onward the imparted values remain small - maintenance-class delta-V near Bennu is institutionally recorded per event in millimetres per second, with no published aggregate budget line for station-keeping anywhere in the corpus. That neither confirms nor refutes 200 m/s outright; it shows the cited artifact does not exist.

rc-231 [citation] proposes naming a real document or restating the note as self-declared engineering estimate per documented-by-design convention (the six storage_systems ESTIMATE rows precedent). No value change forced. The duration_yr = 0.5 cell is scenario-parameter material, not an attribution claim - left untouched.

Extracted data: `extracted_data/r288_osirisrex_proxops_dv_key_numbers.csv`.

## R349 - Dawn mission scope and the NSTAR/NEXT distinction (2026-11-03)

`brophy_2011_dawn_ips` publisher abstract (Space Science Reviews 163,
p251) gives a mission IPS budget of nearly 11 km/s and 1.2e7 N s total
impulse, excluding the Mars gravity assist. `garner_rayman_2013_jpc_cruise_yr1`
author abstract (NTRS 20150008021) reports approximately 31,000 operating
hours, 300 kg xenon and 8.3 km/s accumulated through the first year of
cruise to Ceres, with approximately 11 km/s the whole-mission plan.
Neither full article was read; their full-paper requests remain queued.

`nextc_ppu_2020` p1 and Table 2 p4 distinguish Dawn NSTAR from its NEXT
successor. This corrects the NEXT-as-flown description in this registry's
brophy_2011_dawn_ips row and INDEX. At spacecost
860bef9902aa67fec705875cd52fdb8e6def159f, propellants.py L851-868 separately
backs 3,000 s xenon Isp with `nextc_protoflight_2021` and a Hall comparison;
the Dawn distinction is not misidentified there. The 1.5 low-thrust penalty
at L37-54 is a heuristic; the abstract's aggregate mission figures have no
like-for-like impulsive baseline from which to calibrate that ratio.

Verdict: registry classification/scope correction and bounded abstract
extraction; no new upstream value candidate follows from these figures.
`extracted_data/r349_dawn_nstar_mission_scope.csv`.

## R354 - Point-target transfers need a surface-escape validity bound (2026-11-03)

`economicspace_target_surface_escape_record_2026` reads economicspace
54e30b0ae82be71c987f08feb95630502b7f54f0 and spacecost
860bef9902aa67fec705875cd52fdb8e6def159f. calc.py L2817-2835 matches
heliocentric velocity at the target and reverses that burn for departure.
L3314-3334 passes a/e/i alone and retains a 300 m/s return floor.
MODEL.md L22-34 places mining between rendezvous and return. The source
environment row for Ceres explicitly notes "leaving costs real propellant"
(environments.py L353-354); its adopted mass, radius and spin are
9.3835e20 kg, 469,730 m and 9.074 h. Its escape helper (L116-123) uses
sqrt(2GM/R) and warns that rotation changes departure cost.

Twenty-two constructed raw, direct-entry earth_surface fixtures run the
original full evaluate_asteroid twice each: 44 consumers using current
reference-only Stage 2, source vehicle/chemical-propellant pairs and the
original geometry/architecture functions. N=1; refinery, ISRU, boil-off and
launch windows are off. The physical-scale comparison transports the source
Ceres mass/radius/spin to explicitly synthetic near-Earth circular coplanar
orbits and hypothetical magnetite composition. It is not an actual Ceres
mission or an observed catalogue body.

For a=1.01 AU, e=i=0 at that physical scale, escape speed is
516.3879981392188 m/s. Even maximal prograde equatorial rotation supplies
only 90.34973655932295 m/s. Granting the entire 300 m/s return budget
instantaneously at the surface, with no gravity/steering loss or later-burn
reserve, gives at most 390.34973655932293 m/s and specific energy
-57,141.82389514848 J/kg. At least 426.03826157989585 m/s impulse is
needed merely to reach zero two-body energy under that favorable rotation.
The settled source fuel/dry/cargo/TPS/tank book independently reconstructs
300.00000000000006 m/s by the rocket equation. Nevertheless, the source
returns 7,866.696505173187 kg cargo, 1,036.2367272123474 kg return fuel,
17,400 kg launch and 2,011,640,770.4501808 USD total cost.

Fourteen accepted books fail this optimistic spherical two-body
surface-launch condition. The failures persist across orbital, size,
density, spin, vehicle, propellant and rig sensitivities. Seven returned
cases are not detected by the weak energy bound; that does not establish
their trajectory feasibility. One farther case is an original solver
refusal. All returned source books pass current mass/resource/throughput/
time/return-volume checks and are unprofitable. Original repeated books and
observers match native types/values/float.hex fingerprints; independent
50-digit Decimal energy agrees. No numerical repair is performed.

Verdict: `rc-289`, close local surface departure/material lifting or state
and enforce the point-target approximation's regime. An orbiting/hovering
capsule requires a material-transfer architecture; the observed surface
failure assumes no unmodelled external launch assistance. Rotation/site and
required excess velocity matter, so a blanket additive escape-speed term
is not established. This is not an n-body trajectory, a corrected optimum,
an actual Ceres result, or a population/ranking measurement. Twenty-four
runtime/method blobs match pinned metadata; four live main comparisons are
identical. `extracted_data/r354_target_surface_escape.csv` retains full
inputs/books, energy observers and the reproduction harness.

## R464 — Current surface-escape necessary-condition gate

At economicspace main commit `0c9e1bb49fe5d6c48b76e94c7bc135ca70d91939`, `CalcConfig.gate_surface_escape` defaults to `False` (modules/calc.py:721), and the module consumer constructs `CONFIG = CalcConfig()` without an override (line 1468). When enabled, `surface_escape_shortfall_m_s` computes spherical escape speed from `estimated_mass_kg` and mean radius (`diameter_km`), subtracts equatorial rotation from the measured period (or the configured default when missing), and returns zero when mass or diameter is unavailable (lines 2362-2386). `_asteroid_dv_options` then retains only offers with `dv_ret_m_s >= shortfall` (lines 3504-3506). The code comment calls this a necessary test and says passing is not a surface-launch design. The option can screen offers that fail this lower bound, but it does not add a local departure/arrival trajectory, site/vector geometry, gravity/steering losses, hover/orbit transfer, or reserve for later burns. It is default-off, so `rc-289` remains open for the default path and complete transport architecture. Extracted: `extracted_data/r464_current_surface_escape_gate.csv`.

## R488 — NHATS trajectory time varies with the ΔV objective (2026-11-09)

The existing registry source `jpl_nhats_nea_dv_oracle` links the NASA/JPL NHATS API, which reports separate minimum-ΔV and minimum-duration trajectories for 2000 SG344. Its object record, computed 2021-04-19, gives the minimum-ΔV solution as 3.549 km/s over 370 days and the minimum-duration solution as 11.402 km/s over 34 days; both include an 8-day stay. NHATS documentation defines total duration as outbound flight, stay and inbound flight, and its total ΔV as a round-trip mission quantity.

The economicspace `asteroid_mission_duration_yr` function instead applies a fixed 0.00023 years per m/s separately to outbound and return ΔV, with a 0.5-year floor on each leg; its calibration comment lists four duration anchors whose `duration_yr` cells have no cited source. The NHATS pair confirms that time depends on the selected trajectory objective and launch opportunity, but it is one historical human-mission example with a different ΔV boundary. It cannot directly replace the model’s one-way proxy. `rc-354` asks for a documented trajectory basis or explicit scenario-prior treatment, and for duration-dependent boiloff and schedule effects to use a consistent mission clock; no coefficient or anchor is replaced. Extracted: `extracted_data/r488_nhats_delta_v_duration_trade.csv`.

R490 — The current economicspace `modules/calc.py` sets `R_LEO_KM = 6_378.14 + 200.0`, the same radius used by the verification worksheet’s `r_LEO` input. IERS Conventions (2010), Table 1.1, gives “6378136.6 m” as Earth’s equatorial radius; NASA’s SLS capability table defines LEO as a “typical 200 km circular orbit at 28.5 degrees inclination.” The Earth-radius value rounds to 6,378.14 km, and the NASA definition supports the 200 km reference-orbit component. The citations establish a stated LEO scenario, not a uniquely required orbit for every mission. `rc-356` records the missing in-code attribution; no value change inferred. Extracted: `extracted_data/r490_leo_radius_provenance.csv`.

R491 — The current spacecost `reference/delta_v_segments.csv` row `LEO → cislunar NRHO depot` stores 3,600 m/s and describes it only as “TLI + NRHO insertion.” NASA-CR-195527, printed p. 3, §2.3.1 and Table 2.1, gives a 3,140 m/s TLI burn from a 185 km, 33° parking orbit for a four-day lunar transfer. Benson, Asher & Reese (2025), slide 5, give 400–450 m/s “from TLI to NRHO” for fast Gateway transfers. Adding these values gives 3,540–3,590 m/s, near the stored rounded point, but the studies use different trajectory and mission assumptions. They provide component context, not a trajectory-matched replacement or precision validation of the current ±2% band. `rc-357` records the missing component provenance and scope; retain the value pending a matched transfer basis. Extracted: `extracted_data/r491_cislunar_nrho_transfer_dv_components.csv`.

## R495 - Low-thrust delta-v penalty source basis

- **woodcock_2000_in_space_transportation_propulsion_architecture_assessment** (printed p. 7, §5.2.5, Fig. 5.2-8): NASA reports high-thrust Earth-orbit escape at “about 3.2 km/sec” and typical low-thrust numerical results “between 5 and 6 km/sec”; the immediately stated infinite-low-thrust limit is about 7.5 km/sec. The typical Earth-escape ratio is 1.56–1.88. Current `spacecost` applies `dv_penalty_factor=1.5` across electric propellants; the economicspace verification worksheet marks the Krypton (Hall) penalty input as needing backing. These Earth-escape results support the scale only and do not establish a single multiplier for heliocentric or other mission legs. rc-361 records the source and scope gap. `extracted_data/r495_nasa_low_thrust_escape_dv_comparison.csv`.

## R497 — Starlink krypton-use attribution (2026-11-09)

- **spacex_2023_starlink_progress_report_thruster_propellants**: SpaceX states “On the first generation, the satellites used krypton gas” and that second-generation satellites switched “to argon gas” (Technology → Thrusters, printed p. 48). The next sentence reports 2.4× thrust and a 1.5× specific-impulse increase for the second-generation engine. This directly supports first-generation use and the later gas switch; it does not state that every v1.0 thruster used krypton, explain the switch as a xenon supply constraint, or give absolute Isp, efficiency, or specific-mass values. Extracted: extracted_data/r497_spacex_starlink_thruster_propellants.csv.

## R498 — Krypton Hall device-performance comparators (2026-11-09)

- **nasa_s3vi_2026_small_spacecraft_inspace_propulsion**: NASA’s current Small Spacecraft Systems Virtual Institute chapter lists Astra ASE Krypton at 18 mN, 1,300 s, 1.0 kg; ExoTerra Halo Krypton at 12 mN, 900 s, 0.83 kg; and Halo12 Krypton at 55 mN, 1,575 s, 3.4 kg (Table 4-10). Derived listed mass/thrust is 55.6, 69.2 and 61.8 kg/N, respectively. The upstream generic Krypton (Hall) row uses 2,000 s, 0.45 efficiency and 35 kg/N; the published small-spacecraft comparators place 2,000 s above the listed Kr points and 35 kg/N below the listed mass/thrust values. NASA limits Table 4-1’s Hall range (200–1,920 s) to small-spacecraft devices and says the chapter primarily compiles manufacturer data, which should not be assumed independently verified. These are class/scale comparators, not like-for-like asteroid mission replacements; the chapter gives no numeric efficiency for these Kr devices. Extracted: extracted_data/r498_nasa_kr_hall_thruster_comparators.csv.

## R506 — Proximity-operations duration comparator for the stay floor (2026-11-09)

At economicspace `modules/calc.py` `MiningConfig.station_keeping_floor_yr` is 0.25 years; the comment includes approach, characterization, proximity operations and departure phasing, but names no source. Antreasian et al. report that OSIRIS-REx close-proximity operations at Bennu began in December 2018 and ended in May 2021; the abstract describes “over 2 years” of navigation refinement (NASA NTRS 20210025471, abstract and §I, p. 1). The paper describes navigation, site-selection and sample-acquisition campaigns (Figure 1 and §I, p. 1). This sample-return mission is a duration comparator, not a mining stay and not evidence for a universal quarter-year minimum. `rc-372` records the scope gap; no numeric change is inferred. Extracted: `extracted_data/r506_osiris_rex_proximity_operations_duration.csv`.

## R511 — Mars surface-to-orbit ascent Δv comparator (2026-11-09)

- **lewis_etal_2020_mars_ascent_vehicle_synergy** (NTRS 20205007701; NASA Langley, ASCEND 2020): Table 2 p. 3 reports 3,950 m/s from Mars surface to LMO. Table 1 p. 3 defines LMO as 100 × 100 km at 30° inclination. The paper says the value is for a two-stage vehicle, rounded to 50 m/s, and includes main-propulsion burns without reserves or residuals.
- Current spacecost reference/delta_v_segments.csv still has 4,100 m/s for “Mars surface → low Mars orbit”; its note calls the value an unsourced estimate including gravity and drag losses. The source is a bounded configuration comparator, 150 m/s below the stored value; it does not establish a universal replacement. **rc-377** remains open.
- Extracted: extracted_data/r511_mars_ascent_delta_v.csv.

Backings: spacecost `reference/delta_v_segments.csv`, `reference/propellants.csv` (Isp, density, cost, EP sizing columns), `delivery.py` stage-mass fractions; spacemission `spacemission/settings.py` `ep_target_thrust_yr`.

## R512 — Water resistojet specific-impulse range (2026-11-10)

- **morren_1992_nasa_tm_105877_water_resistojet** (NASA TM-105877; AIAA 92-3533): the abstract (p. 1) reports a maximum measured 234 s for a water-vaporizer / engineering-model resistojet assembly at 6.8 MJ/kg combined specific power. Table II (p. 10) identifies 234 s in its final specific-impulse test point, with 1,043 W total power and 6.86 MJ/kg total specific power.
- Current spacecost reference/propellants.csv gives the water electrothermal/resistojet row a 150–220 s estimated range and 190 s center for higher-power designs. The lab measurement is 14 s above the range ceiling; it was a narrow test of an engineering model, not a flight result. **rc-378** records the range-bound question without proposing a new center value.
- Extracted: extracted_data/r512_morren_water_resistojet_isp.csv.

## R521 — Uncited asteroid-transfer ΔV floors (2026-11-10)

The current economicspace `modules/calc.py` `asteroid_dv_options_km_s` path floors the outbound transfer estimate at 3,000 m/s and the selected return-leg estimate at 300 m/s before applying the configured 20,000 m/s ceiling. The economicspace verification sheet marks both constants as needing backing; the current code comment gives no source or physical interpretation for them.

The registered source `jpl_nhats_nea_dv_oracle` reports NASA/JPL NHATS results for complete human round-trip missions. Its 2000 SG344 record gives a minimum-ΔV total of 3.549 km/s over 370 days (including an 8-day stay). The API labels this a total mission quantity and its trajectory records separate Earth departure, asteroid arrival/departure and Earth return terms; it does not establish either of economicspace’s universal per-leg floors. This is context for the missing attribution, not a trajectory-matched basis for either value. The return floor’s surface-launch limitation is separately covered by `rc-289`. `rc-387` records the citation gap; no value change is inferred. Extracted: `extracted_data/r521_economicspace_delta_v_floor_comparator.csv`.

## R542 — Mars ascent Δv additional configuration comparator (2026-11-10)

- **palaszewski_2022_mars_landing_ascent_delta_v** (NASA NTRS 20210026187; Bryan Palaszewski, *Mars Research*, IntechOpen): §2.5 Table 3 gives 4,200 m/s for ascent from the Martian surface to a 100 km circular low Mars orbit and states a 20% gravity-loss allowance; §3.0 repeats the 4,200 m/s ascent value. Table 3 separately gives 244.8 m/s for transfer to 500 km circular orbit, 4,444.8 m/s combined.
- The current spacecost row remains 4,100 m/s and is described as an unsourced estimate including gravity and drag losses. The new LMO-only case is 100 m/s (2.4%) higher; it supports the scale of the estimate but is a human Mars landing vehicle case, not a generic mission requirement. Combined with the already registered 3,950 m/s Lewis et al. two-stage 100 × 100 km / 30° case, the comparisons bracket 4,100 m/s but do not establish a universal replacement. **rc-377** remains open.
- Extracted: extracted_data/r542_palaszewski_mars_ascent_dv.csv.

## R546 — Total mission-duration cutoff comparator

Cohen et al.’s NASA RAP Phase I report requires a spacecraft “capable of operating for mission durations lasting between one and five years” (§5.1, report p. 65); it does not specify the asteroid stay or a maximum feasible mining mission. The NASA/JPL NHATS crewed-NEA filter uses a 450-day round-trip search constraint, a different mission class. At economicspace main `db863923f7793676e9a78583b97462ddd614f29e`, `CalcConfig.max_mission_duration_yr` remains 25.0; its comment gives no basis for the 25-year cutoff. Neither comparator establishes a universal limit. **rc-412** records the citation and scope gap; no value change is inferred. Existing extracts: `19_asteroid_excavation_beneficiation/extracted_data/r505_rap_mission_duration_requirement.csv`; `03_dv_propulsion/extracted_data/r488_nhats_delta_v_duration_trade.csv`.

## R562 — economicspace citation comments applied to four propulsion/duration candidates (2026-11-10)

At economicspace@e2ad48767b0e81489031b724417b1a03e6dfc1fb, code comments now cite IERS/NASA LEO inputs and identify the orbit as a reference convention (rc-356); distinguish OSIRIS-REx proximity duration from a universal 0.25-year floor (rc-372); label the ΔV floors as model safeguards alongside NHATS (rc-387); and describe 25 years as an eligibility cap rather than a physical limit (rc-412). The requested citations and scope labels are applied; values remain unchanged.

## R564 — Spacecost propulsion rows now cite and scope their comparators (2026-11-10)

At spacecost@d3e594fe0968eeaee4f2c02dd2c76334eab8bb2c, `babic_et_al_1993_extended_duration_lunar_lander` and `benson_asher_reese_2025_fast_transfer_nrho_presentation` are identified as components of an approximate cross-study NRHO benchmark (rc-357); `woodcock_2000_in_space_transportation_propulsion_architecture_assessment` is cited for the 1.5 low-thrust scenario proxy (rc-361); and SpaceX’s generation-specific krypton/argon statement and the NASA S3VI device-level krypton data are scoped to their evidence (rc-363, rc-364). The 4,100 m/s Mars surface-to-LMO value is retained as a margin scenario (rc-377). Morren’s engineering-model water resistojet result raises the range ceiling to 234 s; the 190 s center remains (rc-378).

## R565 — Mars and resistojet candidates rechecked against the applied release (2026-11-10)

At spacecost main commit `aaed2720ee44610c5cf90fc204db160deb5669bb` (0.17.0 / data contract 1.26.0), the 4,100 m/s Mars surface-to-LMO value remains and its note now calls it a margin scenario; the water resistojet ceiling is 234 s from Morren (1992) lab data while the 190 s center remains. The current rows agree with rc-377 and rc-378; both candidates were rechecked against the release commit and remain applied.

## R594 — Krypton Hall efficiency comparator

- **nasa_2003_tm_212700_krypton_457m_performance** (Appendix, printed p. 8; NASA/TM-2003-212700): NASA’s NASA-457M krypton test reports a discharge efficiency of 0.50 at 2,039 s and 300 V. The paper describes this as a 50 kW class thruster and defines the reported discharge efficiency using anode flow and discharge power (§Results and Discussion, printed p. 4). This is a relevant experimental comparator for spacecost’s generic Krypton (Hall) `thruster_efficiency=0.45`, but it is discharge efficiency from a high-power device, not evidence that 0.45 is a generic total-efficiency value. rc-458 records the remaining definition and hardware-scope gap; no replacement is inferred. `extracted_data/r594_krypton_457m_discharge_efficiency.csv`.

## R596 — economicspace delta-v ceiling

- **economicspace_dv_sanity_ceiling_current_2026**: At economicspace main `3ed7b36f756899a0c78a22876555490281e74f51`, `CalcConfig.max_dv_outbound_m_s` is 20,000 m/s. Its comment calls it a “Sanity ceiling” for values “mangled” upstream and points to the 10.5 km/s LEO-to-main-belt reference segment. The per-asteroid path applies `min(max(raw_leg, floor), ceiling)` to outbound and return Δv, so a raw leg above 20 km/s becomes 20 km/s before the low-thrust penalty is applied. The cap is about 1.90 times the cited reference segment; that comparison does not establish a physical maximum mission Δv or show whether valid catalogue cases reach the clamp. **rc-459** asks to distinguish a defensive data guard from a mission-validity bound and review its effect on candidates. Extracted: `extracted_data/r596_economicspace_dv_ceiling.csv`.

## R600 — Chemical cruise-time fit provenance (2026-11-11)

- **economicspace_cruise_time_fit_code_current_2026**: `campaign/worked_calculation.py` defines `TAU_CRUISE_FIT_YR_PER_M_S = 0.00023` and calls it calibrated on chemical transfers, but names no calibration cases, dataset, fitting procedure, residual, uncertainty, or transfer range. `mass_and_clock` applies `max(0.5, coefficient × Δv)` separately to chemical outbound and return legs; electric missions use a separate thrust-time floor.
- **economicspace_verification_sheet_cruise_time_input_current_2026**: the current `verification_sheet.py --check` run identifies input I5 as 0.00023 yr/(m/s) and marks it NEED BACKING. The worksheet reports 85 inputs needing backing overall. Its selected calculation is 2018 DT using archived Stage 2 and Stage 3 tables, so it is used here to locate the code input and its provenance status, not as a current calibration dataset.
- The code’s “calibrated” description needs an identified sample, method, fit error and scope; if no calibration exists, the coefficient should be described as a scenario proxy. Preserve the value pending that basis; no replacement is inferred. **rc-463** records the citation gap.
- Extracted: `extracted_data/r600_chemical_cruise_time_fit_provenance.csv`.

## R622 — Li/F2/H2 row confuses the theoretical ceiling with measured performance (2026-11-11)

At spacecost main `aaed2720ee44610c5cf90fc204db160deb5669bb`, `reference/propellants.csv` assigns the concept/TRL 3 `Li / F2 / H2 (tripropellant)` row 542 s and says this was “the highest specific impulse ever MEASURED” on a Rocketdyne test stand. The row identifies 542 s as a chemistry ceiling and is excluded from the operational-propellant run.

The primary records separate the figures. Arbit et al. (NASA-CR-72325, NTRS abstract) describe the 542 lbf-s/lbm maximum as theoretical performance. NASA-CR-110530 §3.3.4, printed p. 3-2, gives “theoretical vacuum specific impulse of 5,300 N/kg/s (540 lbf/lbm/s)” and says Rocketdyne “achieved ... 4,990 N/kg/s (509 lbf/lbm/s) in experimental tests.” Verdict: cite the theoretical ceiling and correct the row’s measured-performance wording; retain 542 s as a theoretical ceiling, separate it from the approximately 508–509 s experimental result, and do not infer a replacement for the model’s ceiling value. **rc-485**. Extracted: `extracted_data/r622_li_f2_h2_isp_theory_vs_test.csv`.

## R650 — Propulsive NEA return Δv basis (2026-11-11)

`cohen_2013_niac_rap_phase1_final_report`: At spacecost main `aaed2720ee44610c5cf90fc204db160deb5669bb`, `reference/delta_v_segments.csv` stores 5,500 m/s and 1.5 years for “NEA → Earth return (propulsive),” with the note “Symmetric to outbound; powered Earth-return with no aerobraking.” Cohen et al., *Robotic Asteroid Prospector* NIAC Phase I Final Report, §4.2.2, printed p. 49, give 6.0 km/s for “post-departure maneuvers, including propulsive capture back at LEO” in one 10,000 kg, C3=12 km³/s² round-trip sizing case. Table 4.1, printed p. 52, lists asteroid arrival 1.25, asteroid departure 1.35, and Earth arrival 2.50 km/s (5.10 km/s subtotal computed here, excluding Earth departure). The report says specific-mission budgets require case-by-case calculation; these are not a matched generic inbound leg or a source for the 1.5-year duration. Verdict: retain the current values pending a trajectory-matched basis; infer no replacement. **rc-514**. Extracted: `extracted_data/r650_nea_propulsive_return_dv_comparator.csv`.

## R651 — Main-belt return Δv citation scope (2026-11-11)

`taylor2018`: At spacecost main `aaed2720ee44610c5cf90fc204db160deb5669bb`, `reference/delta_v_segments.csv` stores 7,500 m/s and 4.0 years for “Main belt → Earth return,” citing Taylor 2018 and describing a long cruise. Taylor et al., “A Delta-V map of the known Main Belt Asteroids,” pp. 73–74, describe two methods from 100-km LEO ending at successful main-belt asteroid rendezvous. Section 7.1 calls its example transit “LEO to asteroid rendezvous”; Table 3 lists outbound transfer times of 282–535 days for 19 low-Δv targets (median 462 days), while §6/Table 2 count 96 asteroids with outbound Δv below 7.5 km/s. These results provide no generic return-leg Δv, four-year duration, or return endpoint. Verdict: the citation does not substantiate the row as a return estimate; retain its values pending return-trajectory evidence or an explicit scenario label. No replacement inferred. **rc-515**. Extracted: `extracted_data/r651_taylor2018_main_belt_return_scope.csv`.

## R655 — Aerocapture fallback when orbital elements are unusable (2026-11-11)

`economicspace_aerocapture_no_elements_fallback_code_current_2026` — economicspace sets the fallback aerocapture saving to 4,000 m/s. When a row has unusable orbital elements, `_dv_fallback_m_s` subtracts it from the 5,500 m/s default propulsive return and floors the result at 500 m/s, yielding 1,500 m/s. NASA ISPT’s 2010 chart (p. 12) gives a broad 4–5 km/s all-propulsive circular-insertion marker for NEO return but no aerocapture residual; spacecost’s matching 1,500 m/s aerocapture row calls that point a placeholder (`rc-293`). **Verdict:** the fallback’s 4,000 m/s saving has no trajectory, endpoint, or aerocapture-residual derivation; it is distinct from the per-asteroid calculation for valid elements. Open `rc-519`; no replacement inferred. Extracted: `extracted_data/r655_aerocapture_missing_elements_fallback.csv`.

## R656 — economicspace fallback return reference linkage (2026-11-12)

At economicspace main `c1a6333e6e50e0e3658d05e47128a94ce4f07831`, `CalcConfig.default_dv_return_m_s` is 5,500 m/s and `_dv_fallback_m_s` uses that value for propulsive return when orbital elements are unusable. This is the same 5,500 m/s value in spacecost’s “NEA → Earth return (propulsive)” row, whose trajectory and endpoint basis gap is already recorded in **rc-514**. The 6,500 m/s outbound fallback maps to the cited “LEO → average NEA” segment; the 4,000 m/s aerocapture saving remains separately tracked in **rc-519**. Rechecked rc-514 against both current repository commits; no new candidate or numeric replacement inferred. Extracted: `extracted_data/r656_economicspace_dv_fallback_reference_link.csv`.

## R658 — economicspace Δv controls rechecked (2026-11-12)

At economicspace main `c1a6333e6e50e0e3658d05e47128a94ce4f07831` (calc 1.45.0), `CalcConfig.max_dv_outbound_m_s` remains 20,000 m/s; the newly default-on surface-escape gate is a separate necessary-condition screen and does not establish that clamp as a mission-validity limit (**rc-459**). `campaign/worked_calculation.py` retains `TAU_CRUISE_FIT_YR_PER_M_S=0.00023`, applied as `max(0.5, tau × Δv)` to chemical transfer time; no calibration cases, fit method, or error range were added (**rc-463**). Both candidates remain open. Existing extracts: `extracted_data/r596_economicspace_dv_ceiling.csv`; `extracted_data/r600_chemical_cruise_time_fit_provenance.csv`.

## R664 — HTP/RP-1 vacuum-Isp basis is not identified in Spacecost (2026-11-12)

- **krishnan_2010_h2o2_rp1_upper_stage**: Table 3 (PDF p. 9) reports an H2O2 (~97%)/RP-1 RD-161P development engine at O/F 5.9 with 3,128 N-s/kg (~319 s), and the flown Gamma-2 at O/F 8.23 with 2,599 N-s/kg (~265 s). Table 2 (p. 8) gives theoretical 98% H2O2/RP-1 frozen Isp of 3,268 N-s/kg (~333 s) at the maximum-frozen point.
- **pietrobon_1999_h2o2_kero_shuttle_boosters**: Table 2 (PDF p. 4) gives 3,016 m/s (~308 s) for a hypothetical 98% H2O2/kerosene RD-170 derivative at O/F 7.30.
- **spacecost_htp_rp1_specific_impulse_code_current_2026**: at `spacecost@aaed2720ee44610c5cf90fc204db160deb5669bb`, `spacecost/propellants.py` lines 1068–1084 stores 320 s at nominal O/F 7 and mentions Black Arrow heritage without identifying the performance basis.

The references support distinct development, flown, and theoretical performance cases; the flown Black Arrow Gamma-2 comparator is ~265 s, not 320 s. Verdict: cite the basis for 320 s and distinguish it from Black Arrow’s flight performance; retain the numeric value pending a like-for-like basis. **rc-525**. Extracted: `extracted_data/r664_htp_rp1_isp_basis.csv`.

## R672 — Chemical cruise-leg minimum duration basis (2026-11-12)

- **economicspace_chemical_cruise_leg_floor_code_current_2026**: at economicspace commit `46e0315d12f3fc876b022fdb5270016c7c539080`, `campaign/worked_calculation.py` says the 0.5-year floor per leg is a “separate judgement, not part of the fit” (lines 213-214). `mass_and_clock` applies `max(0.5, τ × ΔV)` independently to outbound and return legs (lines 3807-3808).
- With τ = 0.00023 yr/(m/s), the minimum binds below 2,173.913 m/s per leg (computed here). The code identifies no mission-design basis for the floor. This is distinct from rc-463’s coefficient provenance, the fixed-stay fallback and the total mission minimum. Verdict: retain 0.5 years pending a matched basis or explicit scenario sensitivity; no replacement inferred. **rc-534**.
- Extracted: `extracted_data/r672_chemical_cruise_leg_floor.csv`.

## R680 — Asteroid station-keeping allocation remains an estimate without a mission budget (2026-11-12)

`spacecost_asteroid_stationkeeping_delta_v_code_current_2026`: Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841` stores an “Asteroid station-keeping” segment with `dv_m_per_s=200` and `duration_yr=0.5`. The current note labels the 200 m/s an engineering estimate and says no document gives it; the half-year duration is not given a mission-design source.

`antreasian_et_al_2021_osirisrex_proxops_nav_performance`: the Bennu proximity-operations paper reports a desaturation weighted mean and standard deviation of “0.21 ± 0.20 mm/s” (printed p. 29); it reports 2.5 years in close proximity, 114 maneuvers with 140 burn components, and a smallest maneuver of 0.09 mm/s (printed p. 30). These are mission-specific elapsed time and event-level/navigation statistics, not a summed propulsion budget for station-keeping, proximity operations, sample collection and departure. They neither derive nor directly contradict the model’s 200 m/s and 0.5-year inputs.

Verdict: review the segment against a mission-class maneuver budget and a defined stay-duration scenario, or keep both values explicitly as scenario inputs. No numeric replacement inferred. This is distinct from rc-231, which applied a note correction while leaving the 200 m/s and 0.5-year cells untouched; no direct downstream consumer for this segment was found by an exact-name search across the checked project worktrees, so the data row’s current operational use remains to be verified. **rc-539**. Extracted: `extracted_data/r680_osirisrex_stationkeeping_dv_comparator.csv`.

## R681 — Antimatter propellant cost basis and note disagree (2026-11-12)

`spacecost_antimatter_propellant_row_current_2026`: Spacecost’s `Antimatter-catalysed` row stores `ref_cost_usd_per_kg=6.25e16`. Its code comment calls this $62.5 trillion per gram, while the row note says CERN production, scaled, prices antihydrogen near $10^15/kg.

`gerrish_schmidt_1999_antimatter_production_near_term_propulsion`: NASA NTRS 19990080056, Gerrish & Schmidt, NTRS abstract, reports “The cost for 1 gram of antiprotons is estimated at 62.5 trillion dollars” and “cost for 1 microgram of p-bars is $62.5 million” under current infrastructure. The first amount converts to $6.25e16/kg. It is a historical antiproton-production estimate; the abstract does not establish an antihydrogen market price or the cost of the larger antimatter-catalysed propellant mixture.

Verdict: retain the cell only as a historical production-cost proxy pending a matched product and cost boundary; reconcile its attribution and the note’s per-kilogram scale. No numeric replacement inferred. **rc-540**. Extracted: `03_dv_propulsion/extracted_data/r681_antimatter_cost_basis.csv`.

## R682 — LEO-radius source remains absent from the verification worksheet (2026-11-12)

- **iers_petit_luzum_2010_conventions_tn36**: Table 1.1 gives the equatorial radius as 6,378,136.6 m; this rounds to the 6,378.14 km component of the model’s reference-orbit radius.
- **askins_2021_sls_janaff_update**: the SLS capability-table footnote defines LEO as a “typical 200 km circular orbit at 28.5 degrees inclination”; it supports a reference-orbit convention, not a universal mission orbit.
- **economicspace_leo_radius_verification_sheet_code_current_2026**: at economicspace main `46e0315d12f3fc876b022fdb5270016c7c539080`, `modules/calc.py` lines 2803–2806 name both sources, while `campaign/verification_sheet.py` lines 1928–1930 gives the 6,378.14 km plus 200 km construction without naming either. The refreshed `--check` passed; direct backing extraction marks worksheet input I4 (6,578.14 km) NEED BACKING.
- Verdict: the worksheet attribution requested by **rc-356** is still missing, so rc-356 is open again. The reference-orbit value is unchanged. Extracted: `extracted_data/r490_leo_radius_provenance.csv`.

## R686 — NEA-to-NRHO duration field has no stated basis (rc-544) (2026-11-12)

- **spacecost_nea_nrho_transfer_duration_code_current_2026**: the `NEA → cislunar NRHO (Oberth capture)` row stores `duration_yr=1.6`; its note describes the 494 m/s low-perigee capture and 450 m/s NRHO insertion but gives no duration basis or route boundary.
- **kess_2012_asteroid_retrieval_feasibility_study**: the KISS study’s 40-kW SEP example gives a 6.0-year 2008 HU4 transfer to the Earth–Moon system and 10.2 years total (printed p. 28); the report’s overall mission range is 6–10 years (printed p. 27). Its captured-asteroid SEP architecture differs from this row, so it is a comparator only.
- **Verdict**: request a matched trajectory or calculation and define the duration’s start/end events and propulsion assumptions; otherwise label 1.6 years as a scenario. No replacement inferred. Extracted: `extracted_data/r686_nea_nrho_duration_basis.csv`.

## R703 — Iodine thruster mass scaling remains a cargo-scale scenario (2026-11-12)

- **rafalskyi_2021_iodine_ep_in_orbit**: the integrated NPT30-I2 propulsion system has “total mass (including propellant)” of 1.2 kg (Nature p. 412); its maximum thrust is “about 1.3 mN” at total power below 65 W (p. 413). The system includes propellant storage, delivery/control, thruster, neutralizers, power processing and thermal management (p. 412).
- **spacecost_iodine_thruster_mass_to_thrust_code_current_2026**: at `spacecost@a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/propellants.py` assigns 60 kg/N to `_THRUSTER_SYSTEMS["Iodine  (Hall / gridded)"]`. The block defines this field as thruster-head mass per demonstrated thrust and labels iodine's value a Hall-class scale-up judgement. The 1.2 kg / 1.3 mN CubeSat figure is about 923 kg/N for the complete integrated system, including propellant.
- Verdict: the flight article is not a like-for-like thruster-head or cargo-scale comparator. Keep 60 kg/N only as an explicit scenario pending cargo-scale iodine Hall/gridded thruster-head mass/thrust evidence; no numeric replacement inferred. **rc-573**. Extracted: `extracted_data/r703_iodine_thruster_mass_to_thrust.csv`.

## R705 — Direct-fusion D-He3 price has an unresolved unit and mixture basis (2026-11-12)

- **galea_etal_2023_pfrc_fusion_fuel_cost**: Galea et al. state a terrestrial He-3 price assumption of “$2000 per liter, or $15M per kg,” and about $14,000/kg for deuterium (Journal p. 10). Figure 7 uses a 1:1 fuel ratio in its PFRC example (p. 5); the text says the ³He:D ratio can be adjusted up to 3:1 (p. 6). These are reactor-economics assumptions, not a propulsion-fuel quote.
- **spacecost_direct_fusion_drive_cost_code_current_2026**: at `spacecost@a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/propellants.py` stores $1,000,000/kg for the Direct fusion drive row. Its note calls this an order-of-magnitude D-He3 blend estimate, gives an uncited $1,400–2,000/g He-3 figure and does not define the mixture ratio or gas reference conditions.
- Verdict: reconcile the price unit, gas basis and mixture boundary before changing the value. Galea et al.’s reactor assumptions challenge the undocumented basis but do not establish a like-for-like propulsion-fuel replacement. No numeric replacement inferred. **rc-575**. Extracted: `extracted_data/r705_dhe3_fuel_cost_basis.csv`.

## R712 — LEO-radius attribution still missing from verification worksheet (2026-11-12)

At economicspace `46e0315d12f3fc876b022fdb5270016c7c539080`, `modules/calc.py` lines 2803–2806 cite the IERS equatorial radius (6,378,136.6 m; Table 1.1) and NASA’s typical 200 km circular LEO definition. `campaign/verification_sheet.py` lines 1928–1930 still describes `r_LEO` as “6,378.14 km of Earth radius plus a 200 km parking orbit” without naming either source. The current `verification_sheet.py --check` run reports 85 NEED BACKING inputs. **rc-356** remains open for the missing worksheet attribution; the 6,578.14 km reference-orbit value is unchanged. Existing extraction: `extracted_data/r490_leo_radius_provenance.csv`.

## R714 — Low-thrust Δv factor missing from exported row notes (2026-11-12)

**economicspace_low_thrust_delta_v_verification_sheet_code_current_2026** (T4): the live worksheet reads I53 from `propellants.csv` fields `dv_penalty_factor` and `thrust_scaling`; its current backing extraction marks I53=1.5 NEED BACKING because the row notes do not cite the multiplier. **spacecost_low_thrust_delta_v_penalty_current_2026** (T4): current code sets `_LOW_THRUST_DV_PENALTY=1.5` and cites Woodcock as a scenario proxy, but the generated propellant-row notes omit that field’s source and scope. **woodcock_2000_in_space_transportation_propulsion_architecture_assessment** (T2), printed p. 7 §5.2.5, says “High-thrust escape from Earth orbit requires about 3.2 km/sec” and reports typical low-thrust results of 5–6 km/s. The ratio is 1.56–1.88 by calculation here, for Earth escape. Seventeen exported rows use 1.5 across electric, nuclear-electric, fusion and antimatter categories. Verdict: **rc-361** is open again for propagating its source/scope into the exported row notes consumed by the worksheet; retain the factor pending review, with no numeric replacement inferred. Extracted: `extracted_data/r714_low_thrust_penalty_row_citation.csv`.

## R715 — Mission-duration cap scope omitted from verification worksheet (2026-11-13)

**economicspace_max_mission_duration_code_current_2026** (T4): at main `e0dd9a01df7df5dd8fa113b1e9c39e9e5ddcb8d6`, `max_mission_duration_yr=25.0`; code calls it a “model eligibility cap, not a physical limit” and says “no source sets it” (lines 438–442). **economicspace_max_mission_duration_verification_sheet_code_current_2026** (T4): the worksheet labels I54 only as “the longest mission the model flies” and `cite_config` leaves it NEED BACKING in a fresh archived-cell check. **cohen_2013_niac_rap_phase1_final_report** (T2), NASA RAP Phase I §5.1 (p. 65), requires concept-spacecraft capability for mission durations of 1–5 years; **jpl_nhats_nea_dv_oracle** (T4) uses a 450-day crewed-NEA round-trip screen. Neither comparator establishes a universal asteroid-mining duration limit. Verdict: **rc-583** records the remaining worksheet scope disclosure after rc-412’s model-comment change; no numeric replacement inferred. Extracted: `extracted_data/r715_mission_duration_cap_worksheet_scope.csv`.

## R716 — Krypton Hall thruster comparators absent from verification inputs (2026-11-13)

**economicspace_krypton_hall_verification_sheet_code_current_2026** (T4): current main’s best-case worksheet build for 2018 DT uses frozen Stage 3 `spacecost-0.5.0`; it marks I91=0.45 total-efficiency and I92=35 kg/N NEED BACKING. The frozen Krypton row does not cite those fields. **spacecost_krypton_hall_thruster_row_current_2026** (T4): current Spacecost calls them a generic mission-model selection and efficiency scenario. **nasa_s3vi_2026_small_spacecraft_inspace_propulsion** (T2), Table 4-10, lists krypton Hall comparators at 55.6, 69.2 and 61.8 kg/N; it reports no efficiency and these are small-spacecraft devices. **nasa_2003_tm_212700_krypton_457m_performance** (T2), Appendix p. 8, reports 0.50 discharge efficiency at 2,039 s and 300 V; its boundary and 50 kW device differ from the generic total-efficiency value. Verdict: **rc-584** tracks carrying the comparator scope and scenario status into the verification sheet after rc-364 and rc-458’s Spacecost-row updates; neither comparator supplies a direct replacement. Extracted: `extracted_data/r716_krypton_thruster_worksheet_citation_scope.csv`.

## R732 — Earth-return LEO deorbit allowance needs a documented entry target (2026-11-14)

- **iaa_2006_space_debris_mitigation_sp1301**: ESA SP-1301 says “a perigee altitude of about 60 km ascertains a safe atmospheric capture” for a non-lifting body (printed p. 36). Figure 3.2 gives about 40 m/s for a controlled direct deorbit from a near-circular 200 km orbit to that perigee. The text says perigee selection depends on mass-to-area ratio and drag/lift; a heavy compact or high-lift-to-drag object may require a lower perigee.
- **hopkins_2009_xenia_deorbit_analysis**: NASA/TM-2009-216270 Figure 2 (printed p. 9) plots required deorbit Δv against initial circular altitude and target reentry flight-path angle. For the Xenia design, Table 5 (p. 8) sets a 122 km reentry interface and “Target reentry flight path angle, γ” of −1.75° from a 500–600 km orbit; Table 6 (p. 10) gives 161.3 m/s impulsive plus 1.7 m/s gravity loss, 163 m/s total. This is a mission-specific case, not the 200 km return case.
- **economicspace_leo_deorbit_code_current_2026**: at `economicspace@e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, `modules/calc.py` sets `DV_LEO_DEORBIT_KM_S = 0.100` and calls it a “Standard figure” for lowering perigee from a 200 km circular orbit to about 50 km, without naming a source or entry corridor.
- **economicspace_leo_deorbit_verification_sheet_code_current_2026**: the Earth-surface propulsive return worksheet registers this constant as its deorbit burn. `DV_LEO_DEORBIT` is absent from `DERIVATION_ROWS`, so `cite_constant` falls back to the local `cite_here` citation rather than an external delta-v row.
- **spacecost_leo_deorbit_code_current_2026**: at `spacecost@a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/delivery.py` assigns 120 m/s for deorbiting from a 200 km circular orbit onto an entry trajectory and identifies it as a hand figure with no table row.
- Verdict: a two-body impulsive burn from the model’s 200 km circular reference orbit to a 50 km perigee is 45.018 m/s; to 60 km it is 41.976 m/s. These are geometry-only checks, not capsule entry solutions. The 100 m/s and 120 m/s values use differently worded targets, with no shared entry condition stated for comparison. Document the intended trajectory and source or derivation, and reconcile the two project assumptions. No numeric replacement inferred. **rc-599**. Extracted: `extracted_data/r732_leo_deorbit_target_comparators.csv`.

## R733 — GEO radius matches nominal altitude plus Earth radius but lacks attribution (2026-11-14)

- **nasa_std_8719_14c_geostationary_altitude**: NASA-STD-8719.14C Revision C (2021-11-05) defines a circular GEO at 0° inclination as geostationary and states “The nominal altitude of a circular GEO is 35,786 km” (§3.2, printed p. 13).
- **iers_petit_luzum_2010_conventions_tn36**: Table 1.1 gives Earth’s equatorial radius as 6,378,136.6 m (6,378.1366 km); this existing source is registered in Domain 12.
- **economicspace_geostationary_radius_code_current_2026**: at economicspace commit e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, modules/calc.py line 2814 sets R_GEO_KM = 42_164.14 and campaign/worked_calculation.py line 154 repeats R_GEO = 42_164.14, with no named source.
- **economicspace_geostationary_radius_verification_sheet_code_current_2026**: campaign/verification_sheet.py lines 2200–2203 and 2234–2238 register R_GEO through cite_here("R_GEO") in ret_gto_prop and circularise_prep, without naming external references.
- Verdict: adding the IERS equatorial radius to NASA’s nominal GEO altitude gives 42,164.1366 km, which rounds to 42,164.14 km. This supports the stored value as a nominal geocentric-radius reconstruction; it does not establish a more precise dynamical GEO radius. Cite both inputs beside the model constants and in the worksheet; retain the value. Distinct from closed rc-177, which concerns GTO burn rounding rather than the GEO-radius source. **rc-600**. Extracted: extracted_data/r733_geostationary_radius_provenance.csv.

## R734 — GEO plane-change angle uses an uncited obliquity input (2026-11-14)

- **iers_petit_luzum_2010_conventions_tn36**: Table 1.1 (printed p. 17) lists the initial value at J2000.0 as epsilon_0 = 84,381.406 arcsec, uncertainty 0.001 arcsec, with description “Obliquity of the ecliptic at J2000.0.” This converts to 23.4392794 degrees, which rounds to 23.44 degrees.
- **economicspace_ecliptic_tilt_code_current_2026**: at economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, modules/calc.py lines 2815-2818 describe an asteroid arrival near the ecliptic and GEO's equatorial plane, then compute the capture geometry with 23.44 degrees; campaign/worked_calculation.py lines 151-155 repeats the same constant. Neither names a source or epoch.
- **economicspace_ecliptic_tilt_verification_sheet_code_current_2026**: campaign/verification_sheet.py lines 2240-2243 registers worksheet input tilt = 23.44 degrees and gives the geometry rationale through cite_here, but no external source. input_backing lines 5794-5805 classifies an own-source constant with no named reference as needs.
- Verdict: the registered J2000 obliquity rounds to the model's 23.44-degree input. Cite the IERS value and epoch in the model and worksheet, and label the arrival-plane geometry as a nominal near-ecliptic assumption rather than each asteroid's measured inclination. Keep the rounded value; no numeric replacement inferred. **rc-601**. Extracted: extracted_data/r734_ecliptic_tilt_basis.csv.

## R737 — 28.5-degree GTO-to-GEO plane-change input lacks a stated trajectory basis (2026-11-14)

- **spacecost_gto_geo_inclination_code_current_2026**: `reference/delta_v_segments.csv` row 18 stores 1,836 m/s and says the burn removes “28.5 deg of inclination.” Its note says the 359 m/s difference from a coplanar burn is what an equatorial launch site is worth. Row 19 stores the dependent LEO-to-GEO depot total as “GTO (2,455) + apogee (1,836)” = 4,291 m/s and says it sets the GEO depot sale price.
- **spacevalue_gto_geo_inclination_code_current_2026**: `catalog.py` line 351 sets `_PARKING_INCLINATION_DEG = 28.5` and labels it “Cape Canaveral, the latitude GTO starts at”; the GEO notes repeat the value. **nasa_nssdca_spacewarn_bulletin_613_launch_center_latitudes** lists Cape Canaveral at “28.5 N” and “80.6 W” under “Major Satellite Launch Centers.” **askins_2021_sls_janaff_update**, printed p. 3, defines typical LEO as “a typical 200 km circular orbit at 28.5 degrees inclination.” The latitude and typical LEO convention do not specify the launch azimuth or a trajectory-matched GTO plane.
- **Verdict**: identify 28.5 degrees as an explicit launch/parking-orbit scenario and explain its relation to the GTO and equatorial GEO planes. Retain the input and 1,836 m/s row pending a matched trajectory or explicit reference scenario; no numeric replacement inferred. This is distinct from applied **rc-177**, which corrected the coplanar-burn and difference rounding but did not evaluate the starting-plane basis. **rc-604**.
- Extracted: `extracted_data/r737_gto_geo_inclination_basis.csv`.

## R758 — Krypton Hall Isp scope missing from verification worksheet (2026-11-15)

`economicspace_krypton_hall_verification_sheet_code_current_2026`: at economicspace main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, `campaign/verification_sheet.py` lines 2397–2399 registers the Krypton (Hall) specific impulse from the frozen Stage 3 propellant row. The fresh best-case 2018 DT check flags I57 = 2,000 s NEED BACKING because the row’s notes name no published source. `economicspace_krypton_hall_frozen_propellant_row_current_2026`: the frozen `spacecost-0.5.0` row stores 2,000.0 s; its note discusses Starlink use, relative price and tank density, without a performance source for this selection.

`spacecost_krypton_hall_thruster_row_current_2026`: the current Spacecost row calls 2,000 s, 0.45 and 35 kg/N generic mission-model selections, not demonstrated Krypton Hall performance. NASA S3VI Table 4-10 lists manufacturer-reported krypton Hall devices at 900 s, 1,300 s and 1,575 s, scoped to small spacecraft; these are comparators, not direct evidence for the model’s 2,000 s cargo-mission selection. `rc-364` applied the current Spacecost row’s citation/scope note. The same current verification build still flags I91=0.45 and I92=35.0 NEED BACKING; `rc-584` remains open for those separate inputs. Verdict: carry the current Isp scenario and comparator scope into the worksheet; retain 2,000 s pending matched evidence, with no numeric replacement inferred. `rc-625`. Extracted: `extracted_data/r758_krypton_isp_worksheet_citation_gap.csv`.

## R762 — Return delta-v floor scope (2026-11-15)

The current economicspace verification-sheet check flags I55=300 m/s NEED BACKING. `campaign/verification_sheet.py` renders the input from `DV["floor_ret"]` as `modules/calc.py`, `asteroid_dv_options`, “the return leg's floor, applied the same way.” The current `asteroid_dv_options` comment says “The 3,000 and 300 m/s floors are model safeguards, not typical leg requirements, and have no source.”

The function applies `max(legs[leg] * 1,000, 300)` to the raw return leg, then applies the configured delta-v ceiling. The 300 m/s value is therefore a model floor, not a measured or typical return requirement. It is distinct from applied `rc-387`, which covers both floor comments in `modules/calc.py`; open `rc-583` for the separate 25-year maximum-mission-duration cutoff (I54 in its recorded archived worksheet); and closed `rc-514` for the default propulsive return fallback.

Open `rc-633` to document the safeguard’s scope and sensitivity; the 300 m/s floor is unchanged. Extracted: `extracted_data/r762_return_dv_floor_scope.csv`.

## R766 — Cruise-time scenario provenance missing from I5 worksheet text (2026-11-15)

**economicspace_cruise_time_scenario_prior_code_current_2026**: at economicspace main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, `campaign/worked_calculation.py` lines 206–215 sets `TAU_CRUISE_FIT_YR_PER_M_S=0.00023`. Its comment lists scenario points of 4,500 m/s / 1.0 yr, 6,500 / 1.5 and 8,500 / 2.0, giving 0.000222–0.000235 yr per m/s; 10,500 m/s / 3.5 yr is off the line. It says the values were read off by eye, no residual was recorded, and the durations are scenarios, so the coefficient is a scenario prior. The 0.5-year per-leg floor is a separate judgment.

**economicspace_cruise_time_fit_verification_sheet_code_current_2026**: lines 1935–1943 still describe I5 as a “linear fit” calibrated on the delta-v table’s `duration_yr` values and say nothing sources those durations. A fresh `verification_sheet.py --check` passes and reports 85 inputs NEED BACKING; the current worksheet flags I5=0.00023 yr per m/s. Existing **rc-463** is applied for the code-comment change; open **rc-534** concerns the separate floor’s basis. Verdict: carry the scenario points, off-line case, absent residual and separate floor into I5’s explanation while retaining NEED BACKING unless an external calibration source is found. Keep the coefficient unchanged; no replacement inferred. Extracted: `extracted_data/r766_cruise_fit_worksheet_scope_gap.csv`.

## R786 — Xenon thruster specific-mass provenance (2026-11-15)

nasa_nextc_flight_ion_system_status_2020 (NTRS 20205005689), Table 1 p. 4, lists 235 mN at the highest throttle point; p. 5 says “weighs approximately 14kg.” The approximate mass/thrust ratio is 59.6 kg/N; that calculation is illustrative because the source gives an approximate mass, not a matched specific-mass value. oleson_mcguire_2011_compass_enceladus_sep_stage (NASA/TM-2011-216973), §4.6.5.1 p. 37, says “Mass is 12.7 kg (13.5 kg with cable harnesses)”; §4.6.5.2 p. 38 identifies the tested unit as PM1 and reports “producing 236 mN thrust” at full power. That mass/thrust ratio is 53.8 kg/N by calculation, but it is the predecessor NEXT PM1, not NEXT-C flight hardware.

spacecost_xenon_thruster_specific_mass_current_2026 records the current Spacecost Xenon row: thruster_kg_per_n=54.0; its adjacent code comment pairs 12.7 kg and 236 mN and attributes them to NEXT-C. The reference row does not cite this kg/N field. economicspace_xenon_stage3_specific_mass_row_current_2026 records the frozen Stage 3 value, 54.0 kg/N. economicspace_xenon_specific_mass_verification_sheet_current_2026 maps the field to Mars-orbit input I56; the worksheet check flags I56=54 NEED BACKING.

Verdict: open rc-656 to document the hardware generation and mass boundary for 54 kg/N in Spacecost and the frozen worksheet. If the value is a NEXT PM1 proxy, label that transfer; if it is intended as NEXT-C, cite its matched mass basis. Retain 54 pending direct matched evidence; no numeric replacement inferred. Extracted: extracted_data/r786_xenon_thruster_mass_per_thrust_citation.csv.

## R787 — Argon Hall performance-input citation gap (2026-11-15)

- **spacex_2023_starlink_progress_report_thruster_propellants**: the Thrusters section (printed p. 48) says the second-generation satellites produced “2.4x the thrust ... with a 1.5x increase in specific impulse” relative to first generation. The report gives a relative change, not an absolute Isp, efficiency or thruster mass.
- **nasa_s3vi_2026_small_spacecraft_inspace_propulsion**: chapter 4.0 (printed p. 90) says second-generation Starlink “made another first using argon as a Hall thruster propellant”; this passage gives no performance values.
- **spacecost_argon_hall_performance_current_2026**: at Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, `spacecost/propellants.py` lines 229–230 map Argon Hall to 40.0 kg/N, 0.40 efficiency and continuous scaling; `reference/propellants.csv` row 8 stores Isp=1,500 s and the same specific-mass, efficiency and scaling values. The row note names Starlink V2 but cites only the relative performance claim and Argon pricing.
- **economicspace_argon_stage3_performance_row_current_2026**: the frozen Stage 3 row at economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, `campaign/stage3/spacecost-0.5.0/propellants.csv` row 8, carries 1,500 s, 0.40, 40.0 kg/N and continuous scaling without a source for these performance inputs.
- Verdict: cite a matched Argon Hall device and state the efficiency and hardware-mass boundaries, or label the values as generic model scenarios; carry the scope into the frozen row. Retain the current values pending matched evidence, with no numeric replacement inferred. Distinct from rc-310 (Argon price) and rc-584/rc-625 (Krypton performance fields). **rc-657**. Extracted: extracted_data/r787_argon_hall_performance_citation_gap.csv.

## R788 — Krypton Hall code comparison lacks a matched source (2026-11-15)

- **kim_et_al_2019_spt140pm_krypton_iepc465**: IEPC-2019-465 (printed p. 4) reports a modified SPT-140PM krypton operating point at about 10 kW and 400 V with “thrust around 500 mN, thrust efficiency over 60% and specific impulse over 2600s.” The paper says the efficiency at that voltage was at least 15% higher than xenon for that modified model.
- **spacecost_krypton_hall_thruster_row_current_2026**: at Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, `spacecost/propellants.py` line 228 describes the Krypton Hall anchor as an SPT-140 body with about 85% of xenon thrust and about 10 percentage points less efficiency, with no citation or test point. The current data row calls 2,000 s, 0.45 and 35 kg/N generic mission-model selections, not demonstrated Krypton Hall performance.
- Verdict: the modified SPT-140PM result is not a direct source for the code comment's unqualified comparison; identify the matching test/configuration and efficiency boundary or label the ratios as assumptions. Preserve the comment values pending matched evidence, with no numeric replacement inferred. Distinct from rc-584 and rc-625, which target frozen worksheet inputs. **rc-658**. Extracted: extracted_data/r788_krypton_spt140_comparative_comment_scope.csv.

## R789 — Water ion performance and flight attribution (2026-11-15)

- **nakagawa_koizumi_kawahara_komurasaki_2019_water_ion_performance**: Acta Astronautica 157, abstract p. 294, reports the miniature water microwave/ECR ion thruster's “highest specific impulse was 665 ± 59 s while neglecting the neutralizer.” The abstract reports maximum thrust 164 ± 13.4 μN below 2 W microwave input; it is a CubeSat-scale comparator.
- **pale_blue_2023_water_resistojet_inorbit**: Pale Blue's March 13, 2023 release identifies the propulsion system operated on EYE as a water-vapor resistojet; EYE launched January 3, 2023 and the reported operation occurred March 3.
- **pale_blue_2025_water_ion_first_inorbit**: Pale Blue's September 10, 2025 release reports its first successful in-orbit operation of a water ion thruster.
- **spacecost_water_ion_performance_current_2026**: at Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, `spacecost/propellants.py` line 232 maps Water gridded ion/ECR to 80 kg/N and 0.35 efficiency; `reference/propellants.csv` row 22 stores Isp=900 s and describes 800–1,000 s. It names Pale Blue, ESA and JAXA but gives no source for the performance fields or the qualification claim.
- **economicspace_water_ion_stage3_row_current_2026**: the frozen Stage 3 row at economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, `campaign/stage3/spacecost-0.5.0/propellants.csv` row 21, preserves the same performance values and 2023 Pale Blue ion-flight statement.
- Verdict: the measured miniature ECR ion result does not establish the model's cargo-scale efficiency or mass per thrust. Separate the 2023 Pale Blue resistojet flight from its 2025 water-ion operation; cite named ESA/JAXA programs and their maturity if retained. Preserve numeric inputs pending matched evidence; no numeric replacement inferred. Distinct from rc-244, rc-378 and rc-577. **rc-659**. Extracted: extracted_data/r789_water_ion_performance_and_flight_attribution.csv.

## R790 — Water resistojet model mass and efficiency (2026-11-15)

- **mirtich_1982_resistojet_large_spacecraft_systems**: NASA TM-83489, printed p. 4, gives a generic resistojet system-mass relation including thruster, PPU, and thermal-rejection mass. It states “PPU = 88 percent efficient” and “S = 20 percent assumed allowance for structure, feed lines, etc.” The power-based comparator is not a water-specific 10 kg/N or 0.75 total-thrust-efficiency result.
- **spacecost_water_resistojet_model_current_2026**: at Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, `spacecost/propellants.py` line 233 maps Water electrothermal/resistojet to 10.0 kg/N, 0.75 efficiency, and continuous scaling. The comment says “high thrust density, low Isp” without a performance citation.
- **spacecost_water_resistojet_reference_row_current_2026**: `reference/propellants.csv` row 20 stores the same three inputs; its notes discuss the Isp range and water use but give no source for these fields.
- **economicspace_water_resistojet_stage3_row_current_2026**: at economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, `campaign/stage3/spacecost-0.5.0/propellants.csv` row 20 freezes the same values without a matched device citation.
- Verdict: cite a device-matched water-resistojet mass and efficiency basis with clear head/system and power boundaries, or label the fields as model assumptions. Mirtich’s generic model is a scope comparator, not the basis for these inputs; no numeric replacement inferred. Distinct from rc-378 (water-resistojet Isp), rc-659 (water-ion inputs) and rc-577 (water price). **rc-660**. Extracted: extracted_data/r790_water_resistojet_mass_and_efficiency_citation_gap.csv.

## R791 — VASIMR model point, mass boundary and endurance citation (2026-11-15)

- **squire_etal_2011_vx200_operation_200kw_iepc154**: IEPC-2011-154, printed p. 1, reports the VX-200 argon operating point at 200 kW: “72 ± 9%” efficiency, “4900 ± 300 seconds” specific impulse and “5.8 ± 0.4 N” thrust. This does not identify a 4,000 s / 0.50 matched model point or the 300 kg hardware boundary.
- **squire_etal_2013_vasimr_system_mass_iepc149**: IEPC-2013-149, printed p. 1, gives a 50–250 kW, 3,000–5,000 s power-dependent model for a complete TC-1 engine system. Printed p. 3 lists rocket core, RF power processing, HTS magnet, thermal management, propellant management and command/data handling; it treats the combined magnet/core/high-temperature management as analogous to a thruster and RF processing as analogous to a PPU. This system model does not establish 53 kg/N for thruster-head mass.
- **chang_diaz_etal_2022_vasimr_recent_progress_iepc525**: IEPC-2022-525, printed p. 9, reports the VX-200SS longest firing as “88 hours of continuous operation at 80 kW” in 2021. The paper distinguishes this endurance test from the earlier VX-200 4,900 s / 70% performance benchmark at 200 kW; printed p. 10 identifies 55.5 kg as the mass of a 120 kW second-stage PPU alone.
- **spacecost_vasimr_model_mapping_current_2026**: at Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, `spacecost/propellants.py` line 237 maps VASIMR to 53.0 kg/N, 0.50 efficiency and continuous scaling. The code comment derives 53.0 from approximately 300 kg / 5.7 N, while the file header defines `thruster_kg_per_n` as thruster-head mass per newton.
- **spacecost_vasimr_reference_row_current_2026**: `reference/propellants.csv` row 37 stores 4,000 s and repeats the mass, efficiency and scaling fields. Its note says VX-200SS ran 100 hours at 80 kW and calls 4,000 s a single model point without citing the selected operating point.
- **economicspace_vasimr_stage3_row_current_2026**: at economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, the frozen `campaign/stage3/spacecost-0.5.0/propellants.csv` row 37 preserves the same inputs and endurance statement. The verification-sheet code reads `isp_vac_s` from this row and, for electric stages, reads `thruster_efficiency` and `thruster_kg_per_n` from it.
- Verdict: cite the model's Isp/efficiency operating point or label the values as mission-model assumptions; define the hardware mass boundary and basis for 300 kg / 5.7 N before treating it as thruster-head kg/N. Correct the rounded endurance statement to the reported 88 hours if retained. Keep model values pending matched performance and mass evidence; no numeric replacement inferred. Distinct from rc-656, rc-657, rc-658 and rc-660. **rc-661**. Extracted: `extracted_data/r791_vasimr_performance_mass_boundary_and_endurance_citation.csv`.

## R792 — Carbonaceous-asteroid CO/LOX claim needs a process citation (2026-11-15)

- **ganguly_saxena_1989_volatile_bearing_carbonaceous_chondrites**: NASA NTRS 19910015908, Space Manufacturing 7, printed p. 97 abstract, reports about 135 g of modeled volatiles per kg of fixed-composition C2 chondrite heated at 1 bar over 400–800 °C, including CO among H2O, H2, CH4 and CO2. This is an equilibrium calculation, not a measured extraction yield or a process for recovering both CO and O2.
- **spacecost_co_lox_propellant_row_current_2026**: at Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, spacecost/propellants.py line 1807 starts the CO/LOX row with isru_feed_kg_per_kg=None and isru_feed_material=None; reference/propellants.csv row 45 says both propellants come from carbonaceous regolith or a CO2 atmosphere and calls the route “makeable from a C-type asteroid.” The cited Hepp/Linne engine sources do not support carbonaceous-asteroid production of both propellants.
- **economicspace_carbon_route_decline_current_2026**: at economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, CLAUDE.md line 624 separately records the organics-to-methane route as declined because gasification has no source and its cost was charged nothing.
- Verdict: cite Ganguly & Saxena only as a theoretical volatile-equilibrium comparator. A source for a practical route must establish feed composition and selective recovery of both CO and O2, with the process energy and mass boundary; C2 chondrite is not a direct assignment to asteroid C taxonomy. Keep the CO/LOX feed fields null and the 260 s value unchanged pending matched evidence. **rc-662**. Extracted: extracted_data/r792_carbonaceous_co_lox_route_scope.csv.

## R793 — Mars methalox ISRU claim lacks a row citation (2026-11-16)

- **muscatello_etal_2013_mars_atmospheric_processing_module**: the NASA SPACE 2013 abstract says the project aimed to “build and demonstrate a methane/oxygen propellant production system in a Mars analog environment” (NTRS abstract PDF p. 1). It reports a Sabatier reactor combining captured CO2 with H2, a test production rate of 31.7 g CH4/hr, and 2.22 kg CH4/O2 propellant per 14-hour day including oxygen from electrolysis of water recovered from regolith, which also supplies the H2 (p. 1).
- **spacecost_methalox_isru_claim_current_2026**: at `spacecost@a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/propellants.py` line 777 and `reference/propellants.csv` row 4 state “ISRU-makeable on Mars” without a citation.
- **economicspace_methalox_isru_stage3_row_current_2026**: at `economicspace@e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, frozen Stage 3 `propellants.csv` row 4 carries the same phrase without a citation.
- Verdict: cite the NASA NTRS abstract in the Spacecost methalox note and its code comment, and scope the claim to the reported Mars-analog ground system and its atmosphere-CO2/water-derived-hydrogen route. The abstract does not establish an operating production system on Mars or a flight system. No numeric replacement inferred. **rc-663**. Extracted: `extracted_data/r793_mars_methalox_isru_citation_scope.csv`.

## R797 — Spacecost standard-gravity citation (2026-11-16)

- `bipm_1901_3rd_cgpm_standard_acceleration_gravity`: 3rd CGPM Declaration 2 (1901), Proceedings p. 70, gives the conventional standard acceleration due to gravity as “980.665 cm/s²”; unit conversion gives 9.80665 m/s².
- `spacecost_standard_gravity_citation_gap_code_current_2026`: at Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/units.py` defines `G0_M_S2=9.806_65` and labels it standard gravity used in the rocket equation. `CITATIONS.md` lists CODATA 2018 for Newtonian G but has no standard-gravity entry. The economicspace worksheet at `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7` identifies its G0 input as the same Spacecost constant.
- Verdict: the conventional standard value matches Spacecost’s stored constant, but Spacecost does not cite it in code or its citation list. `rc-667` requests citation metadata only; the value is unchanged.
- Extracted: `extracted_data/r797_standard_gravity_constant_citation.csv`.

## R808 — Delta-v candidate cross-reference corrected (2026-11-16)

- **economicspace_return_dv_floor_verification_sheet_code_current_2026**: the R762 evidence record is for the worksheet’s 300 m/s return-floor input I55.
- **rc-583** targets the 25-year `CalcConfig.max_mission_duration_yr` cutoff; it does not target an outbound delta-v floor. **rc-387** is applied for both the 3,000 m/s outbound and 300 m/s return floor comments.
- Verdict: corrected the rc-633 evidence and R762 cross-reference. rc-633 remains open for worksheet treatment of the 300 m/s return floor; no candidate status or model value changed. Comparison: `extracted_data/r808_candidate_cross_reference_audit.csv`.

## R810 — TLI-to-NRHO row cites a source that does not give its delta-v (2026-11-16)

- **spacecost_tli_nrho_insertion_row_current_2026**: at Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `reference/delta_v_segments.csv` row 15 stores 450 m/s and attributes the “~0.4-0.45 km/s” range to Whitley & Martinez 2016.
- **whitley_martinez_2015_nro_staging_orbits**: Table 3 (printed p. 4), “Surface Access Costs from Various Orbits,” gives 730 m/s for “NRO (Pol.)” under transfer to/from LLO. Table 6 (printed p. 8) gives NRO lunar access to Polar LLO as 730 m/s and marks Earth access feasible; these tables do not give a one-way TLI-to-NRHO insertion value.
- **benson_asher_reese_2025_fast_transfer_nrho_presentation**: NASA NTRS 20250000718, slide 5, states “400 – 450 m/s from TLI to NRHO” under easy access to and from Earth. This directly supports the row’s 450 m/s upper-end selection for fast Gateway access.
- Spacecost `CITATIONS.md` already lists Benson, Asher & Reese (2025) among the cross-study components for the aggregate LEO-to-NRHO row (rc-357); the separate TLI-to-NRHO row note still attributes its value to Whitley & Martinez.
- Verdict: cite Benson et al. slide 5 for the TLI-to-NRHO range, define 450 m/s as the selected upper end for this model row, and reserve Whitley & Martinez for the NRO-to-LLO access context. Preserve 450 m/s. No numeric replacement inferred. **rc-683**. Extracted: `extracted_data/r810_spacecost_tli_nrho_insertion_citation_scope.csv`.

## R817 - NRHO-to-LLO duration basis (2026-11-16; rc-691)

Spacecost source `spacecost_nrho_lunar_orbit_duration_code_current_2026` records 730 m/s and `duration_yr=0.01` for `NRHO → low lunar orbit` (`reference/delta_v_segments.csv`, row 22). The row note cites Whitley & Martinez for the delta-v but gives no duration, propulsion regime or phase boundary.

The registered Whitley & Martinez source `whitley_martinez_2015_nro_staging_orbits` gives the NRO (Polar) to/from LLO case as 730 m/s with a 0.5-day transfer time (Table 3, printed p. 4); Table 6 (printed p. 8) states “dV = 730 m/s, dT = .5 day” for lunar access to polar LLO. Spacecost’s 0.01 yr converts to 3.6525 days, 7.305 times that source duration. Applied rc-357 concerns the aggregate LEO-to-NRHO benchmark; open rc-683 concerns TLI-to-NRHO insertion; rc-544 concerns NEA-to-NRHO duration. None targets this row’s time field.

**Verdict:** match the propulsion and timing boundary. If this is the same one-way NRO-to-polar-LLO transfer, cite the 0.5-day source value and reconcile the stored 0.01 yr; otherwise define and source the different duration. Preserve the current value pending that match; no replacement inferred. **rc-691**. Extracted: `extracted_data/r817_nrho_lunar_orbit_transfer_duration.csv`.

## R818 — economicspace worksheet citation gaps (2026-11-16)

- **economicspace_outbound_dv_floor_code_current_2026**: at fetched economicspace origin/main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, `modules/calc.py` lines 3573-3579 apply a 3,000 m/s lower clamp to outbound delta-v before the configured 20,000 m/s ceiling. The code comment says, “The 3,000 and 300 m/s floors are model safeguards, not typical leg requirements, and have no source.”
- **economicspace_outbound_dv_floor_verification_sheet_code_current_2026**: `campaign/verification_sheet.py` lines 2363-2367 register worksheet input I54=3,000 m/s and cite the model function: “the outbound leg is floored before anything else touches it.” That input does not carry the code comment's safeguard and no-source scope.
- The write-free worksheet check builds the 2018 DT case (calc 1.26.0; frozen Stage 2 1.12.0 and Stage 3 0.5.0) and reports 85 inputs marked NEED BACKING; I54 is among them. The check ran on the local economicspace prototype checkout with its opt-in Rust path unset; the worksheet file is byte-identical to fetched origin/main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`. Applied rc-387 records the code-comment scope for both floors; open rc-633 targets return input I55 only; open rc-459 covers the separate 20,000 m/s ceiling.
- The same check flags I4=6,578.14 km NEED BACKING. Open rc-356 already tracks the missing attribution for the 6,378.14 km Earth radius plus the 200 km LEO convention. Fetched origin/main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7` has worksheet SHA-256 `27889e81536288cffa5fc5a2500691254e0f03894b9eb01aa824530b528a5e15`; the I4 description still omits the IERS and NASA sources. No reference-orbit value changed.

**Verdict:** carry the model-safeguard and no-source status into worksheet I54 and show which cases bind or the sensitivity to the floor. Preserve 3,000 m/s pending a trajectory-matched basis; no numeric replacement inferred. **rc-692**. Extracted: `extracted_data/r818_outbound_dv_floor_worksheet_scope.csv`. For the rc-356 recheck, see `extracted_data/r818_leo_radius_worksheet_gap_recheck.csv`.


`spacecost_xenon_thruster_specific_mass_current_2026`: at Spacecost origin/main `a401930efe30aaad01aafd2b3cb332ad0438c841`, the Xenon row still assigns 54.0 kg/N and `spacecost/propellants.py` still labels the basis “NEXT-C 12.7 kg / 236 mN.” `economicspace_xenon_specific_mass_verification_sheet_current_2026` still maps that input to I56; the hardware mass boundary remains unresolved. **rc-656** remains open. Existing extraction: `extracted_data/r786_xenon_thruster_mass_per_thrust_citation.csv`.

## R824 — Mission-duration current worksheet input recheck (2026-11-17)

- **economicspace_max_mission_duration_verification_sheet_code_current_2026**: the current 2026-11-16 best-case worksheet maps the 25-year cap to I96 and marks it NEED BACKING. **economicspace_max_mission_duration_code_current_2026** records CalcConfig.max_mission_duration_yr at modules/calc.py line 442; the setting remains an eligibility cap with no source setting the 25-year limit. Earlier archived check I54 is the same setting.
- **Verdict**: keep rc-583 open and carry the cap scope into current I96 as well as archived I54; no numeric replacement inferred.
- Extracted: extracted_data/r824_mission_duration_live_sheet_i96.csv.

## R825 — Current delivery-chain and delta-v worksheet inputs (2026-11-17)

- The current best-case sheet maps the model's outbound and return delta-v floors to I59=3,000 m/s and I60=300 m/s, both NEED BACKING. The previous archived sheet references I54/I55 for the same safeguards. **rc-692** and **rc-633** now point to the current cells; applied **rc-387** covers the code comments but does not supply mission-specific floor values.
- Current lunar_surface I20=4,050 m/s is formed in Spacecost's `DELIVERY_CHAINS` from LEO→TLI=3,150 m/s plus TLI→low lunar orbit (LOI)=900 m/s. Spacecost delta-v rows 14 and 21 cite Apollo data; Orloff's NASA SP-2000-4029 burn tables report TLI cutoffs around 3.04-3.20 km/s and LOI cutoffs around 889-922 m/s. I20 is flagged NEED BACKING because the worksheet names the chain but omits the component source trail. This is distinct from the 6,100 m/s LEO→lunar-surface composite, which also includes powered descent. **rc-697** records the worksheet citation gap; no numeric replacement inferred.
- Extracted: `extracted_data/r825_live_sheet_delivery_dv_inputs.csv`.

## R862 — Krypton Hall archive locator check (2026-11-17)

- **economicspace_current_bestcase_verification_sheet_2026**: pp. 24–25 map I91 to 3-year thrust time and I92/I93 to Iodine (Hall / gridded) efficiency 0.45 and specific mass 60 kg/N.
- **economicspace_krypton_hall_frozen_propellant_row_current_2026**: the frozen `spacecost-0.5.0` Krypton (Hall) row still stores 2,000 s, 0.45 and 35 kg/N without performance-source scope for those selections.
- Verdict: the current sheet no longer selects Krypton; the archived row remains a citation gap. Keep **rc-584** and **rc-625** open for the historical row, with no numeric replacement inferred. Extracted: `extracted_data/r862_krypton_hall_current_sheet_locator_check.csv`.

## R865 — Spacecost low-lunar-orbit return TEI scope (2026-11-17)

**spacecost_lunar_surface_delivery_chain_current_2026** records Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`; `delivery.py` labels `_LLO_TEI_DV_M_S=850.0` untabulated and adds it to the 1,850 m/s lunar-surface-to-LLO ascent for a 2,700 m/s return downleg. Spacecost `CITATIONS.md` has no NTRS 19900016723 entry. **nasa_ntrs_19900016723_lctv_return_delta_v**, Table 4B (printed p. 25), gives “Trans-Earth injection 0.915 km/sec” and “Mid-course correction 0.060 km/sec” for an Apollo-based 200-km lunar-orbit to 400-km Earth-orbit return; printed p. 26 totals 0.975 km/s. The report’s next phase returns the crew from Earth orbit in a separate ACRV atmospheric-entry leg. This is a different endpoint from Spacecost’s return to Earth’s surface and does not establish 850 m/s. Verdict: cite an endpoint-matched trajectory or retain 850 m/s as a scenario with sensitivity; no numeric replacement inferred. **rc-741**. Extracted: `extracted_data/r865_lunar_llo_tei_return_comparator.csv`.

## R876 — Aerozine-50/NTO performance bibliography scope (2026-11-18)

At Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, the Aerozine-50/NTO row stores isp_vac_s=314.5 s and attributes the AJ10-137 rating to Boyce and injector measurements to Cuffe & Jacobs. **boyce_aj10_oral_history** (p. 3) says “specific impulse (Isp) of 314.5” and gives an area ratio of 62.5:1. **cuffe_jacobs_1970** (p. 32) reports “mean value of Isp of 312.8 sec with one thrust chamber and 311.4 sec with another”; the report allocates 0.2 s of AEDC measurement uncertainty. Spacecost CITATIONS.md §2 contains neither full reference. Boyce supports the rated 314.5 s figure; Cuffe & Jacobs supply injector-level measurements as a comparator. Applied rc-156 corrected the prior 320 s entry; open rc-676 and rc-678 cover component densities, not this bibliography gap. Verdict: add both full references and identify their separate scopes; retain 314.5 s, with no numeric replacement inferred. **rc-754**. Extracted: `extracted_data/r876_spacecost_aerozine50_bibliography_gap.csv`.

## R877 — ALICE flight-performance citation scope (2026-11-18)

At Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, the Metal / water (ALICE) row stores Isp=210 s and groups the ideal and static-test values with a Risha et al. (2014) citation. Spacecost CITATIONS.md §2 has no full entries for Risha et al. or Pourpoint et al. (2012). **pourpoint_2012_alice_feasibility**, §7, states: “the peak Isp of 210 s calculated from the ground test data is a good estimate for the flight Isp”; §7 identifies the demonstration flight as August 7, 2009. **risha_2014_alice_jpp**, Sec. I p. 2 and Table 7 p. 8, supports the ideal 207/230 s values and static-test values of 56/83/133 s. The 210 s is a ground-test-derived flight estimate, not a direct in-flight Isp measurement. Verdict: add both full bibliography entries and separate their source-to-claim scope; clarify the 210 s estimate while retaining the stored value. No numeric replacement inferred. **rc-755**. Extracted: `extracted_data/r877_spacecost_alice_citation_scope.csv`.

## R878 — PRISMA/LMP-103S flight-citation scope (2026-11-18)

At Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, the Green monopropellant note says “the Swedish LMP-103S equivalent flew earlier on PRISMA (2010)” but supplies no source marker. Spacecost CITATIONS.md §2 has no PRISMA or LMP-103S entry. **mulkey_cardiff_2024_green_propulsion_assessment**, PDF p. 10, calls PRISMA a 2010 launch and says its HPGP system “was a secondary mission objective”; PDF p. 11 labels LMP-103S in the PRISMA propulsion schematic. The report supports the historical comparison only; it does not bear on the separate 235 s ASCENT / AF-M315E entry, already attributed to Spores et al. Verdict: add the full NASA GSFC assessment entry and cite it on the PRISMA clause; retain all propulsion values. **rc-756**. Extracted: `extracted_data/r878_spacecost_prisma_lmp103s_citation.csv`.

## R879 — Mercury-ion flight attribution and performance basis (2026-11-18)

At Spacecost main a401930efe30aaad01aafd2b3cb332ad0438c841, the Mercury ion (RETIRED) row stores isp_vac_s=3000 s and says “SERT-II (1970) and ATS-6 flew mercury ion engines.” Spacecost CITATIONS.md §2 has no SERT-II or ATS-6 entry. **kerslake_1970_sert_ii_flight_performance**, PDF p. 1 abstract, calls SERT II’s hardware a “15-cm diameter mercury electron bombardment ion thruster,” reports launch on February 3, 1970, and gives “specific impulse is about 4200 sec” at about 850 W and 28 mN. **worlock_1975_ats6_cesium_engine_experiment**, NTRS abstract, identifies “cesium bombardment ion thrusters” used for ATS-6 stationkeeping; this is a different propellant from SERT II’s mercury. Verdict: correct and cite the mission-to-propellant mapping (**rc-757**); decide whether 3,000 s is an intentionally conservative generic selection or should represent the reported SERT-II operating point (**rc-758**). No numeric replacement inferred. Extracted: `extracted_data/r879_spacecost_mercury_ion_scope.csv`.

## R880 — Spacecost PPT flight-history citation gap (2026-11-18)

- Backings: Spacecost `reference/propellants.csv`, row `PPT (PTFE pulsed plasma)`; `CITATIONS.md` §2; NASA/JPL TM 33-630; NASA NTRS 20030025690; NASA Science EO-1 mission page.
- Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841` stores `first_flight=1968` and the note “the oldest electric propulsion in service (LES-6, 1968; EO-1, 2000).” A complete read of `CITATIONS.md` §2 has no PPT, LES-6 or EO-1 entry.
- Hamidian & Dahlgren, JPL Technical Memorandum 33-630, printed p. 1, Introduction: “used successfully in 1968 on the LES-6 station keeping satellite”; printed p. 2 describes the solid Teflon propellant bar.
- Zalawski et al., “On-Orbit Testing of the EO-1 Pulsed Plasma Thruster,” PDF p. 1 abstract, reports more than 26 hours and 96,000 pulses of EO-1 pitch control. Table 1 p. 2 lists 8% efficiency, matching the stored 0.08, and 650–1,400 s as-flown specific impulse for the EO-1 hardware. NASA Science’s EO-1 mission page lists a Nov. 21, 2000 launch. The report is already hosted as `zalawski_benson_smernan_hoskins_2002_eo1_ppt_on_orbit_testing`.
- **Verdict:** Add full bibliography entries and cite each flight claim to the matching source. Cite the 8% efficiency to the EO-1 flight unit; the table’s Isp range is a comparator for the row’s 1,000 s, not a generic operating point. The report does not establish the “order below Hall” comparison or the claim that efficiency explains PPT’s limited role; source or qualify them. Define and source “oldest electric propulsion in service” or remove/qualify it. Retain current values; no numeric replacement inferred. **rc-759**. Extracted: `extracted_data/r880_spacecost_ppt_flight_history.csv`.

## R881 — Spacecost methalox flight-history citation and scope (2026-11-18)

- **Backings:** Spacecost `spacecost/propellants.py`, methalox row; `CITATIONS.md` §2 Propellants and propulsion.
- At Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, line 745 stores `first_flight=2023` with the uncited comment “Zhuque-2, first methalox vehicle to orbit (Jul 2023).” Section 2 cites Kim, Jung & Kim for methalox Isp but does not map this flight-history claim.
- **landspace_2023_zhuque2_first_orbit**, About Us, “Milestones,” records Mission F1’s first launch in 2022. “New Power” and “Milestones” describe Mission F2 as successfully completed in 2023 and call it “the world’s first LOX/LCH4 rocket to reach orbit.” The source distinguishes the first launch from the first successful orbital use.
- **Verdict:** Add a full bibliography entry and cite the flight-history claim. Define whether `first_flight` means first launch attempt or first successful orbital use; retain 2023 only if the latter is intended. No numeric replacement inferred pending that definition. **rc-760**. Extracted: `extracted_data/r881_spacecost_methalox_flight_history.csv`.

## R882 - Spacecost HTP/RP-1 flight-history citation and event identity (2026-11-18)

At Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/propellants.py` line 1059 stores `first_flight=1969` with the comment `Black Arrow R1`; `reference/propellants.csv` repeats 1969 and says Black Arrow flew HTP/kerosene to orbit in 1971. `CITATIONS.md` Section 2 has no entry mapping either flight-history claim. **rc-525** remains scoped to the separate 320 s vacuum-Isp basis.

**uksa_2020_black_arrow_history**, About Black Arrow, says the “first trial in 1969” and that Prospero was orbited in October 1971; it describes HTP/kerosene engines as earlier technology context. **wight_aviation_museum_black_arrow_history**, History and launch chronology, identifies Black Arrow's fuel as RP-1/kerosene and HTP, with R0 in 1969, R1 in 1970, and R3 placing Prospero in orbit in 1971. **english_heritage_2007_high_down_black_arrow_chronology**, printed p. 27, dates R1 to 4 March 1970; its p. 9 text and p. 27 chronology also give a conflicting 1968 first-launch date, so they are not used to establish R0's year.

**Verdict:** Add complete bibliography entries and map the history citations to the Black Arrow claim. Define `first_flight`: 1969 is the first trial/R0, 1970 is R1, and 1971 is the first orbital success/R3. If the field means first launch attempt, retain 1969 and correct the comment to R0; if it means first successful orbital use, use 1971/R3. No numeric replacement inferred pending that definition. **rc-761**. Extracted: `extracted_data/r882_spacecost_black_arrow_flight_history.csv`.

## R883 - Spacecost HTP monopropellant first-flight event and citation (2026-11-18)

At Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/propellants.py` line 1024 and `reference/propellants.csv` line 13 store `first_flight=1949` for HTP monopropellant; the note does not name the historical event behind this year. `CITATIONS.md` Section 2 cites Hitt et al. for HTP Isp limits but has no source mapped to the flight date.

**science_museum_group_dehavilland_super_sprite_rocket_engine**, Science Museum Group Collection Online object 1962-104, says the complete Super Sprite engine was “first fired in 1949” and “flight trials began in 1951.” The page describes thrust from catalytic hydrogen-peroxide decomposition; it does not identify the Super Sprite as Spacecost's chosen date anchor.

**Verdict:** Add a source and define what `first_flight` means for this row. If 1949 refers to the Sprite, it is the first firing date; the record places flight trials in 1951. Keep 1949 only if a different, sourced event establishes that year, or label it as a firing/development date. No numeric replacement inferred while the row's intended historical event is unspecified. **rc-762**. Extracted: `extracted_data/r883_spacecost_htp_monoprop_first_flight.csv`.

## R884 — Spacecost hydrazine arcjet chronology and citation gap (2026-11-18)

- **spacecost_hydrazine_arcjet_flight_history_code_current_2026** and **spacecost_hydrazine_arcjet_flight_history_data_current_2026**: at Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/propellants.py` line 1298 pairs `first_flight=1993` with “Telstar 401 / A2100 MR-510”; lines 1315-1316 say the MR-510 class flew on A2100 communications satellites since 1993. `reference/propellants.csv` line 23 repeats the date and pairing.
- **spacecost_propellants_citations_section_current_2026**: `CITATIONS.md` §2 lists Morren & Curran, NASA TM-105149 / AIAA-91-2228, for hydrazine arcjet performance and Isp, but no flight-history source for the 1993 and MR-510/A2100 clauses.
- **curren_byers_1994_nasa_hydrazine_arcjets_telstar401**: the NASA NTRS abstract says “First generation, kW-class arcjets are now operational for NSSK on the Telstar 401 satellite launched in December of 1993.” NTRS metadata identifies Curren and Byers, NASA-TM-106695 / AIAA 94-2463, and records “Work of the US Gov. Public Use Permitted.”
- **hoskins_et_al_2013_aerojet_ep_flight_experience**: Hoskins et al., IEPC-2013-439, printed p. 2, say “The first ever hydrazine arcjet was launched in 1993” on Telstar 401, then call MR-510 “A subsequent upgrade to the arcjet system” that flies on Lockheed Martin A2100 spacecraft.
- **lockheed_martin_2006_amc1_first_a2100_launch**: Lockheed Martin's release identifies AMC-1 as the first A2100 satellite and gives its launch as September 8, 1996.

**Verdict:** Cite the 1993 first-generation Telstar 401 flight and distinguish it from the later MR-510/A2100 system. Retain 1993 only as the hydrazine-arcjet class's first flight; if the field is intended to date the MR-510/A2100 pairing, define that scope and use a sourced date. No numeric replacement inferred. Keep Morren & Curran for the Isp evidence. **rc-763**. Extracted: `extracted_data/r884_spacecost_hydrazine_arcjet_flight_history.csv`.

## R885 — Spacecost water-propulsion flight-history citation and scope (2026-11-18)

- **spacecost_water_resistojet_flight_history_code_current_2026** and **spacecost_water_resistojet_flight_history_data_current_2026**: Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `spacecost/propellants.py` line 1225 sets `first_flight=2022` and comments “HYDROS-C (Tethers Unlimited), Momentus Vigoride, Pale Blue.” Lines 1242–1254 describe HYDROS-C, Vigoride and Pale Blue as examples and attribute AQUARIUS on-orbit performance to Asakawa et al. `reference/propellants.csv` row 20 repeats 2022 and calls HYDROS-C an ISS deployment.
- **economicspace_water_resistojet_stage3_row_current_2026**: the frozen Stage 3 row 20 carries the same `first_flight=2022` value and example note.
- **spacecost_propellants_citations_section_current_2026**: `CITATIONS.md` §2 lists an AQUARIUS performance entry, but no event-specific flight-history source for `first_flight` or the named systems.
- **asakawa_aquarius_onorbit_2024**: the hosted paper title page (printed p. 274) and J-STAGE article record identify Sekine, Ataka, Moriai et al., *On-orbit Performance Evaluation of AQUARIUS: a Water Resistojet Propulsion System during Initial Flight Operation of a 6U CubeSat EQUULEUS*, Trans. JSASS 67(5), 274–284 (2024). The record states “Copyright © 2024 The authors” and CC BY 4.0. Table 3 (printed p. 282) gives AQUARIUS Isp 91.7 ± 1.0 s (DV1) and 90.3 ± 3.0 s (TCM1); the abstract reports about 6 mN and under 14 W. Spacecost’s `CITATIONS.md` and inline note misattribute this paper to Asakawa et al. The paper describes the first water-propelled deep-space orbit transfer on EQUULEUS.
- **jaxa_kibo_aqt_d_water_resistojet_deployment_2019**: JAXA reports AQT-D deployed from Kibo on 2019-11-20 and describes a “resistojet thruster module that uses 1U size of water as propellant” (page lines 37, 52–56). This establishes a demonstration deployment date; it does not report a measured firing event.
- **nasa_ptd1_hydros_c_water_electrolysis_2021**: NASA dates PTD-1’s launch to 2021-01-24 and says HYDROS-C splits water into hydrogen and oxygen, then generates thrust by combustion; NASA calls this the first spacecraft demonstration of water-based electrolysis propulsion (page lines 279–281).
- **momentus_2023_vigoride5_water_met_first_orbit_raise**: Momentus reports Vigoride-5’s first orbital raise with its distilled-water microwave electrothermal thruster on 2023-05-08, while the same release dates the Vigoride-3 mission launch to May 2022 (opening paragraph and paragraph beginning “Momentus has flown three…”).
- **pale_blue_2023_water_resistojet_inorbit**: Pale Blue says EYE launched on 2023-01-03 and its water-vapor resistojet first operated on 2023-03-03 (page lines 20, 25).
- **jaxa_raise3_kir_failed_launch_2022**: JAXA identifies Pale Blue’s KIR payload as an integrated water resistojet and ion thruster (lines 443–451) and says the RAISE-3 launch failed on 2022-10-12 (line 332).
- **jaxa_2022_artemis1_equuleus_launch_record**: JAXA’s launch record lists EQUULEUS on Artemis I on 2022-11-16 (line 131), dating the deep-space AQUARIUS demonstration.

**Verdict:** Correct the AQUARIUS bibliography identity to Sekine et al. and add event-specific flight citations. Define `first_flight`: if it means first flight/deployment of a water-resistojet demonstration, JAXA documents AQT-D in 2019; if it means successful in-space operation or deep-space transfer, state that event separately. Classify HYDROS-C as electrolysis propulsion, map Vigoride to its water MET, and date Pale Blue EYE’s flight and operation to 2023. No replacement year inferred until the event definition is specified. **rc-764**. Extracted: `extracted_data/r885_spacecost_water_resistojet_flight_history.csv`.

## R887 — Spacecost surface-to-LEO ascent delta-v citation scope (2026-11-18)

`spacecost_surface_to_leo_ascent_code_current_2026` records Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`: `reference/delta_v_segments.csv` stores 9,400 m/s for “surface → LEO ascent” and says “Textbook value including gravity + drag losses (Curtis 'Orbital Mechanics for Engineering Students')”; `spacecost/deltav.py` carries the same row. The registry entry `curtis_orbital_mechanics_engineering_students` remains `registered_not_pulled`, and the upstream note gives no edition, page or launch/orbit/loss assumptions.

`beaurain_et_al_2003_earth_to_orbit_rocket_propulsion_ntrs20030066115`, NASA NTRS record abstract, says overcoming gravity and “high levels of atmospheric drag” is required for an Earth parking-orbit speed of about 9 km/s. This supports the scale and loss categories, not the exact 9,400 m/s. Closed **rc-060** corrected a false NASA SP-125 attribution but did not verify the Curtis page or the stored value. **Verdict:** identify the Curtis edition/page or give an auditable ascent delta-v derivation and define its target orbit and loss boundary; keep 9,400 m/s pending a matched basis. No replacement inferred. Open **rc-766**. Extracted: `extracted_data/r887_surface_to_leo_ascent_dv_citation_scope.csv`.

## R888 — Spacecost ssoBFT citation-policy gap (2026-11-18)

At Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `reference/delta_v_segments.csv` row 6 stores 6,500 m/s for “LEO → average NEA” and compares the NEA median in SsODNet ssoBFT (8.88 km/s); row 7 stores 8,500 m/s for “LEO → hard NEA” and cites the ssoBFT main-belt fifth percentile (8.49 km/s) and NEA median (8.88 km/s). `CITATIONS.md` §1 says the listed catalog sources “none ... feeds any table here,” and §3 Delta-v segments omits Berthier et al. (2023). The README “Citations and licence” section repeats that no table source imposes a citation condition and says none of the three sources “is here.” The official IMCCE ssoBFT documentation, “Usage and citation,” asks for citation of Berthier et al. (2023) for any use of the table; the official citation record gives DOI 10.1051/0004-6361/202244878. The article is already registered as `berthier_2023_ssodnet`; the official service documentation is registered as `imcce_ssodnet_orbital_metadata_api`. Applied **rc-015** corrected the average-NEA attribution and called 6.65 km/s a peak; applied **rc-230** corrected the hard-NEA accessibility label. Neither changes the bibliography omission or repeated policy statements. **Verdict:** add the requested article citation and reconcile both policy statements with the two NEA notes; no delta-v replacement inferred. Open **rc-767**. Extracted: `extracted_data/r888_spacecost_ssobft_citation_policy_gap.csv`.

## R890 — Spacevalue Mars-orbit destination-note citation trail (2026-11-18)

- `dra5_2009_human_exploration_of_mars`: NASA/SP-2009-566, PDF p. 36 (printed p. 22), states “At Mars, the vehicles are inserted into a 1-sol orbit (250 km × 33,793 km).” The same source is extracted in `extracted_data/r115_dra5_vs_spacecost_mars_rows.csv`.
- `spacevalue_mars_orbit_note_citations_code_current_2026`: at Spacevalue main `80ec7549164fc1ed6c800ab0ef6205cde08ae9fd`, `catalog.py` sets `_MARS_1SOL_ORBIT_KM = (250, 33_793)` and names “NASA DRA 5.0” in the note, but gives no pinpoint page; `_MARS_200KM_CAPTURE_M_S = 2_100` is printed as the same-arrival circularization comparison without a source or linked derivation. `CITATIONS.md` has no NASA DRA 5.0 bibliography entry.
- `spacecost_mars_moi_200km_comparator_current_2026`: at Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `reference/delta_v_segments.csv` row 30 gives a two-body Hohmann arrival `v_inf = 2.65 km/s` and compares 2.10 km/s to circularize into a 200-km orbit; row 29 says the 2,100 m/s TEI row is not a DRA 5.0 figure. Spacevalue’s generated note does not point to this calculation.
- Verdict: the DRA altitude pair is source-backed, but Spacevalue lacks the pinpoint bibliography and attribution path for its Mars-orbit context note. This is distinct from `rc-693` (economicspace worksheet inputs), applied `rc-073` (Spacecost TEI row), open `rc-604` (GTO plane basis), and applied `rc-177` (GEO coplanar burn). Preserve constants and destination prices; no numeric replacement inferred. `rc-769`.
- Extracted: `extracted_data/r890_spacevalue_mars_orbit_note_citation_gap.csv`.

## R892 — Spacevalue cislunar and lunar-surface destination-note citations (2026-11-18)

`spacevalue_cislunar_lunar_destination_notes_current_2026` — At `spacevalue/catalog.py` lines 393–400, the cislunar note prints 3,600 m/s as “TLI + NRHO insertion”; the lunar-surface note prints a 4,050 m/s TLI + LOI leg and 2,050 m/s powered descent. Neither note identifies a source or source figure. `spacevalue/CITATIONS.md` lines 3–6 says the notes identify each value’s source and figure; the file has no Apollo SP-4029, NASA-CR-195527, or Benson et al. 2025 citation.

`spacecost_cislunar_nrho_depot_row_current_2026` — Spacecost’s LEO-to-cislunar-NRHO row stores 3,600 m/s and describes an approximate cross-study sum: NASA-CR-195527 gives 3,140 m/s for a 185 km, 33-degree parking orbit and four-day lunar transfer (printed p. 3, section 2.3.1 and Table 2.1); Benson, Asher & Reese (2025) gives “400–450 m/s from TLI to NRHO” (slide 5). Their 3,540–3,590 m/s sum is context from different trajectories, not a matched transfer.

`spacecost_lunar_surface_delivery_chain_current_2026` — The lunar-surface chain composes 3,150 m/s TLI and 900 m/s LOI for 4,050 m/s, then a 2,050 m/s descent. `sp4029_apollo_by_the_numbers` records TLI cutoffs of about 3,040–3,200 m/s (printed pp. 55, 113, 135), LOI cutoffs of 889–922 m/s (printed pp. 56, 94, 114, 185, 213, 267), and Apollo 15/16/17 descent cutoffs of 2,076.9, 2,043.0 and 2,041.5 m/s (printed pp. 213, 241, 267).

**Verdict:** The source trail exists in Spacecost and General_Research, but the Spacevalue destination notes omit it under their citation convention. Open `rc-771` for these downstream notes. Applied `rc-357` covers the Spacecost cross-study composite; open `rc-683` covers the separate TLI-to-NRHO component-row attribution. Neither targets the Spacevalue note. No replacement values inferred. Extracted data: `extracted_data/r892_spacevalue_cislunar_lunar_note_citation_gap.csv`.

## R895 — MPD propellant performance claims lack source attribution (2026-11-18)

- `spacecost_mpd_propellant_row_citation_code_current_2026` [T4]: At Spacecost main `a401930efe30aaad01aafd2b3cb332ad0438c841`, `_THRUSTER_SYSTEMS` assigns MPD 40 kg/N and 0.40 efficiency; the MPD table row stores 4,000 s Isp. Its note says “Ground-tested at Princeton and by RIAME (Moscow) at 100+ kW” but identifies no study, test article or figure. CITATIONS.md §8 assigns each propellant's citations to its row notes.
- `economicspace_stage3_spacecost_0_14_0_mpd_propellant_row_2026` [T4]: Economicspace main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7` frozen Stage 3 row 41 (pipeline 1.23.6; catalog_date 2026-10-17) repeats the same values and test claim.
- `polk_et_al_2024_lithium_mpd_thruster_iepc_2024` [T2]: Polk et al., IEPC-2024-841, p. 2, reports a Princeton lithium test facility rated up to 100 kWe and lists lithium MPD key parameters of 4,000-7,000 s, over 60% efficiency, and 2-2.5 kg/kWe for thruster plus power processing at 500 kWe-1 MWe. Page 6 summarizes MAI results: 150 kW at 44% and 3,724 s; 200 kW at 50% and 4,240 s. The paper names Moscow Aviation Institute (MAI), not RIAME.

Verdict: Polk et al. provide a traceable lithium-MPD performance history that can inform the Isp and high-power test notes, but do not directly substantiate the code's 40 kg/N specific-mass input or identify a RIAME test. The reported measurements and KPPs also use different operating points and boundaries from the generic 4,000 s / 0.40 row. Open `rc-774` for Spacecost and `rc-775` for the frozen Economicspace export; cite the exact test configuration and retain unsupported inputs as scenarios until like-for-like support is identified. Extracted: `extracted_data/r895_mpd_propellant_citation_gap.csv`.

## R906 — Economicspace Apollo SP-4029 reference missing from its bibliography (2026-11-18)

- **economicspace_apollo_sp4029_bibliography_gap_code_current_2026**: At Economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, modules/calc.py line 2873 attributes the 2,050 m/s Apollo 15–17 descent to NASA SP-4029. campaign/verification_sheet.py lines 824–828 also names SP-4029 for the Apollo descent row notes. CITATIONS.md identifies itself as the authority for references (lines 8–15), but contains no Apollo, Orloff, or SP-4029 entry.
- **sp4029_apollo_by_the_numbers**: General_Research registers Orloff’s Apollo by the Numbers: A Statistical Reference (NASA SP-2000-4029; NTRS 20010008244) and its word-coordinate-verified mission tables.
- **Upstream field**: Economicspace DV_NRHO_TO_LUNAR_SURFACE_KM_S descent component and its verification-sheet source note.
- **Verdict**: rc-786 requests the complete Apollo SP-4029 bibliography entry in CITATIONS.md. The 2.050 km/s value is unchanged.
- **Extracted data**: extracted_data/r906_economicspace_apollo_sp4029_bibliography_gap.csv.

## R927 — Spacecost iodine Isp citation scope (2026-11-18)

`spacecost_iodine_isp_row_current_2026` — At Spacecost main commit `a401930efe30aaad01aafd2b3cb332ad0438c841`, `reference/propellants.csv` line 19 stores `isp_vac_s=2,000 s`. The row note cites Rafalskyi et al. for iodine electric propulsion’s first in-orbit flight and explains that the US$60 figure is a total propellant cost without a stated mass; it does not cite the Isp.

`economicspace_current_bestcase_verification_sheet_2026` — Supplied `verification_sheet.pdf`, p. 39, maps I62 to Isp for the Iodine (Hall / gridded) row and repeats the row note as the basis. I62 is not separately marked NEED BACKING.

`nasa_tm_2015_218829` — Printed p. 19 identifies the Busek iodine Hall full-scale system’s “high thrust (Isp ~2,000 s)” target. This is a target for that Hall system, not a measured value or a general gridded-thruster result.

**Verdict:** Open `rc-807` to add this value-specific citation and label 2,000 s as a high-thrust scenario target; retain the number pending a matched operating-point basis. Keep Rafalskyi for flight history and the total-cost caveat. No replacement inferred. Extracted data: `extracted_data/r927_spacecost_iodine_isp_citation_scope.csv`.

## R928 — Spacecost iodine density source (2026-11-18)

`spacecost_iodine_density_row_current_2026` — At Spacecost main commit `a401930efe30aaad01aafd2b3cb332ad0438c841`, `reference/propellants.csv` line 19 stores `density_kg_per_L=4.93`. Its note says iodine is stored as a solid at ambient pressure and repeats `ρ 4.93 kg/L`; its listed citations address flight history and price, not density. `CITATIONS.md` §2 line 106 lists the flight-history and market references.

`economicspace_current_bestcase_verification_sheet_2026` — Supplied `verification_sheet.pdf`, p. 39, maps I63 to iodine `tank_mass_frac` and repeats the density note without a named density source.

`who_2020_iodine_drinking_water_density` — Table 1.1, printed p. 2, reports solid iodine density as “4.93 g/cm3 at 25 °C.” This supports solid material density, not a loose-packed reservoir density.

**Verdict:** Open `rc-808` to cite the material-density value with its reference condition and clarify that the model uses solid iodine density. Retain 4.93 kg/L; no replacement inferred. Extracted data: `extracted_data/r928_spacecost_iodine_density_scope.csv`.

## R931 — Spacecost constant and bibliography citations applied upstream (2026-11-18)

spacecost 7ea729fb33a3cf37daa86b8baa6aa51b94a8ac98 (PR #45, package 0.17.2, data contract 1.26.1 unchanged). CITATIONS.md and comments; `units.py` and `delivery.py` parse to the same ASTs as a401930 and `tools/refresh_reference.py --check` reports `reference/` up to date.

- rc-667, rc-668, rc-669: `bipm_1901_3rd_cgpm_standard_acceleration_gravity`, `nist_hb133_2026_appendix_e_volume_conversion`, `thompson_taylor_2008_nist_sp811_si` and `nist_sp959_2018_codata_constants` are cited where the constants are set. Computed here: 42 × 3.785411784 in IEEE double is 158.98729492799998, one ulp below the stored 158.987294928, so the barrel stays the written-out exact decimal.
- rc-739: `dec_braun_2006_approximate_ablative_tps_sizing_tool` is listed; `DOWNLEG_TPS_FRAC` is called a scenario with its cargo-plus-capsule denominator and Table 2's thickness sensitivity.
- rc-753, rc-754, rc-783, rc-785: full entries for `navard_1993_modelling_early_failures_space_station_freedom`, `jacklin_2019_small_satellite_mission_failure_rates`, `boyce_aj10_oral_history`, `cuffe_jacobs_1970`, `stackpoole_2013_pica_pica_x_postflight_eval` and `zero_bo_off_2025`, each with the scope its candidate names.
- rc-805, rc-806: the two 0.17.1 comparator groups are one row per source with titles and links.

Verdict: all ten closed as applied. Extracted data: none new.

## R933 — Spacecost propellant-density and flight-record citations applied upstream (2026-11-18)

spacecost 9c7c6b2b4e213e647089976227bc5e5dc6333721 (PR #46, package 0.17.3, data contract 1.26.1 to 1.26.2). Notes, comments and CITATIONS.md only. Compared here column by column against 7ea729f: in all six reference tables and the summary sample only `pipeline_version` and `notes` differ. Rebuilt on the recorded platform (Python 3.13, numpy 2.5.4, pandas 3.1.1).

- rc-673, rc-675, rc-676, rc-677, rc-678, rc-808: component densities cited with their conditions to `imo_msc420_2016_methane_liquid_density`, `dodm_4145_26_2008_storable_propellant_density_table`, `nasa_ntrs_20030020732_98pct_h2o2_density`, `arnett_1969_nasa_tm_x53859_aerozine50_properties` and `who_2020_iodine_drinking_water_density`. UDMH's third decimal is stated as unsourced; Aerozine-50's 0.903 as the top of the specific-gravity range.
- rc-807: iodine's 2,000 s is labelled a scenario on `nasa_tm_2015_218829`'s Busek target.
- rc-757, rc-759, rc-755, rc-683: corrected notes cite `kerslake_1970_sert_ii_flight_performance`, `worlock_1975_ats6_cesium_engine_experiment`, `hamidian_dahlgren_1973_les6_ppt_report`, `zalawski_benson_smernan_hoskins_2002_eo1_ppt_on_orbit_testing`, `nasa_science_eo1_mission_page`, `pourpoint_2012_alice_feasibility`, `risha_2014_alice_jpp` and `benson_asher_reese_2025_fast_transfer_nrho_presentation`.
- rc-756, rc-698, rc-670: `mulkey_cardiff_2024_green_propulsion_assessment`; `berry_et_al_2021_contact_with_bennu_osirisrex_tag_sample_collection`, `esa_2024_philae_harpoon_failure_landing_review`, `nasa_2020_insight_hp3_mole_soil_friction_failure`, `kinnett_green_klein_lin_2022_drill_feed_msl_in_flight_failure_ams`; and `cme_comex_nymex_futures` with `iea_energy_prices_2022_product_specifications` for the heating-oil proxy.

Verdict: all fourteen closed as applied. Extracted data: none new.

## R934 — Spacecost first_flight defined and three propellant years moved (2026-11-18)

spacecost 3d140d7f7ffc7da6352b737fb3b7d32d61ac2d0a (PR #47, package 0.18.0, data contract 1.27.0), merged with the owner's approval. The owner chose the definition: `first_flight` is the first launch or flight of a vehicle using the propulsion, successful or not. Compared column by column against 9c7c6b2: only `first_flight` in three rows, `notes` in five and `pipeline_version` differ; no code reads `first_flight`.

- rc-760: methalox 2023 to 2022, `landspace_2023_zhuque2_first_orbit` (Mission F1 first launch 2022; F2 first to orbit 2023).
- rc-762: HTP monoprop 1949 to 1951, `science_museum_group_dehavilland_super_sprite_rocket_engine` (first fired 1949, flight trials 1951).
- rc-764: water resistojet 2022 to 2019, `jaxa_kibo_aqt_d_water_resistojet_deployment_2019`; the note separates `nasa_ptd1_hydros_c_water_electrolysis_2021`, `momentus_2023_vigoride5_water_met_first_orbit_raise`, `pale_blue_2023_water_resistojet_inorbit`, `jaxa_raise3_kir_failed_launch_2022` and `jaxa_2022_artemis1_equuleus_launch_record`; AQUARIUS is credited to Sekine et al. (`asakawa_aquarius_onorbit_2024`).
- rc-761, rc-763: 1969 (Black Arrow R0; `uksa_2020_black_arrow_history`, `wight_aviation_museum_black_arrow_history`) and 1993 (Telstar 401; `curren_byers_1994_nasa_hydrazine_arcjets_telstar401`, `hoskins_et_al_2013_aerojet_ep_flight_experience`, `lockheed_martin_2006_amc1_first_a2100_launch`) kept with the events named.

Verdict: all five closed as applied. Extracted data: none new.

## R944 — Spacecost's NRHO depot-cost ranking needs a scoped comparison (2026-11-18)

- **benson_asher_reese_2025_fast_transfer_nrho_presentation**: slide 5 reports 400–450 m/s from TLI to NRHO; it supports the insertion range, not a cross-orbit depot ranking (rc-683).
- **whitley_martinez_2015_nro_staging_orbits**: Table 3, printed p. 4, and Table 6, printed p. 8, give NRO-to-LLO access; the paper provides no TLI-to-NRHO insertion or comparative depot-cost result (rc-683).
- **whitley_et_al_2017_global_exploration_roadmap_derived_moon_concept**: Figure 1 and the orbit insertion/transfer cost comparison on printed p. 2 report total ΔV of 1,800 m/s for DRO, 1,600 for L2 Halo, 1,500 for NRHO and 1,000 for LLO. Printed p. 3 says LLO was excluded from the remaining trade because its propellant load exceeded Orion capability, and calls NRHO the “preferred staging orbit” of the three cislunar orbits examined. NTRS record 20170004964 says “Public Use Permitted.”
- **spacecost_nrho_cheapest_depot_claim_code_current_2026**: Spacecost main @ef0120748780a519187836c655d877e3daee1a3a, reference/delta_v_segments.csv line 15 says “NRHO is the cheapest usefully-stable cislunar depot orbit”; line 21 infers “NRHO ... the cheaper depot” from the TLI-to-LLO insertion row. CITATIONS.md §3 lists the transfer/access sources but no comparative depot-ranking study.
- **Upstream rows:** TLI → NRHO insertion (450 m/s) and TLI → low lunar orbit (900 m/s).
- **Verdict:** Open rc-810 to cite and scope the comparative claim to a stated orbit set and cost criterion, or label it as an engineering judgment. No Δv values change.
- **Extracted data:** extracted_data/r944_nrho_depot_ranking_citation_scope.csv.

## R951 — economicspace worksheet scope sentences and frozen-row provenance applied upstream (2026-11-19)

economicspace fd3b3affdf2db206b13c89e49aebd89b573dd327 (PR #211, master 1.81.0; no stamp or number moves). `campaign/verification_sheet.py` citation text, three comments (`modules/calc.py` and `campaign/worked_calculation.py` parse to the same AST as before) and `campaign/stage3/PROVENANCE.md`. Measured with `--check`: default 2018 DT page NEED BACKING 84 to 83 (only I111, rc-635), `cislunar__raw__search-off` 35 unchanged; `--self-test` passes.

- Worksheet scope: rc-582 (tug Isp, dry fractions), rc-697 (lunar_surface TLI + LOI leg cited to both rows), rc-626 (frozen hydrolox row named), rc-386, 632 (M-class albedo and density), rc-637, 534 (cruise fit and half-year floor), rc-692, 633 (delta-v floors), rc-599 (deorbit), rc-696 (utility map route), rc-726 (absorption-ceiling allocations), rc-635 (Sibanye-Stillwater recognised), rc-782 (build commit in the footer).
- Comments: rc-647 (N = 1), rc-597 (100 m3 fairing fallback).
- PROVENANCE.md rows the same in every frozen set: rc-656, 657, 659, 660, 661 (spacecost half in bad5ba8), rc-630 (krypton price), rc-627 (power rows).
- Already carried at this commit, closed with no change: rc-583 (25-year cap), rc-644 (NRE overlap).
- Left open: rc-651 (FEEP indium price needs a dated procurement source; PROVENANCE names USGS as a comparator) and rc-777 (a commit column in Stage 4 outputs changes the output schema).

Verdict: 25 closed as applied. Extracted data: none new.

## R954 — Spacevalue route notes and transfer-scope corrections applied upstream (2026-11-19)

At Spacevalue main 69549f772a43d155dc27d5ae5f01f90a7e4ce996 and Spacecost main 868f42890ac97ee40a50d79f7b33863046edb0ff:

- rc-604: the GTO-to-GEO 1,836 m/s row retains 28.5° as a reference scenario; Cape Canaveral latitude and typical 28.5° LEO are comparators, not a trajectory-specific transfer plane (`nasa_nssdca_spacewarn_bulletin_613_launch_center_latitudes`; `askins_2021_sls_janaff_update`).
- rc-769: the Mars 1-sol orbit remains 250 × 33,793 km from NASA DRA 5.0 (printed p. 22, `dra5_2009_human_exploration_of_mars`); 2,100 m/s is identified as a two-body comparator at Spacecost's Hohmann arrival, not a DRA value.
- rc-771: 3,600 m/s to cislunar NRHO is identified as a cross-study benchmark (NASA-CR-195527 Table 2.1; Benson, Asher & Reese 2025 slide 5); the lunar-surface TLI, LOI and descent values cite NASA SP-4029.
- rc-810: Whitley et al. 2017 (printed p. 2, `whitley_et_al_2017_global_exploration_roadmap_derived_moon_concept`) reports 1,500 m/s for NRHO, 1,600 for L2 halo and 1,800 for DRO; LLO's 1,000 m/s is excluded from the remaining trade because the assumed Orion propellant capability cannot support it. The note limits the comparison to a crewed lunar-landing staging-orbit trade, not a depot-cost ranking.

Verdict: the citation trail and comparison scope are recorded; route values are unchanged. Extracted data: none new.

## R969 — Spacecost Xenon bibliography omits the NEXT PM1 predecessor report (2026-11-19)

- `spacecost_next_pm1_propellant_bibliography_current_2026`: Spacecost `CITATIONS.md` §2 lists Monheiser et al. (NTRS 20210018563) for NEXT-C ion Isp but has no Oleson & McGuire entry for NASA/TM-2011-216973. The current Xenon row note cites that report at pp. 37–38 for the NEXT PM1 mass/thrust proxy and labels it a predecessor rather than NEXT-C.
- `oleson_mcguire_2011_compass_enceladus_sep_stage`: §4.6.5.1 says “Mass is 12.7 kg (13.5 kg with cable harnesses)” (printed p. 37); §4.6.5.2 identifies PM1 and reports “producing 236 mN thrust” (printed p. 38). Its NTRS record is 20110007141.
- **Verdict:** add the report’s full title, NASA/TM and NTRS identifiers, official link, and NEXT PM1 scope to §2. No numeric replacement inferred. Distinct from applied rc-656, which corrected the inline value attribution and hardware comparison; rc-829 concerns the bibliography entry.
- **Extracted data**: `extracted_data/r786_xenon_thruster_mass_per_thrust_citation.csv`.

## R970 — Spacecost NEXT-C report missing from its bibliography (2026-11-19)

- `spacecost_citations_report_reference_gaps_current_2026`: At Spacecost main `868f42890ac97ee40a50d79f7b33863046edb0ff`, `CITATIONS.md` §2 lists the NEXT-C ion-Isp report NTRS 20210018563 but omits NTRS 20205005689; `spacecost/propellants.py` lines 914–925 cite the omitted report for NEXT-C mass and thrust.
- `nasa_nextc_flight_ion_system_status_2020`: Table 1 p. 4 lists 235 mN; p. 5 says the thruster “weighs approximately 14kg.” The report does not give a direct kg/N value.
- **Verdict:** open **rc-830**; add the complete AIAA 2020-3604/NTRS 20205005689 identity, official link, and locators to §2. This is a bibliography gap separate from rc-656; no numeric replacement inferred.
- **Extracted data**: `extracted_data/r786_xenon_thruster_mass_per_thrust_citation.csv`.

## R971 — Spacecost ascent comparator absent from its bibliography (2026-11-19)

- `spacecost_citations_report_reference_gaps_current_2026`: At Spacecost main `868f42890ac97ee40a50d79f7b33863046edb0ff`, `spacecost/deltav.py` lines 23–26 store a 9,400 m/s surface-to-LEO ascent scenario and cite NASA NTRS 20030066115 for the approximate gravity-plus-drag scale; `CITATIONS.md` §3 gives only a generic NTRS/JPL handbook pointer.
- `beaurain_et_al_2003_earth_to_orbit_rocket_propulsion_ntrs20030066115`: The NTRS record abstract gives an Earth-parking-orbit speed of about 9 km/s and identifies gravity and atmospheric drag; it does not establish the exact 9,400 m/s value.
- **Verdict:** open **rc-831**; add the full Beaurain et al. title, 2003 record details, official NTRS link, and abstract locator. This bibliography gap is separate from rc-766; the stored scenario remains unchanged.
- **Extracted data**: `extracted_data/r887_surface_to_leo_ascent_dv_citation_scope.csv`.

## R975 — Spacecost solar-sail milestone citations and mission scope (2026-11-19)

At Spacecost main 868f42890ac97ee40a50d79f7b33863046edb0ff, `spacecost/propellants.py` lines 1503 and 1519–1522 give IKAROS as the 2010 first flight and name LightSail 2, NEA Scout and ACS3 without source links. `CITATIONS.md` §2 has no entries for these mission milestones.

- `jaxa_ikaros_first_solar_sail_demonstration_2010`: JAXA ISAS says IKAROS “became the first in the world to successfully demonstrate a solar sail and solar power sail” (mission page, lines 78–83); launched 2010-05-21.
- `planetary_society_lightsail2_apogee_raise_2019`: The Planetary Society reports the spacecraft raised apogee by 7.2 km after sail deployment (23 Aug 2019, line 115).
- `nasa_nea_scout_status_update_2022`: NASA records separation from SLS on 16 Nov 2022 and says it had “not yet confirmed an observation of the deployed sail” (9 Dec 2022, lines 254–257). `nasa_pds_nea_scout_lost_status_2022` says contact was never established and the spacecraft was considered lost as of Dec 2022 (lines 20–24). The note’s “deployed” needs to identify spacecraft separation, not confirmed sail deployment.
- `nasa_acs3_full_sail_deployment_2024`: NASA confirmed full ACS3 sail deployment on 29 Aug 2024 (lines 252–259).

**Verdict:** open **rc-837** to add linked, pinpoint references and clarify the NEA Scout event. The registered 2017 NEA Scout paper covers the planned low-thrust mission concept, not this flight outcome. No model values changed. Extracted: `extracted_data/r975_spacecost_solar_sail_milestones.csv`.

## R980 — Spacecost bibliography entries for electric-propulsion proceedings (2026-11-19)

- **squire_etal_2011_vx200_operation_200kw_iepc154**: IEPC-2011-154, printed p. 1, reports the VX-200 at 200 kW: “72 ± 9%” efficiency, “4900 ± 300 seconds” specific impulse, and “5.8 ± 0.4 N” thrust. Spacecost cites the paper in its VASIMR note beside 4,000 s, 0.50 efficiency, and 53 kg/N.
- **squire_etal_2013_vasimr_system_mass_iepc149**: IEPC-2013-149, printed p. 1, describes a “complete VASIMR single-core spaceflight engine system” over a 50–250 kW model domain. Spacecost cites it as a system-mass comparator for the VASIMR row.
- **chang_diaz_etal_2022_vasimr_recent_progress_iepc525**: IEPC-2022-525, printed p. 1, reports a “longest firing of 88 continuous hours at 80 kW.” Spacecost cites it for VX-200SS endurance in the VASIMR note.
- **polk_et_al_2024_lithium_mpd_thruster_iepc_2024**: IEPC-2024-841, printed p. 1, reports performance “over 60% efficiency at specific impulses over 4000 s” at 500 kWe to 1 MWe. Spacecost cites it in the MPD note beside 4,000 s, 0.40 efficiency, and 40 kg/N.

Spacecost `CITATIONS.md` section 2, line 145, lists only “Manufacturer data sheets, per device” for thruster kg/N, efficiency, and scaling; it has no full entry for any of these four proceedings.

Verdict: open rc-845 for full bibliography entries with title, authors, conference, year, paper number, and stable links. This is distinct from applied rc-661 and rc-774, which address the cited values and source scope; no numeric replacement inferred. Extracted: `extracted_data/r791_vasimr_performance_mass_boundary_and_endurance_citation.csv`; `extracted_data/r895_mpd_propellant_citation_gap.csv`.

## R985 — Spacecost propulsion bibliography and sail milestones applied upstream (2026-11-19)

At Spacecost main 5ae7f70855d24c71dc54fc3a916624f325c034e8 (PR #53, 0.18.6, data contract 1.27.6; notes, comments and CITATIONS.md only), CITATIONS.md gains `oleson_mcguire_2011_compass_enceladus_sep_stage` (rc-829), `nasa_nextc_flight_ion_system_status_2020` (rc-830), `beaurain_et_al_2003_earth_to_orbit_rocket_propulsion_ntrs20030066115` (rc-831) and the four IEPC papers behind VASIMR and MPD (rc-845). The solar sail note says NEA Scout separated from SLS but its sail deployment was never confirmed, citing `nasa_nea_scout_status_update_2022` and `nasa_pds_nea_scout_lost_status_2022` beside the IKAROS, LightSail 2 and ACS3 records (rc-837). Every value column is unchanged.

Verdict: rc-829, rc-830, rc-831, rc-837, rc-845 closed as applied. Extracted data: none new.

## R986 — Spacecost propulsion and NRHO bibliography gaps (2026-11-19)

- **mirtich_1982_resistojet_large_spacecraft_systems**: NASA TM-83489, printed p. 4, gives a generic system-mass relation, “PPU = 88 percent efficient” and a “20 percent assumed allowance for structure, feed lines, etc.” Spacecost’s Water resistojet row cites it while retaining 10 kg/N and 0.75 efficiency; the paper is a comparator, not support for those water-specific values (rc-852).
- **spacecost_water_resistojet_bibliography_gap_code_current_2026**: At Spacecost main 5ae7f70855d24c71dc54fc3a916624f325c034e8, the Water row points to NASA TM-83489 p. 4, but CITATIONS.md §2 lacks its full entry.
- **whitley_et_al_2017_global_exploration_roadmap_derived_moon_concept**: Printed p. 2 compares total ΔV of 1,500 m/s for NRHO, 1,600 for L2 Halo, and 1,800 for DRO; printed p. 3 says LLO was excluded from the remaining trade because its propellant load exceeded Orion capability. These are crewed staging-orbit results, not a depot ranking or direct support for Spacecost’s 450 m/s TLI-to-NRHO row (rc-853).
- **spacecost_nrho_staging_bibliography_gap_code_current_2026**: At the same Spacecost main, reference/delta_v_segments.csv line 15 cites Whitley et al. (2017), GLEX-2017-3.2A.1 / NTRS 20170004964; CITATIONS.md §3 lines 242–244 has no entry for the paper.
- **babic_et_al_1993_extended_duration_lunar_lander**: Printed p. 3 §2.3.1/Table 2.1 gives 3,140 m/s for an 185 km, 33° parking orbit and a four-day lunar transfer. Spacecost’s 3,600 m/s LEO-to-cislunar-NRHO row uses it as a TLI comparator, not a matched NRHO trajectory (rc-854).
- **spacecost_nasa_cr_195527_bibliography_gap_code_current_2026**: At the same Spacecost main, reference/delta_v_segments.csv line 16 cites NASA-CR-195527/Table 2.1; CITATIONS.md §3 line 242 lacks the report title and NTRS link.

Upstream cells: Water resistojet mass-per-thrust and efficiency; TLI → NRHO insertion (450 m/s); LEO → cislunar NRHO composite (3,600 m/s).

Verdict: Open rc-852–854 for the missing full bibliography entries and stable links. No numeric replacement inferred. Extracted data: existing `extracted_data/r790_water_resistojet_mass_and_efficiency_citation_gap.csv`, `extracted_data/r944_nrho_depot_ranking_citation_scope.csv`, and `extracted_data/r892_spacevalue_cislunar_lunar_note_citation_gap.csv`.

## R990 — Spacecost lunar TEI labelled a scenario upstream (2026-11-19)

At Spacecost main a6901495d257cbcd018b31e238498c94f301c865 (PR #54, 0.18.7, data contract 1.27.7; notes and comments only), `delivery.py` labels the 850 m/s LLO trans-Earth injection a scenario with no stated altitude or Earth endpoint and cites `nasa_ntrs_19900016723_lctv_return_delta_v` (915 + 60 = 975 m/s to a 400-km Earth orbit) as the comparator (rc-741). Value unchanged.

Verdict: rc-741 closed as applied. Extracted data: none new.

## R991 — Spacecost NASA-CR-186677 bibliography entry (2026-11-19)

spacecost_0187_main_citation_method_review_2026: at Spacecost main a6901495d257cbcd018b31e238498c94f301c865, delivery.py labels _LLO_TEI_DV_M_S = 850.0 a scenario and names NASA-CR-186677 / NTRS 19900016723, Table 4B, as its comparator. Spacecost CITATIONS.md section 3 has no named entry for that report. nasa_ntrs_19900016723_lctv_return_delta_v: NASA NTRS gives the title Preliminary subsystem designs for the Assured Crew Return Vehicle (ACRV), volume 1 and report number NASA-CR-186677-VOL-1; Table 4B, printed p. 25, gives 915 + 60 = 975 m/s to a 400-km Earth orbit. This is not a surface-return comparator.

Verdict: rc-861 open, citation-only. rc-741 remains applied; 850 m/s is unchanged. Extracted: extracted_data/r991_spacecost_nasa_cr186677_bibliography_gap.csv; values: extracted_data/r865_lunar_llo_tei_return_comparator.csv.

## R994 - Spacecost bibliography candidates rechecked (2026-11-19)

- `mirtich_1982_resistojet_large_spacecraft_systems`: At Spacecost main `a6901495d257cbcd018b31e238498c94f301c865`, `reference/propellants.csv:20` still cites Mirtich, NASA TM-83489 p. 4, for the water resistojet mass comparator; `CITATIONS.md` section 2 still has no Mirtich / TM-83489 entry (rc-852).
- `whitley_et_al_2017_global_exploration_roadmap_derived_moon_concept`: `reference/delta_v_segments.csv:15` cites NTRS 20170004964; `CITATIONS.md` section 3 still lists Whitley & Martinez 2015 but no Whitley et al. 2017 entry (rc-853).
- `babic_et_al_1993_extended_duration_lunar_lander`: `reference/delta_v_segments.csv:16` cites NASA-CR-195527 Table 2.1; `CITATIONS.md` section 3 has only an abbreviated NASA-CR-195527 locator without the report title, authors, year or NTRS link (rc-854).

**Verdict:** Rechecked rc-852, rc-853 and rc-854 against current main; all remain open. Their linked sources are scoped comparators. No delta-v or propellant value changed. Extracted data: none new.

## R996 — Spacecost propulsion and delta-v bibliography completed upstream (2026-11-19)

At Spacecost main ef3e214dccff73adf541ed70444df52575b5b97a (PR #55, 0.18.8, data contract 1.27.8; notes and CITATIONS.md only), CITATIONS.md gains `mirtich_1982_resistojet_large_spacecraft_systems` (rc-852), `whitley_et_al_2017_global_exploration_roadmap_derived_moon_concept` scoped as a crewed staging trade (rc-853), `babic_et_al_1993_extended_duration_lunar_lander` (rc-854) and `nasa_ntrs_19900016723_lctv_return_delta_v` (rc-861). Values unchanged.

Verdict: rc-852, rc-853, rc-854, rc-861 closed as applied. Extracted data: none new.

## R1062 — EO-1 pulsed plasma thruster mass boundary (2026-11-23)

- zalawski_benson_smernan_hoskins_2002_eo1_ppt_on_orbit_testing, rendered p. 2 Table 1, gives “90 – 860 µNsec,” 1 Hz, 4.95 kg “Total Mass,” 8% overall efficiency and an estimated 460 N·s total impulse. The >96,000 pulses in the p. 1 abstract are the flight experiment count. R189's extract now records the printed micro prefix and separates the two scopes. At 1 Hz the upper impulse bit gives 860 µN mean thrust, so the total-unit ratio is 5,756 kg/N.
- benson_arrington_hoskins_meckel_2000_eo1_ppt_development, printed p. 5, describes energy storage, power-processing electronics and mechanical thruster elements “integrated into a single unit,” with two opposed heads. Printed p. 11 Table I gives 8% overall efficiency at maximum energy and 70 W of input at 1 pulse/s. spacecost_eo1_ppt_mass_and_economicspace_sizing_2026 records 5,000 kg/N in Spacecost and Economicspace. Economicspace models it as a thruster term plus a separate PPU. At 860 µN the installed 1,000 s and 8% inputs give 4.30 kg on thrust and 0.248 kg on PPU before the array term. **rc-951** records the citation and scope of the hardware mass.

Extracted data in extracted_data/r1062_eo1_ppt_mass_boundary.csv.

## R1063 — IFM Nano mass, power and flight heritage (2026-11-23)

- spacecost_feep_nano_mass_efficiency_and_heritage_2026 records 2,500 kg/N in the Spacecost FEEP row and the installed Economicspace copy. The source comment divides 0.9 kg by 0.35 mN. enpulsion_ifm_nano_datasheet_enp2018_001_f1, p. 2, labels 0.670/0.900 kg “MASS (DRY / WET)” at 350 µN nominal. krejci_etal_2018_ifm_nano_feep_flight, p. 3 Section 2.2, describes the reservoir, neutralizer and integrated PPU. The dry and wet integrated ratios are 1,914 and 2,571 kg/N. enpulsion_nano_datasheet_enp2018_001_i1, p. 2, gives 680/900 g and 330 µN nominal. Economicspace adds a separate PPU mass to the thrust-based 2,500 kg/N term. **rc-952** records the mass boundary.
- enpulsion_ifm_nano_datasheet_enp2018_001_f1, p. 1, describes ionizing “up to 60% of the evaporated indium atoms.” krejci_etal_2018_ifm_nano_feep_flight, p. 3, pairs about 0.42 mN and 3,200 s with 40 W, and about 0.25 mN and 5,000 s with 30 W. The Economicspace relation gives 16.5% and 20.4% effective jet power per bus watt for those points. With its installed 60% efficiency, the same thrust and Isp pairs require 10.98 W and 10.22 W in the model. The F.1 and I.1 data sheets give respective Isp envelopes of 2,000–6,000 and 1,500–5,000 s, and the installed Spacecost row uses 6,000 s. **rc-953** records the operating-point citation and power basis.
- spacecost_feep_nano_mass_efficiency_and_heritage_2026 records 2016 as first_flight with LISA Pathfinder and GOCE named in the comment. nasa_2019_lisa_pathfinder_colloid_microthrusters identifies “cold gas” and “colloid microthrusters” on Pathfinder. esa_2009_goce_xenon_ion_commissioning identifies xenon propellant and an electric discharge. krejci_etal_2018_ifm_nano_feep_flight, Section 3.1, gives 12 January 2018 for the IFM Nano demonstration launch. **rc-954** records the mission attribution and first-flight scope.

Extracted data in extracted_data/r1063_feep_mass_efficiency_and_heritage.csv.

## R1064 — Electrospray module mass, bus power and ST7 heritage (2026-11-23)

- spacecost_electrospray_tile_st7_and_economicspace_sizing_2026 records 10,000 kg/N and the “TILE-3 ~100 µN/kg-class” comment. accion_tile3_2020_product_datasheet, p. 1, gives 2 kg “Wet Mass” and 0.45 mN “Max Thrust (Axial),” yielding 4,444 kg/N and 225 µN/kg. nasa_2021_smallsat_soa_tile3_st7_ratings, Table 4-8 p. 102, gives 2.25 kg wet and 450 µN for 5,000 kg/N. The record describes an integrated unit. anderson_etal_2018_st7_pathfinder_experimental_results, preprint p. 4 Section II.A, records a 14.8 kg ST7 assembly with four heads, feeds and PPUs. Economicspace's 450 µN fixture assigns 4.5 kg to thrust and adds a separate PPU. **rc-955** records the different hardware mass boundaries.
- accion_tile3_2020_product_datasheet, p. 1, gives “Max Power (at Max Thrust)” of 20 W. nasa_2021_smallsat_soa_tile3_st7_ratings, Table 4-8 p. 102, lists 450 µN, 1,650 s and 20 W for TILE-3. The rating tuple gives an effective efficiency of 0.182 using Economicspace's relation. Using the installed 0.65 at that thrust and Isp gives 5.60 W. Using the installed 2,500 s at the same thrust gives 8.49 W. **rc-956** records the operating point and power basis.
- spacecost_electrospray_tile_st7_and_economicspace_sizing_2026 couples an EMI-BF4 row and “no neutraliser discharge” with a reference to LISA Pathfinder ST7-DRS. anderson_etal_2018_st7_pathfinder_experimental_results, preprint p. 4 Section II.A, identifies the ST7 propellant as “EMI-Im” and describes a “field emission cathode neutralizer.” It gives about 240 s specific impulse. nasa_2021_smallsat_soa_tile3_st7_ratings, Table 4-8 p. 102, identifies EMI-BF4 with TILE-3 and EMI-Im with Busek CMNT. **rc-957** records the hardware and propellant scope of the flight heritage.

Extracted data in extracted_data/r1064_electrospray_hardware_mass_power_and_heritage.csv.

## R1065 — Hydrazine arcjet subtype and shared power conversion (2026-11-23)

- spacecost_arcjet_mass_and_economicspace_power_conversion_2026 records “MR-509 1.5 kg / 258 mN” beside the installed 6.0 kg/N coefficient. aerojet_rocketdyne_mr509_mr510_propulsion_datasheets, MR-509 and MR-510 sheets, gives thruster-plus-cable masses of 1.4 and 1.6 kg and demonstrated thrust bands of 213–254 and 222–258 mN, respectively. At their upper thrust endpoints the resulting ratios are 5.51 and 6.20 kg/N. The configured 600 s lies in the MR-510 sheet's 585–615 s band. **rc-958** records the subtype and cable boundary.
- aerojet_rocketdyne_mr509_mr510_propulsion_datasheets, MR-510 sheet, gives 2,000 W “input to the arcjet” and 2,200 W “input to the PCU.” zube_goodfellow_hearn_2017_mr510_arcjet_pcu, abstract and p. 7 Table 1, gives one 15.8 kg PCU in the 70 V MR-510 shipset with four installed arcjets and two simultaneous operating channels. The MR-510E column gives a 19.1 kg 100 V PCU. spacecost_arcjet_mass_and_economicspace_power_conversion_2026 records Economicspace's generic 4.7 kg/kW PPU term. Its installed 600 s and 0.35 yield 2,168.67 W at 258 mN in the fixture. The model gives 10.19 kg of PPU at that load and 20.39 kg for two such loads. The cited 70 V PCU spans 4.4 kW with both arcjets operating. **rc-959** records hardware sharing and the bus-power boundary.

Extracted data in extracted_data/r1065_mr509_mr510_arcjet_and_power_conversion.csv.

## R1069 — Lithium MPD test attribution, conceptual mass and tank phase (2026-11-24)

- spacecost_economicspace_mpd_attribution_and_tankage_2026 records Spacecost CITATIONS.md §2, line 225, attributing the 150 and 200 kW points to Princeton. polk_et_al_2024_lithium_mpd_thruster_iepc_2024, p. 6, says “measured performance of the 3 MAI thrusters” and reports 44% at 3,724 s and 50% at 4,240 s for those powers. tikhonov_etal_1997_riame_lithium_mpd_test, printed p. 728, reports testing “in MAI with JPL participation” and states up to 130 kW under its RIAME MAI contract. **rc-967** records the bibliography attribution.
- spacecost_economicspace_mpd_attribution_and_tankage_2026 records the Spacecost lithium MPD scenario at 4,000 s, 0.40 and 40 kg/N. polzin_et_al_2026_nep_technology_maturation_plan, printed pp. 247–248 and Figure 6.21, gives an “estimated” 200 kg for a single 1 MWe thruster and expects 4,000–7,000 s at about 60% thruster efficiency. Applying those assumptions yields 6.54–11.44 kg/N. nasa_jpl_2026_lithium_mpd_120kw_test, in its 28 April 2026 test account, reports “up to 120 kilowatts” for the February JPL ground test. It gives no thrust or mass for that prototype. **rc-968** records the conceptual mass comparator and measured power milestone.
- spacecost_economicspace_mpd_attribution_and_tankage_2026 records both Spacecost and Economicspace Stage 3 row 41 at 0.534 kg/L and 0.025 kg/L tank scaling under storable_liquid. polzin_et_al_2026_nep_technology_maturation_plan, pp. 247–248, says lithium would be “stored as a solid during launch” and melted for low-pressure liquid storage in flight. luscher_mellish_1977_liquid_lithium_density, p. 148 Table LI, gives 513.1 kg/m³ with the note “Values at the freezing point.” At fixed 0.025 kg/L, Economicspace's tank fraction goes from 4.682% to 4.872% if sized on that liquid density. **rc-969** records the phase and temperature basis.

Extracted data in extracted_data/r1069_lithium_mpd_attribution_mass_and_storage.csv.

## R1201 — Spacecost electrospray and lithium MPD attributions applied (2026-12-02)

At Spacecost branch rc-round-17 commit 34a659d9ef5c08d9c34e3d448bfeff8196e6720b (0.19.1, data contract 1.28.1), the electrospray note scopes EMI-BF4 to Accion TILE-3 (`nasa_2021_smallsat_soa_tile3_st7_ratings` Table 4-8) and cites ST7-DRS as class heritage on EMI-Im with one field-emission cathode neutraliser per cluster (`anderson_etal_2018_st7_pathfinder_experimental_results` Sec. II.A) (rc-957). CITATIONS.md section 2 and the lithium MPD note credit the 150 and 200 kW points to the MAI thrusters (`polk_et_al_2024_lithium_mpd_thruster_iepc_2024` p. 6) and add `tikhonov_etal_1997_riame_lithium_mpd_test` for testing to 130 kW (rc-967). Values unchanged.

Verdict: rc-957, rc-967 closed as applied. Extracted data: none new.

## R1202 — Spacecost candidates applied and declined (2026-12-02)

At spacecost branch rc-round-17 commit 08894bebfcf682c4f0968bea821e751c4dec309b (0.21.0, data contract 1.30.0): NRHO -> low lunar orbit duration_yr 0.01 -> 0.00137 (0.5 day, Whitley & Martinez Tables 3 and 6) (rc-691); Mercury ion Isp 3,000 -> 4,200 s, SERT-II's flight thruster at about 850 W and 28 mN (rc-758); FEEP first_flight 2016 -> 2018, the IFM Nano demonstrator launch (Krejci et al. sec. 3.1); LISA Pathfinder and GOCE named as the wrong technologies (rc-954).

At spacecost branch rc-round-17 commit a570bbf203ff89db1538de2a71aaf4c3859f3986 (0.22.0, data contract 1.31.0): asteroid station-keeping 200 m/s and 0.5 yr labelled scenarios beside Antreasian et al.'s event statistics; values kept (rc-539); antimatter note and comment cite Gerrish & Schmidt's $62.5 trillion per gram of antiprotons (6.25e16 USD/kg) as a historical production-cost upper bound, replacing the note's antihydrogen near $1e15/kg; value kept (rc-540); iodine thruster 60 kg/N labelled a scale-up scenario beside the NPT30-I2's ~923 kg/N whole-system ratio; value kept (rc-573); Direct fusion drive fuel $1M -> $9.0M/kg, Galea et al.'s $15M/kg 3He and ~$14,000/kg D at a 1:1 fuel ratio read by number ($7.5M/kg read by mass), labelled a reactor-economics assumption (rc-575); PPT 5,000 kg/N labelled a head-only scenario below EO-1's integrated 4.95 kg at 860 uN s and 1 Hz (5,756 kg/N); value kept (rc-951); FEEP 2,500 kg/N identified as the IFM Nano's wet whole-module ratio (2,571; 1,914 dry), which the pipeline's PPU term counts again; value kept (rc-952); FEEP Isp 6,000 -> 5,000 s and efficiency 0.60 -> 0.20, Krejci et al.'s 0.25 mN / 5,000 s / ~30 W point, the 0.42 mN / 3,200 s / 40 W point and data-sheet envelopes beside it (rc-953); Electrospray thruster_kg_per_n 10,000 -> 4,444, TILE-3's 2 kg wet module over 450 uN, labelled a whole-module ratio (rc-955); Electrospray Isp 2,500 -> 1,650 s and efficiency 0.65 -> 0.18, computed from TILE-3's 450 uN, 1,650 s, 20 W rating (rc-956); arcjet anchor comment corrected to MR-509 1.4 kg and MR-510 1.6 kg with cable, 6.0 kg/N labelled a rounded scenario; value kept (rc-958); lithium MPD note cites NASA/TP-20260001499's 200 kg at 1 MWe (6.5-11.4 kg/N on its pairings) and the JPL 120 kW test as distinct milestones; values kept (rc-968); lithium MPD note gives 0.534 kg/L as the room-temperature solid launch state, ~0.513 kg/L liquid at freezing in flight (NASA-CR-135141 Table LI), and labels the tank a scenario; values kept (rc-969).

Verdict: rc-539, rc-540, rc-573, rc-575, rc-691, rc-758, rc-951, rc-952, rc-953, rc-954, rc-955, rc-956, rc-958, rc-968, rc-969 closed as applied. Extracted data: none new.
