# Groundwater pH in Africa (version 1.0.1)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25573559.svg)](https://doi.org/10.5281/zenodo.25573559)

7,061 published measurements of groundwater pH at 6,285 water points in 20 African countries, in one table. Every row has coordinates, the source and its licence.

![Map of the measurements](map_en.png)

## What it is for

Acid groundwater can corrode the galvanised iron pipes of handpumps. The pumps break, and the water turns red and tastes of iron. The British Geological Survey [estimated in 2026](https://nora.nerc.ac.uk/id/eprint/542174/1/OR26057.pdf) that galvanised iron pipes had a 61% probability of corrosion where the pH was below 6.5, and 30% where it was above.

In 2022 a report of the Rural Water Supply Network [recommended](https://doi.org/10.13140/RG.2.2.34086.19528) a continental map of where low pH is likely. This dataset is a first step towards it. It can help to draw or test such maps, and to choose where to measure next.

Do not use it alone to choose pipe materials. Measure the pH at the site.

## What it shows

- 25% of the measurements are below pH 6.5. They are more common in southern Mali and western Burkina Faso, around the borders of Niger, Nigeria and Benin, in southern Uganda and in southwest Ethiopia.
- Only 285 of 5,139 districts have any measurement. They cover 8% of the area. For the rest, this dataset has nothing. Other measurements may exist.
- We compared the data with the 63 areas where the 2022 report describes corroded pumps. 39 of them have no measurements here. Among the 22 areas with five or more, 6 are mostly acid, 12 partly and 4 rarely. Within each country, those areas were not more acid than the rest. So these data do not confirm the link, and they do not rule it out.

## Limits

- This is not a random sample. It shows where projects worked. 35% of the rows are from Ethiopia.
- Field and laboratory pH are mixed: 3,485 rows were measured in the field and 1,565 in a laboratory. For 2,011 rows the source does not say. The pH of a sample can rise on the way to the laboratory.
- The dates go from 1972 to 2025. 1,340 rows have no date.
- Coordinates come from the sources and nobody checked them on the ground. `location_error_km` is our estimate; it is above 1 km in 117 rows. Some wrong positions may remain.
- When a source had more than four readings at one point, we kept one row with the median. Counted one by one, there are 7,794 readings.

## How it was made and checked

An AI assistant (Claude, by Anthropic) searched for the sources, wrote the programs that read them and made these checks:

- **Random samples.** It compared five random samples of 60 rows with the original files, one row at a time. Rows with an error: 6, 2, 1, 2 and 0. After each sample, the cause was fixed in the whole source.
- **Every row.** A program looked for each pH value in the original file. It found 6,905 of 6,913. The other 148 rows are medians and were not part of this check.
- **Positions.** It read the remarks that the sources publish about their own data, compared wells that appear in two sources, and compared site names with GeoNames. 32 rows were removed because their position was wrong, doubtful or repeated. 23 positions with a clear mistake in the source were corrected; `location_method` marks them and `notes` explains each one.

Errors may remain. If you find one, please report it on the page where you got this dataset.

## Changes in version 1.0.1

Version 1.0 had five samples of rainwater that one source (`BGS-AFRAM`) keeps in the same table as its boreholes. They were removed:

- `GPA003399` and `GPA003420` are gone.
- `GPA003473`, the median of seven readings, is now `GPA007065`, the median of five.
- `GPA003468`, the median of five readings, is now four single rows, `GPA007061` to `GPA007064`.

Nothing else changed.

## Files

| File | Content |
|---|---|
| `data/groundwater_ph_africa.csv` | the measurements, one per row |
| `data/sources.csv` | the 37 sources, with citation, licence and number of rows |
| `data/districts.csv` | summary by district, including the districts with no data |
| `data/countries.csv` | summary by country |
| `data/rwsn_corrosion_zones.csv` | comparison with the areas named in the 2022 report |
| `map_en.png`, `map_es.png` | the map, in English and Spanish |
| `DATA_DICTIONARY.md` | meaning, unit and possible values of every column |
| `SOURCES.md` | full citation of every source |
| `LICENSE.md` | what you can do with the data |

## How to cite

> Siboldi, R. (2026). *Groundwater pH in Africa* (version 1.0.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25573560

If you use only some rows, please cite their sources too. `SOURCES.md` has the citations.

## Licence

Each row keeps the licence of its source, in the column `source_licence`. The compilation, the texts and the maps are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). 181 rows are under CC BY-SA 4.0, which asks you to keep that licence. See `LICENSE.md`.
