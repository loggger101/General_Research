# Domain 6 — Commodity / mineral market pricing (value side of the pipeline)

Backings: spacevalue `spacevalue/catalog.py` `ref_price_usd_per_kg` for every tradable element and mineral (multiplied by per-asteroid yields into every row of `profitability_catalog.csv`) and `ANNUAL_WORLD_PRODUCTION_KG`. Until R39 the prices carried only "USGS/LME/mineralogy reference", with no registered source.

## R39 - World Bank Pink Sheet

**`worldbank_cmo_pink_sheet`** (T2, hosted): `CMO-Historical-Data-Monthly.xlsx` (monthly nominal USD for 71 commodities, 1960M01 to 2026M08) and `CMO-Pink-Sheet-September-2026.pdf`. It covers gold, platinum, silver, copper, nickel, aluminium, zinc and iron ore, not the minor PGMs. (USGS was unreachable then; it was registered in R81.)

**Audit:** despite one `ref_price_date = 2026-05-29`, each price matches a different month:

| Element | our ref $/kg | best-match WB month | current (Aug-26) $/kg | status |
|---|---|---|---|---|
| Gold | 150,000 | Apr-2026 ($151,783, ratio .988) | 141,817 | current |
| Nickel | 16.5 | Jul-2026 ($16.65, ratio .991) | 16.75 | current |
| Platinum | 45,000 | ~Jul-2025 (ratio 1.006) | 57,228 | stale (~21% low) |
| Copper | 8.8 | ~Jan-2025 ($8.99, ratio .979) | 14.326 | stale (~39% low) |
| Silver | 950 | no month since Jan-2024 (closest $977) | 2,103 | stale (~55% low) |

`extracted_data/r39_commodity_price_verification.csv`.

## R45 - LBMA precious-metal fixings

