# Threads Scraper

## Switch from FuturizeRush in 10 seconds

**From $0.11/1K results, all-in, $0 start, no login. 19x cheaper than the most used Threads scraper on Apify.** Change one Actor ID and keep your input:

```diff
- run = client.actor("futurizerush/meta-threads-scraper").call(run_input=run_input)
+ run = client.actor("deepmine/threads-scraper").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/threads-scraper -->
| Price per 1,000 results | This Actor | `futurizerush/meta-threads-scraper` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.13** | $2.50 | 19x |
| Starter | **$0.13** | $2.50 | 19x |
| Scale | **$0.12** | $2.50 | 20x |
| Business | **$0.11** | $2.50 | 22x |
| Start fee | **$0** | $0.02 per GB of memory on Free, $0.005 on paid plans | |

USD per 1,000 results, Apify Store list prices checked December 24, 2026. The headline is the smallest gap of the four plans, rounded down. Add-ons of the other Actor are left out. You need an Apify account and token to run it.

**Input mapping:** keep your `mode`, usernames, search terms or post links. Posts, replies and profiles each count as one result. Not offered: engagement thresholds, monitoring stores and AI labels.

**Ready to import:** the [n8n workflow](n8n/workflow.json) and [MCP config](mcp/config.json) in this repo. More n8n, Make and MCP files are in [our templates](https://github.com/Preternix/apify-n8n-templates) and on [preternix.com](https://preternix.com/templates/). See also the [Actor's page](https://preternix.com/scrapers/threads-scraper/) there.

Search public Threads posts and collect their text, timestamps, and engagement counts. These examples call the hosted [Apify Actor](https://apify.com/deepmine/threads-scraper) and return its default dataset as JSON.

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

### Switch from Lergassy in 10 seconds

Change the Actor ID to `deepmine/threads-scraper`. The last column says what happens to a saved input.

<!-- price-sync: ignore -->
| You use today | Starter | Business | Cheaper | Your input |
| --- | ---: | ---: | ---: | --- |
| `lergassy/threads-scraper` | $1.80 to **$0.13** | $1.40 to **$0.11** | **12x** | `mode`, usernames, search terms and post links are read |

USD per 1,000 results, Apify Store list prices checked December 24, 2026. "Cheaper" is the smallest gap over the Free, Starter, Scale and Business plans, rounded down. Start fees and add-ons of the other Actors are left out. Compare a small run with the columns your code reads before you move a schedule.

## Copy-paste quickstart

Each snippet runs [Threads Scraper](https://apify.com/deepmine/threads-scraper) by its permanent Actor ID, `MAvpwAYaQhXHXvfZX`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("MAvpwAYaQhXHXvfZX").call(  # Threads Scraper
    run_input={
        "searchQueries": ["coffee"],
        "searchType": "posts",
        "maxItemsPerInput": 10,
        "includeReplies": False,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('MAvpwAYaQhXHXvfZX').call( // Threads Scraper
  {
    searchQueries: ['coffee'],
    searchType: 'posts',
    maxItemsPerInput: 10,
    includeReplies: false,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/MAvpwAYaQhXHXvfZX/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries":["coffee"],"searchType":"posts","maxItemsPerInput":10,"includeReplies":false}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/MAvpwAYaQhXHXvfZX/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"searchQueries\":[\"coffee\"],\"searchType\":\"posts\",\"maxItemsPerInput\":10,\"includeReplies\":false}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "8b47456b-d8a4-53f4-9e7e-45a822fcc979",
      "name": "Threads Scraper",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/MAvpwAYaQhXHXvfZX/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"searchQueries":["coffee"],"searchType":"posts","maxItemsPerInput":10,"includeReplies":false}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-threads-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/threads-scraper"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 10 posts for one search, no replies.
- [`profile-posts.json`](examples/presets/profile-posts.json): one profile and its 20 latest posts.
- [`recent-keyword-posts.json`](examples/presets/recent-keyword-posts.json): the 25 most recent posts for one phrase.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/threads-scraper` works too (`deepmine~threads-scraper` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell from your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one command from the repository root. Each starts a separate, billable run.

| Client | Command |
| --- | --- |
| [Python 3.10+](examples/python/run.py) | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | `bash examples/curl/run.sh` |

Append `--dry-run` to preview the input without a token or network request. To use your own input, pass its JSON file path as an argument. For runs that take longer than five minutes, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the finished run’s dataset.

<details>
<summary>Call the API directly</summary>

Run from the repository root with `APIFY_TOKEN` set. Each snippet uses the same example input.

**Python**

```python
import json
import os
from pathlib import Path
from urllib.request import Request, urlopen

request = Request("https://api.apify.com/v2/acts/deepmine~threads-scraper/run-sync-get-dataset-items",
                  data=Path("examples/input.json").read_bytes(),
                  headers={"Content-Type": "application/json"})
request.add_unredirected_header("Authorization", f"Bearer {os.environ['APIFY_TOKEN']}")
with urlopen(request, timeout=310) as response:
    print(json.load(response))
```

**JavaScript (Node.js)**

```javascript
import { readFile } from 'node:fs/promises';

const response = await fetch('https://api.apify.com/v2/acts/deepmine~threads-scraper/run-sync-get-dataset-items', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APIFY_TOKEN}`, 'Content-Type': 'application/json' },
  body: await readFile('examples/input.json'),
  redirect: 'error',
});
if (!response.ok) throw new Error(`Apify returned HTTP ${response.status}`);
console.log(await response.json());
```

Save the JavaScript as an `.mjs` file and run it with Node.js.

**curl (Bash)**

```bash
curl --disable --silent --show-error --fail --max-time 310 \
  --header 'Content-Type: application/json' --header @- \
  --data-binary @examples/input.json \
  'https://api.apify.com/v2/acts/deepmine~threads-scraper/run-sync-get-dataset-items' <<< "Authorization: Bearer ${APIFY_TOKEN:?Set APIFY_TOKEN}"
```

</details>

## Example input

Find up to five posts for one search phrase without collecting reply threads. See the [input form](https://apify.com/deepmine/threads-scraper/input-schema) for more options.

```json
{
  "searchQueries": [
    "coffee"
  ],
  "searchType": "posts",
  "maxItemsPerInput": 5,
  "includeReplies": false
}
```

## Output fields

Selected fields from the hosted dataset definition. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `postId` | Post ID |
| `username` | Author handle |
| `text` | Post text |
| `url` | Post URL |
| `createdAt` | Publication time |
| `likeCount` | Observed like count |
| `replyCount` | Observed reply count |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check [current pricing](https://apify.com/deepmine/threads-scraper/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Result | $0.13 | $0.13 | $0.12 | $0.11 | $0.11 | $0.11 | One Threads post, reply or profile in your dataset. Each item is charged once per run, however many inputs find it. |

## MCP

Merge the `mcpServers` entry from [this config](mcp/config.json) into your Claude Desktop or Cursor configuration. Replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` and requires Node.js 22 or later.

```json
{
  "mcpServers": {
    "threads-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/threads-scraper",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Find up to five Threads posts about coffee. Return post URLs, text, and like counts.

## n8n

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to fetch the example dataset.

The companion examples use the [MIT License](LICENSE).
