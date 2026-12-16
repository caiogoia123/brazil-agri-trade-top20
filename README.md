# Brazil agri trade: top 20 products

A Power BI report on the farm and food products Brazil exports and imports. It ranks the top 20 products by tonnes, shows where they go and where they come from, and compares each year with the one before. The data comes straight from the Comex Stat API.

Em português: [README.pt-BR.md](README.pt-BR.md)

![Exports page](docs/exportacao.png)

![Imports page](docs/importacao.png)

## What the report shows

There are two pages, exports and imports, with the same layout:

- tonnes, FOB value and the share of the top 20 products, next to the two previous years
- the top 20 products by tonnes, with the change from the previous year
- tonnes by month for the last three years
- partner countries and the four agri sections

You can filter by year and by country. The 27 EU countries count as one partner, "União Europeia".

## A few numbers (January to November 2026)

- Soybeans are almost half of the exported tonnage: 110.4 of 226.5 million tonnes. China buys 38% of all exported tonnes.
- Wheat is 35% of the imported tonnes, and Argentina and Paraguay supply 69% of them.
- The top 20 products are 97% of exported tonnes but only 87% of imported tonnes. Imports are spread over more products.

## Data

- Source: the Comex Stat API (`api-comexstat.mdic.gov.br`), published by Secex, Brazil's foreign trade secretariat. It is public and needs no key.
- Scope: HS sections I to IV (animal products, vegetable products, fats and oils, and food industry products, which include beverages and tobacco). That is food and farm goods, not the wider "agribusiness" used by the Ministry of Agriculture, which also counts pulp, cotton, leather and wood. Ethanol shows up because the HS puts it in chapter 22, inside section IV.
- Period: January 2024 to November 2026, the last month published. 2026 is compared with January to November 2025, not with the full year.
- Value is FOB in US dollars. Weight is net kg, shown in tonnes.

## How it's built

- Power Query calls the API once per flow and year (six calls) and builds the fact table `Comex`. It is the only table that touches the API.
- The other tables are DAX calculated tables built from `Comex`.
- The project is saved as `.pbip`, so the model (TMDL) and the report (PBIR) are plain text in git.

## Data model

A star schema: one fact table, three dimension tables and one small helper table.

![Data model](docs/modelo-dados-en.png)

- `Comex` has one row per flow, month, product (HS4) and country, with the FOB value and the net weight in kg. All its columns are hidden except `FLUXO`, so the visuals use the dimension tables and the measures.
- `Produto` has one row per HS4 code found in `Comex`, with a short name (`PRODUTO_CURTO`), the HS chapter and the section (I to IV).
- `País` has one row per country. `PARCEIRO` turns the 27 EU members into "União Europeia" and keeps the other names. `BLOCO` tags the EU and Mercosur.
- `Calendário` has one row per day from January 2024 to December 2026 and is marked as the date table. Month names sort by month number. Auto date/time is off.
- `Anos` only holds the years. It has no relationship on purpose: it is the axis of the small year columns on the KPI cards and the series of the monthly chart, so every year stays visible while the year filter decides which one is highlighted.

The relationships are many-to-one and filter in one direction, from the dimension to the fact table.

The measures sit in `Comex`, grouped in folders: `Valores` (tonnes, FOB, US$/t), `Comparação` (previous year over the same months, and the % change), `Top 20` (share of the top 20 products, share of tonnes), `Mini-colunas` (values per year for the KPI columns and the line chart, plus the highlight color) and `Textos` (labels such as "+3,4% vs 2025" and "Dados até novembro de 2026").

## How to open it

1. Install Power BI Desktop (free).
2. Open `powerbi/Painel.pbip`.
3. Click Refresh. The data cache is not in the repo, so the report stays empty until the first refresh. If Power BI asks how to connect to the API, choose Anonymous.
4. To load another year, change the `AnoFinal` parameter in Power Query.

## Things I ran into

- The API returns every column as text. Converting with the "en-US" locale stops the decimal point from being read as a thousands separator.
- The section filter only accepts Roman numerals. Sending "01" returns an empty list and no error.
- Some rows have Brazil itself as the partner country, and some have zero value and zero weight. I removed both (771 and 38 rows in the 2024 exports).
- A few product descriptions contain a non-breaking space, which breaks text matching. The short product names clean it up.
- The current year is always partial, so every comparison uses the same months of the previous year.
