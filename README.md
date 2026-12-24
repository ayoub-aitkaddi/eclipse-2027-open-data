# Total solar eclipse of 2 August 2027: local times for 73 cities

Open data: local contact times, length of totality, Sun altitude and azimuth for 73 cities in Europe, North Africa and the Middle East (44 of them inside the path of totality). Times are given in each country's official time on 2 August 2027.

- Calculator, guides and maps of the six featured cities (English, French, Spanish): https://eclipsorama.com/en/guides/tools/open-data/
- DOI: [10.5281/zenodo.25596906](https://doi.org/10.5281/zenodo.25596906) · Also on [Kaggle](https://www.kaggle.com/datasets/eclipsorama/solar-eclipse-of-2-august-2027-73-city-times)
- License: [CC BY 4.0](LICENSE). Free to reuse, including commercially, with credit to Eclipsorama and a link to https://eclipsorama.com/.

## Files

- `data/eclipse-2027-73-villes.csv`: one row per city, UTF-8.
- `data/eclipse-2027-73-villes.json`: the same data with metadata (methods, checks, time zones).

Columns: `partial_begins`, `totality_begins`, `maximum`, `totality_ends`, `partial_ends` (local time, hh:mm:ss), `totality_seconds`, `magnitude`, `obscuration_percent`, `sun_altitude_deg`, `sun_azimuth_deg`, `method`, `near_path_edge`.

## Longest totality in this dataset

| City | Country | Official time | Totality begins | Length |
|---|---|---|---|---|
| Luxor | EG | UTC+3 | 13:02:06 | 6 min 23 s |
| Sohag | EG | UTC+3 | 12:58:48 | 6 min 22 s |
| Qena | EG | UTC+3 | 13:01:36 | 6 min 11 s |
| Benghazi | LY | UTC+2 | 11:27:54 | 6 min 09 s |
| Asyut | EG | UTC+3 | 12:56:55 | 6 min 06 s |
| Abha | SA | UTC+3 | 13:34:16 | 6 min 03 s |
| Jeddah | SA | UTC+3 | 13:22:24 | 5 min 58 s |
| Sfax | TN | UTC+1 | 10:08:49 | 5 min 39 s |
| Kerkennah Islands | TN | UTC+1 | 10:09:37 | 5 min 38 s |
| Edfu | EG | UTC+3 | 13:04:09 | 5 min 32 s |
| Marsa Alam | EG | UTC+3 | 13:08:04 | 5 min 29 s |
| Batna | DZ | UTC+1 | 10:01:07 | 5 min 16 s |

## Time zones to watch

- Morocco has used GMT (UTC+0) since 20 September 2026 (decree 2.26.530). Pages written before that date can show Tangier and Tetouan one hour too late.
- Egypt uses summer time (UTC+3) in August.
- Mainland Spain, Ceuta and Melilla: UTC+2.

## Method and accuracy

- Tangier, Tetouan, Tarifa, Cadiz, Malaga and Luxor: computed from the JPL DE421 ephemeris for the city centre.
- Other cities: computed from the Besselian elements published by Fred Espenak (NASA GSFC), ΔT = 69.2 s.
- Checked on 24 December 2026 against the official tables of IGN (Spain) and IMCCE (France): 6 seconds apart at most. Cities flagged `near_path_edge` are close to the edge of the path: their length of totality is uncertain by several seconds, and a few kilometres can make the difference between a total and a partial eclipse.
- This dataset is not an official publication. Check local conditions before travelling.

## Eye safety

Look at the Sun only through eclipse glasses that meet ISO 12312-2, during every partial phase. Take them off only when the Sun is completely covered, and put them back on at the first flash of light. Outside the path of totality, never take them off.

## How to cite

Eclipsorama (2026). Total solar eclipse of 2 August 2027: local times for 73 cities (v1.0). Zenodo. https://doi.org/10.5281/zenodo.25596906
