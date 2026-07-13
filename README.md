# Open Food Facts Scraper — Nutrition, Barcode, Nutri-Score & Food Labels

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00b0ff?logo=apify&logoColor=white)](https://apify.com/logiover/open-food-facts-scraper)
[![Run on Apify](https://img.shields.io/badge/▶️_Run_on_Apify-Try_for_free-2ecc71)](https://apify.com/logiover/open-food-facts-scraper)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

**▶️ [Run Open Food Facts Scraper on Apify](https://apify.com/logiover/open-food-facts-scraper)** — no API key, no login, thousands of food-product records per run.

> 📄 This repository is **documentation only**. The scraper runs as a hosted Actor on the Apify platform — nothing to install, no code to maintain. Click **Run on Apify** above to start.

---

## What is the Open Food Facts Scraper?

The **Open Food Facts Scraper** extracts **food product data, nutrition facts, Nutri-Score grades, NOVA processing groups, ingredient lists, and allergen labels** from the world's largest open food database — over three million products. Search by **category** (breakfast cereals, cheeses, yogurts, chocolates, beverages), filter by **brand** or **country**, or look products up directly by **barcode (EAN/UPC)**.

There is **no API key, no login, and no rate-limit hassle**. Leave the input empty and the Actor browses popular products; add a category and it paginates to **thousands of food products** in one run. Every row is structured JSON you can export to CSV, Excel, JSON, or Google Sheets in a click.

Use it to build a **free nutrition database**, run **diet and ultra-processed-food analysis**, compare **Nutri-Score distributions across brands and countries**, or enrich a grocery / recipe app with real per-100g nutrition values — all without writing or maintaining a scraper.

## What you get (output fields)

One structured row per food product, with these fields:

| Field | Description |
|---|---|
| `code` | Product barcode (EAN/UPC) |
| `product_name` | Full product name |
| `brands` | Brand name(s) |
| `categories` | Product category tags |
| `quantity` | Package size (e.g. "500 g") |
| `nutriscore_grade` | Nutri-Score letter grade: a, b, c, d, e |
| `nova_group` | NOVA food-processing group 1–4 |
| `energy_kcal_100g` | Energy (kcal) per 100 g |
| `fat_100g` | Fat (g) per 100 g |
| `saturated_fat_100g` | Saturated fat (g) per 100 g |
| `carbohydrates_100g` | Carbohydrates (g) per 100 g |
| `sugars_100g` | Sugars (g) per 100 g |
| `fiber_100g` | Fiber (g) per 100 g |
| `salt_100g` | Salt (g) per 100 g |
| `sodium_100g` | Sodium (g) per 100 g |
| `proteins_100g` | Proteins (g) per 100 g |
| `ingredients_text` | Full ingredients list |
| `allergens` | Allergen tags |
| `ecoscore_grade` | Eco-Score environmental grade |
| `labels` | Quality/certification labels (organic, vegan, fair-trade…) |
| `countries` | Countries where the product is sold |
| `image_url` | Front image URL |
| `url` | Direct Open Food Facts product page URL |

## Use cases

- **Build a free nutrition database** — bulk-download an entire category (all yogurts, all breakfast cereals) with per-100g macros for research or an app back-end.
- **Ultra-processed food analysis** — filter by `nova_group == 4` to study ultra-processing across a market or brand portfolio.
- **Nutri-Score benchmarking** — compare the distribution of Nutri-Score grades across brands or countries to surface health patterns.
- **Diet & allergen tools** — power calorie counters, macro trackers, and allergen-warning features with real ingredient and `allergens` data.
- **Grocery / delivery app enrichment** — pass a barcode list and back-fill nutrition facts, images, and ingredients for an existing catalogue.
- **Organic / vegan / gluten-free lists** — build filtered product sets using the `labels` field for clean-label marketing or research.
- **Public-health & journalism** — quantify additive use, sugar content, or ultra-processed prevalence for reporting and advocacy.

## Quick start — 4 ways to run

### 1. Apify Console (no code)

1. Open the Actor: **[apify.com/logiover/open-food-facts-scraper](https://apify.com/logiover/open-food-facts-scraper)**.
2. Click **Try for free**.
3. Leave the input empty to browse popular products, or set a **category** (e.g. `breakfast-cereals`) and click **Start**.
4. When the run finishes, open the **Dataset** tab and **Export** to CSV, Excel, or JSON.

An empty input already returns a large batch of products — great for a first look.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/open-food-facts-scraper --input '{
  "mode": "search",
  "categories": ["breakfast-cereals", "muesli"],
  "brands": ["Kellogg's"],
  "countries": ["united-states"],
  "maxResults": 1000
}'
```

### 3. API / cURL

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~open-food-facts-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "search",
    "categories": ["yogurts"],
    "maxResults": 200
  }'
```

`run-sync-get-dataset-items` runs the Actor and returns dataset items directly. Get your token from **Apify Console → Settings → Integrations**.

### 4. Apify client (JavaScript & Python)

**JavaScript**

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/open-food-facts-scraper').call({
  mode: 'search',
  categories: ['breakfast-cereals', 'yogurts'],
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items[0].product_name, items[0].nutriscore_grade);
```

**Python**

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/open-food-facts-scraper").call(run_input={
    "mode": "search",
    "categories": ["chocolates"],
    "maxResults": 500,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["product_name"], item["nutriscore_grade"], item["nova_group"])
```

More detailed examples live in [`examples/`](./examples): [CLI](./examples/cli.md) · [API / cURL](./examples/api-curl.md) · [JavaScript](./examples/javascript.md) · [Python](./examples/python.md).

## Input

All inputs are **optional** — an empty input browses popular products.

| Input | Type | Description |
|---|---|---|
| `mode` | select | `search` (by category/brand/country — default), `product` (by barcode list), or `category` (browse a category) |
| `categories` | array of strings | Category slugs, e.g. `breakfast-cereals`, `cheeses`, `yogurts`, `chocolates`, `beverages` |
| `brands` | array of strings | Brand filters, e.g. `Nestlé`, `Kellogg's` (search mode) |
| `countries` | dropdown (multi) | Country filters, e.g. `united-states`, `france`, `germany` (search mode) |
| `barcodes` | array of strings | EAN/UPC barcodes to fetch directly (product mode) |
| `sortBy` | dropdown | Popularity (most scanned), Product name A–Z, Newest, Recently modified, Nutri-Score, NOVA group, or Scan count |
| `maxResults` | integer | Maximum products per category/search; `0` = unlimited. Default `500` |
| `proxyConfiguration` | proxy | Apify Proxy configuration — automatic default works well |

**Modes at a glance:** **search** combines category + brand + country filters with sorting; **product** resolves a known barcode list one-to-one; **category** browses a single category efficiently.

## Output

Each dataset item is a single food product. Realistic sample:

```json
{
  "code": "3017620422003",
  "product_name": "Nutella",
  "brands": "Ferrero",
  "categories": "Spreads, Sweet spreads, Chocolate spreads",
  "quantity": "400 g",
  "nutriscore_grade": "e",
  "nova_group": 4,
  "energy_kcal_100g": 539,
  "fat_100g": 30.9,
  "saturated_fat_100g": 10.6,
  "carbohydrates_100g": 57.5,
  "sugars_100g": 56.3,
  "fiber_100g": 0,
  "salt_100g": 0.107,
  "sodium_100g": 0.0428,
  "proteins_100g": 6.3,
  "ingredients_text": "Sugar, palm oil, hazelnuts (13%), skimmed milk powder (8.7%), fat-reduced cocoa (7.4%), lecithins (soy), vanillin",
  "allergens": "en:milk, en:nuts, en:soybeans",
  "ecoscore_grade": "d",
  "labels": "no-gluten, rainforest-alliance",
  "countries": "france, germany, united-kingdom, united-states",
  "image_url": "https://images.openfoodfacts.org/images/products/301/762/042/2003/front_en.497.400.jpg",
  "url": "https://world.openfoodfacts.org/product/3017620422003"
}
```

Because the catalogue is community-maintained, some products are missing nutriments or a Nutri-Score — those fields come back as `null`. Filter them out downstream when you need complete rows.

## Integrations & automation

Run on a schedule and route results anywhere with Apify's built-in integrations — no glue code:

- **Schedules** — refresh your nutrition dataset daily/weekly as new products are added.
- **Webhooks** — POST the finished dataset to your API or database on completion.
- **Google Sheets** — sync every run into a spreadsheet for the team.
- **Amazon S3 / storage** — archive raw JSON for a growing food-data lake.
- **Zapier · Make · n8n · Pipedream** — push products into Airtable, Notion, a recipe DB, or an e-commerce catalogue.
- **Slack** — get a run-complete message with a product-count summary.

## Export formats

One-click export from the Console or via the API:

- **CSV** — spreadsheets, BI, R/Python
- **JSON** — apps and pipelines
- **JSONL** — line-delimited streaming
- **Excel (XLSX)** — analysts and reporting
- **XML** — legacy systems and feeds

## FAQ

### How do I scrape Open Food Facts without an API key?
Run this Actor — it's fully keyless and loginless. Open [the Actor on Apify](https://apify.com/logiover/open-food-facts-scraper), click **Try for free**, and start with an empty input or a category like `breakfast-cereals`. No account on the data source, no key.

### Is there an Open Food Facts API alternative that exports to CSV/Excel?
Yes. This Actor is a no-code Open Food Facts data export: results download as CSV, Excel, JSON, JSONL, or XML, or push straight to Google Sheets.

### How do I get nutrition facts by barcode in bulk?
Set `mode` to `product` and pass a list of EAN/UPC codes in `barcodes`. Each barcode resolves to one product with per-100g macros, Nutri-Score, NOVA group, ingredients, and allergens.

### How many products can one run return?
Tens of thousands. Popular categories like `yogurts` or `beverages` hold huge numbers of products; the Actor paginates automatically until it reaches your `maxResults`.

### What is Nutri-Score and how do I get it?
Nutri-Score is a five-letter nutritional rating (a = healthiest, e = least healthy). It's returned in the `nutriscore_grade` field for every product that has one. Not all products carry it — filter out empty grades when comparing.

### What is a NOVA group?
NOVA classifies foods by processing level: 1 (unprocessed), 2 (culinary ingredients), 3 (processed), 4 (ultra-processed). Filter `nova_group == 4` to build an ultra-processed-food dataset.

### How do I build an organic / vegan / gluten-free product list?
Run a category search, then filter the exported rows by the `labels` field (e.g. rows containing `organic`, `vegan`, or `no-gluten`).

### Why are some nutrition fields null?
The database is community-contributed; many products lack complete nutrition data. Missing nutriments come back as `null` — keep only rows where, say, `energy_kcal_100g` is present when you need full nutrition.

### Which category slugs should I use?
Use lowercase, hyphenated slugs such as `breakfast-cereals`, `cheeses`, `yogurts`, `chocolates`, `biscuits`, `soft-drinks`, `dairy-products`, `plant-based-foods`, `organic-foods`.

### Is it free?
The Actor runs on Apify. A free Apify account includes monthly usage credit, so small runs typically cost nothing. Pricing is pay-per-use — you only pay for the results you pull.

### Can AI agents call this scraper?
Yes. Via the Apify MCP server, assistants like Claude or GPT can trigger the Actor as a tool, receive the structured JSON, and analyse it (e.g. "which cereals in the US have a Nutri-Score of A").

## Related actors

- **[Open Beauty Facts Scraper](https://apify.com/logiover/open-beauty-facts-scraper)** — same open-data family, for cosmetics & personal-care products (ingredients, labels, PAO).
- **[b2b-lead-scraper](https://apify.com/logiover/b2b-lead-scraper)** — find food-industry companies (importers, distributors, brands) by industry and country for outreach.

---

📄 **Documentation only** — the Actor runs on the Apify platform, not from this repository. ▶️ **Run it:** https://apify.com/logiover/open-food-facts-scraper

Released under the [MIT License](./LICENSE). © 2026 logiover.
