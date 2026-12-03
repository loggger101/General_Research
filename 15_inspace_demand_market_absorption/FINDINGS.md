# Domain 15 — In-space demand & market absorption

Backings: spacevalue `spacevalue/catalog.py` `IN_SPACE_UTILITY`, `IN_SPACE_UTILITY_BY_DESTINATION`, `IN_SPACE_ANNUAL_DEMAND_KG` and `_DEMAND_SHARE_BY_CLASS`, and `modules/calc.py` `market_model`, `demand_elasticity` and `surplus_price_fraction`: how much of a delivered kilogram sells at each destination, and at what price.

Created in Round 75 (2026-09-27). Blocks are appended one per round, newest last. Since R161 the engineering basis of each utility row is in domains 28-30; this domain keeps the market side.

## R75 - Domain opened (2026-09-27; no sources yet)

Upstream calls these "the single biggest soft assumption in the in-space case". Read at economicspace@1f470d4.

| cell | current value | upstream's stated basis |
|---|---|---|
| `mineral_value.py` `IN_SPACE_UTILITY` (base: LEO, cislunar, Mars orbit) | water 1.00; Fe, Ni, Co, Cu, nickel-iron, awaruite 0.70; magnetite 0.40; carbon 0.40; troilite 0.30; silicates 0.25; organics 0.20; everything else, precious metals included, 0.0 | "ENGINEERING JUDGEMENTS, NOT MEASUREMENTS" |
| `IN_SPACE_UTILITY_BY_DESTINATION` `geo` | water 0.80; metals 0.15; magnetite, troilite, silicates, carbon, organics 0.05 | a GEO depot refuels and services; nothing is manufactured there |
| `IN_SPACE_UTILITY_BY_DESTINATION` `lunar_surface` | water 0.60; iron, nickel-iron, awaruite 0.45; magnetite 0.25; silicates 0.03 | local FeO, ilmenite and polar ice compete |
| `IN_SPACE_UTILITY_BY_DESTINATION` `mars_surface` | water 0.25; iron, nickel-iron, awaruite 0.40; magnetite, troilite 0.15; organics 0.05; silicates, carbon 0.02 | ground ice, hydrated regolith and CO2 compete |
| `IN_SPACE_ANNUAL_DEMAND_KG` | leo 500,000; cislunar 100,000; mars_orbit 60,000; lunar_surface 50,000; geo 40,000; mars_surface 20,000 kg/yr | "JUDGEMENT, not measurement; no such market exists". geo = ~550 GEO satellites at ~70 kg/yr (no source); mars_orbit scaled from DRA 5.0 |
| `_DEMAND_SHARE_BY_CLASS` | propellant 0.55, structural 0.25, shielding 0.15, chemical 0.05, trace 0.0005 | "JUDGEMENT, like everything else in this block" |
| `calc.py` `market_model` | `capacity_cap`: constant price up to a kg/yr ceiling | modelling choice; `elasticity` is the alternative |
| `calc.py` `demand_elasticity` | 0.5 in P/P0 = (1 + Q/Q_market)^(-1/eps), only in `elasticity` mode | "0.5 is inelastic, which is right for precious metals: doubling world supply quarters the price"; no source |
| `calc.py` `surplus_price_fraction` | 0.5 of full price past a ceiling | "there is no market study behind it" |

**What a source has to supply:** what an in-space buyer would pay relative to launching the mass, by commodity and destination; quantified demand forecasts (depot propellant, GEO station-keeping, base consumables); the class mix of what an outpost imports; measured PGM and minor-metal demand elasticities and price responses to supply shocks.

**Also relevant, registered elsewhere:** `hein2020` (d22), `usgs_mineral_commodity_summaries_2026` (d06), `dra5_2009_human_exploration_of_mars` (d03).

**Boundary:** domain 6 holds prices and terrestrial production ceilings; this domain how much sells, at what discount, and the in-space ceilings.

## R80 - First sources (2026-09-28)

Four NTRS papers hosted, one companion registered:

- `lynch_2024_iss_logistics_mass_and_crew_time` (ICES-2024-132): "roughly 134 metric tons of logistics were delivered to the ISS" Oct-2017 to Dec-2023 (~21.5 t/yr); the leo ceiling of 500,000 kg/yr is ~23x that. The six SAO categories (consumables, maintenance, spares, outfitting, utilization, packaging) are the nearest analogue to the class shares; consumables dominate (SpX-24 2.8 of 3.1 t; Progress 80 3.1 of ~3.4 t; NG-17 1.5/1.0/0.85/~0.54 t). Figure 2's percentages are raster-only. `extracted_data/r80_iss_delivery_history_tableA1.csv`.
- `lynch_et_al_2023_logistics_rates_beyond_leo` (AIAA 2023-4617): 436.7 kg for 2 crew x 14 days on the lunar surface (non-regenerative ECLSS), ~31 kg per crew-day; water and gas with carriers 306.8 kg (~70%). The lunar_surface ceiling is ~4x that rate. `extracted_data/r80_lunar_surface_example_tables16-21.csv`.
- `chu_2006_goes_r_stationkeeping_momentum_management` (AAS 06-046): N-S ~50 m/s and E-W ~1.3 m/s per year (OCR prints "d s"; the daily figures confirm m/s); no propellant mass. At an assumed Isp 250 s that is ~85-113 kg/yr for a 4,000-5,000 kg spacecraft (+~3.7 m/s/yr with daily 25 Nms momentum dumps), the same order as upstream's ~70.
- `tiffin_friz_2022_space_superhighway_systems_analysis` (AIAA ASCEND 2022): cislunar tug-and-depot network; "A fairly conservative 9.2 km/s total DV to reach a 200 km circular LEO"; NRHO-to-LEO return "over 7 km/s"; each tug completes 2-3 missions in 10 years.
- `tiffin_friz_rosenthal_2022_space_superhighway_cost_analysis`: the cost companion, read in full in R134.

`extracted_data/r80_inspace_demand_key_numbers.csv`.

## R84 - First demand forecasts (2026-09-30)

- **Kornuta et al. 2019** (`kornuta_2019_commercial_lunar_propellant_architecture`, read from a co-author copy): near-term lunar propellant demand 450 t/yr (2,450 t water, $2.4B revenue), ~4.5x the cislunar row; early customer need ~1,640 t/yr; Moon-only scenario 100 t/yr (2x lunar_surface). Seven scenarios priced from $7,500/kg (Moon only) to $1,482/kg (all customers); electrolysis 4.41 kWh/kg; NPV positive in every multi-customer case at 10%; ~$4B initial investment at $35k/kg to the surface.
- **NG LunA-10** (`northrop_grumman_2024_luna10_lunar_rail_network`, T4, public release, hosted): $1.6B-$8B a year = 500-2,500 t/yr of cislunar propellant transport under a Starship price ladder ($300-600/kg LEO, ~$1,400-2,600/kg GEO, ~$2,000-3,800/kg Moon); 100 t per deep-space trip; GEO refuelling >300 t/yr.
- **Steinert et al. 2024** (`steinert_2024_lunar_depot_flight_cost_location`, CC BY, hosted): delivered cost of ilmenite-reduction oxygen to an NRHO depot; delta-v 2,414.35-2,985.65 m/s; base 23.9 t O2/yr.
- **Birch et al. 2026** (`birch_2026_roxy_pilot_plant_economics`, CC BY, hosted): a ~1 t O2/yr pilot plant reaches IRR up to +47.4% selling oxygen and metals: life support precedes propellant.

**rc-056** opened as a note recording these. `extracted_data/r84_cislunar_demand_forecasts_key_numbers.csv`.

## R92 - Per-satellite GEO station-keeping mass (2026-10-01)

- **rawlin_majcher_1991_nssk_mass_comparisons_ep_systems** (TM-105153, hosted): 46 m/s/yr NSSK over 15 years, 1640 kg dry: chemical 459.3043 kg (30.62 kg/yr, Isp 310 s; Tsiolkovsky check within +0.18%), ion 69.28853 kg (4.62 kg/yr, Isp 2,467 s) at ~+210.8 kg dry mass.
- **ksc_pd_ed_1253_arcjet_thruster_design** (hosted): "N/S stationkeeping propellant mass comparison for a 12 Year, 1700 kg dry mass satellite": hydrazine 532 kg, biprop 373, resistojet 373, arcjet 207 (+~20 kg dry) = 44.3 / 31.1 / 31.1 / 17.3 kg/yr; ~49 m/s/yr N/S, up to 80% of total station-keeping propellant.
- **mc_dowell_2025_space_activities_gcat** (read, no licence): Jan 2026 GEO active payloads 613 within GPZ +/-100 km, 638 including 18 in graveyard (dead 779, debris 510), so "~550" is low by 11.4-16.0%.

All N/S-only figures sit below the ~70 kg total as they should. **rc-057** proposes ~44,600-46,400 kg/yr at upstream's own 72.7 kg per satellite. `extracted_data/r92_geo_stationkeeping_propellant_key_numbers.csv`.

## R113 - NASA's ISRU production scale (2026-10-04)

- `sanders_kleinhenz_2024_isru_space_mining_unoosa` (read, not hosted): NASA's unfunded vision: 30-60 t per lander mission, 100s-1000s t/yr cislunar, 100s t/yr for Mars transportation, 10s of t/yr as the first commercial goal.
- `araghi_2022_nasa_lunar_isru_technology_overview` (hosted): first-plant targets of at least 10 t O2/yr, 15,000 kg/yr icy-regolith processing, 10,000 kg/yr oxygen clean-up, 10s of t/yr electrolysis, each for 3 years.

cislunar 100 t/yr is at the bottom of NASA's band; lunar_surface 50 t/yr matches "10s of t/yr"; Mars rows (80 t/yr) sit below "100s". Bounds only. `extracted_data/r113_isru_production_targets.csv`.

## R114 - GEO station-keeping studies; commodity elasticities (2026-10-04)

| source | station-keeping propellant | note |
|---|---|---|
| `lamorte_2020_geostationary_satellite_electric_propulsion_master_thesis` (T4) | 65.3 kg/yr chemical; 11.1 kg/yr Hall | one satellite, one year |
| `snyder_2001_iepc_172_dual_mode_spt_geosynchronous_satellites` | 244 kg xenon over 15 years (~16 kg/yr) | 3,500 kg dry, 48.5 m/s/yr N/S |
| `sovey_pidgeon_1990_advanced_propulsion_leo_geo_platforms` | arcjet 51%, ion 25% of the hydrazine baseline; ~138 kg/yr chemical implied | 8,000 kg-class platform |
| `oleson_1995_advanced_propulsion_geo_insertion_nssk` | assumptions only (Isp 600-3,160 s, tankage 0.07-0.15) | 15-year NSSK model |
Chemical fits 70 kg/yr (65 to ~138 by size), electric cuts it to ~11-16 kg/yr, and the row does not say which fleet it assumes: a clarification for the owner.

`bogmans_2024_power_of_prices_commodity_supply_demand_elasticities` (IMF WP 2024/077): minerals "particularly inelastic", copper and zinc demand near zero, oil and coal below 0.2, rising with horizon; no PGMs. `vertier_2025_banque_de_france_eco_notepad_419_price_elasticity_critical_mineral_supply`: for eight critical minerals incl. PGMs a 1% demand-driven price rise raises output ~0.5% over five years (0.2-1%), a supply elasticity. `sanders_2010_iac_lunar_isru_isecg_reference_architecture`: ~250 kg O2/yr demonstration scale. `esa_2019_space_resources_strategy`: Luxembourg study's EUR 73-170B space-resources revenue over 2018-2045 (EUR 2.7-6.3B/yr), excluding propellant oxygen and asteroid PGMs. `extracted_data/r114_gr_links_key_numbers.csv`.

## R134 - Superhighway cost companion read (2026-10-07)

