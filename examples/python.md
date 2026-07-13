# Python — Open Food Facts Scraper

Call the hosted [Open Food Facts Scraper](https://apify.com/logiover/open-food-facts-scraper) from Python with the official `apify-client`.

## Install

```bash
pip install apify-client
```

## Search a category

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/open-food-facts-scraper").call(run_input={
    "mode": "search",
    "categories": ["breakfast-cereals", "yogurts"],
    "maxResults": 500,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Got {len(items)} food products")
for p in items[:5]:
    print(p["product_name"], "| Nutri-Score", p["nutriscore_grade"], "| NOVA", p["nova_group"])
```

## Look up nutrition by barcode

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/open-food-facts-scraper").call(run_input={
    "mode": "product",
    "barcodes": ["3017620422003", "5449000000996"],
})

for p in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(p["code"], p["product_name"], p["energy_kcal_100g"], "kcal/100g")
```

## Nutri-Score distribution with pandas

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/open-food-facts-scraper").call(run_input={
    "mode": "search",
    "categories": ["soft-drinks"],
    "countries": ["united-states"],
    "maxResults": 1000,
})

df = pd.DataFrame(client.dataset(run["defaultDatasetId"]).iterate_items())
print(df["nutriscore_grade"].value_counts())
df.to_csv("soft_drinks.csv", index=False)
```

## Save everything to CSV

```python
import csv
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("logiover/open-food-facts-scraper").call(run_input={
    "mode": "category",
    "categories": ["cheeses"],
    "maxResults": 0,
})

rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
with open("food.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=rows[0].keys())
    writer.writeheader()
    writer.writerows(rows)
print(f"Saved {len(rows)} products to food.csv")
```

---

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/open-food-facts-scraper
