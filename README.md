<h1 align="center">When does Morocco publish its agreements?</h1>

<p align="center">
  <b>The Maghreb Commitments Database</b>, Morocco, 1956 to 2025<br>
  3,177 agreements, loans and trade notices coded from the Bulletin officiel, by Souheil Mouhajir.
</p>

<p align="center"><b><a href="https://souheil-mouhajir.github.io/maghreb-commitments-database/">Open the interactive page</a></b></p>

<p align="center">
  <img src="https://img.shields.io/badge/entries-3%2C177-darkgreen?style=for-the-badge" alt="3,177 entries">
  <img src="https://img.shields.io/badge/years-1956%20to%202025-darkgreen?style=for-the-badge" alt="1956 to 2025">
  <img src="https://img.shields.io/badge/version-1.2-dimgrey?style=for-the-badge" alt="Version 1.2">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-CC%20BY%204.0-dimgrey?style=for-the-badge" alt="Licence CC BY 4.0"></a>
</p>

<p align="center">
  <img src="figures/waits.png" alt="Chart with one line for each of 607 approval laws, from the day the law was printed to the day the agreement was published. 310 agreements were published. No publication was found for 297." width="100%">
</p>

## The question

In Morocco, a treaty approved by law still has to be ratified and published in the **Bulletin officiel**. Each line in the chart is one approval law since 1979. The line stops on the day the agreement was published, and a grey line means that no publication was found. This database records both dates, so the wait can be measured.

## Findings

| | |
|---:|---|
| **297 of 607** | agreements approved by law since 1979 have no publication on record. |
| **72% to 25%** | is the fall in the share published within five years, between laws of 2000 to 2011 and laws of 2012 to 2021. |
| **29.3 years** | is the longest wait between an approval law and the publication of its agreement. |
| **12% to 44%** | is the rise of Sub-Saharan Africa in new bilateral agreements, between 2000-2011 and 2012-2024. |
| **56 days** | is the median wait from signature to printing for a foreign loan, for loans printed since 2012. |

<table>
  <tr>
    <td width="50%"><img src="figures/published_within_five_years.png" alt="Bar chart: 36 percent for 1979-1989, 23 percent for 1990-1999, 72 percent for 2000-2011, 25 percent for 2012-2021"><br><sub>Fast publication lasted from 2000 to 2011.</sub></td>
    <td width="50%"><img src="figures/partners_by_region.png" alt="Line chart: in 2012-2024 Sub-Saharan Africa has 44 percent of bilateral agreements, Europe 28 percent, the Arab world group 12 percent"><br><sub>Sub-Saharan Africa became the first partner region after 2012.</sub></td>
  </tr>
  <tr>
    <td><img src="figures/published_by_subject.png" alt="Bar chart of the share of bilateral agreements published by subject, from 59 percent for taxation to 21 percent for justice"><br><sub>Tax agreements are published more often than justice agreements. Laws of September 2012 to 2021.</sub></td>
    <td><img src="figures/top_lenders.png" alt="Bar chart of the ten most frequent lenders, led by the International Bank for Reconstruction and Development with 261 acts"><br><sub>The World Bank's IBRD is the most frequent lender.</sub></td>
  </tr>
</table>

The [takeaways notebook](notebooks/takeaways.ipynb) has the code for these charts and two more.

## Data

| File | Rows | One row for each |
|---|---:|---|
| [`agreements.csv`](data/agreements.csv) | 1,553 | agreement approved, ratified or published by a legal act |
| [`financing_agreements.csv`](data/financing_agreements.csv) | 1,289 | act that approves a foreign loan, guarantee or other financing |
| [`trade_notices.csv`](data/trade_notices.csv) | 335 | trade agreement notice printed without a legal act, 1956 to 1970 |
| [`codebook.csv`](data/codebook.csv) | 47 | column, with its definition and possible values |

The [Excel workbook](maghreb_commitments_database_morocco.xlsx) holds all the tables and a summary sheet.

```python
import pandas as pd
agreements = pd.read_csv("data/agreements.csv")
print(agreements["publication_status"].value_counts())
```

The notebook runs after `pip install -r requirements.txt`, from the `notebooks` folder.

## Limits

- "No publication found" does not prove a failure to publish. The search relies on automatic text recognition, and some approved agreements were never ratified.
- The coding was done by a program written with an AI model, which also read the gazette pages of 371 agreements and 160 decrees. 19 rows were checked by hand, and the error rate has not been measured on a random sample.
- Links between approval and publication are weaker before 1990.
- At least three investment treaties that UNCTAD records as in force are missing: France (1975), Egypt (1976) and Gabon (1979).

[METHODS.md](METHODS.md) gives the source, the coding rules and the full list of limits.

## Citation

Mouhajir, Souheil (2026). Maghreb Commitments Database: Morocco, 1956 to 2025. Version 1.2. Dataset. https://github.com/Souheil-Mouhajir/maghreb-commitments-database

The database is under [CC BY 4.0](LICENSE). The licence covers the selection and coding. The titles are quoted from the official gazette of Morocco.
