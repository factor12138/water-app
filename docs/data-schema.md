# Recommended data schema

## community.csv

| field | description |
|---|---|
| site_id | stable site identifier |
| plot_id | plot/quadrat identifier |
| date | survey date |
| latitude, longitude | precise coordinates |
| species | recorded taxon |
| abundance | count or abundance value |
| cover_percent | percent cover when available |
| denominator | individuals, area, transect length, etc. |
| method | sampling method |
| observer | observer or team code |

## environment.csv

Recommended fields: `site_id`, `plot_id`, `water_depth_cm`, `inundation_status`, `pH`, `temperature_c`, `DO_mg_L`, `EC_uS_cm`, `salinity`, `turbidity`, `TN`, `TP`, `NO3`, `NH4`, `sediment_texture`, `soil_depth_cm`.

## traits.csv

Recommended fields: `species`, `trait`, `value`, `unit`, `method`, `source`, `trait_role` (response/effect), `uncertainty`.

## carbon.csv

Recommended fields: `site_id`, `plot_id`, `pool` (SOC/TOC/POM/MAOM/MAOC), `value`, `unit`, `depth_cm`, `bulk_density`, `date`, `method`, `source`.

## quality rules

- Keep original values and units.
- Do not convert concentration to stock without depth and bulk density.
- Do not treat POM/MAOM pools as stabilization rates.
- Keep duplicate and unmatched records in a review table.
