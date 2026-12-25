# AI Review Responder

An end-to-end proof of concept that uses Claude (Anthropic API) to analyse restaurant reviews by aspect and draft a personalised manager reply for every customer.

Built in Google Colab for a demo South Indian café, **Kaapi Junction** (Indiranagar, Bengaluru).

## What it does

1. Takes customer reviews exported from the café's website (JSON).
2. Loads them into a pandas table and runs basic analysis (review length in characters, words, sentences).
3. Cleans the text (extra spaces, stray characters) before any AI call, to cut input tokens and cost.
4. Uses Claude to label sentiment: overall, plus **Food Quality, Service and Ambience**, with the phrases that support each label.
5. Uses Claude to write a short, personalised manager reply for each review (max 3 sentences, no generic apologies).
6. Exports the results to Excel for a review dashboard, and to JSON to post the replies back on the website.

## Architecture

```
Kaapi Junction site ──export JSON──▶ Google Colab (client)
                                         │  pandas: load, analyse, clean
                                         │  Anthropic SDK ──HTTPS──▶ Claude API (Anthropic servers)
                                         │  ◀── JSON: sentiment + aspects + manager reply
                                         ▼
                     results_class.xlsx ──▶ HTML review dashboard
                     manager_responses.json ──▶ import on the site (replies under each review)
```

## Tech stack

| Part | Tool |
|---|---|
| Notebook / client | Google Colab (Python) |
| Data handling | pandas, regex |
| AI | Anthropic Python SDK, model `claude-haiku-5-5` |
| Secrets | Colab Secrets (`ANTHROPIC_API_KEY`), never in the code |
| Outputs | Excel (.xlsx), JSON |

## Results (21 reviews)

- Average rating: **3.48 / 5**
- Overall sentiment: **10 positive, 7 negative, 4 neutral**
- Weakest area: **Service & Ambience** (avg 1.75, 75% negative), the clear priority for the manager
- A tailored manager reply drafted for all 21 reviews and shown live on the site after import

## Cost optimisation

- **Input tokens:** text cleaned before the AI step; short, focused prompts.
- **Output tokens:** JSON-only answers with fixed labels, a 3-sentence limit on replies, `max_tokens` set, extended thinking turned off.
- **Model choice:** Haiku is fast and far cheaper than Sonnet or Opus, and classification plus short replies don't need a bigger model.
- **One call per review** returns both the analysis and the reply.

## Testing

- Every prompt tried on one review first, then on known positive, mixed and negative reviews.
- Spot check of the first three full outputs, plus a parse check so no review came back unlabelled.
- Replies read by a human before import: the AI drafts, the manager approves.

## Screenshots

**Colab results table**

![Colab results table](screenshots/colab_results_table.png)

**Dashboard: priority areas**

![Dashboard priority areas](screenshots/dashboard_priority_areas.png)

More in the [screenshots](screenshots/) folder: manager replies on the site for positive, mixed, negative and neutral reviews, and the dashboard views.

## Repository files

| File | What it is |
|---|---|
| `customer_review.ipynb` | Full Colab notebook with code and outputs |
| `kaapi_junction_reviews_export.json` | Input: 21 reviews exported from the site |
| `results_class.xlsx` | Output: sentiment, aspects and manager replies (dashboard input) |
| `manager_responses.json` | Output: replies matched by `review_id`, imported back to the site |
| `screenshots/` | Proof of results |

## Test it with your own demo site and dashboard

You can build your own test setup in minutes with any AI tool (vibe coding):

- **Demo review site:** pick any business where customers leave feedback, such as a hotel, a café or an e-commerce store. Add reviews, export them as JSON, and import `manager_responses.json` to show each manager reply under its review.
- **Dashboard:** a simple HTML simulator where you upload `results_class.xlsx` and see KPIs (average rating, sentiment split), bar and pie charts, and the weakest areas to fix first.
  
## How to run

1. Open `customer_review.ipynb` in Google Colab.
2. Add your Anthropic API key in Colab Secrets as `ANTHROPIC_API_KEY`.
3. Run the cells in order and upload `kaapi_junction_reviews_export.json` when asked.
4. Download `results_class.xlsx` and `manager_responses.json` at the end.

## Going to production

In a real deployment the JSON export and import would be replaced by the review platform's own API (for example Google Business Profile), with a database to track reply status, a scheduled job, a manager approval screen, and the Batch API plus prompt caching to cut cost at scale.

## License

MIT