**`lbma_precious_metals_fixings`** [T3, open service]: gold and silver daily since 1968-01-02, platinum and palladium since 1990-04-02 (AM fixing; silver's single benchmark). $/kg = $/oz / 0.0311034768.

| metal | our ref $/kg (2026-05-29) | LBMA @ 2026-05-29 ($/kg) | diff | LBMA 2026-09-22 ($/kg) |
|---|---|---|---|---|
| gold | 150,000 | 145,506.2 | +3.1% | 138,671.0 |
| platinum | 45,000 | 61,472.2 | -26.8% | 57,628.6 |
| palladium | 48,000 | 43,853.6 | +9.5% | 41,644.9 |
| silver | 950 | 2,436.5 | -61.0% | 2,110.2 |

Series ($/oz): gold 14,840 fixings, 34.78-5,501.70; silver 14,851, 1.272-118.45; platinum 9,216, 330-2,860; palladium 9,217, 78.75-3,339. `extracted_data/r45_lbma_precious_metals_key_numbers.csv`.

## R46 - Base metals at the stamp month; Johnson Matthey PGM report

World Bank May-2026: copper $13.543/kg vs 8.80 (-35.0%); nickel $18.806/kg vs 16.50 (-12.3%); iron is ore ($108.6/dmtu), not comparable with refined Fe. WB vs LBMA in May-2026 ($/oz): gold 4,587 vs 4,525.75 (+1.35%), platinum 1,998 vs 1,912.00 (+4.50%), silver 78 vs 75.78 (+2.93%).

**`jm_pgm_market_report_2026`** [T2; read, not hosted: JM's terms forbid reuse] (May 2026, 36 pp):

| metal | JM quote | ≈ $/kg | ours $/kg | diff |
|---|---|---|---|---|
| rhodium | above $9,000 in late December 2025 (peak $12,000 Feb-26) | ~289,357 | 320,000 | +10.6% |
| iridium | all-time high $8,000 (Q1-2026) | ~257,206 | 160,000 | -37.8% |
| ruthenium | all-time high $1,750 (Q1-2026); end-2025 record $1,275 | ~56,263 / ~40,992 | 16,000 | -71.6% / -61.0% |
| platinum | $1,908 at end March 2026 | ~61,343 | 45,000 | -26.6% |
| palladium | $1,448 at end March 2026 | ~46,554 | 48,000 | +3.1% |

Production vs JM 2025 primary: iridium ~7.5 t vs 7.1 and ruthenium ~30 vs 30.2 agree; rhodium (see R71). Osmium has no LBMA or JM price, and cobalt is in neither dataset. `extracted_data/r46_price_audit_key_numbers.csv`.

## R70 / R71 / R72 - Extraction and verification (2026-09-27)

- R70: `r70_worldbank_pink_sheet_monthly_energy_fertilizer_metals.csv` (800 months x 24 series), `r70_worldbank_pink_sheet_annual_means_2016_2025.csv` (240), `r70_worldbank_pink_sheet_sept2026_report_summary_table.csv` (64 commodities, 17 indexes); published 2025 means match the xlsx (copper 9,947 vs 9,947.42 $/mt; platinum 1,278 vs 1,278.33 $/toz).
- R71: JM supply and demand tables for Pt, Pd, Rh, Ru, Ir 2021-2026f in oz and tonnes (`r71_jm_pgm_2026_supply_demand_tables.csv`, `r71_jm_pgm_2026_key_numbers.csv`). **Correction:** R46's 17.6 t rhodium was South Africa only; total primary supply is 21.8 t in 2025, so upstream's 23 t is 5.5% high; **rc-038 withdrawn**.
- R72: JM totals, supply = primary + secondary and balance all check; oz and tonne rows agree within 0.14 t. Upstream market depth: platinum 180 t vs JM 172.9 t (+4.1%), palladium 210 vs 205.0 (+2.4%); no candidate.

## R74 - Upstream citations registered (+7)

`usgs_mineral_commodity_summaries_2026` (curated fallback prices and world production), `lme_official_reference_prices` (Ni, Co), `cme_comex_nymex_futures` (live Au/Ag/Cu/Pt/Pd basis; spacecost RP-1 and methane proxies), `yahoo_finance_yfinance`, `metals_dev_api`, `reuters_2026_gold_analyst_consensus` (gold context).

## R83 - USGS MCS 2025 hosted; world-production audit (2026-09-30)

economicspace@7d99662 cites *Mineral Commodity Summaries 2025* for the mineral_value 1.11.0 rows; v1.2 hosted. Against `ANNUAL_WORLD_PRODUCTION_KG` (`extracted_data/r83_mcs2025_world_production_key_numbers.csv`):

- Exact: gallium 760,000 kg, molybdenum 260,000 t, rhenium 62,000 kg, tungsten 81,000 t W; phosphate rock 240 Mt matches the phosphorus comment.
- Within rounding: chromium 47,000 kt vs 4.4e10 kg (-6.4%); sulfur 85,000 kt vs 8.3e10 kg (-2.4%); titanium sponge 320,000 t excl. US vs 3.0e8 kg (-6.2%).
- **rc-055:** ammonia 1.8e11 kg N is +20% above 150,000 kt (2024e) and contradicts its own comment "~150 Mt N as ammonia".
- Germanium has no world table ("global production data were limited").

v1.0 and v1.1 carry identical values, so no discrepancy is edition drift.

## R114 - An osmium price source (2026-10-04)

**`ipa_sfa_2026_osmium_pgm_factsheet`** (IPA/SFA Oxford, May 2026; read): osmium has no exchange benchmark or market transparency, is priced per transaction, and has been "fixed in the 300-400$/oz range since the 2000's" (~$9,600-12,900/kg); output is hundreds of kilograms a year. Upstream's $13,000/kg is $404/oz. Cobalt's gap stays open. `extracted_data/r114_gr_links_key_numbers.csv`.

## R115 - Prices against the hosted USGS summaries; five candidates (2026-10-04)

Against economicspace@29a0309 (v1.11.0 elements stamped 2025-01-31, citing MCS 2025):

- **titanium (rc-062):** sponge import value $10.60-13/kg over 2020-2024e vs cell $9 and note $7-10.
- **tungsten (rc-063):** MCS 2025 withholds the price; MCS 2026 gives APT $331 -> $675 per mtu through 2025 ($41.7 -> $85.1 per kg W), the cell ~47% below end-2025.
- **gallium (rc-064):** 2024e $500 (range $450-625); cell $600, the note's $700 not printed.
- **ammonia (rc-065):** $440 per short ton read as $450 per metric ton (it is $485/t).
- **cobalt production (rc-066):** 2.3e8 kg vs 3.10e8 for 2025e (-25.8%; it is Congo alone).
- Agreeing: chromium $12.35/kg vs $10-12; rhenium $1,370 vs $1,200-1,600; molybdenum $47 vs $44; germanium $2,100 vs $2,000-3,000; sulfur $69-116 per long ton vs $80-100/t.

`extracted_data/r115_usgs_new_element_prices_cobalt_production.csv`. Also read live: `metals_dev_api` (live LBMA/LME/MCX feed, free tier).

## R164 / R165 - Candidates (2026-10-14)

rc-125 (osmium market depth), rc-126 (cite the factsheet for the osmium price), rc-141 (palladium to LBMA 2026-05-29 $43,853.6/kg), rc-142 (gold to $145,506/kg), rc-144, rc-145, rc-146 (cite USGS for carbonates, plagioclase, iron ore), rc-147, rc-148, rc-149, rc-150, rc-151, rc-152, rc-153 (re-pin gold, nickel, palladium, platinum, copper, chromium and titanium production to MCS 2026), rc-154 (cite MCS 2026 pig iron). Texts in `revision_candidates.csv` (open) and `revision_candidates_closed.csv`.

Extracted data: `extracted_data/r165_price_cells_vs_registered_sources.csv`.

## R182 - Osmium production and price in full (2026-10-16)

The IPA/SFA factsheet re-read (16 pp):

- p10: "Annual global production of osmium is likely to therefore have been limited to about 500kg-550kg/annum over 2024 and 2025." (companies report none); rc-125 now cites it.
- No exchange, LBMA or JM price exists; Engelhard's (BASF) Industrial Bullion sheet: "Osmium prices have historically been very stable (due to lack of market liquidity), fixed in the 300-400$/oz range since the 2000s."; SFA's 2019-2025 sponge-price reconstruction is a chart (200-500 $/oz axis). Priced "at each transaction between the seller and buyer, including the nominal metal price plus associated fabrication, storage, transport and related costs." rc-126 stays open.
- Losses: nitric acid or peroxide oxidation "forms osmium tetroxide (OsO₄) that goes to vent scrubbers, so any operation that loses ruthenium also loses osmium"; Amplats recovered potassium osmate "until around the year 1990;" and later "concluded recovery was not to be pursued due to complexity and hazard."
- A vendor quote of EUR 54.30/g (EUR 1,688.92/oz, 2026-09-24) runs 4-5x the industrial band; not registered.

`extracted_data/r182_osmium_production_price_key_numbers.csv`.

## R190 - Catalogue audited cell by cell (economicspace@d77f1ce; no candidate)

`asteroid_pipeline/mineral_value_catalog.csv` (59 rows):

- Prices: copper 13,543/t and nickel 18,806/t are WB May-2026 exactly; iridium $257,206/kg and ruthenium $56,263.8/kg are JM's $8,000 and $1,750/oz; platinum 61,472.2 is LBMA via applied rc-034; gold, silver, palladium remain open as rc-142 and rc-141; tungsten 45.0 is the start-2025 level deferred in applied rc-063 (end-2025 ~$85/kg is the owner's call).
- Production: Ga/Mo/Re/W exact (R83); Rh/Ir/Ru within ~6% of JM (R71).
- Yields: the nickel-iron phase carries Pt 15 / Pd 10 / Ru 3 / Ir 4 / Os 2 / Rh 1.5 / Au 1 ppm (~36.5 total); the R72 ratio audit stands.

Do not re-audit unless upstream changes a value or note.

## R336 - Metals.Dev provider timestamps become the retrieval day (2026-11-02)

Sources `metals_dev_api` and `spacevalue_metals_dev_timestamp_record_2026`:
provider documentation at https://www.metals.dev/docs, Latest Endpoint / API
Response and general response-property table; spacevalue@873b91c1ce51fd2f5fe9ead63ce171d755e73011,
`spacevalue/catalog.py`, README, original snapshot and LICENSE;
spacecost@860bef9902aa67fec705875cd52fdb8e6def159f, original quote/delivery dependencies.
The provider calls a timestamp the "date & time the data is collected".
Its latest example carries `timestamps.metal=2023-07-05T06:16:02.829Z`;
the general table also names `timestamp`. This is collection provenance,
not a trading-session close. The adapter instead reads `date` or
`timestamp_iso`, then the current UTC day (catalog.py L2239), and writes
that selection into `live_price_date` (L2253-2257).

Twelve original adapter comparisons replay a field subset of the documented
example through a local HTTP stub. No real credential or live price request
is used. Six supported metals are accepted. With the unchanged provider
example, only the simulated retrieval clock changes:

| simulated retrieval UTC | provider metal date | original live_price_date |
|---|---|---|
| 2026-11-02 12:00 | 2023-07-05 | 2026-11-02 |
| 2026-11-03 12:00 | 2023-07-05 | 2026-11-03 |

The same price payload therefore acquires a different quoted date on replay.
A constructed midnight-boundary response with metal timestamp 2026-11-01
23:59:30Z, read at 2026-11-02 00:00:20Z, is likewise labelled November 2.
Constructed root-timestamp and different metal/currency-date cases also fail
to retain the metal collection date. These five cases isolate field mapping;
they do not report the freshness of an actual API response.

Seven controls cover the already-read legacy date fields, a same-calendar-day
provider timestamp, DEMO/empty keys, HTTP failure and a payload without rates.
Exposing the provider date through the adapter's existing `date` input restores
the expected metadata while every other result column remains exactly equal.
Every original adapter result repeats exactly. All accepted numerical prices
match the unchanged rate-times-troy-ounce conversion independently.

Four complete `build_mineral_value_catalog` pairs include merge, destination
handling, validation and CSV export/readback. Each affected 59-row build has
six `metals.dev` rows whose wrong date survives to disk. Repeating the original
build gives an identical frame; the metadata-only input diagnostic changes
only `live_price_date`, both in memory and after CSV reread. `catalog_date`
continues to record the build day separately. DEMO-key and recorded-snapshot
catalogs are unchanged controls. Two builds from `metals-2026-10-07` at the
two simulated clocks are wholly identical and make no HTTP call.

Verdict: the optional keyed adapter drops available provider collection time
and replaces it with retrieval-day metadata. `rc-267`: preserve the documented
metal timestamp and keep retrieval/catalog time separate. This finding changes
quote provenance, with no numerical price discrepancy in these tests; default
unkeyed and recorded-release behaviour remain effective controls. No current
market-price level, live-service staleness, or published-release corruption is
claimed. `extracted_data/r336_metals_dev_timestamp_provenance.csv`.

## R341 - Henry Hub contract heating-basis link (2026-11-03)

`cme_comex_nymex_futures`, NYMEX Chapter 220 PDF p1, 220101,
calls the gas "consisting essentially of methane" and requires the
then-effective Sabine FERC tariff. Sections 220102.B/C state a 10,000-MMBtu
trading unit and USD/MMBtu pricing. The read establishes the Henry Hub
contract link; it does not establish any market close or the metals,
heating-oil or crude-oil contract specifications.

At spacecost 860bef9902aa67fec705875cd52fdb8e6def159f,
`spacecost/units.py` L69-75 converts this quote with 0.04739 MMBtu/kg,
an implied 50-MJ/kg net basis. The linked tariff's condensed-water definition
and the methane gross/net comparison are recorded in domain 14's R341 block.
Verdict: `rc-275`, gross versus net basis in the methane proxy.
Contract extraction: `extracted_data/r341_henry_hub_contract_basis.csv`.
Calculation record: `14_propellant_consumable_prices/extracted_data/r341_methane_quote_heating_basis.csv`.

## R355 - Open candidates re-checked at current upstream (2026-11-03)

Read at economicspace 54e30b0, spacecost 860bef9, spacevalue 873b91c and
AsteroidCatalog 66fb47a: the 72 open candidates last checked at older commits.
None has been applied or superseded; all stay `open`. Every open row now
stands at those commits. Row-by-row verdicts and locations are in
`extracted_data/r355_candidate_recheck.csv`.

- **Retargeted from economicspace to spacevalue (16), values unchanged.**
  economicspace `modules/mineral_value.py` now says "STAGE 2 DOES NOT PRICE
  ANYTHING ANY MORE" (L4) and re-exports `ANNUAL_WORLD_PRODUCTION_KG` from
  spacevalue (L176). `spacevalue/catalog.py` holds rc-125 and rc-147 to rc-153
  (production depths, L883-L903) and rc-126, rc-141, rc-142, rc-143, rc-145 and
  rc-146 (price rows). rc-121 is now `catalog.py` L2688 with `cargo.py` L137; a
  search of those two files and economicspace `calc.py` still finds no payable
  fraction or treatment or refining charge. rc-177's constant is
  `catalog.py` L342 and is gone from `master.py`; the spacecost figure pair is
  unchanged.
- **Line references updated.** rc-091 is `calc.py` L5320-5329 and L5343 and
  `master.py` no longer holds a copy; the $800/W row is unchanged. rc-134 is
  `calc.py` L845, and its `current_value` no longer sets "flat, whatever the
  entry speed" inside the source comment, which never contained it. rc-135 is
  `delivery.py` L409-412.
- **Notes rewritten, point at issue unchanged.** rc-107: the third-party
  liability note now cites 14 CFR 440.9 but gives no premium basis; value
  1,500,000. rc-166: the hydrolox note re-sources its Isp sentence; 15,200 Wh/kg
  unchanged and no plant-level bound added.
- **Inputs behind wording candidates unchanged.** rc-233 and rc-234:
  `MEASURED_CELL_SECONDS` stays 735, 1,439, 4,737 and 11,676. rc-236: stage
  hardware is 8.0% (gto), 10.3% (cislunar), 11.1% (geo) and 11.4% (mars_orbit).
- **All other reference-table rows** match the checked commit in every cell but
  `pipeline_version`. The secondary homes of rc-185 to rc-190 are byte-identical.

## R356 - Candidates applied upstream (2026-11-04)

104 candidates applied and moved to `revision_candidates_closed.csv`; 35 stay
`open`. Each row's `checked_against` is the merge commit below.

- **AsteroidCatalog 99781b6** (PR #31, 0.13.0, data contract 1.11.0, tag
  `v0.13.0`): 13 candidates.
- **spacevalue 2f0b4f2** (PR #7, 0.3.0, data contract 1.18.0, tag `v0.3.0`): 21
  candidates. rc-177's spacecost half is in spacecost 4c53b6a.
- **spacecost 4c53b6a** (PR #40, 0.15.0, data contract 1.24.0, tag `v0.15.0`):
  62 candidates. Its `CHANGELOG.md` 0.15.0 lists each with the value taken.
  rc-155 took 321 s. Where a candidate offered a value or a note the note was
  taken and the value did not move: rc-090, rc-107, rc-128, rc-129, rc-135,
  rc-166, rc-186, rc-187, rc-230.
- **economicspace d10f4e5** (PR #191, no release): rc-183, rc-233, rc-234,
  rc-235, rc-236, rc-238, rc-240, rc-251, in prose, comments and printed labels.
  No computed value moved.

No catalog, price or quote release was cut and economicspace repinned nothing:
its Stage 1 to 3 inputs stand at their earlier pins until it does.

Still open, not applied:

- rc-134: upstream now says the flat 0.15 is lunar-return class and optimistic
  for faster returns; the entry-speed scaling is not applied.
- rc-185, rc-254: move delivery chains `tests/test_delivery.py` pins for
  economicspace.
- rc-027: what the row covers is undecided.
- rc-202: $12.2M is the geometric centre of the $10-15M band, so the premise
  does not hold as written.
- rc-261, rc-263, rc-279: move cargo floats, so need a calc release; rc-263 also
  needs an eligibility decision.
- The other 27 economicspace method candidates are unchanged.

## R357 - Candidates applied upstream (2026-11-05)

10 candidates applied and moved to `revision_candidates_closed.csv`; 25 stay
`open`. Each row's `checked_against` is the merge commit below.

- **spacecost 19e1a31** (PR #41, 0.16.0, data contract 1.25.0, not tagged):
  rc-185, rc-254. economicspace does not pin this release, so neither moves a
  pipeline number until a tag and a repin.
- **economicspace 2c3dfb4** (PR #192, master 1.62.0, calc 1.35.0): rc-247,
  rc-249, rc-250, rc-255, rc-262, rc-264, rc-278, rc-286. No default number
  moves; each changes a non-default path.

## R358 - Candidates merged upstream (2026-11-05)

2 candidates applied and moved to `revision_candidates_closed.csv`; 23 stay
`open`. `checked_against` on the rows below is the merge commit named here.

- **spacevalue e8ac659** (PR #8, 0.4.0, data contract 1.19.0, not tagged): rc-261,
  rc-263 applied. economicspace pins spacevalue v0.2.0, and rc-261 reaches no
  installed table until a `prices-*` release and a repin.
- **economicspace 4d6525f** (PRs #193 to #196, master 1.66.0, calc 1.39.0): a flag
  that is off by default for each of rc-091, rc-239, rc-241, rc-244, rc-245,
  rc-246, rc-248, rc-252, rc-253, rc-265, rc-266, rc-280, rc-281, rc-282, rc-284,
  rc-285, rc-287, rc-288, rc-289. All 19 stay `open`: the default path each row
  describes has not moved, and `verify.py check --tag pre-gates` matches 151/151
  columns on all four cells. Each flag's measured effect is in upstream
  `versions.md`, releases v1.63.0 to v1.66.0.
- **rc-246**: `carry_ep_home` models one shared stage. On 60 sampled rows, 53
  evaluable, 31 stop closing. The candidate's separate return unit is not built.
- **rc-252**: `price_engineered_hold` takes the candidate's constrained-pricing
  option. R322's six recorded exported-hold sale values replay exactly. The
  market-shaped hold is not built.
- **spacecost 0.16.0** is now tagged `v0.16.0`, which supersedes R357's "not
  tagged". economicspace still pins spacecost v0.14.0.

## R359 - Flag replays and all flags together (2026-11-05)

No candidate changes status; 23 stay `open` and no row is re-stamped, because
neither PR below is merged and every flag named here is off by default.

- **spacevalue PR #9** (0.5.0, branch `rc-round-3`, not merged, data contract
  unchanged): rc-279's spacevalue half, `sold_as_is`, a table a consumer evaluates
  beside the original. Cargo's golden replay holds. The economicspace search of the
  two routes is not built: it needs this release pinned, and so a `prices-*` release
  at that contract.
- **economicspace PR #197** (master 1.67.0, calc 1.40.0, branch `rc-round-7`):
  `verify.py` matches 151/151 columns on all four cells.
- **rc-281**: economicspace_rtg_payload_search_record_2026, all 23 cases replayed
  from the record's inputs with `refit_rtg_ceiling` on, land on the record's bounded
  cost over revenue to three decimals. The refit now reaches the floor stay first, so
  three dig-limited cases refused at 4d6525f fly at the ceiling: 12,381.4 kg at
  60,000 W against `60000 x 0.25 yr / 10620 Wh/kg`.
- **rc-245**: economicspace_programme_cumulative_resource_budget_record_2026, 9 cases
  match the record's N and load with the flag off. On, a dropped rung is also tried
  at the load that fits it: the 1,000 kg body goes from the partial fix's N = 1 at
  1,000 kg, ratio 16,623.654, to N = 2 at 500 kg, ratio 16,233.300, and fixed N = 5
  flies 200 kg a load. Of 61 real bodies in the catalog's smallest 2%, 5 over-mine with the flag
  off, and no smaller load wins on any of them.
- **All flags**: 18 of the 19 together, without `carry_ep_home`: 136 of 136 rows stay
  evaluable, cost per kg 0.845x to 1.824x, median 1.573x; never-worse has 0 worse rows
  at four pairings; on the 60-row stride the pre-filter gives the same frame on and
  off. All 19: 22 of 53 rows stay, the 31 lost as with `carry_ep_home` alone.
- **rc-248** stays partial: re-solving freed capacity needs two loads in one
  programme. **rc-246**'s separate return unit stays unbuilt.
- **spacevalue 0.4.0** is tagged `v0.4.0`, which supersedes R358's "is not". No
  repin or `prices-*` release was made.

Extracted: `extracted_data/r359_flag_replays_and_interaction.csv`.

## R360 - R359's two PRs merged (2026-11-05)

No candidate changes status; 23 stay `open`.

- **spacevalue a13e378** (PR #9, 0.5.0, data contract unchanged, not tagged): rc-279
  re-stamped. It still needs a `prices-*` release and a repin.
- **economicspace c21a5e9** (PR #197, master 1.67.0, calc 1.40.0): rc-245 and rc-281
  re-stamped. Both flags stay off by default, so both rows stay open.

## R385 — Silver static fallback after the May fixing

The current `spacevalue/catalog.py` silver entry at `spacevalue@a13e378efece102d3724ada18d3810a62f29432f` carries `ref_price_usd_per_kg = 2,436.5` and states that this equals the LBMA silver fixing of $75.78/troy oz on 2026-05-29. The registered LBMA series extraction records $2,436.5/kg on that date and $2,110.2/kg on 2026-09-22, a 13.4% decline from the May fallback. Source: `lbma_precious_metals_fixings`.

Verdict: the static offline/API-down fallback may materially lag the registered benchmark series; review whether to refresh its value and date. The September fixing is evidence of drift, not a November fixing, and the catalog has a separate live COMEX futures path. `rc-302` asks to verify the latest LBMA fixing before updating the fallback, while preserving quote basis and date. Extracted: `extracted_data/r385_silver_static_fallback_staleness.csv`.

## R386 — Nickel fallback after the October Pink Sheet

The current `spacevalue/catalog.py` nickel entry at `spacevalue@a13e378efece102d3724ada18d3810a62f29432f` sets `ref_price_usd_per_kg = 18.806` and identifies the World Bank Pink Sheet May 2026 monthly average. The World Bank CMO-Pink-Sheet November 2026 edition (published November 3), p.2, Nickel row, reports $18,806/mt in May, $16,751/mt in August, $16,324/mt in September, and $15,436/mt in October. The October average is $15.436/kg, 17.9% below the May fallback. Source: `worldbank_cmo_pink_sheet`.

Verdict: the static nickel fallback for offline/API-down builds is stale against the same World Bank monthly series; review refreshing the value and date to the October 2026 average, or explain why the fallback remains intentionally fixed at May. Keep the separate live Metals.Dev path distinct. Extracted: `extracted_data/r386_nickel_reference_refresh.csv`.

## R387 — Platinum fallback after the October Pink Sheet

The current `spacevalue/catalog.py` platinum entry at `spacevalue@a13e378efece102d3724ada18d3810a62f29432f` stores $61,472.2/kg, equivalent to the LBMA $1,912/troy oz fixing on 2026-05-29. The World Bank May 2026 monthly average was $1,998/troy oz, within 4.5% of that point; the November 2026 Pink Sheet (published November 3), p.2, Platinum row, reports an October 2026 monthly average of $1,621/troy oz ($52,116.4/kg). October is 15.2% below the May 29 point, and the World Bank monthly series fell 18.9% from May to October. Sources: `lbma_precious_metals_fixings`; `worldbank_cmo_pink_sheet`.

Verdict: review whether to refresh the static offline/API-down fallback and its date. October’s monthly average is not a November daily LBMA fixing, and the catalog separately carries a live NYMEX quote path; verify the latest benchmark and preserve the quote basis before changing the fallback. `rc-304` records that review. Extracted: `extracted_data/r387_platinum_reference_refresh.csv`.

## R388 — LME cobalt cash benchmark check (2026-11-08)

The LME Official Prices page describes its daily prices as global references for physically delivered metals, determined from the final bid and offer in the second Ring session. Its 2026-11-06 table reports cobalt cash bid $32,595/mt and ask $33,095/mt. Their $32,845/mt midpoint is $32.845/kg, about 0.47% below spacevalue's $33.00/kg cobalt fallback. The fallback note derives that value from the USGS 2025 U.S. cathode average; this annual U.S. cathode price and a dated LME physical cash quote have different periods and bases. The check shows no material divergence and does not support a new revision candidate. Extracted: `extracted_data/r388_lme_cobalt_cash_reference.csv`.

## R389 — Umicore daily precious-metal indications and dated fallbacks

Umicore Precious Metals Management's daily pages label these as 10am prices in USD/troy oz and caution that the displayed values are indicative only. On 2026-11-06 it reported gold $4,052.60, palladium $1,039, rhodium $9,200, iridium $10,050 and ruthenium $1,950. Compared with spacevalue's dated static references, Umicore's gold quote ($4,052.60/oz) is 10.45% below the fallback ($4,525.75/oz, LBMA 2026-05-29); its palladium quote ($1,039/oz) is 23.83% below the fallback ($1,364/oz, LBMA 2026-05-29); its iridium quote is 25.63% above the fallback ($8,000/oz, JM Q1 2026); and its ruthenium quote is 11.43% above the fallback ($1,750/oz, JM Q1 2026). Rhodium's quote is 7.54% below its fallback equivalent (~$9,950/oz, May 2026), below the review threshold. These publisher/date differences are screening signals; no fallback values are changed.

Verdict: open `rc-305` (gold), `rc-306` (palladium), `rc-307` (iridium) and `rc-308` (ruthenium) to verify the latest agreed benchmarks before any static fallback refresh. Extracted: `extracted_data/r389_umicore_pgm_price_check.csv`.

## R395 — Umicore platinum indication and open fallback review (2026-11-08)

Umicore PMM’s platinum page reports an “Umicore 10am Price” of $1,540/troy oz for 6 November 2026 and describes displayed prices as indications only. Spacevalue’s platinum fallback at spacevalue@a13e378efece102d3724ada18d3810a62f29432f is $61,472.2/kg, equivalent to $1,912/troy oz, dated to the 29 May LBMA fixing. The Umicore indication is 19.46% lower; normalized to mass it is $49,512.15/kg. This is a dated cross-publisher signal, not a replacement LBMA fixing.

Update existing open `rc-304` to include the new indication and request a latest LBMA point check plus a publisher/method basis review. The fallback and live NYMEX path remain unchanged. Extracted: `extracted_data/r395_platinum_umicore_indication.csv`.

## R396 — Umicore silver indication and open fallback review (2026-11-08)

Umicore PMM’s silver page reports an “Umicore 10am Price” of $52.10/troy oz for 6 November 2026 and says displayed prices are indications only. Spacevalue’s silver fallback at spacevalue@a13e378efece102d3724ada18d3810a62f29432f is $2,436.5/kg, equivalent to $75.78/troy oz, dated to the 29 May LBMA fixing. The Umicore indication is 31.25% lower; normalized to mass it is $1,675.05/kg. This is a dated cross-publisher signal, not a replacement LBMA fixing.

Update existing open `rc-302` with the new indication and retain the request to verify the latest official LBMA fixing and reconcile the fallback’s date and publisher basis. The fallback and live COMEX-futures path remain unchanged. Extracted: `extracted_data/r396_silver_umicore_indication.csv`.

## R397 — World Bank October copper average and static fallback (2026-11-08)

The World Bank November 2026 Pink Sheet, p. 2, Copper row, lists the October monthly average as “$14,508/mt”; p. 3 identifies the series as LME standard-grade-A cathodes and wire-bar shapes, physical settlement. The same-source September 2026 Pink Sheet p. 2 lists May 2026 at $13,543/mt (r70 extracted-data table). Spacevalue’s copper entry at spacevalue@a13e378efece102d3724ada18d3810a62f29432f is $13.543/kg, and its note identifies the World Bank May 2026 monthly average. The October monthly average is 7.12% higher.

Open `rc-313` to review the offline fallback date/value against the newer monthly benchmark and retain the separate live COMEX-futures path. No upstream value is changed. Extracted: `extracted_data/r397_copper_worldbank_october_price_refresh.csv`.

## R414 — SteelBenchmarker iron price basis check (2026-11-09)

SteelBenchmarker’s Price History report dated 2026-10-28, p. 2, lists U.S. East of Mississippi “#1 Heavy melting scrap” at “$374 [380]” under its metric-tonne (gross-ton equivalent in brackets) heading; p. 16 specifies the grade as demolition scrap at least 1/4 inch thick and no larger than 60 x 24 inches. The upstream spacevalue iron fallback at spacevalue@a13e378efece102d3724ada18d3810a62f29432f is $0.319/kg ($319/metric tonne), based on the 2025 USGS national annual average, while its reference date is 2026-05-29. The SteelBenchmarker point is 17.24% higher, but it is regional and dated versus a national annual average, so this is a freshness and basis review signal only.

Open `rc-324` to reconcile the current benchmark, geographic coverage, period and tonne basis before any fallback change. The static reference and live-price behavior remain unchanged. Extracted: `extracted_data/r414_steelbenchmarker_iron_price.csv`.

## R415 — SMM tungsten APT benchmark and dated fallback (2026-11-09)

SMM’s tungsten price page lists “CIF Rotterdam 88.5% APT” at $2,500–3,100/mtu, midpoint $2,800/mtu, dated 2026-11-05. One mtu of WO3 contains about 7.93 kg tungsten, making the midpoint about $353/kg of contained W before conversion costs, payables, or product-form adjustments. USGS MCS 2026, Tungsten chapter, reports Rotterdam APT increased from $331 to $675/mtu during 2025. Spacevalue’s tungsten fallback at spacevalue@a13e378efece102d3724ada18d3810a62f29432f is $45/kg and its note identifies the start-of-2025 $331/mtu APT level; the fallback date is 2025-01-31. The current SMM contained-W equivalent is about 7.85 times the fallback, but this is a dated cross-benchmark signal, not a direct refined-metal quote.

Open `rc-325` to reconcile the fallback’s date and APT-to-element basis against current market assessments before any change. No upstream value is changed. SMM’s page prohibits copying or reproducing its content without written consent; it is not hosted. Extracted: `extracted_data/r415_smm_tungsten_apt_price.csv`.

## R440 — November U.S. HMS negotiation signal (2026-11-09)

Steel Market Update’s November 6 report says U.S. mills were seeking
increases of $20–$30 per gross ton; it says the $30/gt increase mainly
applied to obsolete grades including #1 HMS (paragraph 1). A Chicago source
reported +$30/gt on shredded scrap and +$20/gt on busheling (paragraph 2).
These are reported negotiation indications, not an exact settled #1 HMS
benchmark or a replacement for the SteelBenchmarker East-of-Mississippi
assessment. The existing spacevalue iron fallback is $0.319/kg, based on the
2025 annual U.S. No.1 HMS composite. This newer report strengthens rc-324’s
freshness review but does not establish a comparable value or show the annual
fallback is wrong. Extracted:
extracted_data/r440_smu_november_hms_negotiation_signal.csv.

## R441 — DLA tungsten stockpile contract discloses no unit price (2026-11-09)

`elmet_dla_tungsten_offtake_agreement_2026` — the SEC-filed DLA–Elmet agreement covers tungsten ores and concentrates and sodium tungstate. It sets a $150 million guaranteed minimum and a $2 billion IDIQ ceiling, but says material unit prices will be determined when delivery orders are issued; the sample CLIN tables list 1 kg at “TBD” (printed pp. 3, 5). The contract therefore confirms a procurement channel and future demand, but supplies no current tungsten USD/kg observation. It cannot resolve the $45/kg static tungsten fallback or replace the dated APT comparison in rc-325. Extracted: `extracted_data/r441_elmet_dla_tungsten_unit_price_status.csv`.

## R452 — Johnson Matthey-attributed iridium quarter-end price (2026-11-09)

`podium_2026_q3_jm_iridium_price` — Podium Minerals’ September 2026 Quarterly Activities Report, published 2026-10-14, reports that iridium rose 12% and “closing at its quarterly high” of US$8,150/oz (p. 6); the report attributes the price data to Johnson Matthey. This is about US$262,028.58/kg, 1.875% above the $8,000/oz Johnson Matthey Q1 2026 high used for the spacevalue fallback in rc-307. It provides a dated quarterly benchmark comparison, not a November spot quote, and does not establish that the static fallback should use the quarter-end value. The candidate remains open for benchmark-date and basis review. Extracted: `extracted_data/r452_podium_jm_iridium_quarterly_price.csv`.

## R457 - Correct spacevalue catalog target paths (2026-11-09)

`spacevalue_catalog_target_path_2026` — the cited `spacevalue@a13e378efece102d3724ada18d3810a62f29432f` commit is also fetched `origin/main`. Its tree contains `spacevalue/catalog.py`; it does not contain a repository-root `catalog.py`. Candidate records `rc-324` and `rc-325` had `target_file=catalog.py`, which caused `validate.py --upstream` to report `upstream-target-file-missing` for both rows. Their target is corrected to `spacevalue/catalog.py`; the price evidence and open status are unchanged. Extracted: `extracted_data/r457_spacevalue_catalog_target_path.csv`.

## R572 - Candidates applied upstream, after R554-R571 (2026-11-10)

R562-R565 closed 65 candidates applied through the 2026-11-10 upstream PRs.
This block records the rest of what those PRs did.

- **AsteroidCatalog 800a4ca** (PR #32, 0.13.1): applied as comments, CITATIONS
  and README text: rc-343, rc-344, rc-345, rc-367, rc-368, rc-369, rc-418.
  Re-stamped, still `open`, values kept and annotated: rc-334, rc-346, rc-348,
  rc-350, rc-351, rc-352, rc-353, rc-380, rc-384, rc-419.
- **spacecost aaed272** (PR #43, 0.17.0, data contract 1.26.0): rc-336, rc-339,
  rc-340, rc-341 applied as the dated note updates they asked for. Re-stamped,
  still `open`, each note naming its comparator: rc-202, rc-294, rc-298,
  rc-299, rc-300, rc-310, rc-314 to rc-323, rc-326 to rc-329, rc-333, rc-335,
  rc-338, rc-347, rc-355, rc-379, rc-383, rc-409, rc-415, rc-416.
- **spacevalue f836611** (PR #11, 0.6.1): re-stamped, still `open`, values kept
  and annotated: rc-290, rc-381, rc-296; rc-279's economicspace search is not
  built.
- **economicspace 3ed7b36** (PR #202, calc 1.44.0, master 1.72.0): rc-337
  applied as `charge_faa_event_fee`, off by default: $0.25/lb capped at $30,000
  per FAA-licensed launch on a US, non-NASA vehicle and per Earth reentry
  (51 U.S.C. 50924, 2026 values). Default cells bit-identical; flag on, the
  cislunar sample's licensing line rises $30,000 on most rows and no ranking
  moves. rc-354 applied: v1.71.0 labels the delta-v-to-duration line a scenario
  prior. rc-239 re-stamped: `model_rig_calendar_cadence` covers it, and its
  stay-longer-than-rig-life case is unreachable while stays stay near 3.25 yr
  and rig life is 5 yr or more.

## R657 - Sixteen method flags become the economicspace default (2026-11-12)

- **economicspace c1a6333** (PR #203, calc 1.45.0, master 1.73.0): sixteen
  flags from calc 1.36.0 to 1.39.0 default to `True`. Setting them to `False`
  reproduces calc 1.44.0 bit for bit. Cost over revenue against the old
  defaults, median: `raw` 1.016x, `raw+search` 1.003x, `benef` 0.970x,
  `benef+search` 0.978x.
- **Applied**, each by its flag: rc-239 `model_rig_calendar_cadence`, rc-241
  `model_isru_feed_budget`, rc-245 `model_body_resource_budget`, rc-248
  `model_repeat_manifest`, rc-252 `price_engineered_hold`, rc-253
  `reclose_volume_capped_hold`, rc-265 `search_concentration_past_purity`,
  rc-266 `offer_both_apsides`, rc-280 `model_raw_excavation_power`, rc-281
  `refit_rtg_ceiling`, rc-282 `relax_oscillating_sizing`, rc-284
  `model_return_coast_boiloff`, rc-287 `model_market_wave_clock`, rc-289
  `gate_surface_escape`.
- **Still `open`, re-stamped**: rc-285 (`model_cargo_volume` is on; the volume
  is unpacked and the initial cap uses body density) and rc-288
  (`model_launch_liquid_volume` is on; tanks, ullage and stowed hardware are
  outside the check).
- **Still `open`, flag still off**: rc-091 `model_rated_array_cost`, rc-244
  `size_ep_on_flown_load`, rc-246 `carry_ep_home`.

## R670 - Citation candidates applied upstream as scenario labels (2026-11-12)

- **spacecost a401930** (PR #44, 0.17.1, data contract 1.26.1): the row's note
  now labels the value a scenario where no like-for-like source exists and
  names the comparator; no value moved. Applied: rc-451, rc-457, rc-458,
  rc-474, rc-475, rc-476, rc-477, rc-478, rc-479, rc-485, rc-486, rc-487,
  rc-488, rc-489, rc-490, rc-492, rc-493, rc-494, rc-495, rc-497, rc-499,
  rc-500, rc-501, rc-502, rc-503, rc-504, rc-505, rc-506, rc-514, rc-515,
  rc-516, rc-517.
- **spacevalue 74064e8** (PR #12, 0.6.2, data contract 1.20.0 unchanged): the
  code comment now labels the value a scenario and names the comparator;
  catalog.py parses to an identical AST. Applied: rc-424, rc-425, rc-426,
  rc-427, rc-428, rc-429, rc-430, rc-431, rc-432, rc-434, rc-437, rc-438,
  rc-439, rc-440, rc-441, rc-442, rc-443, rc-447, rc-450, rc-452, rc-453,
  rc-454, rc-472, rc-473, rc-482, rc-483, rc-507, rc-508, rc-509, rc-510,
  rc-511, rc-512, rc-513.
- **AsteroidCatalog a2c527c** (PR #33, 0.13.2, data contract 1.11.0 unchanged):
  the code comment now defines the quantity, labels the value a scenario and
  names the comparator; no output changed. Applied: rc-444, rc-445, rc-446,
  rc-448, rc-449, rc-460, rc-461, rc-462, rc-464, rc-466, rc-467, rc-468,
  rc-469, rc-470, rc-471, rc-480, rc-496.
- No candidate found a like-for-like source; each stays a scenario upstream.
  rc-455 and rc-456 (spacevalue source label), rc-433, rc-484, rc-481 and
  rc-386 stay `open`.

## R671 - economicspace citation candidates applied as scenario labels (2026-11-12)

economicspace 46e0315 (PR #204, master 1.74.0, comments only). Ignoring docstrings, modules/calc.py and
campaign/worked_calculation.py parse to the same ASTs as master 1.73.0.

- rc-423: the return-structure comment and MODEL.md now give Orbital's Cygnus
  PCM figures (1,677 kg dry for 2,000 kg payload; 1,995 kg for 2,700 kg) in
  place of the unsourced ~1,500 kg and 0.40; 0.15 stays an engineering
  estimate.
- rc-463: the TAU_CRUISE_FIT_YR_PER_M_S comment names its spacecost delta-v
  cases and calls the fit a scenario prior; the 0.5-yr floor is a separate
  judgement.
- rc-465: the surplus_price_fraction comment calls 0.5 a scenario dial with no
  price-response evidence.
- rc-491: the max_mining_fraction comment calls 1.0 a no-depletion ceiling, not
  a recoverable-reserve claim (USGS OFR 2017-1041).
- rc-518: the nre_recurring_overlap_fraction comments make the cost-regression
  rationale conditional and call 0.30 a scenario.
- rc-519: the aerocapture_dv_savings_m_s comment calls 4,000 m/s a generic
  fallback scenario with no trajectory behind it.

## R683 — Chromium annual production ceiling

- **Source:** `usgs_mcs2026_chromium_chapter`. The “World Mine Production and Reserves” table gives a world total of “51,000” thousand metric tons for 2025e (printed p. 66); footnote 12 states mine production is reported in gross weight.
- **Upstream cell:** Spacevalue `ANNUAL_WORLD_PRODUCTION_KG["chromium"]` is 4.7e10 kg (~47 Mt shipping-grade chromite ore), under a block comment identifying MCS 2025 world production for 2024.
- **Verdict:** The current MCS 2026 comparator is 5.1e10 kg gross-weight chromite ore, 8.5% above the stored figure. Open `rc-541` for review; no upstream edit made.
- **Extracted data:** `extracted_data/r683_chromium_annual_production.csv`.

## R684 — Germanium annual production ceiling

- **Sources:** `world_mining_data_2026_germanium` reports a 2024 table total of 150 metric tons (printed p. 121), including 140 t for China alone; its production definition and estimate/source codes are on p. 13. `usgs_mineral_commodity_summaries_2026` says “global production data were limited” and estimates “were difficult to verify” (Germanium chapter, printed p. 96); it gives no world total.
- **Upstream cell:** Spacevalue `ANNUAL_WORLD_PRODUCTION_KG["germanium"]` is 1.4e5 kg/year (~140 t refinery), under a block comment attributing the grouped rows to USGS MCS 2025 world production for 2024. The MCS 2025 Germanium extraction records no world production total (existing `extracted_data/r83_mcs2025_world_production_key_numbers.csv`, p. 84).
- **Verdict:** The WMD 2026 150 t total is a current comparator, but WMD’s estimates and refinery boundary require review before numerical substitution. Open `rc-542` for provenance, year, scope, and the 10 t difference; no upstream edit made.
- **Extracted data:** `extracted_data/r684_germanium_world_production.csv`.

## R722 — Unquoted schreibersite and troilite Earth-sale rows

- **spacevalue_schreibersite_troilite_reference_prices_current_2026** (Spacevalue main `5f84fbf36709e3c2b09356a65cb34c9890ff8904`, `catalog.py` lines 1888–1913): `troilite` (FeS) stores no `ref_price_usd_per_kg` or `ref_price_date` and yields Fe 0.635/S 0.365; `schreibersite` stores neither price nor date and yields Fe 0.555/Ni 0.291/P 0.154.
- **economicspace_schreibersite_troilite_zero_quote_verification_current_2026** (economicspace main `e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7`, `verification_sheet.py` lines 1418–1430): the sheet marks I29 (schreibersite) and I44 (troilite) NEED BACKING and displays $0/kg because “prices a missing terrestrial price as zero.”
- **usgs_mcs2026_sulfur_chapter** (Sulfur chapter PDF p. 1): USGS reports the 2025 average unit value of elemental sulfur as $180 per metric ton. This is a processed elemental-sulfur price, not a direct troilite or schreibersite quote.
- **Verdict:** `rc-589` records the missing Earth-sale product and price basis for the two null entries, including whether any constituent netback has an explicit recovery and cost boundary. The elemental-sulfur comparator does not support a numeric replacement.
- **Extracted:** `extracted_data/r722_schreibersite_troilite_earth_price_boundary.csv`.

## R723 - Pentlandite terrestrial sale-price basis

- **spacevalue_pentlandite_reference_price_code_current_2026** (Spacevalue main 5f84fbf36709e3c2b09356a65cb34c9890ff8904, catalog.py lines 1994-1997): pentlandite (Fe,Ni)9S8 has ref_price_usd_per_kg=None and ref_price_date=None; the yield map is Fe 0.326, Ni 0.342 and S 0.332. The row note calls it "the terrestrial Ni ore mineral." The _new_mineral constructor at lines 1544-1563 preserves None as the price and date.
- **economicspace_unquoted_mineral_zero_price_rule_current_2026** (economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, campaign/verification_sheet.py lines 1418-1430): the phase worksheet path assigns 0.0 USD/kg when a mineral row has no terrestrial quote.
- **usgs_mcs2026_nickel_chapter** (USGS MCS 2026 Nickel chapter, p. 1): Eagle Mine produced 10,000 metric tons of nickel in concentrate in 2025 and exported it to smelters; the annual average LME nickel cash price was $15,000 per metric ton. These market-form and metal-price data do not directly price unprocessed pentlandite.
- **turnagain_2020_nickel_concentrate_terms** (NI 43-101 report, section 13.4 p. 83; section 19.3.2 p. 190): the report says "the only economically recoverable nickel is hosted in pentlandite" and that there are "no global benchmark treatment and refining charges" for nickel concentrates; terms are negotiated individually and privately. Its concentrate payability discussion is project-market context, not a transfer value for the modeled phase.
- **lifezone_2025_kabanga_nickel_concentrate_terms** (Kabanga Feasibility Study Technical Report Summary, section 16.5 p. 310): project-model concentrate payabilities use "confidential commercial terms" after customer proposals are normalized for payability, metal prices, and treatment/refining charges. No numeric pentlandite price follows from those terms.
- **rc-590**: open; these sources establish no product- and grade-matched price or concentrate netback for asteroid pentlandite. No numeric replacement inferred. Extracted: extracted_data/r723_pentlandite_nickel_concentrate_boundary.csv.

## R724 - Pyrrhotite terrestrial sale-price route

- **spacevalue_pyrrhotite_reference_price_code_current_2026** (Spacevalue main 5f84fbf36709e3c2b09356a65cb34c9890ff8904, catalog.py lines 1989-1994): pyrrhotite (Fe7S8) has ref_price_usd_per_kg=None and ref_price_date=None; the yield map is Fe 0.604 and S 0.396. The row describes a sulfide found in CI, CM and Tagish Lake meteorites but gives no terrestrial sale product or price basis.
- **economicspace_unquoted_mineral_zero_price_rule_current_2026** (economicspace main e1fee40f41c6778b5e4f8de91acf28ef4c17e6c7, campaign/verification_sheet.py lines 1418-1430): the phase worksheet path assigns 0.0 USD/kg when a mineral row has no terrestrial quote.
- **turnagain_2020_nickel_concentrate_terms** (NI 43-101 report, section 13.4 p.84; section 13.5 p.85): for the Turnagain deposit, the report says pyrrhotite recovery is "not economic" and describes its rejection as necessary to produce a saleable nickel concentrate. This is deposit-specific process evidence, not a price for raw asteroid pyrrhotite or a separated Fe/S product.
- **rc-591**: open; no matched terrestrial pyrrhotite product price or supported netback is established. Distinct from rc-380, rc-438, rc-589 and rc-590. No numeric replacement inferred. Extracted: extracted_data/r724_pyrrhotite_earth_sale_boundary.csv.

## R735 — Earth-surface water reference-price basis (2026-11-14)

- spacevalue_water_reference_price_code_current_2026: spacevalue catalog.py lines 332-336 sets _EARTH_SURFACE_WATER_USD_PER_KG to $0.001/kg and states a $0.0005-0.002/kg municipal/industrial range without naming a price source.
- mud_omaha_2026_large_volume_industrial_water_schedule: Schedule W-3 p.1 lists “Over 5,000 CCF (per 100 cubic feet) $1.9657” and defines 1 CCF as 748 gallons. At the published marginal rate, 1.9657 / (748 × 3.785411784) = $0.000694/kg; the schedule also sets a $11,456 monthly minimum plus service charge (p.1) and a 2% in-city addition (p.2). This is one industrial utility tariff, not an asteroid-water netback or a national rate range.
- The tariff does not establish an Earth-return sale price; rc-602 records the missing sale-point basis and no numeric replacement. Extracted: extracted_data/r735_mud_water_tariff_comparator.csv.

## R753 — E-type accessory sulfide Earth-sale basis

- **spacevalue_eh_sulfide_reference_price_code_current_2026** (Spacevalue main `5f84fbf36709e3c2b09356a65cb34c9890ff8904`, `catalog.py` lines 1999–2013): `niningerite`, `oldhamite`, and `daubreelite` pass `None` as the direct mineral price. Their listed yields are Fe 0.243/S 0.465; S 0.444; and Cr 0.361/Fe 0.194/S 0.445, respectively. The shared constructor defines `None` as no market price of the mineral itself, only its yields.
- **spacevalue_mineral_yield_value_route_code_current_2026** (`cargo.py` lines 157–199): `_mineral_implied_value` multiplies each listed yield by the corresponding element price and sums the results. Its docstring says the calculation has no payable fraction, treatment charge, or refining charge.
- **asteroidcatalog_eh_sulfide_split_code_current_2026** (AsteroidCatalog 0.13.2, `mineralogy.py`): the Xe row assigns 8 wt% accessory sulfide and splits it into 5 wt% troilite, 2 wt% niningerite, 0.7 wt% oldhamite, and 0.3 wt% daubreelite. The split's abundance basis remains under rc-537.
- **Upstream cells:** Spacevalue `MINERAL_REFERENCE` direct price/date fields for the three phases; the Earth-sale yield-value route. The current code does not document a matched mineral product price or netback for these phases.
- **Verdict:** Open rc-621 to review the saleable product, yield/recovery, and netback basis or label the constituent-value route as a scenario. This does not re-evaluate Xe abundance in rc-537. No numeric replacement inferred.
- **Extracted data:** `extracted_data/r753_eh_sulfide_earth_sale_basis.csv`.

## R794 — Osmium production citation metadata (2026-11-16)

- ipa_sfa_2026_osmium_pgm_factsheet, PDF p. 10: “Annual global production of osmium is likely to therefore have been limited to about 500kg-550kg/annum over 2024 and 2025.”
- spacevalue_osmium_annual_production_code_current_2026: at spacevalue@5f84fbf36709e3c2b09356a65cb34c9890ff8904, spacevalue/catalog.py line 934 sets ANNUAL_WORLD_PRODUCTION_KG["osmium"] to 5.0e2 kg/yr and gives “~500-550 kg/yr over 2024-25 (IPA/SFA factsheet, 2026).” CITATIONS.md at that commit has no IPA/SFA factsheet reference for this production source.
- Verdict: the source supports the stored 500 kg/yr as the lower end of its estimate. The code gives an abbreviated citation while the package bibliography omits the source. rc-664 requests citation metadata only; no value change is proposed. Extracted: extracted_data/r794_osmium_source_bibliography_gap.csv; source quote: extracted_data/r182_osmium_production_price_key_numbers.csv.

## R801 — Johnson Matthey PGM base-price quote traceability

- **johnson_matthey_base_prices_faq_2026** (Johnson Matthey PGM Management FAQ, questions on setting cadence, sponge form, and reuse): JM says Base Prices are set “4 times a day from Monday to Friday”; its FAQ gives the US scheduled setting as 09:30 Eastern Standard Time, allows interim adjustments, identifies sponge as the price form, and says Base Prices require express written consent for reproduction.
- **spacevalue_pgm_reference_prices_code_current_2026** (Spacevalue main 5f84fbf36709e3c2b09356a65cb34c9890ff8904, catalog.py lines 1680–1729; CITATIONS.md lines 38–42): platinum $1,562/oz, palladium $1,046/oz, rhodium $9,400/oz, iridium $10,100/oz, and ruthenium $1,900/oz, all dated 2026-11-10 and labeled New York. The citation list names JM base prices but supplies no exact daily quote-record locator or time.
- **Upstream cells:** Spacevalue MINERAL_REFERENCE ref_price_usd_per_kg, ref_price_date, and notes for Pt/Pd/Rh/Ir/Ru.
- **Verdict:** Open rc-672 to review the exact price record, quote time/time zone, product form, and reproduction permission. The date-only record cannot identify which scheduled US setting or interim adjustment the five figures represent. No numeric replacement inferred.
- **Extracted data:** extracted_data/r801_jm_base_price_quote_traceability.csv.

## R830 — Reconstructed 2026-09-29 metals closes versus current Yahoo history

- **spacevalue_metals_snapshots_2026** (`spacevalue/quotes/metals-2026-10-07.csv`): five rows label `source=yfinance`, `close_date=2026-09-29`, and `recorded_date=2026-10-07`; the `note` says each close was recovered from Economicspace Stage 2 converted $/kg values. The snapshot SHA-256 is `62A1D20FF25B714D27908B48EFB3323D789CF6E3666201ACDB5A7702175BFE8B`.
- **economicspace_mineral_value_1_15_live_quote_rows_2026** (frozen lunar_surface Stage 2 export): gold, copper, palladium, platinum and silver carry `live_price_date=2026-09-29` and `live_price_source=yfinance:<ticker>`, with converted prices of $134,239.00586592773, $14.65633066298999, $38,982.7802137, $55,087.08995454154 and $1,969.5546807917196/kg, respectively. The rows do not retain raw closes.
- **yahoo_finance_futures_history_2026** (Historical Prices, each ticker’s 2026-09-29 row, Close column): current Yahoo history displays GC=F 4,179.70, HG=F 6.543, PA=F 1,201.60, PL=F 1,680.10 and SI=F 60.668. Each differs from its matching reconstructed snapshot close. The current pages do not preserve the original dated response or its contract/roll mapping.
- **economicspace_verification_sheet_live_quote_citation_check_2026** (`campaign/verification_sheet.py` lines 5747–5759 and 6117–6119): the planted `live quote from yfinance:PL=F on 2026-09-29` example is classified as source-bearing; the check does not validate the numeric close against Yahoo history.
- **Upstream fields:** Spacevalue `spacevalue/quotes/metals-2026-10-07.csv` close, source, close_date and recorded_date; Economicspace frozen Stage 2 `live_price_usd_per_kg`, `live_price_date` and `live_price_source` rows.
- **Verdict:** Open rc-702 for the observed-close attribution and raw-close provenance. Current Yahoo historical rows conflict with all five reconstructed values, but the pages do not establish whether the difference reflects a changed continuous-futures history or a reconstruction error. No numeric replacement inferred.
- **Extracted data:** `extracted_data/r830_metals_snapshot_historical_close_conflicts.csv`.

## R896 — Spacevalue standalone-build citation metadata

- **spacevalue_single_destination_build_output_provenance_code_current_2026**: Spacevalue main `@80ec7549164fc1ed6c800ab0ef6205cde08ae9fd`. `cli.py` lines 6–11 document `build` as writing one destination table and `release` as writing every destination plus `manifest.json`; lines 110–113 route `build` directly to `build_mineral_value_catalog`. `catalog.py` lines 2831–2850 stamp `catalog_date`, `pipeline_version` and `delivery_destination`, then write the CSV. `CITATIONS.md` lines 153–154 says to cite the table tag (`prices-YYYY-MM-DD`), code tag (`vX.Y.Z`) and row data contract. In contrast, `release.py` lines 166–172 records `release_tag`, `package_version`, `source_commit` and `quote_snapshot` in its manifest.
- **Upstream fields:** Spacevalue standalone `build <destination>` CSV output and the package's release citation instructions.
- **Verdict:** Open rc-776 for release/package metadata in standalone build outputs. The full release path records these identifiers; the single-destination path does not. No table values are changed.
- **Extracted data:** `extracted_data/r896_spacevalue_single_build_output_provenance.csv`.

## R935 — Spacevalue world-production and water-price comments applied upstream (2026-11-18)

spacevalue 513c4f090a8680f414b77b150a0cfd2dee1b78ee (PR #16, package 0.7.3, data contract 1.21.0 unchanged). Comments in `catalog.py` and CITATIONS.md; `catalog.py` parses to the same AST as c377668.

- rc-523, rc-527: `usgs_mcs2026_silver_chapter` and `usgs_mcs2026_sulfur_chapter` pinned beside the silver and sulfur ceilings; sulfur's 83 Mt is placed against MCS 2025 (85 Mt) and MCS 2026 (83.9, 84.0 Mt).
- rc-524: iridium, rhodium and ruthenium labelled scenarios; `jm_pgm_market_report_2026` primary supply given as a different-series comparator.
- rc-529: `matos_etal_2021_jrc_elemental_phosphorus_energy` gives the 900-1,200 kt/yr range the 1 Mt scenario sits in.
- rc-602: `mud_omaha_2026_large_volume_industrial_water_schedule` as one comparator; computed here 1.9657 / (748 × 3.785411784) = $0.000694/kg.

Verdict: all five closed as applied. Extracted data: none new.

## R942 — Spacevalue reference-price source labels applied upstream (2026-11-18)

spacevalue dd497f2e06f9604512f98c1facbffe3a33bab321 (PR #17, package 0.8.0, data contract 1.21.0 to 1.22.0), merged with the owner's approval. `ref_price_source` is now set per reference row: the 20 rows with no reference price say they have no direct quote and are unpriced on the Earth route, any value being a gross contained-element proxy; the five bulk silicates' $0.05/kg is labelled an engineering placeholder; every other row keeps "USGS/LME/mineralogy reference". In the re-recorded `tests/data/prices-2026-10-07/` fixtures, compared column by column, only `ref_price_source` (25 rows per table) and `pipeline_version` differ.

- rc-455 (bulk silicates); rc-456 (Fe-Ni alloys); rc-589 (schreibersite, troilite); rc-590 (pentlandite); rc-591 (pyrrhotite); rc-593 (magnetite); rc-595 (chromite, ilmenite); rc-621 (niningerite, oldhamite, daubreelite); rc-622 (perovskite); rc-623 (sperrylite, laurite, awaruite, native PGM).

Verdict: all ten closed as applied. The label reaches economicspace only after a `prices-*` release on 0.8.0 and a Stage 2 repin. Extracted data: none new.

## R964 — Earth-surface water market ceiling (2026-11-19)

spacevalue_terrestrial_water_market_ceiling_code_main_2026: At Spacevalue main 69549f772a43d155dc27d5ae5f01f90a7e4ce996, catalog.py describes ANNUAL_WORLD_PRODUCTION_KG as terrestrial annual primary production (lines 953-958), then places water=1.0e15 kg/year under “Effectively unlimited on Earth” (lines 999-1000); _UNLIMITED_MARKET_KG is also 1.0e15 (line 1005). annual_market_kg() returns the terrestrial value for earth_surface and Earth-bound sales (lines 1178-1202), and cargo.py capacity_allowance_kg() uses that value as a quantity ceiling (lines 1027-1085).

economicspace_earth_surface_market_ceiling_path_code_main_2026: At Economicspace main b6c962c4f06dc5b625fee39044d8d1699ac564c9, modules/calc.py describes Earth-surface ceilings as terrestrial production of 1e12-1e15 kg/year and says none are expected to bind; its diagnostic says a run with no bound row reports the fleet ladder’s top, not a market-bounded optimum (lines 10478-10495). No water-specific market measure is named.

Upstream fields and values: Spacevalue ANNUAL_WORLD_PRODUCTION_KG["water"] is 1.0e15 kg/year; annual_market_kg("water", "earth_surface") returns that value, and cargo.capacity_allowance_kg applies the annual amount to a delivery-window quantity ceiling. Economicspace comments describe earth_surface ceilings as 1e12-1e15 kg/year but name no water-specific measure or value.

Verdict: open rc-824 to establish whether the water value is an unbounded sentinel or a finite market ceiling. If finite, identify the buyer, measured quantity, year and source; if a sentinel, keep the route explicitly scenario/unbounded and quantify finite-cap sensitivity. This is distinct from rc-602’s water price comparator and rc-823’s in-space utility factors. No numeric replacement inferred. Extracted: extracted_data/r964_earth_water_market_ceiling.csv.

## R998 — Spacevalue standalone-build citation metadata applied (2026-11-19)

`spacevalue_single_destination_build_output_provenance_code_current_2026`: Spacevalue 0.8.6 writes `<table>.manifest.json` beside a non-empty standalone build. Its fields name package version, data contract, catalog date, destination, quote snapshot or live quotes, source commit and CSV name, row count and SHA-256. The manifest sets `release_tag` to null and explains that a standalone build is not a published release; current `CITATIONS.md` tells users to cite the manifest (`rc-776`). No table values moved.

**Verdict:** **rc-776** applied and moved to the closed candidates file. Extracted: `extracted_data/r998_spacevalue_build_manifest_application.csv`.

## R999 — Spacevalue Johnson Matthey PGM quote citation recheck (2026-11-19)

- spacevalue_pgm_reference_prices_code_current_2026: Spacevalue main 21528385332d10ae81dfbcfe6e97ce6077bdc3d9 (0.8.6) retains the five Johnson Matthey New York PGM reference prices dated 2026-11-10; the rows and CITATIONS.md do not identify the exact quote record or setting time.
- johnson_matthey_base_prices_faq_2026: The FAQ describes four weekday settings, possible changes between settings, and express written consent for reuse. The citation does not establish which setting supplied the five values or permission to reproduce them.
- Verdict: Keep rc-672 open; no price replacement inferred.
- Extracted: extracted_data/r999_spacevalue_pgm_quote_locator_recheck.csv.

## R1008 — Molybdenum mine-production vintage (2026-11-22)

`spacevalue_molybdenum_annual_market_code_2026` stores 260,000,000 kg/yr and attributes the group to “USGS MCS 2025 world production for 2024.” `usgs_mineral_commodity_summaries_2025` gives the “World total (rounded)” at 260,000 metric tons for 2024e (Molybdenum, printed p. 123, PDF p. 127). `usgs_mineral_commodity_summaries_2026` gives 256,000 metric tons for revised 2024 and 260,000 for 2025e in the same row (printed p. 131, PDF p. 135). **rc-869** proposes citing the newer 2025e world mine-production proxy at the existing value, or using 256,000,000 kg/yr if 2024 is retained.

Extracted data in `extracted_data/r1008_molybdenum_mine_production_vintage.csv`.

## R1011 — Price release build-commit provenance (2026-11-22)

`spacevalue_installed_prices_release_manifests_2026` has an empty `source_commit` in the installed manifests for `prices-2026-11-20`, `prices-2026-11-12` and `prices-2026-10-07`. All eight CSVs per release match their manifest sizes and SHA-256 digests. The current data tag resolves to `2c3d2143d99afab9ffc6e9b9b29e23af3b6c2bda`. `spacevalue_published_prices_source_commit_code_2026` calls `git rev-parse HEAD` from the package directory and returns an empty string outside a checkout (release.py lines 65–73, 165–176). The publication workflow builds from an installed package and names `GITHUB_SHA` when creating the release tag. The current release passes `check_release` with the empty field. **rc-873** asks future published manifests to carry and verify the build revision in the asset itself.

Extracted data in `extracted_data/r1011_price_release_source_commit.csv`.

## R1018 — Rhenium metal pellet price basis and vintage (2026-11-22)

- `spacevalue_rhenium_reference_price_code_2026` sets the rhenium reference to USD 1,500/kg with reference date 2025-01-31 and describes it as a 2024 range from MCS 2025. All eight CSVs identified by `spacevalue_installed_prices_release_manifests_2026` for `prices-2026-11-20` match their release hashes and carry that reference. The Earth-surface CSV uses it as the sale-price input.
- `usgs_mineral_commodity_summaries_2025`, Rhenium p. 146, “Metal pellets, 99.99% pure,” gives USD 1,370/kg for 2024e. `usgs_mineral_commodity_summaries_2026`, Rhenium p. 156, “Metal, 99.99% pure,” gives revised 2024 USD 1,360/kg and 2025e USD 2,600/kg. `smm_2026_11_20_rhenium_pellets_exworks_china` lists USD 5,835.85/kg ex-VAT for pellets with minimum 99.99% Re, “Ex-works, China,” on 2026-11-20. **rc-881** asks for the precise annual price series and edition in the Spacevalue row, with the SMM market and date on its comparison.

Extracted data in `extracted_data/r1018_rhenium_pellet_price_basis.csv`.

## R1023 — Gallium and germanium reference-price series (2026-11-22)

- `spacevalue_gallium_germanium_price_code_2026` gives 500 USD/kg for gallium and 2500 USD/kg for germanium with reference date 2025-01-31. All eight installed tables identified by `spacevalue_installed_prices_release_manifests_2026` match their release hashes and carry those reference inputs. Earth-surface prices use them directly.
- `usgs_mineral_commodity_summaries_2025`, Gallium printed p. 74, gives “High-purity, refined” at 500 USD/kg for 2024e. Footnote 1 on p. 75 identifies the U.S. import grades as 99.999% and 99.99999%. `usgs_mineral_commodity_summaries_2026`, Gallium p. 82, gives 439 USD/kg for 2024 and 580 for 2025e. Footnote 2 on p. 83 defines the later series as the average customs value of gallium metal imports under HTS 8112.92.1000. **rc-887** gives the precise locator for the high-purity price and the basis of the newer series.
- `usgs_mineral_commodity_summaries_2025`, Germanium p. 80, gives the 2024e “Price, annual average” for metal as 2100 USD/kg. Page 81 gives separate January and September observations of 1550 and 2950 USD/kg. `usgs_mineral_commodity_summaries_2026`, Germanium p. 88, gives revised 2024 at 1991 USD/kg and 2025e at 4100 USD/kg. Footnote 4 on p. 89 defines the annual series as European prices for minimum 99.999% purity. **rc-888** records the annual figures and requests the observation year and basis in the Spacevalue row.

Extracted data in `extracted_data/r1023_gallium_germanium_price_series.csv`.

## R1026 — Chromium metal price and terrestrial market ceiling (2026-11-22)

- spacevalue_chromium_price_and_market_basis_code_2026 sets the chromium row to USD 11/kg with reference date 2025-01-31 and calls it “Aluminothermic chromium metal” (catalog.py lines 1449–1473, 1878–1880). spacevalue_installed_prices_release_manifests_2026 carries that price as the Earth-surface sale input. usgs_mineral_commodity_summaries_2025, Chromium p. 58, lists “Chromium metal (gross weight), dollars per pound” at USD 5.60/lb for 2024e (USD 12.35/kg). usgs_mineral_commodity_summaries_2026, Chromium p. 66, gives USD 5.30/lb for revised 2024 and USD 5.90/lb for 2025e (USD 11.68 and 13.01/kg). The annual row gives the metal mass basis. usgs_mis_chromium_december_2025, PDF p. 2, names “chromium metal (99% chromium)” at USD 5.70/lb and “high-carbon ferrochromium (minimum 62% chromium)” at USD 1.75/lb of contained chromium for December 2025. **rc-891** records the exact annual price series and the missing process-specific citation.
- spacevalue_chromium_price_and_market_basis_code_2026 sets terrestrial chromium to 47 billion kg/yr of “shipping-grade chromite ore” (catalog.py line 999). usgs_mineral_commodity_summaries_2026, p. 66, gives 51.0 Mt of “World total (rounded)” mine production for 2025e. Footnote 12 specifies gross ore weight. The installed Earth-surface Cr row carries the 47 billion kg/yr into the cargo market lookup. With one delivery and a one-year window, the pinned cargo functions return a 47 billion kg Cr allowance. **rc-892** records the ore-to-metal mass basis mismatch.

Extracted data in extracted_data/r1026_chromium_price_and_market_basis.csv.

## R1031 — Sulfur and molybdenum prices and ammonia market mass (2026-11-23)

- spacevalue_sulfur_molybdenum_ammonia_earth_basis_code_2026 and spacevalue_installed_prices_release_manifests_2026 give the Earth-surface sulfur price as USD 0.10/kg. usgs_mineral_commodity_summaries_2025, printed pp. 172–173, gives the annual “average unit value, free on board” mine or plant at USD 50 per metric ton for 2024e and Tampa contract observations of USD 69 to 116 per long ton. usgs_mineral_commodity_summaries_2026, printed pp. 182–183, gives revised 2024 at USD 46.42 per metric ton and 2025e at USD 180 per metric ton in the annual series. **rc-900** records the two series and their units.
- spacevalue_sulfur_molybdenum_ammonia_earth_basis_code_2026 and spacevalue_installed_prices_release_manifests_2026 give the Earth-surface molybdenum price as USD 44/kg. usgs_mineral_commodity_summaries_2025, printed pp. 122–123, gives USD 47/kg for 2024e. usgs_mineral_commodity_summaries_2026, printed pp. 130–131, gives revised 2024 USD 47.72/kg and 2025e USD 51/kg for U.S. molybdic oxide indicated as “57% molybdenum content.” usgs_mis_molybdenum_december_2025, PDF p. 1, reports December’s USD 51.578 “per kilogram” of molybdenum content. **rc-901** records the annual figures and the contained-metal basis.
- spacevalue_sulfur_molybdenum_ammonia_earth_basis_code_2026 and spacevalue_installed_prices_release_manifests_2026 give the Earth-surface NH3 row a cap of 150 billion kg/yr. For one delivery over one year, the pinned cargo functions use it directly as kg of NH3. usgs_mineral_commodity_summaries_2025, printed pp. 128–129, reports 150 Mt in “nitrogen content” for 2024e. usgs_mineral_commodity_summaries_2026, printed pp. 136–137, reports 156 and 160 Mt of nitrogen for revised 2024 and 2025e. nist_webbook_ammonia_molecular_weight and ciaaw_abridged_atomic_weight_nitrogen give weights 17.0305 and 14.007, so the original 150 Mt N corresponds to 182.38 Mt NH3. **rc-902** records the cargo and production mass mismatch.

Extracted data in extracted_data/r1031_sulfur_molybdenum_ammonia_earth_basis.csv.

## R1036 — Elemental phosphorus reference-price attribution (2026-11-23)

- spacevalue_phosphorus_price_source_main_2026 sets the phosphorus price to USD 3.00/kg and describes it as “Elemental (P4) trade price” without naming a series. All eight spacevalue_installed_prices_release_manifests_2026 destination tables for `prices-2026-11-20` match their hashes and give that reference the label “USGS/LME/mineralogy reference” and date 2025-01-31. The Earth-surface table uses USD 3.00/kg as the sale-price input.
- chengxing_2024_annual_yellow_phosphorus_market, annual report p. 10, reports “黄磷市场均价为 22,993 元/吨” for China's 2024 market and names Baiinfo as data source. federal_reserve_g5a_2024_cny_average gives 7.1957 CNY/USD for 2024, yielding USD 3.1954/kg. un_comtrade_wits_us_phosphorus_exports_2024, 2024 USA exports to World, HS 280470, gives USD 74,239.15 thousand and 14,671,600 kg, yielding USD 5.0601/kg for the broad phosphorus heading. **rc-909** records the market and date of the yellow-phosphorus comparator and the broader scope of the customs unit value.

Extracted data in `extracted_data/r1036_phosphorus_price_basis.csv`.

## R1040 — Terrestrial CO₂ price by grade and delivery terms (2026-11-23)

- spacevalue_carbon_dioxide_price_source_main_2026 sets USD 0.10/kg and describes “Industrial liquid CO2, ~$50-150/t” without a named series. All eight spacevalue_installed_prices_release_manifests_2026 destination tables for `prices-2026-11-20` match manifest hashes and carry the generic USGS/LME/mineralogy label and 2025-01-31 date. The Earth-surface table uses USD 0.10/kg as its sale price.
- st_johns_county_ifb_2918_co2_delivery_2026, PDF p. 33, gives USD 0.138/lb × 3,897,810 lb = USD 537,897.78 before tax. That works out to USD 0.30424/kg with supply and delivery. Exhibit A on PDF p. 26 specifies “Food Grade” with 99.5% CO₂, NSF Standard 60 and freight prepaid to county facilities. The figure and extended total confirm the decimal dollar amount despite the written cents wording in §4.1.1 on PDF p. 9.
- spglobal_2025_co2_commodity_market_demand, p. 8, estimates roughly USD 30–100 per ton for large-volume purchases and names EOR and metals fabrication. **rc-914** records the scope of the distinct bulk estimate and drinking-water delivery bid and asks for the Spacevalue row’s price provenance.

Extracted data in `extracted_data/r1040_co2_delivered_and_reference_price.csv`.

## R1044 — Titanium sponge and ammonia price vintages (2026-11-23)

- spacevalue_titanium_ammonia_price_vintage_code_2026 and spacevalue_installed_prices_release_manifests_2026 give USD 13/kg for titanium and USD 0.485/kg for ammonia in the installed Earth-surface table. All eight destination files match the prices-2026-11-20 manifest and carry both references with date 2025-01-31 and label “USGS/LME/mineralogy reference.”
- usgs_mineral_commodity_summaries_2025, printed pp. 186–187, gives USD 13/kg of titanium sponge for 2024e. usgs_mineral_commodity_summaries_2026, printed pp. 196–197, gives USD 13.30/kg for revised 2024 and USD 12/kg for 2025e. Footnote 4 in both editions specifies “Landed duty-paid value based on U.S. imports for consumption.” **rc-920** records the exact import series and revised annual values.
- usgs_mineral_commodity_summaries_2025, printed pp. 128–129, gives USD 440 per short ton for 2024e in the row “Price, average, free on board Gulf Coast.” usgs_mineral_commodity_summaries_2026, printed pp. 136–137, gives USD 440 for 2024 and USD 450 for 2025e. Footnote 3 identifies Green Markets. nist_hb133_2026_appendix_e_volume_conversion, Appendix E p. 249, gives 907.18474 kg per short ton. The converted values are USD 0.485017/kg and 0.496040/kg respectively. **rc-921** records the annual series and its units.

Extracted data in extracted_data/r1044_titanium_ammonia_price_vintages.csv.

## R1048 — Terrestrial carbon market ceiling (2026-11-23)

- spacevalue_terrestrial_carbon_market_ceiling_code_2026 lists carbon at 1.0e12 kg/year under “Effectively unlimited on Earth.” The spacevalue_installed_prices_release_manifests_2026 Earth-surface catalog, line 28, exports the same value in annual_market_kg for market_id=carbon and describes the material as “Amorphous / graphitic carbon.” The file matches its release manifest.
- usgs_mineral_commodity_summaries_2026, “Graphite (Natural),” printed pp. 92–93, gives 1,550,000 metric tonnes for 2024 and 1,800,000 metric tonnes for 2025e on the “World total (rounded)” mine production row. The installed ceiling is about 556 times 2025e natural graphite mine output.
- With a one-year window and zero surplus price, the pinned raw cargo sale function leaves 1.0e11 kg unsold from a synthetic offer of 1.1e12 kg at the installed ceiling. **rc-929** records the scenario ceiling and the scope of the available production comparator.

Extracted data in extracted_data/r1048_earth_carbon_market_ceiling.csv.

## R1056 — Terrestrial iron price, annual ceiling and alloy routing (2026-11-23)

- spacevalue_earth_iron_scrap_and_alloy_caps_2026 and the installed Earth-surface table price iron at USD 0.319/kg using “No. 1 heavy melting composite” and export 1.3e12 kg/year as the iron ceiling. usgs_mineral_commodity_summaries_2026, printed pp. 103–104, reports 1,300 million metric tonnes of 2025e world pig iron production, USD 319 per metric tonne for estimated 2025 U.S. delivered No. 1 heavy melting scrap, and 57 million metric tonnes of U.S. apparent iron and steel scrap consumption.
- bir_2026_global_recycled_steel_use, in the statistical release for its 17th edition, estimates about 630 million tonnes of recycled steel “used in global steelmaking” each year. worldsteel_2026_ferrous_scrap_trade, “Trade in ferrous scrap,” gives 93.7 million tonnes of world imports and 95.3 million tonnes of world exports in 2025. **rc-941** records the product and volume scope behind the iron price and ceiling.
- The installed nickel-iron row uses gross elemental valuations and its own 1.0e15 kg/year phase ceiling. A synthetic one-year 2.0e12 kg pure-iron offer leaves 7.0e11 kg unsold under the hard cap. An equal alloy offer leaves zero unsold while carrying 1.8e12 kg of modeled contained iron. **rc-942** records the sale-product and market-key distinction.

Extracted data in extracted_data/r1056_iron_market_basis_and_alloy_routing.csv.

## R1089 — Terrestrial meteoritic phosphate price basis (2026-11-24)

- spacevalue_terrestrial_phosphate_phase_price_code_2026 gives merrillite and chlorapatite direct Earth reference prices of USD 0.10/kg each. The pinned static export gives both the date 2025-01-31 and source “USGS/LME/mineralogy reference.” Economicspace requirements.txt line 28 pins the same Spacevalue v0.8.7 release.
- usgs_mineral_commodity_summaries_2025, Phosphate Rock, first page, defines marketable product as “beneficiated phosphate rock” suitable for phosphoric acid or elemental phosphorus and reports a 2024 estimated U.S. f.o.b. mine value of USD 100 per metric tonne. usgs_mineral_commodity_summaries_2026, same chapter and row, gives USD 96/t for 2024 and USD 100/t for 2025e.
- ibm_2017_yearbook_phosphate_rock_feed_specifications, p. 1-10, reproduces historical BIS feed requirements of 30 and 32 wt% minimum phosphate as P₂O₅ and 0.015 and 0.05 wt% maximum chloride for elemental phosphorus and phosphoric acid respectively. lewis_jones_2016_l_chondrite_phosphate_chemistry, accepted manuscript p. 16, reports “average Cl and F abundances of 5.2 wt% and 0.5 wt% respectively (Table 3)” in equilibrated L-chondrite apatite. The grain-average chlorine is 104 times the historical Type II whole-feed comparator. **rc-1001** records the proxy citation and the unresolved concentrate eligibility.
- With static Earth prices and the refinery flag false, the pinned phase function selects gross contained-phosphorus values of USD 0.606/kg for merrillite and USD 0.534/kg for chlorapatite. Both exceed the direct USD 0.10/kg proxy.

Extracted data in extracted_data/r1089_meteoritic_phosphate_rock_price_basis.csv.

## R1092 — Hibonite terrestrial sale and product grade (2026-11-24)

- spacevalue_asteroidcatalog_hibonite_price_and_sale_route_2026 prices hibonite “as rock, as spinel is.” spacevalue_installed_prices_release_manifests_2026, prices-2026-11-20 Earth-surface table, gives hibonite USD 0.05/kg, the generic “USGS/LME/mineralogy reference,” date 2025-01-31 and an empty elemental-yield map. The detailed cargo function lists hibonite separately. In the pinned 1,000 kg K and L feed fixtures at 100% recovery, the phase contributes USD 0.15 and USD 0.25 respectively.
- usgs_mineral_commodity_summaries_2026, Stone (Crushed), first page, reports USD 18.50/t as the 2025 estimated U.S. average unit value. Construction aggregate is 72% of domestic use. The modeled USD 50/t for hibonite is 2.70 times that generic stone figure.
- schnabel_etal_2011_calcium_hexaluminate_refractory_aggregate, printed p. 87, gives “about 90 % CA₆” for the synthetic aggregates and describes a “controlled sintering process” for Bonite. zhang_etal_2020_co_chondrite_hibonite_petrology, Fig. 3(e, f), shows a roughly 50 µm inclusion with hibonite laths, spinel, diopside and mesostasis in MIL 090010. **rc-1005** records the generic rock proxy and absent refractory-grade sale basis.

Extracted data in extracted_data/r1092_hibonite_commodity_and_refractory_basis.csv.

## R1100 — Earth plagioclase grade and market depth (2026-11-24)

- usgs_mineral_commodity_summaries_2026, printed pp. 78–79, reports USD 110 per metric ton for “Feldspar only, marketable production” in the 2025 U.S. statistics and a 2025 world total of 31.0 million metric tons of feldspar mine production. spacevalue_installed_prices_release_manifests_2026, Earth-surface plagioclase row, gives USD 0.10/kg and a 10¹⁵ kg/yr ceiling. spacevalue_earth_plagioclase_sale_and_market_fallback_2026, annual_market_kg and Earth market ID, supplies that ceiling from the default. The ceiling is about 32,258 times reported world mine output. The one-tonne V-class full-recovery fixture sells 333 kg of plagioclase at USD 33.30 gross.
- sibelco_2025_na_feldspar_pgw13n_technical_data, p. 1, gives typical chemistry of 10.46 wt% Na2O, 0.77 wt% CaO and 0.04 wt% Fe2O3, and a median particle size of 18 µm. dhaliwal_day_tait_2023_eucrite_plagioclase_compositions, mineral chemistry following Fig. 2, reports An91–96 for plagioclase in four basaltic eucrites. The records identify the commercial specification and the calcic meteorite phase separately. **rc-1015** covers the assumed saleable grade and annual market depth.

Extracted data in extracted_data/r1100_earth_plagioclase_grade_and_market_scope.csv.

## R1107 — Earth-surface carbonate aggregate price and market scope (2026-11-30)

- spacevalue_earth_carbonates_aggregate_market_path_2026 and the Earth-surface 1.22.1 fixture give carbonates USD 0.02/kg, a 2025-01-31 price stamp, and the default 1e15 kg/yr ceiling under market ID carbonates. The catalog cites usgs_mineral_commodity_summaries_2026, printed p. 176, “Price, average unit value, dollars per metric ton” at USD 18.50/t for all U.S. crushed stone in 2025e. usgs_mineral_commodity_summaries_2025, printed p. 166, Stone (Crushed) price row, gives USD 17.50/t for 2024e.
- usgs_myb_2023_crushed_stone_type_and_end_use, Table 2, lists USD 14.28/t and USD 15.24/t for U.S. limestone and dolomite in 2023, on 993.0 and 73.8 Mt sold or used. Table 10's “Concrete aggregate, coarse” row gives USD 14.58/t and USD 14.15/t, with 22.7 and 0.792 Mt respectively. langer_2011_usgs_aggregate_quality_and_supply, p. 45, says quality requirements depend on the final application, with soundness, hardness, strength, porosity and specific gravity among the criteria. The published fallback ceiling is 937 times total 2023 U.S. limestone and dolomite producer throughput.
- The pinned C-class 3% carbonate fraction gives 30 kg in a one-tonne raw cargo. Economicspace's capacity-cap sale helper gives USD 0.60 gross for that carbonate contribution over one year. The 2023 U.S. coarse concrete aggregate prices would give USD 0.42–0.44 for the same quantity. **rc-1024** records the product, price vintage and default-ceiling scope.

Extracted data in extracted_data/r1107_carbonates_earth_market_and_aggregate_unit_values.csv.

## R1204 — Spacevalue citation candidates applied (2026-12-03)

At spacevalue branch rc-citations-batch-1 commit 07b8b3bc7534aff5a9d9d075359fe1e04ce2aba0 (0.9.1, data contract 1.23.1), notes, `ref_price_source` labels, comments and CITATIONS.md change; the re-recorded fixtures move only `ref_price_source` (7 rows), `notes` (16 rows) and the stamp, and every price, yield and value column is identical to 1.23.0.

- Molybdenum's world-production comment cites `usgs_mineral_commodity_summaries_2026` printed p. 131, 260,000 t for 2025e; value kept (rc-869).
- Gallium note cites `usgs_mineral_commodity_summaries_2025` p. 74 and footnote 1 and records the MCS 2026 HTS 8112.92.1000 series separately (rc-887).
- Phosphorus $3,000/t labelled a rounded scenario beside `chengxing_2024_annual_yellow_phosphorus_market`, `federal_reserve_g5a_2024_cny_average` and `un_comtrade_wits_us_phosphorus_exports_2024`; `ref_price_date` stays 2025-01-31 (rc-909).
- CO2 $100/t labelled a scenario beside `spglobal_2025_co2_commodity_market_demand` p. 8 and `st_johns_county_ifb_2918_co2_delivery_2026` (rc-914).
- Ammonia note cites the Green Markets Gulf Coast FOB series via MCS 2025 Nitrogen, 2024 observation, and MCS 2026's 2025e $450/short ton (rc-921).
- Merrillite and chlorapatite labelled a phosphate-rock proxy (MCS 2025, U.S. f.o.b. mine, 2024e) with the `ibm_2017_yearbook_phosphate_rock_feed_specifications` chloride limit and `lewis_jones_2016_l_chondrite_phosphate_chemistry` apatite Cl beside it (rc-1001).
- Hibonite $0.05/kg labelled a bulk-rock sensitivity beside MCS 2026 crushed stone, `schnabel_etal_2011_calcium_hexaluminate_refractory_aggregate` and `zhang_etal_2020_co_chondrite_hibonite_petrology` (rc-1005).
- CITATIONS.md records `johnson_matthey_base_prices_faq_2026`'s sponge form, four weekday settings and written-consent term; the setting behind the five 2026-11-10 figures and reuse permission are still unrecorded (rc-672 stays open).

Verdict: rc-869, rc-887, rc-909, rc-914, rc-921, rc-1001, rc-1005 closed as applied; rc-672 open. Extracted data: none new.

## R1205 — Spacevalue yield and market-scale labels; release source commit re-checked (2026-12-03)

At spacevalue main commit f087b29a6a93753d694fa87d7368eaba6d8064bd (0.8.8), `.github/workflows/publish-prices.yml` installs the package editable, fails unless `dist/manifest.json` names `GITHUB_SHA` with `source_dirty` false, and creates the release with `--target GITHUB_SHA`. `spacevalue_installed_prices_release_manifests_2026`: the published prices-2026-12-02b manifest names dc24432765226345fac7a4cf0eafff2865312ff7, clean, the commit its tag targets.

Verdict: rc-873 closed as applied on re-check. Extracted data: none new.

## R1206 — Spacevalue re-pinned to USGS MCS 2026 (2025e) (2026-12-03)

At spacevalue branch rc-citations-batch-1 commit a2f3f3be4cb32e555cf854b9db331a0359b71838 (0.10.0, data contract 1.24.0; the untagged 0.9.1 of R1204-R1205 is folded into this release), reference prices and world-production ceilings move to `usgs_mineral_commodity_summaries_2026`'s 2025e figures. In the re-recorded fixtures, in-space prices move only for chromium, sulfur and titanium, by their terrestrial change.

- Chromium ceiling 4.7e10 -> 5.1e10 kg chromite ore, gross weight (p. 66, rc-541); germanium's 1.4e5 kept as a scenario beside `world_mining_data_2026_germanium`'s 150 t for 2024 (rc-542).
- Prices, dated 2026-02-06 with a named `ref_price_source`: rhenium $1,500 -> $2,600/kg, `smm_2026_11_20_rhenium_pellets_exworks_china` as comparator (rc-881); germanium $2,500 -> $4,100 (rc-888); chromium $11 -> $13.01, aluminothermic label dropped (rc-891); sulfur $0.10 -> $0.18 (rc-900); molybdenum $44 -> $51 contained Mo (rc-901); titanium $13 -> $12 (rc-920).

Verdict: rc-541, rc-542, rc-881, rc-888, rc-891, rc-900, rc-901, rc-920 closed as applied. Extracted data: none new.

## R1207 — Spacevalue method candidates labelled beside their comparators (2026-12-03)

At spacevalue branch rc-citations-batch-1 commits c9ac62c44ca8f92d3e7a41d045f1ac0e64121a3b and 042414aaae4ae42a795439a9346ff78eb48c2200 (0.10.0, data contract 1.25.0): the ammonia Earth ceiling is converted to NH3 mass; every other change is a comment, note or label that keeps the value as a scenario beside the cited comparator. Re-recorded fixtures move ammonia's Earth `annual_market_kg`, carbonates' date and source, and four notes; no price moves. `cargo.py` changes are comments and a docstring, and its golden replay is unchanged.

- rc-702: CITATIONS.md records that metals-2026-10-07's source and close_date are inherited labels and the closes reconstructions; the snapshot is not edited (repo rule). Whether to supersede it is the owner's call.
- rc-824: comment calls water's 1.0e15 kg/yr a sentinel (_UNLIMITED_MARKET_KG), not a market estimate, and says withdrawals are not absorbable sales; value kept.
- rc-892: comment states the chromium cap counts kg of chromite ore as kg of Cr metal, that chromite is at most 46.5% Cr so the cap is at least twice a metal market, kept as an ore-scale proxy; value kept.
- rc-902: ammonia ceiling converted to NH3 product mass: 1.6e11 kg N x 17.0305/14.007 = 1.945e11 kg NH3 (MCS 2026 2025e; NIST, CIAAW), labelled a proxy; Earth-surface annual_market_kg moves.
- rc-929: comment calls carbon's 1.0e12 kg/yr a scenario beside MCS 2026's ~1.8 Mt 2025e natural graphite mine output (1/556); value kept.
- rc-941: comment calls the pig-iron ceiling a broad substitution scenario for a scrap-priced row beside BIR's ~630 Mt recycled steel use and worldsteel's 93.7 Mt scrap imports; value kept.
- rc-1015: plagioclase notes give no documented grade, recovery or qualification beside Sibelco PGW13N and calcic eucrite plagioclase, and call the ceiling the unlimited sentinel; values kept.
- rc-1024: carbonates ref_price_date set to MCS 2026 (2026-02-06), ref_price_source and notes call it an aggregate scenario beside USGS 2023 limestone and dolomite, ceiling the unlimited sentinel; price kept.

Verdict: rc-824, rc-892, rc-902, rc-929, rc-941, rc-1015, rc-1024 closed as applied; rc-702 partly applied and kept open. Extracted data: none new.
