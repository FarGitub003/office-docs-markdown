# Office Documents to Markdown (DOCX, PPTX, XLSX)

Converts DOCX, PPTX, XLSX and ODT/ODP/ODS URLs to Markdown, plain text and tables as JSON, one record per file, with slide notes, sheets and counts. File content only: no OCR, no old .doc/.xls/.ppt, no author fields, formulas not recalculated.

**▶ Run it on Apify Store: https://apify.com/far003/office-docs-markdown**

> This repository hosts documentation and examples; the Actor runs on the Apify platform.

## What it does

- Converts Word, PowerPoint and Excel files (and ODT, ODP, ODS) given as URLs into clean Markdown, plain text, tables as JSON, speaker notes and metadata, one record per file.
- Headings, lists and tables stay in place; PowerPoint gives one section per slide with speaker notes; Excel gives one table per sheet.
- No browser, no OCR, no API key, no LLM: files are read directly, so the same file always gives the same answer.
- The author and last-editor fields of the file properties are not read. A `sha256` per file tells you when it changed.

## Who it is for

- RAG and AI-agent builders who need Office files as text a model can read.
- Teams that index documents: intranets, knowledge bases, search, compliance archives.
- Data people who want the tables of Word files and the sheets of workbooks as JSON.
- Scheduled jobs that watch a list of public documents.

## Example input

```json
{
  "urls": [
    "https://www.epa.gov/system/files/documents/2025-05/drinking-water-erp-template.docx",
    "https://raw.githubusercontent.com/apache/poi/trunk/test-data/slideshow/SampleShow.pptx",
    "https://www.irs.gov/pub/irs-soi/23dbalabama.xlsx"
  ]
}
```

## Example output

Example output (a real run, shortened):

```json
{
  "url": "https://www.epa.gov/system/files/documents/2025-05/drinking-water-erp-template.docx",
  "status": "ok",
  "error": null,
  "charged": true,
  "httpStatus": 200,
  "fileName": "drinking-water-erp-template.docx",
  "sizeBytes": 217904,
  "sha256": "7f5e54a224a47ffa81cf1269996d7847c531cf1051d5fc1dc9510d12b95f7ea3",
  "format": "docx",
  "title": "Emergency Response Plan Template",
  "titleSource": "metadata",
  "language": "en-US",
  "createdAt": "2025-05-19T13:39:00.000Z",
  "modifiedAt": "2025-05-19T17:27:00.000Z",
  "application": "Microsoft Office Word",
  "pageCount": 29,
  "tableCount": 38,
  "imageCount": 0,
  "wordCount": 5407,
  "hasMacros": false,
  "truncated": false,
  "warnings": []
}
```

## Use it from code

Set your token in the `APIFY_TOKEN` environment variable.

**Node.js** ([`apify-client`](https://docs.apify.com/api/client/js/))

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('far003/office-docs-markdown').call({
    "urls": [
        "https://www.epa.gov/system/files/documents/2025-05/drinking-water-erp-template.docx",
        "https://raw.githubusercontent.com/apache/poi/trunk/test-data/slideshow/SampleShow.pptx",
        "https://www.irs.gov/pub/irs-soi/23dbalabama.xlsx"
    ]
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**Python** ([`apify-client`](https://docs.apify.com/api/client/python/))

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("far003/office-docs-markdown").call(run_input={
    "urls": ["https://www.epa.gov/system/files/documents/2025-05/drinking-water-erp-template.docx", "https://raw.githubusercontent.com/apache/poi/trunk/test-data/slideshow/SampleShow.pptx", "https://www.irs.gov/pub/irs-soi/23dbalabama.xlsx"]
})
items = client.dataset(run["defaultDatasetId"]).list_items().items
print(items)
```

## Pricing

Pay per event, no subscription. The current price, and what is free, is on the [Apify Store page](https://apify.com/far003/office-docs-markdown).

## Data source & licence

The input is the set of document URLs you provide; the Actor reads the files directly. It respects the `robots.txt` of the host with an honest `User-Agent`, uses no proxies, never reaches private networks and never runs macros, scripts or embedded objects. You are responsible for having the right to process the documents you submit.

## Support

Open an issue in this repository or use the Issues tab on the Store page.

## Licence

The documentation and examples in this repository are released under the MIT licence (see `LICENSE`). The Actor itself is proprietary and runs on the Apify platform.
