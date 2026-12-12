# Election Analysis in Excel

An Excel coding challenge (Day 39) that analyses voting patterns, party performance and constituency-level results.

> **Note:** The dataset is synthetic. Names, parties and vote counts are made up, and the findings say nothing about any real election.

## Dataset

100 records covering 25 constituencies in 6 Indian states, with 4 candidates per constituency (parties ABC, LMN, PQR and XYZ).

Columns: `Constituency`, `State`, `Party`, `Candidate`, `Votes`, `Total_Votes`, `Gender`, `Age`

## Files

| File | Contents |
|---|---|
| `synthetic_election_records_100.xlsx` | Raw data (sheet `synthetic_election_records_100`) and analysis (sheet `Table1`) |
| `DAy39_Coding_Challenge.pdf` | Problem statement |

## What was done

- Checked the raw data: no duplicates or blank values, and `Total_Votes` matches the sum of votes in every constituency
- Added a `Vote %` column: `Votes / Total_Votes * 100`
- Summarised parties, states, gender and age with Pivot Tables
- Charted Party vs Total Votes (bar) and Gender Vote Share (pie)

## Key findings

These figures are calculated from all 100 raw records.

### Party performance

| Party | Total votes | Vote share | Seats won |
|---|---|---|---|
| LMN | 1,189,959 | 26.8% | 9 |
| XYZ | 1,105,632 | 24.9% | 5 |
| PQR | 1,071,064 | 24.1% | 7 |
| ABC | 1,068,992 | 24.1% | 4 |

LMN leads on both total votes and seats.

### Gender

| Gender | Total votes | Vote share | Winners |
|---|---|---|---|
| Male | 2,258,566 | 50.9% | 13 |
| Female | 2,177,081 | 49.1% | 12 |

There is no clear gender dominance.

### Age

- Average age of winners: 45.3 years
- Youngest candidate: 30
- Oldest candidate: 68 (shared by several candidates)

### Close contests (margin under 5,000 votes)

| Constituency | Winning margin |
|---|---|
| Mysore | 145 |
| Hyderabad | 269 |
| Belgaum | 574 |
| Visakhapatnam | 1,142 |
| Kochi | 2,645 |
| Shimoga | 2,809 |
| Madurai | 3,543 |
| Nashik | 4,106 |

### Did XYZ perform well in urban areas?

The data has no urban/rural column. Taking Bangalore South, Chennai South, Hyderabad, Mumbai North and Pune as big-city seats, XYZ got **20.9%** of the vote there, against 24.9% overall, and won only Bangalore South. This sample does not support the idea that XYZ did especially well in urban areas.

## Tools

Microsoft Excel: tables, formulas, Pivot Tables and charts.
