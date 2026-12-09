# Data sources

Some inputs are not in this repo, because their license doesn't allow redistribution
or because they are only needed to rebuild the processed files. This note says where
each one came from, so the pipeline can be rebuilt from scratch.

## UFO sightings: `scrubbed.csv` (included)

The NUFORC (National UFO Reporting Center) sightings dataset, in the scraped and
cleaned version published on Kaggle as "UFO Sightings" (file `scrubbed.csv`, ~80k
reports). `populate_data.py` expects it in the project root.

## County locations: FCC Census Block API (fetched at build time)

`preprocess_data.py` and `async_requests.py` map each sighting's latitude and longitude
to a county FIPS code with the FCC Area/Census Block API:
`https://geo.fcc.gov/api/census/block/find?latitude=..&longitude=..`.
The results are cached in `location_raw.csv`.

## County boundaries: `counties.json` (included)

Plotly's county GeoJSON, which `populate_data.py` downloads if it is missing:
`https://raw.githubusercontent.com/plotly/datasets/master/geojson-counties-fips.json`

## Historical county population: IPUMS NHGIS (NOT included)

`preprocess_data.py` reads `pop_data/nhgis0002_csv/nhgis0002_ts_nominal_county.csv`.
That folder is git-ignored because the NHGIS terms of use do not allow redistribution.
To rebuild it, create a free account at https://www.nhgis.org and request this extract:

- **Time series table:** A00, Total Population (series AA: Persons: Total)
- **Geographic level:** County (by State)
- **Layout:** Time varies by column, nominal geography (not standardized to 2010
  boundaries)
- **Years:** 1900–2020 by decade
- **Format:** CSV

Unzip it so the file sits at the path above. The columns come out as `A00AA1900`,
`A00AA1910`, and so on, and the code strips the `A00AA` prefix.

An earlier extract (`nhgis0001`, single-year county population tables from the
1900–2000 censuses) was also downloaded during exploration but is not used by the code.

Citation:

> Steven Manson, Jonathan Schroeder, David Van Riper, Tracy Kugler, and Steven Ruggles.
> IPUMS National Historical Geographic Information System: Version 17.0 [dataset].
> Minneapolis, MN: IPUMS. 2022. http://doi.org/10.18128/D050.V17.0

## Rebuilding

With `scrubbed.csv` and the NHGIS extract in place, run `populate_data.py`. It builds
`tweaked.csv`, `temp_ranks_df.csv`, `county_fips.csv`, `population_fips.csv` and the
other processed files, skipping any that already exist.
