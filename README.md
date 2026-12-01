# Crypto Exchange Fee Schedules, December 2026

Published fees of 14 crypto exchanges in one long table: trading fees by tier, deposit, withdrawal and other fees. Every value was checked against the exchange's own fee page on 1 December 2026.

Exchanges: Binance.US, Bitfinex, Bitget, Bitrue, Coinbase, Crypto.com, eToro, Gemini, HTX, Kraken, KuCoin, MEXC, OKX, Poloniex.

## File
`crypto-exchange-fee-schedules-2026-12-01.csv`, 298 rows, one row per published fee value.

| Column | Meaning |
|---|---|
| row_id | Stable row number |
| exchange | Exchange name |
| section | Table heading on the Cryptsy source page |
| item | Tier, product or fee type |
| measure | Which value it is, for example "Maker Fee" or "Amount" |
| value | The fee as the exchange publishes it, as text ("0.10%", "$25 flat", "Free") |
| exchange_source_url | The exchange's own page the value was checked against |
| verified_on | Date of that check |
| cryptsy_page | Cryptsy page that covers this exchange |

## Method
1. Tables were read from Cryptsy's exchange fee pages .
2. Each value was checked against the exchange's own official fee or help page, with a headless browser.
3. Where the exchange shows a different value, the exchange's value is used. Rows that could not be confirmed on the exchange's own site were removed (listed with reasons in the project notes).
4. All corrections and a random sample of 40 confirmed rows were then re-checked by a second pass: no value was found wrong.

## Limits
- Fees change often; this is a snapshot dated 1 December 2026.
- Gate.io is not included: its fee page redirects to the Gate UK schedule.
- Coinbase has only 2 rows: most of its fee pages need a login.
- Crypto.com has only 2 rows (ACH): its other values were checked against the Crypto.com Exchange schedule, while the source page covers the Crypto.com App, so they were left out.
- Values are kept as published text, not converted to numbers.
- Region: pages were read from Europe; some exchanges show regional editions (OKX was read from its en-gb edition).

## Licence and citation
CC BY 4.0. Creator: Cryptsy. Source page: https://cryptsy.com/ (exchange fee pages listed in `cryptsy_page`).

## Updates
New versions are published as the fees change. Each version is dated in its file name.
