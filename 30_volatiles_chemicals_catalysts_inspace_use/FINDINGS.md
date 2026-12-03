# Domain 30 — Volatiles, process chemicals & catalyst metals in space

Backings: spacevalue `spacevalue/catalog.py` `IN_SPACE_UTILITY` and `IN_SPACE_UTILITY_BY_DESTINATION`, the rows in `_COMMODITY_CLASS` classes `"propellant"` (water, ammonia), `"chemical"` (carbon, organics, carbon dioxide, carbonates, sulfur, phosphorus, oldhamite, merrillite, chlorapatite) and `"trace"` (the PGMs and their ores, gold, silver, gallium, germanium, rhenium, tungsten, molybdenum), and the comment that records why PGMs get no catalyst utility at the surface destinations: what each volatile, process chemical and trace metal is used for in space and how well it replaces the launched alternative.

Created in Round 161 (2026-10-13). Blocks are appended one per round, newest last.

## R161 - Domain opened with three NASA sources (2026-10-13)

These classes carry the table's highest utility (water 1.00) and lowest (every precious metal 0.00).

**Cells** (economicspace@8dc759f):

| cell | base (LEO, cislunar, mars_orbit) | geo | lunar_surface | mars_surface | upstream's stated basis |
|---|---|---|---|---|---|
| water | 1.00 | 0.80 | 0.60 | 0.25 | "propellant feedstock, radiation shielding, life support and coolant; electrolysis is the only processing step" |
| ammonia | 0.60 | 0.40 | 0.60 | 0.30 | nitrogen for a habitat "plus a resistojet propellant" |
| carbon dioxide | 0.30 | 0.05 | 0.30 | 0.02 | "the carbon feed for Sabatier methane" |
| carbon / organics | 0.40 / 0.20 | 0.05 / 0.05 | 0.40 / 0.20 | 0.02 / 0.05 | "composites, plastics, agriculture feedstock" |
| carbonates | 0.25 | 0.05 | 0.03 | 0.02 | "the CO2 source, and otherwise shielding rock" |
| sulfur / phosphorus | 0.10 / 0.10 | 0.05 / 0.05 | 0.10 / 0.10 | 0.05 / 0.10 | "process chemicals and fertiliser" |
| PGMs, Au, Ag, PGM ores, Ga, Ge, Re, W, Mo | 0.00 (default) | 0.00 | 0.00 | 0.00 | "nobody in orbit buys them for their own sake"; valued by shipping down |
| rejected alternative | PGMs 0.05 at the two surfaces | | | | "a crewed base runs fuel cells, electrolysers and Sabatier reactors and wants Pt/Pd/Ru catalysts", dropped because the pipeline cannot blend a kg-scale catalyst market with the terrestrial one |

**What a source has to supply:** each volatile's performance as propellant or consumable against the launched alternative; catalyst and process-chemical mass an ISRU plant or habitat consumes; in-space uses of the trace metals.

**Sources (NTRS, hosted):**

- `degroot_1997_electrolysis_propulsion_spacecraft_tm113157` (TM-113157 / AIAA 97-2948): water electrolysed and burned as GH2/GO2 has "performance measured at an Isp of over 350 s", 355 s on a 22-N thruster over 69,000 firings, projected above 380 s, "superior to earth storable chemical alternatives"; water stores at 1.0 g/cc; stoichiometric chambers may need "iridium-coated rhenium".
- `morren_1987_multipropellant_resistojet_space_station_tm100113` (TM-100113 / AIAA 87-2120): the station resistojet was baselined for drag make-up "while disposing of a variety of fluids expected to be present in excess quantities on board": hydrogen, helium, methane, steam, nitrogen, air, argon and CO2 at Isp 93-385 s; steam 184 s with a separate boiler, 159 s without.
- `franco_2019_sabatier_catalyst_mars_isru_ices2019_077` (ICES-2019-077): Sabatier for Mars ISRU uses "transition metal catalysts (such as ruthenium or nickel)": nickel vs 0.5% and 2% Ru on alumina, for a plant of 8.03 kg CH4/day (6978 kg over the campaign).

Also: `lewis_1992_asteroid_resources_sp509_vol3` (d29): C1 chondrites up to 20% bound water, 6% organics, 11% magnetite.

**Against the cells:** water 1.00 is supported as a drop-in for launched storables; CO2 and methane have a direct resistojet use besides the Sabatier feed (non-zero supported, size not); ammonia had no source yet; the catalyst use is real but percent-level Ru coating with Ni as substitute, supporting a kg-scale market (trace share 0.0005, d15) and the dropped 0.05; Ir/Re chambers are an in-space use of Earth-made parts. `extracted_data/r161_volatiles_chemicals_catalysts_key_numbers.csv`. No candidate.

