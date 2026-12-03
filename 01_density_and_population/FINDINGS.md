# Domain 1 Findings — density by spectral type, PGM factors, population statistics

Backings: per-spectral-type density and PGM factors in AsteroidCatalog `reference/taxonomy_composition.csv` (`TAXONOMY_COMPOSITION`, loaded by economicspace `catalog.py`); diameter, albedo and taxonomy inputs; ranking quality of the whole pipeline.

## R1 - First sources (2026-09-17)

### carry2012 [T1] — Carry (2012), "Density of asteroids", PSS 73:98-118

Review of mass and volume for 287 small bodies, with bulk density and macroporosity per body averaged by Bus-DeMeo class in three precision tiers (Table 3; `extracted_data/carry2012_density_by_type.csv`). Hosted until 2026-09-26, then un-hosted (arXiv default licence). Round-1 comparison with `TAXONOMY_COMPOSITION` (g/cm3; see the 2026-09-26 correction below):

| type | carry2012 best tier | pipeline value | verdict |
|---|---|---|---|
| S | 2.70–2.72 (N=144) | 2.70 | agree |
| C | 1.41 (n50) / 1.25 (n20); no-restriction 1.57±1.38 | 1.50 | agree within scatter |
| B | ~2.19–2.38 (N=4) or a stray row 1.33 | 1.30 | possible discrepancy (tiny N) |
| Ch | 1.70–1.96 | 1.50 | mild (ours lower), N=18 |
| Cb | 1.43–1.88 | 1.40 | agree at n50 |
| K | 3.54 (n50 and n20); no-restriction 4.25±2.03 | 2.50 | ours ~1 low |
| L | 3.22–3.24 | 2.80 | ours ~0.4 low |
| Xk | 3.79–4.22 | 3.60 | agree at the lower tier |
| Xe | 2.60–2.91 | 3.80 | ours ~0.9 high |
| Xc | 4.63–4.96 | 2.50 | ours ~2 low (N=3) |
| A | 3.73 (one body) | 3.20 | mild |
| Q | 1.9–2.2 | 3.00 | possible discrepancy |
| D | unmeasured | 1.20 | no anchor |

Dwarf planets have little macroporosity; bodies under 400 km can carry large voids, and C/S density rises with diameter, so one constant per type is an approximation that worsens for small bodies.

### simda2024 [T3] — Kretlow, SiMDA (open service)

428 bodies with bulk density and class (live CSV, 2026-09-17; derived statistics committed):

| type | N | SiMDA mean | median | pipeline | verdict (median) |
|---|---|---|---|---|---|
| S | 53 | 3.46 | 2.87 | 2.70 | agree (+0.17) |
| Ch | 47 | 1.98 | 1.68 | 1.50 | mild high |
| C | 33 | 1.83 | 1.63 | 1.50 | mild high |
| B | 10 | 1.97 | 2.10 | 1.30 | ours ~0.8 low |
| Xk | 13 | 4.60 | 3.93 | 3.60 | +0.33 |
| L | 4 | 4.60 | 4.95 | 2.80 | ours ~1 low (N=4) |
| Xe | 4 | 3.56 | 3.89 | 3.80 | agree; contradicts carry2012 |
| K | 2 | 3.16 | 3.48 | 2.50 | supports carry2012 |
| D | 3 | 1.41 | 1.27 | 1.20 | agree; first D anchor |
| V | 3 | 2.82 | 3.41 | 2.90 | mild high |

The table tracks medians for S/X/Cgh/D (±0.2) but sits ~0.7-1 g/cm3 low for B, L and K.

`extracted_data/simda2024_density_by_class.csv`.

### Other Round-1 sources

- **dziadura2023** [T1] (A&A 680, A77; CC BY): Yarkovsky drift with Gaia DR3 for NEAs; read in R73.
- **lodders_palme2009** [T2] (72nd MetSoc abstract; un-hosted 2026-09-26): CI bulk-rock ppm Ru 0.686, Rh 0.139, Pd 0.558, Ag 0.201, Os 0.493, Ir 0.469, Pt 0.947, Au 0.146; PGM total ≈3.29 ppm. Divided by a metal fraction of ~0.09-0.15 it gives ~22-37 ppm in metal, the chain behind `catalog.py`'s "~37 ppm total PGM+Au in nickel-iron alloy". Per-type enrichment factors remain uncited here (see d02). `extracted_data/lodders_palme2009_ci_pgm.csv`.
- **epsc2022_context** [T2] (EPSC-2022): read in R73.

## R3 - harris_dabramo_2021 [T1] (2026-09-18)

Harris & D'Abramo, Icarus 2021: the corrected NEA population estimate (the 2015 numbers suffered from MPC rounding of H to 0.1 mag), discoveries through 2020-08-03, to pair with `catalog_date`. Paywall-blocked; abstract only.

## R5 - adam_2017 [T1] (2026-09-18)

40 bulk densities from ADAM shape models (A&A, 10.1051/0004-6361/201629956), a second per-body sample and a possible D-type anchor. Read in R71.

## R11 - wilkinson_robinson_2000 (2026-09-18)

Ordinary chondrites: H 3.44±0.19, L 3.40±0.15, LL 3.29±0.17 g/cm3 (82 samples, ~1%); the gap to the asteroid-scale S median 2.70 is macro-porosity. Read in R73. Also in d02's Round 11 block.

## R12 - Psyche density (M row) (2026-09-18)

- **siltala_granvik_2021** [T1, hosted]: Psyche 3.88±0.25 g/cm3, ruling out an exposed iron core; the measurement the M row (3.90, metal 0.50) cites.
- **farnocchia_2024** [T1, open_not_pulled]: GM 1.601±0.017 km^3/s^2 from close-approach astrometry; 4.17±0.15 g/cm3. The M row sits at the low end.

## R38 - kretlow_2022_rosa_mass_density [T1, hosted, CC BY] (2026-09-21)

(223) Rosa, a Tholen P-type, D = 83±8 km: M = (3.62±1.25)×10^17 kg from three encounters, rho = 1.2 ± 0.5 g/cm3, "consistent with typical densities for Tholen taxonomy P-type asteroids" (~1.3). SiMDA has no P bodies; catalog.py's P = 1.80 is the older estimate Kretlow says "did not match very well" (rc-007).

## R40 - chesley_2014_bennu_orbit_bulk_density [T1] (2026-09-22)

Icarus 235:5-22: Yarkovsky da/dt = (-19.0±0.1)e-4 au/Myr (284 ± 1.5 m/yr); rho = 1260 ± 70 kg/m^3, M = (7.8±0.9)e10 kg, GM = 5.2±0.6 m^3/s^2 (Table 7, p56). environments.csv's Bennu (7.329e10 kg, r 244.5 m; ~1197 kg/m^3) sits at -0.8 sigma. Un-hosted 2026-09-26. `extracted_data/r40_bennu_mass_density_key_numbers.csv`.

## R41 - The AsteroidCatalog data backbone registered (2026-09-22)

- **berthier_2023_ssodnet** [T1, arXiv hosted]: ssoBFT parquet 1,563,708 rows × 266 columns (855.8 MB, hash-recorded). Eros mass exact (6.687e15 kg); Ryugu +0.44σ, Didymos −0.12σ; Ceres radius +0.01%; Bennu 0.02%. Eros's +14% "density gap" is a radius convention (r=8420 m vs equivalent-sphere D 17.6 km).
- **mainzer_2019_neowise_v2** [T3, bundle hosted]: TAP 183,412 rows vs the release's 183,419; Bennu, Ryugu, Eros, Didymos and Ceres are absent (better radar or spacecraft values exist).
- **jpl_sbdb_small_body_database** [T3]: 1,566,680 asteroids; Ceres D 939.4 km, pV 0.090, H 3.34 (radius 469700 vs 469730 m).
- **fowler_chillemi_1992_iras_mps_diameter_formula** [T2, hosted chapter]: D_km = 1329/sqrt(pV)*10^(-H/5); over 149,277 ssoBFT bodies the implied C is 1328.4 / 1329.0 / 1329.6 (p05/p50/p95). Read directly from the page image in R70: 10^3.1236 = 1329.2.
- **demeo_2009_bus_taxonomy_near_ir** [T1, open_not_pulled]: the class system behind both density anchors.

`extracted_data/r41_stage1_backbone_key_numbers.csv`.

## R42 - MP3C, MPC links, Bus-DeMeo bundle (2026-09-23)

- **mp3c_minor_planet_physical_properties_catalogue** [T3]: v3.2.0-beta.1 (2024-02-13); 1,335,502 best rows, 6,086,962 aliases; Eros D 15.77 km, pV 0.385, M = 6.69e15 kg (+0.04%), Bennu D 0.492 km. Numbered bodies key through packed MPC aliases (`mp3c_main.name`, priority 3).
- **mpc_mpcorb_extended_designation_links** [T3]: 182 MB gzip, structure as AsteroidCatalog's `identity.py` expects.
- **bus_demeo_2020_pds_taxonomy_bundle** [T3, hosted as `full_texts/bus_demeo_2020_pds_bundle.zip`]: 371 classified bodies (S=144; L 22, Xk 18, V 17, Ch/D/K/Cgh ~10-16, T 4); 24 of 31 named types covered (none for Sk, Sl or Tholen-only M/E/P/F/G). `extracted_data/r42_bus_demeo_class_distribution.csv`.

