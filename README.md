# 1945 Makran Earthquake: Historical Records Database for Karachi

A small database of historical accounts of the 1945 Makran earthquake as it was felt and recorded in Karachi, with a reliability score and an approximate intensity range for each account, and a map of the results.

## What this project does

- Collects [30] observations of ground shaking, damage and sea-level effects from newspaper reports, interviews and published studies.
- Rates each source for reliability.
- Assigns an approximate Modified Mercalli Intensity (MMI) range only where the text supports one.
- Maps the results in QGIS.
- Documents one conflict between sources and how I handled it (see `methods_note`).

## Contents

| File | Description |
|---|---|
| `data/observations.csv` | One row per observation |
| `maps/` | QGIS project and exported map |
| `methods_note.md` | Source conflict and the decision I made |

## Data fields


| Field | Meaning |
|---|---|
| id | Observation number |
| location | Place described in the source |
| source_type | Newspaper, interview, report, study |
| source_citation | Where it comes from (title, date, page) |
| effect | Shaking, damage or sea-level effect described |
| reliability | Score from [scale, e.g 1 to 3] and why |
| mmi_range | Approximate range, e.g. VI-VII, or blank |
| notes | Anything unclear |

## Method

1. **Collection.** 
2. **Reliability scoring.** 
3. **Intensity ranges.** 
4. **Mapping.** 

## Limitations

- A report can confirm that shaking or damage occurred without saying how strong it was, so a single intensity value would claim more than the author observed.
- The observations are few and mostly from [Karachi], so they cannot be used to estimate the earthquake's location or magnitude.
- Intensity ranges are my interpretation, not a seismologist's assessment.
]

## Source conflict


## Tools

Excel, Python, QGIS [add versions].

## Sources


## Author

Aryaah Khowaja

## License

[Choose one, e.g. CC BY 4.0 for the data, MIT for the code.]
