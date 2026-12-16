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

- Power Query calls the API once per flow and year (six calls) and builds the fact table `Comex`: month, product (HS4), country, FOB and kg.
- `Produto`, `País`, `Calendário` and `Anos` are DAX calculated tables. `Produto` adds short product names and `País` groups the EU countries.
- DAX measures cover tonnes, FOB, the change against the same months of the previous year, and the top 20 share.
- The project is saved as `.pbip`, so the model (TMDL) and the report (PBIR) are plain text in git.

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
