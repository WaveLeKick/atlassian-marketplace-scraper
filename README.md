[Atlassian Marketplace Scraper](https://apify.com/jungle_synthesizer/atlassian-marketplace-scraper?fpr=data)

## Overview

The **Atlassian Marketplace Scraper** is a robust tool designed to extract detailed information about apps listed on the Atlassian Marketplace. It collects valuable data such as app titles, descriptions, ratings, developer information, and more. This scraper is perfect for market analysis, competitor research, or enriching your datasets with comprehensive app data.

## Features

- **Extract Comprehensive App Data**: Scrapes titles, descriptions, ratings, number of installs, developer contact info, and more.
- **Sitemap Crawling**: Automatically identifies and extracts app listing URLs from the Atlassian Marketplace sitemap.
- **Dynamic Data Extraction**: Handles structured data fields such as app ratings, privacy policies, and developer details.
- **Concurrent Crawling**: Processes multiple requests simultaneously for efficiency.
- **Error Resilience**: Retries failed requests and handles dynamic content gracefully.

## Use Cases

- Competitive analysis in the Atlassian app ecosystem.
- Aggregating app data for analytics and reporting.
- Monitoring developer information and contact details.
- Collecting insights into app popularity and user ratings.

## How It Works

This scraper uses the Apify SDK along with Crawlee to process Atlassian Marketplace pages. By leveraging the sitemap of the Atlassian Marketplace, it identifies and extracts data from app listing pages. The scraping process includes:

1. **Sitemap Parsing**: Fetches all app URLs from the Atlassian Marketplace sitemap.
2. **Web Crawling**: Visits app listing pages and extracts relevant data fields.
3. **Data Output**: Stores the extracted data in the default Apify dataset.

## Input Schema

The scraper can work without any input for default functionality. However, advanced users can provide optional configurations:

| Field | Type | Description |
| --- | --- | --- |
| `appsUrls` | Array | (Optional) List of specific Atlassian Marketplace app URLs to scrape. |
| `maxItems` | Integer | (Optional) Maximum number of apps to scrape. |
| `proxyConfiguration` | Object | (Optional) Proxy configuration settings for scraping. |

### Example Input

```
{
  "appsUrls": [
    { "url": "https://marketplace.atlassian.com/apps/1219592/jira-cloud-migration-assistant" },
    { "url": "https://marketplace.atlassian.com/apps/6820/scriptrunner-for-jira" }
  ],
  "maxItems": 100,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Output

The scraper outputs data in JSON format with the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `app_name` | String | Name of the app. |
| `developer_name` | String | Name of the developer. |
| `description` | String | Short description of the app. |
| `logo_url` | String | URL of the app's logo. |
| `overall_rating` | Float | Overall rating (out of 4 stars). |
| `number_of_ratings` | Integer | Total number of ratings. |
| `number_of_installs` | Integer | Estimated number of installs. |
| `privacy_policy` | String | URL of the app's privacy policy. |
| `app_url` | String | URL of the app listing. |

### Example Output

```
{
  "app_name": "Jira Cloud Migration Assistant",
  "developer_name": "Atlassian",
  "description": "Migrate your Jira projects to the cloud with ease.",
  "logo_url": "https://marketplace-cdn.atlassian.com/files/logo.png",
  "overall_rating": 3.8,
  "number_of_ratings": 128,
  "number_of_installs": 10000,
  "privacy_policy": "https://www.atlassian.com/legal/privacy-policy",
  "app_url": "https://marketplace.atlassian.com/apps/1219592/jira-cloud-migration-assistant"
}
```

## Need More Features?

If you'd like to add new data fields to this scraper or need a custom scraper for another purpose, feel free to [file an issue](https://console.apify.com/actors/H4oOe5bI2xhs5cr57/issues) or get in touch! We are open to customizing the scraper to suit your needs.

## Why Choose This Scraper?

- **Efficient**: Handles large-scale scraping with robust session and concurrency management.
- **Customizable**: Easily tailor input options for specific scraping requirements.
- **Reliable**: Implements error-handling mechanisms to minimize interruptions.

## Proxies and Anti-blocking

By default this scraper sends direct requests without proxies — Atlassian Marketplace does not aggressively block crawlers. If you encounter rate limiting, you can enable Apify Proxy in the `proxyConfiguration` input field.

## Resources

- **[Apify SDK Documentation](https://docs.apify.com/sdk)**
- **[Crawlee Documentation](https://crawlee.dev/docs/overview)**

## Get Started

- Clone this scraper or use it directly on the Apify platform.
- Customize the input settings as needed.
- Run the scraper and export the data in JSON, CSV, or Excel format.

---

Unlock valuable insights from the Atlassian Marketplace with this powerful scraper. Get started today!