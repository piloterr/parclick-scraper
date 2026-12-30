<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=parclick-scraper"><img src="images/banner.png" alt="Parclick Scraper API by Piloterr – scrape Parclick data as JSON" width="100%"></a>
</p>

# Parclick Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=parclick-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Parclick Scraper API** lets you extract public data from Parclick as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Parclick Property API** — Get one Parclick car park from its URL: price, address, coordinates, maximum height, opening, operator and photos, for parking comparison tools.
- **Parclick Search API** — List the Parclick car parks of a city from its name or URL, with addresses, prices when shown and pagination, for comparing where to park.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Parclick Property API](#parclick-property-api) | `/v2/parclick/property` | 100 | Get one Parclick car park from its URL |
| [Parclick Search API](#parclick-search-api) | `/v2/parclick/search` | 100 | List the Parclick car parks of a city from its name or URL, with addresses, prices when shown and pagination, for comparing where to park. |

## Table of contents

- [How it works](#how-it-works)
- [Parclick Property API](#parclick-property-api)
- [Parclick Search API](#parclick-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=parclick-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Parclick Property API

Get one Parclick car park from its URL: price, address, coordinates, maximum height, opening, operator and photos, for parking comparison tools.

`GET | POST https://api.piloterr.com/v2/parclick/property` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of a car park page on parclick.fr or parclick.com (city segment then car park segment), such as a url returned by Parclick Search. A city URL is rejected. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/parclick/property",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.parclick.fr/parking-paris/indigo-porte-dasnieres",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ParclickProperty = {
  id?: string;
  url?: string;
  city?: string;
  name?: string;
  image?: string;
  price?: number;
  images?: string[];
  address?: string;
  covered?: boolean;
  open_24?: boolean;
  category?: string;
  currency?: string;
  latitude?: number;
  provider?: string;
  height_cm?: number;
  longitude?: number;
  description?: string;
  postal_code?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.parclick.fr/parking-paris/indigo-porte-dasnieres",
});

const response = await fetch(`https://api.piloterr.com/v2/parclick/property?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ParclickProperty;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/parclick/property
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.parclick.fr/parking-paris/indigo-porte-dasnieres"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "6696",
  "url": "https://www.parclick.fr/parking-paris/indigo-porte-dasnieres",
  "city": "Paris",
  "name": "INDIGO Porte d'Asnières",
  "image": "https://static.parclick.com/parking/6696/p1l288gyy2-6ppjdxhybev-jymtemfoz4.png",
  "price": 5,
  "images": [
    "https://static.parclick.com/parking/6696/p1l288gyy2-6ppjdxhybev-jymtemfoz4.png"
  ],
  "address": "1 Avenue de la Porte d'Asnières",
  "covered": true,
  "open_24": true,
  "category": "City Center",
  "currency": "EUR",
  "latitude": 48.89033,
  "provider": "Indigo",
  "height_cm": 190,
  "longitude": 2.303775,
  "description": "Le parking INDIGO Porte d'Asnières, situé 1 Avenue de la Porte d'Asnières, vous offre une solution de stationnement pratique et sécurisée…",
  "postal_code": "75017",
  "price_display": "5 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Car park identifier: the last segment of its URL, or a number. |
| `url` | string | URL of the car park page. |
| `city` | string | Province field published by Parclick, often the city. |
| `name` | string | Name of the car park. |
| `image` | string | URL of the main photo. |
| `price` | integer | Price of the first active pass. |
| `images` | string[] | URLs of all photos. |
| `address` | string | Street address. |
| `covered` | boolean | Whether the car park is covered. |
| `open_24` | boolean | Whether it is open 24 hours a day. |
| `category` | string | Parclick category, such as City Center. |
| `currency` | string | Currency code of the price. |
| `latitude` | number | Latitude in decimal degrees. |
| `provider` | string | Operator of the car park. |
| `height_cm` | integer | Maximum vehicle height in centimetres. |
| `longitude` | number | Longitude in decimal degrees. |
| `description` | string | Description of the car park as plain text. |
| `postal_code` | string | Postal code. |
| `price_display` | string | Price formatted in euros, such as 5 €. |

## Parclick Search API

List the Parclick car parks of a city from its name or URL, with addresses, prices when shown and pagination, for comparing where to park.

`GET | POST https://api.piloterr.com/v2/parclick/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A city name (read on parclick.fr) or a city page URL on parclick.fr or parclick.com, with an optional page number from 1 to 1000. A car park URL is rejected. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/parclick/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "paris",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ParclickSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    rating?: number;
    address?: string;
    covered?: boolean;
    currency?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "paris",
});

const response = await fetch(`https://api.piloterr.com/v2/parclick/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ParclickSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/parclick/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "paris"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "q-park-lobau",
      "url": "https://www.parclick.fr/parking-paris/q-park-lobau",
      "name": "Q-Park Lobau",
      "image": "https://static.parclick.com/parking/2026/09/a95/5e4/7e/a955e47e-c98e-5470-b105-e81c031abc1a.jpeg",
      "price": 1.2,
      "rating": 3.67,
      "address": "Rue Lobau, 4",
      "covered": false,
      "currency": "EUR",
      "price_display": "1,20 €"
    }
  ],
  "pagination": {
    "next": "https://www.parclick.fr/parking-paris?page=2",
    "page": 1,
    "per_page": 25,
    "total_pages": 13,
    "total_results": 293
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Car parks of the city page: id, name, url, price, price_display, currency, address, rating, covered and image. Values the page does not show are null. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].rating` | number |  |
| `results[].address` | string |  |
| `results[].covered` | boolean |  |
| `results[].currency` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page (results on this page), total_results, total_pages and next (URL of the following page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Property | Search |
|---|---|---|
| cURL (Bash) | [`property`](examples/curl/property.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`property`](examples/php/property.php) | [`search`](examples/php/search.php) |
| C# | [`property`](examples/csharp/Property.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`property`](examples/go/property.go) | [`search`](examples/go/search.go) |
| Java | [`property`](examples/java/PropertyExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`property`](examples/ruby/property.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`property`](examples/nodejs/property.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Parclick plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=parclick-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Parclick?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/parclick/property` **100**, `/v2/parclick/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=parclick-scraper) for plans.

### What data does the Parclick API return?

Each endpoint returns structured JSON: **Parclick Property** — `id`, `url`, `city`, `name`, `image`, `price`; **Parclick Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=parclick-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=parclick-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=parclick-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=parclick-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Parclick is a trademark of its respective owner. This repository is not affiliated with or endorsed by Parclick. Examples are released under the MIT license.</sub>