**Boundary:** domains 3, 10 and 14 hold launched propellant performance and price; 5 ISRU and storage; 19 processing energy; 15 demand and class shares.

## R168 - Ammonia arcjet performance; ISS Sabatier catalyst record (2026-10-14)

Hosted:

- `deininger_et_al_1990_30kw_ammonia_arcjet_jpl_pub90_4` (JPL Pub 90-4, 1986-1989 programme): "Since the 30-kW ammonia arcjet is now known to produce less than 800 s specific impulse and 30-percent thrust efficiency, further development is necessary" (p41); earlier results were 20% high because "JPL mass flow measurements" were "20-percent low" (p37).
- `hardy_curran_1987_low_power_dc_arcjet_hydrogen_nitrogen_ammonia_mixtures_tm89876` (TM-89876, 23rd JPC): "typical performance of 450 sec specific impulse at 1 kW with hydrogen/nitrogen mixtures" (p25); ammonia mixtures ~10 s above hydrazine mixtures, every point above 400 sec with 40 to 80 sec spread (p9); a prior 1-kW thruster (920 W, 550 s) "had an expected lifetime of less than 2 hr with ammonia" (p3).
- `nallette_et_al_2013_sabatier_catalyst_poisoning_investigation` (abstract): the ISS Carbon Dioxide Reduction Assembly "has been operational since 2010" and "there is no provision to remove contaminants prior to entering the Sabatier catalyst bed".

Ammonia's propellant use is now institutional at both power classes; PGM catalysts fly in ISS ECLSS (Earth-made), supporting the rejected-alternative reasoning. The 1-kW resistojet records NTRS 19850057477 and 19860052336 have no files. `extracted_data/r168_ammonia_arcjet_sabatier_key_numbers.csv`. No candidate.

## R169 - Habitat nitrogen demand (2026-10-14)

`masangkay_sweterlitsch_frahlman_2026_supplying_nitrogen_moon_mars_ices2026_238` (ICES-2026-238, hosted): nitrogen "is primarily used to maintain cabin pressure ... and is lost nominally to the environment through leaks, airlock usage, and technology venting" (p1), so it scales with EVAs and duration, not crew. "N2 requirements provided/estimated range from around 9 kg to upwards of 4,600 kg" (p7); Table 4: transit 9-295 kg, lunar surface 19-3623 kg, Mars surface 119-4620 kg; Table 5: air save 119-729 kg vs none 1092-4620 kg. Non-compressed-gas options win above ~124 kg (p13); liquid N2 and liquid N2O with power recommended (p14). 119 kg corresponds to ~412,000,000 L of Martian atmosphere (210 K, 6 mbar, 3% N2). Mission totals, not per-crew rates; ammonia 0.60 unchanged. `extracted_data/r169_habitat_nitrogen_demand_key_numbers.csv`.

## R170 - PGM inventory of PEM fuel cells (2026-10-14)

Hosted:

- `murphy_hitchens_manko_1994_high_power_density_pem_fuel_cells_n9423359`: Pt-black loadings of 1, 2.5, 5 or 10 mg cm-2 (p3); "A platinum black loading of 5 mg per cm 2 was found to be optimum"; "the degree of platinum utilization was only 16.6% and the roughness factor of a typical electrode was 274".
- `srinivasan_et_al_1994_pemfc_space_electric_vehicle_dual_use_transfer_vol2`: "at current density of about 500 mA/cm2 the amount of platinum required per kilowatt is only 1.2 grams per kilowatt", ~10x less than state of the art (p3); ≤0.4 mg/cm² demonstrated, 0.1 mg/cm² with high utilisation; Pt alloys tested at 0.3 mg/cm².

So ~1.2 g/kW at low loading vs ~12 g/kW; inventories must count total loaded Pt (~83% inactive). Trace rows unchanged. `extracted_data/r170_pgmcatalyst_key_numbers.csv`.

## R171 - Sulfur poisoning of catalysts (2026-10-14)

Hosted:

- `abney_et_al_2026_sabatier_freon_cs2_cos_mitigation_ices2026_601` (ICES-2026-601): the ISS Sabatier ran from 2010 until October 2017, when operation stopped for performance degradation; teardown "confirmed contaminants had reduced catalyst activity by 70%", "sulfur and silicon were the most detrimental poisons" (from DMSO2 and volatile methyl siloxanes); Freon R-218 at 1500-4500 mg/m3 on ISS; CS2/COS newly identified, a getter would need replacing every 9.9-12.8 hrs (p4).
- `baumgartner_1974_sulfur_poisoning_hydrocarbon_oxidation_palladium_cr155192` (NASA-CR-155192; title page 1974): Pd oxidation of ethane and diethyl ketone "at the 0-30 ppm level in air"; poisoning at ~247 C by H2S, Freon 22 and Gentron 142-B; "Poisoning by Gentron 142-B was much more severe than by hydrogen sulfide."

