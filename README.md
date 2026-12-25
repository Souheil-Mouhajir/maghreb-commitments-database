# Maghreb Commitments Database: Morocco, 1956 to 2025

The Maghreb Commitments Database lists 3,177 entries on the international commitments of Morocco, coded from the French edition of the **Bulletin officiel**. For each agreement it records the approval act, the publication act, the gazette issues and the waits between them. It measures when Morocco publishes the agreements it approves.

Version 1.2, 25 December 2026. Compiled by Souheil Mouhajir, The George Washington University.

[Takeaways](#takeaways) | [Files](#files) | [Quick start](#quick-start) | [Coding](#coding) | [Known limits](#known-limits) | [Citation](#citation)

| Table | Rows | Content |
|---|---:|---|
| Agreements | 1,553 | Agreements approved, ratified or published by a legal act |
| Financing agreements | 1,289 | Foreign loans, guarantees and other financing, approved mostly by decree |
| Trade notices | 335 | Trade agreement notices printed without a legal act, 1956 to 1970 |

## Takeaways

The notebook [`notebooks/takeaways.ipynb`](notebooks/takeaways.ipynb) has the code and six charts. GitHub displays it in the browser.

### Fast publication lasted from 2000 to 2011

Morocco published 72 percent of the agreements approved from 2000 to 2011 within five years. The share was 25 percent for those approved from 2012 to 2021.

<img src="figures/published_within_five_years.png" alt="Bar chart of the share of approved agreements published within five years: 36 percent for 1979-1989, 23 percent for 1990-1999, 72 percent for 2000-2011, 25 percent for 2012-2021" width="620">

### Sub-Saharan Africa became the first partner region after 2012

Its share of new bilateral agreements rose from 12 percent in 2000-2011 to 44 percent in 2012-2024.

<img src="figures/partners_by_region.png" alt="Line chart of the share of bilateral agreements by partner region in four periods, with Sub-Saharan Africa at 44 percent, Europe at 28 percent and the Arab world group at 12 percent in 2012-2024" width="680">

### Tax agreements are published more often than justice agreements

Among the 199 bilateral agreements approved from September 2012 to December 2021, 17 of 29 tax agreements were published, against 8 of 39 justice agreements.

<img src="figures/published_by_subject.png" alt="Bar chart of the share of bilateral agreements published by subject, from 59 percent for taxation to 21 percent for justice" width="720">

### Loans are printed within weeks

The median wait from signature to printing is 56 days for loans and guarantees printed since 2012. The World Bank's IBRD is the most frequent lender, with 261 of the 1,289 acts.

<img src="figures/top_lenders.png" alt="Bar chart of the ten most frequent lenders, led by the International Bank for Reconstruction and Development with 261 acts" width="720">

## Files

| File | Content |
|---|---|
| [`maghreb_commitments_database_morocco.xlsx`](maghreb_commitments_database_morocco.xlsx) | All the tables in one workbook, with a summary sheet |
| [`data/agreements.csv`](data/agreements.csv) | One row per agreement |
| [`data/financing_agreements.csv`](data/financing_agreements.csv) | One row per act that approves, authorises or guarantees foreign financing, from 1956 to 2025 |
| [`data/trade_notices.csv`](data/trade_notices.csv) | One row per notice, from 1956 to 1970 |
| [`data/codebook.csv`](data/codebook.csv) | The definition and the possible values of every column |
| [`notebooks/takeaways.ipynb`](notebooks/takeaways.ipynb) | The analysis behind the charts |
| [`figures/`](figures) | The charts as PNG files |

## Quick start

```python
import pandas as pd
agreements = pd.read_csv("data/agreements.csv")
print(agreements["publication_status"].value_counts())
```

The notebook runs after `pip install -r requirements.txt`, from the `notebooks` folder.

## Source

The entries come from the tables of contents and the full text search of the [Secrétariat général du gouvernement](https://www.sgg.gov.ma/legimaroc/), exported from 23 to 25 December 2026. The conventions edition of the gazette is on the [Bulletin officiel page](https://www.sgg.gov.ma/BulletinOfficiel.aspx).

## Coding

- Partners, subjects and signature dates were coded by program from the printed titles, then corrected after a series of consistency checks on titles, dates, act numbers and subjects.
- Approval laws were matched to publication dahirs by law number, and by signature date and title where the number gave no match.
- The program was written with an AI model, which also read the gazette pages of 371 agreements and 160 decrees. 19 rows were checked by hand. The error rate of the coding has not been measured on a random sample.
- Columns that begin with `external_` come from treaty depositaries, partner governments and other published lists. They are filled for 201 agreements, and each one carries the address of its source.
- Lenders and dates of the financing agreements were read from the titles by program.

Column `amount_source` says where each loan amount comes from:

| Source of the amount | Acts |
|---|---:|
| Title of the decree | 1,035 |
| First article of the decree | 160 |
| Public loan lists of the Arab Fund, the OPEC Fund and the World Bank, with the address in `amount_source_url` | 53 |
| No amount found | 41 |

Where a list and a gazette page were both read, the two amounts agreed.

### Conventions

- Dates are in year, month, day order. An empty cell means that the information does not apply or was not found.
- Act numbers carry the prefix n° so that spreadsheet programs do not turn them into dates.
- Titles are in French, as printed. Column `title_fr` corrects recognition errors and drops the opening words of the dahir. Column `title_fr_gazette` keeps the title as collected, in Arabic for six financing agreements.
- USSR and Russia share one label, as do Czechoslovakia and Czechia.
- Mauritania, Sudan and the North African states are counted with the Arab world. The region "Arab world, Turkey and Israel" also contains Iran.

## Known limits

### Publication

- "No publication found" means that the search returned no publication for 297 agreements. The search relies on automatic text recognition, so a text may exist that it missed.
- An agreement is normally printed after ratification, so an absent text does not prove a failure to publish.
- Links between approval and publication are weaker before 1990. For laws approved from 1979 to 1989, the full text search by law number confirmed 15 of 36 publications.
- 84 published agreements have no publication act number. All but one appeared in the conventions edition, whose table of contents does not give it.

### Agreements

- The list omits at least three investment treaties that UNCTAD records as in force: France (1975), Egypt (1976) and Gabon (1979).
- The Budapest Convention on Cybercrime was also missing from the official tables of contents and was added by hand.
- 68 agreements have no signature date because the printed title gives none. One trade notice (MA0020) names no partner.
- UNCTAD data come from a copy of its list archived in February 2023. The OECD list names partners only, so each partner is matched to its latest published tax treaty.

### Financing agreements

- 41 acts have no amount. The decree itself prints none, and no public list was matched. They are mostly loans from the United States in the 1960s, French credits from 1995 to 1999, debt restructurings and hedging contracts.
- The amount is the sum approved by the decree. Part of a loan may be cancelled later, so lender statistics on net amounts can be lower.
- Some acts authorise a loan that a later act approves, so the number of rows is higher than the number of loans.
- Loans to cities and domestic loans are excluded. Three State loans approved or published by dahir (MA0261, MA0565, MA0616) are in `data/agreements.csv`.
- An omitted loan is still possible, because the official tables of contents omit some decrees.

<details>
<summary>How the completeness of the financing agreements was tested</summary>

- All 232 World Bank loans and guarantees to Morocco signed from 1962 to 2025 have a decree in the table.
- Of 401 decrees on foreign financing found in the Arabic edition with the words for loan and guarantee, 392 were already in the table and 9 were added.
- The Arab Fund and the Kuwait Fund list 114 loans to Morocco, and 8 of them have no decree in the table: three motorway loans and an irrigation loan of 1992 to 1995, a flood repair loan of 1990, a power grid loan of 1994, and loans for dams of 1979 and 1989.
- Decree n° 2-92-272 was found only because it is printed next to another one. Runs of loan decrees leave 83 other numbers unaccounted for. A full text search of 67 of them, each within its own issue, found one decree, on another subject. The other 16 were not searched.
- Six decrees are listed only in the Arabic edition, and their French titles are translations.

</details>

### Trade notices

The gazette printed its last standalone trade notice on 14 October 1970, for an agreement with Saudi Arabia. A search of the tables of contents from 1970 to 2025, run on 24 December 2026, returned no later notice. Trade agreements after that date were published by dahir and are in `data/agreements.csv`.

## Citation

Mouhajir, Souheil (2026). Maghreb Commitments Database: Morocco, 1956 to 2025. Version 1.2. Dataset. https://github.com/Souheil-Mouhajir/maghreb-commitments-database

## Licence

[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). The licence covers the selection and coding. The titles are quoted from the official gazette of Morocco.
