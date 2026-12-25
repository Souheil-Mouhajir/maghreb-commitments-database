# How the database was made

This file gives the source, the coding rules and the full list of known limits of the Maghreb Commitments Database, version 1.2. The definition of every column is in [`data/codebook.csv`](data/codebook.csv).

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
