# 1945 Makran earthquake and tsunami: historical observations database

An exploratory student project (December 2026). It compiles published observations of the 28 November 1945 Makran earthquake and tsunami along the Karachi and Makran coasts. Each observation has a place, time, source and a reliability score.

## Research question
What do published records say about the effects of the 1945 Makran earthquake and tsunami at Karachi and along the Makran coast, and how reliable are they?

## Files
- `Makran1945_observations.xlsx`: the full database (sheets: Observations, Sources, Conflicts, README)
- `Makran1945_observations.csv`: a copy of the Observations sheet
- `source_conflict_note.md`: half-page note on conflicting reports of wave height at Karachi
- `map.png`: map of observations by type, Karachi and the Makran coast

## Sources
- Adams, L.M., Atwater, B.F., Hasan, H. (2018). Karachi tides during the 1945 Makran tsunami. *Geoscience Letters* 5:25. https://doi.org/10.1186/s40562-018-0121-z (CC BY 4.0)
- Tsunami heights and limits in 1945 along the Makran coast estimated from testimony gathered 7 decades later in Gwadar, Pasni and Ormara. *Natural Hazards and Earth System Sciences* 21, 3085-3096 (2021). https://nhess.copernicus.org/articles/21/3085/2021/ (CC BY 4.0)
- [Add any other source you actually used, for example Hasan et al. 2017, Okal et al. 2015, Neetu et al. 2011]

## How the data are organised
Each row is one observation (not one document). Main columns:
- `place`, `lat`, `lon` (approximate, place-level)
- `date_local`, `time_local`, `time_certainty`
- `observation_type`: shaking, wave arrival, flooding, damage, casualties, instrument, current, uplift
- `description` (my own words), `quantity_as_reported`
- `source_name`, `source_type`, `citation`, `primary_or_secondary`
- `reliability` (1-3) and `reliability_reason`
- `intensity_estimate`: left blank where the text does not support one
- `notes`

## Reliability scale
- **3 (high):** instrument record, or a named direct witness with place and time.
- **2 (medium):** newspaper or official report close to the event, or a direct witness recalled decades later.
- **1 (low):** second-hand, vague, an inference, or contradicted by a better source.

Scores are my own judgement and are explained row by row.

## Source conflict
`source_conflict_note.md` examines why sources disagree on the peak water level at Karachi (newspaper, official report and tide gauge). Main finding: the sources measure different things in different places, and the gauge failed from about 08:06 to 08:30, so no single maximum height can be given.

## Maps
Points are coloured by observation type. Coordinates are placed from place names and are approximate. Where several observations share a location they are fanned out in a ring, so a point's position in the ring means nothing. Basemap: © OpenStreetMap contributors.

## Limits
- Coordinates are approximate.
- Karachi times are in IST (Indian Standard Time). Times from the NHESS paper are local time.
- Many accounts were recalled about seven decades later, often by people who were children.
- 1940s newspaper and official reports rarely name their observers.
- I worked from published papers, not original archives.
- Some colours on the map are close together and are hard to tell apart.
- This is a small, exploratory dataset and does not support conclusions about the whole event.

## Licence
My compilation, notes and maps: CC BY 4.0. Data taken from the sources above remain under their own licences. Please credit the original authors.

## Author
Aryaah Khowaja, Environmental Studies, Aga Khan University.
