# Maghreb Commitments Database: Morocco, 1956 to 2025

Version 1.2, 25 December 2026. Compiled by Souheil Mouhajir, The George Washington University.

## What this dataset is

The dataset lists 3,177 entries on the international commitments of Morocco, coded from the French edition of the Bulletin officiel. 1,553 are agreements approved, ratified or published by a legal act. 1,289 are foreign loans, guarantees and other financing agreements, approved mostly by decree. 335 are trade agreement notices printed without a legal act.

For each agreement it records the approval act, the publication act, the gazette issues and the waits between them. It measures when Morocco publishes the agreements it approves.

## Files

- `maghreb_commitments_database_morocco.xlsx`: all the tables in one workbook, with a summary sheet.
- `data/agreements.csv`: one row per agreement.
- `data/financing_agreements.csv`: one row per act that approves, authorises or guarantees foreign financing, from 1956 to 2025.
- `data/trade_notices.csv`: one row per notice, from 1956 to 1970.
- `data/codebook.csv`: the definition and the possible values of every column.

## Source

The entries come from the tables of contents and the full text search of the Secrétariat général du gouvernement, https://www.sgg.gov.ma/legimaroc/, exported from 23 to 25 December 2026. The conventions edition of the gazette is at https://www.sgg.gov.ma/BulletinOfficiel.aspx.

## Coding

Partners, subjects and signature dates were coded by program from the printed titles, then corrected after a series of consistency checks on titles, dates, act numbers and subjects. Approval laws were matched to publication dahirs by law number, and by signature date and title where the number gave no match.

The program was written with an AI model, which also read the gazette pages of 371 agreements and 160 decrees. 19 rows were checked by hand. The error rate of the coding has not been measured on a random sample.

Columns that begin with external_ come from treaty depositaries, partner governments and other published lists. They are filled for 201 agreements, and each one carries the address of its source.

Lenders and dates of the financing agreements were read from the titles by program. Column amount_source says where each amount comes from. 1,035 come from the title. 160 come from the first article of the decree. 53 come from the public loan lists of the Arab Fund, the OPEC Fund and the World Bank, and amount_source_url gives the address. Where a list and a gazette page were both read, the two amounts agreed.

## Why the trade notices end in 1970

The gazette printed its last standalone trade notice on 14 October 1970, for an agreement with Saudi Arabia. A search of the tables of contents from 1970 to 2025, run on 24 December 2026, returned no later notice. Trade agreements after that date were published by dahir and are in `data/agreements.csv`.

## Known limits

"No publication found" means that the search returned no publication for 297 agreements. The search relies on automatic text recognition, so a text may exist that it missed. An agreement is normally printed after ratification, so an absent text does not prove a failure to publish.

The list omits at least three investment treaties that UNCTAD records as in force: France (1975), Egypt (1976) and Gabon (1979). The Budapest Convention on Cybercrime was also missing from the official tables of contents and was added by hand.

Links between approval and publication are weaker before 1990. For laws approved from 1979 to 1989, the full text search by law number confirmed 15 of 36 publications.

68 agreements have no signature date because the printed title gives none. One trade notice (MA0020) names no partner.

84 published agreements have no publication act number. All but one appeared in the conventions edition, whose table of contents does not give it.

UNCTAD data come from a copy of its list archived in February 2023. The OECD list names partners only, so each partner is matched to its latest published tax treaty.

41 financing agreements have no amount. The decree itself prints none, and no public list was matched. They are mostly loans from the United States in the 1960s, French credits from 1995 to 1999, debt restructurings and hedging contracts.

The amount is the sum approved by the decree. Part of a loan may be cancelled later, so lender statistics on net amounts can be lower.

Completeness of the financing agreements was tested in three ways. All 232 World Bank loans and guarantees to Morocco signed from 1962 to 2025 have a decree in the table. Of 401 decrees on foreign financing found in the Arabic edition with the words for loan and guarantee, 392 were already in the table and 9 were added. The Arab Fund and the Kuwait Fund list 114 loans to Morocco, and 8 of them have no decree in the table: three motorway loans and an irrigation loan of 1992 to 1995, a flood repair loan of 1990, a power grid loan of 1994, and loans for dams of 1979 and 1989.

The official tables of contents omit some decrees. Decree n° 2-92-272 was found only because it is printed next to another one. Runs of loan decrees leave 83 other numbers unaccounted for. A full text search of 67 of them, each within its own issue, found one decree, on another subject. The other 16 were not searched, so an omitted loan is still possible. Six decrees are listed only in the Arabic edition, and their French titles are translations.

Some acts authorise a loan that a later act approves, so the number of rows is higher than the number of loans. Loans to cities and domestic loans are excluded. Three State loans approved or published by dahir (MA0261, MA0565, MA0616) are in `data/agreements.csv`.

## Conventions

Dates are in year, month, day order. An empty cell means that the information does not apply or was not found. Act numbers carry the prefix n° so that spreadsheet programs do not turn them into dates.

Titles are in French, as printed. Column title_fr corrects recognition errors and drops the opening words of the dahir. Column title_fr_gazette keeps the title as collected, in Arabic for six financing agreements.

USSR and Russia share one label, as do Czechoslovakia and Czechia. Mauritania, Sudan and the North African states are counted with the Arab world.

## Citation

Mouhajir, Souheil (2026). Maghreb Commitments Database: Morocco, 1956 to 2025. Version 1.2. Dataset.

## Licence

Creative Commons Attribution 4.0 International, https://creativecommons.org/licenses/by/4.0/. The licence covers the selection and coding. The titles are quoted from the official gazette of Morocco.
