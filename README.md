<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Adidas Scraper API by Piloterr – scrape Adidas data as JSON" width="100%"></a>
</p>

# Adidas Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Adidas Scraper API** lets you extract public data from Adidas as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Adidas Product API** — Read an adidas.fr product, including the selling price and the sizes shown on the page.
- **Adidas Search API** — Search adidas.fr by keyword and return product cards with the current selling price.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Adidas Product API](#adidas-product-api) | `/v2/adidas/product` | 200 | Read an adidas.fr product, including the selling price and the sizes shown on the page. |
| [Adidas Search API](#adidas-search-api) | `/v2/adidas/search` | 200 | Search adidas.fr by keyword and return product cards with the current selling price. |

## Table of contents

- [How it works](#how-it-works)
- [Adidas Product API](#adidas-product-api)
- [Adidas Search API](#adidas-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Adidas Product API

Read an adidas.fr product, including the selling price and the sizes shown on the page.

`GET | POST https://api.piloterr.com/v2/adidas/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | adidas.fr product URL (/{slug}/{id}.html). |
| `country` | string | — | Store. fr is adidas.fr. |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed product. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/adidas/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.adidas.fr/chaussure-samba-og/IH9052.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AdidasProduct = {
  url?: string;
  line?: string;
  badge?: string;
  brand?: string;
  image?: string;
  price?: number;
  sizes?: {
    sku?: string;
    size?: string;
  }[];
  title?: string;
  colour?: string;
  images?: string[];
  rating?: number;
  colours?: {
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    colour?: string;
    product_id?: string;
    price_display?: string;
  }[];
  country?: string;
  category?: string;
  currency?: string;
  discount?: string;
  subtitle?: string;
  highlights?: string[];
  product_id?: string;
  breadcrumbs?: string[];
  description?: string;
  prior_price?: number;
  model_number?: string;
  review_count?: number;
  price_display?: string;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.adidas.fr/chaussure-samba-og/IH9052.html",
});

const response = await fetch(`https://api.piloterr.com/v2/adidas/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AdidasProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/adidas/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.adidas.fr/chaussure-samba-og/IH9052.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.adidas.fr/chaussure-samba-og/IH9052.html",
  "line": "Originals",
  "badge": "Black Friday",
  "brand": "adidas",
  "image": "https://assets.adidas.com/images/w_500,f_auto,q_auto/bbe4ca02b53e4aea9016a4f4538eb4a2_9366/CHAUSSURE_SAMBA_OG_Noir_IH9052_01_00_standard.jpg",
  "price": 112,
  "sizes": [
    {
      "sku": "IH9052_520",
      "size": "35 1/2"
    },
    {
      "sku": "IH9052_530",
      "size": "36"
    }
  ],
  "title": "CHAUSSURE SAMBA OG",
  "colour": "Core Black / Core Black / Cloud White",
  "images": [
    "https://assets.adidas.com/images/w_500,f_auto,q_auto/bbe4ca02b53e4aea9016a4f4538eb4a2_9366/CHAUSSURE_SAMBA_OG_Noir_IH9052_01_00_standard.jpg",
    "https://assets.adidas.com/images/w_500,f_auto,q_auto/d124ba3810084e4f899ca2b9c38bb971_9366/CHAUSSURE_SAMBA_OG_Noir_IH9052_02_standard_hov…"
  ],
  "rating": 4.9,
  "colours": [
    {
      "url": "https://www.adidas.fr/chaussure-samba-og/HP3941.html",
      "image": "https://assets.adidas.com/images/w_500,f_auto,q_auto/e23515ff193e45a7af1bf0fa4e3d232a_9366/CHAUSSURE_SAMBA_OG_Blanc_HP3941_00_plp_standar…",
      "price": 120,
      "title": "CHAUSSURE SAMBA OG",
      "colour": "Cloud White / Clear Pink / Gum",
      "product_id": "HP3941",
      "price_display": "120 €"
    },
    {
      "url": "https://www.adidas.fr/chaussure-samba-og/ID0477.html",
      "image": "https://assets.adidas.com/images/w_500,f_auto,q_auto/bd7a672ba31e4061a11a6c5f87661e63_9366/Chaussure_Samba_OG_Bordeaux_ID0477_00_plp_stan…",
      "price": 102,
      "title": "Chaussure Samba OG",
      "colour": "Maroon / Cream White / Gold Metallic",
      "product_id": "ID0477",
      "price_display": "102 €"
    }
  ],
  "country": "fr",
  "category": "Chaussures",
  "currency": "EUR",
  "discount": "-20%",
  "subtitle": "Une version revisitée d’une chaussure rétro-chic iconique.",
  "highlights": [
    "Chaussant standard",
    "Lacets"
  ],
  "product_id": "IH9052",
  "breadcrumbs": [
    "Femmes",
    "Chaussures"
  ],
  "description": "De la culture football au streetwear urbain, la chaussure Samba OG ne cesse d'évoluer. Cette version reste fidèle au look rétro signature…",
  "prior_price": 140,
  "model_number": "OSD70",
  "review_count": 217,
  "price_display": "112 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string |  |
| `line` | string |  |
| `badge` | string |  |
| `brand` | string |  |
| `image` | string |  |
| `price` | integer |  |
| `sizes[]` | object[] |  |
| `sizes[].sku` | string |  |
| `sizes[].size` | string |  |
| `title` | string |  |
| `colour` | string |  |
| `images` | string[] |  |
| `rating` | number |  |
| `colours[]` | object[] |  |
| `colours[].url` | string |  |
| `colours[].image` | string |  |
| `colours[].price` | integer |  |
| `colours[].title` | string |  |
| `colours[].colour` | string |  |
| `colours[].product_id` | string |  |
| `colours[].price_display` | string |  |
| `country` | string |  |
| `category` | string |  |
| `currency` | string |  |
| `discount` | string |  |

## Adidas Search API

Search adidas.fr by keyword and return product cards with the current selling price.

`GET | POST https://api.piloterr.com/v2/adidas/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or an adidas.fr search URL. |
| `country` | string | — | Store. fr is the French adidas.fr store. |
| `page` | number | — | Page number, starting at 1. Overrides start on a search URL. |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed search. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/adidas/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "samba",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type AdidasSearch = {
  results?: {
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    badges?: string[];
    currency?: string;
    discount?: string;
    subtitle?: string;
    product_id?: string;
    prior_price?: number;
    colour_count?: number;
    price_display?: string;
    compare_at_price?: number;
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
  "query": "samba",
});

const response = await fetch(`https://api.piloterr.com/v2/adidas/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as AdidasSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/adidas/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "samba"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.adidas.fr/chaussure-samba-og/IH9052.html",
      "image": "https://assets.adidas.com/images/w_383,h_383,f_auto,q_auto,fl_lossy,c_fill,g_auto/0090dc30f251433981f960ff4e6fb76f_9366/CHAUSSURE_SAMBA_O…",
      "price": 112,
      "title": "CHAUSSURE SAMBA OG",
      "badges": [
        "Black Friday"
      ],
      "currency": "EUR",
      "discount": "-20%",
      "subtitle": "Femmes Originals",
      "product_id": "IH9052",
      "prior_price": 140,
      "colour_count": 23,
      "price_display": "112 €",
      "compare_at_price": 140
    }
  ],
  "pagination": {
    "next": "https://www.adidas.fr/search?q=samba&start=48",
    "page": 1,
    "per_page": 48,
    "total_pages": 6,
    "total_results": 252
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].badges` | string[] |  |
| `results[].currency` | string |  |
| `results[].discount` | string |  |
| `results[].subtitle` | string |  |
| `results[].product_id` | string |  |
| `results[].prior_price` | integer |  |
| `results[].colour_count` | integer |  |
| `results[].price_display` | string |  |
| `results[].compare_at_price` | integer |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Adidas plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Adidas?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/adidas/product` **200**, `/v2/adidas/search` **200**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Adidas API return?

Each endpoint returns structured JSON: **Adidas Product** — `url`, `line`, `badge`, `brand`, `image`, `price`; **Adidas Search** — `results[]`, `results[].url`, `results[].image`, `results[].price`, `results[].title`, `results[].badges`.

### How do I paginate Adidas results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `country` — see the parameter tables above for accepted values.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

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

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [AliExpress Scraper API](https://github.com/piloterr/aliexpress-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Adidas is a trademark of its respective owner. This repository is not affiliated with or endorsed by Adidas. Examples are released under the MIT license.</sub>
