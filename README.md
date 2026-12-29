<p align="center">
  <a href="https://scrapfly.io/scrapers/ebay"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="eBay Scraper for Python. Products, variants and search." width="100%">
  </picture></a>
</p>

# eBay Scraper for Python

Pass a search URL to `scrape_search` to keep your filters. For a single listing, use `scrape_product_variants` to see the available options.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-ebay) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/ebay-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [ebay.py](ebay.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_product` | `url` | None |
| `scrape_product_variants` | `url` | None |
| `scrape_search` | `url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "url": {"type": ["string", "null"]},
      "photo": {"type": ["string", "null"]},
      "title": {"type": ["string", "null"]},
      "location": {"type": ["string", "null"]},
      "subtitles": {"type": ["string", "null"]},
      "shipping": {"type": ["string", "null"]},
      "rating": {"type": ["string", "null"]},
      "rating_count": {"type": ["integer", "null"]},
      "price": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_product</code> · url, id, name, price_original</summary>

```json
{
  "type": "object",
  "properties": {
    "url": {"type": "string"},
    "id": {"type": "string"},
    "name": {"type": "string"},
    "price_original": {"type": ["string", "null"]},
    "price_converted": {"type": ["string", "null"]},
    "seller_name": {"type": "string"},
    "seller_url": {"type": ["string", "null"]},
    "photos": {"type": "array", "items": {"type": "string"}},
    "description_url": {"type": ["string", "null"]},
    "features": {"type": "object"}
  }
}
```

</details>

<details>
<summary><code>scrape_product_variants</code> · id, price_original, price_original_currency, price_converted</summary>

Variant options such as color and size use the labels on the listing.

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "price_original": {"type": ["number", "null"]},
      "price_original_currency": {"type": ["string", "null"]},
      "price_converted": {"type": ["number", "null"]},
      "price_converted_currency": {"type": ["string", "null"]},
      "out_of_stock": {"type": "boolean"},
      "quantity_available": {"type": ["integer", "null"]},
      "images": {"type": ["array", "null"], "items": {"type": "string"}}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/ebay-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
