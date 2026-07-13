# API / cURL — Open Food Facts Scraper

Call the hosted [Open Food Facts Scraper](https://apify.com/logiover/open-food-facts-scraper) over the Apify REST API. Replace `YOUR_TOKEN` with the token from **Apify Console → Settings → Integrations**.

## Run and get results in one request (recommended)

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~open-food-facts-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "search",
    "categories": ["breakfast-cereals"],
    "maxResults": 200
  }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~open-food-facts-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "search", "categories": ["yogurts"], "maxResults": 200 }' \
  -o food.csv
```

## Look up nutrition by barcode

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~open-food-facts-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "product",
    "barcodes": ["3017620422003", "5449000000996"]
  }'
```

## Filter to a country and sort

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~open-food-facts-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "search",
    "categories": ["soft-drinks"],
    "countries": ["united-kingdom"],
    "sortBy": "unique_scans_n",
    "maxResults": 300
  }'
```

## Start an async run (for large jobs)

```bash
# 1. Start
curl -X POST "https://api.apify.com/v2/acts/logiover~open-food-facts-scraper/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "mode": "category", "categories": ["cheeses"], "maxResults": 0 }'
# → { "data": { "id": "RUN_ID", "defaultDatasetId": "DATASET_ID", ... } }

# 2. Poll status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_TOKEN"

# 3. Fetch items when SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=json"
```

## Export an existing dataset in any format

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?format=csv&token=YOUR_TOKEN"  -o food.csv
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?format=xlsx&token=YOUR_TOKEN" -o food.xlsx
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?format=jsonl&token=YOUR_TOKEN" -o food.jsonl
```

---

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/open-food-facts-scraper
