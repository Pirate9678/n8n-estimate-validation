# Quote validation

Calculate the signed percentage difference between actual and estimated costs. Accept values within ±10%, including the boundary. Missing or invalid amounts and larger differences require review. No invoice is modified.

## Contents

- [Run in n8n](#run-in-n8n)
- [Run via HTTP](#run-via-http)
- [Check the code](#check-the-code)

## Run in n8n

1. Import **workflow.json** into a new n8n workflow.
2. Click **Execute workflow**. The manual trigger loads synthetic records. No credentials are needed.
3. Open **Route** to see the results. To try other inputs, edit **Sample payload** and run again.

With the included sample, expect two quotes accepted within tolerance and two sent for review, in that order.

Manual Trigger → Sample payload → Normalize → Validate → Calculate → Route

## Run via HTTP

Import **webhook.json** separately. For a local test, select **Listen for test event** and use the test URL from the Webhook node.

```sh
curl --fail-with-body -H 'Content-Type: application/json' --data-binary @sample.json http://localhost:5678/webhook-test/portfolio-estimate-validation
```

Send a JSON object containing a records array of 1–25 flat objects, up to 16,000 characters. The response is an ordered array of decisions. The included sample returns Accepted, Accepted, Review, Review.

This endpoint processes synthetic data without authentication. For hosting, restrict traffic at the gateway and set rate limits before publishing. The allowed browser origin is the portfolio. CORS does not authenticate callers. Use the production URL after publishing.

## Check the code

Run `node test.cjs` with Node.js 20 or later. This checks the connections and runs the JavaScript in both exports against fixtures without starting n8n. Only run trusted exports.
