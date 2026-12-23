# Licence

This dataset is a collection. It has two parts, with different rules.

## 1. What was made for this dataset

The selection, the checks and corrections, the summaries, the texts and the maps are by Rodrigo Siboldi, 2026, under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). You can use, change and share them, also for commercial purposes, if you give credit.

## 2. The measurements

Each row keeps the licence of its source. The column `source_licence` of `data/groundwater_ph_africa.csv` says which one. All of them allow you to share the rows, if you credit the source. `SOURCES.md` has the citations.

| Licence | Rows | What it asks for |
|---|---|---|
| [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | 1,954 | Credit, a link to the licence, and a note of any changes. |
| [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) | 227 | The same. |
| [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | 181 | The same, **and whatever you make from these rows must keep this licence**. |
| [Open Government Licence 3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/) | 1,069 | Credit with the sentences below. |
| Other (Open), UNESCO IHP-WINS | 2,682 | Credit. See below. |
| Terms of use of the IAEA | 947 | Credit to the IAEA, without suggesting that it endorses your work. See below. |

If you do not want the condition of CC BY-SA, remove the rows whose `source_licence` is `CC-BY-SA-4.0` (sources OX-AWASH and OX-LODWAR).

### Open Government Licence

These rows come from the National Geoscience Data Centre of the British Geological Survey, which asks for this acknowledgement:

> Contains data supplied by permission of the Natural Environment Research Council [2019, 2022, 2023]. Contains data supplied by UKRI.

### UNESCO IHP-WINS

The pages of the two datasets ([Lake Turkana basin](https://ihp-wins.unesco.org/dataset/f0922b25-d946-49c2-90de-e0ba7bf25bc8), [Boreholes Kenya](https://ihp-wins.unesco.org/dataset/604aca33-10ba-40b9-8949-ffabdf1ed4c8)) say "No limitations to public access" and "Other (Open)", with a badge that reads "This dataset satisfies the Open Definition". The [Open Definition 2.1](https://opendefinition.org/od/2.1/en/), section 2.1.2, says:

> The license must allow redistribution of the licensed work, including sale, whether on its own or as part of a collection made from works from different sources.

### IAEA

The [terms and conditions of use of the IAEA's websites](https://nucleus.iaea.org/Pages/Others/Terms-Of-Use.aspx) say:

> Content may be adapted, translated, copied, printed and downloaded for private study, research and teaching purposes, and for use in commercial and non-commercial products or services, provided that appropriate acknowledgement of the IAEA as the source is given and that the IAEA's endorsement of users' views, products or services is not stated or implied in any way.

The IAEA does not endorse this dataset.

## Changes made to the sources

The values were put in the same units and format. Series of more than four readings were reduced to their median. Repeated, impossible or doubtful values were left out. 20 positions were corrected. The column `notes` explains the changes to single rows, and `source_locator` says where to find the original value.

## Boundaries and names

- `district` and `district_id` come from geoBoundaries and, for four countries, from Natural Earth (public domain). In `data/districts.csv`, the column `boundary_licence` gives the licence for each country. Those of ETH, GNB, MAR, MUS, STP, SWZ, TUN are under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/), and those of TGO under CC BY-SA 2.0. If you share the rows of `districts.csv` for those countries, keep that licence.
- The maps use outlines from Natural Earth (public domain).
- The names of the areas in `data/rwsn_corrosion_zones.csv` come from Danert (2022). That report is under CC BY-NC 4.0; none of its text or figures is included here.

## No warranty

The data are given as they are. The position, the pH or the date of a row may be wrong. Measure the pH at the site before you choose materials for a pump.
