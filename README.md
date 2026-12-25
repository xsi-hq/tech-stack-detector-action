# Tech Stack Detector (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/tech-stack-detector/

GitHub Action that runs the public Apify Actor [xsi/tech-stack-detector](https://apify.com/xsi/tech-stack-detector) and writes the dataset rows to results.json.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run Tech Stack Detector
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/tech-stack-detector-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          urls: |
            wordpress.org
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: tech-stack
          path: tech-stack
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| urls | yes |  | Domains or full URLs, one per line. Up to 5000 per run. |
| output-dir | no | tech-stack | Directory where results.json is written. |
| check-dns | no | true | If true, read public DNS records for email and DNS providers. Schema default is true. |
| min-confidence | no | 50 | Hide detections below this confidence, from 0 to 100. |
| only-categories | no |  | Optional categories, one per line, for example CMS or Analytics. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/tech-stack-detector/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one analysed website costs $0.0012. Invalid or duplicate inputs, unreachable sites and bot walls are free. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/tech-stack-detector
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/tech-stack-detector
- XSI-Ai: https://xsi-ai.com


## n8n workflow

Importable n8n workflow: [n8n/tech-stack-detector-n8n.json](n8n/tech-stack-detector-n8n.json). It calls the public paid Apify Actor [xsi/tech-stack-detector](https://apify.com/xsi/tech-stack-detector) at `https://api.apify.com/v2/acts/xsi~tech-stack-detector/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/tech-stack-detector-make.json](make/tech-stack-detector-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/tech-stack-detector](https://apify.com/xsi/tech-stack-detector) at `https://api.apify.com/v2/acts/xsi~tech-stack-detector/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/tech-stack-detector-activepieces.json](activepieces/tech-stack-detector-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/tech-stack-detector](https://apify.com/xsi/tech-stack-detector) at `https://api.apify.com/v2/acts/xsi~tech-stack-detector/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
