# SMM Price Index

Monthly price data for social media marketing (SMM) panel services: lowest, median and quartile prices per 1,000 for 16 common service types on Instagram, TikTok, YouTube, Facebook, X (Twitter), Telegram and Spotify.

**Disclosure:** this data is published by the team behind [TarantulaSMM](https://tarantulasmm.com) and covers our own public prices only. It is not an average of the whole market.

## Editions

| Month | Prices checked on | Data | Article |
|---|---|---|---|
| December 2026 | 2026-12-19 | [data/2026-12.csv](data/2026-12.csv) | [SMM Price Index: December 2026](https://tarantulasmm.wordpress.com/2026/12/19/smm-price-index-december-2026/) |

## December 2026, US dollars per 1,000

| Platform | Service | Services counted | Lowest | Median | Middle half of prices |
|---|---|---|---|---|---|
| Instagram | Followers | 30 | $1.94 | $4.19 | $3.41–$5.36 |
| Instagram | Likes | 42 | $0.14 | $0.43 | $0.31–$0.56 |
| Instagram | Views | 24 | $0.002 | $0.017 | $0.004–$0.13 |
| TikTok | Followers | 22 | $1.36 | $3.26 | $2.07–$4.20 |
| TikTok | Likes | 62 | $0.082 | $0.98 | $0.73–$1.45 |
| TikTok | Views | 66 | $0.038 | $0.088 | $0.083–$0.11 |
| YouTube | Subscribers | 18 | $5.81 | $40.63 | $34.28–$47.98 |
| YouTube | Views | 76 | $0.37 | $1.77 | $1.36–$2.82 |
| YouTube | Likes | 40 | $0.60 | $3.07 | $1.38–$3.74 |
| Facebook | Page/profile followers | 65 | $0.34 | $1.03 | $0.56–$1.60 |
| Facebook | Post likes | 21 | $0.21 | $0.72 | $0.30–$1.50 |
| X (Twitter) | Followers | 35 | $1.36 | $11.23 | $4.84–$22.42 |
| X (Twitter) | Likes | 12 | $2.98 | $3.93 | $3.61–$5.69 |
| Telegram | Members | 48 | $0.12 | $0.72 | $0.54–$1.41 |
| Telegram | Post views | 23 | $0.005 | $0.095 | $0.020–$0.27 |
| Spotify | Plays | 7 | $0.45 | $0.89 | $0.63–$1.14 |

"Middle half" runs from the 25th to the 75th percentile.

## Columns in the CSV

| Column | Meaning |
|---|---|
| `date` | Day the prices were checked |
| `platform`, `service_type` | The service group |
| `services_counted` | Number of services in the group |
| `lowest_usd_per_1000`, `highest_usd_per_1000` | Cheapest and most expensive service |
| `p25_usd_per_1000`, `median_usd_per_1000`, `p75_usd_per_1000` | 25th percentile, median and 75th percentile |
| `with_refill_count`, `with_refill_median` | Services whose name states a refill |
| `no_refill_count`, `no_refill_median` | Services whose name states no refill or no guarantee |

An empty median means the group has no service of that kind. Services that don't mention refill are counted only in `services_counted` and the price columns.

## Method

- **Source:** the public [TarantulaSMM service list](https://tarantulasmm.com/services), 2,766 services on December 19, 2026.
- **Included:** 591 services in 16 groups.
- **Left out:** country-targeted services, packages, live stream services, website traffic, and services that combine two actions.
- **Limits:** these are listed prices, not a measure of quality or results. Some groups are small, so one price change can move their median.

## Use the data

```python
import csv

with open("data/2026-12.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row["platform"], row["service_type"], row["median_usd_per_1000"])
```

If you cite these numbers, please link to this repository or the article.
