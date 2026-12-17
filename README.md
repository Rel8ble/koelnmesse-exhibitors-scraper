# Koelnmesse Exhibitor List Scraper: Anuga, interzum, IDS, ISM

**Koelnmesse exhibitor list scraper** for sales teams, importers, distributors, food and furniture suppliers, dental dealers and B2B lead-gen teams: pick a Koelnmesse (Cologne) fair such as **Anuga**, **interzum**, **IDS (International Dental Show)**, **ISM / ProSweets**, **Anuga FoodTec**, **ORGATEC** or **Kind + Jugend** and get its **exhibitor list** as clean JSON, CSV or Excel. Each row is one exhibitor with its **company name, website, street address, country, hall and stand**, plus products, brands, **product groups** and the company text. Use it as an **Anuga exhibitor list** download, an **interzum exhibitor list** export, an **IDS Cologne exhibitor database**, a pre-show **booth visit planner**, or an unofficial **Koelnmesse exhibitor directory API** from your own code, Make, Zapier or n8n.

It works over plain HTTP, with **no browser and no login**. It reads each fair's public exhibitor directory (20 exhibitors per list page), then each exhibitor's public profile page for address, website, products and product groups. 20 Anuga exhibitors with profiles took about 8 seconds in a local test on 15 Nov 2026.

> **Store page:** [Koelnmesse Exhibitor List Scraper: Anuga, interzum, IDS, ISM](https://apify.com/rel8ble/koelnmesse-exhibitors-scraper) on Apify. I built and maintain this actor; it is a paid tool that runs on your own Apify account (Apify's free plan includes monthly credit). This repo holds free, copy-paste examples for calling it from Python and Node.

## What it extracts

- **Company**: exhibitor name, **website**, **street, postal code, city, country**, ISO country code, logo.
- **At the fair**: fair name and **edition** (`Anuga 2025`, `ORGATEC 2026`, `IDS - International Dental Show 2027`), **hall and stand** (`Hall 3.2 | A030`), every stand listed, and whether the row came from a paid (sponsored) slot.
- **Profile**: company text, product names, **brands**, the most specific **product groups** from the fair catalogue (e.g. `Honey`, `Table frames`, `3D printers (hardware)`), and other catalogue facts by heading (`Product sector`, `Distribution channels`, `Trend subjects`, `Target and outlet markets`, `Industries supplied`).
- **IDs and links**: exhibitor slug, public profile URL, whether the profile was read.

Phone, fax and e-mail are **not** collected: the fair sites show them only to logged-in users, and this actor never logs in. Contact-person names are not collected either.

## Sample output

Real rows from `sample-output.json` (a cloud run of the actor), trimmed to a few columns. The full rows are in [`sample-output.json`](sample-output.json).

| companyName | website | city | country | hallStand | stand |
|---|---|---|---|---|---|
| Buram GmbH | https://www.buram.de | Hennigsdorf | Germany | Hall 3.2 / A030 | A030 |
| Frischpack GmbH | http://www.frischpack.de | Mailling b. Schönau | Germany | Hall 10.1 / F050 | F050 |
| Natural Dehydrated Veg. Pvt. Ltd. | https://www.naturaldehydration.com | Mahuva | India | Hall 1.2 / H007a | H007a |
| 3F Group Oy | https://www.3friends.com/ | Helsinki | Finland | Hall 10.2 / A068 | A068 |
| ICE-Agenzia per la promozione all'estero... | http://www.ice.it | (RM) | Italy | Hall 11.2 / C051 | C051 |

## Run it

Get an API token at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) and replace `<YOUR_APIFY_TOKEN>` (or set `APIFY_TOKEN`). Both scripts are in [`examples/`](examples/).

### Python

```bash
pip install "apify-client>=3"
python examples/run.py
```

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("rel8ble/koelnmesse-exhibitors-scraper").call(run_input={
    "fairs": [
        "anuga"
    ],
    "countries": [
        "IT",
        "ES"
    ],
    "maxResultsPerFair": 0
})
for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

### Node.js

```bash
npm install apify-client
node examples/run.mjs
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: '<YOUR_APIFY_TOKEN>' });
const run = await client.actor('rel8ble/koelnmesse-exhibitors-scraper').call({
    "fairs": [
        "anuga"
    ],
    "countries": [
        "IT",
        "ES"
    ],
    "maxResultsPerFair": 0
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### One HTTP call (curl)

```bash
curl -X POST "https://api.apify.com/v2/acts/rel8ble~koelnmesse-exhibitors-scraper/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"fairs":["anuga"],"countries":["IT","ES"],"maxResultsPerFair":0}'
```

All input fields are documented on the [Store page](https://apify.com/rel8ble/koelnmesse-exhibitors-scraper) (Input tab). It also runs from the Apify console with no code, on a schedule, and from Make, Zapier, n8n or an AI agent via the [Apify MCP server](https://mcp.apify.com?tools=rel8ble/koelnmesse-exhibitors-scraper).

## Pricing

Pay per result: **$1.50 per 1,000 exhibitors from 15 Dec 2026 (was $0.90)** ($0.0015 per row), charged as the `result` event. Filtered rows and failed requests are never charged. Reading profiles costs the same as list-only rows.

## Use cases

- **Sales prospecting** before or after Anuga, interzum or IDS: every exhibitor from your target countries, with website and address.
- **Distributor and importer search**: filter Anuga by country and product group, e.g. Italian olive oil or Turkish honey producers.
- **Booth planning**: export hall and stand for the exhibitors you want to meet.
- **Market maps**: count exhibitors per country, product group or hall across editions.
- **CRM enrichment**: match exhibitor websites to your accounts.
- **Scheduled monitoring**: run a fair weekly in the months before it opens and compare `exhibitorSlug` and `hallStand` with the last run to catch newly listed exhibitors and stand changes.

## FAQ

### Does it return phone numbers or e-mails?

No. Koelnmesse shows phone, fax and e-mail only to logged-in visitors. This actor reads public pages only and never logs in. Use the `website` field to reach the company.

### Which edition do I get?

Whatever edition the fair's directory lists today, shown in `edition` and `editionYear`. Directories switch to the next edition when registrations open.

### How do keywords work?

Each keyword runs the fair's own exhibitor search (the same as the search box on the site) and only its hits are saved, deduplicated across keywords.

### Why are some halls empty?

Stands appear as the fair assigns them; for an edition far in the future some exhibitors have no stand yet.

### Can I scrape a Koelnmesse fair that is not in the list?

Pass its "list of exhibitors" page URL. Fairs on Koelnmesse's newer platform (e.g. imm cologne, spoga+gafa, gamescom, dmexco) use a different directory and are not supported.

### Is this an official Koelnmesse product?

No. This actor is not affiliated with or endorsed by Koelnmesse GmbH. It reads publicly available exhibitor pages; you are responsible for using the data in line with applicable law (e.g. GDPR) and the sites' terms.

## More scrapers

This is one of 150+ scrapers in the [rel8ble catalog](https://github.com/Rel8ble/rel8ble-scrapers-mcp) (leads, trade-fair exhibitors, company registers, B2B suppliers, e-commerce, jobs, real estate). All of them: [apify.com/rel8ble](https://apify.com/rel8ble).

## License

The example code in this repo is MIT licensed. The actor itself is a hosted Apify service, used under Apify's terms.
