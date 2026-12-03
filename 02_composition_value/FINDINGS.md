# Domain 2 Findings — composition → commodity value mapping

Backings: AsteroidCatalog `taxonomy_composition.csv` material fractions (metal, silicate, carbon, ice), `mineralogy.py` phase splits (`comp_phases_detailed`), `PGM_ENRICHMENT_BY_TYPE`, and spacevalue `catalog.py` mineralogy and nickel-iron yields.

## R1 - First sources (2026-09-17)

- **hein2020** [T1] (Acta Astronautica 174:59-71; arXiv v11 hosted until 2026-09-26, then un-hosted; moved to d22 in R77): the peer-reviewed TEA of asteroid mining, with water for space and platinum for Earth as separate markets (as the pipeline splits them). Pt demand anchored at $40,449/kg and 254,582 kg/yr, PED -0.6 to -0.5; sensitivity at $30k and $70k/kg. `extracted_data/composition_value_key_numbers.csv`. (Its "150 kg/s/kg" was a misreading: 150 kg is the craft dry mass; see R61.)
- **nat_dms2023** [T1, hosted, CC BY] (Sci Rep 13:6497): metal dissolution from metal-rich meteorite proxies with a deep eutectic solvent (ChCl:2EG). NEAs 1986 DA and 2016 ED85 show 85% surface metal / 15% silicate against the M row's metal 0.50 (surface, not bulk).
- **asime2018** [T2] (Graps et al. 2019 white paper; un-hosted): meteorites hold up to 22% water, so C-complex ice 0.10-0.30 is a population maximum; primitive, water-rich composition correlates with albedo below ~7.5% (a possible guardrail).
- **lewicki2023** [T2] (decadal white paper; un-hosted): a "Mine Project Value Curve" of value vs resource confidence.
- **cannon2023** [T1] (PSS 215:105608; CC BY-NC-ND, skipped by owner decision): which classes carry recoverable precious and structural metal.

## R2 - PGM gradient and Vesta (2026-09-17/18)

**usgs_pp1802n** [T3] (USGS PP 1802-N; public-domain excerpt quoted here):

| body / phase | Pt abundance | anchors |
|---|---|---|
| Iron meteorites ("best analogs for the composition of Earth's core") | 2.4–16 ppm (Wasson et al. 1989) | M / Xe 2.0×; Xk/E/Xc 1.5–2.0× |
| Upper mantle | ~0.002–0.005 ppm (2–5 ppb; Maier et al. 2012) | A/R/O 0.5× |
| Upper crust (basaltic) | ~0.0005 ppm (0.5 ppb; Rudnick & Gao 2003) | V 0.2× |

The enrichment factors are right to order of magnitude; the ~4-orders gap between metal and crust supports intermediate X values and 1.0 for undifferentiated types.

**toplis2014** [T2, hosted, NTRS]: Vesta's core radius 90–120 km of metal and sulphide; HEDs as parent-body analogues, supporting the differentiated-body model behind the V row.

## R3 - bennu_volatiles_2025 [T1, hosted, CC BY] (2026-09-18)

Nature Astronomy 9:199–210: OSIRIS-REx Bennu samples: total C 4.5–4.7 wt%, N 0.23–0.25 wt%, ammonia ≈40% of N; regional aliphatic/aromatic C up to ~2.5 wt%; Bennu more volatile-rich than Ryugu and most meteorites; CI/CM/CY baseline ~1–3 wt% C, rarely ~5. `extracted_data/bennu_volatiles_key_numbers.csv`. The B row's carbon_fraction 0.30 is 6-7x the measured total C, so it cannot mean elemental carbon (Round 8). Ammonia is a volatile class upstream does not model.

## R4 - C-type hydration (2026-09-18)

- **ryugu_hydrated_2023** [T1, hosted, CC BY] (Nature Astronomy 7:170–181): a dehydrated space-weathered skin (~66% of grains, ≥1.5 µm deep) over an interior retaining structural –OH. Spectral ice estimates for C-types are therefore low bounds. `extracted_data/ryugu_hydrated_interior_key_numbers.csv`.

## R8 - Per-class carbon; the CI endmember (2026-09-18)

- **glavin_2018** [T2, hosted, NTRS]: C ~0.1 wt% (CK) to ~5 wt% (CI); IDPs ~12 wt%; hydration minerals (serpentine, saponite, smectite in CI, CM, CR and Tagish Lake; tochilinite in CM2). The B/C-complex 22–30% defaults are 4–6× the most carbon-rich C-type: "carbon-bearing material", not elemental C. `extracted_data/glavin_2018_chondrite_volatiles_key_numbers.csv`.
- **ryugu_ivuna_2023** [T1] (Science 379:786; author version, not hostable): Ryugu is CI1; structural water like CI, interlayer water largely lost; below ~100 °C since alteration. Free ice is essentially absent, so ice priced at the in-space water proxy is recoverable only through dehydroxylation (d05). `extracted_data/ryugu_ivuna_2023_key_findings.csv`.

## R11 - Meteorite density and the differentiation mechanism (2026-09-18)

- **wilkinson_robinson_2000** (see d01).
- **mandler_elkins_tanton_2013** [T1, open_not_pulled]: Vesta = ~60–70% equilibrium magma-ocean crystallisation with residual melt extracted to shallow chambers: core, mantle (dunites, harzburgites, diogenites) and eucrite crust, whose PGMs went to the core. The mechanism behind `PGM_ENRICHMENT_BY_TYPE`.

## R12 - farnocchia_2024 (2026-09-18)

Second M-type density, registered here because the M row's composition and density feed both domains; the write-up is in domain 1's Round 12 block.

## R36 - Per-type material anchors (2026-09-21)

`extracted_data/r36_per_type_materials_key_numbers.csv`:

- **elkins_tanton_2020_psyche_preflight** [T1] (JGR Planets 125, CC BY-NC; author mirror): the paper the M row cites. Psyche "between ~25 vol% metal and ~60 vol% metal" (p10; Point D ~25/55/20 metal/pyroxene/pores); the M row's 0.50/0.45 mass split is ≈34 vol% metal, inside. Surface endmembers 90 wt% metal → 6 wt% opx → pure metal (p9); 25–80 km silicate veneer on a stripped core (p13); iron 7,000–8,000, pallasite 4,100–7,800, mesosiderite 3,100–7,200 kg/m³ vs Psyche ~4,000 (p10); pallasites ~65 vol% olivine, Ni ~9–12 wt% (p11); CB chondrites ~60 vol% metal vs the Cb row's 0.01 (pp11–12).
- **reddy_asteroids_iv_mineralogy** [T1] (Asteroids IV; arXiv preprint, un-hosted): A-types monomineralic olivine Fo85–93 (p8); R chondrites 65–78% olivine (p9); HED pyroxene Fs23–56 / Wo2–14 (±3 / ±1 mol%, p7); S/Q as ordinary chondrites via Dunn et al. 2010b (<2 mol%, ~50 powders); Itokawa LL with ol/(ol+pyx) 76%, Eros in the L/LL zone; A/S/Q/V analogues are 91% of meteorites (p8).
- **lodders_2010_solar_abundances** [T2] (arXiv preprint, un-hosted): Table 2 CI (Orgueil): C 34,800 ppm (3.48 wt%); Fe/Mg/Si/O/S 18.5/9.6/10.7/45.9/5.35 wt%; PGM 3.29 ppm. Carbon defaults are ~7–9× elemental C; Fe/Mg/Si agree with Cannon's Palme 2014 values within 2%. Full table: `extracted_data/lodders_2010_ci_composition_table2.csv` (incl. Ni 10,800, Co 506, Cr 2,650 ppm).

## R38 - D/T/P anchors (2026-09-21)

- **marschall_2025_67p_refractory_ice_ratio** [T1] (PSS 259:106061): 67P refractory/ice 0.5 < chi < 1.7, water 28–52 wt% (~35–40% preferred), formed at 25–35 au. D ice 0.25 and P 0.15 sit below.
- **rubin_2019_67p_abundances** [T1] (MNRAS 489:594; un-hosted): per-water CO2 4.7±1.4, CO 3.1±0.9, O2 3.1±1.1; CH4 0.34, C2H6 0.29, CH3OH 0.21, H2CO 0.32; near-solar O/Si and C/Si, N depleted (as Halley).

Every one of the 32 types now has a material anchor. `extracted_data/r38_primitive_type_materials_key_numbers.csv`.

## R61 - hein2020 plant economics (2026-09-25)

Tables 1-2: breakeven throughput "2.3*10-4 kg/s/kg, meaning that for each kg of spacecraft dry mass, 0.23 grams of material are processed per second" (7258 kg/yr per kg of craft), ~73x the plant-throughput centre (100) and above its 500 maximum even per kg of plant (24194-72582). Platinum (grade 1e-5) needs 0.35 kg/s/kg: "The spacecraft would need to be able to process the equivalent of its own mass within 3 seconds." Water $20,000/kg, Pt $70,000/kg; production cost $1,000,000 / $10,000 per kg; operations $5,700,000 / $100,000; development $5,453,333 / $500,000 per kg; refined/processed 0.05. These are profitability requirements, not plant capability: recorded, not a candidate. `22_prior_art_techno_economic_benchmarks/extracted_data/r61_hein2020_plant_economics_key_numbers.csv`.

## Maintenance (2026-09-26)

Un-hosted (arXiv default licence): hein2020, asime2018, lewicki2023, reddy, lodders_2010_solar_abundances, rubin_2019_67p_abundances; numbers extracted first. rubin_2019_67p_abundances Table 2 extras and Tables 4-5 central values in `extracted_data/unhosted_sources_key_numbers.csv` (dust + volatiles = combined in every column). New backfill rows for toplis2014 (p2), usgs_pp1802n, mandler, farnocchia.

## R70 / R71 / R72 - Extraction (2026-09-27)

- R70: `r70_bennu_volatiles_2025.csv` (15), `r70_bennu_volatiles_2025_ed_table1_CNH.csv` (13), `r70_glavin_2018.csv` (17), `r70_marschall_2025_67p_refractory_ice_ratio.csv` (95), `r70_nat_dms2023.csv` (15), `r70_ryugu_hydrated_2023.csv` (8), `r70_toplis2014.csv` (6).
- R71: `r71_asime2018_key_numbers.csv`, `r71_lewicki2023_key_numbers.csv`, `r71_lodders_2010_key_numbers.csv`, `r71_lodders_2010_table3_ci_solar_recommended_abundances.csv` (83), `r71_lodders_2010_table6_protosolar_abundances.csv` (83), `r71_lodders_2010_table8_nuclide_abundances.csv` (287), `r71_reddy_asteroids_iv_key_numbers.csv`, `r71_reddy_asteroids_iv_spectral_calibrations.csv`, `r71_rubin_2019_key_numbers.csv`, `r71_rubin_2019_table2_67p_bulk_ice_composition.csv` (44), `r71_rubin_2019_table3_67p_elemental_ratios_to_oxygen.csv`, `r71_rubin_2019_table4_67p_elements_per_si.csv`, `r71_rubin_2019_table5_67p_dust_ice_split.csv`, and USGS PP1802-N Tables N2-N5, N7, N10 (`r71_usgs_pp1802n_tableN2_nonmagmatic_pge_occurrences.csv`, `r71_usgs_pp1802n_tableN3_placer_platinum_production.csv`, `r71_usgs_pp1802n_tableN4_identified_pge_resources.csv`, `r71_usgs_pp1802n_tableN5_pge_intrusions.csv`, `r71_usgs_pp1802n_tableN7_crustal_pge_concentrations.csv`, `r71_usgs_pp1802n_tableN10_pge_deposit_grade_tonnage.csv`, 137 deposits; `r71_usgs_pp1802n_key_numbers.csv`). rubin's image-read error superscripts checked against pages.
- R72: `r72_lodders_2010_tables4_5_7_solar_mass_fractions.csv` (73; X+Y+Z = 1; Table 5 Z 1.41 / 1.22 / 1.69 %). economicspace's nickel-iron yields (IIIAB, 35.5 ppm PGM) relative to Pt: Ru 0.20, Os 0.13, Ir 0.27, Pd 0.67, Rh 0.10 vs CI 0.72, 0.52, 0.50, 0.59, 0.15; CI PGM in metal (19.6 wt% Fe+Ni+Co) ~17 ppm; iron meteorites fractionate Ir/Os/Ru, so no candidate. Hein's elasticity sweep 0.08-0.95 ("not below 0.25") agrees with 0.5.

## R73 - Elkins-Tanton and Ryugu read (2026-09-27)

- `elkins_tanton_2020_psyche_preflight` (post-erratum): `r73_elkins_tanton_2020_key_numbers.csv`, `r73_elkins_tanton_2020_table1_psyche_diameter_volume.csv`, `r73_elkins_tanton_2020_table2_psyche_mass_density.csv`; densities = mass / Viikinkoski volume (226 km) within 0.2%; adopted 3,780 +/- 340 kg/m3 (3,400-4,100). **rc-009 withdrawn**: the abstract, summary and conclusions say ~30 vol% (Sec 2.5 ~25; p5 27%), matching upstream's "roughly 30-60%".
- ryugu_ivuna_2023: H2O 6.84 +/- 0.34 wt% (interlayer 0.30 +/- 0.01, structural 6.54 +/- 0.32); Ivuna 12.73 (6.58 interlayer); C 4.63 +/- 0.23 wt% (organic 3.08 +/- 0.30); alteration at 37 +/- 10 C, 5.2 Myr after CAIs. Supports rc-014 (ice is structural water). Upstream C carbon 0.04 sits between organic 3.1 and total 4.6 wt%. `r73_ryugu_ivuna_2023_key_numbers.csv`.

## R74 - Upstream citations registered (+8)

`pearson_2006_carbon_nitrogen_carbonaceous_chondrites` and `lauretta_2024_bennu_in_the_laboratory` (C-complex carbon); `jarosewich_1990_meteorite_chemical_analyses` (S/Q metal); `kargel_1994_metalliferous_asteroids_precious_metals` (PGM baseline caveat); `fornasier_2010_m_type_spectroscopic_survey` (Xk/Xe and M mapping); `lodders_2003_solar_abundances_condensation_temperatures`, `wright_fleischer_1965_usgs_b1214a_geochemistry_platinum_metals`, `nichiporuk_brown_1965_pt_pd_iron_meteorites` (nickel-iron PGM yields).

## R77 - hein2020 moved to d22

Files now at `22_prior_art_techno_economic_benchmarks/extracted_data/r61_hein2020_plant_economics_key_numbers.csv`, `22_prior_art_techno_economic_benchmarks/extracted_data/r71_hein2020_key_numbers.csv`, `22_prior_art_techno_economic_benchmarks/extracted_data/r71_hein2020_table3_pt_supply_demand_profitability.csv`. Shared CSVs staying here: `extracted_data/composition_value_key_numbers.csv`, `extracted_data/unhosted_sources_key_numbers.csv`.

## R83 - Mineralogy-phase citations registered (+11)

From AsteroidCatalog@6a2cfbc `mineralogy.py` and economicspace CITATIONS.md, all `registered_not_pulled`:

- `scott_wasson_1975_classification_properties_iron_meteorites`: iron-meteorite trace metals (Ga/Ge/Mo/W/Re) behind nickel-iron yields.
- `dunn_cressey_2010_xrd_modal_mineral_abundances_ordinary_chondrites`: S/Sq/Q silicate split (olivine ~0.58, orthopyroxene ~0.24, pyroxene ~0.06, plagioclase ~0.12), troilite, chromite.
- `king_schofield_2015_ci_modal_mineralogy_xrd`: CI split (phyllosilicate ~81-84 wt%, magnetite, sulfide, carbonate).
- `howard_alexander_2015_hydrous_meteorite_phyllosilicate_classification`: CM phyllosilicate 70-90 wt%.
- `alexander_fogel_2007_macromolecular_organic_matter_chondrites`: IOM:soluble carbon 0.70:0.30.
- `mittelfehldt_2015_hed_clan_vesta`: V phases (pyroxene ≈ plagioclase; chromite, ilmenite ~1 wt%; Ni-free metal).
- `sunshine_connolly_2008_ancient_asteroids_refractory_inclusions`: L-types have the most CAIs (spinel).
- `hiro_i_zolensky_2001_tagish_lake_possible_d_type_sample`: D/Z/P accessories (magnetite ~5, sulfide ~3, carbonate ~3 wt%; see rc-085).
- `keil_1968_mineralogical_chemical_enstatite_chondrites`, `keil_2010_aubrites_and_their_asteroidal_parent_bodies`: Xe sulfides (troilite ~5, niningerite ~2, oldhamite ~0.7, daubreelite ~0.3 wt%), low-Ni kamacite.
- `jones_mccubbin_2014_phosphate_minerals_ll_chondrites`: merrillite ~0.4, chlorapatite ~0.2 wt%.

## R113 - Class-to-meteorite mapping (2026-10-04)

- `burbine_2024_testing_bus_demeo_with_meteorite_spectra` (CC BY; hosted from R152): ~1,500 meteorite spectra classified: HEDs fall in V, ordinary chondrites in S/Q, D and X mostly CM with many irons; C, B, L and Xc mix very different meteorites, so class sets the analogue well for V and S/Q only.
- `de_kleer_2026_jwst_spinel_rich_l_type_mineralogy`: five spinel-rich L-types show Mg-rich olivine plus spinel, little hydration, like CV3 Allende: supports the L row.
- `lebofsky_et_al_1990_low_albedo_3um_photometry` (unread).

## R114 - Carbonaceous bulk composition (2026-10-04)