Contamination, not just feed purity, drives catalyst life on orbit. `extracted_data/r171_sulfur_poisoning_key_numbers.csv`. No re-pin.

## R172 - Phosphorus demand closes the brief (2026-10-14)

Hosted:

- `wade_1989_nutritional_models_celss_linear_mathematical_modeling_cr4229` (NASA CR-4229): "Phosphorus requires total supplementation in Model Diets 4-6"; diversified diets still need "supplements of 785.0, 791.4, and 909.8 mg" per person-day (p60); phytomass was "in excess of 10 times the feasible level (which is about 1 kg/person/day)" (p48); P and vitamin A were the only constrained non-energy nutrients across Model Diets 4-9 (p50).
- `zeitlin_wheeler_lunn_2015_plant_biomass_leaching_nutrient_recovery_ksc_cif` (KSC CIF, 2015; not the same record as d19's `zeitlin_asteroid_excavation_project`): better recovery of Fe, Ca and P "would help further close the mass loop", target 60% recovery.

Some launched P remains needed even at full closure, supporting a small non-zero row. `extracted_data/r172_phosphorus_demand_key_numbers.csv`. The opening brief is closed.

## R218 - rc-184 opened: the Volatile cargo containment note cites a citation that does not exist upstream (2026-10-20)

The spacecost operational_costs.csv row Volatile cargo containment carries the sentence "Charged on WATER only, which is what the citation covers." while CITATIONS.md at 29a7ced has zero entries covering containment, sublimation, volatiles or depots (token sweep: contain/sublimat/olatile/shaded and Depot all return nothing; the single Water hit is the Kleinhenz & Paz lunar-ISRU title for a different claim). The storage_systems.csv twin Volatile cargo containment (water ice) likewise names no source in its note. The input is load-bearing, not decorative: economicspace consumes it live with model_volatile_containment default True and m_containment = c_frac * m_pay feeding three masses in the denominator, so every water-rich destination multiple rests on this 0.05 kg/kg fraction; their own verification worksheet ledger independently lists I70 c_seal marked needs backing stating that the notes of the row name no published source (consumed by steps S101 and S116). The proposal follows rc-182 shape: add a CITATIONS.md entry naming an institutional document, or reword as self-declared engineering estimate in house style; values untouched.

Registered neighbors recorded for the record, NOT cited as backing: nasa_tm_2011_long_term_cryogenic_storage_microgravity and plachta_2017_cryo_zbo_goals (both hosted) treat cryogenic propellant tanks with zero-boil-off hardware at 1 AU - institutional analogs of volatile storage loss in space, but neither addresses a passive sealed shaded water cargo hold; naming either upstream would need an explicit scope caveat.

Two seams closed negative earlier the same day (recorded so future rounds skip them): (1) AC reference/taxonomy_composition.csv class coverage matches mineral_phases tables exactly except the intentional Unknown row, and every composition row sums to its own declared fraction_sum with none exceeding 1; the low sums for carbonaceous classes are deliberate - README states verbatim The fractions do not sum to 1, and must not be made to (bold warning line), and separately that normalising an intended remainder away invents composition. (2) That contract is honored downstream: no code path in economicspace at 675f0cf divides by fraction_sum or renormalizes the four component columns; they are used raw as price multipliers.

## R560 — Ammonia utility factors have performance and demand evidence, not a quantified substitution basis (2026-11-10)

- `deininger_et_al_1990_30kw_ammonia_arcjet_jpl_pub90_4` reports corrected 30-kW ammonia-arcjet performance below 800 s Isp and about 30% efficiency (p. 41). `hardy_curran_1987_low_power_dc_arcjet_hydrogen_nitrogen_ammonia_mixtures_tm89876` reports ammonia mixtures about 10 s above hydrazine mixtures at equal power-to-flow (p. 9).
- `masangkay_sweterlitsch_frahlman_2026_supplying_nitrogen_moon_mars_ices2026_238` says nitrogen maintains cabin pressure and is lost through “leaks, airlock usage, and technology venting” (p. 1); Table 4 gives 9–295 kg per transit, 19–3,623 kg per lunar-surface mission and 119–4,620 kg per Mars-surface mission (p. 13).

At spacevalue@9470b988df6c3fa6de98849cf58721064fb5637a, ammonia utility is 0.60 in the base profile and lunar-surface case, 0.40 at GEO and 0.30 at Mars surface. The sources bound propellant performance and nitrogen demand but do not measure the fraction of ammonia that substitutes for launched mass at these destinations. **rc-425** opens to cite the evidence and label the factors as engineering scenarios; no value change is proposed. Extracted: `extracted_data/r168_ammonia_arcjet_sabatier_key_numbers.csv`; `extracted_data/r169_habitat_nitrogen_demand_key_numbers.csv`.

## R561 — Carbon-dioxide utility factors lack a quantified substitution basis (2026-11-10)

- `morren_1987_multipropellant_resistojet_space_station_tm100113` lists carbon dioxide among station-resistojet working fluids (p. 2); its reported Isp range across fluids is 93–385 s. `franco_2019_sabatier_catalyst_mars_isru_ices2019_077` describes Sabatier methanation of carbon dioxide (p. 2).
- `nasa_nssdca_mars_fact_sheet` lists atmospheric carbon dioxide at “95.1%” by volume (Atmospheric composition table).

At spacevalue@9470b988df6c3fa6de98849cf58721064fb5637a, the carbon-dioxide utility factor is 0.30 in the base profile and lunar-surface case, 0.05 at GEO and 0.02 at Mars surface. The sources establish use and Mars availability but do not quantify the fraction of launch cost avoided at each destination. **rc-426** opens to cite the evidence and label the factors as engineering scenarios; no value change is proposed. Extracted: `extracted_data/r161_volatiles_chemicals_catalysts_key_numbers.csv`; `extracted_data/r561_mars_co2_availability.csv`.

## R562 — Phosphorus utility factors remain unquantified (2026-11-10)

Wade, NASA CR-4229 p.60, reports continued phosphorus supplementation in modeled CELSS diets; Zeitlin et al., NTRS 20160006646 pp. 3, 5, identify phosphorus recovery as relevant to plant-loop closure and give a 60% nutrient-recovery target. The evidence supports demand and recovery context, but not the 0.10 base/lunar, 0.05 GEO, and 0.10 Mars utility factors or the fraction of launch cost avoided. **rc-427** records the citation and scenario-labeling gap; no value change is proposed. Extracted: `extracted_data/r172_phosphorus_demand_key_numbers.csv`.

## R563 — Sulfur utility factors lack productive-use and demand backing (2026-11-10)

`abney_et_al_2026_sabatier_freon_cs2_cos_mitigation_ices2026_601` reports sulfur and silicon among the most detrimental ISS Sabatier catalyst poisons and a 70% catalyst-activity reduction from contaminants (p. 4). `baumgartner_1974_sulfur_poisoning_hydrocarbon_oxidation_palladium_cr155192` reports sulfur-containing catalyst poisons in palladium tests (domain 30 R171). At spacevalue@9470b988df6c3fa6de98849cf58721064fb5637a, sulfur utility is 0.10 base/lunar-surface and 0.05 GEO/Mars-surface; evidence of poisoning does not establish beneficial sulfur demand or the fraction of launch cost avoided. **rc-428** records the citation and scenario-labeling gap; no value change is proposed. Extracted: `extracted_data/r171_sulfur_poisoning_key_numbers.csv`.

## R564 — Organic utility factors remain unquantified (2026-11-10)

Lewis, NASA SP-509 (pp. 59–78), reports up to 6% organics in C1 chondrites; Morren et al., NASA TM-100113 p. 2, list methane among station-resistojet working fluids used for drag make-up. These establish asteroid organic inventory and a volatile methane propulsion use, not processed polymer/agriculture feedstock demand or the fraction of launch cost avoided. At spacevalue@9470b988df6c3fa6de98849cf58721064fb5637a, organics utility is 0.20 base/lunar-surface and 0.05 GEO/Mars-surface. **rc-429** records the citation and scenario-labeling gap; no factor change is proposed. Existing extraction: `extracted_data/r161_volatiles_chemicals_catalysts_key_numbers.csv`.

## R565 — Carbon utility has a Mars-use comparator, not a factor basis (2026-11-10)

Moses and Bushnell, NASA/TM-2016-219182, §3.1.2 (printed p. 6), describe producing ethylene from hydrogen and carbon dioxide for plastics and call propylene a “valuable plastic-making stock.” This is a proposed Mars process; it does not quantify product demand or use of asteroid-derived carbon. At spacevalue@f836611f15dbb0ef511fe134bd5ac8192e3bea16, `IN_SPACE_UTILITY["carbon"]` remains 0.40 (also inherited at lunar_surface), with GEO 0.05 and Mars surface 0.02; the code comment also names composites and agriculture feedstock without citations. The source supports a possible use, not these destination utility fractions or launch-cost avoidance. **rc-430** records the citation and scenario-labeling gap; no factor change is proposed. Extracted: `extracted_data/r565_carbon_mars_plastics_pathway.csv`.

## R566 — Carbonate utility factors lack a phase-specific use basis (2026-11-10)

Lewis, NIAC Phase I Final Report NNX15AL85G, printed p. 30, models CO2 and water as feedstocks for DME/H2O2 propellants and gives a 352 t CO2 requirement per 1000 t propellant; printed p. 33 describes heating raw asteroid material in a solar calciner, with evolved gas mainly CO2 and water vapor. It does not identify the CO2 as carbonate-derived. At spacevalue@f836611f15dbb0ef511fe134bd5ac8192e3bea16, carbonates are assigned utility 0.25 base/cislunar, 0.05 GEO, 0.03 lunar_surface and 0.02 mars_surface, with comments describing them as a CO2 source and otherwise shielding rock. The source does not quantify carbonate processing, shielding substitution, destination demand, or launch-cost avoidance; it supports a possible asteroid-CO2 use, not these factors. **rc-431** records the citation and scenario-labeling gap; no numeric change is proposed. Extracted: `extracted_data/r566_asteroid_co2_propellant_feedstock.csv`.

## R610 — Phosphate-mineral utility inherits carbonate factors without a destination basis (2026-11-11)

spacevalue_phosphate_mineral_utility_code_current_2026: spacevalue assigns oldhamite, merrillite and chlorapatite a base in-space utility of 0.25 each, with overrides of 0.05 at GEO/GTO, 0.03 at the lunar surface and 0.02 at the Mars surface. The v1.12.0 code comment groups them with carbonates as shielding rock and says carried S/P is priced if separated, but gives no mineral-specific usable-product, recovery or destination-demand basis. The verification-sheet rule marks in_space_utility inputs as needing backing where no factor source is listed. Verdict: request a mineral- and destination-matched basis or label the inherited factors as proxy scenarios; retain current values, with no replacement inferred. This is distinct from rc-427 (elemental phosphorus utility), rc-431 (carbonate utility) and rc-453 (processing energy). rc-473. Extracted: extracted_data/r610_phosphate_mineral_utility_context.csv.

## R621 — Surface catalyst demand cannot be blended with Earth sales (2026-11-11)

At spacevalue main snapshot `f836611f15dbb0ef511fe134bd5ac8192e3bea16`, `catalog.py` defaults unlisted precious metals to 0.00 in-space utility (lines 561–569) and says the value is routed through terrestrial sale. It explicitly rejects 0.05 utility for Pt/Pd/Ru catalysts at lunar and Mars surfaces because the model uses one unit price and one market depth to route the full commodity quantity. Its example compares a $76,060/kg lunar-base gold route into 25 kg/yr catalyst demand with a $30,061/kg terrestrial route into a 3,000,000 kg/yr market; it says the actual behavior would sell the first few kilograms in space and ship the remainder home (lines 603–614). Gold is only the route illustration, not catalyst evidence.

The already registered catalyst evidence establishes a physical use and per-power intensity, not destination-wide demand: Franco et al. (ICES-2019-077, p. 2) report Ru or Ni catalysts for Mars Sabatier and tests with 0.5% and 2% Ru on alumina; Srinivasan et al. (Dual-Use Vol. 2, p. 3 / printed p. 411) report about 1.2 g Pt/kW for a low-loading PEM fuel cell. These do not give a base power capacity or annual replacement quantity. Verdict: record a method candidate for quantity-aware route allocation that can satisfy a bounded in-space catalyst market and send surplus to Earth. Keep the 0.00 factors and rejected 0.05 proposal pending that capability and destination demand; no numeric replacement inferred. This differs from rc-261’s shared class demand ceiling and from the utility-factor candidates, which assess factor evidence rather than route splitting. **rc-484**. Extracted: `extracted_data/r621_pgm_surface_market_routing.csv`; supplementary catalyst loadings: `extracted_data/r170_pgmcatalyst_key_numbers.csv`.

## R920 — Spacevalue organics utility bibliography detail (2026-11-18)

At Spacevalue main commit `80ec7549164fc1ed6c800ab0ef6205cde08ae9fd`, `catalog.py` cites `lewis_1992_asteroid_resources_sp509_vol3` beside `IN_SPACE_UTILITY["organics"] = 0.20`, with destination values of 0.05 at GEO and Mars surface (lines 545–553, 706, 818–821). Lewis, *Asteroid resources* (NASA SP-509), p. 6, reports “up to 6 percent organic matter.” The same code comment cites `morren_1987_multipropellant_resistojet_space_station_tm100113`; Morren et al., NASA TM-100113, p. 2, describe excess station fluids for drag make-up and list methane among them. `CITATIONS.md` §5, lines 128–137, gives only “NASA TM-100113 (resistojet fluids)” and “Lewis, NASA SP-509,” without complete titles, NTRS identifiers, direct record links or page locators. Verdict: open **rc-800** for bibliography completeness; applied rc-429 separately covers the utility scenario’s evidence limits. No utility value change proposed. Extracted: `extracted_data/r920_spacevalue_organics_bibliography_gap.csv`.

## R921 — Spacevalue ammonia comparator bibliography detail (2026-11-18)

At Spacevalue main commit `80ec7549164fc1ed6c800ab0ef6205cde08ae9fd`, `catalog.py` says ammonia is habitat nitrogen and a resistojet propellant; the comment labels the utility factors engineering scenarios and cites “<800 s at ~30% efficiency” (JPL Pub 90-4, p. 41) and 9–4,620 kg nitrogen per mission (ICES-2026-238, Table 4). Deininger et al., `deininger_et_al_1990_30kw_ammonia_arcjet_jpl_pub90_4`, report the corrected 30-kW performance at less than 800 s and 30% thrust efficiency (p. 41). Hardy and Curran, `hardy_curran_1987_low_power_dc_arcjet_hydrogen_nitrogen_ammonia_mixtures_tm89876`, report “450 sec specific impulse at 1 kW” (p. 25). Masangkay et al., `masangkay_sweterlitsch_frahlman_2026_supplying_nitrogen_moon_mars_ices2026_238`, give transit, lunar-surface and Mars-surface mission ranges in Table 4 (p. 7). `CITATIONS.md` §5, lines 128–137, lists only JPL Pub 90-4, NASA TM-89876 and ICES-2026-238. Verdict: open **rc-801** for full titles, NTRS IDs, direct links and pinpoints; applied rc-425 separately addresses the factor’s scenario basis. No utility value change proposed. Extracted: `extracted_data/r921_spacevalue_ammonia_bibliography_gap.csv`.

## R922 — Spacevalue phosphorus and sulfur comparator bibliography detail (2026-11-18)

At Spacevalue main commit `80ec7549164fc1ed6c800ab0ef6205cde08ae9fd`, `catalog.py` cites `wade_1989_nutritional_models_celss_linear_mathematical_modeling_cr4229` p. 60, `zeitlin_wheeler_lunn_2015_plant_biomass_leaching_nutrient_recovery_ksc_cif`, and `abney_et_al_2026_sabatier_freon_cs2_cos_mitigation_ices2026_601` beside the phosphorus and sulfur utility comments; the base factors are 0.10 each (lines 566–575). Wade, NASA CR-4229 p. 60, says “Phosphorus requires total supplementation in Model Diets 4-6.” Zeitlin et al., NTRS 20160006646 pp. 3 and 5, identify Fe/Ca/P recovery as relevant to plant-loop closure and set a 60% recovery target. Abney et al., ICES-2026-601 PDF p. 2, report “sulfur and silicon were the most detrimental poisons”; `catalog.py` points to p. 4. `CITATIONS.md` §5, lines 133–136, lists the reports only by identifier. Verdict: open **rc-802** for full references, direct NTRS links and checked pinpoints. Applied rc-427 and rc-428 address utility-factor evidence limits; these sources do not establish the factors. No numeric change proposed. Extracted: `extracted_data/r922_spacevalue_phosphorus_sulfur_bibliography_gap.csv`.

## R923 — Spacevalue CO2, carbonate and troilite comparator bibliography detail (2026-11-18)

At Spacevalue main commit `80ec7549164fc1ed6c800ab0ef6205cde08ae9fd`, `catalog.py` cites `moses_bushnell_2016_frontier_isru_sustained_presence_mars_tm219182` for a Mars plastics route, `franco_2019_sabatier_catalyst_mars_isru_ices2019_077` for the Sabatier feed context, `lewis_2016_in_space_production_storable_propellants_niac_report` for asteroid CO2 and `grugel_2008_sulfur_concrete_troilite_lunar_applications` for lunar sulfur concrete (lines 545–550, 563–565, 586–588). Moses and Bushnell, §3.1.2 (printed p. 6), describe a Mars CO2/H2 route to plastics; Franco et al. p. 2 identify ruthenium or nickel catalysts; Lewis p. 30 gives 352 t CO2 per 1,000 t propellant but does not identify carbonate-derived CO2; Grugel pp. 1–2 consider sulfur concrete from recovered lunar troilite. `CITATIONS.md` §5, lines 132–137, lists these sources by abbreviated report identifiers only. Verdict: open **rc-803** for full references, NTRS links and pinpoints; applied rc-430, rc-431 and rc-447 already cover the scenario evidence boundaries. No numeric change proposed. Extracted: `extracted_data/r923_spacevalue_co2_carbonate_troilite_bibliography_gap.csv`.

## R930 — Spacevalue comparator bibliography applied upstream (2026-11-18)

spacevalue c377668ab4c1291350c3d9a7b3523d253ed939f8 (PR #15, package 0.7.2, data contract 1.21.0 unchanged). CITATIONS.md and one comment; `catalog.py` parses to the same AST as 80ec754, so no output moved.

- rc-787, rc-796, rc-800, rc-801, rc-802, rc-803: the grouped "Comparators beside `IN_SPACE_UTILITY`" paragraph is now one entry per source with title, report number, NTRS link and pinpoint (`kim_wilson_1994_gcr_shield_materials_performance_tp3473`, `roberts_2023_nasa_tmp_in_space_manufacturing_metals_sff`, `nasa_2026_isam_state_of_play`, `lewis_1992_asteroid_resources_sp509_vol3`, `morren_1987_multipropellant_resistojet_space_station_tm100113`, `deininger_et_al_1990_30kw_ammonia_arcjet_jpl_pub90_4`, `hardy_curran_1987_low_power_dc_arcjet_hydrogen_nitrogen_ammonia_mixtures_tm89876`, `masangkay_sweterlitsch_frahlman_2026_supplying_nitrogen_moon_mars_ices2026_238`, `wade_1989_nutritional_models_celss_linear_mathematical_modeling_cr4229`, `zeitlin_wheeler_lunn_2015_plant_biomass_leaching_nutrient_recovery_ksc_cif`, `abney_et_al_2026_sabatier_freon_cs2_cos_mitigation_ices2026_601`, `moses_bushnell_2016_frontier_isru_sustained_presence_mars_tm219182`, `franco_2019_sabatier_catalyst_mars_isru_ices2019_077`, `lewis_2016_in_space_production_storable_propellants_niac_report`, `grugel_2008_sulfur_concrete_troilite_lunar_applications`).
- rc-802 page check: the hosted `abney_et_al_2026_sabatier_freon_cs2_cos_mitigation_ices2026_601` PDF p. 2 says "sulfur and silicon were the most detrimental poisons"; p. 4 says only that more sulfur contributors need study. The comment now cites PDF p. 2.
- rc-664, rc-788: `ipa_sfa_2026_osmium_pgm_factsheet` and `howard_2021_common_habitat_dsev_leo_propellant_demand` are listed.

Verdict: all eight closed as applied. Extracted data: none new.

## R1073 — Ammonia propulsion and cabin nitrogen, and the CO2 cabin claim (2026-11-24)

- spacevalue_ammonia_co2_propulsion_and_cabin_uses_2026 records Spacevalue's GEO ammonia utility of 0.40 with “value as resistojet propellant.” Its bibliography names deininger_et_al_1990_30kw_ammonia_arcjet_jpl_pub90_4 for arcjet performance. shaw_pugmire_callens_1969_ats4_ammonia_resistojet, AIAA 69-296 author abstract, records ATS-4 operating “825 hr” and consuming 35% of its 3 lb ammonia load in a “decaying elliptical orbit.” Geosynchronous stationkeeping was the design purpose. **rc-976** records the resistojet reference and orbit scope.
- spacevalue_ammonia_co2_propulsion_and_cabin_uses_2026 records “nitrogen for atmospheres” in Spacevalue's ammonia row and a base utility of 0.60. masangkay_sweterlitsch_frahlman_2026_supplying_nitrogen_moon_mars_ices2026_238, Table 4, reports 19–3,623 kg N2 per lunar surface mission and 119–4,620 kg N2 per Mars surface mission across its cases. nist_webbook_ammonia_molecular_weight and ciaaw_abridged_atomic_weight_nitrogen give 17.0305 for NH3 and 14.007 for N, implying 1.21586 kg NH3 per kg N2 before losses. The two mission ranges correspond to about 23–4,405 and 145–5,617 kg of theoretical NH3 feed. clifford_sexton_1973_nitrogen_hydrogen_separator, abstract, studies a gas separator after “catalytic dissociation of ammonia or hydrazine.” **rc-977** records the feed-to-product conversion boundary.
- spacevalue_ammonia_co2_propulsion_and_cabin_uses_2026 records “a life-support buffer gas” in the carbon dioxide material note, alongside the Sabatier use, with CO2 base utility 0.30. nasa_std_3001_v2_rev_f_cabin_atmosphere, V2 6002 and V2 6004, specifies at least 30% inert diluent with nitrogen assumed and a separate cabin CO2 limit of “no more than 3 mmHg” averaged over an hour. nasa_2026_orion_cabin_gas_crew_systems describes oxygen and nitrogen pressure stocks and a regenerable CO2 removal system. franco_2019_sabatier_catalyst_mars_isru_ices2019_077, p. 2, describes CO2 as a Sabatier feed. **rc-978** records the cabin gas description and process scope.

Extracted data in extracted_data/r1073_ammonia_and_co2_utility_evidence.csv.

## R1074 — Mars atmospheric feed versus delivered carbon dioxide and nitrogen (2026-11-24)

- spacevalue_mars_atmosphere_utility_and_archived_rows_2026 records Spacevalue's Mars surface carbon and CO2 factors at 0.02 and organics at 0.05. The rationale says “Carbon is free,” citing 95.1% CO2 and a 636 Pa mean-radius pressure. trainer_etal_2019_gale_atmosphere_sam_mixing_ratios, Table 3, gives annual mean CO2 of 0.951 ± 0.003 at Gale and separately gives 846 Pa annual mean pressure in its footnote. nasa_nssdca_mars_fact_sheet gives 636 Pa at mean radius. reeves_2016_ksc_marco_polo_co2_module_demonstration, Mars Atmospheric Processing Module entry, reports “88 grams of pure carbon dioxide/hour” at 50 psia and four 7-hour integrated ground tests. **rc-979** records the site and delivered-resource citation.
- spacevalue_mars_atmosphere_utility_and_archived_rows_2026 records the Mars surface ammonia factor at 0.30 with 2.59% atmospheric N2 as competing supply. trainer_etal_2019_gale_atmosphere_sam_mixing_ratios, Table 3, gives N2 0.0259 ± 0.0006 and 10% seasonal variation from the mean. A five-species balance gives 59.85 kg of air per kg of recovered N2 at complete recovery, or about 3,784 m³ at the illustrative 636 Pa and 210 K conditions. inglezakis_2026_mars_multigas_separation_concept, p. 341, models “57% N2 and 43% Ar” by mole before a separate N2/Ar step. masangkay_sweterlitsch_frahlman_2026_supplying_nitrogen_moon_mars_ices2026_238, Table 4, states mission N2 quantities. **rc-980** records the boundary of the local supply competing with imported NH3.

Extracted data in extracted_data/r1074_mars_atmosphere_to_co2_and_nitrogen_products.csv.

## R1204 — Spacevalue citation candidates applied (2026-12-03)

At spacevalue branch rc-citations-batch-1 commit 07b8b3bc7534aff5a9d9d075359fe1e04ce2aba0 (0.9.1, data contract 1.23.1), notes, `ref_price_source` labels, comments and CITATIONS.md change; the re-recorded fixtures move only `ref_price_source` (7 rows), `notes` (16 rows) and the stamp, and every price, yield and value column is identical to 1.23.0.

- GEO ammonia 0.40 called a valuation scenario beside `shaw_pugmire_callens_1969_ats4_ammonia_resistojet` (designed for GEO, flown in a decaying elliptical orbit) (rc-976).
- CO2 note drops the cabin buffer-gas claim for process feed, citing `nasa_std_3001_v2_rev_f_cabin_atmosphere` V2 6002 and V2 6004 (rc-978).
- Mars CO2 comment cites `trainer_etal_2019_gale_atmosphere_sam_mixing_ratios` Table 3 at Gale's 846 Pa, keeps `nasa_nssdca_mars_fact_sheet`'s 636 Pa as the mean-radius reference, and cites `reeves_2016_ksc_marco_polo_co2_module_demonstration` (rc-979).

Verdict: rc-976, rc-978, rc-979 closed as applied. Extracted data: none new.

## R1207 — Spacevalue method candidates labelled beside their comparators (2026-12-03)

At spacevalue branch rc-citations-batch-1 commits c9ac62c44ca8f92d3e7a41d045f1ac0e64121a3b and 042414aaae4ae42a795439a9346ff78eb48c2200 (0.10.0, data contract 1.25.0): the ammonia Earth ceiling is converted to NH3 mass; every other change is a comment, note or label that keeps the value as a scenario beside the cited comparator. Re-recorded fixtures move ammonia's Earth `annual_market_kg`, carbonates' date and source, and four notes; no price moves. `cargo.py` changes are comments and a docstring, and its golden replay is unchanged.

- rc-977: base utility comment cites ammonia as feedstock for dissociated, separated and purified N2 at 1.216 kg NH3 per kg N2 at best, hydrogen left over; utility kept.
- rc-980: Mars comment cites local N2 at 2.59% of the air, 59.85 kg intake per kg at full capture, mixed with Ar (Inglezakis), and keeps 0.30 a scenario pending a cost comparison.

Verdict: rc-977, rc-980 closed as applied. Extracted data: none new.
