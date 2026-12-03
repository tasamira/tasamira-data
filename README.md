# Tasamira open data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23933049.svg)](https://doi.org/10.5281/zenodo.23933049)

Archived on Zenodo (all versions): https://doi.org/10.5281/zenodo.23933049

Datasets behind the research and reference pages on [tasamira.com](https://www.tasamira.com/). Every value is an official figure copied from its publisher (central banks, a statistics office); each row links to the source it was read from.

Latest snapshot date: **3 December 2026** (release of 2026-12-03, see below). Exchange-rate studies: snapshot **2 December 2026**. All values were retrieved on 2026-12-02 and each year-ago and latest value was re-read directly at the central bank source (the min and max rows come from the collected daily series). Earlier snapshot: 3 November 2026 (files kept below, Zenodo version 1: https://doi.org/10.5281/zenodo.23933050).

## Datasets

The files added in the 2026-12-03 release (policy rates, Spanish CPI, NBP table A, CLABE codes) are described in the section "New in the 2026-12-03 release" below.

| File | Study | Rows |
|---|---|---|
| [`kz-tenge-exchange-rate-12-months-2026-12-02.csv`](kz-tenge-exchange-rate-12-months-2026-12-02.csv) | [Курс тенге за год](https://www.tasamira.com/kz/issledovaniya/kurs-tenge-za-god/) (Russian): the tenge against the US dollar and the euro over 12 months, compared with 13 other central banks; also KZT per RUB and CNY | 112 |
| [`es-euro-dollar-exchange-rates-12-months-2026-12-02.csv`](es-euro-dollar-exchange-rates-12-months-2026-12-02.csv) | [Evolución del euro y el dólar en 12 meses](https://www.tasamira.com/es/estudios/evolucion-euro-dolar-12-meses/) (Spanish): price of the US dollar and the euro in 14 national currencies over 12 months | 104 |
| [`kz-tenge-exchange-rate-12-months-2026-11-03.csv`](kz-tenge-exchange-rate-12-months-2026-11-03.csv), [`es-euro-dollar-exchange-rates-12-months-2026-11-03.csv`](es-euro-dollar-exchange-rates-12-months-2026-11-03.csv) | Same studies, snapshot of 3 November 2026 (window 30 October 2025 to 3 November 2026, 16 currencies) | 124 / 116 |

The December files cover the window from 2 December 2025 to 2 December 2026. The study pages on tasamira.com may show an earlier snapshot date; the date of each page is on the page.

## Columns

| Column | Meaning |
|---|---|
| `date` | Date of the central bank rate (YYYY-MM-DD) |
| `currency` | ISO 4217 code of the currency the price is expressed in |
| `base` | ISO 4217 code of the currency being priced |
| `rate` | Units of `currency` per 1 unit of `base`, as published by the central bank (see `note` for the two conversions) |
| `observation` | `year_ago` — rate one year before the snapshot; `latest` — last published rate at the snapshot; `min_12m` / `max_12m` — lowest / highest published rate in the 12-month window |
| `central_bank` | Central bank that publishes the rate |
| `rate_type` | Which official rate it is |
| `source_url` | Central bank URL for that date where one exists, otherwise the central bank's exchange rate page |
| `retrieved_at` | Date the value was retrieved and checked at the source (YYYY-MM-DD) |
| `note` | Conversion applied, if any |

Example: `2026-12-02,KZT,USD,455.58,latest,...` means 1 US dollar = 455.58 tenge on 2 December 2026 (National Bank of Kazakhstan).

Notes on the data:

- **EUR per USD.** The ECB publishes US dollars per 1 euro (1.1646 on 2025-12-01, 1.0907 on 2026-12-01). The rows with `currency=EUR, base=USD` hold 1 / ECB rate.
- **DKK.** Danmarks Nationalbank publishes kroner per 100 units; the rows are converted to 1 unit.
- **Dates differ by a day or two between currencies.** If no rate was published on the target date (weekend or holiday), the previous published day is used. In the December files the latest rate is dated 1 December for EUR, DKK, CZK, MXN, ARS and PLN, 30 November for PEN and 27 November for RON; the other currencies are dated 2 December. Use the `date` column, not the snapshot date.
- **Percentage change** used in the studies is `(latest / year_ago − 1) × 100`.
- Central banks set rates in different ways (official rate for the date, weighted bank average, central rate, indicative rate). Compare changes over the year, not rate levels between countries. Central bank rates are not the rates offered by banks or exchange offices.
- Not included in the December files: PHP (the BSP website does not allow automated collection) and INR, KES, LKR, VND (the central bank pages could not be re-read automatically on 2 December 2026, so these currencies were left out rather than published unchecked). COP and VND have no official rate against the euro; COP appears only against the US dollar.

## Sources

| Currency | Central bank | Exchange rate page |
|---|---|---|
| COP | Banco de la República (Colombia) | https://www.banrep.gov.co/es/trm |
| KZT | National Bank of Kazakhstan | https://nationalbank.kz/ru/exchangerates/ezhednevnye-oficialnye-rynochnye-kursy-valyut |
| ZAR | South African Reserve Bank | https://www.resbank.co.za/en/home/what-we-do/statistics/key-statistics/selected-historical-rates |
| MYR | Bank Negara Malaysia | https://www.bnm.gov.my/exchange-rates |
| KES | Central Bank of Kenya | https://www.centralbank.go.ke/forex/ |
| MXN | Banco de México | https://www.banxico.org.mx/tipcamb/main.do?page=tip&idioma=sp |
| VND | State Bank of Vietnam | https://sbv.gov.vn/vi/t%E1%BB%B7-gi%C3%A1 |
| CZK | Czech National Bank | https://www.cnb.cz/cs/financni-trhy/devizovy-trh/kurzy-devizoveho-trhu/kurzy-devizoveho-trhu/ |
| EUR | European Central Bank | https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html |
| DKK | Danmarks Nationalbank | https://www.nationalbanken.dk/en/what-we-do/stable-prices-monetary-policy-and-the-danish-economy/exchange-rates |
| MDL | National Bank of Moldova | https://www.bnm.md/en/content/official-exchange-rates |
| INR | Reserve Bank of India / FBIL | https://www.rbi.org.in/scripts/ReferenceRateArchive.aspx |
| ARS | Banco Central de la República Argentina | https://www.bcra.gob.ar/PublicacionesEstadisticas/Evolucion_moneda.asp |
| PLN | Narodowy Bank Polski | https://nbp.pl/statystyka-i-sprawozdawczosc/kursy/ |
| RON | National Bank of Romania | https://www.bnr.ro/23988-cursurile-pietei-valutare-in-format-xml |
| LKR | Central Bank of Sri Lanka | https://www.cbsl.gov.lk/en/rates-and-indicators/exchange-rates/daily-indicative-exchange-rates |

## New in the 2026-12-03 release (Zenodo version 3): policy rates, inflation, FX tables, bank codes

Four additional CSV files, each row read from the publisher on 2026-12-03 and carrying `source`, `source_url` and `retrieved_at`. Values are copied as published; nothing is estimated or adjusted. A quarter of the rows (every 4th row of each file, 500 rows in total) was re-read from the publisher in a separate request: 500 matched, 0 differed.

| File | Rows | Coverage | Page on tasamira.com |
|---|---|---|---|
| [`es-cpi-2026-12-03.csv`](es-cpi-2026-12-03.csv) | 496 | Spain consumer price index, general and core, index (2025 = 100), monthly and annual rate, 2020-01 to 2026-11 | [/es/indices/ipc/](https://www.tasamira.com/es/indices/ipc/) |
| [`pl-nbp-policy-rates-2026-12-03.csv`](pl-nbp-policy-rates-2026-12-03.csv) | 393 | Narodowy Bank Polski interest rates with effective-from dates, 2001-12-01 to 2026-03-05 | [/pl/wskazniki/stopy-procentowe-nbp/](https://www.tasamira.com/pl/wskazniki/stopy-procentowe-nbp/) |
| [`pl-nbp-fx-a-2026-12-03.csv`](pl-nbp-fx-a-2026-12-03.csv) | 1008 | NBP table A mid rates for USD, EUR, CHF, GBP, 252 publication days each, 2025-12-03 to 2026-12-02 | [/pl/kursy-walut/](https://www.tasamira.com/pl/kursy-walut/) |
| [`mx-clabe-bank-codes-2026-12-03.csv`](mx-clabe-bank-codes-2026-12-03.csv) | 97 | SPEI participants in the Banxico catalog of 2026-12-02 with the 3-digit CLABE bank code | [/mx/validar-clabe/](https://www.tasamira.com/mx/validar-clabe/) |

### Columns (release 2026-12-03 files)

Common to all four: `source` (publisher), `source_url` (URL read for that row), `retrieved_at` (YYYY-MM-DD).

- `es-cpi`: `period` (YYYY-MM), `series` (`general` = Índice general; `core` = Subyacente, general index without unprocessed food and energy products), `measure` (`index_base2025`, `annual_rate_pct`, `monthly_rate_pct`), `value`, `status` (`final` or `provisional`), `ine_series_code` (INE Tempus series code).
- `pl-nbp-policy-rates`: `effective_from`, `rate_id` (`ref` reference, `lom` lombard, `dep` deposit, `red` rediscount, `dys` discount; `rowred`, `rorepo`, `rozwpw` required-reserve remuneration), `name_pl`, `name_en`, `rate_pct` (percent per year).
- `pl-nbp-fx-a`: `date` (effective date), `currency` (one unit of this currency), `quote` (PLN), `mid_pln_per_unit`, `table_no` (NBP table number, e.g. 234/A/NBP/2025).
- `mx-clabe-bank-codes`: `participant_key` (Banxico SPEI participant key), `clabe_bank_code` (last 3 digits of the key, equal to digits 1 to 3 of a CLABE), `name` (as listed by Banxico), `catalog_date`.

### Limits

- **es-cpi:** the November 2026 values are INE's provisional data (`status=provisional`) and will be revised; the core index for 2026-11 was not yet published. From 2020 the file uses the base-2025 series published by INE.
- **pl-nbp-policy-rates:** the history joins NBP's archive file and current file. A row exists only where a rate changed; a rate stays in force until the next row with the same `rate_id`. Reserve-remuneration ids appear only with their current value, NBP files hold no history for them.
- **pl-nbp-fx-a:** NBP mid rates are for information; they are not the rates banks or exchange offices offer. Table A has no rows on non-publication days.
- **mx-clabe-bank-codes:** a list of participants in Banxico's electronic payment receipt (CEP) service, not a legal register. Names are Banxico's short names; banks that left SPEI earlier are absent. The file does not validate a CLABE.
- All files were retrieved on 2026-12-03 from one machine. These are reference data, not a forecast and not financial advice.

### Source terms and attribution

Underlying data belongs to the publishers and is reused under their terms (checked 2026-12-03). Keep the attribution lines when you reuse the files.

| Source | Terms | Attribution to keep |
|---|---|---|
| INE (Spain), [reuse notice](https://www.ine.es/ss/Satellite?L=0&c=Page&cid=1254735849170&p=1254735849170&pagename=Ayuda%2FINELayout) | Commercial and non-commercial reuse allowed; do not distort the meaning; cite the source and the date of the last update | "Fuente: Sitio web del INE: www.ine.es" (or "Elaboración propia con datos extraídos del sitio web del INE: www.ine.es"); data read 2026-12-03 |
| NBP (Poland), [nbp.pl terms](https://static.nbp.pl/dokumenty/regulaminy/regulamin_nbppl_en.pdf), section 1 | Materials from nbp.pl may be used if the source and a link to www.nbp.pl are given and the content is not modified or distorted; no explicit open license | "Source: Narodowy Bank Polski, https://www.nbp.pl"; values are kept as published |
| Banxico (Mexico), [use policy](https://www.banxico.org.mx/footer-es/salvedad-politicas-uso-banco-.html) | General authorization to reproduce or use the published information; mention the source and Banxico's internet address | "Fuente: Banco de México, https://www.banxico.org.mx" |

The CC BY 4.0 license below applies to our compilation (selection, structure, column design, verification columns). It does not replace the publishers' terms for the underlying figures.

Suggested credit line: "Data: Fuente: Sitio web del INE: www.ine.es; NBP (www.nbp.pl); Banco de México (www.banxico.org.mx), compiled by Tasamira, snapshot 2026-12-03, CC BY 4.0."

## Cite as

Tasamira (2026). *Tasamira open data: central bank exchange rates, policy rates, Spanish CPI and Mexican CLABE bank codes (snapshot 2026-12-03)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23933049 (all versions; version 1, snapshot 2026-11-03: https://doi.org/10.5281/zenodo.23933050; version 2, snapshot 2026-12-02: https://doi.org/10.5281/zenodo.24774975; version 3, snapshot 2026-12-03: https://doi.org/10.5281/zenodo.24778818)

## License and attribution

The datasets are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. You may copy, share and adapt them for any purpose, including commercial use, provided you credit Tasamira.

Credit **"Tasamira, December 2026"** and link to the study page the data comes from:

> Source: Tasamira, "Курс тенге за год" (December 2026), based on central bank data. https://www.tasamira.com/kz/issledovaniya/kurs-tenge-za-god/

> Source: Tasamira, "Evolución del euro y el dólar en 12 meses" (December 2026), based on central bank data. https://www.tasamira.com/es/estudios/evolucion-euro-dolar-12-meses/

The underlying figures are published by the central banks and statistics offices named above; their own terms apply to data taken directly from them. The full CC BY 4.0 text is in [`LICENSE`](LICENSE).

## Updates

Files are updated manually when a study or reference page is published or refreshed on tasamira.com. Each file name carries its snapshot date. This data is not a forecast and not advice on when to buy a currency or take a financial product.

Errors: hello@tasamira.com
