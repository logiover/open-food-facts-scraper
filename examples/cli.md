# Apify CLI — Open Food Facts Scraper

Run the [Open Food Facts Scraper](https://apify.com/logiover/open-food-facts-scraper) from your terminal. These snippets **call the hosted Actor** — there is no scraper source code to install.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from Apify Console → Settings → Integrations
```

## Browse popular products (empty input)

```bash
apify call logiover/open-food-facts-scraper
```

## Search a category with brand + country filters

```bash
apify call logiover/open-food-facts-scraper --input '{
  "mode": "search",
  "categories": ["breakfast-cereals", "muesli"],
  "brands": ["Kellogg'\''s"],
  "countries": ["united-states"],
  "maxResults": 1000
}'
```

## Look up products by barcode

```bash
apify call logiover/open-food-facts-scraper --input '{
  "mode": "product",
  "barcodes": ["3017620422003", "5449000000996", "7613036020328"]
}'
```

## Browse a single category, sorted by popularity

```bash
apify call logiover/open-food-facts-scraper --input '{
  "mode": "category",
  "categories": ["chocolates"],
  "sortBy": "popularity_key",
  "maxResults": 500
}'
```

## Use an input file

```bash
cat > input.json <<'JSON'
{
  "mode": "search",
  "categories": ["yogurts"],
  "countries": ["france"],
  "maxResults": 800
}
JSON

apify call logiover/open-food-facts-scraper --input-file input.json
```

## Export a dataset to CSV via the API

```bash
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?format=csv&token=YOUR_TOKEN" -o food.csv
```

---

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/open-food-facts-scraper
