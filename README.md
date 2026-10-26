# bnb-cashier-tests

The raw numbers behind the BNB casino test on [bnb-casinos.net](https://bnb-casinos.net/). One tester, ten casinos, the same 0.1 BNB into each over BNB Smart Chain (BEP-20), then one withdrawal and one support question. Test run 23–25 October 2026.

I spent eight years in payments QA keeping two records of every payment and looking for the spot where they disagree. Here the two records are the casino cashier and BscScan, and this repo is my side of the ledger.

## Files

- `test-2026-10.csv` — one row per casino: deposit, credit time, balance currency, network label, floors, fees, the three payout timestamps, what arrived, documents, support, account brakes
- `scores-2026-10.csv` — all seventy scores (ten casinos, seven checks) with the one line I wrote next to each
- `test-2026-10.json` — everything above in one file, plus the support answers word for word

## The ten, by stars

| Place | Casino | Stars | Payout took | Casino held it | Balance kept in |
|---|---|---|---|---|---|
| 1 | Winna | 8.44 | 4 min | 4 min | BNB |
| 2 | Jack | 8.29 | 12 min | 11 min | BNB |
| 3 | BitStarz | 8.26 | 7 min | 6 min | USD |
| 4 | mBit | 7.85 | 11 min | 9 min | BNB |
| 5 | Bets.io | 7.35 | 25 min | 22 min | BNB |
| 6 | Vave | 7.29 | 21 min | 20 min | BNB |
| 7 | Cybet | 7.26 | 16 min | 14 min | BNB, dollar display |
| 8 | Rainbet | 7.25 | 8 min | 7 min | USD |
| 9 | Qzino | 7.24 | 18 min | 16 min | BNB |
| 10 | Thunderpick | 7.04 | 37 min | 34 min | EUR (Ireland) |

Payout time runs from pressing Withdraw to the transfer showing on BscScan. Almost all of it is the casino's own queue: BNB Smart Chain itself finalises a transfer in a couple of seconds.

## How the stars are counted

Seven checks, each scored 1 to 10 in quarter steps, then a weighted average:

- BEP-20 Handling — 20%
- Payout Clock — 20%
- Floors & Fees — 15%
- Rules & Papers — 15%
- Bonus Reality — 10%
- Lobby & Book — 10%
- Desk & Brakes — 10%

A casino needs 7.00 or more to be listed. The full method is on [How I Test](https://bnb-casinos.net/how-we-test/).

## Notes on the data

- Times are my local time in Ireland, to the minute, as I wrote them down. A zero-minute chain step means the transfer was final inside the same minute.
- BNB amounts are rounded to four decimals, network fees below 0.0001 BNB are given as they were.
- Dollar figures use 1 BNB = $738.75, the CoinGecko close for 23 October 2026.
- Network labels, floors and account brakes were checked against the cashier screens on 25 October 2026. Where the support chat said something else, the cashier wins and the review says so.
- No bonus was taken during the test. No casino saw these numbers before they were published.
- Some buttons on the site are affiliate links. That doesn't change a single number here.

## Using it

Data is free to reuse under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Keep the test date with any number you quote, because cashiers change.

— Bardo Lindqvist · [bnb-casinos.net/about](https://bnb-casinos.net/about/)