`trigo_rodriguez_2025_metal_and_rare_earth_mining_potential_undifferentiated_asteroids_carbonaceous_chondrites` (MNRAS 2025): ICP-MS bulk composition of CI, CM, CR, CO, CV, CK and a ureilite; CI Orgueil Fe 25.93 wt%, Ni 7,719 ppm; Ni 2,779-15,469 ppm across CO and CV; no PGM columns. `schubert_2025_economical_extraction_platinum_main_belt_asteroids`: record only (the owner's "20-100 ppm" unchecked). `extracted_data/r114_gr_links_key_numbers.csv`.

## R115 - Primitive-class carbon and metal; AsteroidCatalog re-checked (2026-10-04)

At AsteroidCatalog@6a2cfbc:

- **rc-075:** v1.5.0 cut C-complex carbon to 0.04 (rc-010) but left D and Z at 0.30, T and P at 0.25; Tagish Lake (the D/Z/P analogue) carries 4.11 and 4.13 wt% C, so the cells are 7.3x and 6.1x; 67P dust (~45 wt% organic-like) is the counter-case: the owner's call (as rc-013 for ice).
- **rc-076:** B, C, Cb and F carry 0.01 metal; Ryugu has "no metal grains", so 0.01 is a ceiling.
- rc-007, rc-045, rc-046 applied; rc-001 declined; rc-002, rc-012, rc-013, rc-014 open (Xc metal 0.25 -> 0.32 as an albedo mixture).
- Agreeing: every DENSITY_EVIDENCE body with a Carry value matches Carry Table 1 (Ceres 2.13, Pallas 2.86, Interamnia 1.96, Mathilde 1.32, Pulcova 1.00, Daphne 2.03, Hermione 1.27, Elektra 1.84, Eugenia 1.34, Antiope 0.86, Lundia 1.64, Frostia 0.88, Klotho 4.16, Hestia 5.81, Eunomia 3.54, Juno 3.68, Parthenope 3.27, Ostro 2.59, Kleopatra 4.27, Lutetia 3.44, Sylvia 1.31, Camilla 2.28, Psyche 3.38, Patroclus 0.88); CV/CO 2.79/3.03; 67P ices 100 : 4.7 : 0.67.

`extracted_data/r115_taxonomy_carbon_metal_checks.csv`.

## R120 / R121 / R125 / R133 - Queue reads (2026-10-05 to 10-07)

- `wright_fleischer_1965_usgs_b1214a_geochemistry_platinum_metals` hosted (Bulletin 1214 chapter A, public domain): PGM abundances in rocks and meteorites summarised from the literature.
- `fornasier_2010_m_type_spectroscopic_survey` read from arXiv (not hostable): the M-type survey behind the Xk/M notes.
- `jones_mccubbin_2014_phosphate_minerals_ll_chondrites`: only the electronic appendix (X-ray maps for five LL chondrites) is open; no wt% figures.
- `lauretta_2024_bennu_in_the_laboratory` read from arXiv (CC BY-NC-ND there, not hostable): hummocky stones 1.55 ± 0.07 g/cm3, angular 1.69 ± 0.04 (Table 2, 12 stones); 637 Ryugu particles 1.79 ± 0.31.
- `lodders_bergemann_palme_2025_solar_system_abundances_ssreview` (read only): protosolar X=0.7060, Y=0.2753, Z=0.0187; "no obvious correlation of CI-chondritic to solar elemental abundance ratios with condensation temperatures is observed". `r133_lodders_2025_abundances_key_numbers.csv`.

## R152 - Candidate re-check (2026-10-12)

At AsteroidCatalog@86cfc54 (6a2cfbc is now 82a2905 after a history rewrite; `upstream_commit_map.csv`): cells unchanged (Cb metal 0.01; D/Z/T/P ice 0.25/0.25/0.10/0.15, carbon 0.30/0.30/0.25/0.25; B/C/Cb/F nickel-iron 0.01).

- **burbine_2024_testing_bus_demeo_with_meteorite_spectra** hosted; its Table A1 (1,489 RELAB spectra with group and class) in `extracted_data/r152_burbine_2024_table_a1.csv`.
- **rc-012 withdrawn:** of 10 CB/CH spectra one is Cb, six L, two X, one S; the seven Cb spectra are four L5 chondrites, Mighei (CM2), Y-82162 and Isheyevo; the one NEOWISE Cb albedo is 0.043 vs ~0.3 for iron-rich meteorites.
- **rc-076 narrowed to C:** howard_2010_cv3_modal_mineralogy_psd_xrd (CV3 metal 2-2.2 vol% reduced, 0.2-1.1 oxidised) and howard_2011_cm_modal_mineralogy_psd_xrd_part2 (CM metal under ~1 vol%) leave 0.01 standing for CV/CM-paired rows; B's 107 spectra run CV3 19, aubrite 16, lunar 14, CM2 12, L5 9.
- **rc-075 / rc-013 deepened:** Burbine's D matches CM 50%, iron 39%, CO 5% (collection bias); one of six Tagish Lake spectra is D. `wong_2024_jwst_lucy_trojans_oh_organics_co2` (arXiv): less-red and red Trojans "roughly correspond" to P and D; no 2 um band, ice depleted to ~10 m (~10 cm at poles); if the 3 um band is ice, P-like Trojans hold more (opposite to D 0.25 > P 0.15); aliphatic organics deeper on red (same order as D 0.30 > P 0.25). Surface-reachable ice is near zero.

`extracted_data/r152_taxonomy_analogue_checks.csv`.

## R155 - Jarosewich, Lodders 2003, Hiroi (2026-10-12; rc-085)

- `jarosewich_1990_meteorite_chemical_analyses` (ADS scan) Table 4 falls: Fe(m)+Ni+Co H 17.80, L 8.33, LL 3.56 wt%; the S/Sq/Q metal 0.06 "mean of LL (3.56 wt%) and L (8.33 wt%)" matches (5.945). CM2 C 1.82, CV3 0.43 wt%.
- `lodders_2003_solar_abundances_condensation_temperatures` Table 3 CI ppm: Ru 0.692, Rh 0.141, Pd 0.588, Os 0.486, Ir 0.470, Pt 1.004, Au 0.146; Fe 182,800, Ni 10,640, Co 502; all PGM in metal (19.39 wt%) = 17.4 ppm, half economicspace's IIIAB 35.5 ppm (Pt/Ir 3.75 vs CI 2.14; Pd/Pt 0.667 vs 0.586). Lodders backs only the chondritic half of the row's citation; its "~37 ppm" is 35.5 (36.5 with Au).
- **rc-085:** `hiro_i_zolensky_2001_tagish_lake_possible_d_type_sample` gives C 4-5 wt% and reflectivity 2-4% but no magnetite or sulfide figure, deferring to Brown 2000; the accessory modes upstream attributes to it are not there.

`extracted_data/r155_queue_open_copies_key_numbers.csv`.

## R160 - Tagish Lake composition pair (rc-085)

- `brown_2000_tagish_lake_fall_recovery_orbit_composition` (Science 290:320-325; UWO copy, not hostable): qualitative only: "magnetite is far more abundant than in most CMs", "In many places, magnetite has partially or completely replaced sulfides."; "Around 3.7 wt % carbon derives from carbonates" (vs 0.2-0.5 in CI/CM); total C 5.4 wt%.
- `gounelle_zolensky_2001_mineralogy_of_tagish_lake` (MAPS 37:737-761): the modal study; paywalled (DOWNLOADS.md).

`extracted_data/r160_tagish_lake_composition_key_numbers.csv`. rc-085 open: pull Zolensky, or upstream lists the split as unsourced.

## R177 - The LPSC-2001 abstract (2026-10-16)

Abstract #1616 (Gounelle, Zolensky, Tonui, Mikouchi; LPSC XXXII): "an abondant carbonate-poor lithology and a less common carbonate-rich lithology"; no modes. rc-085 unchanged. The row's author initial corrected to Nakamura K.

## R192 - The detailed-phase split ratios declare themselves unsourced (rc-172)

- `mineralogy.py` at AsteroidCatalog@84e026e, verbatim (count==1): "WHAT HAS NO SOURCE: every
  sulfide split as a number (the sources name the species, not a ratio this table could quote);
  the K alloy split; the CAI oxide fractions; and the metal of every class not named above --
  the C complex, P, D, Z, T, A, R, O and L."
- Class K keeps `_ALLOY_CV = {"taenite": 0.60, "kamacite": 0.40}` (`"K": _detail(_ALLOY_CV,
  _SULFIDE_NI),` count==1) while the module's own 1.8.1 fix moved every class with no source for
  its metal to `_ALLOY_OCTAHEDRITE = {"kamacite": 0.89, "taenite": 0.11}     # ~9 wt% Ni: no
  change`. K is not on that fix list although the same file names its alloy split unsourced.
- Arithmetic (computed here): lever-rule neutral taenite share = 0.106; _ALLOY_CV puts it
  at 0.60, about 5.6x neutral; Ni in K-class metal reads ~20.6 wt% against the ~9 wt%
  the coarse column assumed. taxonomy_composition.csv gives class K metal_fraction 0.08,
  so this moves value: economicspace master.py prices each alloy phase by its own derived
  composition (`_KAMACITE_NI` 0.065, `_TAENITE_NI` 0.30) and prints the neutral share itself:
  "(9.0 - 6.5) / (30 - 6.5) = 0.106".
- CAI accessories move numbers too: perovskite and hibonite take different base recoveries
  (0.40 vs 0.25), so the K/L perovskite-hibonite fractions are load-bearing unsourced values.
  The sulfide species ratios are attribution-only today: `_UTILITY_FAMILIES` asserts every Fe/Ni
  sulfide at one utility level, but the split decides where nickel sits if ore mineralogy ever
  prices differently.
- Registered sources that could supply them, all queued full texts:
  `king_schofield_2015_ci_modal_mineralogy_xrd` (ORO bitstream 403, re-probed R175),
  `howard_2011_cm_modal_mineralogy_psd_xrd_part2` and `howard_2010_cv3_modal_mineralogy_psd_xrd`
  (Elsevier closed per R152). No full text read this round; nothing extracted.

**rc-172** opened (citation): source the split ratios from institutional pulls of the three
queued studies, or apply NO SOURCE MEANS NO CHANGE to class K and label the rest as assumptions.

## R204 - completeness registration of the X-type survey (2026-10-19)

AsteroidCatalog CITATIONS.md section 3 (the literature behind its reference values) was swept work-by-work against sources.csv on 2026-10-19; author-year-only entries were invisible to every earlier DOI/URL/NTRS-accession token sweep, so this seam had never been checked end-to-end. Forty-six of the forty-seven works already carry registry rows, three of them under ids without the first-author surname: Hanus 2017 as adam_2017 (flagged as such by AC itself), Yokoyama et al. 2023 as ryugu_ivuna_2023, and Glavin et al. 2025 Nature Astronomy 9:199 as bennu_volatiles_2025. The single gap was Fornasier, Clark & Dotto (2011), Spectroscopic survey of X-type asteroids, Icarus 214:131-146 - the paper behind the upstream taxonomy.X_SPLIT_BOUNDS albedo convention. Registered this round as fornasier_2011_x_type_spectroscopic_survey [T1; registered_not_pulled]; DOI verified live against Crossref (10.1016/j.icarus.2011.04.022), no arXiv mirror found, publisher route paywalled - full text deferred to an institutional pull.

## R213 - AC two-tier phase table seam closed negative (2026-10-20)

Cross-tier consistency audit of reference/mineral_phases.csv vs mineral_phases_detailed.csv at AsteroidCatalog@84e026e (all 278 coarse rows, all 364 detailed rows): every refined child sums to its parent within rounding, and the only cross-tier deltas are documented design. README section 'Detailed phases: the alloy and the sulfides resolved' states that mineralogy.PHASE_DETAIL divides comp_phases entries into shares while DETAIL_ACCESSORIES adds new accessories inside the residual - exactly what the data show: perovskite + hibonite (K at 0.002+0.003, L at 0.003+0.005) and merrillite + chlorapatite (Q and every S-complex subclass at 0.004+0.002) carry empty refines fields as accessory markers, and the README's own comp_phases_detailed JSON sample matches the table values exactly.

Residual-fit invariant holds for all 32 spectral types: detailed totals never exceed 1.0 (tightest L at 0.998), so every accessory fits inside its coarse residual - no mass overflow exists anywhere in the pair.

Benign rounding class recorded to prevent a future false flag: X troilite children sum +1e-6 against their parent (0.022458 vs 0.022457) and Xc sums -1e-6, because five independent child values are each rounded at the sixth decimal; that is display precision of a share split, not an arithmetic violation. rc-172 stays open on its own claim (the split ratios have no source); nothing in this seam bears on it.

## R237 - the end-member candidates decided upstream (2026-10-21)

The owner chose the Tagish Lake end-member for the primitive types. AsteroidCatalog 1.10.0 (`6915077`, published as data-2026-10-21b, compared by value with data-2026-10-21):

- rc-075 applied: D, Z, T and P carbon_fraction 0.04 (bennu_volatiles_2025 Extended Data Table 1: Tagish Lake 4.11 and 4.13 wt%); X and Xc follow P, 0.08 to 0.02. Carbon and both phase columns moved on exactly the 40,394 predicted bodies.
- rc-013 declined: D and P ice stay 0.25 and 0.15; upstream's header now carries wong_2024_jwst_lucy_trojans_oh_organics_co2's reachable-ice point and the P-over-D ordering.
- rc-076 declined: the C row's 0.01 metal kept and labelled an upper bound in its notes.

AsteroidCatalog candidates: none open.

## R304 - spacevalue sibling citation seam opened and closed; two density-reference rows registered (2026-10-29)

economicspace PIP_SPEC at tip pins spacevalue at tag v0.2.0 alongside spacecost at v0.14.0; the package holds Stage 2 pricing (formerly modules/mineral_value.py) and from their #183 also Stage 4 cargo valuation, so its citation list is load-bearing for economicspace outputs but had never been swept against this registry - the same blind-seam class as the R204 author-year pass. Work-level resolution at tag d12f626: yfinance, USGS Mineral Commodity Summaries 2025 and 2026 editions (the 2025 row was present at HEAD; strict grep after a truncated first-pass hit list), World Bank Pink Sheet = worldbank_cmo_pink_sheet, LBMA fixings = lbma_precious_metals_fixings, Johnson Matthey PGM Market Report May 2026 = jm_pgm_market_report_2026, McDowell Space Activities in 2025 Table 22 = mc_dowell_2025_space_activities_gcat, Northrop Grumman LunA-10 rail network study = northrop_grumman_2024_luna10_lunar_rail_network, the eight meteorite analogue papers all already registered (verified at R302), Mars fact sheet row present - leaving only the density/formula cluster: Klein and Hurlbut Manual of Mineralogy plus Mindat.org and Webmineral.com, now registered as klein_hurlbut_manual_of_mineralogy T4 and mindat_webmineral_online_mineral_data_databases T3. spacevalue pyproject pins spacecost v0.14.0, identical to the economicspace pin: dependency graph consistent across all three repos at these tips.

## R312 - The pyroxene metadata formula omits one metal-site cation (2026-11-01)

`morimoto_1988_nomenclature_pyroxenes`, Bulletin de Minéralogie p535, specifies normalization
"to six oxygens, or to four cations". Page536 gives the standard M2M1T2O6 formula and
site-allocation sums T=2, M1=1 and M2=1. M2 and M1 denote two distinct cation sites.

At spacevalue@873b91c1ce51fd2f5fe9ead63ce171d755e73011, `spacevalue/catalog.py:1970`
stores the `pyroxene` formula as `(Mg,Fe,Ca)Si2O6`. This has only one metal-site cation
and two Si, three cations per six O. For the divalent Mg/Fe/Ca shorthand, the consistent
formula is `(Mg,Fe,Ca)2Si2O6`: two metal cations and two Si. A charge check with divalent
Mg/Fe/Ca, Si4+ and O2- gives -2 for the stored formula and zero for the corrected one.
The neighbouring orthopyroxene `(Mg,Fe)2Si2O6` already has four cations; enstatite
`MgSiO3` has the correct reduced stoichiometry and normalizes to the same count.

All eight committed `tests/data/prices-2026-10-07/mineral_value_catalog.*.csv` destination
fixtures carry the erroneous pyroxene formula. The formula field is serialized in catalog.py
(L2290); neither `spacevalue/cargo.py` nor economicspace `modules/calc.py` reads it.
The independent pyroxene yield is `iron:0.07`. Verdict: a metadata formula correction,
with no new yield, density or price derived. `rc-242`: restore the missing coefficient in
the current source and regenerated price metadata, preserving archived provenance.
`extracted_data/r312_pyroxene_formula_cation_count.csv`.

## R332 - Wholly residual bodies miss the bulk-silicate valuation floor (2026-11-02)

Source `spacevalue_full_residual_valuation_record_2026`:
spacevalue@873b91c1ce51fd2f5fe9ead63ce171d755e73011, `spacevalue/cargo.py`
and the committed Earth/cislunar price fixtures;
AsteroidCatalog@66fb47aaeb17aa7e11c023773a39765c1aa793fb, original
merge/derive/validate/enrich and supporting numerical modules;
economicspace@54e30b0ae82be71c987f08feb95630502b7f54f0, `modules/calc.py`;
spacecost@860bef9902aa67fec705875cd52fdb8e6def159f, original reference CSVs.

The catalogue contract explicitly says Unknown has four None fractions,
"so the residual is the whole body" (taxonomy.py L10-13; Unknown row
L561-570). Unknown phase cells are missing (mineralogy.py L337-346,
L566-571). Cargo's bulk residual comment says "value at silicate floor so it
doesn't vanish" (cargo.py L798), but the next line requires
`0.0 < frac_sum < 1.0`. The phase-table residual repeats the same strict
lower bound (L921-929). A zero total therefore gets neither the value nor a
loadable residual phase. `asteroid_best_phase_usd_per_kg` also returns zero
through its bulk floor (L1467-1468). Economicspace returns None at `bulk_value <= 0`
before checking mass or candidate feasibility (calc.py L8121-8123).

Twenty-four original valuation cases compare both destinations. All-zero,
all-None, all-NaN and absent coarse fractions, empty coarse/detailed phase
objects and a zero-fraction phase each produce bulk value 0, best value 0
and an empty phase table. The existing fixture quotes are 0.05 USD/kg on
Earth and 1,603.050708496265 USD/kg cislunar. Even a silicate fraction of
1e-12 restores the entire rock value under the existing remainder rule:

| representation | original Earth USD/kg | original cislunar USD/kg |
|---|---|---|
| zero named fraction, all mass residual | 0 | 0 |
| 1e-12 silicate, remainder residual | 0.05 | 1,603.050708496265 |
| explicitly 100% silicate | 0.05 | 1,603.050708496265 |

An in-memory diagnostic changes only the two lower comparisons to include
zero. Fourteen empty/zero cases then receive the declared whole-body
residual floor and one residual phase of fraction 1. Ten nonempty controls
retain their original bulk, best and phase values: epsilon, half/full
silicate, half metal and an explicit silicate phase at each destination.
Original replays agree, and phase-weighted values reproduce the diagnostic
bulk values. No price or material fraction is recalibrated.

Four complete original catalogue chains use a synthetic 2.7 km body at
a=1.2 AU, e=0.1, inclination 1 degree, H=15 and rotation 8 h. U is an
unrecognised synthetic source label; S is the recognised comparison. Each
is run with and without a supplied 1e13 kg mass. All four rows survive
validation and have no reported physical-row problems. U with measured mass
retains 1e13 kg and density 0.9703090571 g/cm3, takes comp_class Unknown,
and has missing fractions/phase cells. Its original cargo value is zero.

Eight complete consumer pairs run those original in-memory catalogue rows
through `evaluate_asteroid`, with actual Falcon 9 reusable, kerolox, all 46
operational rows, raw cargo, a single mission and no ISRU or aerocapture.
The finite-mass U body is originally rejected at the zero-value gate. After
the two guard changes it returns accepted, unprofitable mission results:

| destination | returned cargo kg | gross value USD | total cost USD |
|---|---|---|---|
| Earth surface | 391.142165 | 19.557108 | 1,746,081,377.494511 |
| cislunar | 3,261.850862 | 5,228,912.335548 | 1,683,342,646.289729 |

An original-code control explicitly supplying one full silicate phase gives
identical mission fields, including finite float.hex values and NaN
positions; only the two expected phase-provenance flags differ. The
diagnostic retains the unknown classification and invents no density or
mass. U without a measured mass still rejects after the mass-context check.
The four S consumer fixtures retain exactly matching results. Thus two
consumer dispositions change and six controls retain their outcomes.

Verdict: the residual floor disappears at exactly zero named fraction,
contrary to the stated whole-body residual contract. `rc-263`: include the
wholly residual case consistently in bulk, phase and best valuation while
preserving missing-mass exclusions and malformed-input reporting. This
checks the model's declared rock-floor assumption, not the true composition
of an unknown asteroid. Population incidence and ranking effects were not
measured. `extracted_data/r332_full_residual_valuation.csv`.

## R424 — Bennu B-type bound-water fraction review (2026-11-09)

`lauretta_2024_bennu_in_the_laboratory` identifies Bennu as a B-type asteroid and reports the sample as “hydrated (0.84–0.95 wt% H)” (Conclusions, p. 2481); Table 4 reports 0.90 ± 0.04 wt% H for fines, 0.93 ± 0.05 for intermediates, and 0.93 ± 0.01 for an aggregate (p. 2471). If all measured hydrogen were in H2O, the range corresponds to 7.51–8.49 wt% H2O-equivalent. AsteroidCatalog’s B row assigns ice_fraction=0.20 and mineralogy.py maps that entire group to water, which the downstream cargo valuation prices as water. The measured sample H therefore motivates review of the 20% B-row water proxy; hydrogen is not a direct water/ice assay, and returned regolith does not determine the asteroid interior or all B types. Verdict: bounded review candidate rc-334; no replacement value inferred. `extracted_data/r424_bennu_bound_water_vs_b_type_fraction.csv`.

## R437 — Bennu OH/H2O spectral distinction and sample context (2026-11-09)

Kaplan et al. (first published 2026-10-14), in “New Evidence from the Sample,” distinguish Bennu’s OH-bearing 2.74-μm global surface feature from the H2O-related 3.0-μm feature. The returned bulk aggregate has a narrower hydration feature with a 2.710 ± 0.002 μm minimum, compared with 2.74 ± 0.01 μm for global OVIRS observations, and lacks the 3.0-μm H2O bending-mode overtone. The authors infer that the subsurface sample contains “less adsorbed and/or structural water” than the optical surface and is primarily hydroxyl-dominated. Their conclusion treats the possible phosphate origin of the surface 3.0-μm feature as inconclusive.

This adds sample-versus-surface evidence to `rc-334`: Bennu’s hydration signatures do not establish a 20 wt% bulk water/ice fraction, and hydroxyl-bearing minerals must not be equated with free water. The paper does not quantify bulk H2O/ice abundance or establish Bennu’s interior or the B-type population. No replacement fraction is inferred. Extracted: `extracted_data/r437_bennu_water_hydroxyl_spectral_evidence.csv`.

## R438 — Bennu interlayer water evidence (2026-11-09)

King et al. (2026), “Hydration State of Bennu,” p. 1088, report pristine-sample smectite basal spacing of 12.6–12.4 Å, interpret it as monohydrated, and estimate “up to ~2 wt% water in the interlayer space” for saponite. They state that their XRD characteristics are consistent with a 1.25 wt% interlayer-water result reported by Yurimoto et al. (2026); that underlying study was not independently read in this round. On p. 1089, King et al. note OSIRIS-REx excavated material from as deep as ~50 cm and that this subsurface provenance could enhance apparent water relative to Bennu’s bulk surface.

These are local, bound-water and sample-specific results, not a whole-asteroid or B-class ice fraction. They strengthen the evidentiary review in `rc-334` but do not supply a replacement for `ice_fraction=0.20`. Extracted: `extracted_data/r438_bennu_xrd_interlayer_water.csv`.

## R477 — Tagish Lake accessory modes are sample-dependent (2026-11-09)

Izawa et al. (2010), Table 3, reports XRD/Rietveld modal abundances for seven Tagish Lake samples and a comparison sample. Across the seven study samples, magnetite spans 6–17 wt%, siderite 4–24 wt%, and pyrrhotite 10–18 wt%; calcite and pentlandite are reported at or below the table’s detection/reporting threshold in several samples. The paper identifies distinct magnetite/sulfide-rich and carbonate-rich, siderite-dominated lithologies and describes the meteorite as heterogeneous. These measurements show why the D/Z/P `_ACC_TL` entries (magnetite 0.05, troilite 0.03, carbonates 0.03) cannot be treated as a uniquely established Tagish Lake bulk recipe. Pyrrhotite is not troilite, the samples are not a demonstrated population-level D/Z/P composition, and replacing values from selected modes risks double-counting against the model’s coarse fractions.

`rc-343` asks for the upstream provenance and scope of these three absolute accessory fractions to be resolved; this paper supplies a relevant, quantitative comparator but no direct replacement for the modeled asteroid classes. The previously open `rc-085` was applied as a source-attribution correction and remains historical; this is new evidence. Extracted: `extracted_data/r477_izawa_tagish_lake_modal_ranges.csv`.

## R478 — CI meteorite modal data bear on an unsourced silicate split (2026-11-09)

King et al. (2015) used PSD-XRD on bulk samples of Alais, Orgueil and Ivuna. The abstract reports a “mixed serpentine/saponite phyllosilicate (81–84 vol%)” assemblage (printed p. 148). Table 1 (printed p. 154) gives Orgueil averages of 83.0 vol% phyllosilicate and 1.0 vol% olivine, and Ivuna averages of 82.5 and 2.0 vol%, respectively. The paper reports modal volume percentages for individual CI meteorite samples; AsteroidCatalog’s `_SIL_CI` is 95% phyllosilicates and 5% olivine as mass shares conditional on the silicate group, applied across CI-analogue classes. Those bases are not interchangeable without phase-density conversion and an explicit mapping of the modeled silicate subtotal.

`rc-344` records a citation/basis review of `_SIL_CI`; the paper supports phyllosilicate dominance but does not directly establish the exact 95/5 model mass split. Keep the values unchanged pending a documented conversion or a source that reports the needed mass-share basis. The PDF states CC BY on printed p. 149. Extracted: `extracted_data/r478_king_ci_modal_mineralogy.csv`.

## R479 — A Murchison comparator for the unsourced CM silicate split (2026-11-09)

Lee and Lindgren (2016), Table 4 (printed p. 1007), reproduce XRD modal results attributed to Howard et al. (2011) for Murchison: 72.5 vol% phyllosilicates and 23.4 vol% olivine plus orthopyroxene, with sulfide 1.8%, calcite 1.2%, and magnetite 1.1%. The article identifies Murchison as among the least-altered CMs and reports its phyllosilicate class as type 1.5. Normalizing only its reported phyllosilicate and anhydrous-silicate modes gives 75.6 vol% phyllosilicates; this comparison is calculated here and remains a volume share.

AsteroidCatalog `_SIL_CM` sets phyllosilicates/olivine/pyroxene to 0.85/0.10/0.05 as conditional mass shares and applies that fixed mix to Cg/Ch/G. The Murchison result is a sample-specific volume comparator, not a mass-based replacement or a measurement of all CM subclasses. `rc-345` asks for the missing source and the analogue/basis mapping to be documented; values remain unchanged pending evidence on that basis. The publisher footer states all rights reserved, so the paper is not hosted. Extracted: `extracted_data/r479_murchison_cm_modal_mineralogy.csv`.


R480 — DeMeo and Carry (2015), pp. 16–18, describe X-complex spectra as “compositionally degenerate” because they span the darkest to brightest asteroid surfaces, with albedos from a few percent to 50%. They distinguish spectral classification from compositional inference and note that surface spectra are affected by grain size, temperature, geometry and space weathering. AsteroidCatalog assigns bulk `silicate_fraction` 0.44, 0.47, 0.65 and 0.45 to X, Xc, Xe and Xk. The source does not supply these bulk fractions; albedo and spectral grouping alone do not validate them. `rc-346` records this support/mapping gap without proposing replacement values. The cited PDF is hosted by MIT; no redistribution licence was identified, so no copy is hosted. Extracted: `extracted_data/r480_x_complex_taxonomic_degeneracy.csv`.

R482 — Abell and Gaffey’s NASA NTRS record for their LPSC XXXI paper reports that 349 Dembowska has a surface OPX:olivine ratio of 45:55, with variation of approximately 20%. AsteroidCatalog’s unsourced R-type conditional silicate split assigns 0.60 olivine and 0.30 orthopyroxene, or 33.3:66.7 when normalized to those two phases; it also assigns 0.05 each to pyroxene and plagioclase. The reported Dembowska surface ratio differs from the model’s two-phase ratio, but it is one asteroid’s surface spectrum and does not determine bulk mass fractions or the whole R-type mix. `rc-348` records the comparison and asks for the surface-to-bulk and modal-to-mass mapping; no replacement is inferred. The NTRS record says the work is public use permitted but has no available download. Extracted: `extracted_data/r482_dembowska_surface_opx_olivine_ratio.csv`.


R484 — Smith et al. (2004) report that CV chondrite carbon abundance ranges from 0.3 to 1.8 wt%, mean 0.77 wt% (printed p. 2028, citing Kerridge 1985 and Pearson 2003); their CV-affinity meteorite NWA 1152 was measured at 1.1 wt% bulk carbon on p. 2028. AsteroidCatalog labels K-type as a CV/CO chondrite analogue but sets bulk `carbon_fraction=0.08` (8 wt%) without a source. The comparison raises a substantial analogue/value gap, but a single CV-affinity meteorite and a literature range do not establish the composition of K-type asteroids or the CO end of the analogue. `rc-350` records the challenge without inferring a replacement. The paper cites the earlier sources for the group range; those references were not independently assessed in this round. Extracted: `extracted_data/r484_cv_carbon_comparator.csv`.


R485 — Scott et al. (2015), Asteroids IV, p. 578, state that magnesian A-types tend to be olivine-rich at approximately 70–90% abundance, while ferroan A-types have spectra consistent with a monomineralic interpretation. AsteroidCatalog’s unsourced A-type conditional silicate split is 95% olivine and 5% orthopyroxene. The literature distinguishes A-type subgroups; the 95% assumption may fit some ferroan cases but exceeds the stated magnesian range and does not represent the group’s reported diversity. The chapter discusses spectral abundance, not bulk mass fraction, so it does not provide a direct replacement. `rc-351` records the need for a subtype- and basis-specific mapping. Extracted: `extracted_data/r485_a_type_olivine_abundance.csv`.


R486 — Cloutis et al. (2006) infer from 3628 Božněmcová’s 0.35–1.65 µm reflectance spectrum that the surface contains about 55–75 wt% clinopyroxene, 20–33 wt% plagioclase, and 0–20 wt% olivine (printed p. 1159). The paper identifies 3628 Božněmcová as the archetype assigned to the O class (p. 1148). AsteroidCatalog assigns the O class an unsourced conditional silicate split of 50% olivine and 50% orthopyroxene, with no plagioclase or clinopyroxene specified. The spectral interpretation directly challenges that phase mapping, but this is one asteroid’s surface composition, not proof of the whole O class or bulk interior. `rc-352` records the missing archetype-to-phase and surface-to-bulk mapping; no replacement is inferred. The paper notes limited spectral coverage and observational quality. Extracted: `extracted_data/r486_boznemcova_o_type_surface_mineralogy.csv`.


R487 — Kwon et al. (2022), p. A173 (printed p. 11), state that Tagish Lake “has been suggested as one of the best meteorites for D-, T-, and P-type red asteroids because their slopes are similar,” but their comparison finds Tagish Lake much darker and its VNIR/LNIR slopes unlike the large T-type spectrum. Their CI spectra best match the large T-type spectra across the compared VNIR–LNIR shape and OH-band properties (pp. A173, 11–12). The paper studied large T-type surface spectra and says T type is relatively ill-constrained as an independent group (p. A173, p. 1); these observations do not measure bulk carbon abundance. AsteroidCatalog assigns T carbon_fraction 0.04 and its note attributes that value to the D-type Tagish Lake 4.1 wt% reading while stating T has no meteorite analogue of its own. `rc-353` records the analogue-to-class and surface-spectrum-to-bulk-carbon mapping gap; no replacement value is inferred. The article states CC BY 4.0 (p. A173, p. 1). Extracted: `extracted_data/r487_large_t_type_surface_analogue.csv`.


R501 — C-type returned-sample water comparator (2026-11-09)

AsteroidCatalog at `9d971b5` assigns `reference/taxonomy_composition.csv` C `ice_fraction` = 0.15 and maps the C-class ice phase to water in `asteroid_catalog/mineralogy.py` `PHASE_SHARES`. Yokoyama et al. report for the returned C-type asteroid Ryugu sample “The total H2O is 6.84 wt.%” and distinguish 0.30 wt.% interlayer H2O from 6.54 wt.% structural-OH H2O (Science 379(6634), p. 8). Ryugu is a sample-level CI-like comparator, not a class mean; the result is mostly chemically bound water rather than free ice. It therefore does not directly replace or falsify the 15% class estimate, but exposes a boundary and representativeness gap in treating that estimate as an ice fraction. `rc-367` records the comparator and asks that the class-level proxy and water state be made explicit; no replacement value is inferred. Extracted: `extracted_data/r501_yokoyama_ryugu_c_type_water_content.csv`.


R502 — Iron-meteorite PGM distribution comparator (2026-11-09)

AsteroidCatalog `asteroid_catalog/taxonomy.py` sets `_PGM_BASELINE_PPM = 37.0`; the preceding comment calls it approximately 37 ppm total PGM+Au and a “mean iron meteorite” figure, while the code says this baseline has no source. Cannon, Gialich & Acain compile measured iron-meteorite PGM data and statistically resample ten samples per group 100 times (section 2.2, p. 4). Their Table 2 reports a 40.78 ppm median total PGM grade and 14.70–107.86 ppm 10th–90th percentiles (p. 4); these totals exclude Au, and the discussion says the iron-meteorite values represent 100% metal upper values and cannot locate a particular asteroid within the distribution (p. 6). This is a measured PGM-only comparator, not an Au-inclusive mean or a taxonomy-specific estimate. `rc-368` records the attribution and boundary gap; retain 37.0 ppm pending a compatible PGM+Au baseline and do not derive class factors from this distribution alone. Extracted: `extracted_data/r502_cannon_iron_meteorite_pgm_percentiles.csv`.


R503 — Taxonomic PGM factors lack a published calibration (2026-11-09)

AsteroidCatalog `asteroid_catalog/taxonomy.py` assigns fixed PGM factors of 2.0 to M/Xk/X/Xc, 1.5 to Xe/E, 0.5 to A/R/O, and 0.2 to V; its comment says none of the table’s own numbers has a source. Cannon, Gialich & Acain report broad iron-meteorite PGM-grade percentiles (Table 2, p. 4) and state that there is “no known way to remotely identify where an asteroid falls along the wide distributions” (p. 6). Their analysis supplies distributional context but no mapping from asteroid spectral classes to these factors. `rc-369` records the calibration gap; retain the factors only as explicit model scenarios pending a class-matched published basis. Extracted: `extracted_data/r503_cannon_pgm_remote_inference_limit.csv`.

## R514 — CM sulfide split compared with ALH 83100 XRD modes (2026-11-10)

`lindgren_lee_et_al_2020_alh83100_cm_sulfide_modal_xrd` — Lindgren et al., Table 2 (printed p. 74), report XRD modal mineralogy for unheated ALH 83100: pyrrhotite 0.9 vol%, pentlandite 1.2 vol%, and total Fe(Ni) sulphide 2.1 vol%. The paper labels ALH 83100 as petrologic type 1.2 and says the measurements are typically accurate to less than 5 vol% (pp. 74–75). The present-study modal values imply a 42.9/57.1 pyrrhotite/pentlandite split by volume within the reported sulphide modes; the paper notes the earlier Howard et al. (2011) analysis did not individually quantify the three sulphide minerals. AsteroidCatalog's `_SULFIDE_CM` applies a 65/35 split across CM-related taxonomy rows; the sample's volume modes differ, but they do not establish class-wide mass shares. Open **rc-380** to review the fixed split or label it as an assumed distribution; no replacement is inferred. Extracted: `extracted_data/r514_alh83100_cm_sulfide_modal_xrd.csv`.

## R518 — Tagish Lake soluble-organic share comparator (2026-11-10)

Grady et al. (2002), abstract (p. 713), report that a small pristine Tagish Lake chip contained 5.81 wt% total carbon, about 2.6 wt% organic carbon, and that “around 2% of the organic material is thermally labile and solvent soluble.” The abstract cautions that the chip’s carbon abundance may be artificially high because carbonate decomposition dominated its carbon inventory. AsteroidCatalog `asteroid_catalog/mineralogy.py` assigns `_CARBON_PRIMITIVE` shares of 0.60 to `organics` (soluble organic matter) and 0.40 to `carbon` (insoluble macromolecular organic matter) for P, D, Z and T; the 0.60 share is 30 times the Tagish Lake sample comparator. This single, heterogeneous meteorite sample does not establish a class-wide D/Z/P/T split or prove the measurement definitions match the model phases. rc-384 records the unsourced split for review; no replacement is inferred. `extracted_data/r518_tagish_lake_organic_matter_split.csv`.

## R541 — Tagish Lake accessory-mode comparator (2026-11-10)

`schrader_etal_2024_tarda_tagish_lake_modal_mineralogy`: §3.1.2 reports one Tagish Lake sample, ASU1684_C1, as most similar to the carbonate-rich lithology; Table 2 gives “Ca-carbonate (~3.2 vol.%; dolomite and calcite), magnetite (~4.6 vol.%), Fe-sulfide (~1.9 vol.%; pyrrhotite and pentlandite)” (accepted manuscript p. 42). The method is digital point counting; the paper treats area percent as equivalent to volume percent and notes identified mineral abundances are lower limits where fine-grained matrix falls below mapping resolution (§2.1; Table 2 notes).

Upstream: AsteroidCatalog `asteroid_catalog/mineralogy.py` at `AsteroidCatalog@99781b65fb792a844140c49cdadfa123ebc9b505` keeps `_ACC_TL` at 0.05 magnetite, 0.03 troilite and 0.03 carbonates for D/Z/P; the module defines these as absolute body mass fractions. Verdict: this peer-reviewed study adds a direct, quantitative Tagish Lake sample comparator and strengthens the open basis review in `rc-343`; it reports volume modes for one carbonate-rich sample, with pyrrhotite/pentlandite rather than troilite, and does not establish representative D/Z/P mass fractions. No conversion or replacement value is inferred. Extracted: `extracted_data/r541_schrader_tagish_lake_modal_comparator.csv`.

## R552 — CI sulfide species-split citation gap (2026-11-10)

`harrison_etal_2025_ryugu_ci_sulfide_mineralogy` — Harrison et al. report 0.3–0.4 area% total Fe-sulfide in Orgueil and Ivuna; their Results describe Fe-sulfides as “predominantly pyrrhotite” and say “Pentlandite is rare” (printed p. 510). The article identifies rare cubanite as well, but gives no quantitative pyrrhotite/pentlandite ratio. At AsteroidCatalog@99781b65fb792a844140c49cdadfa123ebc9b505, `_SULFIDE_CI` assigns pyrrhotite 0.70 and pentlandite 0.30 to detailed-phase rows B, C, Cb and F. The measurements are sample-level, coarse-grain observations and do not set a class-wide mass ratio. Open **rc-418** to document the split’s basis or label it an estimate; no replacement is inferred. Extracted: `extracted_data/r552_harrison_ci_sulfide_species.csv`.

## R553 — S-complex subtype phase-share basis (2026-11-10)

DeMeo & Carry (2015), Table 1 (printed p. 17), maps the Gaffey seven-class mineralogical scheme to Bus and Bus-DeMeo S-complex taxonomy and describes the Gaffey system as primarily separating olivine-to-orthopyroxene ratio. The chapter distinguishes detailed mineralogical characterization from taxonomy (p. 14). AsteroidCatalog `asteroid_catalog/mineralogy.py` assigns conditional silicate mass shares of 75/12/3/10 to Sa, 45/35/8/12 to Sr, and 30/30/20/20 to Sv (olivine/orthopyroxene/pyroxene/plagioclase). The source supports mineralogical diversity but does not report these Bus-DeMeo subtype bulk mass fractions or the conversion basis. `rc-419` records the review gap; no replacement values are inferred. Extracted: `extracted_data/r553_s_complex_subtype_taxonomy_vs_phase_splits.csv`.

## R554 — Aubrite sulfide-share sample comparison (2026-11-10)

Wilbur et al. (2022), Table 2, report modal sulfide abundances for 16 aubrite meteorite samples in vol.% with stated uncertainty of ±2.3–7.2 vol.%; total sulfides range from 0.1 to 61 vol.%. Modes include alabandite in addition to troilite, daubréelite and oldhamite. Bishopville A reports 0.6 vol.% troilite and 1.9 vol.% oldhamite; Norton County 983 reports 3.7 troilite, 5.6 alabandite, 0.5 daubréelite and 51 oldhamite vol.%. AsteroidCatalog `PHASE_DETAIL[E]` applies 0.60/0.30/0.10 conditional mass shares to troilite/oldhamite/daubréelite and omits alabandite. These sample-specific volume modes show heterogeneity and do not set representative mass shares for E-type bodies. `rc-420` records the scope and conversion review; no replacement is inferred. Extracted: `extracted_data/r554_wilbur_aubrite_sulfide_modal_modes.csv`.

## R558 — CV/CO CAI population comparator (2026-11-10)

Dunham et al. (2023), Table 3, compile 3,027 CAIs from 12 CV chondrites (mean 5.4 area%, range 0.7–13.1) and 1,332 CAIs from 15 CO chondrites (mean 1.5 area%, range 0.5–3.6); hibonite-rich CAIs are classed as rare in CV and common in CO. At AsteroidCatalog@800a4ca377823edc3ea205b9069b29db147f2b63, `asteroid_catalog/mineralogy.py` maps K to CV/CO and L to a CV3 possibility; `DETAIL_ACCESSORIES` assigns perovskite/hibonite absolute body mass fractions of 0.002/0.003 for K and 0.003/0.005 for L. Total CAI area abundance and qualitative hibonite-rich frequency do not quantify those individual phases or convert area to body mass. Verdict: population context only; no contradiction or replacement value is established, so no new revision candidate is opened; the unsourced CAI oxide fractions remain within the prior scope of rc-172. Extracted: `extracted_data/r558_dunham_2023_cai_population_cv_co.csv`.

## R568 — Ordinary-chondrite PGE phase-partition comparator (2026-11-10)

`gilmour_herd_2020_ordinary_chondrite_pge_partition` — Gilmour & Herd, Table 4 (journal pp. 679–702), report taenite/kamacite PGE partition coefficients by chondrite group: H has Ru 3.3, Pd 5.4, Os 2.1, Ir 1.9 and Pt 3.0; L has Ru 1.9, Rh 1.5, Pd 3.3, Os 2.4, Ir 2.2 and Pt 2.2; LL has Ru 3.5, Rh 3.0, Pd 4.5, Os 1.9, Ir 1.9 and Pt 2.2. The study reports higher PGE concentrations in taenite, with within- and between-grain variation. At spacevalue `catalog.py` (`spacevalue@f836611f15dbb0ef511fe134bd5ac8192e3bea16`), `_TAENITE_OVER_KAMACITE` uses Co=0.4, Cu=3.0, Pt=2.0, Pd=3.0, Au=3.0, Rh=1.5 and defaults other elements to 1.0 in deriving alloy-phase yields. The measured PGE coefficients differ from several settings and vary across H/L/LL groups; ordinary-chondrite data do not establish representative coefficients for asteroid metal classes. Verdict: comparator supports review of the generic multipliers, but no universal replacement is inferred; open `rc-433`. Extracted: `extracted_data/r568_gilmour_herd_pge_partition_coefficients.csv`.

## R581 — T-type ice-fraction basis (2026-11-11)

`asteroidcatalog_ttype_ice_fraction_code_current_2026`: AsteroidCatalog assigns T-type `ice_fraction` 0.10. The taxonomy module says every ice fraction lacks a source, and the T-row note gives no basis for this value; it only says the carbon fraction borrows from D-type Tagish Lake and that T has no meteorite analogue of its own. Kwon et al., “Probing the surface environment of large T-type asteroids,” *A&A* 666 (2022), A173, observes OH absorption but no diagnostic water-ice bands above noise on (96) Aegle and (570) Kythera (Abstract, printed p. 1). The authors suggest that large T types may have had “abundant water ice at their birth” before heating melted it (§4.1, printed p. 11). This supports a possible water-bearing history, not a quantitative present-day bulk or mineable ice fraction. Verdict: request a T-type-specific mass-fraction basis that distinguishes accretion-era ice, present interior water, hydrated minerals, and accessible surface material; retain 0.10 as an explicitly unverified scenario until such evidence exists. No replacement inferred. **rc-444**. Extracted: `extracted_data/r581_ttype_ice_fraction_context.csv`.

## R582 — C-complex subtype water-fraction basis (2026-11-11)

`asteroidcatalog_c_subtype_ice_fraction_code_current_2026`: AsteroidCatalog assigns class-level `ice_fraction` values of 0.18/0.12/0.10/0.10/0.15/0.12 to Cb/Cg/Cgh/Ch/F/G; its taxonomy header says every ice fraction lacks a source. The C-complex estimates stand for bound/interior water, and `mineralogy.py` maps them to water. Beck et al. (2021), “Water” abundance at the surface of C-complex main-belt asteroids, calibrate a combined 2.75/2.80-μm metric against meteorite thermogravimetric measurements; the Abstract reports a high calibration uncertainty of 4 wt% H2O and a 4.5 wt% volume-average surface-equivalent water content for C-complex MBAs excluding Ceres. That population-scale surface estimate does not supply subtype-specific values or whole-body interior fractions. Verdict: request a subtype-specific empirical or modeled basis and explicit water boundary; retain the current values only as unverified scenarios, with no replacement inferred. **rc-445**. Extracted: `extracted_data/r582_c_subtype_water_fraction_context.csv`.

## R583 — S-complex zero-water scope (2026-11-11)

`asteroidcatalog_s_complex_zero_water_code_current_2026`: AsteroidCatalog assigns `ice_fraction=0.00` to S, Sa, Sk, Sl, Sq, Sr and Sv, and `mineralogy.py` maps this group to water. McAdam et al. (2024), *The Planetary Science Journal* 5:254, report 27 of 33 observations with detectable 3 μm features at ≥1% band depth within error (Abstract, printed p. 1); the discussion identifies OH/H2O signatures on 23 nominally anhydrous S-type asteroids (§4.3, printed p. 13). The article says the 3 μm region cannot distinguish OH from H2O and lists endogenic hydrated minerals, solar-wind OH and exogenic hydrated minerals as possible origins (§2, printed p. 201). These surface detections challenge an unqualified zero-water interpretation but establish no bulk or class-level extractable-water amount. Verdict: define what the zero excludes and retain it only for that stated boundary until matched evidence is available; no replacement inferred. **rc-446**. Extracted: `extracted_data/r583_s_complex_hydration_context.csv`.

## R585 — P/D/Z interior ice fraction basis (2026-11-11)

`asteroidcatalog_dz_ice_fraction_code_current_2026` and `asteroidcatalog_p_ice_fraction_code_current_2026`: AsteroidCatalog assigns D and Z `ice_fraction=0.25` and P `ice_fraction=0.15`; its module describes the fractions as approximate defaults where direct measurements are absent. Jones et al. (1990) report that only 1 of 10 sampled P/D spectra shows even a weak H₂O absorption (summary, printed p. 190), yet infer that D asteroids, especially Trojans, “may have had a substantial (≈ 50%) ice component” by comparison with Galilean-satellite ice/rock ratios (printed p. 187). They say the P/D objects may retain interior ice, but this is a formation and thermal-evolution hypothesis, not a measured present-day D/Z bulk or accessible-water fraction. Verdict: request class-specific bases for D/Z and P that distinguish accreted ice from present interior and mineable water; retain 0.25 and 0.15 only as unverified scenarios. No replacement inferred. **rc-448** reviews D/Z; **rc-449** reviews P. Extracted: `extracted_data/r585_dz_interior_ice_fraction_context.csv`.

## R591 — Generic terrestrial price for silicate phases (2026-11-11)

`spacevalue_silicate_reference_price_code_current_2026`: current `spacevalue/catalog.py` assigns a terrestrial reference price of 0.05 USD/kg to olivine, pyroxene, orthopyroxene, enstatite, and the catch-all silicates row. `fetch_reference_table` writes the same generic `USGS/LME/mineralogy reference` label for every row. Only olivine is described as industrial olivine sand; the rows do not identify a matching grade, sale product, delivery point, or source for the price. The economicspace verification worksheet flags its olivine, enstatite, and silicate price inputs as needing backing in the archived run. The Indian Bureau of Mines December 2025 Table 6(a) lists prices for selected minerals and grades, but no olivine or silicate-phase price; it is context only and does not validate the 0.05 USD/kg values. Verdict: cite a matching product/grade and price date for each row, or label these shared prices as engineering scenarios; no replacement inferred. `rc-455`. Extracted: `extracted_data/r591_silicate_terrestrial_price_basis.csv`.

## R592 — Terrestrial price boundary for Fe-Ni alloy phases (2026-11-11)

`spacevalue_unpriced_fe_ni_alloy_code_current_2026`: `spacevalue/catalog.py` states that the three derived Fe-Ni alloy phases have no market price of their own and passes `None` as the reference price for kamacite and taenite. Both rows still carry Fe/Ni and trace-element yield vectors. The archived economicspace Stage 2 1.12.0 Earth-surface table exports both as `unpriced`, with blank terrestrial prices; the verification sheet flags I20 and I23 and states that a missing terrestrial quote is priced as zero. Its generated `USGS/LME/mineralogy reference` label is assigned even when the quote is blank. The registered USGS iron-scrap and World Bank nickel prices are constituent-market benchmarks, not quotes for raw meteoritic kamacite or taenite. Verdict: make the Earth-sale boundary explicit (unpriced by design, or a defined Fe-Ni/trace-metal product with a matched netback source); do not present zero as a quoted market value or infer a replacement from constituent yields. `rc-456`. Extracted: `extracted_data/r592_unpriced_alloy_phase_earth_route.csv`.

## R597 — Oxidized-CV sulfide species split (2026-11-11)

`asteroidcatalog_detailed_sulfide_split_code_current_2026`: AsteroidCatalog@800a4ca377823edc3ea205b9069b29db147f2b63 assigns `_SULFIDE_NI` as pentlandite 0.50 / pyrrhotite 0.50 and applies it to Cgh (CK) and K (oxidized CV) detailed-phase rows. The module's own source audit says every sulfide split is unsourced as a number. Howard, Benedix, Bland & Cressey, “Modal Mineralogy of CV3 Chondrites by PSD-XRD,” LPSC 40 (2009), abstract 1235, reports total sulfide modes of 2.4–5.1 vol% for reduced CV3 and 2.9–8.1 vol% for oxidized CV3 (p. 1), and notes that CV3 subgroups are distinguished partly by “the Ni content of sulphide” (p. 1). These aggregate modal abundances and the classification criterion do not report a pyrrhotite/pentlandite ratio or establish the model's conditional mass split. Verdict: review the 50/50 split as an explicit scenario or supply a subtype-matched, species-resolved mass basis; no replacement inferred. `rc-460`. Extracted: `extracted_data/r597_cv3_sulfide_split_context.csv`.

## R598 — CK/Cgh conditional silicate split (2026-11-11)

`asteroidcatalog_ck_cgh_silicate_split_code_current_2026`: AsteroidCatalog@800a4ca377823edc3ea205b9069b29db147f2b63 assigns Cgh the modeled silicate-group shares phyllosilicates 0.50, olivine 0.40 and pyroxene 0.10; its adjacent comment says CK chondrites are olivine-rich but gives no numerical derivation. Martin et al., “REE and Hf distribution among mineral phases in the CV–CK clan,” *Geochimica et Cosmochimica Acta* 120 (2013), Table 2 (printed p. 500), report for the mapped CK4 sample NWA 5798 olivine 54.1%, low-Ca pyroxene 14.6%, high-Ca pyroxene 5.3%, plagioclase 4.2% and matrix 9.4%; the text says the matrix is nearly all recrystallized into olivine. This sample-level modal map is not a class-wide conditional mass split, and its phases do not map one-to-one to the model's three categories. The authors caution that mapped areas “may not be entirely representative for the whole rock” (printed p. 511). Verdict: request a documented CK/Cgh source-to-model mapping or label the 50/40/10 shares as a scenario; no replacement inferred. `rc-461`. Extracted: `extracted_data/r598_ck_cgh_silicate_modal_comparator.csv`.

## R599 — K/CV conditional silicate split (2026-11-11)

`asteroidcatalog_k_silicate_split_code_current_2026`: AsteroidCatalog@800a4ca377823edc3ea205b9069b29db147f2b63 assigns K the shared `_SIL_CV` split of olivine 0.75, pyroxene 0.20 and plagioclase 0.05; the nearby code comment identifies K with CV/CO chondrites and gives no numerical derivation. Martin et al., “REE and Hf distribution among mineral phases in the CV–CK clan,” *Geochimica et Cosmochimica Acta* 120 (2013), Table 2 (printed p. 500), report for the mapped CV3 sample NWA 5772 olivine 17.0%, low-Ca pyroxene 25.4%, matrix 47.3% and mesostasis 8.7%; the text describes the matrix as “rich in phyllosilicates.” This single CV3 sample is not a CV/CO class-wide conditional mass split, and its matrix/mesostasis categories do not map one-to-one to the model's silicate groups. The study cautions that mapped areas “may not be entirely representative for the whole rock” (printed p. 511). Verdict: request a documented CV/CO source-to-model mapping or label the 75/20/5 shares as a scenario; no replacement inferred. `rc-462`. Extracted: `extracted_data/r599_k_cv_silicate_modal_comparator.csv`.

## R601 — L-type conditional silicate split (2026-11-11)

- `asteroidcatalog_l_silicate_split_code_current_2026`: AsteroidCatalog assigns L-type silicates shares of 0.60 olivine, 0.30 pyroxene and 0.10 plagioclase; the adjacent code comments provide no numeric derivation.
- `de_kleer_2026_jwst_spinel_rich_l_type_mineralogy`: the registered abstract reports JWST MIRI surface spectra for five spinel-rich L-types, with Mg-rich olivine and a component interpreted as spinel or amorphous olivine; the spectra resemble oxidized CV3 Allende. It gives no conditional bulk silicate mass shares. The paper’s CAI conclusion concerns accessory phases, not the modeled 60/30/10 split.
- Verdict: request a documented L-type source-to-model mapping or identify the current shares as a scenario. These selected surface spectra do not establish a class-wide bulk mass distribution; no replacement is inferred. **rc-464** records the gap, scoped separately from rc-172’s CAI/accessory-phase question.
- Extracted: `extracted_data/r601_l_type_silicate_split_context.csv`.

## R603 — Ordinary-chondrite modal comparator for S-complex silicate shares (2026-11-11)

Dunn et al. (2010), Table 5 (printed p. 131), report XRD whole-rock modal means and 1σ for 48 equilibrated type 4–6 H, L and LL meteorites. The table lists olivine, low- and high-Ca pyroxene, plagioclase and troilite as separate phases; its conclusion says olivine plus low-Ca pyroxene comprise 50–75 wt% of ordinary chondrites (printed p. 133). AsteroidCatalog@800a4ca377823edc3ea205b9069b29db147f2b63 assigns `_SIL_OC` shares 0.58/0.24/0.06/0.12 to S, Sq, Q, Sk and Sl. The meteorite group means are whole-rock values and do not document the mapping to those taxonomy classes or the conditional four-phase vector. Verdict: comparator only; no contradiction or replacement value inferred. **rc-466**. Extracted: `extracted_data/r603_ordinary_chondrite_modal_averages.csv`.

## R604 — HED sample modal ranges and the V-type silicate vector (2026-11-11)

Li and Milliken (2015), in the study description and Tables 1–2, report modal mineral ranges across 14 eucrites and 13 diogenites: clinopyroxene 0.3–36.5%, orthopyroxene 5–97.8%, olivine 0–91%, and plagioclase 0–61%. AsteroidCatalog@800a4ca377823edc3ea205b9069b29db147f2b63 assigns V-type conditional silicate shares of 0.45 pyroxene, 0.15 orthopyroxene, 0.37 plagioclase and 0.03 olivine. The sample ranges show lithologic variation and do not state the mixture weights or volume-to-mass conversion for a representative V-type body. Verdict: comparator only; no contradiction or replacement value inferred. **rc-467**. Extracted: `extracted_data/r604_hed_modal_mineral_ranges.csv`.

## R605 — X-complex mixture and ice-fraction basis (2026-11-11)

AsteroidCatalog@800a4ca377823edc3ea205b9069b29db147f2b63 `taxonomy.py` assigns X and Xc ice fractions of 0.05 and 0.04. The same module describes X as a P/M/E mixture of 58%/37%/4% by object count and Xc as 54%/36%/9%; component ice fractions are P 0.15 and M/E 0.00. Its module note says every ice fraction lacks a source. The code gives no meaning or mass-basis rule that derives the X/Xc values from those components, and number shares do not themselves define a bulk mass fraction. Verdict: document a matched aggregation basis or label the values as scenarios; no replacement inferred. **rc-468**. Extracted: `extracted_data/r605_x_complex_ice_fraction_mixture.csv`.

## R606 — Q-class zero-water boundary and C-class recheck (2026-11-11)

`rc-367` already records and applies the C-class `ice_fraction=0.15` scope note: `yokoyama_2023_ryugu_c_type_sample_water_content` and current AsteroidCatalog `taxonomy.py` cite the Ryugu sample at 6.84 wt% H₂O, predominantly structural OH (p. 8), as a bound-water comparator. `beck_etal_2021_c_complex_surface_water_abundance` reports “On average C-complex Main-Belt Asteroids (MBA) have water contents of 4.5 wt%” (Abstract, printed p. 1; volume average excludes Ceres), a surface-population estimate that does not contradict the scoped C-class scenario. No duplicate C candidate opened.

`asteroidcatalog_q_zero_ice_fraction_code_current_2026`: AsteroidCatalog assigns Q `ice_fraction=0.00` and describes Q as a fresh/unweathered ordinary-chondrite analog; the taxonomy module says “every ice fraction” has no source. `mineralogy.py` gives Q metal, silicate and carbon groups but no ice group. Verdict: request a Q-specific basis and state what the hard zero excludes; no numerical replacement inferred. This is distinct from `rc-446` (S-complex zeros) and the applied C-class `rc-367`. **rc-469**. Extracted: `extracted_data/r606_q_zero_water_fraction.csv`; `extracted_data/r606_c_class_water_fraction_context.csv`.

## R607 — M-class zero-water scope (2026-11-11)

`asteroidcatalog_m_class_zero_ice_fraction_code_current_2026`: AsteroidCatalog assigns M `ice_fraction=0.00`; its taxonomy module says every ice fraction lacks a source. Rivkin et al. (2000), *Icarus* 145, abstract printed p. 351, report “over 35% of them have absorption features at 3 μm diagnostic of water of hydration” in a combined 27-object M-class sample; detections are size-dependent (75% above 65 km, 10% below). These are surface hydration observations, not a bulk or accessible-water mass fraction. Verdict: request a defined water boundary and source qualification; retain zero only as a scoped model assumption pending matched evidence. No numeric replacement inferred. **rc-470**. Extracted: `extracted_data/r607_m_class_hydration_zero_water_scope.csv`.

## R608 — Tholen E-class zero-water scope (2026-11-11)

`asteroidcatalog_e_zero_ice_fraction_code_current_2026`: AsteroidCatalog assigns Tholen E `ice_fraction=0.00`; its taxonomy module says every ice fraction lacks a source. Rivkin et al. (1995), *Icarus* 117(1), report a confirmed 3-μm absorption band on E-class 44 Nysa and a possible band on E-class 64 Angelina (Abstract, printed p. 90). The observations concern surface hydration, not a whole-body or accessible-water mass fraction. Verdict: define what the hard zero excludes and retain it only as a scoped model assumption pending matched bulk evidence; no numeric replacement inferred. The Tholen E row is distinct from Bus-DeMeo Xe. **rc-471**. Extracted: `extracted_data/r608_e_class_hydration_zero_water_scope.csv`.

## R617 — T-type accessory phase shares lack a numeric basis (2026-11-11)

`asteroidcatalog_ttype_accessory_phase_code_current_2026`: AsteroidCatalog `mineralogy.py` assigns T-type accessories of 0.08 troilite and 0.03 magnetite. The T row in `reference/taxonomy_composition.csv` lists troilite, organics and silicates and states that T has no meteorite analogue of its own; it gives no numeric derivation for these accessory shares. `kwon_et_al_2022_t_type_asteroid_surface_environment` (p. 1) reports Subaru spectra of two large T-type asteroids, (96) Aegle and (570) Kythera, notes OH and organic spectral features, and says their spectra “appear most similar to those of CI chondrites” (p. 1). The study reports surface spectra, not bulk mass percentages for troilite or magnetite across the T class. Verdict: document a source-to-model basis for the 8%/3% accessory assignments and clarify magnetite’s relationship to the coarse mineral list, or label them as explicit scenario shares; no replacement inferred. `rc-480`. Extracted: `extracted_data/r617_ttype_accessory_phase_basis.csv`.

## R618 — X/Xc albedo-split representativeness (2026-11-11)

`asteroidcatalog_x_complex_albedo_mix_code_current_2026`: AsteroidCatalog builds no-albedo X and Xc rows from the P/M/E proportions among bodies with measured albedo in `data-2026-09-26b` inside 5.5 AU: X 4,741/3,022/350 and Xc 40/27/7. Density is number-weighted; fractions, PGM factor and mineral phase/accessory mixtures are mass-weighted from those counts. The code itself warns that the measured sample “over-represents dark bodies” and that bodies without albedo “may lean more M” (`taxonomy.py`, lines 1022–1028; see also `derive.py`, lines 55–63). Verdict: establish whether those measured-albedo shares represent the no-albedo population, or retain them as a stated prior/scenario with sensitivity for the affected density and material-mixture fields; no replacement weights inferred. This is distinct from rc-468’s ice-fraction derivation and rc-346’s silicate-fraction attribution. **rc-481**. Extracted: `extracted_data/r618_x_complex_albedo_split_representativeness.csv`.

## R644 — Carbon terrestrial reference price lacks a matched basis

`spacevalue_carbon_reference_price_code_current_2026`: `MINERAL_REFERENCE["carbon"]` assigns 0.20 USD/kg, calls the material “bulk industrial carbon black,” and gives the catalog review date 2026-05-29 without a price source or quote date.

`usgs_mcs2025_natural_graphite_amorphous_price`: USGS MCS 2025, Graphite (Natural), printed p. 83, lists the 2024 U.S. amorphous natural-graphite import average unit value as $640/metric ton at foreign ports ($0.64/kg). `sp_global_2025_us_n330_carbon_black_spot_price`: Platts reports N330 carbon black at $0.83/lb ex-works US Gulf Coast on May 30, 2025 (~$1.83/kg). These comparators have different product and delivery bases and do not establish an asteroid-carbon price. Verdict: request a matched product, grade, date, and delivery basis; preserve $0.20/kg as an explicit scenario pending that basis, with no replacement inferred. **rc-508**. Extracted: `extracted_data/r644_carbon_reference_price_comparators.csv`.

## R645 — Organics terrestrial reference price has no product basis

`spacevalue_organics_reference_price_code_current_2026`: `MINERAL_REFERENCE["organics"]` assigns 0.50 USD/kg and describes the item as “Complex organic macromolecules (kerogen-like).” The row gives the catalog review stamp 2026-05-29 but no saleable product form, price source, grade, quote basis, or quote date.

Verdict: request a matched terrestrial product and price basis, or identify 0.50 USD/kg as a scenario with sensitivity bounds. The existing candidates rc-384, rc-429, and rc-437 address asteroid composition shares, in-space utility, and processing energy; they do not establish this terrestrial reference price. Retain the value pending that basis; no replacement inferred. **rc-509**. Extracted: `extracted_data/r645_organics_reference_price_basis.csv`.

## R646 — Three mineral reference prices lack product-matched bases

`spacevalue_other_mineral_reference_price_code_current_2026`: `MINERAL_REFERENCE` sets spinel to 0.50 USD/kg (“Mg-Al oxide; high-T refractory”), phyllosilicates to 0.05 USD/kg (“hydrated clays, priced as dehydrated rock”), and generic oxides to 0.10 USD/kg (“Generic metal-oxide bulk”). Each row carries the catalog review date but names no price source, grade, or quote basis.

Verdict: these are distinct products, so identify and cite each matching terrestrial product and price basis; otherwise retain each value only as an explicit scenario with sensitivity bounds. rc-455 covers five other silicate rows and rc-145 covers plagioclase; neither covers these rows. No replacement values inferred. **rc-510**. Extracted: `extracted_data/r646_other_mineral_reference_price_basis.csv`.

## R647 — Cohenite terrestrial value omits its formula carbon

`spacevalue_cohenite_product_value_code_current_2026`: `catalog.py` describes cohenite as `(Fe,Ni)3C`, says “The carbon is not a yield” (lines 1907–1912), and supplies only iron=0.904 and nickel=0.029 yields, with no direct price. `cargo.py` computes mineral value by summing only the listed yield components against their elemental prices (lines 157–200). The yield fractions total 0.933, leaving 0.067 outside the price sum; the formula’s stoichiometric carbon fraction is 0.0668, computed from the code’s atomic masses.

Upstream cell: `MINERAL_REFERENCE["cohenite"]` (`ref_price_usd_per_kg=None`) and `cargo._mineral_implied_value`. Verdict: define whether Earth return sells cohenite as carbide or separates Fe/Ni, and account for or explicitly exclude the carbon under that product boundary. No matched cohenite price or netback is given in the code; no numeric replacement inferred. Distinct from rc-456 (kamacite/taenite Earth-sale route), rc-452 (cohenite processing energy), and rc-508 (carbon reference price). **rc-511**. Extracted: `extracted_data/r647_cohenite_earth_sale_value_basis.csv`.

## R648 — Native-PGM alloy yield vector lacks a traceable population basis

- `spacevalue_native_pgm_yield_vector_code_current_2026`: Spacevalue `catalog.py` at main commit `f836611f15dbb0ef511fe134bd5ac8192e3bea16` defines `native-pgm` yields of Pt 0.70, Pd 0.15, Ir 0.08, Os 0.05, Ru 0.01 and Rh 0.01. Its comment calls this a “Composition midpoint of placer-class native platinum compositions”; the record names no dataset or averaging method and says the phase is reserved for high-confidence per-asteroid overrides.
- `cabri_harris_weiser_1996_pgm_placer_compositions`: Cabri, Harris & Weiser, “Mineralogy and distribution of platinum-group mineral (PGM) placer deposits of the world,” *Exploration and Mining Geology* 5(2) (1996), printed p. 83, report 211 Liard River grains: 197 Pt–Fe alloys, 3 native platinum, 10 Os–Ir–Ru–Pt alloys and 1 sperrylite. They report grain maxima including 5.6% Pd, 12.6% Ir, 3.2% Os, 4.1% Rh and 1.6% Ru. On printed p. 96, 178 Nawngpusawng grains are 70% Pt–Fe, 26% Os–Ir–Ru–Pt and 4% sulfide/sulfarsenide; Pt–Fe compositions have variable minor elements. These are locality-specific grain populations and maxima, not a single generic yield vector.
- Upstream cell: `spacevalue.catalog.MINERAL_DB["native-pgm"]["yields"]`, consumed in the per-mineral value path. Verdict: identify the cited population and averaging method for the midpoint, or label the vector as an explicit scenario and show sensitivity for override use. The cited placer survey does not establish this vector as a universal native-PGM composition; no replacement inferred. Distinct from rc-368 (bulk PGM enrichment), rc-433 (Fe-Ni trace partition), and rc-511 (cohenite yield boundary). **rc-512**.
- Extracted: `extracted_data/r648_native_pgm_composition_scope.csv`.

## R649 — Awaruite trace yields lack a host-population basis

- `spacevalue_awaruite_trace_yields_code_current_2026`: Spacevalue `catalog.py` at main commit `f836611f15dbb0ef511fe134bd5ac8192e3bea16` assigns awaruite Pt 75, Pd 50, Ir 20, Ru 15, Os 10, Rh 7.5 and Au 5 ppm by mass; these sum to 182.5 ppm. The code calls the PGM levels “~5× the nickel-iron baseline” and describes terrestrial ophiolite PGM enrichment as 10–100× chondritic, without identifying the population or showing how either statement yields these numbers.
- `kutyrev_et_al_2023_awaruite_pge_behavior`: Kutyrev et al., “Behavior of platinum-group elements during hydrous metamorphism: constraints from awaruite (Ni3Fe) mineralization,” *Lithosphere* 2023(1):126, abstract: three studied ophiolite awaruite populations had “no significant PGE concentrations measured,” despite associated, separate PGM inclusion groups. The abstract reports rare Galmoenan awaruite analyses up to 3 ppm Pd and notes the new data differ from earlier reports of up to the first 10 ppm PGE. This is a locality-specific comparator and does not establish an asteroid awaruite composition.
- Upstream cell: `spacevalue.catalog.MINERAL_DB["awaruite"]["yields"]`. Verdict: identify whether the yields describe trace elements dissolved in the Ni3Fe host or separate included PGM, provide the population and derivation for the 5× vector, or label it as a scenario with sensitivity. The terrestrial studies are not direct asteroid composition measurements; no replacement inferred. Distinct from rc-368 (bulk PGM enrichment), rc-433 (kamacite/taenite trace partition), and rc-512 (native-PGM alloy composition). **rc-513**.
- Extracted: `extracted_data/r649_awaruite_trace_yield_scope.csv`.

## R662 — Spacevalue silver market ceiling lacks its specific USGS edition and year (2026-11-12)

- **usgs_mcs2026_silver_chapter**: USGS MCS 2026, Silver chapter, printed pp. 172–173, “World Mine Production and Reserves” table, reports a rounded world total of 25,300 metric tons in 2024 and 26,000 in 2025e; its prose says “World silver mine production increased slightly in 2025 to an estimated 26,000 tons.”
- **spacevalue_silver_annual_market_code_current_2026**: at `spacevalue@f836611f15dbb0ef511fe134bd5ac8192e3bea16`, `spacevalue/catalog.py` sets `ANNUAL_WORLD_PRODUCTION_KG["silver"] = 2.6e7` (~26,000 metric tons) without identifying the USGS edition or production year on the row. The table-level comment names the USGS MCS series generally. Existing rc-302 concerns silver’s reference price and does not cover this annual market-ceiling field. Verdict: cite MCS 2026 and label the value as estimated 2025 world mine production; the published value matches, so no replacement inferred. **rc-523**. Extracted: `extracted_data/r662_silver_annual_market_basis.csv`.

## R663 — Minor-PGM annual market values lack row-level source years and measures (2026-11-12)

- **jm_pgm_market_report_2026**: the tables label the metric “Total primary supply” and report 2025 values of 7.1 t iridium (PDF p. 34), 21.8 t rhodium (p. 32), and 30.2 t ruthenium (p. 33).
- **spacevalue_pgm_annual_production_code_current_2026**: at `spacevalue@f836611f15dbb0ef511fe134bd5ac8192e3bea16`, `catalog.py` lines 897–899 stores 7.5, 23, and 30 tonnes per year, respectively. The table-level comment attributes terrestrial figures to USGS MCS annual primary production; these rows give no edition, year, or specific production measure.

The JM values are close comparators but use a separately named primary-supply series, and are not established as the code values’ source or as like-for-like mine-production replacements. Verdict: retain the numeric cells; identify the source, year, and measure for each row. **rc-524**. Extracted: `extracted_data/r663_pgm_annual_market_basis.csv`.

## R665 — Carbon dioxide terrestrial annual-market basis (2026-11-12)

- `iea_2019_putting_co2_to_use`: IEA, *Putting CO2 to Use* (2019), Executive summary p. 3, estimates “some 230 million tonnes (Mt)” of CO2 are used annually, including 130 Mt for urea and 70–80 Mt for enhanced oil recovery. Printed pp. 5–6 identify IHS Markit (2018) among the inputs and describe the 2015 demand breakdown as mainly EOR and on-site urea production.
- `spacevalue_co2_annual_market_code_current_2026`: Spacevalue `catalog.py` sets `ANNUAL_WORLD_PRODUCTION_KG["carbon dioxide"] = 2.3e11` (~230 Mt/yr), comments “merchant CO2,” and uses this terrestrial ceiling for `shipped to Earth` in `annual_market_kg`. The table-level note describes terrestrial figures as USGS MCS annual primary production, which does not establish this CO2 row’s basis.
- Verdict: the IEA value is a close numerical match but represents total use, not merchant-only production; the report attributes most of it to on-site urea use and EOR. Record the missing source year and market boundary, and establish whether total use is an intentional sales-cap scenario or whether a merchant-specific measure is intended. No numeric replacement inferred. **rc-526**. Extracted: `extracted_data/r665_co2_annual_market_basis.csv`.

## R666 — Sulfur annual-market source and year (2026-11-12)

- `usgs_mcs2026_sulfur_chapter`: the World Production and Reserves table (chapter PDF p. 2) reports 83,900 thousand metric tons for 2024 and 84,000 for 2025e; the text says “World sulfur production in 2025 was an estimated 84 million tons compared with 83.9 million tons in 2024.” The previously registered MCS 2025 sulfur chapter reports 85 million tons for 2024 (printed p. 173).
- `spacevalue_sulfur_annual_market_code_current_2026`: `catalog.py` sets `ANNUAL_WORLD_PRODUCTION_KG["sulfur"] = 8.3e10` (~83 Mt/yr) without a source edition or production year on the row. The table-level note attributes terrestrial figures broadly to MCS annual primary production; INDEX maps this inherited sulfur row to MCS 2025.
- Verdict: the current value is close to the 2026 USGS estimates but does not match the rounded 2024 or 2025 MCS 2026 world totals. Identify its source vintage and whether 83 Mt is a scenario or a stale annual production figure; no numeric replacement inferred. **rc-527**. Extracted: `extracted_data/r666_sulfur_annual_market_basis.csv`.

## R667 — Ammonia annual-market estimate re-pin (2026-11-12)

- `usgs_mcs2026_ammonia_chapter`: *Mineral Commodity Summaries 2026*, Nitrogen (fixed)—ammonia, printed p. 136, defines data in thousand metric tons of nitrogen content. The World Ammonia Production and Reserves table reports 156,000 for 2024 and 160,000 for 2025e; the text notes “Significant revisions were made to the 2024 production” for Egypt and Germany.
- `spacevalue_ammonia_annual_market_code_current_2026`: `catalog.py` sets `ANNUAL_WORLD_PRODUCTION_KG["ammonia"] = 1.5e11` kg N/yr (~150 Mt N), with no source edition or production year on the row. The source row in registry history is MCS 2025 world plant production for 2024e; rc-055 applied the same 150 Mt N re-pin in economicspace.
- Verdict: MCS 2026 revises 2024 production to 156 Mt N and estimates 160 Mt N for 2025. Re-pin the Spacevalue ceiling to a named year and current edition; both values use nitrogen content and world plant production. **rc-528**. Extracted: `extracted_data/r667_ammonia_annual_market_basis.csv`.

## R668 — Elemental phosphorus annual-production basis (2026-11-12)

- `spacevalue_phosphorus_annual_market_code_current_2026`: `catalog.py` sets `ANNUAL_WORLD_PRODUCTION_KG["phosphorus"] = 1.0e9` kg/year (~1 Mt elemental P₄). A table-level note attributes terrestrial figures broadly to USGS MCS annual primary production.
- `matos_etal_2021_jrc_elemental_phosphorus_energy`: the European Commission JRC report says “The precise world production of elemental phosphorus is not known” and estimates 900–1,200 kt/year (§7.2, printed p. 31).
- `usgs_mcs2026_phosphate_rock_chapter`: the World Mine Production and Reserves table (“World total (rounded)” row, printed p. 143) reports 239,000 thousand metric tons of marketable phosphate rock for 2024 and 250,000 for 2025e; this is a different product measure and does not establish global elemental-P₄ production.
- Verdict: 1 Mt/year is within the JRC range, so no numeric replacement is supported. Identify the elemental-P₄ source and estimate vintage or label the current value as an approximate scenario. **rc-529**. Extracted: `extracted_data/r668_phosphorus_annual_market_basis.csv`.
- `usgs_mcs2026_tungsten_chapter`: the “World total (rounded)” row reports 82,000 metric tons tungsten content for 2024 and 85,000 for 2025e (printed p. 201). `spacevalue_tungsten_annual_market_code_current_2026` records the current 81,000 t/year ceiling, which the code attributes to MCS 2025 for 2024.
- Verdict: use 85,000 t/year and label 2025e if the model intends the latest MCS estimate; this is 4,000 t (computed here), or 4.7%, above the current rounded value. **rc-530**. Extracted: `extracted_data/r668_tungsten_annual_market_basis.csv`.

## R669 — Titanium sponge annual-market source and vintage (2026-11-12)

- `spacevalue_titanium_annual_market_code_current_2026`: `catalog.py` sets `ANNUAL_WORLD_PRODUCTION_KG["titanium"] = 3.2e8` kg/year (~320,000 metric tons sponge), attributed to MCS 2025 for 2024 and described as excluding the U.S.
- `usgs_mcs2026_titanium_chapter`: the World Sponge Metal Production table (“World total (rounded)” row, printed p. 197) reports 380,000 metric tons for revised 2024 and 370,000 for 2025e. Footnote 3 excludes Utah production; the U.S. row is zero in 2025.
- Verdict: re-pin the ceiling to a named year and update the exclusion wording. The latest estimate of 370,000 metric tons is 50,000 metric tons (15.6%) above the current value. **rc-531**. Extracted: `extracted_data/r669_titanium_annual_market_basis.csv`.
- `spacevalue_rhenium_annual_market_code_current_2026`: `catalog.py` sets 62,000 kg/year (~62 t), attributed to MCS 2025 for 2024. `usgs_mcs2026_rhenium_chapter` reports 79,800 kg for revised 2024 and 81,000 kg for 2025e in its world mine-production table (printed p. 157); footnote 7 excludes secondary rhenium.
- Verdict: re-pin to the selected year; 81,000 kg is 19,000 kg (30.6%) above the current value. **rc-532**. Extracted: `extracted_data/r669_rhenium_annual_market_basis.csv`.
- `spacevalue_gallium_annual_market_code_current_2026`: `catalog.py` sets 760,000 kg/year of primary gallium, matching MCS 2025 for 2024. `usgs_mcs2026_gallium_chapter` reports 848,000 kg for revised 2024 and 900,000 kg for 2025e in its world low-purity primary-production table (printed p. 83).
- Verdict: re-pin to the selected year and preserve the low-purity primary measure; 900,000 kg is 140,000 kg (18.4%) above the current value. **rc-533**. Extracted: `extracted_data/r669_gallium_annual_market_basis.csv`.

## R678 — EH/Xe sulfide vector compared with compiled EH3/4 modes (2026-11-12)

`asteroidcatalog_eh_sulfide_split_code_current_2026`: AsteroidCatalog 0.13.2 `asteroid_catalog/mineralogy.py` assigns Xe `_SULFIDE_EH` shares of troilite 0.625, niningerite 0.25, oldhamite 0.0875 and daubreelite 0.0375; the Xe coarse accessory row assigns troilite 0.08 of body mass, so the refined body vector is 5, 2, 0.7 and 0.3 wt%.

`lodders_1996_oldhamite_enstatite_achondrites`: Table 1 (printed p. 128) gives compiled EH3/4 abundance ranges (wt%) of troilite 5.8–13, niningerite 0.2–11.2, oldhamite <0.1–2 and daubreelite 0–0.2. The table note says “Data are compiled from KEIL (1968), WATTERS and PRINZ (1979) as well as many other sources” (p. 128). The Xe estimate lies below the troilite range and above the daubreelite range; the other two estimates lie within their ranges. These are compiled EH3/4 intervals, not an EH class mean or a directly matched Xe body composition, so no replacement vector is inferred. Verdict: review the fixed Xe sulfide amounts and the current claim that numerical sulfide splits lack a source; document a representative composition or retain the vector explicitly as a scenario. **rc-537**. Extracted: `extracted_data/r678_lodders_eh_sulfide_ranges.csv`.

## R692 — Eight zero ice fractions lack a class-specific basis (2026-11-12)

`asteroidcatalog_other_zero_ice_fraction_code_current_2026`: AsteroidCatalog `taxonomy.py` sets `ice_fraction=0.00` for A, K, L, O, R, V, Xe and Xk. Its `CITATIONS.md` says “every ice fraction” is an estimate “with no publication behind” it (lines 101–103); the module says “No meteorite constrains ice at all” (line 94). The class rows do not state what the zero excludes or provide a class-specific basis.

Verdict: identify a class-specific basis and define the modeled zero-water boundary, or label the values as scenarios; no replacement inferred. **rc-555**. Extracted: `extracted_data/r692_other_zero_ice_fraction_rows.csv`.

## R695 — A/R/O accessory percentages have no numeric derivation (2026-11-12)

- **asteroidcatalog_mantle_accessory_phase_code_current_2026** [T4]: AsteroidCatalog mineralogy.py (lines 327–329) assigns A-type chromite 0.01 and troilite 0.01; R-type troilite 0.01 and chromite 0.005; and O-type troilite 0.02. The module defines these accessory values as absolute fractions of body mass; generated mineral_phases.csv publishes the same values.

The class rows and mineral lists identify composition but the module gives no quantitative source or calculation for these three accessory percentages. Verdict: provide a class-matched modal/mass-fraction derivation or state the percentages as scenario allowances with basis and uncertainty; no replacement inferred. **rc-563–rc-565**. Extracted: extracted_data/r695_aro_accessory_phase_rows.csv.

## R696 — CI accessory modes are vol% in the source and body-mass fractions in the model (2026-11-12)

- **king_schofield_2015_ci_modal_mineralogy_xrd** [T1]: the abstract reports “magnetite (6–10%), sulphides (4–7%) and carbonates (<3%)” for the CI meteorites (printed p. 148). Table 1 labels its modal abundance columns vol% (printed p. 154); the Orgueil mean is 6.7 vol% magnetite, 5.7 vol% sulphide and 3.3 vol% carbonate.
- **asteroidcatalog_ci_accessory_mass_mapping_code_current_2026** [T4]: AsteroidCatalog assigns _ACC_CI = magnetite 0.07, troilite 0.05 and carbonates 0.03 to B, C, Cb and F as body fractions.

The generated mineral phase table carries these as mass fractions, but the code records no volume-to-mass conversion or separate transfer from CI meteorites to all four asteroid classes. This is distinct from rc-344, which addresses the conditional CI silicate split. Verdict: document the conversion and class mapping or identify 7/5/3% as volume-derived scenario values; no replacement inferred. **rc-566**. Extracted: extracted_data/r696_ci_accessory_volume_to_mass_basis.csv.

## R697 — Cgh accessory amounts have only a qualitative CK note (2026-11-12)

- **asteroidcatalog_cgh_accessory_phase_code_current_2026** [T4]: AsteroidCatalog mineralogy.py line 312 assigns Cgh magnetite 0.05 and troilite 0.02 as body-mass fractions. The inline note says only “CK: magnetite-rich”; generated mineral_phases.csv carries the same values.

The existing Cgh silicate comparator and sulfide-species split do not provide these absolute accessory amounts. Verdict: cite a CK/Cgh-matched modal basis and body-mass mapping or identify the values as scenarios with basis and uncertainty; no replacement inferred. **rc-567**. Extracted: extracted_data/r697_cgh_accessory_phase_rows.csv.

## R698 — Ordinary-chondrite phosphate shares use one LL-derived vector across S-complex and Q classes (2026-11-12)

`asteroidcatalog_oc_phosphate_accessory_code_current_2026`: AsteroidCatalog `mineralogy.py` attributes merrillite ~0.4 and chlorapatite ~0.2 wt% to Jones et al. (2014) LL chondrites. `_PHOSPHATE_OC` assigns 0.004 and 0.002 body-mass fractions and `DETAIL_ACCESSORIES` applies the vector to S, Sa, Sk, Sl, Sq, Sr, Sv and Q.

`jones_mccubbin_guan_2016_h_chondrite_phosphate_abundances`: Jones, McCubbin & Guan, *American Mineralogist* 101(11):2452–2467, Discussion (printed pp. 2460–2461), report type 4–6 H/L/LL phosphate modes “0.4–0.5 vol.%”; apatite/merrillite ratios range 0.4–1.5 (H), 0.25–1.0 (L) and 0.1–0.5 (LL), with type 4 total abundance lower than types 5–6. The source gives group-level sample modes, not class-wide body-mass fractions.

The cited Jones et al. (2014) source record is specifically LL chondrites and its full article has not been read; the available electronic appendix contains mineral-distribution maps, not bulk weight percentages. Verdict: document the source-to-class transfer and mass/volume basis, or identify the shared vector as a scenario with uncertainty. The broader study does not contradict the current value or supply a replacement. Distinct from rc-466, which covers the S-complex/Q silicate vector. **rc-568**. Extracted: `extracted_data/r698_oc_phosphate_class_transfer.csv`.

## R699 — Sk/Sl accessory amounts extend the ordinary-chondrite vector without a phase-specific basis (2026-11-12)

`asteroidcatalog_sk_sl_accessory_phase_code_current_2026`: AsteroidCatalog 0.13.2 applies the shared `_ACC_OC` accessory vector (troilite 0.055, chromite 0.005) to Sk and Sl, then adds magnetite 0.02 of body mass to Sk and spinel 0.03 to Sl. The module defines accessory values as absolute body fractions; `reference/mineral_phases.csv` publishes the same values. The code gives no quantitative derivation for either addition.

`dunn_cressey_2010_xrd_modal_mineral_abundances_ordinary_chondrites`: Table 5 reports ordinary-chondrite whole-rock XRD modes for olivine, low- and high-Ca pyroxene, plagioclase and troilite; it does not provide the added Sk magnetite or Sl spinel amounts. Verdict: supply a class/subtype-matched modal basis and body-mass mapping or label each addition as a scenario with basis and uncertainty; no replacement inferred. **rc-569**. Extracted: `extracted_data/r699_sk_sl_accessory_phase_rows.csv`.

## R700 — CM accessory modes are reported by subtype and volume, while the model fixes one body-mass vector (2026-11-12)

`asteroidcatalog_cm_accessory_phase_code_current_2026`: AsteroidCatalog 0.13.2 sets `_ACC_CM` to troilite 0.03, magnetite 0.02 and carbonates 0.01, then applies that vector to Cg, Ch and G. Accessory entries are defined as absolute fractions of body mass; `reference/mineral_phases.csv` publishes the same values.

`king_schofield_russell_2017_type1_aqueous_alteration_cm`: the abstract reports CM1 “magnetite (2–3 vol%), Fe-sulfide (<5 vol%), and calcite (<2 vol%)” (printed p. 1197); CM1/2 ranges are magnetite 2–3 vol%, Fe-sulfide 1–2 vol% and calcite about 1 vol% (same page). The paper also describes minor-phase variation across 35 CM samples by alteration/subtype (Figure 4; “Abundances of Minor Phases”). The modes broadly contextualize the model values but do not establish the fixed 3/2/1 body-mass vector, convert Fe-sulfide to modeled troilite, or justify transferring one vector across Cg/Ch/G. Verdict: document a subtype-matched mass basis or label the vector as a scenario with basis and uncertainty; no replacement inferred. Distinct from rc-345 (CM silicate split) and rc-566 (CI accessory mass mapping). **rc-570**. Extracted: `extracted_data/r700_cm_accessory_volume_to_mass_basis.csv`.

## R701 — M/Xk troilite shares lack a body-mass basis (2026-11-12)

`asteroidcatalog_m_xk_troilite_code_current_2026`: AsteroidCatalog 0.13.2 assigns `troilite=0.02` as an absolute fraction of body mass to both M and Xk; `reference/mineral_phases.csv` repeats those values.

`zhang_etal_2023_m_type_asteroid_meteorite_analogues`: the abstract says M-types are linked to enstatite chondrites and iron meteorites (A&A 671 A77, p. 1). For 14 M-types, the discussion interprets five as likely metal-rich (IM/EH) and nine as likely EH/EL (p. 11, Fig. 6 and Table 5). These are qualitative population/analogue comparators; neither derives one 2% troilite body-mass fraction for M and Xk or converts a modal measurement to mass. Verdict: provide a class-matched basis or label the values as scenarios; no replacement inferred. Distinct from rc-172 (within-phase splits), rc-420/rc-537 (aubrite/EH sulfide composition) and rc-569 (Sk/Sl added accessories). **rc-571**. Extracted: `extracted_data/r701_m_xk_troilite_analogue_basis.csv`.

## R702 — K/L spinel shares lack a bulk-mass derivation (2026-11-12)

`asteroidcatalog_l_spinel_accessory_code_current_2026`: AsteroidCatalog 0.13.2 assigns spinel fractions of 0.03 to K and 0.05 to L as absolute body-mass shares; the code says L needs the most CAI of any spectrum and cites Sunshine et al. (2008), without a numeric derivation for either fraction.

`de_kleer_2026_jwst_spinel_rich_l_type_mineralogy`: the five-target JWST study reports L-type spectra resembling oxidized CV3 Allende (possibly CO3) and says CAI enhancement above CV3 is not required (abstract, printed p. 1); it also says the data cannot quantitatively constrain CAI abundance. The introduction describes spinel as tens of percent of CAIs and CAIs as at most a few percent of meteorite composition (printed p. 2). These surface-spectral and chondrite-population comparisons do not directly establish or contradict asteroid bulk spinel mass fractions. Verdict: document a class-matched bulk basis and conversion from spectral evidence, or retain the 3%/5% values as explicit scenarios; no numeric replacement inferred. **rc-572**. Distinct from rc-172 (detailed perovskite/hibonite allocations) and rc-464 (conditional L silicate shares). Extracted: `extracted_data/r702_k_l_spinel_bulk_fraction_basis.csv`.

## R726 — Magnetite direct quote and derived Fe-content value are distinct routes (2026-11-13)

spacevalue_magnetite_terrestrial_price_code_current_2026: At Spacevalue main 5f84fbf36709e3c2b09356a65cb34c9890ff8904, MINERAL_REFERENCE["magnetite"] has ref_price_usd_per_kg=None, an iron yield of 0.724, and the note "Iron-oxide ore; priced as Fe content." cargo.py _mineral_implied_value computes mineral value from elemental yields and says it values "refined metal at refined prices, with no payable fraction, treatment charge or refining charge." This is a derived contained-Fe value, not a direct magnetite price.

economicspace_magnetite_stage2_price_export_current_2026: At economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, the Stage 2 Earth-surface row has blank ref_price_usd_per_kg and price_usd_per_kg, price_basis=unpriced, and the generic ref_price_source label "USGS/LME/mineralogy reference". The cislunar row instead reports 4,081.3847 USD/kg as derived-in-space under "terrestrial + 0.40 x launch cost avoided"; it does not provide an Earth-sale quote.

economicspace_magnetite_verification_sheet_logic_current_2026: the worksheet maps a missing finite terrestrial quote to 0.0 USD/kg and prints "No quote: Stage 2 prices a missing terrestrial price as zero."

usgs_mineral_commodity_summaries_2026: the Iron Ore chapter, printed p. 108, table row "Price, average unit value reported by mines, dollars per metric ton" gives $89 for 2025e. The same page reports $99.07/ton for imported fines at "62% iron content," CIF Tianjin, during the first nine months of 2025. These are product-specific market comparators, not a magnetite quote.

Verdict: distinguish the absent direct magnetite/ore quote from cargo.py’s yield-derived gross Fe-content value. State the assumed output product and price anchor, and qualify the generic source label; if raw magnetite sale is intended, cite a matched product and document beneficiation, recovery, and netback terms. Do not infer a numeric replacement from the iron yield or the USGS comparators. Distinct from rc-121 (general contained-metal valuation assumption), rc-510 (generic-oxide reference-price scenarios), and rc-440/450 (in-space processing and utility factors). rc-593. Extracted: extracted_data/r726_magnetite_terrestrial_price_basis.csv.

## R727 — X-complex conditional silicate shares have no numeric source (2026-11-13)

`asteroidcatalog_xcomplex_silicate_split_code_current_2026`: AsteroidCatalog 0.13.2 `mineralogy.py` lists as “WHAT HAS NO SOURCE” the X-complex members’ silicate split beyond “enstatite dominates” (lines 116–118). `PHASE_SHARES` assigns M and Xk enstatite 0.70, plagioclase 0.20 and olivine 0.10; Xe is enstatite 0.90 and plagioclase 0.10 (lines 270–277). The generated `reference/mineral_phases.csv` reproduces the shares; checking its phase rows gives body fractions summing to the coarse silicate fractions of 0.45 for M/Xk and 0.65 for Xe. Verdict: provide a matched mineralogical basis and the mapping into conditional mass shares, or label these values as scenarios with their basis and uncertainty; no replacement inferred. Distinct from rc-346 (coarse silicate fractions), rc-481 (X/Xc population weighting), rc-537 (Xe sulfide vector) and rc-571 (M/Xk troilite amount). **rc-594**. Extracted: `extracted_data/r727_xcomplex_silicate_split_basis.csv`.

## R728 — Chromite and ilmenite lack direct Earth-sale price bases (2026-11-13)

`spacevalue_chromite_ilmenite_price_route_code_current_2026`: At Spacevalue main `5f84fbf36709e3c2b09356a65cb34c9890ff8904`, `MINERAL_REFERENCE` sets chromite and ilmenite `ref_price_usd_per_kg` and `ref_price_date` to `None`. Chromite yields are chromium 0.465 and iron 0.250; ilmenite yields are titanium 0.316 and iron 0.368 (`catalog.py` lines 1915–1936). `fetch_reference_table` assigns the generic source label “USGS/LME/mineralogy reference” to reference rows (lines 2485–2510). `cargo.py` `_mineral_implied_value` values refined metal at refined prices “with no payable fraction, treatment charge or refining charge” (lines 157–176); that is a yield-derived contained-element value, not a direct chromite/ilmenite ore or concentrate quote. Verdict: state which value route is intended and its output product; if an ore/concentrate sale is intended, cite a matched product, grade, date and delivery basis and record beneficiation, recovery and netback assumptions. Qualify the generic source label. Do not infer numeric replacements from elemental yields. Distinct from rc-510 (generic oxide placeholders), rc-440/450 (in-space processing and utility factors) and rc-593 (magnetite’s separate direct-quote/contained-Fe route). **rc-595**. Extracted: `extracted_data/r728_chromite_ilmenite_earth_price_basis.csv`.

## R747 — E-type asteroid silicate shares lack a mass-basis source (2026-11-14)

- **asteroidcatalog_e_type_silicate_shares_code_current_2026**: At AsteroidCatalog main `a2c527c09eb39618d7fd26b2b180f730ea906b8b`, `mineralogy.py` sets the Tholen E conditional silicate shares to enstatite 0.95, plagioclase 0.03 and olivine 0.02. `reference/mineral_phases.csv` publishes body fractions 0.8075, 0.0255 and 0.017, consistent with the E row's 0.85 coarse silicate fraction.
- **grady_pratesi_cecchi_2013_aubrite_modal_range**: Grady, Pratesi and Moggi Cecchi's *Atlas of Meteorites* chapter 11 summary describes enstatite as the most abundant aubrite phase at “75–98 vol.%”; it also gives broad whole-rock volume ranges for forsterite, diopside and plagioclase.
- **Verdict**: the reference supports an enstatite-rich aubrite analogue, but its whole-rock volume range does not establish a 95% conditional silicate mass share or show that one aubrite composition represents Tholen E-type asteroids. Document the source and volume-to-mass/class-transfer basis, or label the 95/3/2 vector as a scenario. No replacement inferred (**rc-615**).
- Extracted: extracted_data/r747_e_type_silicate_share_basis.csv.

## R754 — Fe-Ni alloy direct-price gap extends to the default yield route (2026-11-15)

`spacevalue_nickel_iron_sale_route_code_current_2026`: At Spacevalue main `5f84fbf36709e3c2b09356a65cb34c9890ff8904`, `MINERAL_REFERENCE["nickel-iron"]` has no direct reference price or date and carries an iron-meteorite yield vector. `FRACTION_TO_MINERAL` maps the broad metal fraction to `nickel-iron`; `_INSEPARABLE` groups kamacite, taenite and tetrataenite into one physical nickel-iron product. The phase rows also have no direct reference prices.

`spacevalue_mineral_yield_value_route_code_current_2026`: `cargo.py` computes mineral value from constituent yields and refined-element reference prices, and its method states there is no payable fraction, treatment charge or refining charge. `economicspace_fe_ni_verification_sheet_logic_current_2026`: the verification sheet defines `P_alloy` as the yield-weighted sum of element-price contributions for the broad nickel-iron route. Those calculations provide a contained-element value proxy; they do not cite a matched terrestrial Fe-Ni product price or netback.

Verdict: extend open **rc-456** to cover the default bulk nickel-iron route and its merged detailed phases. State whether the direct Earth-sale route is unavailable by design, or define the saleable product and support its grade, price date/delivery basis, recovery, payable terms and netback. Label the yield sum as a proxy if retained, and qualify the generic source label. The registered iron-scrap and nickel prices are constituent comparators, not a raw Fe-Ni product quote; no numeric replacement inferred. Extracted: `extracted_data/r754_nickel_iron_sale_route.csv`.

## R755 — K/L perovskite has no direct terrestrial sale-price basis (2026-11-15)

`spacevalue_perovskite_sale_route_code_current_2026`: At Spacevalue main `5f84fbf36709e3c2b09356a65cb34c9890ff8904`, `MINERAL_REFERENCE["perovskite"]` sets its direct reference price and date to `None`, lists only a titanium yield of 0.352, and says its calcium is not priced. The generated reference-source label remains `USGS/LME/mineralogy reference`.

`asteroidcatalog_kl_perovskite_accessory_code_current_2026`: AsteroidCatalog `DETAIL_ACCESSORIES` includes perovskite for K at 0.002 and L at 0.003. These are default detailed-phase rows, distinct from the abundance and processing-energy questions tracked under **rc-172** and **rc-440**.

`economicspace_perovskite_stage2_route_current_2026`: In the frozen Stage 2 1.15.0 exports, the Earth-surface row has blank price fields and `price_basis=unpriced`; the cislunar row reports 2,651.946924 USD/kg as `derived-in-space` / `used in space`, with 7.0 kWh/kg of processing. `spacevalue_mineral_yield_value_route_code_current_2026` documents that yield-based mineral value uses refined-element prices without payable, treatment or refining charges. The in-space output is a model-derived titanium-content route, not a direct perovskite market quote.

Verdict: open **rc-622** for the terrestrial product/value boundary. Keep Earth sale explicitly unpriced if no perovskite product quote is intended; otherwise identify a saleable product and support its grade, price date/delivery basis, recovery, processing, payable terms and netback. If the titanium-yield route is retained, label it as a contained-metal proxy and explain what happens to calcium. No numeric replacement inferred. Distinct from rc-172 (K/L phase amounts), rc-440 (processing energy), rc-450 (utility factors) and rc-595 (chromite/ilmenite price routes). Extracted: `extracted_data/r755_perovskite_terrestrial_value_route.csv`.

## R756 — Rare PGM override phases lack a matched Earth-sale basis (2026-11-15)

`spacevalue_rare_pgm_sale_value_code_current_2026`: Spacevalue main `5f84fbf36709e3c2b09356a65cb34c9890ff8904` states that these phases are absent from Module 1 `TAXONOMY_COMPOSITION` and available for user overrides or future spectral identification. Direct price/date are `None` for sperrylite (Pt 0.566), laurite (Ru 0.612, Ir and Os 0.001 each), awaruite (Ni 0.759, Fe 0.241 plus the trace-PGE vector), and native-pgm (Pt 0.70, Pd 0.15, Ir 0.08, Os 0.05, Ru and Rh 0.01 each). The generated reference label remains “USGS/LME/mineralogy reference.” `cargo.py` sums listed yields at elemental reference prices and describes the result as refined metal at refined prices, with no payable fraction, treatment charge or refining charge.

`economicspace_rare_pgm_stage2_route_current_2026`: Frozen Stage 2 1.15.0 Earth-surface rows mark all four phases `unpriced`. Cislunar sperrylite, laurite and native-pgm export 0.0 USD/kg on a `shipped to Earth` route; awaruite exports 4,835.016935 USD/kg as `derived-in-space` / `used in space`.

`cowen_agnello_petit_2012_npsr_pge`: Table IV, p. 585, reports 90% PGE concentrate payability, a $250/t treatment charge, and refining charges for PGE metals. These commercial concentrate terms are a comparator and do not establish direct prices or netbacks for the four meteorite mineral phases.

Verdict: open **rc-623** for a phase-specific Earth-sale product and netback basis. Keep Earth sale unpriced if no matched product basis is available, or label Spacevalue’s yield sum as a gross contained-metal scenario and document the saleable phase/product, grade, recovery, arsenic/sulfur handling, payable terms and charges. No numeric replacement inferred. Distinct from rc-512 (native-PGM composition vector), rc-513 (awaruite trace-yield vector), and rc-121 (generic gross-yield valuation boundary). Extracted: `extracted_data/r756_rare_pgm_price_route_basis.csv`.

## R768 — Mineral-phase density citations in verification inputs

- `spacevalue_mineral_density_catalog_code_current_2026`: Spacevalue `catalog.py` assigns 7.90 g/cm3 to nickel-iron and 7.40 g/cm3 to cohenite and schreibersite. Its catalog comment and `CITATIONS.md` name Klein & Hurlbut, Mindat, and Webmineral as general density/formula references, without a row-level mapping for these three values.
- `economicspace_frozen_stage2_mineral_density_rows_current_2026`: The frozen cislunar Stage 2 rows carry 7.9/7.4/7.4 g/cm3; their source string is “USGS/LME/mineralogy reference.” `economicspace_mineral_density_verification_sheet_code_current_2026`: the current best-case cislunar sheet flags inputs I98-I100 `NEED BACKING`.
- `mineral_data_publishing_kamacite_density_2001`: The Handbook of Mineralogy, p. 1, gives kamacite “D(calc.) = [7.90]” and measured density as not determined. This is a phase proxy, not a measured bulk IIIAB alloy density.
- `mineral_data_publishing_cohenite_density_2001`: The Handbook, p. 1, gives cohenite measured density 7.20–7.65 and calculated density 7.68 for synthetic Fe3C; 7.40 lies within its measured interval.
- `mineral_data_publishing_schreibersite_density_2001`: The Handbook, p. 1, gives schreibersite measured density 7.0–7.3 and calculated density 7.12–7.44; 7.40 lies within the calculated interval but above the measured interval.
- `remo_1993_asteroid_meteorite_analogs_density`: Remo’s Table 2 (printed p. 169) records “Iron Nickel — 7.29 - 7.88”; the section describes the table as based on limited selected samples. This is a bulk meteorite comparator, not a direct IIIAB phase value.

Upstream cells: Spacevalue `density_gcm3` for nickel-iron, cohenite, and schreibersite; economicspace verification inputs I98-I100. Verdict: carry material-specific citations and distinguish phase-calculated values from measured meteorite densities in the frozen worksheet. Preserve the historic values pending a matched scope decision; no numeric replacement inferred. Distinct from rc-632, which concerns M-type asteroid bulk density, and rc-634, which concerns processing energy. **rc-639**.

Extracted: `extracted_data/r768_mineral_phase_density_source_scope.csv`.

## R769 — Troilite, carbon and plagioclase densities lack row-specific backing

- `spacevalue_mineral_density_catalog_code_current_2026`: Spacevalue `catalog.py` assigns densities of 4.61 g/cm3 to troilite, 2.10 to carbon, and 2.69 to plagioclase. Its `CITATIONS.md` lists general mineralogy authorities but no per-row density map.
- `economicspace_mineral_value_catalog_input_rows_current_2026`: `asteroid_pipeline/mineral_value_catalog.csv` carries the same three values and the generic source label "USGS/LME/mineralogy reference." `economicspace_mineral_density_verification_sheet_code_current_2026` flags I101-I103 NEED BACKING; S168 uses I98-I103 in the return-volume sum.
- `agrawal_carlozzi_bryson_2016_effective_stony_meteorite_material_properties`: Table 1, p. 20, lists "Troilite | FeSi | 4.61" g/cm3 and albite-composition feldspar at 2.62. The troilite formula shown in the extracted table is FeSi; confirm the formula and source scope before treating this as a direct FeS phase citation.
- `mineral_data_publishing_troilite_density_2001`: The Handbook of Mineralogy, p. 1, gives troilite FeS D(meas.) 4.67-4.79 and D(calc.) 4.85 g/cm3, above 4.61.
- `mineral_data_publishing_graphite_density_2001`: The Handbook, p. 1, gives graphite D(meas.) 2.09-2.23 and D(calc.) 2.26 g/cm3; 2.10 is within its measured range.
- `mineral_data_publishing_labradorite_density_2001`: The Handbook, p. 1, gives labradorite D(meas.) 2.68-2.72 and D(calc.) 2.685-2.710 g/cm3; 2.69 fits labradorite, while the upstream plagioclase formula leaves its Na/Ca composition unspecified.

Upstream cells: economicspace verification inputs I101-I103 (troilite 4.61, carbon 2.10, plagioclase 2.69 g/cm3); Spacevalue `MINERAL_REFERENCE` density fields. Verdict: cite a material-specific source and identify the represented composition/state for each row. Reconcile troilite's 4.61 input with the Handbook's higher values and the NASA table's formula label; label carbon as a graphitic proxy or support the amorphous state; define the plagioclase composition or its representative-density basis. No numeric replacement inferred. **rc-640**.

Extracted: `extracted_data/r769_mineral_phase_density_source_scope.csv`.

## R770 — T-type metal and silicate fractions lack a numeric basis (2026-11-15)

`asteroidcatalog_ttype_metal_silicate_fraction_code_current_2026`: AsteroidCatalog assigns T-type `metal_fraction` 0.05 and `silicate_fraction` 0.40 in `taxonomy.py` lines 502-503 and repeats them in the T row of `taxonomy_composition.csv`. The row describes “Primitive: organics, troilite, Fe-silicates”; its note says T has no meteorite analogue of its own, and the adjacent code comments give a carbon provenance but no numeric derivation for metal or silicate.

`kwon_hasegawa_fornasier_ishiguro_agarwal_2022_large_t_type_surfaces`: Kwon et al. (2022), p. A173 (printed p. 1), call T type “relatively ill-constrained as an independent group.” They report L-band spectroscopy of (96) Aegle and (570) Kythera and compare asteroid spectra with meteorite spectra; the abstract reports a CI-chondrite spectral match at roughly 25-35 μm grain size. This surface-spectra evidence does not measure T-class bulk metal or silicate mass fractions. Verdict: provide a T-type-specific bulk-composition basis and mapping for 0.05/0.40, or label them as model assumptions; no replacements inferred. **rc-641**. Extracted: `extracted_data/r770_ttype_metal_silicate_fraction_scope.csv`.

## R778 — X-complex carbon fractions lack sources (2026-11-15)

`asteroidcatalog_x_complex_carbon_fraction_taxonomy_current_2026`: the taxonomy comment says “carbon for K and the X-complex members” has no source (lines 93-96). `asteroidcatalog_x_complex_carbon_fraction_rows_current_2026`: the taxonomy rows assign carbon_fraction 0.02 to X and Xc and 0.01 to Xe and Xk. The citation guide says carbon outside the hydrated C-complex is an estimate with no publication behind it.

`asteroidcatalog_carbon_fraction_phase_mapping_current_2026`: `GROUP_FIELDS` maps carbon to carbon_fraction and `phase_fractions` uses that field to build exported detailed phase shares. `economicspace_detailed_phase_carbon_consumer_current_2026`: economicspace defaults to reading `comp_phases_detailed` when present. Verdict: find a class-matched bulk-carbon basis or label the four values as scenarios with sensitivity; preserve the values and infer no replacements. This is distinct from rc-481's X/Xc population-weighting question and rc-346's silicate-fraction question. Open `rc-648`. Extracted: `extracted_data/r778_x_complex_carbon_fraction_scope.csv`.

## R779 — Bulk silicate fractions are marked unsourced (2026-11-15)

`asteroidcatalog_taxonomy_silicate_fraction_code_current_2026`: AsteroidCatalog `taxonomy.py` labels “the silicate fractions” as having no source (lines 93-97). `asteroidcatalog_taxonomy_silicate_fraction_rows_current_2026`: `reference/taxonomy_composition.csv` assigns 27 bulk `silicate_fraction` values to B,C,Cb,Cg,Cgh,Ch,S,Sa,Sk,Sl,Sq,Sr,Sv,A,D,Z,K,L,O,Q,R,V,M,E,P,F,G; the row notes describe taxonomy and analogue context but do not derive these fractions. `asteroidcatalog_silicate_fraction_phase_mapping_current_2026`: `GROUP_FIELDS` maps silicate to `silicate_fraction`, and `phase_fractions` multiplies the bulk share by the class phase vector to form body-mass phase fractions. `economicspace_detailed_phase_carbon_consumer_current_2026`: economicspace defaults to reading `comp_phases_detailed` when present.

Verdict: provide a class-matched basis and document analogue transfer and mass/volume conversion for each bulk fraction; where no matched basis exists, label it as a scenario and expose sensitivity. Preserve current values and infer no replacements. **rc-649**. Distinct from rc-346 (X-complex bulk fractions), rc-641 (T bulk fractions) and rc-615 (E within-silicate vector). Extracted: `extracted_data/r779_taxonomy_silicate_fraction_source_scope.csv`.

## R780 — T-type silicate phase mapping remains generic and unsourced (2026-11-15)

`asteroidcatalog_ttype_silicate_phase_mapping_code_current_2026`: AsteroidCatalog `mineralogy.py` lists “every split for A, R, O and T” under “WHAT HAS NO SOURCE” (lines 116–118). `PHASE_SHARES["T"]["silicate"]` assigns `{"silicates": 1.0}`; with the T row’s `silicate_fraction=0.40`, `reference/mineral_phases.csv` records 0.40 body mass as generic `silicates`. `PHASE_DETAIL["T"]` has no silicate subphase and `detailed_fractions` passes phases without a detail entry through, so `reference/mineral_phases_detailed.csv` retains `silicates=0.40`. `economicspace_detailed_phase_carbon_consumer_current_2026`: economicspace defaults to `model_detailed_phases=True` and reads `comp_phases_detailed` when present.

`kwon_hasegawa_fornasier_ishiguro_agarwal_2022_large_t_type_surfaces`: Kwon et al. call T type “relatively ill-constrained as an independent group” (A&A 666:A173, printed p. 1) and report surface spectra of two large T-type asteroids; they do not give class-level bulk silicate mineral shares.

Verdict: provide T-type-matched evidence and document transfer to the class-level conditional silicate composition; if none supports mineral-specific shares, identify the generic `silicates` bucket as an intentional aggregate and preserve it as a scenario. Keep the current 0.40 output and infer no mineral-specific allocations. Distinct from rc-641 (bulk metal/silicate amount), rc-384 (primitive carbon split), rc-480 (T accessories), and rc-594 (X-complex conditional silicate vectors). **rc-650**. Extracted: `extracted_data/r780_ttype_silicate_phase_mapping_scope.csv`.

## R812 — PGM enrichment fallback scope (2026-11-16; rc-685)

AsteroidCatalog `taxonomy.py` documents a 1.0 “chondritic” default for unknown or unlisted spectral types. `pgm_enrichment_for_type` returns 1.0 for missing or blank values and falls back to `PGM_ENRICHMENT_BY_TYPE.get(s[0], 1.0)` for other unmatched labels. The dictionary comment assigns the 1.0 baseline to C, Cb, Cg, Cgh, Ch, B, D, T, P, F, G and Unknown. `enrich.py` applies the helper to exported `comp_pgm_enrichment`.

The same code sets `_PGM_BASELINE_PPM = 37.0` and labels it a PGM+Au model assumption. AsteroidCatalog’s citation guide describes that baseline as standing for iron-meteorite metal. Applied rc-368 documents the baseline assumption; applied rc-369 documents the named non-1.0 class factors as scenarios without class-matched calibration. Neither candidate targets the unknown/unlisted fallback or prefix-inheritance rule.

Cannon, Gialich & Acain (2023), Table 2 p. 4, reports a 40.78 ppm median for six iron-meteorite PGMs, excluding Au. Page 6 says there is “no known way to remotely identify where an asteroid falls along the wide distributions.” The paper does not establish the 1.0 fallback for an unknown class.

**Verdict:** document the basis and scope of the fallback and its subtype inheritance, and correct the “chondritic” label if it does not describe the model baseline. Preserve current output pending class-matched evidence; no numeric replacement inferred. **rc-685**. Extracted: `extracted_data/r812_pgm_enrichment_fallback_scope.csv`.

## R825 — Current mineral-value worksheet mappings (2026-11-17)

- The current lunar_surface worksheet flags I99 nickel-iron density=7.90 g/cm3 NEED BACKING. This is the live cell for the same material-property issue tracked under **rc-639**; its older I98-I100 references are frozen cislunar inputs. Current I98 is the mining-rig trip limit.
- Current terrestrial-price inputs flagged NEED BACKING are I24/I27/I30/I33/I48 at $0/kg (no direct quote), I36/I39/I51 at $0.05/kg, and I45 at $0.20/kg. The same cells are now included in **rc-643**; the code-level product/quote questions remain tracked by **rc-455** (silicates), **rc-456** (Fe-Ni alloys), and **rc-589** (schreibersite/troilite). I42 plagioclase is $0.10/kg, cites the USGS 2025 feldspar marketable-production average as a comparator, and is not flagged NEED BACKING.
- The frozen cislunar density inputs I101-I103 in **rc-640** are not the current worksheet I101-I103: current I103 is the in-space chemical annual-market ceiling, not plagioclase density. No density value was transferred between these worksheet vintages.
- Extracted: `extracted_data/r825_live_sheet_mineral_values.csv`.

## R828 — Class-level Ni-Fe fallback in detailed phases (2026-11-17; rc-699)

`asteroidcatalog_unsourced_metal_alloy_fallback_code_current_2026`: AsteroidCatalog `mineralogy.py` says “WHAT HAS NO SOURCE” for the metal split of the C complex, P, D, Z, T, A, R, O, K and L (lines 495-498). `_ALLOY_OCTAHEDRITE` is kamacite=0.89 and taenite=0.11 of the nickel-iron parent (line 519), and `PHASE_DETAIL` assigns that fallback to B, C, Cb, F, Cg, Ch, G, Cgh, P, D, Z, T, A, R, O and L (lines 551-578). The exported table carries body-mass values; B is 0.0089 kamacite plus 0.0011 taenite, while A is 0.0445 plus 0.0055. The code calls this “~9 wt% Ni: no change,” but gives no class-specific metal split source. Economicspace’s current `CalcConfig` defaults detailed phases on and `calc.py` reads `comp_phases_detailed` (main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, lines 323-337). Applied rc-172 reverted K’s former 0.60/0.40 split; it does not cover the other direct class mappings.

**Verdict:** find class-matched phase proportions and their mass/volume basis, or retain the shared fallback as an explicit scenario with sensitivity; preserve the coarse nickel-iron fractions and infer no numeric replacement. Open **rc-699**. Extracted: `extracted_data/r828_asteroidcatalog_unsourced_metal_alloy_fallback.csv`.

## R837 — Recheck of the CI sulfide split source status (2026-11-17)

- **asteroidcatalog_ci_sulfide_split_code_current_2026** (AsteroidCatalog origin/main a2c527c09eb39618d7fd26b2b180f730ea906b8b, `asteroid_catalog/mineralogy.py`): `_SULFIDE_CI` remains pyrrhotite 0.70 / pentlandite 0.30 with the comment “estimate: no source gives a ratio”; PHASE_DETAIL applies it to B, C, Cb, and F.
- **economicspace_detailed_phase_carbon_consumer_current_2026** (Economicspace origin/main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, `modules/calc.py`): detailed-phase modeling defaults on and the loader reads `comp_phases_detailed` when present.
- **Verdict:** Rechecked the CI-sulfide portion of **rc-172**. The existing no-source/scenario treatment remains in current code; no subtype-matched ratio source or numeric change was found. Status remains applied; no new candidate added.
- **Extracted data:** `extracted_data/r837_ci_sulfide_split_citation_gap.csv`.

## R843 — CO2 annual-market cap mixes total demand and merchant sales (2026-11-17; rc-526)

`spglobal_2025_co2_commodity_market_demand`: S&P Global Commodity Insights, *Yes, CO2 is a Commodity* (March 2025), printed p. 7 labels its chart “Global 2024 CO2 demand by end use,” gives total demand of 270 MMt, and states that “The volume of CO2 sold on the merchant market is only around ~30 MMt/y.” The report’s p. 12 states that reproduction, extraction, and distribution require permission or a license.

`iea_2019_putting_co2_to_use`: IEA, *Putting CO2 to Use* (2019), Executive summary p. 3 says “some 230 million tonnes (Mt) ... are used every year”; pp. 5–6 trace the total-use estimate to IHS Markit (2018) and describe the 2015 demand breakdown as mainly EOR and on-site urea use.

`spacevalue_co2_annual_market_code_current_2026`: Spacevalue main 5f84fbf36709e3c2b09356a65cb34c9890ff8904, `catalog.py` blob 222c7aae9004cb1fbf48e58d075a84188cef511b, sets `ANNUAL_WORLD_PRODUCTION_KG["carbon dioxide"]` to 2.3e11 kg/yr and comments “~230 Mt merchant CO2”; `annual_market_kg` returns the terrestrial ceiling for `route="shipped to Earth"`. The current 230 Mt value is about 7.7 times S&P Global’s merchant-sales estimate.

**Verdict:** If the cell means merchant sales, ~30 Mt/yr is a directly matched candidate estimate; if it means total global physical use/demand, the metric and comment need to say so. Keep **rc-526** open until the market boundary is selected; no Spacevalue value changed. Extracted: `extracted_data/r843_co2_market_boundary.csv`.

## R917 — AsteroidCatalog bibliography abbreviates the L-type JWST study (2026-11-18)

`asteroidcatalog_ltype_bibliography_entry_current_2026`: AsteroidCatalog `CITATIONS.md` §3 lists only “de Kleer, K., et al. (2026) (L-type JWST spectra)” in its grouped comparator entry (lines 419–420). The upstream item is the L-type JWST mineralogy comparator noted in `asteroid_catalog/mineralogy.py`; this bibliography row does not establish a numerical phase share.

`de_kleer_2026_jwst_spinel_rich_l_type_mineralogy`: the title page gives “The Surface Mineralogy of the Spinel-rich Asteroids from Mid-infrared Spectroscopy with JWST” (printed p. 1); the publisher record identifies *The Planetary Science Journal* 7:36 (2026), DOI 10.3847/PSJ/ae374e. Its abstract describes five L-type targets and supplies no quantitative bulk CAI/spinel abundance.

Verdict: add the complete reference and permanent DOI link to the AsteroidCatalog bibliography. This is a citation-completeness review, distinct from **rc-572**, which concerns whether the study supports the modeled bulk spinel mass fractions. No numeric replacement inferred. **rc-797**. Extracted: `extracted_data/r917_de_kleer_bibliography_entry.csv`.

## R918 — AsteroidCatalog bibliography abbreviates the HED modal-mineralogy paper (2026-11-18)

`asteroidcatalog_hed_modal_bibliography_entry_current_2026`: AsteroidCatalog `CITATIONS.md` §3 lists only “Li, S., and Milliken, R. E. (2015) (HED modes)” in its grouped comparator entry (lines 419–420). It is the bibliography reference associated with the V-type modal-mineralogy comparator; the entry does not supply full publication details.

`li_milliken_2015_hed_modal_mineralogy_spectral_models`: Wiley’s publisher record identifies “Estimating the modal mineralogy of eucrite and diogenite meteorites using visible–near infrared reflectance spectroscopy,” *Meteoritics & Planetary Science* 50(11):1821–1850 (2015), DOI 10.1111/maps.12513. The existing source record and extraction characterize its results as sample-level modal ranges, not a derivation of the class-wide V-type mass vector.

Verdict: add the complete reference and permanent DOI link to AsteroidCatalog CITATIONS.md. This bibliography-completeness issue is distinct from applied **rc-467**, which concerns the V-type vector’s source-to-model derivation. No numeric replacement inferred. **rc-798**. Extracted: `extracted_data/r918_li_milliken_bibliography_entry.csv`.

## R919 — AsteroidCatalog grouped comparator bibliography omits two titles and links (2026-11-18)

`asteroidcatalog_grouped_comparator_bibliography_current_2026`: AsteroidCatalog `CITATIONS.md` §3 lists Howard et al. (2009) as “LPSC 40, 1235 (CV3 sulfide)” and Zhang et al. (2023) as “A&A 671, A77, Table 5 (M-type densities)” (lines 420–422), without the publication titles or permanent links.

`howard_benedix_2009_cv3_modal_mineralogy_lpsc_1235`: the LPI abstract title page (p. 1) gives “Modal Mineralogy of CV3 Chondrites by PSD-XRD: Mineralogic Insights into a Complex Evolutionary History,” by Howard, Benedix, Bland & Cressey, Abstract 1235. `zhang_etal_2023_m_type_asteroid_meteorite_analogues`: the A&A paper first page identifies “Compositional indication of E- and M-type asteroids by VIS-NIR reflectance spectra of meteorites,” *Astronomy & Astrophysics* 671:A77 (2023), DOI 10.1051/0004-6361/202245207.

Verdict: add complete references and permanent retrieval links. Keep the CV3 sulfide and M-type density scopes attached to their respective sources. This is bibliography completeness only, distinct from rc-460 and rc-571; no numeric replacement inferred. **rc-799**. Extracted: `extracted_data/r919_grouped_comparator_bibliography.csv`.

## R924 — AsteroidCatalog 0.13.2 comparator bibliography detail (2026-11-18)

At AsteroidCatalog main commit `a2c527c09eb39618d7fd26b2b180f730ea906b8b`, `CITATIONS.md` §3 lines 412–420 lists Beck et al. (2021), Kwon et al. (2022), Jones et al. (1990), McAdam et al. (2024), Rivkin et al. (2000 and 1995), Dunn et al. (2010), and Martin et al. (2013) by abbreviated journal identifiers and topics, without article titles or DOI links. Kwon’s separate entry at line 298 is also abbreviated. Their registered source rows already contain full titles, publication details and DOI URLs.

The sources are comparators for surface hydration, T-type spectra, outer-belt ice hypotheses and meteorite sample modes. Preserve their existing sample and surface boundaries; none of these bibliography entries establishes class-level bulk water or mineral fractions. Verdict: open **rc-804** to add complete references and permanent links. This bibliography gap is distinct from the evidence-to-value reviews rc-445, rc-446, rc-448, rc-449 and rc-569. No numeric replacement proposed. Extracted: `extracted_data/r924_asteroidcatalog_0132_comparator_bibliography.csv`.

## R938 — AsteroidCatalog composition scenario labels applied upstream (2026-11-18)

AsteroidCatalog 18fc306b335e785f59612ade12dcc7b3254ba214 (PR #35, package 0.13.4, data contract 1.11.0 unchanged). Comments, CITATIONS.md and the changelog only; `taxonomy.py` and `mineralogy.py` parse to the same ASTs as a626c81, so no output moved.

- rc-555, rc-641, rc-648, rc-649: the zero ice fractions, T's metal and silicate, the X-complex carbon and all 27 silicate fractions are labelled scenarios where they are set.
- rc-546: Z's 1.20 g/cm3 is labelled D's density as a proxy (`mahlke_2022_asteroid_taxonomy_spectra_albedo`; `simda2024` is a D figure).
- rc-563, rc-564, rc-565, rc-567, rc-569: the A, R, O, Cgh, Sk and Sl accessory amounts are labelled scenario allowances (`dunn_cressey_2010_xrd_modal_mineral_abundances_ordinary_chondrites` for Sk/Sl).
- rc-615, rc-650: E's split is a scenario beside `grady_pratesi_cecchi_2013_aubrite_modal_range`; T's silicates bucket an aggregate (`kwon_hasegawa_fornasier_ishiguro_agarwal_2022_large_t_type_surfaces`).

Verdict: all twelve closed as applied. Extracted data: none new.

## R949 — Provenance for nickel-iron bulk yields (2026-11-18)

`spacevalue_fe_ni_major_yields_code_current_2026`: Spacevalue main `dd497f2e06f9604512f98c1facbffe3a33bab321`, `catalog.py` lines 1442–1446 sets `_NICKEL_IRON_YIELDS` to Fe 0.900, Ni 0.090 and Co 0.005. The nickel-iron row at lines 1877–1892 calls this a “Typical iron-meteorite analogue” and says “IIIAB octahedrite mean,” without naming a table or sample set for the bulk fractions. The adjacent “Lodders 2003, Walker 2012” citation follows the separate PGM-trace claim.

`scott_wasson_1975_classification_properties_iron_meteorites` and `lodders_2003_solar_abundances_condensation_temperatures`: General_Research maps these sources to trace-metal or PGM abundances, not the bulk Fe/Ni/Co fractions. No Walker 2012 source row is registered. Current Spacevalue `CITATIONS.md` lines 130–134 lists Scott & Wasson (1975) for trace-metal means but does not give a table/page citation for the bulk vector.

**Verdict:** Open rc-815 for full source records and table/page-level support for the Fe/Ni/Co vector, including its sample and averaging scope. If it is an analyst-selected analogue, label it accordingly. The vector is retained; no numeric replacement inferred. This is distinct from rc-433's phase-partition ratios and rc-456's Earth-sale route. Extracted: `extracted_data/r949_spacevalue_fe_ni_bulk_yields.csv`.

## R954 — Spacevalue IIIAB bulk fractions labeled analyst-selected (2026-11-19)

At Spacevalue main 69549f772a43d155dc27d5ae5f01f90a7e4ce996, the nickel-iron row retains Fe/Ni/Co fractions 0.900/0.090/0.005 but calls the IIIAB analogue analyst-selected and says no table or sample set is cited for those fractions. Lodders 2003 and Walker 2012 are scoped to the trace-PGM terms, not the bulk vector (`spacevalue_fe_ni_major_yields_code_current_2026`; `scott_wasson_1975_classification_properties_iron_meteorites`; `lodders_2003_solar_abundances_condensation_temperatures`; rc-815).

Verdict: the vector's status and the scope of adjacent citations are explicit; values are unchanged. Extracted data: none new.

## R960 — PGM fallback semantics rechecked at current AsteroidCatalog head (2026-11-19)

asteroidcatalog_pgm_enrichment_fallback_code_main_2026: AsteroidCatalog taxonomy.py still describes the default as “1.0 (chondritic)” for unknown/unlisted types. pgm_enrichment_for_type returns 1.0 for missing or blank inputs; other unmatched labels inherit a mapped factor from their first character, with Mq mapping to M=2.0. enrich.py assigns the helper output to comp_pgm_enrichment.

Verdict: rc-685 remains open for the basis and scope label of the unknown/unlisted fallback and prefix inheritance; no class-matched source or numeric replacement was identified. Extracted: extracted_data/r960_pgm_fallback_current_head_recheck.csv.

## R975 — Spacevalue nickel-iron PGM trace-yield citation scope (2026-11-19)

`spacevalue_nickel_iron_pgm_yield_citation_code_current_2026`: Spacevalue main `69549f772a43d155dc27d5ae5f01f90a7e4ce996`, `catalog.py` lines 1471-1487 sets Pt/Pd/Ru/Ir/Os/Rh/Au yields at 15/10/3/4/2/1.5/1 ppm; the comments attribute the siderite total to USGS Bulletin 1214 / Nichiporuk (1965) and call the distribution calibrated to IIIAB medium-octahedrite means. Lines 1902-1904 name Lodders (2003) and Walker (2012) for trace-PGM abundances; line 1528 names Kargel (1994) for the LL-chondrite comparison.

`CITATIONS.md` lines 130-134 lists Scott & Wasson (1975) for Cu, Ga, Ge, Mo, W and Re, but not the other named PGM sources or value-level page/table locators. `walker_2012_evidence_homogeneous_osmium_protosolar_nebula` is registered from the University of Maryland author publication list; the paper’s specific support for the assigned ppm values remains to be checked. The supplied `verification_sheet.pdf`, printed p. 37 (I53), traces `comp_pgm_enrichment` to AsteroidCatalog’s class mineralogy and CITATIONS §1; it is a distinct class-enrichment input, not the source for these nickel-iron element yields. The sheet is a 2018 DT run built 2026-11-16 with Stage 2 mineral_value 1.21.0, preceding Spacevalue main’s 1.22.0 data contract.

**Verdict:** open **rc-835** for full PGM citations and matched value scope. The Fe/Ni/Co vector question in applied rc-815 is separate; current PGM yields are unchanged. Extracted: `extracted_data/r975_spacevalue_nickel_iron_pgm_trace_citation_scope.csv`.

## R985 — Spacevalue nickel-iron PGM split labelled analyst-selected upstream (2026-11-19)

At Spacevalue main f5bfb8a07a34a9535d0ad5800b8f2ce5920a373f (PR #19, 0.8.2), the nickel-iron PGM comment and CITATIONS.md call the per-element split (Pt 15, Pd 10, Ru 3, Ir 4, Os 2, Rh 1.5, Au 1 ppm) analyst-selected. `wright_fleischer_1965_usgs_b1214a_geochemistry_platinum_metals` printed p. A1 says siderites contain "on the average, 30 ppm total platinum metals"; Table 15, p. A17, gives per-element siderite ranges. The six PGM yields sum to 35.5 ppm, not the ~37 the old comment gave. Nichiporuk & Brown, Lodders, Walker and Kargel get full entries scoped to what each supports (rc-835). Yields are unchanged.

Verdict: rc-835 closed as applied. Extracted data: none new.

## R987 — Frozen Stage 2 phase densities scoped upstream (2026-11-19)

At Economicspace main e354cdda8d5471a04a78509de78def8f4ef2a6b9 (PR #214, master 1.84.0), the new `campaign/stage2/PROVENANCE.md`, mirroring the Stage 3 file, records the phase densities against the sources this repo checked: nickel-iron 7.90 as kamacite's calculated density with no IIIAB bulk basis; cohenite 7.40 inside its measured range; schreibersite 7.40 above its measured range (rc-639); troilite 4.61 unreconciled with FeS; carbon 2.10 a graphite proxy; plagioclase 2.69 with no composition defined (rc-640). The verification worksheet prints the entry beside any Stage 2 input whose row carries the recorded value, in a span its backing check strips, so each input stays NEED BACKING. No frozen CSV byte or value moves.

Verdict: rc-639, rc-640 closed as applied. Extracted data: none new.

## R988 — Spacevalue troilite density source is not phase-mapped (2026-11-19)

`spacevalue_troilite_density_bibliography_gap_code_current_2026`: at Spacevalue main `f5bfb8a07a34a9535d0ad5800b8f2ce5920a373f`, `catalog.py` line 1942 assigns the troilite entry formula `FeS` and density 4.61 g/cm³. `CITATIONS.md` § Mineral composition and densities (line 120) names Klein & Hurlbut, Mindat and Webmineral as general density references, but does not map a source to this phase or mention Agrawal, Carlozzi & Bryson.

`agrawal_carlozzi_bryson_2016_effective_stony_meteorite_material_properties`: NASA NTRS 20170001623, Table 1 p. 20, lists “Troilite | FeSi | 4.61”; the existing Handbook comparison gives FeS density 4.67–4.79 measured and 4.85 calculated.

Verdict: add the full Agrawal et al. reference only with its table/formula scope made explicit; reconcile the FeSi label before treating it as evidence for Spacevalue’s FeS row. Retain 4.61 pending source and phase reconciliation; no numeric replacement inferred. **rc-855**. Extracted: `extracted_data/r769_mineral_phase_density_source_scope.csv`.

## R989 — Phase-specific density references are not mapped in Spacevalue’s citation guide (2026-11-19)

`spacevalue_mineral_density_citations_code_current_2026`: at Spacevalue main `f5bfb8a07a34a9535d0ad5800b8f2ce5920a373f`, `spacevalue/catalog.py` lines 1912–1963, 2231–2237 and 2297–2304 give `MINERAL_REFERENCE` densities for nickel-iron (7.90), schreibersite (7.40), troilite (4.61), carbon (2.10) and plagioclase (2.69) without row-level density sources. `CITATIONS.md` § “Mineral composition and densities” (lines 120–123) names “standard mineralogy references,” Klein & Hurlbut, Mindat.org and Webmineral.com, without mapping them to these rows.

`economicspace_stage2_density_provenance_bibliography_code_current_2026`: Economicspace `CITATIONS.md` lines 106–108 directs mineral-density references to Spacevalue’s `CITATIONS.md`; `campaign/stage2/PROVENANCE.md` § `density_gcm3` lines 65–87 identifies the phase-level references.

- `remo_1993_asteroid_meteorite_analogs_density`: Table 2, printed p. 169, gives selected iron-nickel meteorites at 7.29–7.88 g/cm3.
- `agrawal_carlozzi_bryson_2016_effective_stony_meteorite_material_properties`: NASA NTRS 20170001623, Table 1 p. 20, lists Troilite / FeSi / 4.61 and albite-composition feldspar at 2.62.
- `mineral_data_publishing_kamacite_density_2001`: p. 1 gives D(calc.) 7.90 and no measured density.
- `mineral_data_publishing_cohenite_density_2001`: p. 1 gives D(meas.) 7.20–7.65 and D(calc.) 7.68.
- `mineral_data_publishing_schreibersite_density_2001`: p. 1 gives D(meas.) 7.0–7.3 and D(calc.) 7.12–7.44.
- `mineral_data_publishing_troilite_density_2001`: p. 1 gives FeS D(meas.) 4.67–4.79 and D(calc.) 4.85.
- `mineral_data_publishing_graphite_density_2001`: p. 1 gives D(meas.) 2.09–2.23 and D(calc.) 2.26.
- `mineral_data_publishing_labradorite_density_2001`: p. 1 gives D(meas.) 2.68–2.72.

Verdict: the bibliography gap belongs in Spacevalue’s designated citation guide. Re-scope **rc-856** to add the phase-specific bibliography and row mapping there; preserve the Troilite FeSi/FeS discrepancy and all density values. **rc-855** remains focused on reconciling that formula/source conflict. Extracted: `extracted_data/r768_mineral_phase_density_source_scope.csv`; `extracted_data/r769_mineral_phase_density_source_scope.csv`.

## R990 — AsteroidCatalog accessory vectors and X split labelled upstream (2026-11-19)

At AsteroidCatalog main 8ffd710f2f2e826ec716287be29c0380da15ba51 (PR #38, 0.13.7; comments and one docstring only), `mineralogy.py` labels the CI and CM accessory vectors (rc-566, rc-570), the ordinary-chondrite phosphate split (rc-568), M and Xk troilite (rc-571) and K and L spinel (rc-572) as body-mass scenarios beside their vol% comparators. `taxonomy.py` calls the X/Xc P/M/E split a prior and states its reach on density, metal and PGM (rc-481), and the unknown-type PGM default the 37 ppm metal baseline, not chondritic (rc-685). Values unchanged.

Verdict: rc-481, rc-566, rc-568, rc-570, rc-571, rc-572, rc-685 closed as applied. Extracted data: none new.

## R996 — Spacevalue phase-density sources mapped upstream (2026-11-19)

At Spacevalue main 10f05f683c14121cf4b5b7f580b4eaf5bac82d0d (PR #21, 0.8.4), CITATIONS.md maps the phase densities to the Mineral Data Publishing Handbook sheets, `remo_1993_asteroid_meteorite_analogs_density` (Table 2, p. 169) and `agrawal_carlozzi_bryson_2016_effective_stony_meteorite_material_properties` (Table 1, p. 20), keeping Agrawal's troilite printed as FeSi and unreconciled with the FeS row (rc-855, rc-856). Densities unchanged.

Verdict: rc-855, rc-856 closed as applied. Extracted data: none new.

## R997 — Spacevalue CO2 ceiling labelled total use upstream (2026-11-19)

At Spacevalue main f133db21ff77ca39b482765db9e68863a16b5387 (PR #22, 0.8.5), the owner chose the total-use boundary for the carbon-dioxide Earth market ceiling. It stays 2.3e11 kg/yr, and its comment now calls it total physical use per `iea_2019_putting_co2_to_use` (p. 3), not merchant sales, which `spglobal_2025_co2_commodity_market_demand` puts at about 30 Mt/yr (p. 7). CITATIONS.md gains both (rc-526). Value unchanged.

Verdict: rc-526 closed as applied. Extracted data: none new.

## R1001 — AsteroidCatalog Ni-Fe fallback sensitivity documented (2026-11-19; rc-699)

- **asteroidcatalog_unsourced_metal_alloy_fallback_code_current_2026:** AsteroidCatalog 0.13.11 (`mineralogy.py` lines 551-564) calls `_ALLOY_OCTAHEDRITE` a “generic fallback, not a class measurement.” It keeps kamacite 0.89 / taenite 0.11 of the nickel-iron parent and reports contained-element values of $4.59/kg for all kamacite, $5.15/kg for the fallback, and $6.89/kg at a 0.45 taenite share; Earth-delivered metal value spans -11% to +34%, while each phase has the same $4,835/kg cislunar structural price. The R828 and current detailed-phase table blobs match; the changelog says comments and docs only and the mineralogy AST is identical.
- **spacevalue_nickel_iron_sale_route_code_current_2026:** Spacevalue 0.8.6 `cargo.py` lines 280-305 treats kamacite and taenite as one nickel-iron product. **spacevalue_metals_snapshots_2026:** current `metals-2026-10-26.csv` matches the registered pinned-tag file blob; recorded closes are dated 2026-10-23.
- **economicspace_detailed_phase_carbon_consumer_current_2026:** Economicspace 1.84.1 `CalcConfig` defaults `model_detailed_phases=True` (`calc.py` line 337); the loader selects `comp_phases_detailed` when enabled and present (lines 1788-1800).

**Verdict:** the generic-fallback label and sensitivity satisfy rc-699's scenario path; the 0.89/0.11 values and detailed body-mass rows are unchanged, and no class-specific split was added. K remains outside this candidate's target; its prior rc-172 resolution is unchanged. **rc-699 applied.** Extracted: `extracted_data/r1001_asteroidcatalog_ni_fe_fallback_sensitivity.csv`.

## R1003 — Current AsteroidCatalog main preserves Ni-Fe fallback data (2026-11-19)

`asteroidcatalog_unsourced_metal_alloy_fallback_code_current_2026`: AsteroidCatalog 0.13.12 main `f360a3c02daabee87a7dd225a6cb76966e792ecf` retains the generic 0.89/0.11 kamacite/taenite fallback; its detailed-phase table blob `09da1fd7a1a791ea3ef0c6f9a699dff7589a8aa9` is unchanged. The intervening release-note commit adds conditional MP3C acknowledgment and does not modify `mineralogy.py` or the detailed-phase CSV. **rc-699 remains applied; no replacement values inferred.** Extracted data: `extracted_data/r1003_asteroidcatalog_ni_fe_fallback_current_head_check.csv`.

## R1014 — IIIAB trace-metal citation and averaging basis (2026-11-22)

`spacevalue_iiiab_trace_yields_code_2026` describes its nickel-iron alloy as a IIIAB analogue but calls its Cu, Ga, Ge, Mo, W and Re assumptions “order-of-magnitude means over the common iron groups.” It stores 150, 20, 40, 7, 1 and 0.30 ppm, respectively. `chabot_zhang_2022_iiiab_trapped_melt_compositions` reports 257 IIIAB and related sample rows (Methods and Table 1). The IIIAB block has 246 rows. Excluding the three samples the authors omit for heavy weathering leaves 243. The sample-row medians are 159 ppm Cu, 19.8 ppm Ga, 37.90–40.95 ppm Ge and 0.88 ppm W. For Re, 72 of the 243 entries are upper limits. Treating each limit as an interval from zero to its reported value gives a median of 0.126–0.135 ppm and a mean of 0.384–0.395 ppm. Table 1 has no Mo column.

**rc-877** asks Spacevalue to cite the IIIAB composition table for the five covered elements and state the chosen summary statistic or scenario basis, especially for Re. Sample rows are unweighted and retain the paper's table granularity. Extracted data in `extracted_data/r1014_iiiab_trace_composition_statistics.csv`.

## R1015 — Cape York molybdenum comparator (2026-11-22)

`hidaka_shirai_etal_2019_cape_york_trace_elements` gives Cape York (IIIAB) Mo at “7.66 ± 0.35” ppm (Table 2, Mo row, Cape York concentration and uncertainty). The footnote defines this as three replicated analyses and their sample standard deviation. The same Cape York column group lists 5.96 and 7.10 ppm from earlier studies. `spacevalue_iiiab_trace_yields_code_2026` stores 7 ppm in `_NICKEL_IRON_YIELDS["molybdenum"]`. These measurements support the scale of the scenario for one named IIIAB meteorite. **rc-877** gains the sample-level citation for Mo alongside the class statistics for the other elements. Extracted data in `extracted_data/r1015_iiiab_molybdenum_comparator.csv`.

## R1049 — Soluble organic phases and terrestrial sale products (2026-11-23)

- asteroidcatalog_spacevalue_organic_phase_sale_mapping_2026 defines AsteroidCatalog's organics as “soluble organic matter” and carbon as “insoluble macromolecular organic matter, graphite” in mineralogy.py lines 165–166. The exported B-type rows are 0.012 organics and 0.028 carbon by body mass. With the installed Earth-surface catalog, Spacevalue prices those fractions by exact name at USD 0.50/kg for “Complex organic macromolecules (kerogen-like)” and USD 0.20/kg for amorphous / graphitic carbon, respectively. The organics row carries a separate 1.0e12 kg/year ceiling. Economicspace's verification worksheet cites annual_market_kg and describes the Earth-bound ceiling as world annual production.
- bennu_volatiles_2025, p. 199 abstract, identifies “amino acids,” “amines” and other compounds in the returned Bennu soluble inventory. sandford_gainsforth_2025_bennu_polymeric_organics, p. 1806 and Extended Data Fig. 6, reports Particle 64 as unchanged after contact with water. The observations distinguish soluble compounds and a polymeric grain in the returned material. **rc-930** records the mismatch in phase and product definitions at the valuation join.

Extracted data in extracted_data/r1049_organic_phase_sale_mapping.csv.

## R1059 — Olivine iron fraction and density basis (2026-11-23)

- spacevalue_olivine_density_iron_and_sale_code_2026 records Spacevalue catalog.py lines 2209–2217 and Economicspace prices-2026-11-20. The Spacevalue row says “Fo90 mean Fe content” beside 0.10 kg Fe/kg olivine. prohaska_etal_2022_iupac_olivine_atomic_weights, Table 1 abridged column, gives O 15.999, Mg 24.305, Si 28.085 and Fe 55.845. Ideal Mg1.8Fe0.2SiO4 gives 0.07598 kg Fe/kg. nakamura_etal_2014_itokawa_olivine_fayalite, p. 219 Table 1 “Olivine (Fa#),” gives 28.4 ± 1.2 mol% over 352 analyses of 33 olivines. Its 25.75 wt% FeO gives 20.02 wt% elemental Fe, consistent with 20.00 wt% from the ideal Fa28.4 formula. The measurement describes Itokawa grains and the Spacevalue value applies to generic olivine, including AsteroidCatalog’s ordinary-chondrite silicate scenario. With the pinned prices, the pre-refinery phase evaluator uses the same 0.05 USD/kg as-is Earth value at both 0.10 and ideal Fo90. Lunar output from the elemental route is 2,147.20 and 1,631.45 USD/kg respectively. **rc-947** records the molar-to-mass basis and downstream use.
- spacevalue_olivine_density_iron_and_sale_code_2026 records 3.32 g/cm³ with the annotation “forsterite-fayalite midpoint.” lee_2003_olivine_endmember_densities, Table 4 “STP Density,” lists forsterite 3.222 g/cm³ (Isak et al.) and fayalite 4.380 g/cm³ (Graham et al.), arithmetic midpoint 3.801 g/cm³. **rc-948** records the density description and missing composition basis.

Extracted data in extracted_data/r1059_olivine_iron_fraction_and_density.csv.

## R1060 — Pyroxene phase chemistry and sale route (2026-11-23)

- spacevalue_pyroxene_iron_routes_and_pinned_exports_2026 records Spacevalue catalog.py lines 2219–2236 and Economicspace prices-2026-11-20 Earth and lunar tables. Both pyroxene rows carry 0.07 kg Fe/kg mineral. AsteroidCatalog mineralogy.py lines 159–160 map “low-Ca pyroxene” to orthopyroxene and “high-Ca / clinopyroxene, pigeonite” to pyroxene.
- nakamura_etal_2014_itokawa_olivine_fayalite, p. 219 Table 1 “FeO,” gives low-Ca and high-Ca Itokawa means of 15.10 ± 1.32 and 5.52 ± 0.98 wt%, respectively. Using Fe and O from prohaska_etal_2022_iupac_olivine_atomic_weights, Table 1, they give elemental Fe mass fractions of 11.74% and 4.29%. The Kilabo LL6 host in Table 3, p. 222, gives low-Ca Fs25.2 and high-Ca Fs10.4 in their separate pyroxenes. These are phase compositions for the measured samples.
- The pinned lunar table gives 1,240.77 USD/kg as-is for each and 21,472.00 USD/kg for elemental iron. The installed 7% makes both elemental routes win at 1,503.04 USD/kg on net price. The Itokawa sample fractions give elemental net values of 2,520.25 and 921.31 USD/kg, so high-Ca switches to as-is. With the refinery flown, high-Ca phase energy falls from 1,350 to 1,000 Wh/kg and gross phase value falls from 1,519.17 to 1,446.86 USD/kg in the same fixture. Earth remains as-is for both. **rc-949** records the two phase yields and their valuation effect.

Extracted data in extracted_data/r1060_pyroxene_iron_contents_and_sale_routes.csv.

## R1061 — Carbonate composition and CO2 yield basis (2026-11-23)

- spacevalue_carbonate_co2_yield_and_routes_2026 records 0.44 kg CO2/kg in Spacevalue catalog.py lines 2010–2021 and in Economicspace prices-2026-11-20. The comment says “the calcite figure” for a row covering calcite, dolomite and breunnerite. AsteroidCatalog assigns those minerals to one carbonate phase. Using prohaska_etal_2022_iupac_olivine_atomic_weights, Table 1, ideal calcite gives 0.43971 kg CO2-equivalent/kg and ideal dolomite 0.47732. These are stoichiometric equivalents for pure endmembers.
- mahlke_etal_2026_ryugu_bennu_carbonate_speciation, p. 5 Section 3.1 and Figures 4–5, reports 709 unique detections in the Ryugu samples and 90 in Bennu. By identified grain count, dolomite is 63% and 67%, Mg- and Fe-breunnerite together 29% and 29%, and calcite 7% and 4%, respectively. Section 3.4, p. 7, describes the second comparison as “in terms of pixel area.” Neither statistic weights by mineral mass. **rc-950** records the calcite proxy, the material mass basis and the gas-recovery boundary.
- At pinned lunar prices the as-is net value is 1,240.74 USD/kg and the CO2 route wins at both the installed 0.44 and the ideal dolomite fraction. In the flown-refinery fixture the gross phase value moves from 6,365.99 to 6,906.00 USD/kg and modeled energy from 1,220 to 1,238.66 Wh/kg. At the pinned cislunar prices the as-is route wins in both cases.

Extracted data in extracted_data/r1061_carbonate_co2_stoichiometry_and_sale_routes.csv.

## R1078 — Transfer of the Tagish Lake assemblage to D, Z and P

- `asteroidcatalog_tagish_lake_accessory_analogue_transfer_code_2026` — AsteroidCatalog `CITATIONS.md` lines 496–497 cite Hiroi et al. for “which accessories D, Z and P carry.” The three classes share `_ACC_TL` in `asteroid_catalog/mineralogy.py` lines 233 and 354, with 0.05 magnetite, 0.03 troilite and 0.03 carbonates by body mass. The code identifies the amounts as unsourced.
- `gilmour_herd_beck_2019_tagish_lake_modal_spectral_variation` — Table 4 places reflectance from specimen TL10a in D, TL4 in X, TL5b in C and TL11h in Xc or C. Table 1 gives 11.2 wt% siderite for TL10a and 2.2 wt% for TL4. The XRD results section warns that preparation and amorphous peak fitting introduce substantial uncertainty beyond the statistical fit.
- `vernazza_etal_2013_tagish_lake_analogue_paucity` — The abstract (p. 517) identifies “only one asteroid, 368 Haidea” matching both the meteorite spectrum and reflectance in the main-belt comparison and estimates that fewer than 0.02% of Jupiter Trojans are Tagish Lake-like. Verdict: the D-type analogue has an individual spectral match, while assigning its accessory assemblage across D, Z and P requires an explicit transfer assumption (rc-987).
- Extracted data: `extracted_data/r1078_tagish_lake_asteroid_analogue_transfer.csv`.

## R1079 — Elemental composition behind Spacevalue sulfide yields

- `spacevalue_pyrrhotite_pentlandite_element_yields_code_2026` — Spacevalue `catalog.py` lines 2059–2068 use ideal Fe7S8 for pyrrhotite (0.604 Fe and 0.396 S kg/kg) and equimolar Fe–Ni pentlandite (0.326 Fe, 0.342 Ni and 0.332 S kg/kg). In an isolated execution of `cargo.py` lines 438–479, pyrrhotite's gross value is unchanged by a one-unit nickel quote change, and pentlandite's is unchanged by a one-unit cobalt quote change.
- `harrison_etal_2025_ryugu_ci_sulfide_mineralogy` — Table 2 lists 1.09±0.19 and 1.05±0.21 wt% Ni in Orgueil and Ivuna pyrrhotite, and 1.52±0.64 and 1.03±0.05 wt% in two Ryugu particles. Orgueil and Ivuna pentlandite contain 35.0 and 31.0 wt% Ni and 1.35 and 2.00 wt% Co, respectively, at one analysis each.
- `holt_herd_2022_tagish_lake_iron_nickel_sulfides` — The sulfide composition results give 1.63±1.32 wt% mean Ni in Tagish Lake pyrrhotite and 28.17–36.37 wt% Ni in measured pentlandite. Verdict: valuation using ideal formulas leaves pyrrhotite Ni unrepresented (rc-988) and requires a stated Fe–Ni and Co basis for pentlandite (rc-989). The measurements give contained elemental mass.
- Extracted data: `extracted_data/r1079_sulfide_element_yields.csv`.

## R1083 — Trace-metal enrichment on explicit PGM minerals

- `spacevalue_cross_repo_pgm_enrichment_explicit_phase_scope_2026` — AsteroidCatalog `taxonomy.py` lines 15–18 scopes the modifier to the “platinum-group fraction of a metal phase.” Spacevalue `cargo.py` lines 157–200 and 438–479 apply it to listed precious-element fractions regardless of host. Economicspace `verification_sheet.py` lines 1945–1966 applies the same multiplier in the price calculation. With M's 2.0 factor and equal element quotes, isolated executions imply price weights of 2.000 kg-equivalent/kg native-pgm, 1.132 for sperrylite and 1.228 for laurite.
- `prohaska_etal_2022_iupac_olivine_atomic_weights` — IUPAC Table 1 gives Pt and As atomic weights of 195.084 and 74.921595, yielding 0.5656 kg Pt/kg ideal PtAs2. `cabri_harris_weiser_1996_pgm_placer_compositions` — printed p. 83 reports native platinum, platinum alloys and sperrylite as separate Liard River grain phases. Verdict: the valuation needs a stated eligibility boundary when using a trace modifier with fixed named-mineral profiles (rc-994).
- Extracted data: `extracted_data/r1083_pgm_enrichment_explicit_mineral_scope.csv`.

## R1094 — K-type whole-body metal, oxide and sulfide assumptions (2026-11-24)

- asteroidcatalog_k_metal_magnetite_sulfide_and_cargo_code_2026 assigns the K class 8 wt% metallic alloy, 3 wt% magnetite and 2 wt% total sulfide. asteroidcatalog_release_data_2026_11_13 gives those same values for 221 Eos, 661 Cloelia and 742 Edisona, including 1 wt% each pentlandite and pyrrhotite in the detailed rows. With spacevalue_installed_prices_release_manifests_2026 Earth prices, the one-tonne cargo replay at 100% recovery prices 80 kg nickel-iron, 30 kg magnetite and 20 kg sulfides for USD 528.74 gross in each fixture.
- bland_cressey_menzies_2004_allende_modal_mineralogy, p. 9 and Table 1 p. 10, reports “magnetite (0.3%); Fe-Ni metal (0.2%); and pentlandite (11.1%)” by weight in an Allende sample. howard_benedix_2009_cv3_modal_mineralogy_lpsc_1235, PDF p. 1, gives 0.3–6.1 vol% magnetite, 0.2–1.1 vol% Fe-Ni metal and 2.9–8.1 vol% sulfides across four oxidized CV3 specimens. bonato_2020_co_chondrites_psd_xrd_modal_mineralogy, §3.3.2, gives about 3–9.3 vol% magnetite, 0.1–1.1 vol% kamacite and about 0.2–4.4 vol% sulfides in the low-type CO specimens.
- tanbakouei_etal_2021_cv_ck_eos_spectral_comparisons, Figs. 8–9, compares the three Eos-family spectra with CV and CK specimens. It identifies similar slopes and differences in the olivine features. **rc-1008** records the missing derivation of the joint whole-body mass fractions from these analogue classes.

Extracted data in extracted_data/r1094_k_type_metal_oxide_and_sulfide_modes.csv.

## R1103 — Cgh meteorite analogue and carried phases (2026-11-24)

- vernazza_etal_2016_ch_cgh_cm_spectral_survey, abstract, compares 70 “main-belt Ch/Cgh-type asteroids” with laboratory CM spectra. sanderson_etal_2026_cm_cgh_meteorite_asteroid_matches, Table 1 and printed p. 7 Table 2, lists CM1 NWA 4765 and MIL 05137 at 88 and 89 vol% phyllosilicates, with the lowest-RMS asteroid fits (13) Egeria and (19) Fortuna, respectively. The two fits fall in its Cgh comparison. The modal fractions describe the meteorite samples.
- asteroidcatalog_cgh_analogue_and_phase_volume_path_2026, taxonomy Cgh and METEORITE_ANALOGUE_GCM3, labels the Cgh row “CH/CK analog” and uses CK bulk density 2.85 g/cm3. asteroidcatalog_release_data_2026_11_13 assigns Ch to Egeria and Fortuna and Cgh to (2322) Kitt Peak. Kitt Peak has 0.20 phyllosilicates, 0.16 olivine, 0.04 pyroxene and 0.10 water as body mass fractions. Using the existing Ch within-silicate shares on that same 0.40 silicate fraction, with all other phases fixed, changes modeled three-phase volume from 0.137 to 0.149 m3 per tonne of feed with the densities in spacevalue_installed_prices_release_manifests_2026. The uncapped cislunar phase-blend value is equal across the fixture. **rc-1019** records the CM evidence and the scope of the CK/CH assumption.

Extracted data in extracted_data/r1103_cgh_cm_analogue_and_carried_phases.csv.

## R1104 — Meteoritic accessory liberation and phosphide grade (2026-11-24)

- henderson_1965_iron_meteorite_nodule_microstructure, Mineralogy §§3–4, describes schreibersite laminae and grains and cohenite “intergrown with rim schreibersite.” miler_gosar_2011_javorje_phosphide_microstructure, Accessory Minerals and Fig. 2, gives 8–22 µm for interface schreibersite and 11–121 µm for scarce massive grains. spacevalue_meteoritic_phosphide_liberation_and_yield_2026, cargo grouping and payload selection, allows phosphide and carbide to load independently of nickel-iron. At the installed asteroidcatalog_release_data_2026_11_13 2018 DT composition and spacevalue_installed_prices_release_manifests_2026 Earth prices, a 1,000 kg feed and 5 kg hold at 90% recovery gives USD 43.06 for 5 kg of nickel-iron. A fixed-proportions metal blend gives USD 42.41 and carries 11.55 g of assigned phosphorus. **rc-1020** covers the separable product and liberation basis.
- henderson_1965_iron_meteorite_nodule_microstructure, Mineralogy §3, reports 15–25 wt% Ni in schreibersite. miler_gosar_2011_javorje_phosphide_microstructure, Table 1, gives 42.4 wt% Ni in massive and 50.6 wt% in taenite-border schreibersite. Their semi-quantitative Fe+Ni+P means sum to 109.3% and 108.0%. The installed row uses Fe2NiP at 29.1 wt% Ni and USD 5.13/kg gross contained value. Proportional normalization of the four Javorje phosphide means gives USD 6.64–7.86/kg at the same elemental prices. **rc-1021** covers the model grade and assay basis.

Extracted data in extracted_data/r1104_meteoritic_accessory_liberation_and_phosphide_yield.csv.

## R1124 — Niningerite grain chemistry and Earth value sensitivity (2026-11-30)

- `sikdar_rai_2021_pca91461_niningerite_chemistry`, Table 3 “Niningerite” block, reports four PCA 91461 EH3 spot analyses at 38.21–39.00 wt% Fe and 41.81–42.87 wt% S. Analytical totals range from 95.49 to 97.16 wt%.
- `spacevalue_niningerite_earth_yield_fixture_2026`, lines 22–23 and 53, supplies Fe 0.243 and S 0.465 kg/kg niningerite at Earth inputs of USD 0.319/kg Fe and USD 0.10/kg S. Those inputs yield USD 0.124/kg gross contained value. Applying the same prices to the reported grain fractions without renormalizing yields USD 0.164–0.167/kg. The four analyses are from one meteorite. rc-1042 records proxy scope and assay sensitivity. Extracted data in `extracted_data/r1124_niningerite_feed_chemistry_and_earth_proxy.csv`.

## R1125 — Daubreelite chromium grade and Earth value sensitivity (2026-11-30)

- `sikdar_rai_2021_pca91461_niningerite_chemistry`, Table 3 “Daubréelite” block, gives six PCA 91461 EH3 spot measurements of 35.36–36.56 wt% Cr and 0.65–1.39 wt% Mn. Analytical totals are 97.22–97.49 wt%.
- `spacevalue_daubreelite_earth_yield_fixture_2026` records 36.1 wt% Cr, 19.4 wt% Fe, 44.5 wt% S and USD 11/kg chromium input. With the Fe and S reference prices recorded by `spacevalue_niningerite_earth_yield_fixture_2026`, the ideal fractions give USD 4.08/kg gross contained value. The reported spot fractions give USD 3.99–4.12/kg using the same inputs, without renormalizing totals or valuing Mn. The measurements bracket modeled Cr grade and establish no metal recovery or mineral sale price. rc-1043 records the grade and valuation basis. Extracted data in `extracted_data/r1125_daubreelite_chromium_and_earth_proxy.csv`.

## R1126 — Troilite chromium and titanium in the Earth value proxy (2026-11-30)

- `sikdar_rai_2021_pca91461_niningerite_chemistry`, Table 3 “Troilite” block, reports six PCA 91461 EH3 spots with 0.34–0.41 wt% Ti, 0.32–0.46 wt% Cr and analytical totals of 99.05–99.97 wt%.
- `spacevalue_troilite_earth_yield_fixture_2026` assigns only 63.5 wt% Fe and 36.5 wt% S to troilite. At the fixture Earth product prices, ideal FeS gives USD 0.239/kg gross contained value. Applying all four prices to the six spots gives USD 0.316–0.333/kg with no recovery or sale adjustment. The measurements establish trace presence in a single specimen. rc-1044 records the default basis and conditions for separate trace credits. Extracted data in `extracted_data/r1126_troilite_trace_cr_ti_earth_proxy.csv`.

## R1127 — Xe kamacite nickel grade and Earth value sensitivity (2026-11-30)

- `sikdar_rai_2021_pca91461_niningerite_chemistry`, Table 3 “Kamacite (Fe-Ni alloy)” block, gives 2.60–3.17 wt% Ni and 2.61–2.96 wt% Si across six PCA 91461 EH3 spots. The same table reports Ni-rich perryite in the meteorite.
- `asteroidcatalog_xe_kamacite_mass_path_2026` assigns 25 wt% bulk metal to Xe and maps its detailed alloy group to kamacite. `spacevalue_kamacite_earth_yield_fixture_2026` assigns 6.5 wt% Ni to kamacite and USD 15.436/kg to nickel. Holding modeled phase mass fixed, the six measured grades imply 6.50–7.93 kg contained Ni per tonne bulk and roughly USD 100–122/t gross nickel value, versus 16.25 kg/t and USD 251/t from the default. The comparison covers kamacite only. rc-1045 records the analogue and assay sensitivity. Extracted data in `extracted_data/r1127_xe_kamacite_nickel_sensitivity.csv`.

## R1128 — Perryite in the Xe nickel mass balance (2026-11-30)

- `weisberg_etal_1995_e3_perryite_modal_abundance`, p. 1482, Table 1 “Average and ranges of modal abundances”, gives 9.3 vol% kamacite and 0.8 vol% perryite across ten EH3 meteorites. `britvin_etal_2021_perryite_crystal_density`, p. 194 Table 5, gives 7.563 g/cm3 calculated density for a Mount Egerton perryite crystal. With the 7.90 g/cm3 kamacite density in `spacevalue_kamacite_earth_yield_fixture_2026`, the modal means imply 7.61 mass% perryite in the two-phase mixture.
- `asteroidcatalog_xe_kamacite_mass_path_2026` assigns 250 kg metal per bulk tonne to Xe and routes the detailed metal to kamacite. `sikdar_rai_2021_pca91461_niningerite_chemistry`, Table 3, gives 2.60–3.17 wt% nickel in kamacite and 80.31–82.60 wt% in perryite. Applying those spot-grade bounds to the two-phase split at fixed modeled metal mass gives 21.28–23.03 kg Ni/t bulk versus 16.25 kg/t under the default. Inputs come from different specimens and the calculation excludes recovery. rc-1046 records the missing carrier and mass basis. Extracted data in `extracted_data/r1128_perryite_two_phase_nickel_sensitivity.csv`.

## R1129 — Xe metal and schreibersite-bound phosphorus (2026-11-30)

- `weisberg_etal_1995_e3_perryite_modal_abundance`, p. 1482 Table 1, lists “Schreib.” at 0.6 vol% on average and 0.2–1.0 vol% across ten EH3 meteorites. `sikdar_rai_2021_pca91461_niningerite_chemistry`, Table 3 “Schreibersite” block, reports 13.67–15.19 wt% Ni and 14.26–14.81 wt% P in six PCA 91461 spots. `spacevalue_schreibersite_yield_fixture_2026` uses 29.1 wt% Ni and 15.4 wt% P.
- `asteroidcatalog_xe_kamacite_mass_path_2026` assigns 250 kg metal/t bulk to Xe as kamacite. Normalizing the EH3 mean modes of kamacite, perryite and schreibersite within that envelope using densities from `spacevalue_kamacite_earth_yield_fixture_2026`, `britvin_etal_2021_perryite_crystal_density` and `spacevalue_schreibersite_yield_fixture_2026` yields 13.22 kg schreibersite/t bulk. Its measured analogue grades imply 1.89–1.96 kg contained P/t bulk before processing. The modes, crystal density and assays represent different specimens. rc-1047 records the phosphide carrier scope. Extracted data in `extracted_data/r1129_xe_schreibersite_phosphorus.csv`.

## R1155 — Bennu accessory minerals in the B-type mass scenario (2026-11-30)

- `king_2026_bennu_xrd_interlayer_water`, p. 1081 Table 2, reports “Modal mineralogy (vol%)”. The two assay aggregates contain 7.2 and 6.4 vol% Fe-sulfides, 5.0 and 4.5 vol% magnetite, and 4.2 vol% carbonates in both. The angular particle contains 5, 6 and 2 vol%, respectively. The Fe-sulfides are pyrrhotite plus pentlandite (p. 1080).
- `asteroidcatalog_b_type_accessory_mass_record_2026` assigns B-type mass allowances of 5% Fe-sulfides, 7% magnetite and 3% carbonates from the shared CI scenario. Normalizing the reported modes by generic densities from `spacevalue_bennu_modal_density_fixture_2026`, with the two sulfide densities used as endpoints, gives 10.30–11.89 wt% Fe-sulfides, 8.09–8.93 wt% magnetite and 4.05–4.11 wt% carbonates across the two aggregates. The angular particle gives 8.06–8.37, 10.82–10.85 and 1.95–1.96 wt%, respectively. These percentages describe modeled mass of the phases measured by XRD in the returned subsamples. rc-1073 records a Bennu-specific comparison to the shared B-type mass scenario. Extracted data in `extracted_data/r1155_bennu_accessories_volume_to_mass.csv`.

## R1158 — Polana wavelength coverage and B/C water sensitivity (2026-11-30)

- `milliken_etal_2026_bennu_spectral_evolution_polana`, Discussion and Figure 14a, describes (142) Polana as “blue in the VIS but red in the NIR”, with a sharp OH band at 2.71 µm and little spectral evidence of H2O. The authors describe a B-like classification in the visible and a C-like result using the near-infrared alone.
- `asteroidcatalog_bc_polana_composition_sensitivity_2026` assigns the B and C rows 0.20 and 0.15 bulk water-proxy mass fractions and maps both to the water phase. Switching the class input at fixed mass changes the pre-processing water proxy by 50 kg/t bulk. This calculation is a B/C scenario for a Polana-like spectral ambiguity. It does not establish Polana's catalog label, bulk assay, or recoverable water. rc-1075 records the classification sensitivity. Extracted data in `extracted_data/r1158_polana_taxonomy_water_sensitivity.csv`.

## R1161 — Pallas and Hygiea surface hydrogen versus class water (2026-12-01)

- `rivkin_etal_2025_jwst_pallas_hygiea_surface_hydrogen`, p. 9 Table 3 “Weighted Average H wt%”, gives Pallas 0.88 ± 0.15 wt% H and Hygiea 0.53 ± 0.15 wt% H. Central estimates across the three JWST calibrations span 0.78–1.17 wt% and 0.41–0.96 wt%, respectively. Assigning all estimated H to H2O equivalent gives weighted values of 7.86 ± 1.34 wt% and 4.74 ± 1.34 wt%. These are surface estimates inferred from spectra.
- `asteroidcatalog_large_body_bc_water_proxy_2026` assigns 20 wt% to the B class and 15 wt% to the C class, with both mapped to water. The Pallas and Hygiea surface estimates supply body-level comparators for those class scenarios. They leave interior abundance, water state and recoverable yield unresolved. rc-1078 records the distinction for any body-specific valuation. Extracted data in `extracted_data/r1161_pallas_hygiea_surface_hydrogen.csv`.

## R1166 — Lutetia albedo routing and metal-mass scope (2026-12-01)

- `rivkin_etal_2011_lutetia_spex_hemispheres`, preprint pp. 2–4, reports a Bus–DeMeo Xc assignment, reviews geometric albedos of 0.13 and 0.18 under different phase functions, and describes 3 µm band depths of “3-5%” in the south and around 2% or less in the north. `coradini_etal_2011_lutetia_virtis_surface`, p. 492 abstract, reports no silicate or hydration absorption across the area observed by VIRTIS from 0.4 to 3.5 µm and favors a chondritic interpretation.
- `asteroidcatalog_lutetia_xc_albedo_metal_route_2026` maps an Xc input with either published albedo to the M class. The M row gives 0.50 kg of modeled metal per kg bulk, or 500 kg/t. This is a conditional class-rule replay. Surface spectral evidence supplies no whole-body metal assay or recoverable alloy mass. rc-1083 records the Lutetia-specific basis and valuation scope. Extracted data in `extracted_data/r1166_lutetia_albedo_and_metal_scope.csv`.

## R1167 — Molecular surface water and zero bulk credit (2026-12-01)

- `arredondo_etal_2024_iris_massalia_molecular_water`, Abstract, attributes the 6 µm feature to “molecular water” and estimates 454 ± 202 µg/g on Iris and 448 ± 209 µg/g on Massalia. `jarmak_etal_2024_psyche_water_hydroxyl`, Abstract, reports Psyche 3 µm band depths from 4.3% to 6%, with hydration mainly attributed to OH and an “upper limit of 39 ppm” for molecular water from the 6 µm region.
- `asteroidcatalog_zero_water_scope_record_2026` records S, Xk and M class ice_fraction=0. The code describes zero as no credited bulk water. The observations establish detections or observational limits at the surface, with no bulk or recoverable inventory. rc-1084 records citation of the body observations alongside the existing credit convention. Extracted data in `extracted_data/r1167_nominally_anhydrous_surface_water.csv`.

## R1177 — Bennu pentlandite counts and sulfide mass basis (2026-12-01)

- **lauretta_2024_bennu_in_the_laboratory** (p. 2475, Fig. 18 on p. 2476): OREX-803079-0 has 635 SEM-EDS classifications. The reported shares are 13.2% Fe-rich material with variable S and Ni, 2.1% identified pyrrhotite and “about 0.3%” pentlandite. These sum to the reported 15.6% Fe,Ni-sulfide group. Pentlandite is about 1.9% of that group by measured count.
- **righter_2026_bennu_ten_aggregate_mineralogy** (Mineral Chemistry, Table 4): in the ten-aggregate study, “Pentlandite is typically present at trace levels.” Pentlandite contains 30.9–35.4 wt% Ni and pyrrhotite contains <1.48 wt% Ni.
- AsteroidCatalog `asteroid_catalog/mineralogy.py` at `1fe830e7b537d1ec99659820dc839255751db1e5` assigns `_SULFIDE_CI` 70% pyrrhotite and 30% pentlandite by modeled mass. The two returned-sample studies warrant a Bennu-specific sensitivity for the nickel-bearing sulfide allocation. A numeric mass replacement requires phase-resolved modal data.

**Verdict.** Open **rc-1094** for the Bennu pentlandite mass assumption. Extracted data in `extracted_data/r1177_bennu_pentlandite_sulfide_basis.csv`.

## R1178 — Bennu sulfide grain chemistry and elemental yields (2026-12-01)

- **righter_2026_bennu_ten_aggregate_mineralogy** (Table 4, “Electron microprobe point analyses of sulfides”): the tabulated nominal grain assays span 0.63–1.48 wt% Ni in pyrrhotite and 29.6–35.5 wt% Ni and 0.86–1.90 wt% Co in pentlandite. The pentlandite extrema differ from the narrative summary quoted in R1177.
- Spacevalue `spacevalue/catalog.py` at `2c3d2143d99afab9ffc6e9b9b29e23af3b6c2bda` models pyrrhotite as Fe and S only and pentlandite as 34.2 wt% Ni with Fe and S. The measured pentlandite Ni interval brackets the model. The assays establish Ni in pyrrhotite and Co in pentlandite for measured Bennu grains.

**Verdict.** Added Bennu point-assay evidence to **rc-988** (pyrrhotite Ni) and **rc-989** (pentlandite Ni and Co). Grain assays constrain feed composition. Recovered output requires mineral abundance and recovery data. Extracted data in `extracted_data/r1178_bennu_sulfide_elemental_yields.csv`.

## R1179 — Bennu niningerite occurrence (2026-12-01)

- **righter_2026_bennu_ten_aggregate_mineralogy** (Figure 3 and Mineral Chemistry): a “discrete grain is located in the phyllosilicate matrix” in OREX-800150-12. The authors identify niningerite and report 20.4–29.7 wt% Mg and 5.3–6.9 wt% Mn in the grains.
- AsteroidCatalog `reference/mineral_phases_detailed.csv` at `1fe830e7b537d1ec99659820dc839255751db1e5` assigns B accessory sulfides 0.035 pyrrhotite and 0.015 pentlandite by body mass fraction. It has no B niningerite row.

**Verdict.** Open **rc-1095** to cite the Bennu occurrence in the B-type composition notes. A modeled mass allocation requires modal abundance. Extracted data in `extracted_data/r1179_bennu_niningerite_occurrence.csv`.

## R1180 — Bennu ilmenite elemental composition (2026-12-01)

- **righter_2026_bennu_ten_aggregate_mineralogy** (Table 3, OREX-803173-0-Ilm1 and Mineral Chemistry): 40.7 wt% FeO, 48.8 wt% TiO2 and 4.97 wt% MnO at a 95.4 wt% analytical total. This was “the only one large enough to analyze by EMPA.” Elemental conversion gives 31.64 wt% Fe, 29.25 wt% Ti and 3.85 wt% Mn on the reported, unnormalized basis.
- Spacevalue `spacevalue/catalog.py` at `2c3d2143d99afab9ffc6e9b9b29e23af3b6c2bda` uses 36.8 wt% Fe and 31.6 wt% Ti from ideal FeTiO3. The single point is a Bennu feed sensitivity. Recoverable yields require a specified process and recovery data.

**Verdict.** Open **rc-1096** for the ilmenite feed basis. Extracted data in `extracted_data/r1180_bennu_ilmenite_elemental_basis.csv`.

## R1181 — Bennu chromite contained chromium and iron (2026-12-01)

- **righter_2026_bennu_ten_aggregate_mineralogy** (Table 3, “Electron microprobe analyses of oxides”): two chromite rows printed as OREX-803165-0-Sp10 pair 45.2 wt% Cr2O3 with 28.7 wt% FeO and 46.8 wt% Cr2O3 with 28.4 wt% FeO. Analytical totals are 97.0 and 96.4 wt%, respectively. On the as-reported basis, conversion gives 30.93–32.02 wt% Cr and 22.08–22.31 wt% Fe. Both rows carry the same identifier.
- Spacevalue `spacevalue/catalog.py` at `2c3d2143d99afab9ffc6e9b9b29e23af3b6c2bda` assigns 46.5 wt% Cr and 25.0 wt% Fe from ideal FeCr2O4. The Bennu spots support a lower contained-element sensitivity. Concentrate grade requires a bulk feed and beneficiation mass balance.

**Verdict.** Open **rc-1097** for the chromite composition basis. Extracted data in `extracted_data/r1181_bennu_chromite_contained_metals.csv`.

## R1182 — Bennu magnetite total-iron reporting basis (2026-12-01)

- **righter_2026_bennu_ten_aggregate_mineralogy** (Table 3 and Mineral Chemistry): the authors describe magnetite as “typically pure Fe3O4” with minor oxides in some grains. Seventeen magnetite analyses report 89.5–92.0 wt% total Fe as FeO and analytical totals of 90.2–93.5 wt%. Converting the nominal FeO equivalents without normalization gives 69.57–71.51 wt% contained Fe. The reported totals count ferric iron on an FeO basis, so simple normalization to those totals would distort the comparison.
- Spacevalue `spacevalue/catalog.py` at `2c3d2143d99afab9ffc6e9b9b29e23af3b6c2bda` uses 72.4 wt% Fe from ideal Fe3O4. The upper reported nominal assay plus its stated 0.9 wt% FeO uncertainty converts to about 72.2 wt% Fe, close to the ideal value. The assay basis and precision support keeping the ideal benchmark and citing measured feed separately.

**Verdict.** Open **rc-1098** for the contained-iron citation and assay basis. Extracted data in `extracted_data/r1182_bennu_magnetite_total_iron_basis.csv`.

## R1183 — Earth chromite value sensitivity to Bennu assays (2026-12-01)

- **spacevalue_earth_chromite_contained_value_fixture_2026** (Earth price rows) fixes chromium at USD 11/kg and iron at USD 0.319/kg. Spacevalue `spacevalue/cargo.py` at `2c3d2143d99afab9ffc6e9b9b29e23af3b6c2bda` describes `_mineral_implied_value` as valuing “refined metal at refined prices” and sums each element's fraction times its price. The ideal chromite coefficients give USD 5.19475/kg phase gross.
- **righter_2026_bennu_ten_aggregate_mineralogy** (Table 3, two printed OREX-803165-0-Sp10 rows): the paired oxide assays give USD 3.47–3.59/kg phase using the same prices and unnormalized contained-element fractions. The spot-based sensitivity is about 31–33% below the ideal proxy. A saleable Earth product valuation requires processed grade, recovery and purchase terms.

**Verdict.** Added the Earth value sensitivity to **rc-1097**. Extracted data in `extracted_data/r1183_bennu_chromite_earth_value_sensitivity.csv`.

## R1199 — Ryugu sulfide assemblage and CI fallback scope (2026-12-01)

- **harrison_etal_2025_ryugu_ci_sulfide_mineralogy** (pp. 506, 510 and 513): returned Ryugu material has predominantly pyrrhotite with minor pentlandite and cubanite. Pentlandite inclusions occur in approximately one-third of pyrrhotite grains in particles C0025-01 and C0103-02. The study reports no modal pyrrhotite-to-pentlandite mass split.
- AsteroidCatalog `asteroid_catalog/mineralogy.py` at `1fe830e7b537d1ec99659820dc839255751db1e5` assigns `_SULFIDE_CI` 70% pyrrhotite and 30% pentlandite by modeled mass. The Ryugu observation supports the qualitative phase ordering but cannot set that modeled mass ratio.

**Verdict.** Added the returned CI-like Ryugu comparator to open **rc-1094**. Its numeric mass replacement remains unresolved.

## R1200 — Bennu phosphate and evaporite phase coverage (2026-12-01)

- **mccoy_etal_2025_bennu_evaporite_brine** (pp. 1072–1077): returned Bennu particles contain Mg,Na phosphate, Na-rich carbonates, sodium sulfate, halite and sylvite, and sodium fluoride. The paper reports occurrence and textures, while its bulk-XRD recap quantifies sulfides, magnetite and carbonates only.
- AsteroidCatalog `reference/mineral_phases_detailed.csv` at `1fe830e7b537d1ec99659820dc839255751db1e5` lists no phosphate, sulfate, chloride or fluoride B-type phase. The returned observations do not provide a representative modal abundance or a recoverable-product yield.

**Verdict.** Open **rc-1105** for B-type detailed-phase coverage. No modeled mass or valuation change is supported.

## R1204 — Spacevalue citation candidates applied (2026-12-03)

At spacevalue branch rc-citations-batch-1 commit 07b8b3bc7534aff5a9d9d075359fe1e04ce2aba0 (0.9.1, data contract 1.23.1), notes, `ref_price_source` labels, comments and CITATIONS.md change; the re-recorded fixtures move only `ref_price_source` (7 rows), `notes` (16 rows) and the stamp, and every price, yield and value column is identical to 1.23.0.

- Nickel-iron trace metals labelled a nominal scenario beside `chabot_zhang_2022_iiiab_trapped_melt_compositions` Table 1 IIIAB medians and `hidaka_shirai_etal_2019_cape_york_trace_elements` Table 2 Cape York Mo (rc-877).
- Olivine 3.32 g/cm3 relabelled a representative Mg-rich olivine beside `lee_2003_olivine_endmember_densities` Table 4; the midpoint wording removed (rc-948).
- Pentlandite's equimolar formula labelled idealised, cobalt not credited, beside `harrison_etal_2025_ryugu_ci_sulfide_mineralogy` Table 2 and `holt_herd_2022_tagish_lake_iron_nickel_sulfides` (rc-989).
- Schreibersite's Fe2NiP labelled a grade scenario beside `henderson_1965_iron_meteorite_nodule_microstructure` and `miler_gosar_2011_javorje_phosphide_microstructure` Table 1 (rc-1021).
- Niningerite, daubreelite and troilite labelled nominal or ideal beside `sikdar_rai_2021_pca91461_niningerite_chemistry` Table 3 (rc-1042, rc-1043, rc-1044).
- Ilmenite, chromite and magnetite labelled ideal formulas beside `righter_2026_bennu_ten_aggregate_mineralogy` Table 3 (rc-1096, rc-1097, rc-1098).

Verdict: rc-877, rc-948, rc-989, rc-1021, rc-1042, rc-1043, rc-1044, rc-1096, rc-1097, rc-1098 closed as applied. Extracted data: none new.

## R1205 — Spacevalue yield and market-scale labels; release source commit re-checked (2026-12-03)

At spacevalue branch rc-citations-batch-1 commit f3019a54343a35930dd750403df1f9a6af686f09 (0.9.1, data contract 1.23.1), notes and comments change; the re-recorded fixtures move only five `notes`, and every price, yield and value column is unchanged.

- Olivine's 0.10 kg Fe/kg called a modelling assumption, not Fo90, beside ideal Fo90's 0.0760 (`prohaska_etal_2022_iupac_olivine_atomic_weights` Table 1) and `nakamura_etal_2014_itokawa_olivine_fayalite` Table 1's Fa28.4 (rc-947).
- The shared pyroxene and orthopyroxene 0.07 called a scenario beside Itokawa's 4.29 and 11.74 wt% Fe (rc-949).
- Carbonates' 0.44 called calcite's end-member CO2 beside dolomite's 0.4773 and `mahlke_etal_2026_ryugu_bennu_carbonate_speciation` p. 5 grain counts (rc-950).
- Pyrrhotite's ideal Fe7S8 called a profile with no nickel beside `harrison_etal_2025_ryugu_ci_sulfide_mineralogy` Table 2, `holt_herd_2022_tagish_lake_iron_nickel_sulfides` and `righter_2026_bennu_ten_aggregate_mineralogy` Table 4 (rc-988).

Verdict: rc-947, rc-949, rc-950, rc-988 closed as applied; values kept. Extracted data: none new.

## R1206 — Spacevalue re-pinned to USGS MCS 2026 (2025e) (2026-12-03)

At spacevalue branch rc-citations-batch-1 commit a2f3f3be4cb32e555cf854b9db331a0359b71838 (0.10.0, data contract 1.24.0; the untagged 0.9.1 of R1204-R1205 is folded into this release), reference prices and world-production ceilings move to `usgs_mineral_commodity_summaries_2026`'s 2025e figures. In the re-recorded fixtures, in-space prices move only for chromium, sulfur and titanium, by their terrestrial change.

- Ceilings: ammonia 1.5e11 -> 1.6e11 kg N (p. 136, rc-528); tungsten 8.1e7 -> 8.5e7 (p. 201, rc-530); titanium sponge 3.2e8 -> 3.7e8 with the Utah footnote (p. 197, rc-531); rhenium 6.2e4 -> 8.1e4, primary (p. 157, rc-532); gallium 7.6e5 -> 9.0e5, primary low-purity (p. 83, rc-533).

Verdict: rc-528, rc-530, rc-531, rc-532, rc-533 closed as applied. Extracted data: none new.

## R1207 — Spacevalue method candidates labelled beside their comparators (2026-12-03)

At spacevalue branch rc-citations-batch-1 commits c9ac62c44ca8f92d3e7a41d045f1ac0e64121a3b and 042414aaae4ae42a795439a9346ff78eb48c2200 (0.10.0, data contract 1.25.0): the ammonia Earth ceiling is converted to NH3 mass; every other change is a comment, note or label that keeps the value as a scenario beside the cited comparator. Re-recorded fixtures move ammonia's Earth `annual_market_kg`, carbonates' date and source, and four notes; no price moves. `cargo.py` changes are comments and a docstring, and its golden replay is unchanged.

- rc-433: comment keeps the taenite/kamacite ratios as judgement beside Gilmour & Herd Table 4's H, L and LL coefficients; no class-specific basis chosen; values kept.
- rc-930: comment and notes say AsteroidCatalog's organics is soluble organic matter and carbon the insoluble macromolecular and graphitic carbon, the kerogen-like sale and 1.0e12 limit scenarios, citing the Bennu papers; values kept.
- rc-994: cargo.py comment says the PGM-enrichment factor scales the override-only PGM minerals above their stoichiometry and is a monetary sensitivity, not an elemental yield, on non-metal phases; code unchanged.
- rc-1045: comment documents Xe kamacite's 2.60-3.17 wt% Ni (Sikdar & Rai) against the IIIAB 6.5% default, an EH grade belonging in a scenario; default kept.

Verdict: rc-433, rc-930, rc-994, rc-1045 closed as applied. Extracted data: none new.

## R1208 — AsteroidCatalog values labelled beside comparators; measured bodies cited (2026-12-03)

At AsteroidCatalog branch rc-round-1 commit 9d8e553db5e305aa5762ad4f7cf8ab21c0408408 (0.15.1, data contract 1.13.0 unchanged): comments, docstrings, CITATIONS.md and CHANGELOG only. With docstrings set aside, `taxonomy.py` and `mineralogy.py` parse to the same syntax trees as main 2ed3cc6, and the reference CSVs re-export byte-identical.

- Labelled scenarios beside the comparators already recorded, values kept: rc-334 (B ice), rc-346 (X-complex silicate fractions), rc-348, rc-351, rc-352 (R, A, O splits), rc-350 (K carbon), rc-353 (T carbon), rc-380 (CM sulfide split), rc-384 (D/Z/P/T carbon split), rc-419 (Sa/Sr/Sv), rc-594 (M/Xk/Xe silicate shares).
- New scenario labels with their sources cited upstream: rc-420 (`wilbur_etal_2022_aubrite_sulfide_modes` Table 2), rc-537 (`lodders_1996_oldhamite_enstatite_achondrites` Table 1, p. 128), rc-987 (`gilmour_herd_beck_2019_tagish_lake_modal_spectral_variation` Tables 1 and 4; `vernazza_etal_2013_tagish_lake_analogue_paucity`), rc-1019 (`vernazza_etal_2016_ch_cgh_cm_spectral_survey`; `sanderson_etal_2026_cm_cgh_meteorite_asteroid_matches` Tables 1–2).
- Surface comparators cited beside the class priors, values kept: rc-1078 (`rivkin_etal_2025_jwst_pallas_hygiea_surface_hydrogen` Table 3), rc-1084 (`arredondo_etal_2024_iris_massalia_molecular_water`; `jarmak_etal_2024_psyche_water_hydroxyl`).
- Partly applied, still open: rc-1008, rc-1046, rc-1047, rc-1073, rc-1075, rc-1083, rc-1094. Each comparator is named in a comment and CITATIONS.md; the sensitivity, option or consumer step each asks for is not built.

Verdict: 17 closed as applied; 7 re-checked and open. Extracted data: none new.

## R1209 — AsteroidCatalog density evidence dated; Bennu phases named in B notes (2026-12-03)

At AsteroidCatalog branch rc-round-1 commit ef161c62881183640503797e34b31e4013e1bb43 (0.16.0, data contract 1.14.0), B's `notes` (every B row's `comp_notes`) name what Bennu's returned samples hold and the model does not.

- rc-1095: `righter_2026_bennu_ten_aggregate_mineralogy`'s niningerite is named as unmodelled with no modal abundance, and the detailed pyrrhotite and pentlandite are called a mass allocation, not a Bennu mode.
- rc-1105: `mccoy_etal_2025_bennu_evaporite_brine`'s Mg-Na phosphate, Na carbonates, Na sulfate, halite, sylvite and Na fluoride are named as unmodelled, with no mass and no Na, P, S, Cl or F yield.

Verdict: rc-1095, rc-1105 closed as applied. Extracted data: none new.
