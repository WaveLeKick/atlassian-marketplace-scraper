[Atlassian Marketplace Scraper](https://apify.com/fatihtahta/atlassian-marketplace-scraper?fpr=data)

**Slug:** `fatihtahta/atlassian-marketplace-scraper`
**Price:** **$4.00 per 1,000 saved apps**

Build clean, structured datasets from the **Atlassian Marketplace** in minutes. Search by keywords (e.g., *portfolio*, *time tracking*, *automation*) or paste Marketplace URLs, and get normalized app records ready for analysis, market mapping, or enrichment.

---

## 💡 Why use this scraper?

- **Find the right apps fast** — Pull listings by keyword or from Marketplace pages you paste in.
- **Structured output** — Standardized fields for app, vendor, categories, installs, rating, hosting, version info, and more.
- **Scale with confidence** — One global `limit` caps total items across queries/URLs.
- **Export anywhere** — Download results as **JSON, CSV, Excel, or HTML** directly from the Dataset.

> Perfect for: **competitive research**, **category scans**, **partner ecosystem mapping**, and **portfolio analysis**.

---

## 📥 Input configuration

Open the **Input** tab and provide any combination of:

- `startUrls` *(array, optional)* — Marketplace search or app page URLs.
Example: `https://marketplace.atlassian.com/search?query=portfolio`
- `keywords` *(array of strings, optional)* — One keyword or phrase per line (e.g., `portfolio`, `time tracking`, `automation`). Used when no URLs are provided (or alongside them).
- `limit` *(integer, default `50000`)* — Maximum apps to save across all inputs.
- `proxyConfiguration` *(object, optional)* — Recommended to keep defaults.

### Example Input

```
{
  "startUrls": [
    { "url": "https://marketplace.atlassian.com/search?query=portfolio" }
  ],
  "keywords": ["portfolio", "resource management"],
  "limit": 1200,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

---

## 📦 Output (fields you’ll get)

Each saved item represents a **Marketplace app** record and typically includes:

- **App basics**

- `addonId`, `addonKey`, `name`, `summary`, `tagline`
- **Vendor**

- `vendor.id`, `vendor.name`, `vendor.isAtlassian`
- **Classification**

- `categories[]`, `tags[]`
- **Popularity & quality**

- `installs` *(active installs)*
- `rating.avgStars`, `rating.numRatings`
- **Hosting & compatibility**

- `hosting[]` *(e.g., `cloud`, `server`, `data-center`)*
- `version.name`, `version.buildNumber`, `version.license`, `version.paid`,
`version.compatibilities[]` *(application key, min/max build)*
- **Links**

- `urls.listing`, `urls.logo`
- **Provenance**

- `source.query`, `source.page`, `source.objectID`
- **Timestamps**

- `_fetchedAt` *(ISO timestamp)*

### Example Output (single item)

```
{
  "addonId": 34717,
  "addonKey": "com.almworks.jira.structure",
  "name": "Structure by Tempo - Jira Portfolio Management PPM",
  "vendor": { "id": 6558, "name": "Tempo Software", "isAtlassian": false },
  "tagline": "Jira Project Portfolio Management (PPM): ...",
  "summary": "Portfolio & project management solution to view your work across Jira projects...",
  "categories": ["Project management", "Reports", "Utilities"],
  "tags": ["Roadmapping", "Analytics", "Release Management"],
  "installs": 14159,
  "rating": { "avgStars": 3.63, "numRatings": 399 },
  "hosting": ["cloud"],
  "version": {
    "name": "4.16.0",
    "buildNumber": 1001413,
    "license": "commercial",
    "paid": true,
    "compatibilities": [
      { "applicationKey": "jira", "minBuild": -9223372036854775807, "maxBuild": 9223372036854775806 }
    ]
  },
  "urls": {
    "listing": "https://marketplace.atlassian.com/apps/34717",
    "logo": "https://marketplace.atlassian.com/images/0e2550de-9973-43e8-9845-044075110a9b"
  },
  "source": { "query": "portfolio", "page": 0, "objectID": "34717:1001413:cloud" },
  "_fetchedAt": "2025-10-13T12:15:00.000Z"
}
```

---

## 🧪 How to use

1. **Open** the actor: **Atlassian Marketplace Scraper | Fast & Reliable | $4 / 1k**
*(slug: `fatihtahta/atlassian-marketplace-scraper`)*
2. **Provide input**: paste Marketplace URLs and/or add keywords.
3. **Set** `limit` to control volume.
4. **Run** the actor.
5. **Download** results from **Dataset** as JSON/CSV/Excel.

---

## 💸 Pricing

- **$4.00 per 1,000 saved apps.**
- You only pay for items successfully saved to the dataset.

---

## ⚖️ Legal & responsible use

This actor consolidates publicly available information. Depending on your jurisdiction and use case, the data may include elements regulated by privacy or platform policies. Ensure you have a lawful basis (e.g., legitimate interest), comply with applicable regulations (GDPR/CCPA), and respect platform terms in your downstream use.

---

## ❓ Support

Questions, feature requests, or custom data needs?
Open an issue on the **Issues** tab of the actor page in Apify Console—responses are handled around the clock.

Happy scraping,
**Fatih**