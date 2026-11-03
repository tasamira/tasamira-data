# Tasamira open data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23933050.svg)](https://doi.org/10.5281/zenodo.23933050)

Archived on Zenodo: https://doi.org/10.5281/zenodo.23933050

Datasets behind the research published on [tasamira.com](https://www.tasamira.com/). Every value is an official exchange rate published by a central bank; each row links to the central bank source it was read from.

Snapshot date: **3 November 2026**. All values were retrieved and re-checked against the central bank sources on 2026-11-03.

## Datasets

| File | Study | Rows |
|---|---|---|
| [`kz-tenge-exchange-rate-12-months-2026-11-03.csv`](kz-tenge-exchange-rate-12-months-2026-11-03.csv) | [Курс тенге за год](https://www.tasamira.com/kz/issledovaniya/kurs-tenge-za-god/) (Russian): the tenge against the US dollar over 12 months, compared with 16 central banks; also KZT per EUR, RUB and CNY | 124 |
| [`es-euro-dollar-exchange-rates-12-months-2026-11-03.csv`](es-euro-dollar-exchange-rates-12-months-2026-11-03.csv) | [Evolución del euro y el dólar en 12 meses](https://www.tasamira.com/es/estudios/evolucion-euro-dolar-12-meses/) (Spanish): price of the US dollar and the euro in 16 national currencies over 12 months | 116 |

Both files cover the window from 30 October 2025 to 3 November 2026. The same tables, with the full methodology and limitations, are on the study pages.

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

Example: `2026-11-03,KZT,USD,453.64,latest,...` means 1 US dollar = 453.64 tenge on 3 November 2026 (National Bank of Kazakhstan).

Notes on the data:

- **EUR per USD.** The ECB publishes US dollars per 1 euro (1.1514 on 2025-11-03, 1.1179 on 2026-11-03). The rows with `currency=EUR, base=USD` hold 1 / ECB rate.
- **DKK.** Danmarks Nationalbank publishes kroner per 100 units; the rows are converted to 1 unit.
- **Dates differ by a day or two between currencies.** If no rate was published on the target date (weekend or holiday), the previous published day is used. For MXN the year-ago and latest rates are dated 30 October 2025 and 30 October 2026, as on the study pages.
- **Percentage change** used in the studies is `(latest / year_ago − 1) × 100`.
- Central banks set rates in different ways (official rate for the date, weighted bank average, central rate, indicative rate). Compare changes over the year, not rate levels between countries. Central bank rates are not the rates offered by banks or exchange offices.
- Not included: PHP (the BSP website does not allow automated collection), UZS and PEN (the Central Bank of Uzbekistan and BCRP websites did not answer automated requests on 3 November 2026). COP and VND have no official rate against the euro, so they appear only against the US dollar.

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

Tasamira (2026). *Central bank exchange rates over 12 months: tenge, euro and US dollar against 16 currencies (snapshot 2026-11-03)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.23933050

## License and attribution

The datasets are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. You may copy, share and adapt them for any purpose, including commercial use, provided you credit Tasamira.

Credit **"Tasamira, November 2026"** and link to the study page the data comes from:

> Source: Tasamira, "Курс тенге за год" (November 2026), based on central bank data. https://www.tasamira.com/kz/issledovaniya/kurs-tenge-za-god/

> Source: Tasamira, "Evolución del euro y el dólar en 12 meses" (November 2026), based on central bank data. https://www.tasamira.com/es/estudios/evolucion-euro-dolar-12-meses/

The underlying exchange rates are published by the central banks listed above; their own terms apply to data taken directly from them.

## Updates

Files are updated manually when a study is published or refreshed on tasamira.com. Each file name carries its snapshot date. This data is not a forecast and not advice on when to buy a currency.

Errors: hello@tasamira.com
