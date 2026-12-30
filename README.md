---
pretty_name: Deep Stack AI Market
language:
- en
tags:
- llm
- inference
- pricing
- openrouter
- time-series
configs:
- config_name: prices
  default: true
  data_files:
  - split: train
    path: data/prices.csv
- config_name: indexes
  data_files:
  - split: train
    path: data/indexes.csv
---

# Deep Stack AI Market

Compare **LLM API prices** and estimate what a workload costs across models. Deep Stack records advertised OpenRouter rates daily, starting on 24 December 2026. Both CSV files use UTC dates. The Hugging Face `train` split contains the complete time series for each configuration.

**What does a million chat requests cost?** On 30 December 2026 the median for 319 eligible listings was $1.80 per 1,000 requests. At that rate, one million requests would cost $1,800. This example assumes 2,000 input tokens and 500 output tokens per call, with no cache hits. Actual costs depend on the model and routing.

[Estimate your bill](https://ds.agency/tools/llm-cost?utm_source=github&utm_medium=dataset&utm_campaign=quickstart) · [Explore the dashboard](https://ds.agency/market/dashboard?utm_source=github&utm_medium=dataset&utm_campaign=quickstart) · [Compare two models](https://huggingface.co/spaces/ds-agency/ai-cost-compare)

## Choose a file

| Question | Download CSV | Hugging Face config |
|---|---|---|
| What did a specific listing cost on a given date? | [Model prices](https://raw.githubusercontent.com/ds-agency/ai-market-data/main/data/prices.csv) | `prices` |
| How did typical workload costs change? | [Daily indexes](https://raw.githubusercontent.com/ds-agency/ai-market-data/main/data/indexes.csv) | `indexes` |

[GitHub](https://github.com/ds-agency/ai-market-data) · [Hugging Face](https://huggingface.co/datasets/ds-agency/ai-market-data) · [Examples](#examples) · [Reuse by file](#reuse)

## Quick start without a clone

Run this with Python 3 to calculate the latest median bill for a million chat requests. Change the request count to match your own volume.

```python
import csv
from decimal import Decimal
from urllib.request import urlopen

requests = 1_000_000
url = "https://raw.githubusercontent.com/ds-agency/ai-market-data/main/data/indexes.csv"
with urlopen(url, timeout=20) as response:
    rows = csv.DictReader(response.read().decode("utf-8").splitlines())
    latest = max(rows, key=lambda row: row["date_utc"])
bill = Decimal(latest["inference_value"]) * requests / 1000
print(latest["date_utc"], f"USD {bill:,.2f}")
```

With the Hugging Face `datasets` package, load either configuration directly.

```python
from datasets import load_dataset
prices = load_dataset("ds-agency/ai-market-data", "prices", split="train")
print(prices[-1])
```

## Daily market snapshot

![Daily medians for inference cost, coding cost, blended token price and context length](market.svg)

Each chart shows up to 30 daily observations. The counts refer to the latest snapshot. Each panel uses its own scale. Missing days break the line.

[Interactive charts](https://ds.agency/indexes) · [Download the series](data/indexes.csv) · [Hugging Face dataset](https://huggingface.co/datasets/ds-agency/ai-market-data)

## Rates

[prices.csv](data/prices.csv) has one row per UTC snapshot date and OpenRouter listing ID. Input, output and cached input prices use USD per million tokens. The request fee is USD per call. Context is in tokens. Blank fields indicate unavailable values. Zero denotes a reported zero rate. Rolling aliases may change underlying models. An absent listing on a date does not establish that the provider retired it.

## Indexes

[indexes.csv](data/indexes.csv) reports the median and eligible listing count for each metric. Eligible models have positive input and output rates, known context, no leading tilde or colon variant, and sufficient context for the selected workload.

| Metric | Definition |
|---|---|
| inference | USD per 1,000 calls with 2,000 input and 500 output tokens per call |
| coding | USD per simulated task with 20 calls of 4,000 input and 3,000 output tokens |
| price | USD per million tokens at a 75% input and 25% output mix |
| context | Advertised context length in tokens |

Inference and coding include fixed request fees without cache discounts. The price metric excludes fixed request fees. The set of eligible listings can change day to day. These estimates do not measure answer quality, throughput or actual bills.

## Examples

For 1,000 uncached chat calls, multiply the input rate by 2 and the output rate by 0.5, then add 1,000 times the per-request fee.

Run these examples from the repository root. Each returns the latest median inference cost in USD per 1,000 calls.

### Python 3

```python
import csv
with open("data/indexes.csv", encoding="utf-8", newline="") as file:
    latest = max(csv.DictReader(file), key=lambda row: row["date_utc"])
print(latest["date_utc"], latest["inference_value"])
```

### JavaScript (Node.js)

```js
const { readFileSync } = require("node:fs");
const lines = readFileSync("data/indexes.csv", "utf8").trim().split(/\r?\n/);
const [date, cost] = lines.at(-1).split(",");
console.log(date, Number(cost));
```

### DuckDB

```sql
SELECT date_utc, inference_value
FROM read_csv_auto('data/indexes.csv')
ORDER BY date_utc DESC LIMIT 1;
```

## Reuse

Deep Stack releases its own calculated indexes, chart and explanatory text under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The code examples use MIT. The dedication excludes `data/prices.csv` and third-party rights. See [terms by file](https://github.com/ds-agency/ai-market-data/blob/main/LICENSE.md).

Deep Stack records daily UTC snapshots of the [OpenRouter catalog](https://openrouter.ai/api/v1/models). See the [methodology and charts](https://ds.agency/indexes) and [public API](https://ds.agency/api).

Suggested citation: Deep Stack, *AI Market*, observation date and model ID or index name, https://ds.agency/indexes. [Citation metadata](https://github.com/ds-agency/ai-market-data/blob/main/CITATION.cff).