`tiffin_friz_rosenthal_2022_space_superhighway_cost_analysis` (NTRS 20220012942, 18 pp; copyright flag, so read only, though the PPTX title slide says US government work: hosting is the owner's call): "The combined demand for propellant resupply and payload delivery in cislunar space for NASA’s Moon to Mars campaign in addition to commercial ventures will likely exceed 1,000 t in the upcoming decades" (a decade-scale total); reusable SEP tugs need ~2x dV and deliver 40-83% less per mission, breaking even at 1,000 t to NRHO; tug life 10 -> 15 years cuts cost up to 10%; halving LV reuse cost (assumed 10% of production) cuts it 3/9/21% for 250 / 1,000 / 10,000 t campaigns; Xe "thousands of dollars per kg" vs Kr hundreds; chemical propellant <0.1% of campaign cost. `extracted_data/r134_superhighway_cost_key_numbers.csv`.

## R151 - Cislunar-economics papers registered (2026-10-10)

All closed to this machine, `registered_not_pulled` (DOWNLOADS.md):

- **bennett_xie_dempster_2022_moon_neas_cislunar_propellant** (Acta 190:409-412): Moon vs NEA propellant sourcing cost, for the utility factors.
- **entrena_2017_emerging_cislunar_economy_framework** (Acta 141:209-218): framework for the `market_model` choice.
- **keravala_tietz_stone_2013_shackleton_propellant_depot_architecture** (New Space 1(2):91-100): first commercial depot business case, per-kg fuel pricing.
- **kutter_sowers_2016_cislunar1000_self_sustaining_space_economy** (AIAA SPACE 2016): cislunar transport demand scale.

Held back: Barry 2024 (paid proceedings) and Kuhns 2021 (lunar-ice production, not demand).

## R156 - FAA Aerospace Forecast commercial-space chapters (2026-10-12)

Both hosted (US government work):

- **faa_2025_aerospace_forecast_commercial_space** (FY2025-2045): FY2024 had 148 licensed operations, "the highest posted in U.S. history" (824 since 1989; p4); forecast 174-183 (FY2025) to 259-566 (FY2034), totalling 2,067 / 4,010 (p5); SpaceX 83% of FY2024's 142 launches (118; Rocket Lab 12, Virgin Galactic 4, Blue Origin 3, ULA 2, Firefly 2, Stratolaunch 1); the space economy "between $1.4 trillion and $2.3 trillion by 2035, up from $630 billion in 2023", launch costs "fallen 10-fold over the last 20 years" (p8). ISAM and cislunar operations named as demand drivers.
- **faa_2024_aerospace_forecast_commercial_space** (FY2024-2044): "from a low-high range of 134-156 in FY2024 to a low-high range of 195-338 by FY2028" (p5); actuals 2015: 14, 2016: 17, 2017: 22, 2018: 35, 2019: 32, 2020: 33, 2021: 64, 2022: 74, 2023: 113.

Demand-scale context, no per-kg price. `extracted_data/r156_faa_launch_demand_forecast_key_numbers.csv`.

## R164 - Candidate (2026-10-14)

rc-123: cite the IMF elasticities (below 0.5 short-run) and not the Banque de France supply figure for `demand_elasticity`. Text in `revision_candidates_closed.csv`.

## R310 - A positive surplus-price floor does not guarantee a bounded fleet optimum (2026-11-01)

`economicspace_spacevalue_capacity_market_implementation_2026`: economicspace
`MODEL.md:777-784` at 54e30b0ae82be71c987f08feb95630502b7f54f0 says surplus sales leave
the objective turning over on its own and calls `1.0` "the only setting that would
genuinely remove the ceiling". The active surplus fraction is 0.5 (`modules/calc.py:526`);
`max_fleet_ships` is 64 (L946). The price floor permits unlimited surplus quantity at that
fraction, so declining marginal revenue does not itself prove an interior optimum.

The original cost tail, programme-options and selection-key functions from calc.py and
`_delivery_window_yr` / `_capped_sale_value` from spacevalue cargo were executed together.
The latter two functions have the same blob at the consumer pin v0.2.0 and current main
873b91c1ce51fd2f5fe9ead63ce171d755e73011. This is a reduced mathematical ledger, not a
simulated asteroid: each delivery contains 2 kg of one commodity at normalized price 1;
its annual full-price ceiling is 1 kg/yr, mission duration 5 yr, cadence 1 yr, and each rig
can fly five campaigns. Recurring cost is 1.5 per delivery and one-time NRE is 10.
All other monetary ledger fields are zero, contingency multiplier is 1, WACC is zero,
and the learning factor is 1; the complete cost-tail input tuple is in the CSV.

| maximum fleet | surplus fraction | selected F | selected W | cost / revenue |
|---|---|---|---|---|
| 64 | 0.5 | 64 | 5 | 1.5077285512 |
| 128 | 0.5 | 128 | 5 | 1.5038850768 |
| 256 | 0.5 | 256 | 5 | 1.5019478082 |
| 64, 128 or 256 | 0 (wall control) | 1 | 5 | 1.9444444444 |

Each coarse ladder has forty options. Exhaustive enumeration of every integer fleet
through each cap crossed with W=1..5 gives the same selection using the original
`cost_revenue_ratio` key. All options are unprofitable, so that key minimizes cost/revenue.
The counterexample has a finite positive ceiling and five 1-year stays within a 15-year rig
life; it uses no missing-market exemption.

For W=5 the implemented window is `2/F-0.2/F^2`, revenue per delivery is
`1+1/F-0.1/F^2`, and cost is `1.5+2/F`. The ratio is therefore
`R(F)=(1.5*F^2+2*F)/(F^2+F-0.1)`. Exact-rational differentiation gives numerator
`-0.5*F^2-0.3*F-0.2` over the positive squared denominator: it strictly decreases for
all F>=1 and approaches 1.5. The fleet optimum is the search cap in this example.
Verdict: an interior optimum is contingent, and positive discounted marginal revenue can
leave fleet growth favourable indefinitely. `rc-240`: qualify the fleet-bound guarantee.
`extracted_data/r310_surplus_price_floor_fleet_bound.csv`.

The same record explicitly declares finite-programme window averaging (`cargo.py:996-1001`).
Its quantitative effect was checked separately: N=5,F=1,T=5,cadence=1 gives average window
1.8. Five 2-kg raw loads at price 1 and annual ceiling 1 yield total value 9.5 at half-price
surplus under pooled capacity, versus 8.0 when the documented first window of 5 and four
later windows of 1 are each cleared independently; with no surplus sale the totals are
9 and 6. Cargo 0.5 kg (no window binds) and 6 kg (every window binds) give equal totals
under both treatments. The averaging is an explicitly declared capacity-pooling assumption.
`extracted_data/r310_declared_window_averaging_comparison.csv`.

## R322 - Market-shaped cargo is priced after the engineering hold is fixed (2026-11-02)

Source `economicspace_market_capped_hold_engineering_record_2026`:
economicspace@54e30b0ae82be71c987f08feb95630502b7f54f0, `modules/calc.py`
and `MODEL.md`; spacevalue@873b91c1ce51fd2f5fe9ead63ce171d755e73011,
`spacevalue/cargo.py` and the committed cislunar price fixture; original
spacecost@860bef9902aa67fec705875cd52fdb8e6def159f reference rows.
MODEL.md L786-787 says the discount "changes what the ship carries, not just
what it is paid". calc.py L7343 calls the exported composition "What the
optimiser actually chose to load".

The settled engineering book uses the uncapped hold: refinery energy and
cargo water at calc.py L6622-6631, containment and return dry mass at L6632-6642,
then processing power, plant mass and launch mass at L6701-6746. The refinery
helper asks for an uncapped mix (cargo.py L523-548). The later programme-price
call supplies market caps (calc.py L7177-7200), but retains only revenue,
clearing, unsold and surplus fields. Its changed mix never replaces these
physical books or the original composition exported at L7344-7350.

Nine original full-evaluator cases use the actual Falcon 9 reusable, kerolox
and all 46 operational-cost rows. The synthetic body is 1e9 kg, half iron and
half water, density 2 g/cm3, at 1.2 AU; delta-v is 1,000 m/s per leg. The
concentrated cases process three times their cargo mass with recovery 0.9.
ISRU and aerocapture are off, propulsion is chemical, and launch windows,
boil-off and programme-scale search are disabled. The first cases disable
refinery to isolate cargo-water engineering; water liberation and volatile
containment remain enabled. Iron is 100 USD/kg with a 10 kg/yr full-price
market; water is 80 USD/kg with a nonbinding market. Default surplus fraction
is 0.5. The priced and physically booked loads differ:

| original case | exported/engineered hold | mix priced for sale | booked / required processing W |
|---|---|---|---|
| 1,000 kg solar | 1,000 kg iron | 12.5 kg iron + 987.5 kg water | 501.939 / 1,628.451 |
| 10,000 kg RTG | 10,000 kg iron | 14.1068 kg iron + 9,985.8932 kg water | 3,055.556 / 9,990.204 |

The solar result books no cargo water or containment, while the priced hold
requires 49.375 kg containment under the same 0.05 kg/kg water row. Its gross
value is 80,250 USD; selling the exported iron hold under the same ceiling,
window and discount gives 50,625 USD. The RTG result passes the configured
5,000 W limit despite its priced mix requiring 9,990.204 W at the same mining
duration. These term-level comparisons hold cargo/feed fixed; they are not
fully redesigned mass stacks.

Three fixed-N=1 diagnostics supply the same market caps to the engineering
mix calls, preserving the original numerical helpers. The solar case then
books 987.5 kg water, 49.375 kg containment and 1,628.451 W, with the same
80,250 USD revenue; its complete launch mass rises from 4,473.247 to
4,671.025 kg and total cost by 10.992M USD. The RTG diagnostic rejects at the
trial power check. The nonbinding-market diagnostic preserves the complete
original output. Original controls also retain a pure-iron hold when its
discounted price exceeds water's full price, and preserve the raw-ore path.
Disabling both water models removes those physical terms but leaves the
price/exported-mix disagreement. A zero-surplus hard-cap case also reshapes
the priced hold without updating engineering.

Two further original cases enable refinery and use the actual committed
cislunar fixture rows: iron/water pre-processing prices 5,065.7565/7,236.3403
USD/kg, annual markets 25,000/55,000 kg and refining energies 5/0.5 kWh/kg.
At N=1 the 1,000 kg pure-water hold faces no binding ceiling. At fixed N=320
(64 ships, five campaigns each), the same physical book remains pure water,
while the priced hold is 804.9927 kg water plus 195.0073 kg iron. Refining
energy is booked at 500,000 Wh versus 1,377,532.959 Wh for that mix. After
its smaller water-heating term, required processing is 2,048.832 W versus
1,870.865 W booked. Containment is conversely overbooked at 50 kg versus
40.2496 kg. Thus the mismatch can change physical requirements in either
direction and occurs with actual price, demand and energy inputs.

All accepted cases fit their separate body, cumulative-feed, throughput and
launch budgets; no electric-stage or ISRU discrepancy is needed. Independent
two-tier allocation, direct sale sums and phase-energy calculations reproduce
the six capped cases. Verdict: price, exported cargo and engineering do not
describe one mission. `rc-252`: couple priced, physical and exported cargo.
A power-infeasible maximum-revenue mix does not prove that every alternative
cargo is infeasible.
These are synthetic-body witnesses; population incidence and ranking effects
were not measured. `extracted_data/r322_market_capped_hold_engineering.csv`.

## R330 - Substitute commodities spend the same class import budget separately (2026-11-02)

Source `spacevalue_shared_class_market_budget_record_2026`:
spacevalue@873b91c1ce51fd2f5fe9ead63ce171d755e73011, `spacevalue/catalog.py`,
`spacevalue/cargo.py`, committed cislunar/Earth price fixtures and
`tests/test_tables.py`; economicspace@54e30b0ae82be71c987f08feb95630502b7f54f0,
`modules/calc.py`; AsteroidCatalog@66fb47aaeb17aa7e11c023773a39765c1aa793fb,
`reference/taxonomy_composition.csv` and `reference/mineral_phases_detailed.csv`.

The market definition says "within a class they are substitutes" and
"The four bulk classes partition the budget" (catalog.py L995-997). Cislunar
annual imports are 100,000 kg; shielding receives 0.15, structural 0.25,
propellant 0.55 and chemical 0.05 (L959,L1004-1010). These are declared
assumptions, not measured destination demand. `annual_market_kg` returns the
whole class allowance for each name (L1084-1087), then the exported table
records that number without the class market identity (L2604-2611).
`phase_market_key` returns a commodity's own name whenever it is in the
market table (cargo.py L856-859). Its explicit silicate-residual alias is
pooled, but olivine, pyroxene and other substitutes remain different keys.
The consumer carries those keys into its raw sale, nonbinding test and
beneficiation caps (calc.py L6961-6964,L7150-7186).

Thirty-three original raw-sale/knapsack calls use the committed net-price
fixtures and a one-year delivery window. Every allocation is observed
without changing the functions, and each output exactly matches an untraced
call. All 118 fixture annual-cap values match the current original cap
function. An independent continuous allocation first reproduces the original
market keys, then changes only full-price grouping to the declared in-space
classes, retaining Earth-sale markets. All 66 solutions satisfy supply,
payload and market constraints and have residual-potential optimality
certificates. The equal-price two-mineral result also has a closed-form check.

At the fixture price 1,603.050708496265 USD/kg, a raw 20,000 kg load split
equally between olivine and pyroxene sells all 20,000 kg at full price:
each 10,000 kg is below its separate 15,000 kg allowance. Together they
exceed the shielding class budget by 5,000 kg. Under the default half-price
surplus rule the same declared class budget gives:

| calculation | full-price kg | half-price kg | value USD |
|---|---|---|---|
| original separate commodity keys | 20,000 | 0 | 32,061,014.169925 |
| one shared shielding budget | 15,000 | 5,000 | 28,053,387.398685 |

The 4,007,626.771241 USD difference occurs in both raw and beneficiated
helpers. With a hard wall the values are 32,061,014.169925 and
24,045,760.627444 USD instead. These synthetic load sizes preserve the
original prices and annual-demand assumptions.

Using the committed S-type detailed composition, a 20,000 kg raw hold sells
17,280 kg of shielding phases at full price against the same 15,000 kg
class budget, although no individual commodity cap binds. Value is
38,161,839.329710 versus 36,334,361.522025 USD with the shared budget.
At a 100,000 kg hold, original raw pricing gives 54,900 kg full-price
shielding and 165,561,147.989735 USD, versus 133,580,286.355235 USD shared.
The beneficiated case, with 500,000 kg feed and recovery 0.9, gives full-price
structural/shielding/chemical mass 52,000/38,800/7,200 kg against
25,000/15,000/5,000 kg class budgets. Its original value is
292,737,345.009292 versus 227,684,295.005964 USD shared. The original C, D,
M and V reference compositions also give revenue differences in both paths.

Nineteen comparisons differ in value; fourteen revenue controls agree:
one product, nonbinding supply, the existing silicates/residual alias,
different classes, terrestrial markets, in-space downleg sales and equal
full/discount prices. Equal-tier prices can leave allocation labels tied;
observed full-price mass exceeds a class budget in twenty cases, including
the raw discount=1 case whose revenue does not change. Earth-sold Pt/Au
remain separate terrestrial markets despite sharing the trace label.

Verdict: per-commodity keys replicate a declared shared class allowance.
`rc-261`: preserve market identity and enforce shared class full-price budgets.
The adopted class shares, prices and programme window are unchanged. Tests
checking each exported cap against its own function (test_tables.py L45-56)
do not test aggregate class spending. This is a capacity-pricing witness;
complete mission redesign, prevalence in the catalogue and ranking effects
were not measured. `extracted_data/r330_shared_class_market_budget.csv`.

## R352 - Market accumulation extends beyond the programme calendar (2026-11-03)

`economicspace_spacevalue_programme_market_clock_record_2026` reads
economicspace@54e30b0ae82be71c987f08feb95630502b7f54f0 and
spacevalue@873b91c1ce51fd2f5fe9ead63ce171d755e73011. calc.py L4640
states a wave sells at `T + w × cadence`; L5725-5726 and L7491 report
programme span `T+(W-1)*cadence`. In contrast, cargo.py L990 totals
`duration + (N - 1) x cadence / F` market years, described as "years in
total" (L992), before dividing across N deliveries (L1041-1045).
calc.py L7141-7142 consumes this window; MODEL.md L751-759 repeats it.

For rectangular N=F*W, the market horizon exceeds the cost/reporting horizon
by `cadence*(1-1/F)`. A uniformly staggered fleet can produce the longer
horizon, but its within-fleet offsets do not appear in the stated wave
calendar or reported end. The diagnostic retains the existing wave
calendar and finite-programme capacity pooling, changing only the imported
window to `[T+(W-1)*cadence]/N` for F>1. It introduces no demand, price,
surplus, physical or financing coefficient.

Twenty-five synthetic raw single-phase fixtures run native, repeat,
clock-only diagnostic and repeat: 100 complete evaluate_asteroid consumers,
using original numerical function bodies, reference-only Stage 2, actual
source vehicles/kerolox and geometric transfers. Reliability, WACC, launch
windows, refinery and ISRU are off. Each selected tuple is asserted present
in the original ladder before restricting it; this is a mechanism test,
not an unrestricted fleet optimum. Independent 50-digit Decimal enumeration
of W sale epochs, each containing F deliveries, verifies the horizon
identity and rate-times-end budget.

For the 1-km magnetite fixture (3 g/cm3, a=1.2 AU, e=i=0, 10 h spin),
Falcon 9 reusable/kerolox with (N,F,W)=(64,64,1) is one of forty original
choices at the current 64-ship limit. Mission and programme duration are
both 1.8008760870758898 yr, but native market accumulation lasts
2.0469698370758898 yr. At the adopted 25,000 kg/yr full-price rate,
the programme sells 51,174.245926897245 kg at full price against
45,021.902176897245 kg accumulated by its reported end: 6,152.34375 kg
extra. The clock-only diagnostic closes that budget. Current half-price
surplus sales give per-mission gross 3,156,059.9973833505 versus
2,987,794.2024844512 USD, a 5.631773% uplift. Payload
1,003.4617809559003 kg, launch 17,400 kg and per-mission cost
653,609,865.2011702 USD stay exact.

Fifteen native books exceed the rate-times-reported-end budget, and all
fifteen diagnostics close it. Changes persist across F=50..1000, W=2/3/5,
distance, vehicle, mineral and hard-wall sensitivities. Ten full-book
controls are exact: N=1, serial F=1, small nonbinding parallel fleets,
elasticity and unbounded modes. Both repeated pairs match native
types/values/float.hex fingerprints; every field outside seven
price/clearing/profit metrics is exact. All returned books pass the source
checks exercised by the harness, and all examples remain unprofitable.

Verdict: `rc-287`, share one schedule across full-price accumulation,
programme end and dated programme costs. Retaining the longer staggered
schedule is an alternative if the associated calendar and reporting are
made consistent. The evidence does not reject capacity pooling or re-pin
demand; it measures no observed-body incidence or catalogue ranking.
Twenty-four runtime/method blobs match pinned metadata; all four live main
comparisons are identical. `extracted_data/r352_programme_market_clock.csv`
contains full inputs/books, clock certificates and the reproduction harness.

## R361 - Current GEO active-fleet count (2026-11-08)

The `geo` row of `spacevalue/catalog.py` `IN_SPACE_ANNUAL_DEMAND_KG` is
44,600 kg/yr. Its comment derives this from 613 active GEO payloads in GCAT's
January 2026 Table 22 and the prior row's implied 72.76 kg/payload/yr.

`celestrak_satcat_gpz_active_2026`: the current CelesTrak SATCAT query for
active payloads in the GEO Protected Zone returned 565 records on 2026-11-08;
the SATCAT page says its data are current through 2026-11-07 22:58:29 UTC.
The response has 536 operational, 21 partially operational, 7 backup and 1
spare payloads. CelesTrak defines the GEO Protected Zone as GEO altitude
plus/minus 200 km. The GCAT Table 22 row is labelled GPZ plus/minus 100 km;
Figure 8 clarifies that this means GEO plus/minus 300 km, not GEO plus/minus
100 km. The GCAT band is therefore wider, and the 565 and 613 counts are not
from matched spatial bands.

Holding the existing per-payload rate fixed, 44,600 x 565 / 613 = 41,108
kg/yr, 3,492 kg/yr (7.83%) below the current ceiling is only an arithmetic
diagnostic: because the spatial bands differ, it is not a like-for-like demand
revision. The count comparison does not independently validate the assumed
72.76 kg/payload/yr. `rc-290` asks for matched-band fleet reconciliation before
any re-pin. `extracted_data/r361_geo_satcat_active_count.csv` records the query
count, status split and qualified arithmetic diagnostic.

## R364 - GCAT's GEO count uses a wider band than CelesTrak GPZ (rc-290; 2026-11-08)

`mc_dowell_2025_space_activities_gcat`, *Space Activities in 2025*, Figure 8
p.65, defines the dashed GPZ+/-100 km result limits as GEO+/-300 km; Table 22
p.66 labels its 613 active payload count `GPZ+/-100`. The registered
`celestrak_satcat_gpz_active_2026` live query uses CelesTrak's GEO Protected
Zone at GEO altitude+/-200 km. `celestrak_satcat_format_docs_2026`, updated
2026-09-23, lists APOGEE and PERIGEE fields and query selectors/flags but no
custom altitude-band selector. A matched count needs record-level filtering under a shared orbit
boundary and status rule. The old 565/613 scaling is retained only as a
diagnostic, not as an annual-demand correction. rc-290 is revised to require
that matched comparison before changing the 44,600 kg/yr ceiling.
`extracted_data/r361_geo_satcat_active_count.csv`.

## R365 - Current record-level count within the GEO+/-300 km band (rc-290; 2026-11-08)

`celestrak_satcat_active_group_2026`: one CelesTrak SATCAT active-group CSV
query retrieved 2026-11-08 22:48:42 UTC returned 17,418 records. Using the
documented `APOGEE` and `PERIGEE` fields, the 17,352 Earth-orbit payloads with
both values present were filtered by full orbital envelope. GEO is 35,786 km;
the 585 records with perigee >=35,486 km and apogee <=36,086 km are inside
GEO+/-300 km. Their status codes are 554 operational, 22 partially operational,
7 backup and 2 spare. The same whole-orbit filter at GEO+/-200 km yields 564,
one fewer than `celestrak_satcat_gpz_active_2026`'s 565-query count, a useful
consistency check. A mean-altitude filter instead yields 602 at GEO+/-300 km,
so the altitude convention remains material.

`mc_dowell_2025_space_activities_gcat` Table 22 p.66 gives 613 active payloads
in its `GPZ+/-100` row, which Figure 8 p.65 defines as GEO+/-300 km. Holding the
existing implied 72.7569 kg/payload/yr fixed, scaling 44,600 by 585/613 gives
42,562.8059 kg/yr (42,563 rounded), 2,037.1941 kg/yr (4.5677%) below the
current ceiling. The catalog snapshots differ by about ten months and use
separate status sources; this does not remeasure per-payload demand. rc-290
now carries a concrete alternate fleet basis while remaining open on the exact
altitude-classification rule. `extracted_data/r365_geocount_matched_300km.csv`.

## R366 - CelesTrak active-status definition for GEO count (rc-290; 2026-11-08)

`celestrak_satcat_operational_status_2026`, Operational Status page, updated
2026-10-12, defines active as statuses `+`, `P`, `B`, `S` or `X` and says
active status does not require power or communications. The R365 whole-orbit
GEO+/-300 km count contains 554 `+`, 22 `P`, 7 `B`, 2 `S` and no `X`
records (585 total), so its status split is compatible with CelesTrak's
`ACTIVE=1` definition. This defines the CelesTrak side only; it does not
establish that CelesTrak and GCAT use the same active-status rules.
`extracted_data/r366_celestrak_active_status_definition.csv`.

## R367 - GCAT current-orbit GEO active count (rc-290; 2026-11-08)

`mc_dowell_2026_gcat_active_current_catalog`: GCAT Release 1.8.9 data
updated 2026-11-07 publishes `active.tsv` and `currentcat.tsv`. The active
catalog documentation says entries are payloads that are or may be still
transmitting and that active status is infrequently updated and sometimes a
guess. The current-catalog documentation defines `Active=A` as active
satellite and says its perigee/apogee are from the most recent available
current orbit. In `currentcat.tsv`, 17,039 payloads have `Active=A`; 564 have
`OpOrbit` beginning `GEO`, all with numerical current perigee/apogee. Requiring
the entire current orbit to lie within GEO+/-300 km (35,486-36,086 km) gives
524 payloads; classifying by the perigee/apogee midpoint gives 544. At
GEO+/-200 km, the same rules give 511 and 541.

Scaling the existing 44,600 kg/yr at the fixed rate implied by GCAT Table 22's
613 January payloads gives 38,124.633 kg/yr from the full-envelope count and
39,579.772 kg/yr from the midpoint count. The `active.tsv` release itself has
575 `GEO*` representative early-operational-orbit entries; its full-envelope
filter yields 496 and its midpoint filter 545, illustrating why currentcat's
latest orbit is used for the current-orbit comparison. GCAT warns its active
status is infrequently updated and sometimes guessed. Its November currentcat
count differs from CelesTrak's 585 whole-envelope active payloads; the
catalog/status and orbit-selection rules remain unresolved. No per-payload
demand change is inferred, and `rc-290` stays open.
`extracted_data/r367_gcat_current_geocount.csv`.

## R461 — Current programme market-clock option

At economicspace main commit `0c9e1bb49fe5d6c48b76e94c7bc135ca70d91939`, `CalcConfig.model_market_wave_clock` defaults to `False` (modules/calc.py:688), and the module-level consumer constructs `CONFIG = CalcConfig()` without an override (line 1468). The default branch continues to call `_delivery_window_yr(n_missions, fleet, mission_duration_yr, cadence_yr)` (line 7727). With the flag enabled, the market window becomes `(mission_duration_yr + (waves - 1) * cadence_yr) / n_missions`, where `waves` is the campaigns-per-ship count or its ceiling (lines 7722-7726); for rectangular `N=F*W`, multiplying this window by N matches the cost calendar's reported span `T+(W-1)*cadence`. The change is opt-in and only alters the market-window calculation, leaving rc-287's default discrepancy and its broader shared treatment of programme timing unresolved. `rc-287` remains open. Extracted: `extracted_data/r461_current_market_clock_flag.csv`.

## R467 — Current engineered-hold capped-market option

At economicspace main commit `0c9e1bb49fe5d6c48b76e94c7bc135ca70d91939`, `CalcConfig.price_engineered_hold` defaults to `False` (modules/calc.py:753), and the module-level consumer constructs `CONFIG = CalcConfig()` without an override (line 1468). In the capped-market branch, the default concentration path re-runs `optimal_payload_mix` with market caps after physical sizing (lines 7750-7789), so the sold mix can differ from the engineered `payload_mix`. With `price_engineered_hold=True`, the branch instead applies `_capped_sale_value` to `sale_terms` from the engineered hold (lines 7790-7797); it constrains pricing to the hold already flown but does not market-redesign the hold. The v1.66.0/calc v1.39.0 release notes say six of nine R322 cases with a recorded engineered-hold sale match this path; examples include the 1,000 kg solar case falling from $80,250 to $50,625 and the hard-ceiling case from $80,250 to $1,250. Across 53 sampled evaluable rows, two changed cost/kg (1.001x and 1.019x) with no evaluability change; three market-aware diagnostics were not replayed. The correction is opt-in, so `rc-252` remains open for default-path resolution and the remaining market-aware interaction checks. Extracted: `extracted_data/r467_current_engineered_hold_market_flag.csv`.

## R515 — LEO annual propellant-demand comparator

Howard’s NASA DSEV concept assumes 90 t of Starship’s predicted 100 t payload can be transferred as propellant and says 12 Xenon plus 27 LOX/CH4 tanker flights are needed to fuel one Mars mission (Section IV.B, p. 4); Section VIII.A (p. 13) repeats the 39-flight total. Table 1 (p. 4) lists four Mars departures in the 2028–2037 analysis window. Applying the assumed 90 t to all 39 flights gives 3,510 t per mission; evenly spread over four departures and ten years, that is 1,404 t/yr. Spacevalue’s `IN_SPACE_ANNUAL_DEMAND_KG["leo"]` is 500,000 kg/yr. This NASA concept’s schedule-based transfer capacity is 2.81 times the stored ceiling, but it is a single architecture and not a general or observed market forecast. `rc-381` records the annualization and scope review; no replacement value is established. Extracted: `extracted_data/r515_leo_mars_dsev_propellant_demand_comparator.csv`.

## R525 — Mars-orbit annual-demand scale comparator (2026-11-10)

`sanders_kleinhenz_2024_isru_space_mining_unoosa`: NASA JSC’s presentation gives “100s metric tons per year for human Mars transportation” as a notional production scale (NTRS 20240002713, PDF p. 3); the same slide states the activities shown are not currently funded or approved.

Upstream: spacevalue `spacevalue/catalog.py` `IN_SPACE_ANNUAL_DEMAND_KG["mars_orbit"]` = 60,000 kg/yr. Its comment frames this as one crewed mission’s in-space propellant per approximately 2.14-year synodic period. Verdict: the NASA transportation scale is larger, but is a notional production vision, not a Mars-orbit depot demand forecast; retain the mission-cycle value as a conservative scenario pending a like-for-like market basis. `rc-391`. Extracted: `extracted_data/r113_isru_production_targets.csv`.

## R526 — Mars-surface demand scale citation (2026-11-10)

`sanders_kleinhenz_2024_isru_space_mining_unoosa`: the NASA JSC presentation gives “10’s of metric tons of commodities per year for initial commercial usage” (NTRS 20240002713, PDF p. 3) and labels the slide a notional future direction, with depicted activities “not currently funded or approved.”

Upstream: spacevalue `spacevalue/catalog.py` `IN_SPACE_ANNUAL_DEMAND_KG["mars_surface"]` = 20,000 kg/yr; the module labels the in-space demand table judgment, not measurement. Verdict: the NASA goal supports the order of magnitude as a scenario citation, but it is not a Mars-specific market forecast or measured absorption rate. Retain 20 t/yr as a judgment-based surface-base ceiling. `rc-392`. Extracted: `extracted_data/r113_isru_production_targets.csv`.

## R527 — GTO launch-based demand ceiling scope (2026-11-10)

`mcdowell_2026_space_activities_2025_gto_launches`: Table 14(e) counts 34 launches in the 2025 “GTO Transfer” category (p. 38). `toson_etal_2016_draise_geo_platform_mass`: the IAF abstract describes chemical GEO communications platforms as typically about 6 tons, with about half their total weight as propellant (p. 1). `byers_1989_advanced_onboard_propulsion_tm103174`: NASA TM-103174 says apogee propellant for GEO satellites is 40–50% of mass injected into GTO (p. 1; Fig. 1).

Upstream: spacevalue `spacevalue/catalog.py` `IN_SPACE_ANNUAL_DEMAND_KG["gto"]` = 81,600 kg/yr, calculated as 34 × 6,000 × 0.40. Verdict: the cited sources support the launch count, a typical chemical GEO-platform mass, and the apogee-propellant fraction separately; they do not establish that every GTO Transfer launch carried one chemical GEO communications platform. Keep the arithmetic only as an idealized scenario pending a payload-cohort and mass-basis check; no replacement annual value is established. `rc-393`. Extracted: `extracted_data/r527_gto_launch_mass_propellant_comparator.csv`.

## R567 — Demand-class shares lack a mass-allocation basis (2026-11-10)

Kornuta et al., “Commercial Lunar Propellant Architecture,” p. 3, reports near-term lunar-derived propellant demand of 450 MT/yr and customer-input demand of nearly 1,640 MT/yr. Northrop Grumman’s LunA-10 study, p. 5, gives 100 MT of projected construction mass and 500–2,500 MT/yr of propellant transport under its Starship price assumptions. At spacevalue main `f836611f15dbb0ef511fe134bd5ac8192e3bea16`, `_DEMAND_SHARE_BY_CLASS` assigns 0.55 to propellant, 0.25 to structural, 0.15 to shielding, 0.05 to chemical, and an additive 0.0005 to trace; the code calls these judgments and says the four bulk shares partition the import budget. The cited forecasts do not provide those destination-level class shares or the trace fraction. **rc-432** records the citation and scenario-allocation gap; no share change is inferred. Existing extraction: `extracted_data/r84_cislunar_demand_forecasts_key_numbers.csv`.

## R602 — Surplus-price fraction lacks market basis (2026-11-11)

`economicspace_surplus_price_fraction_code_current_2026`: economicspace `CalcConfig.surplus_price_fraction` is 0.5. Its code describes this as a deliberately round number and says no market study supports it; the fraction is applied only when surplus discounting is enabled under the `capacity_cap` market model.

`economicspace_surplus_price_fraction_verification_current_2026`: the current verification-sheet extraction marks input I110, 0.5, NEED BACKING. Its archived Stage 2/3 tables are not current market evidence. Verdict: ask for price-response or market-clearing evidence with commodity and destination scope, or identify 0.5 explicitly as a scenario dial and show sensitivity bounds. Preserve the value; no replacement inferred. This is distinct from rc-240’s fleet-optimum wording issue. **rc-465** records the missing basis. Extracted: `extracted_data/r602_surplus_price_fraction_basis.csv`.

## R643 — Spacevalue elasticity comment retains unsupported PGM claim

`bogmans_2024_power_of_prices_commodity_supply_demand_elasticities`: the registered IMF study reports demand-elasticity estimates for copper, zinc, lead and tin, not PGMs. `vertier_2025_banque_de_france_eco_notepad_419_price_elasticity_critical_mineral_supply`: its approximately 0.5 estimate is a mine-output supply response, not demand elasticity.

Upstream: `spacevalue/cargo.py` `saturation_price_multiplier` retains the statement “Precious-metal demand is inelastic, ε ≈ 0.5” above the constant-elasticity formula; the helper receives `elasticity` as an argument. The file says the elasticity path remains the v1.14.0 curve in the no-caps compatibility path. The independent economicspace copy was corrected under rc-123; this spacevalue copy still has the prior claim. Verdict: the registered sources do not establish PGM demand elasticity. Treat 0.5 as a scenario if used; retain the formula and caller input pending PGM-specific evidence, with no replacement inferred. **rc-507**. Existing extraction: `extracted_data/r114_gr_links_key_numbers.csv`.

## R658 — economicspace surplus-price fraction rechecked (2026-11-12)

At economicspace main `c1a6333e6e50e0e3658d05e47128a94ce4f07831` (calc 1.45.0), `surplus_price_fraction` remains 0.5 while `sell_surplus_at_discount` is enabled. The new default market-wave clock changes programme timing, but no empirical price-response basis for the half-price assumption was added. **rc-465** remains open. Existing extract: `extracted_data/r602_surplus_price_fraction_basis.csv`.

## R765 - Frozen cislunar annual-market ceiling worksheet lineage (2026-11-15)

**spacevalue_annual_demand_class_share_code_current_2026**: Current Spacevalue code sets cislunar import demand to 100,000 kg/yr and labels the destination table judgment. Its class shares are allocation scenarios; the comment says Kornuta et al. and LunA-10 provide demand forecasts but do not apportion the import budget among commodity classes. `annual_market_kg` multiplies the destination total by the commodity-class share. Existing **kornuta_2019_commercial_lunar_propellant_architecture** and **northrop_grumman_2024_luna10_lunar_rail_network** provide forecast context, not a measurement of those shares.

**economicspace_frozen_stage2_market_ceiling_rows_current_2026**: The frozen Stage 2 1.12.0 cislunar rows store 5,000 kg/yr for carbon, 25,000 for cohenite, nickel-iron, schreibersite and troilite, and 15,000 for enstatite, olivine, plagioclase and silicates. Their notes describe the minerals, not the `annual_market_kg` field.

**economicspace_market_ceiling_verification_sheet_code_current_2026**: The current worksheet flags I101-I109 NEED BACKING while explaining that the values come from the frozen Stage 2 rows. `rc-432` records the current code-level class-share scenario note; `rc-261` addresses sharing class allowances across substitutes, while `rc-290` and `rc-381` review GEO and LEO destination totals. This candidate is limited to the frozen worksheet's annual-market citation lineage. Verdict: carry the current scenario and scope notes into I101-I109; no market value or class share change inferred. `rc-636`. Extracted: `extracted_data/r765_cislunar_market_ceiling_worksheet_lineage.csv`.

## R767 — Cislunar utility worksheet omits the base-profile fallback (2026-11-15)

**spacevalue_cislunar_utility_lookup_current_2026**: at Spacevalue main `5f84fbf36709e3c2b09356a65cb34c9890ff8904`, `IN_SPACE_UTILITY_BY_DESTINATION["cislunar"]` is `{}` and the code labels it “base profile, no local resources” (line 724). `in_space_utility()` checks the destination override, then returns `IN_SPACE_UTILITY` when the override has no value (lines 916–919). The base map values for kamacite, taenite, cohenite and schreibersite are 0.70; olivine, enstatite, plagioclase and silicates 0.25; carbon 0.40; troilite 0.30. **economicspace_frozen_stage2_cislunar_utility_rows_current_2026**: the frozen Stage 2 1.12.0 cislunar rows store those same values.

**economicspace_utility_verification_sheet_code_current_2026**: `campaign/verification_sheet.py` lines 1406–1413 builds the input citation as `spacevalue/catalog.py` and `IN_SPACE_UTILITY_BY_DESTINATION` for the destination, without stating that cislunar's empty override falls back to the base map. The worksheet marks I19, I22, I25, I28, I31, I34, I37, I40, I43 and I46 NEED BACKING; the factors remain engineering judgments, not calibrated market values. Verdict: identify the empty override and base-profile fallback in those input citations, retain the scenario caveats and NEED BACKING flags, and leave all factors unchanged. This is distinct from applied `rc-472` and `rc-483` code-comment updates and open `rc-296` on the silicate utility basis. `rc-638`. Extracted: `extracted_data/r767_cislunar_utility_source_path.csv`.

## R783 — Mars-surface annual-market worksheet lineage (2026-11-15)

**spacevalue_annual_demand_class_share_code_current_2026**: At Spacevalue main 5f84fbf36709e3c2b09356a65cb34c9890ff8904, IN_SPACE_ANNUAL_DEMAND_KG[mars_surface] is 20,000 kg/yr. Its code calls the destination total a judgment; the Mars-surface note uses NASA's order-of-magnitude slide as context, not a Mars market forecast. The class-share comment says no source apportions the import budget by class, and annual_market_kg multiplies the total by the share. The registered NASA source gives “10’s of metric tons of commodities per year for initial commercial usage” (NTRS 20240002713, PDF p. 3); the slide describes a notional, unfunded future direction.

**economicspace_frozen_stage2_mars_surface_market_ceiling_rows_current_2026**: At economicspace main 1cf2617f1a34e013e7f49bd9d908099e3e47354, the frozen Stage 2 1.9.0 Mars-surface catalog stores annual_market_kg values of 1,000 for carbon, 5,000 for nickel-iron and 3,000 for silicates. The row notes describe each material but provide no source for that column. These are 5%, 25% and 15% of the 20,000 kg/yr destination total.

**economicspace_market_ceiling_verification_sheet_code_current_2026**: campaign/verification_sheet.py --cell mars_surface__benef__search-off --check passes its worksheet checks and flags I66-I68 NEED BACKING among 51 of 94 inputs. The worksheet names Spacevalue's destination-demand and class-share fields in its routing explanation, but the backing ledger flags I66-I68 because the frozen row notes provide no published-source lineage for annual_market_kg. The worksheet does not carry the current code comments identifying the total and class shares as allocation scenarios.

Upstream: economicspace worksheet inputs I66 carbon=1,000 kg/yr, I67 nickel-iron=5,000 kg/yr and I68 silicates=3,000 kg/yr. Verdict: keep the historical values for reproducibility and carry the scenario provenance into these worksheet inputs; the NASA slide is scale context, not evidence for a measured Mars market or the class allocation. rc-392 covers the destination-total comment and rc-432 the current class-share scenario note; rc-636 is limited to the frozen cislunar worksheet rows. No numeric replacement inferred. rc-653. Extracted: extracted_data/r783_mars_surface_market_ceiling_worksheet_lineage.csv.

## R785 — Frozen Mars-orbit market-ceiling worksheet lineage (2026-11-15)

**spacevalue_annual_demand_class_share_code_current_2026**: At Spacevalue main 9d5d0af0d7581ff74cb9a2f360f910d7b15c245d, spacevalue/catalog.py SHA-256 DBC7D95A940857BCC463E7E89D396C77BF4901C616B201021357ABBD92A1E1FD sets IN_SPACE_ANNUAL_DEMAND_KG["mars_orbit"] to 60,000 kg/yr. The code calls it a conservative one-mission scenario, not a depot market forecast. _DEMAND_SHARE_BY_CLASS assigns 5% to chemical, 25% to structural and 15% to shielding, and annual_market_kg multiplies the destination total by the class share.

**sanders_kleinhenz_2024_isru_space_mining_unoosa**: NASA JSC's slide says “100s metric tons per year for human Mars transportation” (NTRS 20240002713, PDF p. 3) and describes the activities as not funded or approved. This is scale context, not a Mars-orbit depot-demand forecast. The quote is already extracted in extracted_data/r113_isru_production_targets.csv.

**economicspace_frozen_stage2_mars_orbit_market_ceiling_rows_current_2026**: At economicspace main 1cf2617f1a34e013e7f49bd9d908099e3e47354, the Stage 2 1.9.0 Mars-orbit catalog SHA-256 D5FCDCA5BFF3B4E0188C2CE79FF79E344995ABABE4378BFDF8B34C1833F9848D stores annual_market_kg values of 3,000 for carbon, 15,000 for nickel-iron and 9,000 for silicates. Those values equal 5%, 25% and 15% of 60,000 kg/yr; the rows are marked “used in space,” while their notes describe the materials and do not cite the annual_market_kg column.

**economicspace_market_ceiling_verification_sheet_code_current_2026**: The mars_orbit__raw__search-off worksheet check passes and flags I65-I67 NEED BACKING among 50 of 90 flagged inputs. Its routing explanation names Spacevalue's destination-demand and class-share fields, but the frozen row notes do not carry that scenario lineage.

Upstream: economicspace inputs I65 carbon=3,000 kg/yr, I66 nickel-iron=15,000 kg/yr and I67 silicates=9,000 kg/yr. Verdict: retain the frozen values for reproducibility and carry the 60,000 kg/yr one-mission scenario and class-allocation provenance into the worksheet; NASA's human-Mars transportation scale does not establish depot-market absorption. Distinct from rc-391's current Mars-orbit total review, rc-392's Mars-surface total, rc-432's current class-share note, rc-636's frozen cislunar rows and rc-653's frozen Mars-surface rows. No numeric replacement inferred. **rc-655**. Extracted: 15_inspace_demand_market_absorption/extracted_data/r785_mars_orbit_market_ceiling_worksheet_lineage.csv.

## R818 — Frozen Mars market worksheet rechecks (2026-11-16)

At fetched economicspace origin/main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, the frozen Mars-surface rows retain annual-market ceilings of 1,000 kg/yr carbon, 5,000 nickel-iron and 3,000 silicates; the Mars-orbit rows retain 3,000 carbon, 15,000 nickel-iron and 9,000 silicates. Their notes still describe the materials without citing the `annual_market_kg` field, so **rc-653** and **rc-655** remain open; the current code’s 20,000 kg/yr Mars-surface and 60,000 kg/yr Mars-orbit totals and class shares remain scenario allocations. Existing extractions: `extracted_data/r783_mars_surface_market_ceiling_worksheet_lineage.csv` and `extracted_data/r785_mars_orbit_market_ceiling_worksheet_lineage.csv`.

## R825 — Lunar-surface utility and annual-market worksheet inputs (2026-11-17)

- Current worksheet inputs I23/I26/I29/I32 use 0.45 for kamacite, taenite, cohenite and schreibersite; I35/I38/I41/I50 use 0.03 for olivine, enstatite, plagioclase and silicates. These are explicit `lunar_surface` overrides in Spacevalue. Carbon I44=0.40 and troilite I47=0.30 are not in the destination override and inherit the base `IN_SPACE_UTILITY` values. All ten are flagged NEED BACKING. Spacevalue's code describes local ice, FeO/ilmenite, regolith silicate and carbon-scarcity context, and labels utility values as engineering judgments; those qualitative facts do not derive the per-kg substitution fractions. The sheet's citation path incorrectly attributes carbon and troilite to the destination override. **rc-696** records this current calibration and lookup-path gap. Extracted: `extracted_data/r825_lunar_surface_utility_inputs.csv`.
- Current lunar_surface annual-market inputs I103/I104/I105 are 2,500/7,500/12,500 kg/yr. They are the 50,000 kg/yr destination total multiplied by chemical/shielding/structural shares of 5%/15%/25%. The current worksheet exposes the path and the model records the total and shares as judgments/scenarios under applied **rc-056** and **rc-432**. The open **rc-636** remains limited to frozen cislunar mineral rows I101-I109; current I109 is max_fleet_ships, not the older cislunar row.
- Extracted: `extracted_data/r825_lunar_surface_market_ceiling_inputs.csv`.

## R826 — Current worksheet mapping for the surplus-price dial (2026-11-17)

**economicspace_current_bestcase_verification_sheet_2026**: input I106 is 0.5, cites CalcConfig.surplus_price_fraction, and is marked NEED BACKING.

**economicspace_surplus_price_fraction_code_current_2026**: at economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, the code labels 0.5 a scenario dial and says no price-response or market-clearing evidence supports it; 0.0 and 1.0 are the stated bounds.

Verdict: the current worksheet confirms the empirical-backing gap while the code still identifies the number as a scenario. Applied rc-465 remains the scope record; no numeric replacement inferred. Extracted: extracted_data/r826_live_sheet_surplus_price_fraction_i106.csv.

## R850 — Current lunar-surface annual-market worksheet lineage (2026-11-17)

**spacevalue_annual_demand_class_share_code_current_2026**: Spacevalue main `9d5d0af0d7581ff74cb9a2f360f910d7b15c245d`, `catalog.py` SHA-256 `DBC7D95A940857BCC463E7E89D396C77BF4901C616B201021357ABBD92A1E1FD`, sets `IN_SPACE_ANNUAL_DEMAND_KG["lunar_surface"]` to 50,000 kg/yr. The code labels destination totals as judgments, not measurements. `_DEMAND_SHARE_BY_CLASS` says no source apportions the import budget by class and assigns 5% to chemical, 15% to shielding and 25% to structural; `annual_market_kg` multiplies the destination total by the share. The code's Kornuta and LunA-10 comparators concern lunar propellant demand and transport, not the total all-commodity market or those class shares.

**sanders_kleinhenz_hilburger_2024_long_term_lunar_infrastructure**: NASA NTRS 20240008379, *Using ISRU and Surface Construction to Define Long-Term Lunar Infrastructure Needs* (AIAA ASCEND 2024), describes Table 1 as approximate development guidance for phase-specific mission-consumable production (printed p. 6) and gives an initial production-capacity range of 10–50 metric tons on p. 14. The report's NTRS copyright field says portions may include protected material; no copy is hosted. Production capacity does not establish market absorption or class allocations.

**economicspace_lunar_surface_stage2_release_rows_current_2026**: At Economicspace main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, the current Stage 2 release file SHA-256 `516F1ED38A053DFA61BDFC42A9BBEBC6CCED6B945ACF2EAC447648774B157722` stores `annual_market_kg` values of 2,500 for carbon, 7,500 for silicates and 12,500 for nickel-iron. The row notes describe materials without sourcing annual market absorption.

**economicspace_current_bestcase_verification_sheet_2026**: The supplied verification sheet, generated 2026-11-16, lists I103/I104/I105 as 2,500/7,500/12,500 kg/yr on p. 27 and marks each NEED BACKING. On p. 45 it says “the row’s notes name no published source for this column.” Page 48 reports 63 inputs and 51 steps marked NEED BACKING. These three outputs are 50,000 kg/yr multiplied by 5%/15%/25%, respectively.

Upstream: current Economicspace worksheet inputs I103 chemical=2,500 kg/yr, I104 shielding=7,500 kg/yr and I105 structural=12,500 kg/yr. Verdict: carry the code-level scenario provenance into these current output rows and worksheet inputs; preserve the values, with no numeric replacement inferred. Applied rc-056 and rc-432 cover the Spacevalue code comments; open rc-636 covers frozen cislunar worksheet rows, not this current lunar-surface output. **rc-726**. Extracted: `extracted_data/r850_lunar_surface_market_ceiling_lineage.csv`.

## R908 — Spacevalue LEO demand comparator bibliography (2026-11-18)

**howard_2021_common_habitat_dsev_leo_propellant_demand**: Howard, A Common Habitat Deep Space Exploration Vehicle for Transit and Orbital Operations (AIAA ASCEND 2021; NASA NTRS 20210021084), p. 4, says “90 tons of Starship’s predicted 100-ton payload [4] capacity is transferrable propellant.” The registered extraction records 12 xenon and 27 LOX/CH4 tanker flights and four Mars departures in the paper's 2028–2037 schedule.

**spacevalue_leo_dsev_citation_gap_code_current_2026**: At Spacevalue main 80ec7549164fc1ed6c800ab0ef6205cde08ae9fd, spacevalue/catalog.py cites Howard, pp. 4 and 13, as a 1,404 t/yr comparator for IN_SPACE_ANNUAL_DEMAND_KG["leo"] = 500,000 kg/yr; the comment calls it “one architecture's modelled capacity, not a market.” The CITATIONS.md In-space demand section lists other demand sources but has no Howard or NTRS 20210021084 entry.

Verdict: add the complete Howard reference to the Spacevalue bibliography and label the DSEV figure as architecture-specific modeled capacity. The 500,000 kg/yr scenario value is unchanged; rc-381 separately reviews its annualization and scope. rc-788. Extracted: extracted_data/r908_spacevalue_dsev_bibliography_gap.csv.

## R963 — Water utility factors by destination (2026-11-19)

spacevalue_water_utility_factors_code_main_2026: At Spacevalue main 69549f772a43d155dc27d5ae5f01f90a7e4ce996, `catalog.py` line 512 calls the utility values “ENGINEERING JUDGEMENTS, NOT MEASUREMENTS” and states that no market exists to calibrate them. Water is 1.00 in the base map (line 527), 0.80 at GEO (line 709), 0.60 at `lunar_surface` (line 772), and 0.25 at `mars_surface` (line 827); LEO, cislunar and Mars orbit inherit the base value, and GTO aliases GEO. The helper at lines 932–944 returns the destination override or base factor; lines 1421–1422 apply that fraction to launch cost avoided and subtract processing cost in the in-space price calculation.

Verdict: open rc-823 for a destination-matched derivation or calibration of the four water coefficients. The code comments give qualitative use and local-supply rationales, not a derivation for the numeric fractions. This is distinct from rc-296’s silicate-versus-water shielding/feedstock comparison and rc-638’s frozen cislunar worksheet source-path review. No numeric replacement inferred. Extracted: `extracted_data/r963_water_utility_factor_scope.csv`.

## R987 — Frozen Stage 2 market ceilings and utility path scoped upstream (2026-11-19)

At Economicspace main e354cdda8d5471a04a78509de78def8f4ef2a6b9 (PR #214, master 1.84.0), the new `campaign/stage2/PROVENANCE.md`, mirroring the Stage 3 file, records the frozen annual_market_kg rows as destination budgets times class shares, allocation scenarios: cislunar 100,000 kg/yr (rc-636), Mars surface 20,000 (rc-653) and Mars orbit 60,000 (rc-655), with Kornuta 2019, LunA-10 and NASA NTRS 20240002713 as context only; and cislunar utility as the base IN_SPACE_UTILITY profile, its override being empty (rc-638). The verification worksheet prints the entry beside any Stage 2 input whose row carries the recorded value, in a span its backing check strips, so each input stays NEED BACKING. No frozen CSV byte or value moves.

Verdict: rc-636, rc-638, rc-653, rc-655 closed as applied. Extracted data: none new.

## R992 — Spacevalue water utility factors labelled scenarios (2026-11-19)

spacevalue_083_main_water_silicate_scenario_review_2026: at Spacevalue main 8d165b08e6702cc9245ef23437587e9a6ecfa013 (PR #20, package 0.8.3, data contract 1.22.1), catalog.py calls the base and destination water factors 1.00, 0.80, 0.60 and 0.25 “SCENARIOS,” states they lack a buyer/local-supply/market calibration, and gives the price sensitivity: every 0.10 factor change moves water's price by 0.10 times that destination's launch cost avoided. Values and generated prices are unchanged.

Verdict: rc-823 applied by scenario labeling and explicit sensitivity; no numeric replacement inferred. Extracted: extracted_data/r992_spacevalue_water_utility_scenario_sensitivity.csv.

## R995 — Spacevalue water-propellant pathway scope (2026-11-19)

`spacevalue_083_main_water_silicate_scenario_review_2026`: Spacevalue main `8d165b08e6702cc9245ef23437587e9a6ecfa013` says water is propellant feedstock and that “electrolysis is the only processing step between raw ice and a fuelled depot.” The comment names no architecture or source for this universal pathway claim.

`spacecost_water_resistojet_reference_row_current_2026`: Spacecost main `a6901495d257cbcd018b31e238498c94f301c865`, water row 20 describes water as a propellant directly, without electrolysis. Sekine et al., Table 3 (printed p. 282), report on-orbit AQUARIUS water-resistojet operation on EQUULEUS. NASA's PTD-1 release describes the different HYDROS-C path: water electrolysis followed by combustion of hydrogen and oxygen. These sources establish distinct routes, not the extraction energy for water from asteroid ice.

**Verdict:** open **rc-864** to scope the electrolysis statement to a specified chemical-propellant architecture, cite the relevant route, and distinguish water extraction/conditioning from propellant conversion. The utility factors remain unchanged; closed **rc-823** covers their scenario labels and sensitivity. Extracted: `extracted_data/r995_spacevalue_water_propellant_path_scope.csv`.

## R996 — Spacevalue water processing routes named upstream (2026-11-19)

At Spacevalue main 10f05f683c14121cf4b5b7f580b4eaf5bac82d0d (PR #21, 0.8.4), the water utility comment names the hydrolox electrolysis route (`nasa_ptd1_hydros_c_water_electrolysis_2021`) and the direct resistojet route (`asakawa_aquarius_onorbit_2024`) instead of calling electrolysis the only step, and CITATIONS.md gains both (rc-864). Utility factors unchanged.

Verdict: rc-864 closed as applied. Extracted data: none new.

## R1000 — Verification-sheet I84 beneficiation locator (2026-11-19)

**economicspace_current_bestcase_verification_sheet_2026**: page 42 of the supplied verification sheet maps I84 to beneficiation energy, 500 [100, 2,000] Wh/kg refined product, and marks it “NEED BACKING.” The p.48 footer dates the generated snapshot to 2026-11-16 and names `lunar_surface__benef__search-on__calc-1.46.0.csv.gz`; it is not a fresh worksheet run.

**spacevalue_annual_demand_class_share_code_current_2026**: at Spacevalue main `21528385332d10ae81dfbcfe6e97ce6077bdc3d9` (0.8.6; data contract 1.22.1), `spacevalue/catalog.py` still stores LEO `annual_market_kg=500,000` and GEO `annual_market_kg=44,600`. The LEO note compares 500,000 kg/year with Howard's 1,404 t/year DSEV architecture and calls it “one architecture's modelled capacity, not a market.” The GEO note retains the 613-payload, approximately 72.7 kg/year basis and records alternatives of 585 CelesTrak whole-orbit GEO±300 km payloads (602 by mean altitude) and 524 in GCAT's same envelope; no filter/catalog rule is selected.

Verdict: I84 remains NEED BACKING under **rc-291**; **rc-290** and **rc-381** remain open for the GEO fleet/filter and LEO market-capacity bases. No numeric replacement inferred. Extracted: `extracted_data/r1000_verification_sheet_i84_beneficiation.csv`; `extracted_data/r1000_spacevalue_annual_demand_rechecks.csv`.

## R1096 — GTO propellant demand and product compatibility (2026-11-24)

- spacevalue_gto_propellant_pool_and_stage2_export_2026 derives the 81,600 kg/yr GTO budget from apogee propellant and applies the generic 0.55 class share. spacevalue_installed_prices_release_manifests_2026, GTO water and ammonia rows, gives both a 44,880 kg/yr ceiling and the same “in-space propellant” market ID. The raw sale replay at a one-year window and zero surplus price offers 40,800 kg each, sells 44,880 kg in total, and leaves 36,720 kg unsold.
- isro_lpsc_insat_apogee_propellant_system, Satellite Propulsion Systems, identifies “MON-3 and MMH propellant combination” in independent tanks for the INSAT chemical apogee engine. eutelsat_2015_115_west_b_xenon_orbit_raising, March 2015 release, says EUTELSAT 115 West B “uses xenon as its sole propellant” for electric ascent from supersynchronous transfer orbit. space42_2025_thuraya4_electric_orbit_raising, January 2025 release, reports that Thuraya-4 used its “built-in electrical thrusters for Electrical Orbit Raising.” **rc-1010** records the missing budget and compatible product basis for the GTO allocation.

Extracted data in extracted_data/r1096_gto_propellant_product_and_ceiling.csv.

## R1109 — Lunar sulfide sales and sulfur binder demand (2026-11-30)

- lunar_sulfide_valuation_and_market_keys_code_2026, C-class detailed phases, gives 3.5% pyrrhotite and 1.5% pentlandite by feed mass. The lunar Stage 2 fixture assigns sulfur yields of 0.396 and 0.332 kg/kg to those phases, giving 18.84 kg contained sulfur per tonne of C-class material. The Moon fixture gives a shared 12,500 kg/yr structural ceiling for the sulfides and a 2,500 kg/yr chemical ceiling for elemental sulfur. The no-flown-refinery replay picks USD 14,797.30/kg and 20,004.61/kg from the elemental yields for pyrrhotite and pentlandite respectively, above each direct price of USD 14,243.73/kg. The Economicspace sale terms retain the sulfides' structural market ID. The Stage 2 utility factors for sulfur and both sulfides are 0.10 and 0.30 at the lunar surface, cislunar, LEO and Mars orbit, 0.05 and 0.15 at the Mars surface, and 0.05 for all three at GEO and GTO.
- katzer_kobaka_2024_lunar_sulfur_concrete_mix, printed p. 203 Table 2 and p. 204 Table 3, gives 30 wt% sulfur and 2.43 g/cm³ apparent density for SC_LHS30. The mix needs 729 kg sulfur per cubic metre. The entire chemical allowance would supply the binder for 3.43 m³/yr in that formulation. patino_etal_2023_seismic_lunar_sulfur_concrete_habitat, accepted manuscript pp. 5–6, proposes sulfur concrete “made entirely of in-situ material” and states the properties at structural scale are assumed.
- At the modeled sulfide mix grade of 37.68%, producing 2,500 kg of sulfur would require 6.63 t of sulfides at full recovery or 13.27 t at 50% recovery. The corresponding threshold at the 12.5 t structural allowance is 53.08% sulfur recovery if all that feed went to this use. **rc-1027** records the product basis and buyer-specific capacity.

Extracted data in extracted_data/r1109_lunar_sulfide_binder_market.csv.

## R1110 — GEO water buyers and refueling service scope (2026-11-30)

- spacevalue_economicspace_geo_water_market_and_utility_2026, GEO Stage 2 fixture 1.22.1, gives water utility 0.80, USD 6,566.58/kg modeled price, and a 24,530 kg/yr shared propellant ceiling (0.55 × 44,600 kg/yr). A one-year fixture offering 1,000 kg sells all at the published ceiling, and sells 245.3 kg at the same price under a 1% compatible-buyer sensitivity with zero surplus price.
- orbitfab_2022_astroscale_lexi_xenon_agreement, Jan. 11, 2022 agreement announcement, names “up to 1,000 kilograms of Xenon propellant” for the GEO LEXI servicers. orbitfab_2022_geo_hydrazine_delivery_offer, Aug. 30, 2022, offers USD 20 million for up to 100 kg of hydrazine delivery and describes the rendezvous and docking service. orbitfab_rafti_low_pressure_compatible_media, p. 1 compatible-media row, lists “Deionized Water per ASTM D1193, Type I.” northrop_grumman_geosynchronous_mev_service_scope, Mission Extension Vehicle Services, reports five years of life extension for IS-901 using the servicer's own propulsion and fuel. **rc-1028** records the water-compatible buyer, product qualification and service boundary.

Extracted data in extracted_data/r1110_geo_water_refueling_products_and_market.csv.

## R1111 — Mars-surface nickel occurrences, product utility and demand (2026-11-30)

- schroder_etal_2008_meridiani_iron_meteorite_nickel_apxs, paragraph 12, gives “93% Fe, 7% Ni” for Heat Shield Rock from Opportunity APXS. chappelow_golombek_2010_meridiani_meteorite_mass, section 1 paragraph 6, describes an “approximately 50–60 kg iron meteorite.” Applying the measured grade to that estimated mass gives 3.5–4.2 kg contained nickel if the grade is representative. The figure is for one object and precedes recovery.
- hoffman_etal_2023_moxie_nickel_ceramic_cathode, instrument description, identifies a “nickel-ceramic composite cathode” in MOXIE and reports 82.8 g of oxygen produced over the operations covered. This is a fabricated-component use on Mars. The operations report does not give a nickel purchasing rate.
- mars_nickel_utility_and_asteroid_alloy_path_2026 shows that Mars-surface nickel keeps the 0.70 base utility, at USD 130,199.95/kg and a 5,000 kg/yr shared structural ceiling. Iron and kamacite use 0.40. Applying 0.40 to nickel in a fixed-price-input sensitivity gives USD 74,307.84/kg. The modeled M-class kamacite and taenite fractions together contain 44.4235 kg Ni per tonne of asteroid feed before recovery. **rc-1029** records the local supply, product and buyer basis.

Extracted data in extracted_data/r1111_mars_nickel_grade_utility_and_market.csv.

## R1112 — Earth platinum supply, absorption and saleable grade (2026-11-30)

- spacevalue_platinum_earth_market_ceiling_code_2026 uses USD 55,087.09/kg from the fixture's NYMEX snapshot and 170,000 kg/yr under the Earth platinum market ID, based on 2025 estimated mine output. wpic_metals_focus_2026q3_platinum_supply_demand, p. 26 Table 7, lists 173 t mining supply, 52 t recycling and 273 t demand for 2025. Its 2026 forecast gives 229 t total supply and 215 t demand, with a rounded surplus of 15 t. Its first 2027 forecast gives a 9 t deficit.
- lppm_good_delivery_platinum_fineness, section 2.2, states “The minimum acceptable fineness is 99.95%” and specifies 1–6 kg plates or ingots for London/Zurich physical settlement. A one-year 5 t offer sells 5 t at the published hard ceiling or 2.15 t under a sensitivity set to 1% of 2026 forecast demand with zero surplus sales. **rc-1030** records the buyer qualification and absorption assumptions.

Extracted data in extracted_data/r1112_earth_platinum_market_and_grade.csv.

## R1113 — Lunar ilmenite products and buyer scope (2026-11-30)

- gibson_etal_1994_lunar_basalt_70035_reduction, NTRS abstract, reports oxygen yields of 2.93–4.61 wt% from high-Ti lunar basalt and titanium oxide partially reduced to suboxides. jones_2021_lunar_oxygen_supply_hri, hydrogen reduction equation and plant discussion, shows Fe and TiO₂ solids and water as the oxygen precursor. It gives 2 t/month for a conceptual local LOX plant.
- spacevalue_lunar_ilmenite_oxygen_product_gap_2026, lunar 1.22.1 fixture, carries direct ilmenite utility 0.03, USD 1,204.22/kg, and a shared structural ceiling of 12,500 kg/yr. Applying the cargo yield calculation to the Fe and Ti rows gives USD 14,662.02/kg. The 1% V-class ilmenite assumption implies 1.055 kg ideal oxygen per tonne of feed from that phase if one oxygen atom per formula unit is recovered. **rc-1031** records the separate product and market assumptions.

Extracted data in extracted_data/r1113_lunar_ilmenite_product_and_market.csv.

## R1114 — Palladium Earth market and destination netbacks (2026-11-30)

- spacevalue_palladium_earth_routing_and_market_2026 uses a 190,000 kg/yr Earth palladium ceiling from usgs_mineral_commodity_summaries_2026, the 2025 estimate of world mine production. The seven in-space fixtures apply 0 utility, use the Earth sale route and carry the same ceiling. The snapshot price is USD 38,982.78/kg on Earth and USD 5,247.78/kg at GEO after the modeled downleg. The lunar and Mars surface rows floor the netback at zero.
- jm_pgm_market_report_2026, p. 30, gives 205.0 t primary supply and 97.4 t secondary supply for 2025 against 315.3 t total demand. The May 2026 forecast gives 294.2 t combined supply and 287.4 t demand, including 243.5 t automotive demand. A 5 t offer clears the published annual ceiling if the market is otherwise unused. A sensitivity using 1% of forecast automotive demand and zero surplus sales clears 2.435 t. **rc-1032** records the buyer and absorption assumption.

Extracted data in extracted_data/r1114_palladium_market_and_destination_routes.csv.

## R1115 — Cislunar nickel-iron product and buyer throughput (2026-11-30)

- `nasa_2025_halo_terrestrial_fabrication`, opening photo caption, places HALO in Italy “where Thales Alenia Space fabricated its primary structure” before delivery to Arizona for outfitting. `northrop_grumman_2024_luna10_lunar_rail_network`, printed p. 5, lists “Projected Construction” at 100 metric tonnes as a one-time scenario.
- `spacevalue_cislunar_nickel_iron_fixture_2026` records 0.70 utility, USD 4,835.16/kg direct value and a 25,000 kg/yr structural ceiling for cislunar nickel-iron. The row describes an analyst-selected IIIAB analogue with 90% Fe, 9% Ni and 0.5% Co. One buyer filling the annual ceiling in four equal purchases would accept 6,250 kg per quarter. The hardware milestone and one-time construction scenario establish no recurring orbital feedstock purchases or accepted alloy specification. rc-1033 addresses product qualification and buyer throughput. Extracted data in `extracted_data/r1115_cislunar_nickel_iron_buyer_scope.csv`.

## R1116 — Cislunar water feed and hydrolox market units (2026-11-30)

- `spacevalue_cislunar_water_fixture_2026` exports 1.00 utility, USD 7,033.50/kg direct value and 55,000 kg/year for cislunar water under the propellant class ceiling. `spacecost_water_to_hydrolox_feed_ratio_2026` uses 9/7 kg of water per kg of 6:1 hydrolox blend. At that ceiling, ideal conversion supplies 42,777.8 kg/year of blend and leaves 12,222.2 kg/year of oxygen outside the blend.
- `paz_2023_lunar_water_propellant_processing_assessment`, PDF p. 1, says water purity requirements are “driven by the type of water electrolyzer used” and identifies ultrapure deionized feed for PEM. rc-1034 records the buyer product, qualification and mass basis gap. Extracted data in `extracted_data/r1116_cislunar_water_feed_and_propellant_mass.csv`.

## R1117 — Lunar silicate shielding and local regolith (2026-11-30)

- `wilson_townsend_et_al_1991_transport_methods_interactions_space_radiations_rp1257`, printed p. 500, models a cylindrical lunar habitat with 50 or 100 cm of “lunar regolith overhead” at 1.5 g/cm3, equivalent to 75 or 150 g/cm2.
- `spacevalue_lunar_silicates_shielding_fixture_2026` exports a lunar-silicates utility of 0.03, direct value of USD 1,240.77/kg and a 7,500 kg/year shielding ceiling. The ceiling corresponds to 10 or 5 m2 at the modeled areal mass loadings and USD 9.31 million/year if fully sold at the fixture value. Area comparison is by mass alone. The local-cover model provides no imported shielding procurement or evidence of dose equivalence for asteroid silicates. rc-1035 records the installation and local-competition gap. Extracted data in `extracted_data/r1117_lunar_shielding_local_supply_and_area.csv`.

## R1118 — Lunar oxygen recovery and local supply (2026-11-30)

- `toro_medina_etal_2026_lr1_regolith_oxygen_demonstration`, pp. 7–8 Table 5 and accompanying text, reports 2.3 wt% oxygen from 25 kg of lunar simulant starting mass after a nine-hour electrolysis test in vacuum, implying 0.575 kg O2. The paper selects 0.07 kg/h from a quasi-steady interval and p. 2 cites systems capable of producing “1-10 metric tons of oxygen per year” as a strategic goal.
- `spacevalue_lunar_silicates_shielding_fixture_2026` values bulk lunar silicates at USD 1,240.77/kg and has no standalone oxygen row. The demonstration measures local-feed oxygen generation and does not verify asteroid feed recovery, oxygen at buyer specification or imports. rc-1036 records the oxygen coproduct scope and local-supply comparison. Extracted data in `extracted_data/r1118_local_lunar_oxygen_supply_benchmark.csv`.

## R1119 — Lunar hibonite and aluminum wire feedstock (2026-11-30)

- `spacevalue_lunar_hibonite_fixture_2026`, line 47, says aluminum “extraction is deferred” and exports USD 1,240.77/kg direct value, 0.03 utility and a 7,500 kg/year shielding allocation. `asteroidcatalog_l_hibonite_accessory_2026` assigns hibonite a 0.005 L-class accessory fraction. Ideal CaAl12O19 contains about 48.5 wt% aluminum, so the modeled phase contributes about 2.42 kg contained Al per tonne of bulk L-class material before recovery.
- `henry_etal_2024_melt_cr_lunar_aluminum_wire`, online abstract, targets aluminum refined “into wire feedstock” from locally sourced lunar regolith. The project goal establishes a competing feedstock and product concept. The abstract supplies no production rate or procurement. rc-1037 records the bulk-mineral and wire-product boundary. Extracted data in `extracted_data/r1119_lunar_hibonite_and_aluminum_wire.csv`.

## R1120 — Lunar carbon carrier and make-up purchases (2026-11-30)

- `spacevalue_lunar_carbon_fixture_2026`, line 33, describes “Amorphous / graphitic carbon” and assigns lunar-surface utility 0.40, direct value USD 19,078.79/kg and a 2,500 kg/year chemical ceiling.
- `haggerty_etal_2025_carbothermal_carbon_recycle`, printed pp. 2–3, Eq. 4 and Fig. 1, shows methane “fed back into the carbon reactor for recycling” with zero net stoichiometric carbon consumption. The paper describes carbon losses in earlier hardware but gives no recurring solid-carbon purchase quantity. If 1% of circulating carbon were lost, 2,500 kg/year of make-up would imply 250,000 kg/year of gross carbon circulation before any startup fill. rc-1038 records the buyer carrier and make-up demand gap. Extracted data in `extracted_data/r1120_lunar_carbon_recycle_and_makeup.csv`.

## R1121 — Lunar copper conductor and grid procurement scope (2026-11-30)

- `spacevalue_lunar_copper_fixture_2026`, line 7, exports 0.70 utility, USD 33,543.06/kg direct value and 12,500 kg/year of structural allocation for lunar copper.
- `thomas_granger_csank_2023_lunar_microgrid_cable`, p. 3 Table 1, models “Copper” with “ETFE (Tefzel)” insulation, 10–14 AWG and 2–5 km links. `barth_pike_2022_lunar_fission_power_transmission`, p. 4 Fig. 3, shows a “40 kW, 3 km, 95% efficient aluminum conductor DC cable” design. The studies give cable configurations under different electrical requirements and no recurring refined-copper purchases. rc-1039 records product qualification, conductor substitution and procurement schedule. Extracted data in `extracted_data/r1121_lunar_copper_cable_product.csv`.

## R1122 — Lunar phosphate mineral and soluble nutrient basis (2026-11-30)

- `spacevalue_lunar_phosphate_fixture_2026`, lines 43–44, exports 0.03 utility, USD 1,240.82/kg direct value and a 2,500 kg/year chemical allocation on each lunar phosphate mineral row. At that ceiling the modeled fractions imply 505 kg P in merrillite or 445 kg P in chlorapatite before recovery, considered one mineral at a time.
- `goins_etal_1996_space_crop_nutrient_solution`, printed p. 3 Table 1, gives “0.5 mM P” supplied as KH2PO4 in a modified Hoagland solution. The test gives a dissolved nutrient recipe and does not establish lunar crop system replenishment, mineral dissolution or procurement. rc-1040 records the product specification and net nutrient demand gap. Extracted data in `extracted_data/r1122_lunar_phosphate_nutrient_basis.csv`.

## R1123 — Phosphate formula yields and measured grain composition (2026-11-30)

- `lewis_jones_2016_l_chondrite_phosphate_chemistry`, Tables 3 and 4, reports sample means in the “P2O5” row of 40.5–41.0 wt% for apatite and 45.5–45.8 wt% for merrillite. Using `prohaska_etal_2022_iupac_olivine_atomic_weights`, Table 1, the reported oxide equivalents convert to about 17.68–17.89 and 19.86–19.99 wt% elemental P, respectively.
- `spacevalue_lunar_phosphate_fixture_2026`, lines 43–44, assigns 0.202 kg P/kg merrillite and 0.178 kg P/kg chlorapatite. The ideal formula-derived fractions round to the stated values. The grain measurements support their order of magnitude as contained P and do not establish recovery. rc-1041 records formula and analogue provenance. Extracted data in `extracted_data/r1123_phosphate_formula_and_grain_composition.csv`.

## R1130 — Schreibersite and the lunar orthophosphate product (2026-11-30)

- `gull_feng_pasek_2022_seymchan_schreibersite_corrosion`, Table 2 “Yields (%)”, reports 71.12% orthophosphate and 23.40% phosphite of dissolved P in SEY after eight years of meteorite corrosion. `goins_etal_1996_space_crop_nutrient_solution`, printed p. 3 Table 1, uses KH2PO4 at “0.5 mM P” in a crop growth test.
- `spacevalue_lunar_schreibersite_phosphorus_route_2026` assigns 0.154 kg contained P/kg schreibersite. The breakdown route uses the elemental phosphorus price with an agricultural utility rationale. Complete dissolution at the SEY product split would give 0.109525 kg orthophosphate-P/kg nominal phase as a sensitivity. The experiment measures the dissolved species split and does not verify this phase-to-product recovery or a qualified fertilizer. rc-1048 records the product speciation gap. Extracted data in `extracted_data/r1130_schreibersite_phosphorus_speciation.csv`.

## R1131 — Phosphate sale routes and market units (2026-11-30)

- `spacevalue_phosphate_product_caps_replay_2026`, Earth fixture lines 20 and 29–30 and cargo helper replay, selects USD 0.606/kg for merrillite and USD 0.534/kg for chlorapatite from the elemental yield terms. Each retains its own 1e15 kg/year mineral key. The separate phosphorus key has a 1e9 kg/year ceiling. At ideal yield, an equal mass mixture reaches that elemental ceiling at 5.263e9 kg/year of feed.
- `spacevalue_lunar_phosphate_fixture_2026` and `spacevalue_lunar_schreibersite_phosphorus_route_2026`, lunar fixture lines 17 and 43–44, place the two directly priced minerals and elemental phosphorus in “in-space chemical” at 2,500 kg/year. An equal mass mineral blend that fills that allocation contains 475 kg P before recovery. rc-1049 records the selected product and market mass basis gap. Extracted data in `extracted_data/r1131_earth_lunar_phosphate_market_units.csv`.

## R1132 — Earth nickel throughput and physical delivery grade (2026-11-30)

- `spacevalue_kamacite_earth_yield_fixture_2026` records a 3.9 million t/year Earth nickel ceiling, matching 2025 estimated mine output from `usgs_mineral_commodity_summaries_2026`. `insg_2026_october_primary_nickel_market`, p. 1, gives “primary nickel production” of 3.875 Mt and “primary nickel usage” of 3.577 Mt in 2025. Its October 2026 forecasts are 3.868 and 3.849 Mt, respectively. An illustrative 0.1% of the forecast usage is 3,849 t/year.
- `lme_primary_nickel_good_delivery_2026`, physical contract quality and shape terms, lists “min 99.80% purity” for the ASTM route or GB/T Ni9990, specified shapes and approved brands for physical delivery. Mine output and primary use do not establish the qualified nickel volume any buyer would accept from an asteroid supplier. rc-1050 records the grade and market scope. Extracted data in `extracted_data/r1132_earth_nickel_market_and_grade.csv`.

## R1133 — Earth cobalt refined metal market and delivery grade (2026-11-30)

- `spacevalue_cobalt_earth_ceiling_fixture_2026` exports a 310,000 t/year Earth limit and USD 33/kg LME cash reference. The limit matches 2025 estimated mine output from `usgs_mcs2026_cobalt_chapter`. `cobalt_institute_2026_cobalt_market_report_2025`, printed p. 3, reports total demand of 276 kt and supply of 295 kt, including 270 kt mined. Printed p. 17 Fig. 7, “Share of refined cobalt by product type”, shows 241 kt refined output with 32% metal, implying about 77 kt metal output.
- `lme_cobalt_physical_delivery_grade_2026`, physical contract quality terms, specifies “a minimum of 99.8% purity”, approved brands and a one-tonne lot size. The model limit is roughly four times the 2025 refined-metal production comparator. Production and exchange specifications establish no asteroid cobalt purchase volume. rc-1051 records the market segment and buyer grade gap. Extracted data in `extracted_data/r1133_earth_cobalt_refined_product_market.csv`.

## R1134 — Earth copper refined use and cathode acceptance (2026-11-30)

- `icsg_2026_april_copper_mine_refined_usage`, p. 2 “TOTAL” row, gives 2025 mine output 23.197 Mt, refined production 28.656 Mt and refined usage 28.201 Mt in the April 2026 release. `spacevalue_earth_copper_market_fixture_2026` uses a 23 Mt/year mine-output scale and a stored HG=F price of USD 14.65633/kg; the USD 14.508/kg fallback comes from `worldbank_cmo_pink_sheet`.
- `cme_comex_copper_chapter_111_physical_grade`, p. 1 Rule 111101, requires “Grade 1 Electrolytic Copper Cathode”, an approved brand and a 25,000 lb lot with 2% tolerance. Refined usage and contract qualification establish no asteroid copper purchase volume. rc-1052 records buyer-product and market scope. Extracted data in `extracted_data/r1134_earth_copper_market_and_cathode_grade.csv`.

## R1135 — Earth silver recycling, demand and physical grade (2026-11-30)

- `spacevalue_earth_silver_market_fixture_2026` exports 26,000 t/year as the Earth silver ceiling, matching 2025 estimated mine output from `usgs_mcs2026_silver_chapter`. `metals_focus_2026_world_silver_supply_demand`, PDF p. 67 Appendix 1, gives 2025 output of 26,331 t mined and 6,145 t recycled, with total supply of 33,914 t and demand of 35,166 t. Industrial demand totals 20,446 t and “Coin & Net Bar Demand” totals 6,770 t.
- `cme_comex_silver_chapter_112_physical_grade`, p. 1 Rule 112101, specifies “minimum of 999 fineness”, approved brand and a nominal 5,000 troy oz contract lot. Existing market throughput and exchange requirements do not establish an incremental sale volume for asteroid silver. rc-1053 records product and buyer scope. Extracted data in `extracted_data/r1135_earth_silver_market_and_delivery_grade.csv`.

## R1136 — Earth gold demand segments and physical delivery (2026-11-30)

- `spacevalue_earth_gold_market_fixture_2026` exports a 3,300 t/year Earth gold ceiling from estimated mine output in `usgs_mineral_commodity_summaries_2026`. `world_gold_council_2026_full_year_2025_flows`, Table 1 “Gold supply and demand by sector”, estimates 3,671.6 t mined, 1,404.3 t recycled and 5,002.3 t total demand in 2025. Investment accounts for 2,175.3 t, jewellery fabrication 1,638.0 t, central banks and other institutions 863.3 t, and technology 322.8 t.
- `cme_comex_gold_chapter_113_physical_grade`, p. 1 Rule 113101, requires a “minimum of 995 fineness” and approved brands for physical settlement of the nominal 100 troy oz gold contract. The sector totals do not establish incremental uptake for asteroid gold. rc-1054 records physical grade and buyer scope. Extracted data in `extracted_data/r1136_earth_gold_demand_segments_and_grade.csv`.

## R1137 — Earth molybdenum contained mass and technical oxide (2026-11-30)

- `imoa_2026_molybdenum_2025_first_use`, April 1 release and “First use of new molybdenum”, reports 672.6 million lb of new production and 304,700 t Mo of first use in 2025. `imoa_technical_molybdenum_oxide_product`, Roasting, says technical oxide typically contains “a minimum of 57% molybdenum, and less than 0.1% sulfur”.
- `spacevalue_molybdenum_earth_product_fixture_2026` exports USD 44 per contained kg Mo, a 260,000 t/year ceiling and 7 ppm Mo in default nickel-iron. At 57% Mo the quote corresponds to USD 25.08/kg physical product. One tonne of model alloy contains 7 g Mo, equivalent to 12.28 g of the 57% product at complete recovery. The grade and first-use comparators establish no asteroid-feed recovery or purchases. rc-1055 records product mass and buyer scope. Extracted data in `extracted_data/r1137_molybdenum_technical_oxide_market.csv`.

## R1138 — Earth tungsten APT product and procurement units (2026-11-30)

- `smm_2026_11_05_tungsten_apt_price` reported USD 2,800/mtu midpoint for CIF Rotterdam 88.5% APT on November 5. `spacevalue_earth_tungsten_apt_fixture_2026` normalizes to USD 353.10/kg W, uses 81,000 t/year as a market ceiling and assigns 1 ppm W to nickel-iron. At 88.5 wt% WO3 equivalent the midpoint is USD 247.80/kg physical APT. A tonne of modeled alloy contains 1 g W, equivalent to about 1.42 g APT at complete recovery and benchmark grade.
- `elmet_dla_tungsten_offtake_agreement_2026`, printed p. 3 A.1.2.2, gives “Minimum: $150,000,000.00 (guaranteed)” and a USD 2 billion maximum for cumulative orders, with price set at delivery order issuance. The public Table 1 quantities are redacted. Contract products are tungsten ores and concentrates and sodium tungstate. rc-1056 records the benchmark product and order-based buyer scope. Extracted data in `extracted_data/r1138_tungsten_apt_mass_and_procurement.csv`.

## R1139 — Earth rhenium pellet and secondary supply scope (2026-11-30)

- `usgs_mcs2026_rhenium_chapter`, World Mine Production and Reserves and Events, Trends, and Issues, estimates 81 t primary and 20–25 t secondary production in 2025. The secondary estimate excludes rhenium from spent catalysts “retained in a closed-loop system”. `rhenium_alloys_2026_pellet_product_grades`, Rhenium Pellets, offers “99.99% and 99.9% pure on a metals basis”.
- `spacevalue_rhenium_earth_product_fixture_2026` uses a USD 1,500/kg metal-pellet reference, 62 t/year ceiling and 0.3 ppm Re in default nickel-iron. One tonne of modeled alloy contains 0.3 g Re, worth USD 0.45 at the fixture reference at full recovery and qualified grade. The supply estimates and producer specification establish no asteroid-feed recovery or purchases. rc-1057 records pellet and secondary-market boundaries. Extracted data in `extracted_data/r1139_rhenium_pellet_grade_and_secondary_supply.csv`.

## R1140 — Earth germanium refinery intake and market scope (2026-11-30)

- `umicore_germanium_refinery_feed_grade_2026`, Recycling and Refining, accepts material containing “at least 0.5% germanium” and says more than 50% of its Ge feed is recycled. The page describes both customer tolling and internal scrap recovery. `tolcin_2025_usgs_2020_germanium_refinery_scope`, Introduction and Table 1, estimates 140,000 kg refinery output in 2020 outside the United States, including recycled material. That historical figure matches the magnitude of `spacevalue_earth_germanium_feed_fixture_2026` without establishing the fixture source.
- `spacevalue_earth_germanium_feed_fixture_2026` uses a USD 2,500/kg zone-refined quote and 40 ppm Ge in default nickel-iron. Matching the stated intake grade requires 125-fold enrichment. At full capture, 40 g contained Ge/t alloy supports at most 8 kg of feed at that threshold. The intake statement does not establish payment, recovery or availability to an asteroid supplier. rc-1058 records the feed and refined product boundary. Extracted data in `extracted_data/r1140_germanium_feed_grade_and_refinery_scope.csv`.

## R1141 — Earth gallium primary and high-purity product scope (2026-11-30)

- `spacevalue_earth_gallium_market_fixture_2026` uses 760,000 kg/year and USD 500/kg high-purity reference price, with 20 ppm contained Ga in default nickel-iron. `usgs_mineral_commodity_summaries_2025`, Gallium p. 75, reports “about 320,000 kilograms” of high-purity refined production for 2024 and separate capacity estimates. The model limit is 2.375 times that refined output. `usgs_mcs2026_gallium_chapter`, p. 83 world total, estimates 900,000 kg low-purity primary output for 2025.
- `nichia_high_purity_gallium_product_2026`, High-purity Gallium product table, specifies “6N (99.9999%)” and “7N (99.99999%)” metal. One tonne of modeled nickel-iron has 20 g Ga before purification. The listed grade and production figures establish no asteroid feed recovery or purchaser throughput. rc-1059 records the market-product basis. Extracted data in `extracted_data/r1141_gallium_primary_and_high_purity_scale.csv`.

## R1142 — Earth titanium sponge buyer qualification (2026-11-30)

- `midhani_2025_grade_ii_titanium_sponge_eoi`, Invitation to Tender and Annexure I, solicits a 1,500 kg “TITANIUM SPONGE GRADE – II UNWROUGHT” lot against a separately stated annual requirement of about 600 t. Annexure I specifies Kroll manufacture, vacuum distillation and at most 0.060 wt% oxygen. The document is an expression of interest.
- `spacevalue_earth_titanium_sponge_route_fixture_2026` uses a USD 13/kg sponge reference and a 320,000 t/year ceiling. `usgs_mcs2026_titanium_chapter`, printed p. 197, estimates 370,000 t of 2025 sponge output. The 0.316 and 0.352 kg/kg model Ti fractions imply 4.75 t ilmenite or 4.26 t perovskite for the EOI lot at full recovery into qualifying sponge. The source provides a buyer specification and planning quantity, with no evidence for qualification of asteroid feed. rc-1060 records the product and intake gap. Extracted data in `extracted_data/r1142_earth_titanium_sponge_qualification.csv`.

## R1143 — Earth ilmenite pigment-feed comparator (2026-11-30)

- `usgs_mcs2026_titanium_minerals_ilmenite_imports`, PDF p. 1 and footnote 6, estimates USD 300/t landed duty-paid import value for ilmenite in 2025 and reports that “More than 95%” of domestic titanium mineral concentrate use went to pigment producers. `tronox_2025_ilmenite_pigment_feed_grades`, PDF p. 16, shows “Sulfate (SP) ilmenite” at 44–56 wt% TiO2 and chloride grade at 56–64 wt%.
- `spacevalue_earth_titanium_sponge_route_fixture_2026` exports 0.316 kg Ti/kg ilmenite and USD 13/kg Ti sponge. The phase is about 52.72 wt% TiO2 equivalent by formula conversion, within the listed sulfate band. The model credits USD 4,108/t of gross titanium contribution before recovery, versus the USD 300/t landed concentrate comparator. Neither grade arithmetic nor the aggregate import value establishes a transaction for asteroid ilmenite. rc-1061 records the alternative product route and evidence gap. Extracted data in `extracted_data/r1143_earth_ilmenite_pigment_feed_route.csv`.

## R1144 — Mars silicate product and local regolith competition (2026-11-30)

- `nasa_2014_hidh_mars_regolith_shielding`, printed p. 537 Fig. 6.8-13 and discussion, cites diminishing shielding effectiveness after “about 20 g/cm²” of local Mars regolith in a modeled habitat. `spacevalue_mars_surface_silicates_fixture_2026` exports 0.02 utility, USD 3,520.11/kg direct value and a 3,000 kg/year shielding allocation. The allocated mass covers 15 m2 at 20 g/cm2 by mass alone.
- `chow_etal_2017_mars_regolith_compaction`, pp. 1 and 4, found roughly 30–50 MPa flexural strength in dried Mars-1a compacted in ambient conditions, with “Nanoparticulate iron oxide” identified as the bonding agent. Neither material comparison establishes qualification, installed cost or recurring demand for asteroid silicates. rc-1062 records the installation and local-material gap. Extracted data in `extracted_data/r1144_mars_silicates_local_regolith_comparator.csv`.

## R1145 — Mars sulfur binder and local elemental sulfur (2026-11-30)

- `wan_wendner_cusatis_2016_mars_sulfur_concrete`, preprint Conclusions, identifies “50% sulfur and 50% Martian soil simulant” as the preferred lab mix. `nasa_2024_curiosity_convict_lake_elemental_sulfur`, PIA26307, reports that APXS found “the crystalline material is elemental sulfur” at Convict Lake. The observation supplies no accessible quantity or recovery rate.
- `spacevalue_mars_sulfur_and_troilite_fixture_2026` assigns elemental sulfur 0.05 utility, USD 9,109.37/kg and a 1,000 kg/year chemical allowance. An illustrative 50 wt% binder scenario converts the allowance to 2,000 kg of mix. At 0.365 kg S per kg modeled troilite, filling the allowance requires 2.74 t of that phase before processing losses. rc-1063 records qualified binder, local availability and project demand. Extracted data in `extracted_data/r1145_mars_sulfur_binder_and_local_supply.csv`.

## R1146 — Mars-orbit water lots and moon supply (2026-11-30)

- `palaszewski_2021_mars_moons_propellant_scenarios`, PDF p. 6, uses “approximately 100 MT of water” for 78 t of hydrolox in a Mars Base Camp lander example. The study uses the water batch as a design guide and explores moon water grades from 1e-5 to 1e-1 mass fraction as assumptions. `fraeman_etal_2014_phobos_deimos_metal_oh`, abstract, reports “a 2.8 μm metal–OH absorption present on both moons” without an extractable water estimate.
- `spacevalue_mars_orbit_water_market_fixture_2026` gives Mars-orbit water 1.00 utility, USD 8,951.10/kg direct value and a 33,000 kg/year shared propellant allocation. The 100 t architecture batch equals 3.03 years at that allocation with no other buyers or losses. Neither study establishes orbital purchase cadence or competing supplier throughput. rc-1064 records buyer lot, local sourcing and orbit scope. Extracted data in `extracted_data/r1146_mars_orbit_water_lot_and_local_supply.csv`.

## R1147 — Mars-surface water stock and propellant plant demand (2026-11-30)

- `oleson_etal_2024_compass_mars_propellant_water_options`, PDF pp. 2–3, designs 300 t of LOX/methane production in 20 months, with a “150 t of water stock” traded between Earth delivery, subsurface ice and surface soil. The delivered case stages the water before propellant production.
- `spacevalue_mars_surface_water_market_fixture_2026` gives 0.25 water utility, USD 46,373.72/kg direct value and an 11,000 kg/year propellant allocation. Spreading the design stock over the propellant production window gives a 90 t/year water equivalent, with the model allocation equal to 12.2% of that comparator. The modeled stock and production period establish no recurring purchases or local-water operating cost. rc-1065 records the stock, intake and competing supply gap. Extracted data in `extracted_data/r1147_mars_surface_compass_water_balance.csv`.

## R1148 — Mars CO2 intake and supplemental import scope (2026-11-30)

- `oleson_etal_2024_compass_mars_propellant_water_options`, PDF p. 5, uses “atmospheric CO2” and water to produce methane at about 4.6 kg/h. The rate represents 12.65 kg CO2-equivalent/h incorporated into methane at ideal carbon conversion. `reeves_2016_ksc_marco_polo_co2_module_demonstration` reports an 88 g/h CO2 collection test on a separate ground demonstrator.
- `spacevalue_mars_surface_co2_market_fixture_2026` assigns Mars CO2 0.02 utility, USD 3,523.20/kg and 1,000 kg/year in the shared chemical class. Using the entire allowance as chemically available feed would support at most 363.6 kg of methane or 79.1 hours at the design rate. The studies do not establish a shortfall in locally collected CO2 or a purchase rate. rc-1066 records intake conditions and residual demand. Extracted data in `extracted_data/r1148_mars_co2_plant_intake_and_market.csv`.

## R1149 — Mars habitat ammonia and the propellant allocation (2026-11-30)

- `masangkay_sweterlitsch_frahlman_2026_supplying_nitrogen_moon_mars_ices2026_238`, printed p. 14 Table 5 “Air save” and “No air save” rows, gives 119–729 kg and 1,092–4,620 kg N2 per Mars surface mission. With the ideal NH3 conversion from `nist_webbook_ammonia_molecular_weight` and `ciaaw_abridged_atomic_weight_nitrogen`, the maxima require 886 and 5,617 kg NH3.
- `spacevalue_mars_surface_water_market_fixture_2026` and `spacevalue_mars_surface_ammonia_market_fixture_2026` resolve to the same “in-space propellant” market at 11,000 kg/year. Charging either ideal habitat maximum against one year leaves 10,114 or 5,383 kg for water if each is the sole other buyer. The paper gives habitat nitrogen requirements and does not establish an ammonia purchase or timing. rc-1067 records the end-use and shared allocation boundary. Extracted data in `extracted_data/r1149_mars_habitat_ammonia_propellant_pool.csv`.

## R1150 — LEO water flight use and market throughput (2026-11-30)

- `iss_national_lab_2023_furphy_water_transfer` reports a Furphy tanker “filled with three gallons of water” and a successful in-station transfer between tanks. The three gallons describe initial inventory. `momentus_2023_vigoride5_water_met_first_orbit_raise` reports Vigoride-5 raised orbit using “distilled water as propellant”.
- `spacevalue_leo_water_market_fixture_2026` assigns LEO water 1.00 utility, USD 2,351.96/kg direct value and a 275,000 kg/year shared propellant allocation. Assuming U.S. gallons and water density of about 1 kg/L, the annual model allocation represents about 24,200 initial Furphy inventories by mass. The demonstrations establish flight handling and use without purchaser uptake or replenishment schedules. rc-1068 records product, compatible buyer and cadence requirements. Extracted data in `extracted_data/r1150_leo_water_flight_and_buyer_scale.csv`.

## R1151 — LEO nickel-iron feed qualification and print scale (2026-11-30)

- `esa_2022_iss_metal_printer_316l_specimen`, p. 4, specifies “Stainless Steel 316L” for the specimen. `esa_2024_iss_metal_printer_flight_demonstration` describes stainless-steel wire feed and four planned prints of less than 250 g each, with two to four weeks per print. ESA reported the first full part in September 2024.
- `spacevalue_leo_nickel_iron_market_fixture_2026` assigns LEO nickel-iron 0.70 utility, USD 1,558.08/kg direct value and a 125,000 kg/year shared structural allowance. The declared 90% Fe, 9% Ni and 0.5% Co assay leaves 316L wire qualification and conversion yield unresolved. The model allowance exceeds 125,000 planned four-print batches by finished mass alone. rc-1069 records feed qualification and buyer throughput. Extracted data in `extracted_data/r1151_leo_nickel_iron_wire_and_print_scale.csv`.

## R1152 — LEO ammonia coolant stock and market allocation (2026-11-30)

- `macatangay_2009_iss_liquid_ammonia_inventory`, p. 3, lists “Per loop: 272kg (600lbs)” for the ISS External Active Thermal Control System. Two such charges total 544 kg of coolant inventory.
- `spacevalue_leo_ammonia_market_fixture_2026` assigns LEO ammonia 0.60 utility, USD 1,330.44/kg direct value and the same 275,000 kg/year propellant allocation as `spacevalue_leo_water_market_fixture_2026`. Allocating the full ceiling to coolant would represent about 506 two-loop fill equivalents per year by mass. The cited inventory establishes the size of a fill. Annual procurement and recharge cadence remain unverified. rc-1070 records buyer use and throughput. Extracted data in `extracted_data/r1152_leo_ammonia_coolant_inventory_and_market.csv`.

## R1153 — LEO silicates and finished debris shielding (2026-11-30)

- `cline_davis_resendez_aston_2025_basalt_mmod_fabric`, PDF p. 1 abstract, evaluated basalt fabric, described as “glass fiber made from melting volcanic rocks,” as a Nextel substitute in micrometeoroid and orbital debris shields. The stuffed Whipple tests showed “conflicting results depending on the geometric scale of the tests.”
- `spacevalue_leo_silicates_market_fixture_2026` assigns bulk LEO silicates 0.25 utility, USD 432.72/kg and a 75,000 kg/year shared shielding allocation. The tests address fabricated material in specific shield configurations. Asteroid feed suitability, conversion yield, installed shield qualification and buyer volume remain unverified. rc-1071 records the debris-shield product basis. Extracted data in `extracted_data/r1153_leo_silicates_mmod_product.csv`.

## R1154 — LEO carbon dioxide and onboard Sabatier feed (2026-11-30)

- `barta_anderson_lange_2015_iss_eclss_co2_mass_flow`, PDF p. 5 (slide 4), shows the “ISS ECLSS” three-person, one-year mass flow. Crew-generated CO2 totals 1,139 kg. The removal assembly sends 617 kg to the Sabatier reactor and vents 522 kg. Oxygen generation supplies 112 kg of hydrogen to the reactor. The illustrated flow includes zero imported CO2.
- `spacevalue_leo_co2_market_fixture_2026` assigns LEO CO2 0.30 utility, USD 563.56/kg and a 25,000 kg/year shared chemical allowance. That allocation is about 40.5 times the illustrated internal Sabatier feed. rc-1072 records the need to quantify residual external intake after onsite recovery and hydrogen constraints. Extracted data in `extracted_data/r1154_leo_co2_sabatier_internal_supply.csv`.

## R1156 — Cislunar silicate shielding geometry and buyer scope (2026-11-30)

- `george_etal_2024_artemis_i_orion_radiation`, p. 49 and Fig. 2a, reports measured Artemis I inner-belt peak absorbed dose rates of 287 and 134 µGy/min in Orion's crew cabin and “storm shelter”, respectively. The simulated October 1989 solar-particle event gives 414 and 95 µGy/min. No solar-particle event occurred on the mission. In Extended Data Fig. 6 (PDF p. 14), a vehicle CAD model gives over 20 g/cm² along 80% of rays from the shelter detector.
- `spacevalue_cislunar_silicate_shielding_fixture_2026` gives both cislunar silicates and phyllosilicates 0.25 utility, USD 1,603.10/kg after processing and one shared shielding allocation of 15,000 kg/year. The Orion results depend on the vehicle shielding geometry and radiation environment. The study supplies no qualified silicate product mass or annual orders at a cislunar depot. rc-1074 records the installed-product and buyer evidence needed for this market. Extracted data in `extracted_data/r1156_cislunar_silicate_shielding_market.csv`.

## R1157 — Lunar oxygen solicitation and delivery scope (2026-11-30)

- `nasa_glenn_2026_leia_oxygen_topic2_performance`, Attachment B2 §§1.1.1, 1.2.1 and 1.7.1, requires scalability to 10 t O2/year, encourages a 1 t/year pilot at 200 operating days/year, and requires 48 hours of integrated ground operation. Section 1.5.2 gives notional contaminant limits below 1% non-condensables and 0.5% condensables for downstream liquefaction. Section 1.9.1 reads “Capture and storage of products is not required.”
- `spacevalue_lunar_silicates_shielding_fixture_2026` gives the lunar silicates row USD 1,240.77/kg and the fixture has no standalone oxygen row. The solicitation gives a local production design benchmark before liquefaction, storage and delivery. It supplies no purchase mass or price for oxygen delivered on the Moon. Existing rc-1036 stays open with the new product evidence. Extracted data in `extracted_data/r1157_leia_lunar_oxygen_procurement_scope.csv`.

## R1159 — GEO hydrazine transfer lot and serviceable fleet (2026-11-30)

- `orbitfab_kamino_geo_hydrazine_mission_2026`, “Kamino Mission”, lists “50 kg of hydrazine” for a GEO-adjacent demonstration with RAFTI-enabled clients and a GRIP interface. The operator lists Q2 2027 and “In test”. The mass is a planned mission delivery.
- `spacevalue_geo_fleet_to_propellant_allocation_2026` derives the 44,600 kg/year GEO import scenario from 613 active payloads and an assumed stationkeeping rate, then allocates 55% to propellant. The resulting 24,530 kg/year equals about 491 Kamino-size lots per year by mass. The two figures measure different scopes. Kamino supplies one planned transfer case with identified hardware and no recurring cadence. rc-1076 records the gap between gross fleet consumption and annual purchases by externally serviceable clients. Extracted data in `extracted_data/r1159_geo_hydrazine_transfer_and_serviceable_market.csv`.

## R1160 — GTO depot market and client injection orbit (2026-12-01)

- `eumetsat_2025_mtgs1_supersynchronous_transfer`, “How is this LEOP different” and “Then what?”, compares MTG-I1's standard transfer (about 250 km perigee, just under 36,000 km apogee, about 6°) with MTG-S1's “super synchronous transfer orbit” (about 300 km perigee, 65,000 km apogee, 21°). MTG-S1 used three perigee-raising and two apogee-lowering maneuvers.
- `spacevalue_gto_standard_orbit_market_record_2026` uses one standard-orbit delivery benchmark (2,455 m/s LEO to GTO) and one 81,600 kg/year total. The GTO water fixture shows 0.80 utility, USD 3,931.71/kg after processing and a 44,880 kg/year shared propellant allowance. The published injection profiles establish that transfer-orbit clients can have different rendezvous requirements. They give no refueling purchases, interface acceptance, or accessible fraction of the annual launch cohort. rc-1077 records the orbit matching required for a depot-specific valuation and market. Extracted data in `extracted_data/r1160_gto_market_orbit_compatibility.csv`.

## R1162 — Helium-3 Earth buyer and asteroid feed scope (2026-12-01)

- `bluefors_2025_interlune_helium3_offtake`, September 16 release, says Bluefors agreed to purchase “up to ten thousand liters of helium-3 annually” in 2028–2037 for terrestrial cryogenics. The named supplier is Interlune. The public announcement gives no unit price or liter reference conditions. `nasa_2026_interlune_resource_development_award`, award paragraph, gives USD 6.9 million for a NASA technology-development contract.
- `nagao_etal_2011_itokawa_noble_gas_grains`, p. 1128 abstract, reports noble-gas isotope analysis in “three rocky grains” returned from Itokawa and identifies implanted solar helium. The abstract quantifies neither a representative asteroid isotope grade nor recovery at production scale. `spacevalue_helium3_catalog_coverage_record_2026` records zero helium product rows in each of the Earth and lunar-surface fixtures. rc-1079 records a named Earth-side buyer and the evidence required before assigning asteroid-derived revenue. Extracted data in `extracted_data/r1162_helium3_earth_buyer_and_feed_scope.csv`.

## R1163 — Lunar paving product and local silicate supply (2026-12-01)

- `gines_palomares_etal_2023_paver_lunar_simulant`, Abstract and Results, describes “interlocking capabilities” for elements about 250 × 250 mm produced by laser melting lunar-regolith simulant. Ten 10 mm cubes averaged 93.97 MPa compressive strength with a 55.88 MPa standard deviation. The Discussion reports cracking in a 22 mm three-layer sample. These measurements establish laboratory processing and coupon-scale properties.
- `spacevalue_lunar_silicates_shielding_fixture_2026` assigns lunar silicates 0.03 utility, USD 1,240.77/kg after processing and a shared 7,500 kg/year shielding allowance. Paving would compete with locally processed regolith and requires a qualified installed product. The experiment gives no imported feed qualification, installed cost or buyer order schedule. rc-1080 records the paving-specific comparison. Extracted data in `extracted_data/r1163_lunar_paving_product_and_local_supply.csv`.

## R1164 — Mars structural metal imports and local iron products (2026-12-01)

- `nababan_etal_2025_mgs1_iron_alloy_reduction`, p. 707 abstract, reports tests of MGS-1 simulant at 4–10 mbar. “Pure metallic iron” formed at 1,000–1,070 °C, and smelting at 1,150–1,450 °C gave liquid Fe-Si alloys and silica-rich slag. The abstract reports laboratory products. It gives no installed structural grade, plant cost or production cadence.
- `spacevalue_mars_surface_structural_metals_fixture_2026` assigns Mars-surface iron and nickel-iron 0.40 utility and about USD 74,293 and USD 74,292/kg after processing. Magnetite gets 0.15 utility and about USD 27,703/kg. The three rows draw on a shared 5,000 kg/year structural allocation. The local products are a supply comparator whose equivalence depends on finished grade and use. rc-1081 records that comparison and residual buyer scope. Extracted data in `extracted_data/r1164_mars_structural_metal_local_supply.csv`.

## R1165 — Mars-orbit habitat structure and procurement location (2026-12-01)

- `ziglar_elsperman_2024_mars_transit_habitat_structure`, p. 2, uses “aluminum lithium material” for the metallic configurations and trades composite and inflatable alternatives. The p. 4 design assumptions specify a 26.4 t whole-habitat dry-mass limit and 15-year life. The concept of operations launches the habitat, attaches it to Gateway and sends the assembled habitat to Mars orbit.
- `spacevalue_mars_orbit_iron_market_fixture_2026` gives Mars-orbit iron and nickel-iron 0.70 utility, about USD 6,178/kg after processing and a shared 15,000 kg/year structural allocation. The habitat concept supplies an engineered structure comparator and places primary structure upstream of Mars-orbit arrival. It gives no Mars-orbit iron or nickel-iron procurement or replacement cadence. rc-1082 records the product and procurement boundary. Extracted data in `extracted_data/r1165_mars_orbit_structural_buyer_scope.csv`.

## R1168 — Cislunar logistics buyer and Gateway staging scope (2026-12-01)

- `nasa_2020_gateway_logistics_services_award`, contract paragraph, says the Gateway logistics-services award guaranteed “two missions per logistics services provider” for delivery of cargo, experiments and other supplies to Gateway. `nasa_oig_2026_ml26_002_gateway_staging_shift`, p. 1, reports NASA's 2026 shift from Gateway staging toward “building a permanent Moon base”. The memo gives no disposition for the individual logistics award.
- `spacevalue_cislunar_nrho_import_scenario_2026` models an NRHO depot with 100,000 kg/year in total imports and 55,000 kg/year in the shared propellant allocation. The historical award concerns cargo-delivery services. It supplies no depot purchase quantity for asteroid commodities or annual buying cadence. rc-1085 records the architecture and buyer assumptions needed for an NRHO market. Extracted data in `extracted_data/r1168_cislunar_gateway_buyer_scope.csv`.

## R1169 — Earth chromite concentrate grade and sale route (2026-12-01)

- `tharisa_2024_metallurgical_chromite_product_grade`, PDF p. 39, gives typical metallurgical concentrate grade of 40–42% Cr2O3, with silica “lower than 5.0%”. Stoichiometric conversion gives 27.37–28.74 wt% elemental Cr. `usgs_mcs2026_chromium_chapter`, printed p. 66, reports a 2025 estimate of USD 290/t for “Chromite ore (gross weight)”.
- `spacevalue_earth_chromite_contained_value_fixture_2026` leaves the Earth chromite direct price blank and credits contained fractions of 0.465 Cr and 0.25 Fe. At the fixture's elemental prices the full contained value is USD 5.19475/kg model phase. The USD 0.29/kg ore benchmark has a different product and mass basis, and is not a quote for Tharisa's specific grade. rc-1086 records the concentrate-sale comparator and the need for qualification, beneficiation and offtake evidence. Extracted data in `extracted_data/r1169_earth_chromite_concentrate_sale_route.csv`.

## R1170 — Earth graphite concentrate and active anode offtake (2026-12-01)

- `nmg_2026_q3_graphite_offtake_products`, PDF pp. 13 and 15, describes 13,000 t/year of active anode material for Panasonic Energy, subject to the start of commercial operations and “final product qualification”. It separately describes a Canadian supply and marketing agreement for 30,000 t/year of graphite concentrate. `nmg_2026_sec_graphite_anode_price_spec` defines a high-energy anode pricing comparator at ≥99.97% C and 360–370 mAh/g. Those figures describe the cited price benchmark.
- `spacevalue_earth_carbon_product_fixture_2026` values generic “Amorphous / graphitic carbon” at USD 0.20/kg with a 10^12 kg/year ceiling. The filings identify grade-dependent products and conditional volumes for specified projects. They give no accepted asteroid feed, saleable conversion yield or offtake for generic carbon. rc-1087 records the product and buyer comparison. Extracted data in `extracted_data/r1170_earth_graphite_products_and_offtake.csv`.

## R1171 — LEO supported palladium catalyst and replacement demand (2026-12-01)

- `perry_carrasquillo_harris_2006_iss_palladium_bed`, printed p. 4, describes the ISS trace contaminant oxidizer bed as “approximately 1 kg of 0.5% palladium (Pd) catalyst” on alumina pellets. This gives about 5 g Pd per bed. The figure is a component inventory.
- `spacevalue_leo_palladium_market_fixture_2026` assigns LEO palladium 0.00 utility and routes it to Earth at about USD 13,613/kg with a 190,000 kg/year market cap. The ISS example establishes a use for an engineered supported catalyst. It gives no raw-metal purchase or bed replacement cadence. rc-1088 records the supported-product and buyer boundary. Extracted data in `extracted_data/r1171_leo_palladium_catalyst_bed_scope.csv`.

## R1172 — Lunar platinum and regenerative fuel-cell stack procurement (2026-12-01)

- `infinity_2026_nasa_lunar_fuel_cell_delivery`, Q3 update, reports delivering a “2 kW fuel cell stack” to NASA Glenn for a lunar regenerative fuel-cell prototype. `usaspending_80nssc25c0453_rfc_development` records a NASA Phase III R&D award for a 2 kW regenerative fuel-cell project. Neither record provides the delivered stack's catalyst inventory. Applying `srinivasan_et_al_1994_pemfc_space_electric_vehicle_dual_use_transfer_vol2`'s historical low-loading comparator of 1.2 g Pt/kW (p. 411) gives an illustrative 2.4 g Pt per 2 kW stack.
- `spacevalue_lunar_surface_platinum_fixture_2026` assigns lunar-surface platinum 0.00 direct utility and an Earth-return route at about USD 11,556/kg with a 170,000 kg/year terrestrial cap. The procurement supplies a component-scale technology-development example on Earth. It gives no lunar catalyst purchase, replacement schedule, or evidence of acceptance of asteroid-derived platinum. rc-1089 records that buyer and product scope. Extracted data in `extracted_data/r1172_lunar_platinum_fuel_cell_buyer_scope.csv`.

## R1173 — Mars nickel catalyst bed and structural market scope (2026-12-01)

- `franco_2019_sabatier_catalyst_mars_isru_ices2019_077`, pp. 2–3, identifies SNG 8000 as “nickel-based”. Table 1 gives a mean pellet charge of 27.89 ± 0.485 g for that product and 20.01 ± 0.557 g and 14.30 ± 0.305 g for two supported ruthenium alternatives. These are total catalyst charges in experimental reactors. Table 1 supplies no contained nickel assay.
- `spacevalue_mars_surface_nickel_catalyst_scope_2026` assigns Mars-surface nickel 0.70 utility, USD 130,199.95/kg after processing and a 5,000 kg/year shared structural allowance. The experiments supply catalyst-product and charge benchmarks. They give no production-plant order volume, material qualification for asteroid nickel or annual replacement rate. rc-1090 records the catalyst-specific market scope. Extracted data in `extracted_data/r1173_mars_nickel_sabatier_bed_scope.csv`.

## R1174 — Lunar water import scenario and site-specific local supply (2026-12-01)

- `colaprete_etal_2010_lcross_cabeus_water_ice`, Abstract, estimates water ice at “5.6 ± 2.9% by mass” at the Cabeus impact site using the excavated material estimated to have reached sunlight. `li_etal_2018_lunar_polar_exposed_water_ice`, Abstract and Discussion, reports ice signatures in about 3.5% of the cold traps assessed. The latter measures surface detections and cannot be read as a subsurface grade or resource tonnage.
- `spacevalue_lunar_surface_water_market_fixture_2026` assigns lunar surface water 0.60 utility, USD 28,733.10/kg after processing and a 27,500 kg/year shared propellant allowance. If the full allowance were water and local feed matched the central Cabeus grade, about 491 t/year of feed would contain that water at ideal recovery. Neither observation sets site throughput, product qualification or residual purchases. rc-1091 records the local-supply and buyer scope. Extracted data in `extracted_data/r1174_lunar_surface_water_local_feed_scope.csv`.

## R1175 — Lunar habitat nitrogen and shared water-ammonia allowance (2026-12-01)

- `lynch_et_al_2023_logistics_rates_beyond_leo`, pp. 17–18 Tables 16, 18 and 20, gives a two-person, 14-day nonregenerative habitat case with 113.7 kg of water and “Nitrogen, Total” of 17.1 kg. Including the carrier and bag gives 75.6 kg for nitrogen logistics. Using `nist_webbook_ammonia_molecular_weight` and `ciaaw_abridged_atomic_weight_nitrogen`, the ideal feed equivalent of the nitrogen gas alone is 20.79 kg NH3.
- `spacevalue_lunar_surface_ammonia_market_fixture_2026` assigns ammonia 0.60 utility and USD 28,733.58/kg, and it shares a 27,500 kg/year propellant allowance with `spacevalue_lunar_surface_water_market_fixture_2026`. If this mission consumed water and converted ammonia to its nitrogen at ideal recovery, their combined mass would be 134.49 kg. The logistics case supplies no ammonia purchase or annual mission cadence. rc-1092 records the lunar demand and allocation scope. Extracted data in `extracted_data/r1175_lunar_habitat_nitrogen_and_water_allocation.csv`.

## R1176 — Earth magnetite concentrate grade and realised price (2026-12-01)

- `fortescue_2022_iron_bridge_concentrate_grade`, product paragraph, describes a “67% Fe magnetite concentrate” design product. `fortescue_2026_iron_bridge_magnetite_sales`, printed p. 38, reports a FY26 “Magnetite realised price” of USD 120/dry tonne and Iron Bridge shipments of 9.0 million wet tonnes. The price and volume have different moisture bases.
- `spacevalue_earth_magnetite_contained_value_fixture_2026` leaves the Earth magnetite direct price blank and credits 0.724 kg Fe/kg phase. With iron at USD 0.319/kg, the gross contained proxy is USD 0.230956/kg phase. Fortescue's USD 0.12/kg dry concentrate is a product-specific comparator. It supplies no asteroid feed sale quote or buyer commitment. rc-1093 records the qualified concentrate route and dry-mass basis. Extracted data in `extracted_data/r1176_earth_magnetite_concentrate_sale_route.csv`.

## R1184 — Lunar ilmenite wet-route iron recovery (2026-12-01)

- **wajima_2026_ilmenite_iron_electrodeposition** (Results and Discussion, ACS Omega 11:66091–66099): commercial ilmenite leaching gave maximum dissolved Fe of 1.56 mmol/g (23.7%) and Ti of 1.63 mmol/g (24.8%). Electrode deposits were observed by SEM-EDS, but “the recovered iron was not quantified.”
- Spacevalue `spacevalue/catalog.py` and `spacevalue/cargo.py` at `2c3d2143d99afab9ffc6e9b9b29e23af3b6c2bda` use ideal ilmenite coefficients of 0.368 Fe and 0.316 Ti to form an elemental value proxy. The bench experiment constrains dissolution only. Lunar structural product value requires quantified recovery and a qualified output.

**Verdict.** Open **rc-1099** for wet-route recovery and product scope. Extracted data in `extracted_data/r1184_lunar_ilmenite_wet_iron_route.csv`.

## R1185 — Lunar aluminum alloy structural utility (2026-12-01)

- **belvin_etal_2006_lunar_habitat_structures** (PDF p. 10, Rigid Habitat Systems): Apollo used an “aluminum alloy” rigid structure. Its ascent-stage structural subsystem weighed 465 kg, 22.5% of ascent-stage dry mass, and included equipment supports. The ESAS sizing study used 2024-T3 as its baseline and estimated a 14% mass reduction using aluminum-lithium 2195.
- Spacevalue `spacevalue/catalog.py` at `2c3d2143d99afab9ffc6e9b9b29e23af3b6c2bda` defers aluminum extraction and gives hibonite an empty elemental yield with a rock proxy. The NASA evidence establishes an alloy application on the lunar surface. The 465 kg subsystem mass cannot establish annual demand for qualified alloy or raw mineral feed.

**Verdict.** Open **rc-1100** for structural-use citation and product scope. Extracted data in `extracted_data/r1185_lunar_aluminum_pressure_structure.csv`.

## R1186 — Lunar aluminum wire from highlands simulant (2026-12-01)

- **walls_etal_2026_lunar_simulant_aluminum_wire** (p. 3769, Abstract): the experimental route beneficiates LHS-1 highlands simulant, refines alumina and produces aluminum reported as at least 99% pure. The abstract reports that the metal was “shaped into a wire spool” for potential electron-beam additive manufacturing.
- Spacevalue `spacevalue/catalog.py` at `008f8a82b55c574cb99802485f9a1c07c26ea6f0` gives plagioclase empty elemental yields and maps it to shielding. The source supports a local aluminum wire supply scenario for compatible users. The abstract supplies neither lunar production throughput nor buyer volumes. The demonstrated product scope is wire feedstock.

**Verdict.** Open **rc-1101** for local wire supply and residual import scope. Extracted data in `extracted_data/r1186_lunar_aluminum_wire_local_supply.csv`.

## R1187 — Feed provenance in the lunar aluminum wire experiment (2026-12-01)

- **walls_etal_2026_lunar_simulant_aluminum_wire** (Materials and methods, manuscript p. 5, Table 1 and Figure 6): three “99.9 % pure” alumina pellets were used in electrolysis. Table 1 gives 99.16% Al in the analyzed product. Figure 6 shows a spool and a circular 1 mm wire cross section. The methods do not establish a link between those pellets and LHS-1.
- The data qualify the local supply evidence for Spacevalue's lunar plagioclase row, which has empty elemental yields and routes to shielding. The observed output constrains an alumina-to-wire bench case. A feed-to-wire mass balance would require a traced simulant input and quantified losses.

**Verdict.** Refined the experiment scope in **rc-1101**. Extracted data in `extracted_data/r1187_lunar_aluminum_wire_test_boundary.csv`.

## R1188 — Lunar highlands electrolysis product scope (2026-12-01)

- **schild_etal_2025_highlands_electrolysis_products** (p. 1, Abstract): the LHS-1 direct electrolysis experiment removed 97–99% of the oxygen in its feed. The reduced material was a “complex and heterogeneous mix of alloys” that included Al-Si-Ca and Al-Si-Fe phases in multiphase particles. The authors found mechanical separation unsuitable for isolating specific alloys and detected Cr, Mn, Ni and Mo from reactor materials.
- Spacevalue `spacevalue/catalog.py` at `008f8a82b55c574cb99802485f9a1c07c26ea6f0` gives plagioclase empty elemental yields and maps it to shielding. The experiment supports a separate lunar process scenario for mixed metallic output. Qualified metal recovery, captured oxygen delivery and buyer demand require additional evidence.

**Verdict.** Open **rc-1102** for direct electrolysis product scope. Extracted data in `extracted_data/r1188_highlands_electrolysis_product_scope.csv`.

## R1189 — Anorthite leach yield and separate metal test (2026-12-01)

- **ortega_etal_2025_anorthite_alumina_stage** (Section 3.1, Table 1, and p. 17 abstract): the best reported leach-stage yield was 44% at 140 °C. The paper specifies “Stock alumina and calcium chloride were used for the electrolysis portion”. The reported metallic spheroid composition exceeded 85% Al by mass.
- Spacevalue's lunar plagioclase row defers elemental aluminum yields. The measured leach stage provides a local processing comparator. A linked process mass balance would require electrolysis recovery measured on alumina from the same feed.

**Verdict.** Added anorthite leach-stage evidence to **rc-1101**. Extracted data in `extracted_data/r1189_anorthite_leach_and_stock_alumina.csv`.

## R1190 — Vacuum regolith electrolysis oxygen energy basis (2026-12-01)

- **meier_etal_2025_vacuum_regolith_electrolysis** (poster p. 1, Molten Regolith Electrolysis Testing): “Approximately 0.6 moles of O2 per kW-hr measured” and an average oxygen rate of 0.1 kg/h. Using 31.998 g/mol gives approximately 52 kWh/kg of measured oxygen output.
- Spacevalue `spacevalue/catalog.py` generic plagioclase processing uses 1 kWh/kg phase. The NASA experiment quantifies oxygen output from molten-regolith electrolysis. A matched valuation input would require feed mass, plant energy boundaries and product conditioning. The experiment is separate from Schild et al.'s molten-salt process.

**Verdict.** Added the oxygen output and energy comparator to **rc-1102**. Extracted data in `extracted_data/r1190_vacuum_regolith_oxygen_energy.csv`.

## R1191 — Transient oxygen liquefaction and delivered product scope (2026-12-01)

- **grotenrath_etal_2021_transient_oxygen_liquefaction** (PDF pp. 6–8): a prototype tank simulation initialized at 5% fill and plotted results to about 95% by volume. At the same mean gaseous oxygen inlet flow, sinusoidal and stepped cases showed “under 2% of variation” in average pressure and temperatures.
- Spacevalue's lunar bulk silicate fixture in **rc-1036** has no standalone oxygen product. The NASA simulation treats liquefaction as a distinct stage receiving gaseous oxygen, and conditions the analysis on a specific tank and cooling system. It supplies no measured lunar storage or delivered propellant rate.

**Verdict.** Added conditioning evidence to **rc-1036**. Extracted data in `extracted_data/r1191_oxygen_liquefaction_delivery_boundary.csv`.

## R1192 — Measured oxygen liquefaction prototype rate (2026-12-01)

- **johnson_etal_2023_cryofill_oxygen_prototype** (PDF p. 8, Figure 10): the maximum-rate test used 276 kPa tank pressure with the system heaters off. The apparatus achieved “1.56 kg/hr” over 48 h, about 75 kg by rate integration.
- Spacevalue's lunar bulk silicate fixture in **rc-1036** has no standalone oxygen product. The demonstration quantifies conversion of supplied gaseous oxygen in a prototype. Lunar production, storage and delivery losses remain separate inputs to any saleable propellant scenario.

**Verdict.** Added measured conditioning throughput to **rc-1036**. Extracted data in `extracted_data/r1192_cryofill_measured_oxygen_liquefaction.csv`.

## R1193 — Passive oxygen storage loss in CryoFILL (2026-12-01)

- **johnson_etal_2025_cryofill_boiloff_test** (Table 10, Figure 25, and Section 5.1): Test 1 started at 50% fill and 207 kPa with a 250 K cold wall. The measured oxygen boil-off was “0.179 g/s (0.64 kg/h)” averaged over elapsed hours 135–140 with venting allowed.
- Spacevalue's lunar bulk silicate fixture has no standalone oxygen product. The passive vent loss is an input comparator for a specified tank and thermal boundary. A saleable oxygen scenario requires its own storage duration, thermal design and delivery point.

**Verdict.** Added the passive storage comparator to **rc-1036**. Extracted data in `extracted_data/r1193_cryofill_passive_oxygen_loss.csv`.

## R1194 — Lunar life-support oxygen use basis (2026-12-01)

- **chen_sweterlitsch_2022_lunar_life_support_oxygen** (p. 3, Table 2): “Cabin: Metabolic” uses 0.82 kg O2 per crewmember-day. Medical oxygen is 8.2 kg per habitat, modeled as contingency inventory. Cabin leakage uses 0.14 vol% per day. EVA use is accounted for separately.
- Spacevalue's lunar surface catalog at `008f8a82b55c574cb99802485f9a1c07c26ea6f0` has no standalone life-support oxygen product. The metabolic input gives 299.3 kg per crewmember for 365 occupied days. Imported demand depends on occupancy and usable local supply.

**Verdict.** Open **rc-1103** for crew oxygen demand and inventory scope. Extracted data in `extracted_data/r1194_lunar_breathing_oxygen_use.csv`.

## R1195 — Lunar EVA oxygen quantity and delivery pressure (2026-12-01)

- **chen_sweterlitsch_2022_lunar_life_support_oxygen** (p. 4, Table 3): the six-hour surface-habitat EVA uses 0.6656 kg O2 per crewmember-EVA, including 0.6566 kg at high pressure. The four-hour pressurized-rover EVA uses 0.9483 kg, including 0.9393 kg at high pressure.
- The paper's nominal four-crewmember, 30-day case requires 159.2 kg O2, comprising 86.7 kg cabin metabolic, 63.4 kg EVA, 8.2 kg contingency stock and 0.9 kg leakage. EVA accounts for about 40% of that requirement. Spacevalue's lunar catalog has no standalone oxygen end-use row. A lunar supply scenario needs a pressure-compatible oxygen stream for EVA.

**Verdict.** Added pressure-specific EVA demand evidence to **rc-1103**. Extracted data in `extracted_data/r1195_lunar_eva_oxygen_pressure_split.csv`.

## R1196 — Recycled water and residual lunar oxygen supply (2026-12-01)

- **chen_sweterlitsch_2022_lunar_life_support_oxygen** (p. 13): the modeled habitat water balance leaves “1.16 kg/CM-day of recovered water” for electrolysis after other uses. Nominal water requirements for oxygen generation are 1.30 kg per crewmember-day for the surface habitat and 1.83 for the rover. The authors estimate up to 1.68 kg per crewmember-day of excess water if trash processing also recovers water.
- Equal staffing gives an average requirement of 1.565 kg per crewmember-day. With complete pooling, the modeled shortage of water for electrolysis is 0.405 kg per crewmember-day without trash recovery and the modeled surplus with it is 0.115 kg. The study places the electrolyzer in the habitat. Rover service still requires transfer capacity and pressure compatibility. Spacevalue's lunar catalog has no standalone crew oxygen end use.

**Verdict.** Added the internal supply balance to **rc-1103**. Extracted data in `extracted_data/r1196_lunar_oxygen_water_recovery_balance.csv`.

## R1197 — Mars atmospheric oxygen production and residual imports (2026-12-01)

- **nasa_2023_moxie_completed_oxygen_runs** (NASA mission results, performance paragraph): MOXIE generated 122 g O2 cumulatively over 16 runs. NASA reports a peak of “12 grams of oxygen an hour” at “98% purity or better” and 9.8 g on the final run.
- Spacevalue `spacevalue/catalog.py` at `008f8a82b55c574cb99802485f9a1c07c26ea6f0` has no standalone Mars oxygen product. The experiment demonstrates a competing local feed route. Residual imported oxygen requires a sustained capacity and a product specification matched to the buyer.

**Verdict.** Open **rc-1104** for atmospheric supply scope. Extracted data in `extracted_data/r1197_mars_moxie_local_oxygen_supply.csv`.

## R1198 — Mars ascent oxygen scale and local atmospheric production (2026-12-01)

- **hoffman_etal_2022_moxie_human_mars_scale** (Science Advances 8:eabp8636, “Why ISRU and why MOXIE?”): a six-person oxygen-methane Mars ascent vehicle is estimated at about 50 t total mass, including about 31 t oxygen and 9 t methane. The authors describe a MOXIE-like plant producing 2–3 kg O2/hour through the 26-month predeployment cycle as sufficient to supply ascent oxygen.
- Spacevalue `spacevalue/catalog.py` at `008f8a82b55c574cb99802485f9a1c07c26ea6f0` sets a 20,000 kg/year Mars-surface ceiling across all imported commodities. The study treats ascent oxygen as local atmospheric production and the single mission’s oxygen mass exceeds that general annual import proxy. It does not establish a buyer for imported asteroid-derived oxygen.

**Verdict.** Added human-mission scale and buyer scope to **rc-1104**. Extracted data in `extracted_data/r1198_mars_ascent_oxygen_scale.csv`.

## R1204 — Spacevalue citation candidates applied (2026-12-03)

At spacevalue branch rc-citations-batch-1 commit 07b8b3bc7534aff5a9d9d075359fe1e04ce2aba0 (0.9.1, data contract 1.23.1), notes, `ref_price_source` labels, comments and CITATIONS.md change; the re-recorded fixtures move only `ref_price_source` (7 rows), `notes` (16 rows) and the stamp, and every price, yield and value column is identical to 1.23.0.

- Merrillite and chlorapatite P yields called ideal contained P beside `lewis_jones_2016_l_chondrite_phosphate_chemistry` Tables 3 and 4 (rc-1041).
- Lunar-surface comment cites `belvin_etal_2006_lunar_habitat_structures` p. 10 for qualified aluminium alloy and calls asteroid-aluminium conversion deferred (rc-1100).

Verdict: rc-1041, rc-1100 closed as applied. Extracted data: none new.

## R1205 — Spacevalue yield and market-scale labels; release source commit re-checked (2026-12-03)

At spacevalue branch rc-citations-batch-1 commit f3019a54343a35930dd750403df1f9a6af686f09 (0.9.1, data contract 1.23.1), notes and comments change; the re-recorded fixtures move only five `notes`, and every price, yield and value column is unchanged.

- The platinum, palladium, gold, silver, cobalt, copper and nickel world-production ceilings are called mine-output scale proxies with no offtake modelled, beside the 2025 flows of `wpic_metals_focus_2026q3_platinum_supply_demand`, `jm_pgm_market_report_2026`, `world_gold_council_2026_full_year_2025_flows`, `metals_focus_2026_world_silver_supply_demand`, `cobalt_institute_2026_cobalt_market_report_2025`, `icsg_2026_april_copper_mine_refined_usage` and `insg_2026_october_primary_nickel_market`, with LPPM, COMEX and LME delivery terms as physical-settlement conditions only (rc-1030, rc-1032, rc-1050 to rc-1054).

Verdict: rc-1030, rc-1032, rc-1050, rc-1051, rc-1052, rc-1053, rc-1054 closed as applied; values kept. Extracted data: none new.

## R1207 — Spacevalue method candidates labelled beside their comparators (2026-12-03)

At spacevalue branch rc-citations-batch-1 commits c9ac62c44ca8f92d3e7a41d045f1ac0e64121a3b and 042414aaae4ae42a795439a9346ff78eb48c2200 (0.10.0, data contract 1.25.0): the ammonia Earth ceiling is converted to NH3 mass; every other change is a comment, note or label that keeps the value as a scenario beside the cited comparator. Re-recorded fixtures move ammonia's Earth `annual_market_kg`, carbonates' date and source, and four notes; no price moves. `cargo.py` changes are comments and a docstring, and its golden replay is unchanged.

- rc-381: LEO comment says no source is recorded for the 500 t/yr or the ~1,000 t per departure; Howard's 1,404 t/yr stays a one-architecture comparator; value kept.
- rc-1010: comment states GTO's 81.6 t is apogee propellant used as an all-class budget, that INSAT, 115 West B and Thuraya-4 burn no water or ammonia, and that the pool is a sensitivity.
- rc-1027: comment gives the sulfur-concrete scale (Katzer & Kobaka) and says the customer's product is unspecified; the per-customer product and feed-mass cap are not modelled.
- rc-1028: comment cites Orbit Fab's xenon and hydrazine offers, RAFTI's water compatibility and MEV, and reports the 1,000 kg offer's 245.3 kg sale at 1% compatibility as a sensitivity; values kept.
- rc-1029: comment cites Heat Shield Rock's 7 wt% Ni and 50-60 kg as a find, not an ore, and MOXIE's cathode as a use; utility kept as a scenario.
- rc-1031: comment documents ilmenite valued as Fe and Ti only, the hydrogen-reduction oxygen route a separate unmodelled product (Gibson et al., Jones).
- rc-1033: comment documents the assumed delivered form: raw Fe-Ni alloy feedstock substituting launched structural metal, no orbital forming or acceptance step, beside HALO and LunA-10; values kept.
- rc-1034: comment converts 55 t of water to 42.8 t hydrolox plus 12.2 t surplus O2 and cites Paz's feedwater difference; the accepted product and purity boundary are not chosen.
- rc-1035: comment gives 7.5 t as 10 or 5 m2 at RP-1257's 75 or 150 g/cm2 against local regolith; scenario kept.
- rc-1036: comment documents that bulk silicates and ilmenite carry no oxygen credit, with LR-1, LEIA and CryoFILL as the local-oxygen comparators, and that one feed is never both rock and oxygen.
- rc-1037: comment keeps hibonite as bulk rock, local aluminium a supply scenario with MELT-CR's goal.
- rc-1038: comment cites carbothermal carbon recycle (Haggerty et al.): recurring demand is make-up loss, 250 t circulating at 1%; scenario kept.
- rc-1039: comment cites copper and aluminium lunar cable studies; no conductor buyer; scenario kept.
- rc-1040: comment cites soluble KH2PO4 crop nutrient and ~505 kg P in 2.5 t merrillite before losses; allocation kept.
- rc-1048: comment labels schreibersite's P value a contained-P proxy beside Gull et al.'s 71% orthophosphate, 23% phosphite.
- rc-1055: comment labels cap and price in contained Mo and gives the technical-oxide form (12.28 g per tonne at full recovery); recovery before crediting trace Mo is not modelled.
- rc-1056: comment gives APT at 88.5% WO3, ~1.42 g per tonne of alloy at full recovery, and the Elmet DLA offtake as ores, concentrates and sodium tungstate by delivery order.
- rc-1057: comment names 99.9% and 99.99% pellets or APR (Rhenium Alloys) and USGS's 20-25 t secondary Re apart from the 81 t primary.
- rc-1058: comment gives Umicore's 0.5 wt% intake (125x enrichment) and the 2020 Yearbook's 140 t refinery scope; feed, tolling and refined steps are not separated in the model.
- rc-1059: comment keeps the 900 t low-purity proxy and records ~320 t high-purity output (MCS 2025) and 6N/7N product grades separately.
- rc-1060: titanium comment documents that ilmenite and perovskite Ti is credited at the sponge price with no oxide-to-sponge chain, beside MIDHANI's 1,500 kg Grade II lot; the chain is not modelled.
- rc-1062: comment gives 3 t as 15 m2 at HIDH's 20 g/cm2 and Chow et al.'s compacted Mars-1a; scenario kept.
- rc-1063: comment cites Wan et al.'s 50/50 sulfur concrete and Curiosity's Convict Lake sulfur; scenario kept.
- rc-1064: comment gives 33 t as a third of Palaszewski's 100 t batch and Phobos/Deimos metal-OH as no reserve.
- rc-1065: comment cites Compass's 150 t water stock and Earth/ice/soil trade; 11 t/yr ~12% of its 90 t/yr equivalent, not a schedule.
- rc-1066: comment calls imported CO2 a contingent supplement: 1 t feeds Compass's 4.6 kg/h CH4 for 79 h.
- rc-1067: comment gives Mars N2 need as up to 5,617 kg NH3 and notes water and ammonia share one key; buyer end use is not specified before charging.
- rc-1068: comment cites Furphy and Vigoride-5 as use and interface and lists what a water buyer case needs; scenario kept.
- rc-1069: comment cites ESA's 316L ISS printer specimens; feed conversion and acceptance unmodelled.
- rc-1070: comment cites ISS external coolant, 272 kg a loop; fills would be their own orders.
- rc-1071: comment cites the basalt-fabric MMOD tests; no feed, yield or orders; scenario kept.
- rc-1072: comment cites ISS's captive crew-CO2 Sabatier feed with venting; no external intake.
- rc-1074: comment cites Orion's measured 2.14x dose ratio as vehicle shielding, not a depot purchase; scenarios kept.
- rc-1076: comment calls GEO's 44.6 t gross scale and its propellant slice not externally serviceable demand, citing Kamino's planned 50 kg.
- rc-1077: comment notes real GTO injections differ (EUMETSAT MTG-S1, MTG-I1) and a depot's reach needs its own orbit and cost; standard orbit kept as scenario.
- rc-1079: comment documents helium-3 as excluded everywhere beside the Bluefors-Interlune agreement and Itokawa's solar helium.
- rc-1080: comment cites PAVER as the local paving comparator.
- rc-1081: comment cites MGS-1 carbothermic reduction; no plant shown to undercut imports; scenarios kept.
- rc-1082: comment cites the Al-Li transit habitat assembled at Gateway; no Mars-orbit structure purchase.
- rc-1085: comment calls the NRHO depot hypothetical beside the 2020 Gateway logistics award and OIG ML-26-002.
- rc-1086: chromite comment cites Tharisa's 40-42% Cr2O3 product and USGS $290/t ore as a separate unmodelled concentrate route.
- rc-1087: comment cites NMG's anode and concentrate arrangements as qualified graphite products apart from generic carbon.
- rc-1088: comment cites ISS's ~5 g Pd catalyst bed; palladium utility stays 0.00.
- rc-1089: comment cites the 2 kW regenerative fuel-cell prototype as development, not an in-situ Pt order.
- rc-1090: comment cites Franco et al.'s 27.89 g Ni-catalyst charge as a use, not a market.
- rc-1091: comment cites LCROSS and Li et al. as site observations, not plant output; scenario kept.
- rc-1092: comment cites NASA's two-crew 14-day 17.1 kg N2 gas and no ammonia.
- rc-1093: magnetite comment cites Iron Bridge's 67% Fe product and $120/dry t as a separate unmodelled concentrate route.
- rc-1099: comment cites Wajima's wet route as an optional process case with no deposit yield.
- rc-1101: comment cites the stock-alumina wire and Ortega's 44% leach yield as a separate local supply scenario.
- rc-1102: comment cites highland electrolysis's mixed alloys and ~52 kWh/kg O2 as a separate local supply scenario.
- rc-1103: comment cites Chen & Sweterlitsch's 0.82 kg O2 a person-day and 8.2 kg contingency; a life-support oxygen end use is not modelled.
- rc-1104: comment cites MOXIE's 122 g and the ~31 t locally made ascent oxygen; no Mars oxygen row.

Verdict: rc-381, rc-1010, rc-1028, rc-1029, rc-1031, rc-1033, rc-1035, rc-1036, rc-1037, rc-1038, rc-1039, rc-1040, rc-1048, rc-1056, rc-1057, rc-1059, rc-1062, rc-1063, rc-1064, rc-1065, rc-1066, rc-1068, rc-1069, rc-1070, rc-1071, rc-1072, rc-1074, rc-1076, rc-1077, rc-1079, rc-1080, rc-1081, rc-1082, rc-1085, rc-1086, rc-1087, rc-1088, rc-1089, rc-1090, rc-1091, rc-1092, rc-1093, rc-1099, rc-1101, rc-1102, rc-1104 closed as applied; rc-1027, rc-1034, rc-1055, rc-1058, rc-1060, rc-1067, rc-1103 partly applied and kept open. Extracted data: none new.
