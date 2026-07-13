# JavaScript — Open Food Facts Scraper

Call the hosted [Open Food Facts Scraper](https://apify.com/logiover/open-food-facts-scraper) from Node.js with the official `apify-client`.

## Install

```bash
npm install apify-client
```

## Search a category

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/open-food-facts-scraper').call({
  mode: 'search',
  categories: ['breakfast-cereals', 'yogurts'],
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} food products`);
for (const p of items.slice(0, 5)) {
  console.log(p.product_name, '| Nutri-Score', p.nutriscore_grade, '| NOVA', p.nova_group);
}
```

## Look up nutrition by barcode

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/open-food-facts-scraper').call({
  mode: 'product',
  barcodes: ['3017620422003', '5449000000996'],
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.table(items.map((p) => ({
  code: p.code, name: p.product_name, kcal: p.energy_kcal_100g, sugars: p.sugars_100g,
})));
```

## Find ultra-processed products (NOVA 4)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/open-food-facts-scraper').call({
  mode: 'search',
  categories: ['snacks'],
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const ultra = items.filter((p) => p.nova_group === 4);
console.log(`${ultra.length} ultra-processed of ${items.length} total`);
```

## Save results to a file

```javascript
import { ApifyClient } from 'apify-client';
import { writeFileSync } from 'node:fs';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });
const run = await client.actor('logiover/open-food-facts-scraper').call({
  mode: 'category',
  categories: ['cheeses'],
  maxResults: 0,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
writeFileSync('food.json', JSON.stringify(items, null, 2));
console.log(`Saved ${items.length} products to food.json`);
```

---

📄 Documentation only. ▶️ Run the Actor: https://apify.com/logiover/open-food-facts-scraper
