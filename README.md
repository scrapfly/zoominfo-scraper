<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-zoominfo"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="ZoomInfo Scraper for Python. Company profiles and directories." width="100%">
  </picture></a>
</p>

# ZoomInfo Scraper for Python

Use `scrape_directory` to list companies. Pass company page URLs to `scrape_companies` or use `scrape_faqs` for a single page.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-zoominfo) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/zoominfo-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [zoominfo.py](zoominfo.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_companies` | `urls` | None |
| `scrape_directory` | `url` | `scrape_pagination` |
| `scrape_faqs` | `url` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_directory '{"url": "URL"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_directory`

Company URLs from the directory.

```json
{"type": "array", "items": {"type": ["string", "null"]}}
```

<details>
<summary><code>scrape_companies</code> · companyId, url, foundingYear, totalFundingAmount</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "companyId": {"type": "string"},
      "url": {"type": "string"},
      "foundingYear": {"type": "string"},
      "totalFundingAmount": {"type": "string"},
      "isPublic": {"type": "string"},
      "name": {"type": "string"},
      "pageTitle": {"type": "string"},
      "logo": {"type": "string"},
      "numberOfEmployees": {"type": "string"},
      "fullName": {"type": "string"},
      "address": {
        "type": "object",
        "properties": {
          "street": {"type": "string"},
          "city": {"type": "string"},
          "state": {"type": "string"},
          "country": {"type": "string"},
          "zip": {"type": "string"}
        }
      },
      "techUsed": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "id": {"type": "integer"},
            "name": {"type": "string"},
            "logo": {"type": "string"},
            "vendorFullName": {"type": "string"},
            "vendorDisplayName": {"type": "string"},
            "vendorId": {"type": "string"}
          }
        }
      },
      "description": {"type": "string"},
      "competitors": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "id": {"type": "string"},
            "name": {"type": "string"},
            "employees": {"type": "string"},
            "revenue": {"type": "string"},
            "logo": {"type": "string"},
            "index": {"type": "integer"}
          }
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_faqs</code> · question, answer</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "question": {"type": ["string", "null"]},
      "answer": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/zoominfo-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