SBDB per-object queries work at `ssd-api.jpl.nasa.gov/sbdb.api?sstr=<name>` (R41's 400s were the bulk endpoint).

## Maintenance (2026-09-26) - carry2012 Table 3 re-read

- Un-hosted: carry2012, chesley_2014_bennu_orbit_bulk_density (arXiv default licence), lodders_palme2009 (no licence); numbers extracted first.
- carry2012 Table 3 by word coordinates: C's 20% tier 1.33 ± 0.58 (not 1.25), Cb 1.25 ± 0.21, Ch 1.41 ± 0.29; Q has no density at any tier (the 2.23/1.93 were R = 2.23 ± 1.02, N=1, and V = 1.93 ± 1.07, 3 bodies); K's 3.54 ± 0.21 is one body. The B "stray 1.33" is C's; the Q discrepancy has no basis (**rc-006 withdrawn**); the K case rests on one body (rc-001 corrected). C still agrees.
- carry2012 is PSS 73:98-118, DOI 10.1016/j.pss.2012.03.009 (the registry DOI and heading were wrong).
- simda2024 re-classed open_service. Backfill rows in `extracted_data/backfill_2026-09-26_key_numbers.csv`.

## R70 - Full extraction (2026-09-27)

`r70_berthier_2023_ssodnet.csv` (16), `r70_berthier_2023_ssodnet_table_c8_class_complex.csv` (19), `r70_bus_demeo_2020_pds_taxonomy_bundle_per_body_classes.csv` (371), `r70_fowler_chillemi_1992_iras_mps_diameter_formula.csv` (13), `r70_kretlow_2022_rosa_mass_density.csv` (10), `r70_mainzer_2019_neowise_v2.csv` (14), `r70_siltala_granvik_2021.csv` (13). NEOWISE v2 NEO pV median 0.135 (p25-p75 0.046-0.252; n = 1,509); 41.7% below 0.1, 18.4% above 0.3; beaming median 1.40.

## R71 - The un-hosted PDFs and owner copies (2026-09-27)

Files: `r71_adam_2017_key_numbers.csv` (20), `r71_adam_2017_table2_spin_states.csv` (50), `r71_adam_2017_table4_adam_volume_density.csv` (50), `r71_adam_2017_table6_literature_densities.csv` (11), `r71_carry2012_key_numbers.csv` (40), `r71_carry2012_table1_per_body_mass_diameter_density.csv` (287), `r71_carry2012_table2_meteorite_bulk_density.csv` (19), `r71_carry2012_tableA1_mass_estimates.csv` (981), `r71_carry2012_tableB1_diameter_estimates.csv` (1454), `r71_carry2012_tableC1_indirect_density_estimates.csv` (33), `r71_chesley_2014_bennu_orbit_physical_key_numbers.csv` (30), `r71_chesley_2014_table6_asteroid_perturber_gm.csv` (25), `r71_chesley_2014_table8_earth_close_approaches.csv` (11), `r71_lodders_palme2009_table1_ci_and_solar_system_abundances.csv` (83). R72 checked carry2012 Table 1 row by row (seven rows print the mass at the error's exponent) and recomputed adam_2017's 41 densities (all agree).

## R72 - Remaining tables; densities against AsteroidCatalog (2026-09-27)

`r72_chesley_2014_table10_impact_resonances.csv` (8), `r72_chesley_2014_table11_formal_uncertainties.csv` (8), `r72_chesley_2014_table5_model_variations.csv` (35), `r72_chesley_2014_table9_keyholes_2135.csv` (78), `r72_chesley_2014_tables1_2_radar_astrometry.csv` (32). The 78 keyholes sum to 3.68 x 10^-4 (paper: 3.7 x 10^-4) and 8 exceed 10^-5, matching Table 10.

adam_2017 vs AsteroidCatalog: C median 1.60 (1.5), S 2.70 (2.7), Psyche/Kalliope 3.7 (3.9) agree. **(87) Sylvia, Tholen P, 1.39 +/- 0.08** added to rc-007 (P 1.8). (89) Julia 4.5 +/- 1.3 leans with rc-001; Pallas 2.72 +/- 0.17 is the large-B case rc-003 was declined over; Ch (adam ~1.9, SiMDA 1.98, carry2012 1.41 +/- 0.29) brackets 1.5.

## R73 - Blocked downloads read (2026-09-27)

- **dziadura2023** (publisher PDF from Univ. Alicante; CC BY): `r73_dziadura2023_tableA1_yarkovsky_densities.csv` (57 = 49 accepted + 8 marginal NEAs), `r73_dziadura2023_table2_observation_data.csv` (57; N_total = N_MPC + N_radar + N_Gaia on every row; 20 PHAs, 3 binaries), `r73_dziadura2023_tableA1_reference_key.csv`, `r73_dziadura2023_key_numbers.csv`. Kept as printed: Table 1's 154 094 vs 54 094 in the text; four rows print da/dt equal to their diameter; five print no density; (4769) Castalia negative; (88710) 2249.96 vs 2032 kg/m3. Yarkovsky S-type NEAs median 1.37 g/cm3 (N = 23, 0.73-3.70) vs S 2.7, Q median 1.47 (N = 9) vs Q 3.0; errors 30-60%, so **rc-045** and **rc-046** ask only for a small-NEA caveat. The backfill's 446 / 93 / 54,094 are fitted orbits; detections are 49 NEAs.
- **wilkinson_robinson_2000** (ADS scan): `r73_wilkinson_robinson_2000_tables2_3_sample_bulk_densities.csv` (82), `r73_wilkinson_robinson_2000_table4_group_comparison.csv`, `r73_wilkinson_robinson_2000_table1_standards.csv`, `r73_wilkinson_robinson_2000_table5_shock_stages.csv`, `r73_wilkinson_robinson_2000_table6_asteroid_densities.csv`, `r73_wilkinson_robinson_2000_appendix1_bulk_geochemistry.csv` (44), `r73_wilkinson_robinson_2000_key_numbers.csv`. Group means recompute (H 3.44 +/- 0.19, n = 42; L 3.40 +/- 0.15, n = 30; LL 3.29 +/- 0.17, n = 9); 40 of 42 appendix rows satisfy Fe(T) = Fe(M) + 0.7773 FeO + 0.6353 FeS (Conquista, Macau off ~4.2 wt%); 39 meteorites listed vs 40 in the text. The citation is M&PS 35:1203-1213. Eros has 21-33% porosity (OC 3.40 vs 2.67 +/- 0.03); S 2.7 vs LL/L 3.29/3.40 implies ~20%.
- **epsc2022_context** (CC BY): chondritic Ru/Ir 1.51 +/- 0.05; no absolute PGE concentrations. `r73_epsc2022_context_key_numbers.csv`.

## R74 - Upstream citations registered (+22)

All `registered_not_pulled`, each tied to an AsteroidCatalog or taxonomy cell: `pravec_harris_2007_binary_angular_momentum` and `campins_1985_absolute_calibration_1_5um` (the 1329 km constant); `mainzer_2011_neowise_thermal_model_calibration` and `pravec_2012_absolute_magnitudes_wise_albedos` (merge tolerances, H offset); `buratti_2004_ds1_borrelly_photometry` (albedo floor); `ferrais_2022_kalliope_tiny_mercury` (density ceiling, Kalliope); `consolmagno_2008_meteorite_density_porosity`, `macke_2011_carbonaceous_chondrite_density_porosity` (carbonaceous ceiling); `macke_2010_enstatite_chondrite_density_porosity` (Xe density); `patzold_2016_67p_homogeneous_nucleus_gravity`, `thomas_2013_tempel1_nucleus_two_flybys` (density floor); `lauretta_2019_bennu_unexpected_surface` (B density, Bennu row); `fujiwara_2006_itokawa_rubble_pile` (Sq note); `pravec_harris_2000_fast_slow_rotation`, `holsapple_2007_spin_limits` (spin barrier); `emery_2011_trojan_nir_two_groups` (Trojan default D); `gil_hutton_brunini_2008_hilda_sdss_colors` (Hilda default); `mahlke_2022_asteroid_taxonomy_spectra_albedo` (Z row); `tholen_1984_asteroid_taxonomy_dissertation` (Tholen rows).

## R113 - Taxonomy and albedo lineage (2026-10-04; +9)

AsteroidCatalog@6a2cfbc takes class from JPL `spec_B`, then `spec_T`, then SsODNet; diameter from H and albedo (measured, else `ALBEDO_BY_SPECTRAL_TYPE`, then `ALBEDO_BY_SEMI_MAJOR_AXIS_AU`, `_NEO`, fallback). Three list entries had wrong metadata (A&A 665:A26 is the registered Mahlke 2022; A&A 580:A98 is Carvano & Davalos; the Icarus PII is Mahlke, Carry & Denneau 2021).

| id | access | what it supplies |
|---|---|---|
| `bus_binzel_2002_smass2_feature_based_taxonomy` | registered | the SMASSII classes JPL serves as `spec_B` |
| `popescu_2018_movis_nir_taxonomy` | read (arXiv) | 18,265 MOVIS asteroids (6,496 final); source of the `Ad`, `Bk`, `Cgx`, `Ds`, `Kl`, `Xt` keys; WISE albedo peaks S 0.26 +/- 0.10, V 0.352 +/- 0.121, D 0.08 +/- 0.03 |
| `tinaut_ruano_2026_gaia_dr3_taxonomy` | hosted (CC BY) | 14,042 asteroids in 13 classes from Gaia DR3 (of 60,518); near-UV separates B and F |
| `masiero_2021_albedo_uncertainties_thermal_modeling` | read (arXiv) | 0.3 mag in H with 10% IR diameter gives 32-36% albedo error; ~1 mag gives ~70% albedo and ~42% diameter error (p5) |
| `myhrvold_2022_four_band_wise_asteroids` | read (arXiv) | 4,420 asteroids from 82,548 WISE observations; median diameter error 9.3% (max 37.7%) vs 24 occultations |
| `masiero_2021_neowise_reactivation_years_6_7` | read (arXiv) | 199 NEOs + 5,851 MBAs (year 6), 175 + 5,861 (year 7); ~30% NEO diameter uncertainty |
| `murray_2023_neural_network_main_belt_albedos` | read (arXiv) | ~37% lower error than a mean albedo; 585,174 main-belt predictions |
| `wang_2026_nea_albedo_from_orbital_elements` | abstract | NEA albedo by source region |
| `mahlke_carry_denneau_2021_atlas_phase_curves` | abstract (read R120) | H, G1, G2 for 94,777 asteroids from ATLAS |

Catalog medians agree with Popescu's peaks (S 0.2340, V 0.3355, D 0.0820). `extracted_data/r113_taxonomy_albedo_key_numbers.csv`. No candidate.

## R114 - PDS density and taxonomy tables (2026-10-04)

`britt_2002_pds_asteroid_densities` (23 bodies; Psyche 2.00 +/- 0.60, Kalliope 2.50 +/- 0.30 g/cm3), `neese_2010_pds_asteroid_taxonomy_v3_0` (1,198 bodies; 985 with a Tholen class: S 338, C 139, X 52, M 38, D 35, P 33, F 28, XC 23), `pentikainen_2026_gaia_dr3_asteroid_characterization` (abstract; a second Gaia DR3 class source). LCDB V3.0 is the registered `warner_harris_pravec_2009_asteroid_lightcurve_database` (d12). `extracted_data/r114_gr_links_key_numbers.csv`.

## R115 - Xe note vs Carry Table 2 (rc-077)

The Xe note's 3.55 g/cm3 enstatite-chondrite bulk density vs Carry Table 2 EH 3.47 +/- 0.21, EL 3.46 +/- 0.32 (mean 3.465, 2.4% apart); Xe cell (2.90) unaffected. `extracted_data/r115_xe_enstatite_bulk_density_check.csv`.

## R118 - Mahlke 2022 hosted (2026-10-05)

- **mahlke_2022_asteroid_taxonomy_spectra_albedo** (CC BY, arXiv 2203.11229 hosted): D-types have "featureless and strongly red-sloped spectrum"; Z-types a "diffuse cluster of feature-less, extremely red objects"; "23 asteroids (1.1 %) are classified as Z-types". No carbon abundance (context for rc-075).

`extracted_data/r118_d01_queue_pull_key_numbers.csv`.

## R120 / R121 / R125 - Queue reads (2026-10-05/06)

- `thomas_2013_tempel1_nucleus_two_flybys` hosted (NTRS; Icarus 222:453-466): second comet density for the floor; density not yet extracted.
- `mahlke_carry_denneau_2021_atlas_phase_curves` read (94,777 asteroids, 127,012 phase curves), not hostable.
- `lauretta_2019_bennu_unexpected_surface` read (KU Leuven copy): "a density of 1190 ± 13 kg/m3"; ~50% macroporosity, "a microgravity aggregate".
- `emery_2011_trojan_nir_two_groups` and `mainzer_2011_neowise_thermal_model_calibration` (50 radar or in-situ objects calibrate NEATM) read from arXiv, not hostable.

## R155 - D-from-H constant and H tolerance confirmed (2026-10-12)

- `campins_1985_absolute_calibration_1_5um` (ADS): Sun V -26.768 +/- 0.02 (synthetic), -26.75 +/- 0.03 (measured), combined 26.762 +/- 0.017 (minus sign missing in print); inverse-variance mean -26.7625 +/- 0.0166.
- `pravec_harris_2007_binary_angular_momentum`: K = 2 AU x 10^(Vsun/5) = 1329 +/- 10 km (~1% systematic); 1329.09 km with the IAU 2012 AU. AsteroidCatalog@86cfc54's V_SUN -26.762 and 1329 match exactly.
- `pravec_2012_absolute_magnitudes_wise_albedos` (preprint): catalog H bias under 0.1 mag for large bodies and -0.4 to -0.5 near H = 14, as merge.py (0.30 mag) and physics.py (0.75 mag) quote; revised WISE albedos 0.057 (C/G/B/F/P/D), 0.197 (S/A/L).
- `gil_hutton_brunini_2008_hilda_sdss_colors`: 122 Hildas: D 51, X (P) 49, C 19; small Hildas split evenly D/P; consistent with the catalog's default (Elsevier copy, not hostable).

`extracted_data/r155_queue_open_copies_key_numbers.csv`.

## R165 - Candidate (2026-10-14)

rc-140 (method): build the PGM table taxonomy.py proposes: CI 3.29 ppm / metal fraction gives 54.8 ppm for S-complex and Q (factor 1.48 vs 37 ppm), 41.1 for K (1.11), 65.8 for L (1.78). Text in `revision_candidates_closed.csv`.

Extracted data: `02_composition_value/extracted_data/r165_pgm_metal_normalised_factors.csv`.

## R175 - Tholen dissertation read (2026-10-16)

`tholen_1984_asteroid_taxonomy_dissertation` read live (UA DSpace REST; 168 pp; author copyright, not hosted): the original source behind the Tholen-class citation.

## R195 - AsteroidCatalog README contract verified against data-2026-09-29c (2026-10-19)

Evidence-only sweep; no new sources, no RC opened from it. Every quantitative claim in the
AsteroidCatalog README (the user-facing data contract since commit 84e026e) was re-measured on the
pinned release and reproduces exactly:

- Row count 1,568,882 matches the README opening figure for `data-2026-09-29c`.
- Psyche diameter spread claim ("spreads 30% across the four sources"): published `diameter_spread` = 0.298613 on -29c, provider SsODNet, n_sources=4.
- X-complex split medians (README L389-390, CHANGELOG L188): reproduced with upstream's OWN selection from `tools/density_evidence.py` (`spectral_type_source` in source/tholen, mass_measured AND density_measured flags, relative mass sigma in (0, 0.20], a < 5.5 AU), grouping by label group per README L393: dark band p_V < 0.10 N=15 median 1.4359; moderate band 0.10-0.30 N=17 median 3.4496 - documented as 1.44 (N=15) and 3.45 (N=17).
- JPL Tholen label reproduction ("80 of the 83 bodies it types E, M or P that carry an albedo"): exact on -29c - base N=83, in-bin 80; misses are Tokio (M at p_V 0.0694), Penelope (M at 0.0400), Larissa (P at 0.1690).
- Densest of the masses known to 5% ("77 ... Kalliope (4.18) and Psyche (4.14)", claim build `data-2026-09-26`): -29c count is also exactly 77, top two Kalliope 4.1753 / Psyche 4.1426; next Lydia 3.538.
- README example dicts match live tables at HEAD: `TAXONOMY_COMPOSITION["M"]` (group X-complex, density_est_gcm3 3.9, metal_fraction 0.5); S-type `comp_phases` all eight entries exact; S-type `comp_phases_detailed` documented entries exact (kamacite 0.033 / taenite 0.0228 / tetrataenite 0.0042 / merrillite 0.004 / chlorapatite 0.002).

Note for future rounds: the release identity `estimated_mass_kg = density_gcm3 x pi/6 x diameter_km^3`
holds for Eros BY CONSTRUCTION (density is computed from that mass-diameter pair), so rc-174 remains a
diameter-convention claim, not an arithmetic gate violation - README section 5 is accurate as written.

This surface (README prose claims vs release) is now covered; do not re-sweep unless the README or the pinned release changes.

## R199 - pinned-catalog release registered; economicspace README provenance contradiction (rc-176) (2026-10-19)

R198's new completeness rule (grep bare NTRS accession tokens, not only URLs/DOIs) was run across all three upstream repos: 420 files scanned for NTRS accessions, AIAA paper numbers, NASA report designators, GAO and OIG ids - **zero unregistered tokens**; the johnson deck was the last invisible citation. That seam is closed; recorded here so no round repeats the sweep unless upstream drifts. (Tooling note: economicspace/asteroid_pipeline holds multi-GB generated catalogs - 2.2 GB asteroid_catalog.csv, ~10-15 MB transportation summaries across backup snapshots - any repo-wide scan must size-gate before opening files.)

Following the provenance trail into that catalog's own documentation found a live contradiction inside economicspace README.md about its pinned artifact: L491 says Stage 1 downloads "~310 MB gzip [that] decompresses to a ~2.2 GB CSV (the data-2026-09-29c release: 1,568,882 bodies, 102 columns)", and every element of that sentence verifies live this round - the installed file is exactly 2,201,796,047 B; wc gives header + 1,568,882 rows; the header carries 102 columns including comp_phases/comp_phases_detailed; catalog_manifest.json names release_tag data-2026-09-29c with pipeline_version 1.8.1 (the "data contract 1.8.1" of L166); the gzip asset is 325,443,405 B = exactly 310.4 MiB under binary units. But **L999's Output tree still describes that same file as "(~1.2 GB, the pinned release)"** - wrong under either unit convention (decimal ~2.2 / binary ~2.05 GiB), and git log -S shows both this line and a sibling in verify_stage1.py's check_bytes docstring ("a few seconds for ~1.2 GB") were born together in commit 069233c (2026-09-23, Stage-1 pinned-install PR #110) when an earlier build was pinned - and survived the repo's own repin sweep: versions.md records "the pinned release unpacks to 2.2 GB, and code, CI and docs still said 862 MB, 868 MB, 0.9 GB or 1.2 GB in the present tense. Each now says what it means without a figure" (whitespace-normalized count==1). A third survivor sits in SPARK_SETUP.md's budget table: asteroid_catalog.csv | Stage 1 | **823 MB**, born 2026-09-03, with no release named although versions.md claims that table does. Opened as rc-176 [wording] - one fix pass over three sites; proposed either stating ~2.2 GB or dropping the figures per their own stated convention.

**False-flag trap closed:** economicspace README L1209 "In data-2026-09-29c, 149,718 of 1,568,882 bodies have a measured diameter" looks like it transplanted AsteroidCatalog README's figure ("(149,718 of 1,568,641 in data-2026-09-27)") onto the new denominator - but counting `diameter_source == "measured"` (the canonical flag per AC tools/audit_catalog.py) on the release parquet gives **exactly 149,718 of 1,568,882**. The numerator is genuinely unchanged between builds (+241 bodies added in two days carried no new measured diameters); both documents are correct for their stamped releases. Recorded so a future round does not flag L1209 as stale.

Registered the release itself: `asteroidcatalog_release_data_2026_09_29c` [T3 open_service] with r199_catalog_release_key_numbers.csv (7 rows). Registry completeness under all token classes now confirmed against upstream at economicspace@d77f1ce.

## R200 - pinned-release artifact integrity proven end-to-end; measured-diameter fact now triple-corroborated (2026-10-19)

The release manifest for `data-2026-09-29c` (manifest.json, 3,599 B, gh release download this round) declares sha256 + byte counts for every asset. Verified against the artifacts actually in use:

| artifact | declared sha256 (prefix) | verified where | result |
|---|---|---|---|
| catalog_csv (decompressed, 2,201,796,047 B) | e3cd21d6645211e3…f1245 | economicspace/asteroid_pipeline/asteroid_catalog.csv (installed working copy; full-file sha256sum this round) | EXACT MATCH |
| asteroid_catalog.parquet (216,789,479 B) | 227b5e06a8a9a01f…354f3f7 | scratch copy used for the R199 measured-diameter count | EXACT MATCH |
| taxonomy.json (37,811 B) | 931767a3fe9c3d57…e275bd | economicspace/asteroid_pipeline/catalog_taxonomy.json (installed copy) | EXACT MATCH |
| rejected_entries.csv (327 B) | 417b1953fbf16f80…0350b0 | same directory | EXACT MATCH |

The installed CSV header also equals the manifest's `columns` list order-exactly (102 columns). Consequences for future rounds:

1. **Installed-copy facts are settled unless the pin moves.** Any claim about what economicspace reads can be checked against this one hash; no need to re-wc or re-parse unless `catalog.catalog_release` changes (README L591 says a repin must record in versions.md - watch that).
2. **R199's measured-diameter reconciliation is now triple-corroborated**: the release manifest itself declares `"measured_diameters": 149718`, agreeing with both economicspace README L1209 and my flag-based count on the (now hash-authenticated) parquet. The do-not-re-flag ruling stands on three independent records.
3. Manifest `sources` provenance counts - JPL SBDB 1,568,882 / SsODNet 1,563,656 / NEOWISE 143,015 / MP3C 1,335,051 - are in-catalog sourcing tallies, not source-table sizes; no tension with R41-era registrations (ssoBFT parquet 1,563,708 rows and NEOWISE V2.0 bundle 183,419 are different tables/views).

No RC opened: every declared value matched reality exactly - the pinned artifact chain is clean from release metadata through to the working files behind every committed pipeline number. rc-176 (the "~1.2 GB" survivors) remains open and untouched; its subject file is now identified to exact hash, strengthening rather than altering that candidate.

## R201 - release-history manifest sweep across all eight AsteroidCatalog builds; stamped doc claims verified against their own builds (2026-10-19)

Every published AsteroidCatalog release carries its own manifest.json declaring rows / measured_diameters / sources counts / contract version. Pulled all seven older ones (R200 covered 29c) and cross-checked every stamped figure in README/CHANGELOG against the build it names:

| release | rows | measured_diameters | contract | pkg | SsODNet | cols |
|---|---|---|---|---|---|---|
| data-2026-09-23 | 1,566,618 | **149,740** | 1.3.0 | 0.3.0 | 1,563,644 | 95 |
| data-2026-09-25 | 1,567,469 | 149,718 | 1.4.0 | 0.4.0 | 1,563,656 | 99 |
| data-2026-09-26 | 1,567,657 | 149,718 | 1.4.1 | 0.6.0 | 1,563,656 | 99 |
| data-2026-09-26b | 1,567,859 | 149,718 | 1.5.0 | 0.7.0 | 1,563,656 | 99 |
| data-2026-09-27 | 1,568,641 | 149,718 | 1.6.0 | 0.8.0 | 1,563,656 | 100 |
| data-2026-09-29 | 1,568,748 | 149,718 | 1.7.0 | 0.9.0 | 1,563,656 | 101 |
| data-2026-09-29b | 1,568,882 | 149,718 | 1.8.0 | 0.10.0 | 1,563,656 | 102 |
| data-2026-09-29c (R200) | 1,568,882 | 149,718 | 1.8.1 | 0.10.1 | 1,563,656 | 102 |

Doc claims verified against their own builds: README L143-144 "(149,718 of 1,568,641 in data-2026-09-27)" matches the -27 manifest exactly; CHANGELOG "Built from d30a34f: 1,568,882 bodies" for -29b matches its rows; "SsODNet ~1.56 M (1,563,656 bodies of data-2026-09-26)" matches the -26 manifest sources field. **Zero mismatches across every stamped count.**

Parquet-level verification: CHANGELOG claims-correction table says "in data-2026-09-26, 77 masses are known to 5% and the densest are Kalliope 4.18 and Psyche 4.14". Computed on that release's own parquet (downloaded this round): exactly **77** bodies have estimated_mass_sigma_kg/estimated_mass_kg in (0, 0.05], top densities Kalliope 4.175310 and Psyche 4.142608 - the stated 4.18/4.14 are those values rounded up to two decimals; third is 110 Lydia at 3.538, consistent with the same table row's correction about Lydia. Claim verified true for its named build.

Methodology fact recorded: "masses known to X%" in AC docs = mass-only relative-sigma selection (sigma/mass in (0, 0.05]), NOT tools/density_evidence.py measured_bodies() - applying the flagged density-evidence filter at 5% gives 45 bodies on the same build. Future rounds: do not apply measured_bodies() to this statistic.

Refinement of R199's flat-numerator story: measured_diameters was **149,740 in data-2026-09-23** and 149,718 from -25 onward (one correction event between builds; docs never cite a count for -23 so no conflict). The +241-bodies claim (09-27 to 29c) stands unchanged.

No RC opened: the release-history record is internally consistent with its own metadata at every point checked, from manifest counts down to per-body densities on an archived build.

## R202 - cross-build CHANGELOG claims verified against published parquets; asset integrity extended to two more releases (2026-10-19)

Continuing the release-history seam from R201: the data-2026-09-25 -> data-2026-09-26 diff paragraph in AsteroidCatalog's CHANGELOG makes several claims that say "(checked against the published parquet)" - this round re-ran those checks independently on fresh downloads of both builds.

Claims verified exactly:
- "188 bodies JPL added, none gone": set difference = +188 / 0 removed; all 188 new rows cite JPL in their sources field.
- "19 H-derived diameters and masses moved because JPL revised those bodies' H and orbit": exactly **19** common bodies have a material diameter change (relative > 1e-6) and the same 19 for mass; `absolute_magnitude_h` differs on exactly those 19 rows - the movers are provisional-designation bodies like 2026 SZ7 (largest shift +2.68%), consistent with fresh JPL H revisions.
- "no body's class, albedo, density, source list or diameter source changed": spectral_type, spectral_type_tholen, measured albedo, sources and diameter_source all show zero changes; `albedo_assumed_for_diameter` zero changes; the 12 rows whose density_gcm3 differs in exact string form are all within rebuild float noise (old == new at display precision).
- "no row of data-2026-09-25 is one" (the blank-class asymmetry between derive.py's three spellings and enrich_composition's eight, `taxonomy._BLANK_CLASSES` = 8 notations): scanning -25 for rows whose Bus column holds one of the five asymmetric notations {"-", "NaN", "none", "NA", "<NA>"} while a Tholen class is present returns **0** rows.

METHODOLOGY FACT recorded (prevents false RCs against this changelog line in future rounds): exact string comparison of derived float columns across builds flags 60,750 diameter and 118,319 mass cells as changed - all but the material 19 are <=1e-9 relative rebuild noise from unifying `physics.H_DIAMETER_CONSTANT` into one definition (the same changelog section describes that refactor). Cross-build claims of "N values moved" must be tested with a relative tolerance; material counts here are exactly 19/19 at any threshold above ~1e-6.

Asset integrity extended: fresh downloads of the data-2026-09-25 and data-2026-09-26 parquets hash to their manifests' declared sha256 (older builds key the asset map as `files`, newer releases as `assets` - same content). Together with R200 (29c) and R201 (-26 manifest sweep), three releases now have independently proven artifact integrity.

No RC opened: every re-runnable claim in this changelog section reproduces exactly against the published artifacts.

## R216 - winner-table currency seam at economicspace README (rc-183) (2026-10-20)

The section 'Every destination at this release' asserts it is the current answer to where it is best to deliver, yet three of its seven rows carry v1.40-era values that the same file's own release table supersedes with explicit figures: cislunar 4.8379x on krypton Hall against their later note moving the winner to iodine at 4.61562x (v1.53.0); earth_surface 6,154.06x against 5,374.37x recorded at v1.46.0; lunar_surface 2005 QP87 at 2.9353x against 2014 YN becoming the winner (v1.51.0) and then reading 2.61433x (v1.52.0). Their v1.50.0 note amends every in-space row again by 0.55% to 5.04%, so no row can be current without a fresh full cell - opened as rc-183, values untouched pending adjudication or re-run; MODEL.md's 'comes within 9% of breakeven' inherits the same staleness (post-v1.50 mars_surface is 1.08536x).

Documented without registering: five of six headline winners checked from the hash-verified pinned parquet rest on estimated physics - 2018 DT carries derived_diameter_is_estimate=True, albedo_assumed_for_diameter=0.133 (taxonomy albedo for class M), density_measured=False and zero rotation-period sources; likewise 2015 DS, 350751, 2005 QP87 and the v1.51 lunar winner 2014 YN are all derived_h_taxonomy_albedo with unmeasured density, while the geo winner 2016 GS2 alone is diameter_source=measured (40 m) though its density is likewise unmeasured; EC documents the provenance vocabulary at README L1206 ('only measured is a size somebody observed') but never states that its own winners are estimate-sized. Because minable mass scales as diameter cubed, the assumed-albedo uncertainty propagates cubically into every headline multiple (at half the assumed albedo the body doubles in diameter and an eightfold revenue swing follows). This strengthens rc-183's currency claim; a separate disclosure RC was not opened this round - if the winner table is refreshed per rc-183, adding each row's diameter_source alongside the figure closes both concerns.

## R237 - Vesta and Bennu take their mission volumes upstream (2026-10-21)

AsteroidCatalog 1.10.0 (`6915077`, published as data-2026-10-21b) extends merge.SHAPE_MODEL_VOLUMES, rc-174's per-body table, to the two bodies R235 recorded as just outside JPL's uncertainty. Both sources registered this round and read in full:

- park_2025_vesta_small_core_dawn, Methods p830: "the volume of (7.49 ± 0.01) × 10^7 km3 from the SPC shape", mass 2.59028e20 kg, bulk density 3.458 ± 0.005 g/cm3. Release: 522.991 km, 3.4579 g/cm3 (was 525.4 km, 3.4106, SsODNet's Russell et al. 2012 mean diameter).
- daly_2020_bennu_hemispherical_shape_ola, Table 1: volume 0.061354 ± 0.00006 km3, bulk density 1194 ± 3 kg/m3. Release: 0.489345 km, 1.1948 g/cm3 (was 0.488 km, 1.2047). JPL SBDB's 0.48444 km is twice Daly's average radius, not the equal-volume sphere, so upstream's test checks density, not that diameter.

Verdict: both agree with their papers to the stated digits; no candidate. tools/density_evidence.py on the release moves only the V and B rows (weighted means 3.41 to 3.46 and 1.21 to 1.20) and fails no row. Extracted: extracted_data/r237_mission_shape_volumes.csv.

## R284 - environments.csv notes-to-CITATIONS completeness sweep (spacecost@860bef9) (2026-10-27)

Swept every work named in the notes column of reference/environments.csv against CITATIONS.md section 5. Result: one seam only - Ferrais et al. 2020, cited on row 16 Psyche for the adopted volume-equivalent diameter (span Siltala and Granvik adopt (Ferrais et al. 2020), count==1) has no CITATIONS.md entry; registered in this domain as ferrais_2020_psyche_primordial_shape_jacobi_ellipsoid with dated retrieval evidence (aanda.org 403, HAL hal-02898978 Anubis-walled). All other named works have section-5 entries: ISS Facts and Figures, ECSS-E-HB-31-01 Part 15A, Whitley & Martinez 2016, NASA Moon Fact Sheet, Mazarico et al. 2011, Elvis 2011 (section 3 for the accessibility class), Lauretta et al. 2019, Watanabe et al. 2019, Yeomans et al. 2000, Daly et al. 2023, DRA 5.0, Appelbaum & Flood TM-102299, Willner et al. 2024 with Andert quoted values, Russell et al. 2016, Kretlow SiMDA pair, Siltala & Granvik 2021.
Consistency checks without RC: LLO note period recomputed from the same-table lunar mass and radius (circular orbit at 100 km altitude gives 7,067 s = 117.8 min against printed 118 minutes) - derivable, no citation needed; Didymos row self-declares its own source gap upstream per R282 documented-by-design rule; Moon and Mars sheet mismatches already claimed by open rc-131/rc-132.

rc-227: add a CITATIONS.md section-5 entry for Ferrais et al. 2020. Text in `revision_candidates.csv`.

## R286 - release data-2026-10-21b integrity audit; one RC (2026-10-28)

The current published release (contract 1.10.0, asteroid_catalog 0.12.0) was audited end to end against its own published documentation.
All green: manifest rows 1575889 reproduced from the shipped parquet; measured_diameters 149718 reproduced by counting diameter_source == measured in that parquet (the identical numerator across -27, -29c and -21b is genuine carryover — third confirmation, do not flag); taxonomy.json sha256 and parquet sha256 recomputed locally and matched the manifest declarations exactly; shipped taxonomy.json PHASE_SHARES/ACCESSORY_PHASES mirror reference/mineral_phases.csv to stored rounding (tolerance 5e-7 over all 32 classes, zero mismatches beyond CSV truncation); README line 143 measured-share sentence is dated data-2026-09-27 and accurate as history; economicspace at @3ba6f3a repinned to -21b with ~2.4 GB matching manifest catalog_csv bytes 2387414099.
One defect, opened as rc-229 [wording]: release.py computes n_rejected = len(pd.read_csv(rejected_path)) on a file the pipeline writes as a per-reason summary (config.py: one row per reason, a count and examples), so both shipped manifests print rejected_rows 3 while their sha-pinned rejection logs sum to 273 (-21b) and 267 (-29c) dropped bodies; README line 78 meanwhile promises every row validation dropped. Latent display defect only — economicspace references the asset filename, never the field.
Skip-note for future rounds: release -21b is audited through manifest/asset-hash/row-count/measured-count/mirror levels; re-audit only on a new data tag. The -29c registry row carries a dated note that EC repinned past it.

Extracted data: `extracted_data/r286_catalog_release_21b_key_numbers.csv`.

## R292 - AsteroidCatalog README numeric-prose seam, skip-note (2026-10-28)

Swept every number-bearing line (137) of AC README.md at @92f7739 against committed bytes. Gate prose vs release.py and physics.py: all thresholds exact - FLOORS rows 1_500_000, measured_diameters 135_000, JPL SBDB 1_500_000, SsODNet 1_400_000, NEOWISE 130_000, MP3C 1_200_000; MAX_ROW_DROP 0.005 and MAX_SOURCE_DROP 0.02 matching the printed 0.5 percent / 2 percent; DENSITY_FLOOR_GCM3 0.25 with _IRON_CEILING 8.0 as absolute bound (carbonaceous 3.6, measured-record 5.0 per-class ceilings also match prose); ALBEDO_CEILING 1.0 and ALBEDO_FLOOR 0.01; SPIN_LIMIT_MIN_DIAMETER_KM 10.0.

Composition prose vs reference/taxonomy_composition.csv: fraction_sum C 0.55, S 0.82 exactly as printed; X mixture row density 2.29 with metal_fraction 0.33 matching the README value line for the albedo-divide mixture; mean of LL 3.56 and L 8.33 wt percent reproduces S/Q metal 0.06; Q density row 2.70 as printed.

PGM paragraph arithmetic verified end to end: CI bulk PGM+Au 3.438 ppm divided by class metal fractions gives 57.3 (S and Q, fraction 0.06), 43.0 (K, 0.08), 68.8 (L, 0.05) - printed as 57 / 43 / 69; divided by the ~37 ppm iron-meteorite baseline reproduces the printed multipliers to display precision, and pgm_enrichment.csv carries identical stored per-class values.

The composition CSV note itself documents the X mixture as 58 percent P, 37 percent M and 4 percent E by count behind the printed 2.29 g/cm^3; README line 400 prints the X row value (2.29 g/cm^3, 33 percent metal) exactly.

Source-scale table: the NEOWISE 183 k fits figure matches the R41-measured V2.0 total of 183,412 (the paired ~143 k distinct bodies was not independently recounted); ssoBFT ~1.56 M rows / ~850 MB parquet matches the R41 parse exactly (1,563,708 rows, 856 MB). The Vesta volume-to-diameter claim recomputes exactly (7.49e7 km^3 sphere-equivalent = 522.99 km) and Bennu 0.061354 km^3 gives sphere D 0.4893 km as printed; the paired density figures cite single papers (Park et al. 2025, Daly et al. 2020) whose masses are not printed in README - literature jurisdiction, no internal inconsistency claim either way.

Do not re-sweep README numeric prose unless the README or gate code moves at a future AC tip.

## R301 - AsteroidCatalog drift coverage note at 92f7739 (skip-note) (2026-10-29)

Diff 84e026e..origin/main(92f7739) touches reference/taxonomy_composition.csv, reference/pgm_enrichment.csv, mineral_phases files and docs - these are the data-contract 1.9.0/1.10.0 releases (commits #20/#22: five GR revision candidates applied; Tagish Lake carbon plus Vesta/Bennu shape volumes) whose shipped outputs R286 already audited end-to-end at -21b (manifest rows and measured-diameter counts reproduced from the parquet, taxonomy.json shas recomputed equal to declared values, PHASE_SHARES mirrored to 5e-7 across all 32 classes). The later commits #24-#28 are tests-only plus samebytes pinning. No un-audited reference-table content exists between my older anchors and the current tip; do not re-flag those CSV changes as drift needing review.

## R302 - AC CITATIONS completeness verified over releases #20/#22 at tip 92f7739 (skip-note) (2026-10-29)

Releases 9d971b5 (contract 1.9.0, five GR revision candidates applied) and 6915077 (contract 1.10.0, Tagish Lake carbon plus Vesta/Bennu shape volumes) added literature entries to CITATIONS.md after the work-level sweeps anchored at 84e026e; none was unregistered. Verified surname by surname against sources.csv: Lodders 2010, Lodders and Palme 2009 (72nd Meteoritical Society meeting abstract), Kargel 1994, Yeomans et al. 2000 Science 289:2085, Park et al. 2025 Nat Astron 9:824, Daly et al. 2020 Sci Adv Bennu OLA shape, Wong et al. 2024 PSJ 5:87 Lucy JWST, plus the older Kretlow 2022 / Dziadura 2023 / Chesley 2014 / Farnocchia 2024 / Patzold 2016 / Mittlefehldt 2015 / Sunshine 2008 / Rubin 2019 / Jones-McCubbin 2014 / Keil 1968 and 2010 entries - all resolve to rows. The one alias needing care: AC prints Alexander et al. (2007), GCA 71, 4380 for insoluble versus soluble organic carbon; Crossref confirms volume 71 pages 4380-4403, DOI 10.1016/j.gca.2007.06.052 = registry row alexander_fogel_2007_macromolecular_organic_matter_chondrites (registered R83). Do not re-open this seam unless CITATIONS.md changes again.

## R307 - SBDB field-list witness and the sigma miscount in the AC README (2026-10-29)

Live probe 2026-10-29 of sbdb_query.api?info=field (saved answer, sha recorded in the registry row): seventy-nine fields listed. Reproducing the AsteroidCatalog tool classification offline with its own compare() formula at @66fb47a gives 31 unreviewed, matching the README, but eleven of them are sigma_* uncertainties: a, ad, e, i, ma, n, om, per, q, tp and w. Nine are osculating-element sigmas; sigma_q (perihelion distance) and sigma_ad (activity index) make two more than the sentence counts. The tool prints every unreviewed field one line each, so its output lists eleven while the prose says nine - a display-class count slip in README text no code reads; rc-237 records it for the owner. All other claims verified live: 79 fields total; soln_date absent from the list yet answering with Ceres value '2021-04-13 11:04:44', identical to their recorded witness string.
The field-list snapshot is registered as a T3 hosted witness because SBDB lists can change; future rounds comparing unreviewed sets should re-fetch rather than trust this copy. Nine osculating sigmas would in principle let Stage-1 carry per-element uncertainties for catalog objects - recorded here, not built.

Extracted data: `extracted_data/r307_sbdb_field_list_key_numbers.csv`.

## R326 - Field-unit mass identity and uncertainty after mass rejection (2026-11-02)

Source `asteroidcatalog_mass_reconciliation_record_2026`:
AsteroidCatalog@66fb47aaeb17aa7e11c023773a39765c1aa793fb, `README.md` and
`asteroid_catalog/{physics,merge,derive,validate,enrich,release,build}.py`.
README L317-318 states that every row satisfies
`estimated_mass_kg = density_gcm3 * pi/6 * diameter_km**3`; the enrichment
docstring repeats this equality at enrich.py L282. These named units require
an additional factor of 1e12: 1 g/cm3 is 1,000 kg/m3, while 1 km3 is 1e9 m3.
The implementation includes both conversions (physics.py L264-280;
enrich.py L347-354).

Eighteen original helper cases cross diameters 0.001-1,000 km with densities
0.5, 2 and 5 g/cm3. Every result agrees with the inverse diameter and density
helpers, and the correct mass is 1e12 times the literal documented result.
For D=1 km and density 2 g/cm3, the implementation gives
1.047197551e12 kg; the printed field equation gives 1.047197551. Verdict:
the field equation's unit conversion is missing in two descriptions, while
the numerical implementation is correct. `rc-256`: restore the equation's
conversion factor.

README L236 separately promises: "The value's sigma always comes from the
same source as the value." The late enrichment screen masks an unfit
measured mass and clears its provider (enrich.py L336-344), then replaces
that mass from the class density and volume (L346-354). It does not change
`estimated_mass_sigma_kg`. The active sigma can therefore still describe
the rejected measurement rather than the newly derived value.

Eleven fixtures execute the original offline sequence from build.py:
merge, H-based diameter derivation, validation and composition enrichment.
They use synthetic JPL/SsODNet rows, H=15, a=2.3 AU, and S or C type. Four
late rejections retain a non-null rejected sigma beside a new mass:

| fixture | rejected mass kg | retained sigma kg | replacement mass kg |
|---|---|---|---|
| S, low SsODNet mass | 1e9 | 1e8 | 2.931659606e13 |
| S, high SsODNet mass | 1e20 | 1e18 | 2.931659606e13 |
| S, low JPL mass | 1e9 | 1e8 | 2.931659606e13 |
| C, low SsODNet mass | 1e9 | 1e8 | 1.194200613e14 |

Each final row correctly sets `mass_measured=False`, clears `mass_provider`
and records the rejected provider in `mass_screened_out`, but leaves the
old sigma active. The first row now appears to have a 3.411 ppm relative
mass uncertainty, although its replacement rests on an estimated albedo and
class density. The high-mass case instead carries a sigma 34,110 times its
new mass. Those ratios are demonstrations of stale metadata, not valid
uncertainty estimates.

Three retained-measurement controls preserve mass and sigma, including a
case whose diameter is re-derived from the retained mass. Four no-sigma or
earlier-rejection controls keep the active sigma missing. All eleven final
masses independently satisfy the correctly converted density-volume identity,
and the original `physical_problems` row checker reports no problems; it
does not inspect this sigma relationship. No complete release-gate pass is
claimed for the small fixtures. Verdict: late replacement breaks the stated
value/sigma provenance contract. `rc-257`: clear or derive the replacement
mass's active uncertainty consistently. Published-catalog incidence and
downstream ranking effects were not measured.
`extracted_data/r326_mass_identity_units_and_sigma_provenance.csv`.

## R328 - NEOWISE alias regrouping does not preserve raw-fit statistics (2026-11-02)

Source `asteroidcatalog_neowise_alias_reaggregation_record_2026`:
AsteroidCatalog@66fb47aaeb17aa7e11c023773a39765c1aa793fb,
`asteroid_catalog/{neowise,merge,identity,derive,validate,enrich,physics,release}.py`
and `tests/test_cross_source.py`. The NEOWISE fetcher combines fits per
designation before merging (neowise.py L373-379). Merge resolves aliases,
then combines those summaries again through `_dedup_source` (merge.py
L534-539, L635-644). The repeat-fit comment says the "formal sigma of a
combined row is its weight" and the maths carries over (neowise.py L462-465).

The stored sigma is actually the larger of formal mean error and weighted
scatter (L495-501). It need not preserve the original weight. The second
pass also lacks within-group scatter and per-parameter sigma-availability
information; `neowise_n_fits` preserves counts, but is not a weight/moment
ledger. Both problems change the existing declared pooling rule when the
same underlying fits reach one body through different aliases.

Seventeen configurations compare all raw fits pooled once under the canonical
designation against pooling per alias and then regrouping. Every numerical
function remains original. Both inputs also run through the original
merge, derive, validate and enrich sequence with the same known alias relation
and a synthetic S-class backbone. Independent raw weighted sums reproduce
the one-pass helper. Representative diameter results are:

| raw fits km, grouped as first two / last | raw sigmas km | one-pass D km | staged D km | staged / one-pass derived mass |
|---|---|---|---|---|
| 10, 12 / 14 | 1, 1 / 1 | 12.000000 | 12.500000 | 1.130281 |
| 10, 12 / 14 | 0.1, 0.1 / 1 | 11.014925 | 12.500000 | 1.461455 |
| 10, 12 / 14 | missing for all | 12.000000 | 11.000000 | 0.770255 |
| 10, 12 / 14 | missing, missing / 1 | 14.000000 | 12.500000 | 0.711780 |

All paths retain the correct raw-fit count of three. In the first case,
the first alias summary is 11 km with sigma 1 km because scatter exceeds
formal error. The second pass therefore gives that two-fit group the same
weight as the 14 km singleton. Its reported final sigma is 1.5 km instead
of the raw-fit 1.632993 km. The unchanged downstream class-density formula
turns the diameter difference into 13.0281% more mass. With no input sigmas,
an alias's derived scatter can become a positive second-pass error while a
singleton still has none, changing which raw information contributes at all.

Mean agreement alone is insufficient: unequal-error and balanced-group cases
can preserve the mean while losing within-group variance. Replaying the
committed alias test's numeric fits, 3.878/2.887/2.900 km with errors
0.113/0.179/0.200 km (test_cross_source.py L237-248), preserves its mean but
returns sigma 0.485913331 km versus the raw pooled 0.485931275 km. This is
a test-data replay with synthetic alias/backbone labels, not a new observation.
The current test checks count, mean range and references, not this raw-pooling
error equivalence.

Albedo, infrared albedo and beaming-parameter cases also change their means
and errors. Eleven of seventeen configurations differ beyond 1e-12 relative
tolerance. Six controls agree to numerical precision: small-scatter,
constant-value, mixed-missing-sigma, missing-value, already-canonical and
distinct-body cases. Already-canonical and distinct-body helper rows are
exactly unchanged. Both full numerical paths retain all rows and have no
reported physical-row problems; no complete release-gate pass is claimed.

Verdict: canonical identity regrouping changes the result of the same
raw-fit pooling policy. `rc-259`: preserve raw fits or sufficient per-parameter
statistics until aliases are resolved. These fixtures do not estimate
published-catalog prevalence or downstream ranking changes.
`extracted_data/r328_neowise_alias_reaggregation.csv`.

## R347 - Geometric albedo can reach or exceed one (2026-11-03)

`buratti_veverka_1984_voyager_satellite_photometry` reports Enceladus
geometric albedo 1.04+/-0.15 and Bond albedo 0.9+/-0.1 (publisher abstract,
Icarus 58(2), p254; NTRS 19840056323 abstract).
`verbiscer_et_al_2007_enceladus_geometric_albedos` independently reports
E-ring satellites whose mean geometric albedos "approximate or exceed unity"
(indexed author abstract, Science 315(5813), p815; PMID 17289992).
These are satellite observations establishing a
physical distinction, not evidence of incidence in an asteroid catalogue.

`asteroidcatalog_geometric_albedo_ceiling_record_2026` reads AsteroidCatalog
66fb47aaeb17aa7e11c023773a39765c1aa793fb. physics.py L118-131 sets
ALBEDO_CEILING=1.0 and calls values at/above 1 failed fits rather than surfaces.
merge.py L348 discards them; derive.py L269-272 calls values outside(0,1)
unphysical. The bound is also used by enrich.py L328, taxonomy.py L1007
and the original release gate L182. Specific JPL ceiling-hit fits can still
be suspect; their existence does not establish a universal physical limit.

Fourteen controlled fixtures run original, exact repeat, a scoped finite-
value policy probe and its repeat: 56 complete fetch-boundary-stubbed
builds, with original merge/derive/validate/enrich/export numerical bodies.
Seven outputs change, six in derived size/mass; seven controls retain exact
outputs and CSV hashes. A synthetic H=15/E-type fixture with supplied p=1.04
loses the measurement and uses the E median 0.5964: D=1.720902096 km and
mass=8.539198148e12 kg. The policy probe retaining that supplied value
uses the same H equation and density to give D=1.303191718 km and
3.708288672e12 kg; native mass is 2.302732851 times larger. A measured-diameter
control retains a D consistent with p=1.04 while discarding the explicit
albedo. Alternative-source, X-class and outer-body fixtures show selection,
classification and fallback consequences. Ordinary albedo, lower-floor,
zero, negative, missing and nonfinite controls remain exact. The original
release gate's expected rejection of probe values is recorded, not removed.

The same assumption appears in smallest_diameter_km (physics.py L290-296).
With p=1.04, D=9.9 km implies H=10.5968655835, but its H-only minimum is
10.0960586369 km. That crosses the adopted 10 km rotation-screen threshold;
the algebra demonstrates a conditional bound, not a real 9.9 km fast rotator.

Verdict: `rc-283`, distinguish a conservative fit-quality screen from
physical impossibility, keep consumers/provenance consistent, and describe
H-only size/rotation bounds as conditional on an adopted albedo maximum.
No universal replacement ceiling or blanket acceptance of suspect fits is
established. Both repeated pairs pass native type/value/float.hex checks
and identical CSV hashes. Twenty-three source blobs, including all 21
imported modules, match fresh pinned metadata; four live main comparisons
are identical. `extracted_data/r347_geometric_albedo_ceiling.csv`.

## R520 — Tholen-M albedo fallback comparator (2026-11-10)

Mainzer et al.’s Table 1 reports “Tholen M | 33 | 0.125” for the NEOWISE geometric-albedo median (p. 22), with standard deviation 0.037. AsteroidCatalog `derive.py` sets `ALBEDO_BY_SPECTRAL_TYPE['M']` to 0.1330 from 139 labeled catalogue bodies; economicspace’s 2026-10-26 verification worksheet uses 0.133 for 2018 DT when deriving its diameter. The comparator differs by 0.008 (6.4%), within the paper’s sample dispersion. Mainzer et al. warn that “lower albedo objects are less likely to have been observed” in visible-selected taxonomic samples (p. 16), biasing class albedos upward. The benchmark supports the order of the current class fallback while leaving its sample/population basis open. **rc-386** records the citation and selection-bias review; no numeric change is inferred. Extracted: `extracted_data/r520_tholen_m_type_albedo_comparator.csv`.

## R563 — Taxonomy-albedo gap remains open (2026-11-10)

The current AsteroidCatalog main (800a4ca377823edc3ea205b9069b29db147f2b63) retains its M-class fallback albedo of 0.1330 from 139 bodies. economicspace `verification_sheet.py --check` still labels 2018 DT’s I10 value as an unmeasured taxonomy estimate needing backing. Mainzer et al.’s Tholen-M median remains a comparator rather than a population-matched replacement. **rc-386** remains open; no albedo value changes.

## R633 - M-class density fallback has no population uncertainty (2026-11-11)

- **asteroidcatalog_m_class_density_fallback_current_2026**: AsteroidCatalog's M-class row stores `density_est_gcm3=3.9` and cites published estimates for 16 Psyche. The economicspace verification worksheet applies 3.9 g/cm³ to 2018 DT, marks its density unmeasured, and labels the cell a taxonomy estimate. **zhang_etal_2023_m_type_density_variation**: Table 5 compiles published estimates for several individual M-type bodies: Psyche 3.70±0.60 to 4.20±0.60, Kalliope 3.35±0.33 to 4.36±0.50, and Klotho 4.16±0.62 g/cm³ (printed p. 11). Section 4.2 describes compositional variation among M-type asteroids and distinguishes possible metal-rich and metal-poor bodies (printed pp. 10-11). These measurements show individual-body spread and heterogeneous source estimates; they do not constitute a class-level probability distribution or establish a replacement point for 2018 DT. Verdict: derive or cite a population-matched class estimate and uncertainty, or expose 3.9 as a scenario/prior when a body's density is unmeasured. Keep the current point pending better population evidence. This is distinct from rc-386, which concerns M-class albedo and diameter inference. **rc-496**. Extracted: `extracted_data/r633_m_type_density_fallback_basis.csv`.

## R688 - Z-type density proxy (2026-11-12)

- **mahlke_2022_asteroid_taxonomy_spectra_albedo** [T1]: §4.2.2 p. 15 describes Z as a “low-number diffuse cluster” with larger spectral slopes than D and a distinct orbital distribution; the paper establishes taxonomy, not density.
- **simda2024** [T3]: the extracted class summary gives D N=3 and median density 1.270 g/cm³, agreeing with the D row's 1.20; it has no Z density row.

AsteroidCatalog@a2c527c09eb39618d7fd26b2b180f730ea906b8b assigns Z 1.20 g/cm³ and says its composition is taken as D, without stating that the density is also inherited from D. The D-class statistic does not measure Z; `rc-546` asks for the proxy transfer and its scope to be documented, with no replacement inferred. Extracted: `extracted_data/r688_z_density_proxy.csv`.

## R694 - Cb density estimate (2026-11-12)

- **simda2024** [T3]: the committed per-class extract reports Cb median 1.790 g/cm3 (N=13; mean 1.721).
- **carry2012** [T1]: Table 3 p.26 reports Cb density 1.43 +/- 0.74 at the 50% tier (N=6), and 1.25 +/- 0.21 at the 20% tier (N=3).

AsteroidCatalog@a2c527c09eb39618d7fd26b2b180f730ea906b8b sets TAXONOMY_COMPOSITION[Cb].density_est_gcm3 to 1.40. SiMDA's median is 0.39 g/cm3 higher, while Carry's higher-precision subsets are closer to the current value. rc-562 asks for the class anchor and sample-selection difference to be reconciled; neither summary alone establishes a replacement. Extracted: extracted_data/simda2024_density_by_class.csv; extracted_data/carry2012_density_by_type.csv.

## R710 — Orbit-only outer-body class inference (2026-11-12)

At AsteroidCatalog 0.13.2 (`a2c527c`), `physics.py` sets `OUTER_SOLAR_SYSTEM_AU=4.6` and `OUTER_SOLAR_SYSTEM_CLASS="D"`; `enrich.py` assigns D to otherwise-unclassified rows solely when semimajor axis exceeds 4.6 AU. El-Bez-Sebastien et al. report “318 new D-types across the main belt” (Abstract, p. 1), alongside 124 Z-types and 265 P-types. In §5 and Fig. 9, their selected 180-object Hilda sample includes 47.3% D, 21.4% Z, 15.4% P, and other classes. These Gaia DR3 spectral samples challenge a single orbital class proxy but do not classify every untyped catalog body.

The installed `data-2026-10-21b` catalog has 1,575,889 rows. In the current Stage 1 input, 23,363 rows carry `spectral_type_source=orbit`; 266 of those have 4.6<a<5.05 AU, including 61 at 4.6–4.8 and 205 at 4.8–5.05. The semimajor-axis-only threshold therefore assigns D in a boundary region outside the paper’s Hilda definition and short of the commonly used 5.05–5.35 AU Trojan span; the local count is not a dynamical-membership test. **rc-580** asks for a cited dynamical basis or explicit heuristic scope and sensitivity; no class replacement is inferred. Extracted: `extracted_data/r710_outer_solar_system_taxonomy_threshold.csv`.

## R711 — 5.5 AU composition override scope (2026-11-12)

AsteroidCatalog 0.13.2 sets `ICY_COMPOSITION_AU=5.5` and states that past Jupiter’s aphelion taxonomy stops describing composition; `enrich._row_keys` substitutes D for every stored spectral label when semimajor axis exceeds the threshold. Fernández-Valenzuela et al. studied photometric **surface** composition in 100 trans-Neptunian objects. The abstract reports “86% of our sample” as consistent with some water ice and a 73% surface mixture of water ice, amorphous silicates and complex organics (p. 1). This TNO surface sample does not establish bulk composition for every body above 5.5 AU.

In the installed AsteroidCatalog `data-2026-10-21b` Stage 1 input, 8,382 rows have `a>5.5 AU` and `comp_class=D`; 8,340 have `spectral_type_source=orbit`. Thirty-one rows with a source-labeled non-D class are also overridden: S (15), C (10), and one each Cb, Z, K, L, Bk and Ld. These are installed-catalog counts, not population incidence estimates. **rc-581** asks for a population-matched basis and explicit scope for the composition/density fallback; no replacement threshold or class is inferred. This is distinct from **rc-580**, which concerns the 4.6 AU orbit-only spectral-type inference. Extracted: `extracted_data/r711_icy_composition_cutoff_scope.csv`.

## R738 — H-to-diameter plausibility screen has no stated residual-coverage basis (2026-11-14)

- **asteroidcatalog_h_diameter_plausibility_tolerance_code_current_2026**: AsteroidCatalog `physics.py` sets `H_DIAMETER_TOLERANCE_MAG=0.75` and expands the implied-albedo bounds to approximately 0.00501–1.99526. Its comment calls 0.75 mag a margin “not a measured worst case.” `merge.py` applies that range to screen each source diameter using catalog H. This differs from the separate 0.30-mag source-agreement tolerance for H.
- **pravec_2012_absolute_magnitudes_wise_albedos**: the abstract (p. 3) reports “-0.4 to -0.5” mag mean catalog-H bias near H=14, and H uncertainties for 583 bodies below 0.21 mag (median 0.09). The existing extraction records a mean-offset and uncertainty summary, not residual coverage for the H-diameter screening window.
- **Verdict**: document the paired-data basis and intended coverage of the 0.75-mag screen, or label it as a fit-quality policy and quantify how source-diameter rejections vary across a justified tolerance range. Retain the current margin pending that evidence; no numeric replacement inferred. **rc-605**.
- Extracted: `extracted_data/r738_h_diameter_plausibility_tolerance.csv`.

## R739 — universal 0.25 g/cm3 density floor has a cross-taxonomic scope gap (2026-11-14)

- **asteroidcatalog_density_floor_policy_code_current_2026**: AsteroidCatalog `physics.py` says “The floor is the same for everyone” (lines 85-87), sets `DENSITY_FLOOR_GCM3=0.25` for every named group and `Unknown` (lines 95-116), and says “0.25 leaves margin under all of them” (lines 91-92). `merge.py` uses these limits in its density screen for source mass/density candidates (lines 455-480).
- **patzold_2016_67p_homogeneous_nucleus_gravity**, **thomas_2013_tempel1_nucleus_two_flybys**, and **carry2012**: the code rationale cites comet-nucleus comparators of 67P at 0.533 +/- 0.006, 9P/Tempel 1 at 0.47 +0.78/-0.24, and a mean comet density of 0.54 +/- 0.09 g/cm3. The quoted lower extent for 9P is 0.23 by arithmetic; the code does not state the interval's confidence interpretation. These citations provide comet context, while the same floor applies across asteroid taxonomy groups.
- **Verdict**: clarify whether 0.25 g/cm3 is a universal physical limit or a conservative data-quality screen. If universal, document a physical basis that covers the taxonomic groups and its uncertainty treatment; if a screen, label the policy and report its rejection sensitivity. Retain the current floor pending that review; no numeric replacement inferred. **rc-606**.
- Extracted: `extracted_data/r739_density_floor_scope.csv`.

## R740 — 0.01 geometric-albedo floor is applied to measured values (2026-11-14)

- **asteroidcatalog_albedo_floor_policy_code_current_2026**: AsteroidCatalog `physics.py` sets `ALBEDO_FLOOR=0.01`. Its comment cites 19P/Borrelly at 0.029 +/- 0.006 and says 28P/Neujmin 1 has a similar albedo, then describes 0.01 as margin below the comet values and the darkest NEOWISE fits. The same comment says the floor initially judged otherwise-invented albedos, but since version 1.4.0 measured albedos below the floor are refused; it reports 43 such values in the 2026-09-23 release, down to 0.0007 for 2010 HK22. `merge.py` applies the lower bound to measured-albedo candidates.
- **buratti_2004_ds1_borrelly_photometry** and **mainzer_2011_neowise_thermal_model_calibration**: cited comparator records remain without an extracted-data row for the low-albedo values named in this code comment. R740 does not independently assess those source fits or their uncertainties.
- **Verdict**: document whether 0.01 is a quality screen or a physical lower bound, including its measured-population scope and uncertainty basis; reconcile the invented-albedo rationale with rejection of measured values and quantify sensitivity among the 43 reported below-floor values. Retain the current floor pending that review; no numeric replacement inferred. This measured-albedo screen is distinct from the H-diameter tolerance coverage in **rc-605**. **rc-607**.
- Extracted: `extracted_data/r740_albedo_floor_scope.csv`.

## R741 — 5.0 g/cm3 density ceiling is a realism screen (2026-11-14)

- **asteroidcatalog_density_ceiling_policy_code_current_2026**: `physics.py` calls the 5.0 g/cm3 ceiling for most non-carbonaceous groups “REALISM, not physics”; it separately sets the global physical iron ceiling to 8.0 g/cm3. The rationale cites 22 Kalliope at 4.40 +/- 0.46 g/cm3, says the 77 bodies with mass known to 5% in data-2026-09-26 top out at Kalliope 4.18 and Psyche 4.14 g/cm3, and attributes all data-2026-09-23 values over 5 to 12-56% mass uncertainty or radiometric diameters. `merge.py` applies class density ceilings during source-mass screening.
- **ferrais_2022_kalliope_tiny_mercury**: the existing registry entry remains registered but has no independent extraction of the Kalliope value used in the code rationale. The code’s catalog statistics use 2026-09 snapshots; R741 did not recompute them against the later release artifact.
- **Verdict**: document 5.0 g/cm3 as a data-quality screen with its population, uncertainty and class scope; verify the Kalliope comparator and reassess the older-release over-5 values against current source records. Quantify rejection sensitivity under a justified policy. Retain the current cutoff pending that review; no numeric replacement inferred. **rc-608**.
- Extracted: `extracted_data/r741_density_ceiling_scope.csv`.

## R742 — Global density bound has a direct Fe-Ni comparator (2026-11-14)

- **rubin_burbine_2026_no_exotic_matter_asteroids**: Rubin & Burbine, “No exotic matter in asteroids,” *European Physical Journal Plus* 141:175 (2026), printed p. 175 (PDF p. 2, §2.2), calls the asteroid upper limit “~8 g cm−3” for a non-porous, unfractured core fragment with approximately 90 wt% Fe and 10 wt% Ni; it says higher reported asteroid densities are unrealistic.
- **asteroidcatalog_global_density_bound_code_current_2026**: AsteroidCatalog `physics.py` sets `_IRON_CEILING=8.0` and `DENSITY_LIMITS_ANY_GCM3=(DENSITY_FLOOR_GCM3, _IRON_CEILING)`; `density_limits()` uses that upper bound for unmapped groups. `release.py` checks recorded densities and implied mass/diameter densities against the same global 8.0 g/cm3 limit. Named groups use their separate lower class ceilings.
- **Verdict**: the T1 comparator supports the existing approximate global 8.0 g/cm3 bound, but the code snapshot does not name it and the article frames it as an approximate Fe-Ni composition limit. Review the citation and clarify its scope relative to the stricter class-level screens; no numeric replacement inferred. **rc-609**.
- Extracted: `extracted_data/r742_global_density_ceiling.csv`.

## R743 — CO grain-density measurements exceed the 3.6 carbonaceous ceiling (2026-11-14)

- **asteroidcatalog_density_ceiling_policy_code_current_2026**: AsteroidCatalog `physics.py` sets `_CARBONACEOUS_CEILING=3.6` and assigns it to the C-complex, D-type, K-type, and L-type groups. Its comment defines the group ceiling as “the grain density of the densest meteorite that could show that group's spectrum, at zero porosity”; `merge.py` uses the group-specific ceiling when screening source mass/density candidates.
- **macke_2011_carbonaceous_chondrite_density_porosity**: Macke et al. report 33 stones from 14 CO meteorites (PDF p. 13, printed p. 1854) and state that, by stone, CO grain density ranged from “2.99 to 3.78 g cm−3” (printed p. 1854). Table 1's Lance CO3.5 row gives grain density “3.78 ± 0.04” (PDF p. 7, printed p. 1847). Table 2 places some CO meteorites in Type 3 alongside CV and Ningqiang (printed p. 1857) and reports the Type 3 grain-density average and maximum as 3.63 ± 0.03 and 3.74 g/cm3 (PDF p. 17, printed p. 1858). The table row and wrapped column headers were checked; these are meteorite grain-density values, not asteroid bulk-density measurements.
- **Verdict**: the cited CO/CV-like meteorite analogues include grain-density observations above the code's 3.6 g/cm3 physical ceiling. Review the cap and the taxonomy-to-analogue mapping; do not substitute 3.78 g/cm3 directly as an asteroid bulk-density limit. No numeric replacement inferred. **rc-610**.
- Extracted: `extracted_data/r743_carbonaceous_density_ceiling.csv`.

## R762 — 2018 DT density worksheet citation gap (2026-11-15)

The current economicspace verification-sheet check flags I11=3.9 g/cm3 as “NOT measured: the taxonomy estimate.” AsteroidCatalog’s current `reference/taxonomy_composition.csv` M row still stores `density_est_gcm3=3.9`; its note describes 16 Psyche and other M-type measurements as analogues, not a class-level density distribution.

`asteroidcatalog_m_class_density_fallback_current_2026` records the M-class row reviewed under `rc-496`. `siltala_granvik_2021` reports 16 Psyche at 3.88 +/- 0.25 g/cm3; `zhang_etal_2023_m_type_density_variation` compiles individual M-type object estimates in Table 5 (printed p. 11). AsteroidCatalog main a2c527c labels 3.9 an explicit scenario and names those comparators; the economicspace worksheet still prints only “the taxonomy estimate.” Individual-object comparators do not establish a class distribution or 2018 DT measurement.

Open `rc-632` for the worksheet citation path and class-scope limitation; the 3.9 g/cm3 value is unchanged. Extracted: `extracted_data/r762_2018_dt_density_worksheet_citation_gap.csv`.

## R795 — Psyche bibliography entry for the M-row source (2026-11-16)

- `elkins_tanton_2020_psyche_preflight`: Elkins-Tanton et al. (2020), PDF p. 19, conclusions: “between ~30 vol% metal ... and ~60 vol% metal.”
- `asteroidcatalog_m_row_psyche_citation_list_code_current_2026`: at AsteroidCatalog main `a2c527c09eb39618d7fd26b2b180f730ea906b8b`, `taxonomy.py` lines 549-554 cite Elkins-Tanton et al. (2020) in the M-row Psyche note. `CITATIONS.md` section 3 lists Siltala & Granvik (2021) and Farnocchia et al. (2024) for Psyche but has no Elkins-Tanton entry; section 2 says section 3 lists literature behind sourced values.
- Verdict: the paper supports a source cited by the M-row note, but its bibliographic entry is absent from the package citation list. `rc-665` requests a complete reference only; the stored values are unchanged.
- Extracted: `extracted_data/r795_psyche_citation_bibliography_gap.csv`.

## R796 — Tholen taxonomy source missing from AsteroidCatalog bibliography (2026-11-16)

- `tholen_1984_asteroid_taxonomy_dissertation`: original dissertation PDF title page p. 1 identifies *Asteroid taxonomy from cluster analysis of photometry* by David James Tholen, University of Arizona Ph.D. dissertation, 1984.
- `asteroidcatalog_tholen_taxonomy_citation_gap_code_current_2026`: at AsteroidCatalog main `a2c527c09eb39618d7fd26b2b180f730ea906b8b`, `taxonomy.py` describes `TAXONOMY_COMPOSITION` as covering Bus-DeMeo and Tholen classes. `CITATIONS.md` section 2 says Tholen classes are accepted and mapped but lists DeMeo et al. (2009) and the PDS taxonomy bundle without an original Tholen reference.
- Verdict: the original taxonomy source is absent from the bibliography text accompanying the Tholen-class mapping. `rc-666` requests a complete reference only; class data and values are unchanged.
- Extracted: `extracted_data/r796_tholen_taxonomy_bibliography_gap.csv`.

## R823 — C/S albedo fallback citation scope (2026-11-16)

- **trilling_mueller_et_al_2010_exploreneos_i**: ExploreNEOs I, PDF p. 5 (printed p. 7), describes S asteroids as “moderately high albedos (>0.15)” and C asteroids as “low albedos (<0.10).” This is Near-Earth Object survey context for a coarse albedo convention.
- **asteroidcatalog_albedo_class_fallback_code_current_2026**: AsteroidCatalog enrich.py lines 95–106 at main a2c527c09eb39618d7fd26b2b180f730ea906b8b applies pV < 0.10 → C, otherwise S. Its comment reports 84.0% correct across 65,159 bodies with both source class and measured albedo; the best split, 0.13, reaches 85.2%. The package CITATIONS.md has no Trilling et al. entry.
- **Verdict**: cite the near-Earth albedo description and identify 0.10 as a coarse fallback convention, not a universal taxonomy boundary. The paper describes C as below 0.10 and S as above 0.15, leaving 0.10 ≤ pV ≤ 0.15 outside those stated ranges even though the code maps that interval to S. It does not validate the classifier or its accuracy beyond its population; retain the code's sample result as a separate empirical check. No numeric replacement inferred. **rc-695**; distinct from **rc-386** (M-type fallback) and **rc-481** (X-complex proportions).
- Extracted: extracted_data/r823_albedo_fallback_cutoff_citation.csv.

## R893 — MP3C database-version provenance in AsteroidCatalog releases (2026-11-18)

- `mp3c_minor_planet_physical_properties_catalogue` [T3]: AsteroidCatalog `CITATIONS.md` §1 says the service asks users to record the database version and gives `SELECT * FROM mp3c_main.version`. The registry source row records a version-table observation; it is not associated with an individual catalog release.
- `asteroidcatalog_mp3c_version_capture_code_current_2026` [T4]: at AsteroidCatalog main `a2c527c09eb39618d7fd26b2b180f730ea906b8b`, `mp3c.py` queries `mp3c_main.best` joined to `body` and the `name` table, while `release.py` records catalog date, pipeline/package versions, source commit and per-source row counts. Neither the fetcher nor manifest records the MP3C database version.

Verdict: the release metadata does not meet the version-recording instruction in the package's citation guide. Open `rc-772` for per-build version provenance; no catalog value change is inferred. Extracted: `extracted_data/r893_mp3c_database_version_manifest.csv`.

## R899 — Citation scope for the beyond-Jupiter albedo-by-H fallback (2026-11-18)

- **asteroidcatalog_tno_albedo_h_citation_gap_code_current_2026:** At AsteroidCatalog main `a2c527c09eb39618d7fd26b2b180f730ea906b8b`, `derive.py` lines 206–221 calls the H-binned albedos release medians and cites a “TNOs are Cool” size/albedo trend without a specific paper. Lines 307–313 apply these values when outer objects lack an albedo or usable taxonomy. `CITATIONS.md` lines 135–138 explains that the albedo tables are release medians and recomputable, but its bibliography does not identify the survey.
- **santos_sanz_2012_tnos_cool_iv_sdo_do_albedo_h_correlation:** Santos-Sanz et al. (2012), *Astronomy & Astrophysics* 541, A92, DOI 10.1051/0004-6361/201118541. Table 6 p. 12 reports pV versus H for 15 scattered-disk and detached objects (ρ = −0.88, p = 0.000027, confidence >99.9%). On p. 3 the authors note a “bias towards brighter (low H values) objects.” This is sample-specific context; it does not supply the catalog’s empirical H-bin medians or validate all TNO/Centaur populations.
- **Verdict:** Open rc-779 for a complete citation and explicit population/sampling scope. Keep the catalog medians release-derived; no numeric replacement is inferred.
- Extracted: extracted_data/r899_asteroidcatalog_tno_albedo_citation_gap.csv.

## R900 — Missing bibliography entries for geometric-albedo ceiling evidence (2026-11-18)

- **asteroidcatalog_albedo_ceiling_citation_gap_code_current_2026:** At AsteroidCatalog main `a2c527c09eb39618d7fd26b2b180f730ea906b8b`, `physics.py` lines 120–137 cites Buratti & Veverka (1984) and Verbiscer et al. (2007) as examples of geometric albedo above one; `CITATIONS.md` lines 169–192 lists neither reference.
- **buratti_veverka_1984_voyager_satellite_photometry:** The publisher abstract reports Enceladus p_V = 1.04 ± 0.15 and Bond albedo 0.9 ± 0.1 (*Icarus* 58 (1984), pp. 254–264); registered and extracted in R347.
- **verbiscer_et_al_2007_enceladus_geometric_albedos:** The abstract reports mean E-ring satellite geometric albedos “approximate or exceed unity” (*Science* 315(5813) (2007), p. 815); registered and extracted in R347.
- **Verdict:** Open rc-780 to add the two complete references to `CITATIONS.md`. Applied rc-283 addressed the ceiling’s fit-quality-policy interpretation; this bibliography gap remains. No cutoff or data value is changed.
- Extracted: extracted_data/r900_asteroidcatalog_albedo_ceiling_bibliography_gap.csv.

## R901 — Incomplete references for the H-to-diameter constant (2026-11-18)

- **asteroidcatalog_diameter_constant_bibliography_gap_code_current_2026:** At AsteroidCatalog main `a2c527c09eb39618d7fd26b2b180f730ea906b8b`, `physics.py` lines 140–156 names Campins et al. (1985) for V_sun and IAU 2012 Resolution B2 for AU_KM. `CITATIONS.md` lines 120–138 has only an author-year mention for Campins and no IAU-resolution entry.
- **campins_1985_absolute_calibration_1_5um:** Campins et al. (1985), *The Astronomical Journal* 90:896–900, p. 898, reports the combined solar V magnitude −26.762 ± 0.017; the full source is registered and extracted in R155.
- **iau_2012_resolution_b2_astronomical_unit:** IAU 2012 Resolution B2, p. 1, defines the astronomical unit as “149 597 870 700 m exactly”; full text and extraction are hosted in General_Research.
- **Verdict:** Open rc-781 for the complete source chain behind the 1329 km diameter constant. No formula or value change is inferred.
- Extracted: extracted_data/r901_asteroidcatalog_diameter_constant_citation_chain.csv.

## R929 — AsteroidCatalog bibliography and constant citations applied upstream (2026-11-18)

AsteroidCatalog a626c81aff22d0e2342cfa48bf08db2d77506c1f (PR #34, package 0.13.3, data contract 1.11.0 unchanged). Comments, CITATIONS.md and the changelog only; with docstrings set aside, `physics.py`, `derive.py` and `enrich.py` parse to the same ASTs as a2c527c, so no output moved.

- rc-665, rc-666, rc-781: full entries for `elkins_tanton_2020_psyche_preflight`, `tholen_1984_asteroid_taxonomy_dissertation`, `campins_1985_absolute_calibration_1_5um` and `iau_2012_resolution_b2_astronomical_unit`.
- rc-797, rc-798, rc-799, rc-804: the twelve 0.13.2 comparators now carry titles, journal details and DOI or LPI links.
- rc-681: `G_SI` is commented as CODATA 2022 (`nist_sp961_2022_codata_constants`).
- rc-779, rc-780, rc-695: `santos_sanz_2012_tnos_cool_iv_sdo_do_albedo_h_correlation`, `buratti_veverka_1984_voyager_satellite_photometry`, `verbiscer_et_al_2007_enceladus_geometric_albedos` and `trilling_mueller_et_al_2010_exploreneos_i` are cited as comparators with the scope limits the candidates name.
- rc-609, rc-610: `rubin_burbine_2026_no_exotic_matter_asteroids` backs the 8.0 gate; the 3.6 carbonaceous cap is labelled provisional beside `macke_2011_carbonaceous_chondrite_density_porosity`'s CO grain densities to 3.78.

Verdict: all thirteen closed as applied. Extracted data: none new; the candidates' existing files apply.

## R948 — Cross-source absolute-magnitude tolerance (2026-11-18)

`asteroidcatalog_h_agreement_tolerance_code_current_2026`: AsteroidCatalog main `18fc306b335e785f59612ade12dcc7b3254ba214`, `merge.py` lines 187–190 sets `MEASURED_FIELDS["absolute_magnitude_h"]` to `kind="diff"` and `tolerance=0.30`. The adjacent comments cite Pravec et al. (2012) for catalog-H bias and characterize 0.30 mag as the H agreement cutoff.

`pravec_2012_absolute_magnitudes_wise_albedos`: the preprint abstract, p. 3, reports catalog-H bias under 0.1 mag for large asteroids and a mean `(Hcatalog − H) = −0.4 to −0.5` near H≈14 (R155 extraction, `extracted_data/r155_queue_open_copies_key_numbers.csv`). Those mean offsets do not give the residual distribution between the catalogs being merged or the cutoff's rejection sensitivity by H range.

**Verdict:** Open rc-814 to establish the cutoff against paired source-H residuals and uncertainty by magnitude range, or label 0.30 mag as a policy threshold and report its sensitivity. This is separate from rc-605's 0.75-mag H-to-diameter plausibility margin. No numeric replacement inferred. Extracted: `extracted_data/r948_asteroidcatalog_h_agreement_tolerance.csv`.

## R952 — Cross-source mass-agreement tolerance (2026-11-19)

`asteroidcatalog_mass_agreement_tolerance_code_current_2026`: AsteroidCatalog main `18fc306b335e785f59612ade12dcc7b3254ba214`, `merge.py` lines 187–198 sets `MEASURED_FIELDS["estimated_mass_kg"]` to a ratio tolerance of 0.25. The preceding comment says published masses scatter by “tens of percent” and cites Carry (2012).

`carry2012`: Abstract p. 1 covers 287 bodies with mass and volume estimates and reports “about one third” of density estimates more precise than 20% (General_Research extraction, `extracted_data/unhosted_sources_key_numbers.csv`). That is density-estimate precision, not pairwise mass residuals between the merged catalogs, and does not calibrate the 0.25 threshold.

**Verdict:** Open rc-817 to measure pairwise source-mass differences by source method and uncertainty, and report how the cutoff affects agreement results; alternatively label 0.25 as a policy threshold and provide sensitivity. This is separate from the density screens in rc-606/rc-608 and the H-agreement cutoff in rc-814. No numeric replacement inferred. Extracted: `extracted_data/r952_asteroidcatalog_mass_agreement_tolerance.csv`.

## R953 — Cross-source diameter and albedo agreement tolerances (2026-11-19)

`asteroidcatalog_diameter_albedo_agreement_tolerances_code_current_2026`: AsteroidCatalog main `18fc306b335e785f59612ade12dcc7b3254ba214`, `merge.py` lines 137–156 calls its tolerances a reading of typical catalogue precision, not fitted; lines 187–198 set diameter to a 0.10 ratio tolerance and albedo to 0.25. The same code warns that catalogs share upstream WISE/NEOWISE surveys, so agreement can repeat the same measurement.

`mainzer_2011_neowise_thermal_model_calibration`: Abstract p. 1 says the study used 50 independently measured radar/in-situ diameter objects and reports “minimum relative diameter and albedo errors of ~10% and ~20%, respectively.” Section 4, printed p. 9, gives minimum systematic WISE/NEOWISE errors of 5–10% for diameter and 10–20% for albedo, under the stated thermal-model and observation conditions. These per-fit errors do not establish the pairwise residual distribution or rejection sensitivity of the catalogs AsteroidCatalog merges; the 25% albedo cutoff also exceeds the paper’s approximate 20% minimum.

**Verdict:** Open rc-818 to calibrate the diameter and albedo cutoffs against paired source residuals by method and population, and report agreement/rejection sensitivity. If retained as policy thresholds, state the per-fit scope of Mainzer et al. and explain the 25% albedo margin. Keep both cutoffs pending that review; no numeric replacement inferred. Distinct from rc-605’s H-to-diameter plausibility window, rc-607’s albedo floor, rc-814’s H-agreement cutoff and rc-817’s mass-agreement cutoff. Extracted: `extracted_data/r953_asteroidcatalog_diameter_albedo_tolerance_calibration.csv`.

## R956 — AsteroidCatalog rotation-period agreement cutoff lacks calibration (2026-11-19)

At AsteroidCatalog main d41fec8cfd04b244815dbc43b64a6fa6ca1e39a8, `asteroid_catalog/merge.py` lines 149–152 says a rotation period is “precise enough that 2% catches the half/double-period ambiguity”; lines 198–200 set `rotation_period_h` to `kind=ratio`, `tolerance=0.02`, and `sigma=None` (`asteroidcatalog_rotation_agreement_tolerance_code_current_2026`). The merge code calls its agreement cutoffs a reading of typical catalogue precision, not fitted, but gives no paired-source residual basis or sensitivity for the rotation-period cutoff. SsODNet selects the first positive best-ranked spin solution; JPL maps `rot_per` to the same field.

Verdict: open rc-819 to calibrate the cutoff against paired source periods or label it as a policy threshold; 0.02 remains unchanged. Extracted data: `extracted_data/r956_asteroidcatalog_rotation_agreement_tolerance.csv`.

## R957 — AsteroidCatalog per-source mass-uncertainty screen (2026-11-19)

`asteroidcatalog_mass_sigma_screen_code_current_2026`: AsteroidCatalog main `d41fec8cfd04b244815dbc43b64a6fa6ca1e39a8`, `asteroid_catalog/merge.py` lines 168–171 describes a mass with sigma at least its value as “no determination”; lines 456–468 implement the `S >= V` rejection before testing density plausibility. README.md lines 299–300 repeats the rationale. The one-sigma lower endpoint is zero at equality and negative above it.

CHANGELOG.md line 916 records a historical 153 Hilda example at `3.04e18 ± 7.04e19 kg`; that example demonstrates a rejected high-uncertainty mass but does not calibrate the threshold. No source-specific sensitivity or alternative-cutoff comparison is reported.

**Verdict:** Open rc-820 to define this as a positive one-sigma lower-bound policy and report rejection sensitivity by source. Keep the current threshold; no numeric replacement inferred. Distinct from rc-257, rc-606/rc-608 and rc-817. Extracted: `extracted_data/r957_asteroidcatalog_mass_relative_sigma_screen.csv`.

## R977 — AsteroidCatalog’s Thomas et al. (2000) Eros citation is missing (2026-11-19)

- `asteroidcatalog_eros_thomas_2000_citation_gap_code_current_2026`: AsteroidCatalog main `d41fec8cfd04b244815dbc43b64a6fa6ca1e39a8`, `asteroid_catalog/merge.py` lines 290–293 attributes the imported “17.6 km diameter” for 433 Eros to “Thomas et al. 2000.” Current `CITATIONS.md` §3 contains no Thomas et al. 2000 entry.
- `thomas_2000_shape_eros_from_near_imaging`: the official SsODNet bibliography lists *The Shape of Eros from NEAR Imaging Data* as BibRef `2000Icar..145..348T` (PDF p. 179); the publisher DOI record identifies *Icarus* 145(2), 348–350, DOI `10.1006/icar.2000.6406`. The article itself was not read.

**Verdict:** open `rc-841` to add the full citation, scoped to the imported diameter. This is separate from `rc-768`’s property-bibref export question and applied `rc-174`’s density convention correction; no numeric replacement inferred. Extracted data: none (bibliographic gap only).

## R982 — AsteroidCatalog Tempel 1 density citation (2026-11-19)

- thomas_2013_tempel1_nucleus_two_flybys: printed p. 455 says “The updated density is” 470 + 780−230 kg m⁻³. Converted using 1000 kg/m3 per g/cm3, this is 0.470 +0.780/-0.230 g/cm3, with a lower endpoint of 0.240 g/cm3. AsteroidCatalog physics.py gives 0.47 +0.78/-0.24 g/cm3 for its Tempel 1 comparator.
- AsteroidCatalog CITATIONS.md section 3 abbreviates the source as “Thomas, P. C., et al. (2013), Icarus”; NASA NTRS 20140010174 gives the title, Icarus 222(2), pages 453-466, and DOI 10.1016/j.icarus.2012.02.037.

**Verdict:** Open rc-847 to clarify the lower-uncertainty notation and rc-848 for a full bibliography entry. Keep the 0.25 g/cm3 floor unchanged under separate open rc-606. Extracted: extracted_data/r982_tempel1_density_thomas_2013.csv.

## R985 — AsteroidCatalog Tempel 1 and Eros references completed upstream (2026-11-19)

At AsteroidCatalog main 0d50c85bb7de8a21b2ce4d5cce4ebe87e35f3277 (PR #37, 0.13.6), `physics.py` and CITATIONS.md give 9P/Tempel 1 as 0.47 +0.78/-0.23 g/cm3, as `thomas_2013_tempel1_nucleus_two_flybys` prints it (470 +780/-230 kg/m3, p. 455), with 0.24 as the lower end (rc-847). CITATIONS.md section 3 gives that paper in full (rc-848) and adds `thomas_2000_shape_eros_from_near_imaging` as the source ssoBFT names for its 17.6 km Eros diameter (rc-841). The 0.25 g/cm3 floor is unchanged.

Verdict: rc-841, rc-847, rc-848 closed as applied. Extracted data: none new.

## R990 — AsteroidCatalog distance rules named heuristics upstream (2026-11-19)

At AsteroidCatalog main 8ffd710f2f2e826ec716287be29c0380da15ba51 (PR #38, 0.13.7; comments and one docstring only), `physics.py` calls the 4.6 AU D rule a heuristic, with 266 orbit-inferred D rows below the 5.05-5.35 AU Trojan span (rc-580), and the 5.5 AU icy override a heuristic about bulk composition reaching 8,382 rows, 31 of them sourced non-D labels (rc-581). Thresholds and outputs unchanged.

Verdict: rc-580, rc-581 closed as applied. Extracted data: none new.

## R993 — AsteroidCatalog screens and agreement tolerances labelled policies, with measured sensitivity (2026-11-19)

At AsteroidCatalog main d75487241acb328f2db8b147638dc9ec54144604 (PR #39, 0.13.8; comments, README and changelog only), the merge screens and cross-source agreement tolerances are labelled data-quality policies with their measured sensitivity. Screens were re-run one threshold at a time on a 2026-11-19 four-source build captured before `_resolve_measured` (1,582,348 merged rows): albedo floor 0.005/0.01/0.02/0.03 refuses 101/178/1,968/20,376 measured albedos (rc-607); the H-diameter window at 0.25-1.5 mag refuses 104-45 source diameters, 72 at 0.75 (rc-605); the density floor at 0.10-0.50 refuses 45-60 masses, 49 at 0.25 (rc-606); the 5.0 record ceiling at 4.5-8.0 refuses 57-40, 49 at 5.0, with Kalliope's 4.18 confirmed and 38 source masses over 5.0 on their own diameters, some with sub-1% stated sigma (rc-608); the sigma >= k x value rule refuses 165/55/49/46/46 masses at k = 0.5-2.0 (rc-820). On the published data-2026-11-13 spreads, the current tolerances flag 6.7% of H pairs (44% at H 10-14; rc-814), 3.3% of diameter and 61% of albedo pairs (rc-818), 42% of 431 mass pairs (rc-817) and 15.0% of rotation pairs, 7.2% at a factor of 2 (rc-819). Every threshold and output is unchanged.

Verdict: rc-605, rc-606, rc-607, rc-608, rc-814, rc-817, rc-818, rc-819, rc-820 closed as applied. Extracted data: extracted_data/r993_asteroidcatalog_screen_agreement_sensitivity.csv.

## R994 - AsteroidCatalog sensitivity round reference (2026-11-19)

- `asteroidcatalog_density_ceiling_policy_code_current_2026`: AsteroidCatalog main `d75487241acb328f2db8b147638dc9ec54144604`, `physics.py:113-120` reports the density-screen sensitivity on a four-source 0.13.7 build and points to "General_Research R991".
- `asteroidcatalog_mass_sigma_screen_code_current_2026`: `merge.py:189-191` repeats the R991 pointer for the sigma/value sensitivity counts. The current values and policy interpretation are recorded in the R993 Domain 01 extraction.
- R991's log entry says it opened rc-860 and rc-861 for Spacecost bibliography gaps. R993's `extracted_data/r993_asteroidcatalog_screen_agreement_sensitivity.csv` contains the screen-sensitivity results; no value replacement is inferred.

**Verdict:** Open rc-862 to correct the upstream round pointer to R993 or the exact extraction path. Thresholds and catalog values did not change. Extracted data: `extracted_data/r993_asteroidcatalog_screen_agreement_sensitivity.csv`.

## R996 — AsteroidCatalog sensitivity pointer corrected upstream (2026-11-19)

At AsteroidCatalog main 8bdd8dbdd326d8c6150106fa5bc96f51d2fe2698 (PR #40, 0.13.9), the screen and agreement sensitivity figures cite R993 and extracted_data/r993_asteroidcatalog_screen_agreement_sensitivity.csv instead of R991 (rc-862). Values unchanged.

Verdict: rc-862 closed as applied. Extracted data: none new.

## R999 — AsteroidCatalog MP3C version provenance (2026-11-19)

- mp3c_minor_planet_physical_properties_catalogue: MP3C documentation directs users to query mp3c_main.version to record the database version.
- asteroidcatalog_mp3c_version_capture_code_current_2026: At AsteroidCatalog main 8bdd8dbdd326d8c6150106fa5bc96f51d2fe2698 (0.13.9), fetch_mp3c() still requests mp3c_main.best joined to mp3c_main.body and the mp3c_main.name alias table only. The release manifest records source counts but no per-build MP3C version.
- Verdict: Keep rc-772 open; the registry's standalone MP3C version observation is not release-specific. No catalog values changed.
- Extracted: extracted_data/r999_asteroidcatalog_mp3c_version_provenance_recheck.csv.

## R1002 — AsteroidCatalog records the MP3C database version per build (2026-11-19)

At AsteroidCatalog main f360a3c02daabee87a7dd225a6cb76966e792ecf (PRs #41 and #43, 0.13.10 and 0.13.12, data contract 1.11.0), each build reads `mp3c_main.version` for `mp3c_minor_planet_physical_properties_catalogue` (live read here: version 3.2.0-beta.1, created 2024-02-13T09:44:37, revision 2acaa66e) and carries it through build_info.json into manifest.json `build_info` and the release notes, or records it unavailable (rc-772). Values unchanged.

Verdict: rc-772 closed as applied. Extracted data: none new.

## R1009 — AsteroidCatalog current data-release citation (2026-11-22)

`asteroidcatalog_current_release_readme_2026` calls `data-2026-10-21b` “The current release” (README.md lines 16–19) and gives 1,575,889 bodies, contract 1.10.0 and build package 0.12.0. `asteroidcatalog_release_data_2026_11_13` is the newer data tag and the Economicspace Stage 1 pin. Its installed manifest gives 1,580,325 bodies, contract 1.11.0 and build package 0.13.2. **rc-870** asks the README to cite the November release and its manifest facts where it describes the current catalog.

Extracted data in `extracted_data/r1009_asteroidcatalog_current_release_attribution.csv`.

## R1016 — 2018 DT spectrum and radar spin constraint (2026-11-22)

- `devogele_etal_2019_manos_visible_spectroscopy`, Appendix A Table 6 (arXiv PDF p. 23), assigns “Q” to the visible spectrum of 2018 DT taken with DCT on 2018-02-25. `virkki_etal_2022_arecibo_nea_radar_2017_2019`, Table 1 p. 4, prints “Q” and cites Devogèle et al. in note 6. `asteroidcatalog_release_data_2026_11_13` gives the same body (SPK 50799735) `spectral_type=M`, `spectral_type_source=source` and a blank `spectral_type_tholen` at H=27.1. `asteroidcatalog_2018_dt_taxonomy_precedence_code_2026` shows that the merge fills spectral-type gaps in source order and enrichment labels a populated input “source.” The M-selected row has a 13.855 m derived diameter, 3.90 g/cm³ estimated density and 0.50 metal fraction. The current Q inputs at the same H imply 10.065 m, 2.70 g/cm³ and 0.06. **rc-878** calls for tracing M and citing and reconciling the MANOS observation.
- `virkki_etal_2022_arecibo_nea_radar_2017_2019`, Table 2 p. 31, gives 2018 DT bandwidths of “6.0” Hz on February 26 and “5.5” Hz on March 7. Section 3 equation (1) relates bandwidth, projected diameter, spin and subradar latitude. The release has zero spin determinations and `economicspace_2018_dt_rotation_inputs_2026` uses 10.222 h at worksheet I65, giving 5.111 h at S95. Taking the 13.855 m spherical diameter estimate as an upper bound on projected breadth gives a 3.838 min upper bound on period at 6.0 Hz. A 10.222 h period requires at least 2,214 m projected breadth at that bandwidth. **rc-879** calls for citing the echoes and testing their effect on the solar-power example under explicit size and spin assumptions.

Extracted data in `extracted_data/r1016_2018_dt_taxonomy_and_radar.csv`.

## R1021 — Rotation precision for fast near-Earth asteroids (2026-11-22)

- `alarcon_etal_2026_ttt_fast_nea_rotation`, arXiv v1 Table 2, lists 126 confirmed principal-axis rotators, including 2025 WR7 “5.44 ± 0.22” s and 2025 KS1 “8.012 ± 0.019” s. All 126 designations join to `asteroidcatalog_release_data_2026_11_13`, the installed release whose CSV matches its manifest SHA-256. Each reports one rotation source and provider SsODNet. Both named bodies carry 0.002 h, or 7.2 s, in the release.
- In the full join, 29 values differ by more than the paper’s stated plus-or-minus interval and 14 differ by more than 2% of its central value. All 16 paper periods under 60 s match the release after rounding to 0.001 h, a 3.6 s step. `asteroidcatalog_ssodnet_spin_import_code_2026` takes the first positive ranked value, returning it as a float. **rc-885** asks for the upstream observation and precision to be traced across the selected solution and export.

Extracted data in `extracted_data/r1021_ttt_principal_axis_rotation_precision.csv`.

## R1022 — Euclid spin fits and unresolved period alternatives (2026-11-22)

- `irureta_goyena_etal_2026_euclid_ecliptic_asteroid_periods`, arXiv PDF Table A.2 p. 16 and Table A.3 p. 17, shows three fitted-period preview rows and 16 “Candidate super-fast rotators.” The three likelihood-ranked periods are alternate solutions. Section 5.2 reports aliases in 76% of the 889 fits, and recommends follow-up for the roughly 3 km bodies 1992 RC4, 1999 XN26 and 2000 GP60.
- All 19 designations join to `asteroidcatalog_release_data_2026_11_13`. The three preview bodies and 15 of the candidate fast rotators have a blank `rotation_period_h` and zero sources. Medkeff has 2.59 h from JPL SBDB with two sources overall. Its Euclid solutions are 1.922 ± 0.008 h, 3.90 ± 0.03 h and 2.58 ± 0.01 h. Four of the 16 candidates have an alternative central period at or above 2.2 h. `asteroidcatalog_ssodnet_spin_import_code_2026` selects the first positive ranked SsODNet period. **rc-886** asks for the Euclid evidence to retain the alternatives and fit indicators when evaluating the blank or single-period catalog rows.

Extracted data in `extracted_data/r1022_euclid_rotation_candidates.csv`.

## R1028 — Binary asteroid diameter and mass scope (2026-11-22)

- asteroidcatalog_release_data_2026_11_13 gives 185851 (2000 DP107) a diameter of 0.960 ± 0.043 km, mass 4.623 × 10¹¹ kg and density 0.998 g/cm³. naidu_etal_2015_2000_dp107_radar_shape, arXiv PDF p. 7, Table 3, gives “Equivalent diameter” 0.863 km ±5% with volume 0.337 km³ for the primary. Section 3.5 (arXiv PDF p. 9) gives primary mass (4.656 ± 0.43) × 10¹¹ kg and density 1.381 ± 0.244 g/cm³. Holding the catalog mass fixed and using 0.863 km gives 1.374 g/cm³. Under asteroidcatalog_binary_mass_diameter_basis_code_2026, the optional spherical spin threshold moves from 3.304 to 2.816 h, both above the installed 2.7754 h period. **rc-894** records the radar volume and primary mass citation.
- asteroidcatalog_release_data_2026_11_13 gives 617 Patroclus a diameter of 106 ± 11 km, mass 1.4184 × 10¹⁸ kg and density 2.274 g/cm³. mueller_etal_2010_patroclus_menoetius_spitzer, arXiv PDF pp. 38–39, assigns 106 ± 11 km to Patroclus and 98 ± 10 km to Menoetius. It gives 145 ± 15 km as the pair’s area-equivalent diameter. grundy_etal_2018_patroclus_menoetius_mutual_orbit, arXiv PDF p. 4, Table 2, gives “System mass” (1.410 ± 0.029) × 10¹⁸ kg in the circular orbit fit. The combined thermal volumes imply 128.71 km of volume-equivalent diameter and 1.270 g/cm³ at the catalog mass. **rc-895** records the component-size and system-mass mismatch.

Extracted data in extracted_data/r1028_dp107_patroclus_mass_diameter_basis.csv.

## R1032 — Antiope and Hermes binary mass and diameter scope (2026-11-23)

- asteroidcatalog_release_data_2026_11_13 gives 90 Antiope 97.64 ± 3.08 km, 8.312 × 10¹⁷ kg and 1.705 g/cm³. descamps_etal_2009_antiope_binary_shape, printed p. 103 Table 1, gives “Mass” (8.3 ± 0.2) × 10¹⁷ kg for the binary solution. Its Table 3 on p. 107 gives two Roche ellipsoids and 1.28 ± 0.04 g/cm³ after the modeled crater correction. The uncorrected ellipsoids imply 108.17 km combined volume-equivalent diameter. bartczak_etal_2014_antiope_sage_model, arXiv PDF p. 6 Table 2, gives “Equivalent radii” of 40.4 and 40.2 km and system mass (9.14 ± 0.62) × 10¹⁷ kg. Those radii imply a 101.55 km combined diameter and 1.516 g/cm³ at the installed mass. **rc-903** records the need for a matched system volume and orbit mass.
- asteroidcatalog_release_data_2026_11_13 gives 69230 Hermes 0.80 ± 0.037 km, 4.852 × 10¹¹ kg and 1.81 g/cm³ with mass and density flagged as measured. marchis_etal_2012_spitzer_multiple_asteroid_systems, arXiv PDF p. 27 §6.4.10, gives “an effective diameter” of 0.8 ± 0.1 km for the system and 566 ± 71 m for the components. Two 566 m spheres give a 0.8004 km area-equivalent diameter and a 0.7131 km volume-equivalent diameter. asteroidcatalog_antiope_hermes_measurement_scope_code_2026 treats a surviving source mass as measured and computes density using one sphere. **rc-904** records the diameter basis and need to identify how the source mass was obtained.

Extracted data in extracted_data/r1032_antiope_hermes_binary_measurement_scope.csv.

## R1038 — Camilla and Kleopatra in the taxonomy density evidence (2026-11-23)

- asteroidcatalog_camilla_kleopatra_taxonomy_evidence_2026 gives Camilla 2.28 ± 0.29 g/cm³ under `DENSITY_EVIDENCE["X"]` and Kleopatra 4.27 ± 0.86 g/cm³ under `DENSITY_EVIDENCE["Xe"]`. Both match the individual entries in carry2012 Table 1 on PDF pp. 21–22, with 210.68 km and 127.47 km diameters respectively. Both tuples appear in the installed taxonomy JSON, which matches the release manifest hash.
- berthier_etal_2018_camilla_shape_and_satellite_dynamics, arXiv PDF p. 1 and §6.1 on p. 9, gives a “spherical-volume-equivalent diameter” of 254 km, a satellite-dynamics mass of 1.12 × 10¹⁹ kg and density 1.28 ± 0.13 g/cm³ at 3σ. The hash-verified asteroidcatalog_release_data_2026_11_13 catalog row gives 254.0 km, 1.12 × 10¹⁹ kg and 1.3053 g/cm³. **rc-911** records the newer individual density and its uncertainty convention.
- marchis_etal_2021_kleopatra_shape_and_density, ESO PDF p. 1, gives the “volume equivalent diameter” 118.75 ± 1.40 km and density 3.38 ± 0.50 g/cm³. broz_etal_2021_kleopatra_multipole_orbits, ESO PDF p. 1, identifies 2.97 × 10¹⁸ kg as Kleopatra’s primary mass from the two moon orbits. The installed row gives 118.717 km, 2.96361 × 10¹⁸ kg and 3.3829 g/cm³. **rc-912** records the paired shape and orbit evidence for the individual taxonomy example.

Extracted data in `extracted_data/r1038_camilla_kleopatra_density_evidence.csv`.

## R1043 — Eugenia and Elektra in the taxonomy density evidence (2026-11-23)

- asteroidcatalog_eugenia_elektra_taxonomy_evidence_2026 pins AsteroidCatalog main 059b5c7d7c70f73fc66b74ddae7dfe3dd73ab87a. Its C example gives 45 Eugenia 1.34 ± 0.29 g/cm³ and its Ch example gives 130 Elektra 1.84 ± 0.22 g/cm³. Both match the individual entries in carry2012 Table 1 (PDF pp. 20–21) and appear in the installed taxonomy JSON. Both installed artifact hashes match the asteroidcatalog_release_data_2026_11_13 manifest.
- vernazza_etal_2021_vlt_sphere_main_belt_survey, Table 1 p. 6, gives a “volume-equivalent diameter” of 188 ± 2 km for Eugenia, a mass of (5.8 ± 0.1) × 10¹⁸ kg and density 1.66 ± 0.07 g/cm³ at 1σ. adam_2017 §4.1 gives 186 ± 4 km and 1.69 ± 0.11 g/cm³ using an adopted satellite-orbit mass. The release selects 187.6 km and 5.63210 × 10¹⁸ kg from SsODNet, yielding 1.62920 g/cm³. **rc-918** records the shape and mass evidence for the C-type example.
- fuksa_etal_2023_elektra_quadruple_orbits_and_shape, pp. 1 and 6–7, gives a “volume-equivalent diameter” of 201 ± 2 km for Elektra, a mass of (6.606 +0.007/−0.013) × 10¹⁸ kg from the three-moon solution, and bulk density 1.536 ± 0.038 g/cm³. vernazza_etal_2021_vlt_sphere_main_belt_survey Table 1 gives 199 ± 2 km and 1.55 ± 0.07 g/cm³. The release selects 199.0 km and 6.52804 × 10¹⁸ kg from SsODNet, yielding 1.58207 g/cm³. **rc-919** records the joint shape and orbit evidence for the Ch-type example.

Extracted data in extracted_data/r1043_eugenia_elektra_density_citations.csv.

## R1047 — Sylvia and Eurybates density provenance (2026-11-23)

- asteroidcatalog_sylvia_eurybates_density_basis_2026 pins AsteroidCatalog main 059b5c7d7c70f73fc66b74ddae7dfe3dd73ab87a. Sylvia's X example, 1.31 ± 0.15 g/cm³, matches carry2012 PDF p. 21 Table 1. Its P example, 1.39 ± 0.08 g/cm³, matches adam_2017 PDF p. 13 Table 4. carry_etal_2021_sylvia_shape_and_moon_dynamics, p. 4 §4, gives a “volume-equivalent diameter” of 271 ± 5 km, a mass of (1.44 ± 0.01) × 10¹⁹ kg and density 1.378 ± 0.045 g/cm³. The hash-verified asteroidcatalog_release_data_2026_11_13 row gives 272.925 km, 1.45873 × 10¹⁹ kg and 1.37040 g/cm³. **rc-927** records the individual estimates and their volume and mass sources.
- The same release gives Eurybates 69.3 ± 1.4 km, 1.4992 × 10¹⁷ kg and 0.860322 g/cm³. Both inputs are tagged SsODNet. mottola_etal_2023_eurybates_orus_shape_models, abstract and p. 10 Table 3, gives the same “surface-equivalent spherical” diameter and a separate 167,000 km³ convex volume. The installed diameter gives 174,260 km³ under the spherical calculation. At fixed installed mass the published convex volume gives 0.8977 g/cm³. brown_etal_2021_eurybates_queta_orbit_density, arXiv PDF pp. 6–7 §3, gives a satellite-orbit mass of (1.51 ± 0.03) × 10¹⁷ kg and 1.1 ± 0.3 g/cm³ with the earlier WISE volume assumption. Mottola et al. §4.4 assigns class C from the phase curve. The release reports spectral_type P and a blank Tholen field. **rc-928** records the diameter-equivalence and classification provenance.

Extracted data in extracted_data/r1047_sylvia_eurybates_density_citations.csv.

## R1054 — Mission size and mass provenance for Mathilde and Lutetia (2026-11-23)

- asteroidcatalog_release_data_2026_11_13, as installed by Economicspace, gives 53.0 ± 2.6 km and (1.030 ± 0.0438) × 10¹⁷ kg for 253 Mathilde from SsODNet, yielding 1.321329 g/cm³. thomas_etal_1999_mathilde_shape_near, p. 19 Table I, gives “Mean radius” 26.5 ± 1.3 km and “Volume” 7.8 × 10⁴ km³ nominal. yeomans_etal_1997_mathilde_near_tracking_mass, p. 2106 abstract, gives (1.033 ± 0.044) × 10²⁰ g. The nominal NEAR mass and volume give 1.32436 g/cm³. carry2012, arXiv PDF p. 34, Table A.1 entry M14, gives the installed mass and uncertainty. **rc-937** records the direct size and mass citations.
- The same release gives 98 ± 2 km (JPL SBDB) and (1.700 ± 0.014) × 10¹⁸ kg (SsODNet) for 21 Lutetia, yielding 3.449626 g/cm³. sierks_etal_2011_lutetia_rosetta_shape, p. 487, gives “volume-equivalent diameter” 98 ± 2 km and an imaging volume of (5.0 ± 0.4) × 10⁵ km³. patzold_etal_2011_lutetia_rosetta_tracking_mass, p. 491, gives a flyby Doppler mass of (1.700 ± 0.017) × 10¹⁸ kg. The installed mass uncertainty matches carry2012, arXiv PDF p. 30, Table A.1 entry M104, which cites Pätzold et al. and gives a 17.6% smaller uncertainty than the original paper. **rc-938** records the spacecraft references and the separate uncertainty provenance.

Extracted data in extracted_data/r1054_mathilde_lutetia_mission_mass_shape.csv.

## R1055 — Gaspra and Šteins diameter conventions (2026-11-23)

- asteroidcatalog_release_data_2026_11_13, as installed in Economicspace, gives 12.2 km for 951 Gaspra from JPL SBDB, with a blank diameter_sigma_km and disagreement among four sources. veverka_etal_1994_gaspra_galileo_size, p. 2 abstract, gives “average radius” 6.1 ± 0.4 km and principal diameters of 18.2, 10.5 and 8.9 km. The average radius doubles to 12.2 ± 0.8 km. **rc-939** records the matching Galileo scale and its uncertainty.
- The same release gives 5.160 ± 0.167 km for 2867 Šteins from JPL SBDB. pds_2013_rosetta_steins_plate_shape, “Shape Model Characteristics,” gives a mean radius of 2.70 ± 0.2 km and a volume-equivalent radius of 2.63 ± 0.2 km. The latter doubles to 5.26 ± 0.40 km. At fixed assumed density, 5.26 km would raise the inferred mass by 5.93%. **rc-940** records the shape comparison and the citation gap for the selected fit.

Extracted data in extracted_data/r1055_gaspra_steins_mission_diameters.csv.

## R1066 — Measurement provenance for Ida and Pallas (2026-11-23)

- asteroidcatalog_release_data_2026_11_13, as installed in Economicspace, selects 31.4 ± 1.2 km and (4.2 ± 0.6) × 10^16 kg from SsODNet for 243 Ida. thomas_etal_1996_ida_galileo_shape, p. 20 abstract, gives “mean radius of 15.7 ± 0.6 km” and model volume 16,100 ± 1,900 km³. belton_etal_1996_ida_galileo_encounter_mass, p. 1 abstract, gives the matching mass in grams from Dactyl orbit constraints and a bulk density of 2.6 ± 0.5 g/cm³. The release density 2.590966 g/cm³ is reproduced by dividing its mass by the volume of a 31.4 km sphere. **rc-960** records the Galileo source attribution and derived density.
- asteroidcatalog_release_data_2026_11_13 selects 512.588 ± 5.336 km and (2.052555 ± 0.004859) × 10^20 kg from SsODNet for 2 Pallas. marsset_etal_2020_pallas_sphere_shape_density, p. 570, gives a “volume-equivalent diameter” of 513 ± 6 km, average mass (2.04 ± 0.03) × 10^20 kg and density 2.89 ± 0.08 g/cm³. vernazza_etal_2021_vlt_sphere_main_belt_survey, Table 1, gives 511 ± 4 km, (2.042 ± 0.027) × 10^20 kg and 2.92 ± 0.08 g/cm³. The release density 2.910656 g/cm³ falls in both intervals. Its quoted mass uncertainty is about one-fifth of either published uncertainty. **rc-961** records the selected estimates and their uncertainty provenance.

Extracted data in extracted_data/r1066_ida_pallas_size_mass_and_density.csv.

## R1067 — Hygiea and Interamnia measurement provenance (2026-11-24)

- asteroidcatalog_release_data_2026_11_13, as installed in Economicspace, selects 428.923 ± 11.522 km and (8.217293 ± 0.049693) × 10^19 kg for 10 Hygiea, both from SsODNet. The release derives 1.988805 g/cm³ and reports mass_sources_agree=False. vernazza_etal_2020_hygiea_sphere_shape_mass, pp. 136–137, gives “volume-equivalent radius” 217 ± 7 km, mass (8.32 ± 0.80) × 10^19 kg and density 1.944 ± 0.250 g/cm³. vernazza_etal_2021_vlt_sphere_main_belt_survey, Table 1, gives 433 ± 8 km and (8.74 ± 0.69) × 10^19 kg. The installed mass uncertainty is about one-sixteenth of the 2020 estimate's. **rc-962** records the uncertainty basis and underlying references.
- asteroidcatalog_release_data_2026_11_13 selects 332.0 ± 5.41 km and (3.227403 ± 0.045817) × 10^19 kg for 704 Interamnia, both from SsODNet. The release derives 1.684381 g/cm³ and names JPL SBDB in mass_screened_out. hanus_etal_2020_interamnia_adam_shape_mass, Table 2, gives 332 ± 6 km and (3.79 ± 1.28) × 10^19 kg. fienga_etal_2009_inpop08_asteroid_masses, p. 1683 Table 3, gives 1.623 ± 0.010 in 10^-11 solar masses, restated in Hanuš Table A.4 as (3.23 ± 0.02) × 10^19 kg. **rc-963** records the near match to the INPOP08 central estimate and the separate uncertainty and screening provenance. The published data-2026-11-13 release has no ssodnet_property_refs.csv asset.

Extracted data in extracted_data/r1067_hygiea_interamnia_size_mass_and_provenance.csv.

## R1068 — Geographos and Toutatis density methods and diameter geometry (2026-11-24)

- asteroidcatalog_release_data_2026_11_13, as installed in Economicspace, selects 2.441 ± 0.044 km and (1.599268 ± 0.409606) × 10^13 kg for 1620 Geographos, both SsODNet. rozitis_green_2014_geographos_yarkovsky_mass, pp. 4 and 8 Tables 3–4, gives “Effective diameter” 2.46 ± 0.03 km for the fixed light-curve model with 5.04 ± 0.07 km maximum equatorial diameter. It fits 2100 +550/−450 kg/m³ and (1.62 +0.39/−0.33) × 10^13 kg in the same model. The density central value applied to the installed diameter reproduces the installed mass. **rc-964** records the property references and mass method.
- asteroidcatalog_release_data_2026_11_13 selects 2.725 ± 0.194 km and (7.702515 ± 3.043469) × 10^12 kg for 4179 Toutatis, both SsODNet. dziadura2023, p. 10 Table A.1, uses 2.73 ± 0.19 km and fits 727 +226/−245 kg/m³. Its diameter reference is huang_etal_2013_toutatis_change2_flyby, p. 2 Table 1, “Size (diameter) Major axes.” The geometric mean of the first set, 4.60 × 2.29 × 1.92 km, is 2.72457 km. hudson_etal_2003_toutatis_radar_shape, p. 346, gives an “equal volume ellipsoid” with axes 1.70 × 2.03 × 4.26 km, equivalent to a 2.44973 km sphere. The installed sphere gives 1.376 times that volume. The Yarkovsky density central value applied to the installed diameter reproduces the installed mass. **rc-965** records the disputed diameter geometry and paired mass lineage.
- economicspace_verification_sheet_density_label_2026_11_24, lines 1430–1434, emits “measured” for bulk density when the installed row carries density_measured=True. Both rows do, with 2.100 and 0.727 g/cm³. The study matches support checking the underlying method on both properties. The release lacks the per-property reference sidecar. **rc-966** records the worksheet method citation.

Extracted data in extracted_data/r1068_geographos_toutatis_yarkovsky_and_shape.csv.

## R1084 — Albedo uncertainty across X and Xc composition cutoffs

- `asteroidcatalog_x_complex_albedo_boundary_uncertainty_code_2026` — AsteroidCatalog `taxonomy.py` lines 1066–1096 use measured albedo cutoffs of 0.10 and 0.30. `enrich.py` lines 199–213 pass albedo without its uncertainty and retain the pre-split measurement group. The class used for composition is a point estimate.
- `mainzer_etal_2011_neowise_spectrophotometric_taxonomic_albedos` — The preprint's “New Tholen EMP Category” column (Table 2, pp. 27–28) gives 11785 (Xc) as M at 0.101 ± 0.021 and 3367 (X) as E at 0.303 ± 0.059. The pinned composition exporter changes these from M to P and E to M at the lower endpoints. Their modeled metal fractions change from 0.50 to 0.02 and from 0.10 to 0.50, respectively. Two other threshold-crossing fixtures and two same-class controls are recorded. Verdict: the measured branch lacks an uncertainty flag for the inferred composition (rc-995).
- Extracted data: `extracted_data/r1084_x_complex_albedo_boundary_uncertainty.csv`.

## R1099 — Rotation lower bounds and selected point periods (2026-11-24)

- warner_harris_pravec_2021_ephemerides_lightcurve_parameters, *Minor Planet Lightcurve Parameters*, pp. 8069–8271, Period column, gives “>1.90” h for 8812 Kravtsov, “>1.02” h for 38535 (1999 UO42), and “>1.73” h for 66167 (1998 VG28). asteroidcatalog_release_data_2026_11_13, the Economicspace Stage 1 cache, selects JPL SBDB values of 1.90, 1.02 and 1.73 h respectively, with no source-screen flag for those values. The two records agree numerically and differ in the period relation. The published table also gives “>1.30” h for 50684, whose catalog period is blank and JPL source is marked screened.
- asteroidcatalog_rotation_bound_selection_and_economicspace_inputs_2026, JPL scalar mapping and merge selection, exports a point rotation period. Economicspace’s pinned spin and eclipse helpers treat the three selected periods as below equatorial lift at the catalog densities and return 0.95, 0.51 and 0.865 h darkness at a 50% dark fraction. With no point period, the spin test is false and the dark-period assumption is 5.111 h in the same fixture. **rc-1014** records the qualifier and citation gap.

Extracted data in extracted_data/r1099_rotation_lower_bounds_in_selected_periods.csv.

## R1106 — Daphne mass confidence and diameter provenance (2026-11-30)

- carry_etal_2019_daphne_shape_and_satellite_mass, p. 4 Table 3 for the Peneius orbit, reports the primary mass as 6.10 ± 0.89 × 10¹⁸ kg and states “Uncertainties are given at 3σ.” imcce_daphne_ssocard_mass_and_diameter_2026, DataCloud mass ID 1849, carries the same mass and error. asteroidcatalog_release_data_2026_11_13 row 41 imports the error as estimated_mass_sigma_kg. asteroidcatalog_ssodnet_mass_confidence_convention_2026 averages the magnitudes of the input error bounds and applies the README's one-sigma lower-bound screen to that scalar. The imported interval is 14.59% of the point estimate, or 4.86% after dividing by the stated multiplier. Both pass the screen for Daphne. Economicspace's mineable cap uses the point estimate times the configured mining fraction. **rc-1023** records the confidence-level and citation gap.
- For the diameter, carry_etal_2019_daphne_shape_and_satellite_mass, p. 3 Table 1, reports 187 ± 21.5 km at 3σ. imcce_daphne_ssocard_mass_and_diameter_2026, DataCloud diameter IDs 169720, 169722, and 169724, gives 187 ± 13 km from vernazza_etal_2021_vlt_sphere_main_belt_survey (p. 6 Table 1), 187 ± 7.15 km from Carry et al., and 188 ± 5 km from adam_2017 (p. 13 Table A.2). Applying berthier_2023_ssodnet, p. 5 Eqs. (1) and (2), reproduces the catalog's 187.611 ± 6.365 km weighted diameter. The 6.10 × 10¹⁸ kg mass and weighted diameter give 1.7642345 g/cm³, matching row 41.

Extracted data in extracted_data/r1106_daphne_mass_sigma_and_diameter_provenance.csv.

## R1208 — AsteroidCatalog values labelled beside comparators; measured bodies cited (2026-12-03)

At AsteroidCatalog branch rc-round-1 commit 9d8e553db5e305aa5762ad4f7cf8ab21c0408408 (0.15.1, data contract 1.13.0 unchanged): comments, docstrings, CITATIONS.md and CHANGELOG only. With docstrings set aside, `taxonomy.py` and `mineralogy.py` parse to the same syntax trees as main 2ed3cc6, and the reference CSVs re-export byte-identical.

- rc-870: README already names `data-2026-12-03` (1,596,882 bodies, contract 1.13.0) as the current release, later than the November release the row proposed; no edit was needed.
- rc-562: the Cb 1.40 comment gives its rationale, `carry2012` Table 3 p. 26 (1.43 ± 0.74, N = 6, at 50%; 1.25 ± 0.21, N = 3, at 20%), and records `simda2024`'s 1.79 median (N = 13) as an unreconciled 0.39 g/cm3 gap.
- CITATIONS.md gains "Measured bodies", one entry each with the papers General_Research read: rc-937 (Mathilde), rc-938 (Lutetia), rc-939 (Gaspra), rc-940 (Šteins), rc-960 (Ida), rc-961 (Pallas), rc-962 (Hygiea), rc-963 (Interamnia), rc-964 (Geographos). The entries also state what each provider cites, from `berthier_2023_ssodnet` ssoCards (card datetime 2026-09-14) and `jpl_sbdb_small_body_database` phys-par records, both read 2026-12-03. JPL's Šteins diameter, 5.160 ± 0.167 km, is the NEOWISE fit (ref Mainzer et al. 2011, ApJ 741, 68). The cards combine 4 diameter and 33 mass estimates for Pallas, 3 and 33 for Hygiea, and 2 and 31 for Interamnia. For Geographos and Toutatis the card mass cites Berthier+2023, SsODNet's product of a Yarkovsky density and the diameter.
- rc-965, partly applied and open: the Toutatis entry traces the 2.725 km mean extent against the 2.44973 km radar equal-volume ellipsoid. The radar volume is not adopted.

Verdict: 11 closed as applied; rc-965 open. Extracted data: `extracted_data/r1208_measured_body_provider_references.csv` (61 rows: card values, errors and bibrefs; JPL values, sigmas and refs).

## R1209 — AsteroidCatalog density evidence dated; Bennu phases named in B notes (2026-12-03)

At AsteroidCatalog branch rc-round-1 commit ef161c62881183640503797e34b31e4013e1bb43 (0.16.0, data contract 1.14.0): `DENSITY_EVIDENCE` bodies become (name, density, sigma, reference), shipped in `taxonomy.json`. Carry's class averages and every class estimate are unchanged, and a new test holds each body to a reference.

- rc-911: Camilla `carry2012` 2.28 ± 0.29 is marked historical (210.68 km); `berthier_etal_2018_camilla_shape_and_satellite_dynamics` 1.28 ± 0.13 at 3 sigma is added (254 km, 1.12e19 kg).
- rc-912: Kleopatra 4.27 ± 0.86 is marked historical (127.47 km); `marchis_etal_2021_kleopatra_shape_and_density` 3.38 ± 0.50 is added, with `broz_etal_2021_kleopatra_multipole_orbits`'s 2.97e18 kg primary mass.
- rc-918: Eugenia 1.34 ± 0.29 is marked historical; `vernazza_etal_2021_vlt_sphere_main_belt_survey` 1.66 ± 0.07 and `adam_2017` 1.69 ± 0.11 are added.
- rc-919: Elektra 1.84 ± 0.22 is marked historical; `fuksa_etal_2023_elektra_quadruple_orbits_and_shape` 1.536 ± 0.038 and Vernazza et al. 2021's 1.55 ± 0.07 are added.
- rc-927: Sylvia is marked historical under both X (Carry, 278.14 km) and P (`adam_2017`, 273 km, 1.48e19 kg). `carry_etal_2021_sylvia_shape_and_moon_dynamics` 1.378 ± 0.045 is added under X only, so P's computed average does not count one body twice.
- Registry correction: JPL SBDB's physical-parameter ref (Icarus 309, 134-161) and the ssoCard's mass bibref (Pajuelo+2018), both read 2026-12-03, name M. Pajuelo as first author. `berthier_etal_2018_camilla_shape_and_satellite_dynamics` therefore has its authors_short and INDEX short name corrected; the id is unchanged. AsteroidCatalog cites the paper as Pajuelo et al. 2018.

Verdict: rc-911, rc-912, rc-918, rc-919, rc-927 closed as applied. Extracted data: none new.

## R1210 — AsteroidCatalog reference map, X-type albedo intervals and 2000 DP107's volume (2026-12-03)

At AsteroidCatalog branch rc-round-1 commits 96c97b42bf6d3849f4f11a79c1f82b6556dd51f7 (0.17.0, data contract 1.15.0) and 96195b91c42920f00ad6c072c47c49a1ab05abbf (0.18.0, data contract 1.16.0):

- rc-995: new column `comp_class_albedo_range` gives the P/M/E class at albedo ± 1 sigma for an X or Xc split by albedo, written `P-M` or `M-E` where the interval crosses a cut. `comp_class` and `spectral_type` are unchanged. The tests use `mainzer_etal_2011_neowise_spectrophotometric_taxonomic_albedos`'s 11785 (0.101 ± 0.021, `P-M`) and 3367 (0.303 ± 0.059, `M-E`).
- rc-894: `merge.SHAPE_MODEL_VOLUMES` takes `naidu_etal_2015_2000_dp107_radar_shape` Table 3's primary volume, 0.337 km3 ± 15%. 185851's diameter becomes 0.8634 ± 0.0432 km and its density 1.372 g/cm3 at the unchanged 4.62e11 kg primary mass (was 0.960 km, 0.998). Naidu's own figure is 1.381 ± 0.244, the second route the table requires. Only that row moves.
- rc-928, partly applied and open: the ssoCard names `mottola_etal_2023_eurybates_orus_shape_models` for the 69.3 km surface-equivalent diameter. Its convex volume (1.67e5 km3) would give 0.898 for 0.860 g/cm3, but it is not adopted: the volume's uncertainty was not read, and the table takes no entry without one.

Verdict: rc-995, rc-894 closed as applied; rc-928 open. Extracted data: none new.

## R1211 — AsteroidCatalog body records: 2018 DT's class, Daphne's 3-sigma bar, three period bounds (2026-12-03)

At AsteroidCatalog branch rc-round-1 commits 90d066f9facd01f0338f7d50f55a14e3ced66989 (0.19.0, data contract 1.17.0) and 0c3f4aa302a95f7d8b89498d50e6e5e4c29ce878 (CITATIONS.md only), `merge.py` gains three cited body-record tables. Each record is applied only while its source still supplies the value it was written against; otherwise the build warns.

- rc-878: 2018 DT reads Q from `devogele_etal_2019_manos_visible_spectroscopy` Table 6 over SsODNet's M, which the ssoCard cites to Mahlke+2022 with no measured albedo behind it. The class and everything read off it move; `spectral_type_reference` names both classes.
- rc-1023: Daphne's 8.9e17 kg bar stays as given, beside `estimated_mass_sigma_level` 3 from `carry_etal_2019_daphne_shape_and_satellite_mass` Table 3. No other input in the audit is at another confidence level.
- rc-1014, partly applied: 8812, 38535 and 66167 carry `rotation_period_relation` `>`. JPL SBDB's per-object `rot_per` notes for all three read "lower-limit"; the bulk query has no qualifier field. SsODNet's independent points are 8812 at 8.046 ± 0.295 h (Sergeyev+2025) and 38535 at 55.11 ± 0.01 h (Ďurech & Hanuš 2023). The merge leaves them unselected.
- rc-885, partly applied: the ssoCards give 2025 WR7, KS1 and MP1 as 0.002, 0.002 and 0.004 h with zero error, citing `alarcon_etal_2026_ttt_fast_nea_rotation`, so the rounding happens at SsODNet. CITATIONS.md qualifies the precision.
- rc-895, rc-903, rc-904, re-checked: CITATIONS.md records each binary's ssoCard references. Hermes's mass is SsODNet's product of the `Bin-PheMu` density (Descamps2008) and the 0.80 km sphere (method Computed). The scope changes are not made.
- rc-928, re-checked: the publisher HTML of `mottola_etal_2023_eurybates_orus_shape_models` gives Table 3's convex volume with no uncertainty. This was not checked against the PDF.

Verdict: rc-878, rc-1023 closed as applied; rc-1014, rc-885, rc-895, rc-903, rc-904, rc-928 open. Extracted data: `extracted_data/r1211_body_record_provider_reads.csv`.

## R1212 — AsteroidCatalog binaries sized as systems; a measured period over a known bound (2026-12-03)

At AsteroidCatalog branch rc-round-1 commit 3ac9f9e847d4be5fc91e12c0b99e393e2e85e225 (0.20.0, data contract 1.18.0), the owner's decisions of 2026-12-03 are applied: a binary's row is the system, and a measured period outranks a known lower limit. A `mass_method` column publishes the ssoCard's mass method. The component volumes come from the papers already registered; no new source.

- rc-895: `mueller_etal_2010_patroclus_menoetius_spitzer` components summed: 617 Patroclus 128.71 km, density 2.27 → 1.27 g/cm³. Second route: `grundy_etal_2018_patroclus_menoetius_mutual_orbit`'s system mass gives 1.26.
- rc-903: both `bartczak_etal_2014_antiope_sage_model` components: 90 Antiope 101.55 km, density 1.71 → 1.52. Bartczak's own mass over the same volume is their 1.67 ± 0.23.
- rc-904: `marchis_etal_2012_spitzer_multiple_asteroid_systems`'s two 566 m components: 69230 Hermes 0.7131 km. SsODNet's computed mass is set aside, and the measured 1.81 g/cm³ gives 3.44e11 kg (`mass_measured` False, `density_measured` True).
- rc-1014, partly applied: 8812 → 8.046 h and 38535 → 55.11 h (SsODNet points; relation `=`); 66167 keeps 1.73 h, `>`. Still open for the Economicspace consumers.

Verdict: rc-895, rc-903, rc-904 closed as applied; rc-1014 open. Extracted data: none new; the component figures are in `extracted_data/r1028_dp107_patroclus_mass_diameter_basis.csv` and `extracted_data/r1032_antiope_hermes_binary_measurement_scope.csv`.
