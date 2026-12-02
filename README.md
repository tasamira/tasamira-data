# Tasamira open data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23933049.svg)](https://doi.org/10.5281/zenodo.23933049)

Archived on Zenodo (all versions): https://doi.org/10.5281/zenodo.23933049

Datasets behind the research published on [tasamira.com](https://www.tasamira.com/). Every value is an official exchange rate published by a central bank; each row links to the central bank source it was read from.

Latest snapshot date: **2 December 2026**. All values were retrieved on 2026-12-02 and each year-ago and latest value was re-read directly at the central bank source (the min and max rows come from the collected daily series). Earlier snapshot: 3 November 2026 (files kept below, Zenodo version 1: https://doi.org/10.5281/zenodo.23933050).

## Datasets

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
| COP | Banco de la República (Colombia) | https://www.banrep.gov.co/es/estadisticas/trm |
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

## Cite as

Tasamira (2026). *Central bank exchange rates over 12 months: tenge, euro and US dollar against national currencies (snapshot 2026-12-02)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23933049 (all versions; version 1, snapshot 2026-11-03: https://doi.org/10.5281/zenodo.23933050)

## License and attribution

The datasets are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. You may copy, share and adapt them for any purpose, including commercial use, provided you credit Tasamira.

Credit **"Tasamira, December 2026"** and link to the study page the data comes from:

> Source: Tasamira, "Курс тенге за год" (December 2026), based on central bank data. https://www.tasamira.com/kz/issledovaniya/kurs-tenge-za-god/

> Source: Tasamira, "Evolución del euro y el dólar en 12 meses" (December 2026), based on central bank data. https://www.tasamira.com/es/estudios/evolucion-euro-dolar-12-meses/

The underlying exchange rates are published by the central banks listed above; their own terms apply to data taken directly from them.

## Updates

Files are updated manually when a study is published or refreshed on tasamira.com. Each file name carries its snapshot date. This data is not a forecast and not advice on when to buy a currency.

Errors: hello@tasamira.com
