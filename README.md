<p align="center"><img src="docs/header.png" alt="StockRescue: Move it before you miss it" width="100%"></p>

<p align="center"><a href="https://stockrescue-hypersall.streamlit.app/"><b>Open the live app</b></a></p>

StockRescue is an AI agent for retail owners who run several branches without a dedicated inventory employee. Every morning it shows what is about to run out, what is sitting idle, and what to do about it: transfer between branches, reorder from the supplier, or discount. The owner reviews each suggestion and approves it with one click.

Built by a team of four for the Nmkkn AI Hackathon. The app interface is in Arabic.

## The problem

One branch runs out of a product while another holds far more than it can sell. Without a shared view, the owner reorders stock the business already owns, and the surplus stays on the shelf.

## Screenshots

### Morning dashboard
![Morning report, status cards and suggestions](docs/dashboard.png)

### Product status by branch
![Stock, expected sales and coverage for each product](docs/product-status.png)

### Product page
![Seven-day forecast and the suggested action](docs/product-page.png)

## How it works

```mermaid
flowchart LR
  A[Sales and stock data] --> B[Demand forecast]
  B --> C[Inventory analysis]
  C --> D[Suggested actions]
  D --> E[Agent morning report]
  E --> F[Owner approval]
  F -->|updates stock from the next day| C
```

All figures are calculated in Python. The language model writes the report and is checked against those figures.

### 1. Data engineering

The starting point is the [Retail Store Inventory Forecasting Dataset](https://www.kaggle.com/datasets/anirudhchauhan/retail-store-inventory-forecasting-dataset) by Anirudh Singh Chauhan on Kaggle, a public synthetic dataset. Exploring it showed that it could not drive inventory decisions as it was, so we re-engineered it:

| What we found | What we built |
|---|---|
| Stock levels unrelated to sales | A 30-day stock simulation with a consistent daily balance and weekly Wednesday supply |
| Similar volumes and prices across products | A realistic sales level and price per product, and a size per branch |
| No usable demand pattern | Weekly and payday effects layered on the original daily variation |

The result is Hypersall, a fictional retailer with 5 branches, 20 products and 73,100 daily rows, with designed shortage and surplus scenarios used to verify the logic.

### 2. Demand forecasting

[Chronos-Bolt](https://huggingface.co/amazon/chronos-bolt-small) produces a zero-shot 7-day forecast with low, middle and high values. Forecasts are precomputed in `forecasts.csv`, so the app does not need PyTorch.

We evaluated it on 2,400 forecasting tasks against a 28-day moving average, using only data available before each forecast date.

### 3. Inventory analysis

Coverage is current stock divided by expected daily sales.

| Status | Meaning |
|---|---|
| Thriving | Covers 30 days or less. Flagged as running out below 4 days |
| Slow | Covers more than 30 days and another branch needs it |
| Dormant | Covers more than 30 days and no branch needs it |

### 4. Suggested actions

- **Transfer:** a branch with under 7 days of stock receives up to 14 days of cover from a branch with surplus, preferring the same zone. In simulation, a 14-day target gave 18 transfers a month against 110 for a 7-day target, with the same lost sales.
- **Order:** if a transfer is not enough, order from the supplier for the next Wednesday delivery.
- **Discount:** 20% on dormant surplus. Products recently transferred are reserved and not discounted.

### 5. The agent

The agent runs on Groq with tool calling and writes the morning report in Arabic.

- **Tools:** morning overview, suggested actions and watch list. The date is fixed by the code, not the model, and approving an action is never exposed as a tool.
- **Compact context:** tool outputs are shaped for the report, which cut the actions payload from 4,075 to 540 characters and reduced model mistakes.
- **Planned structure:** Python decides which lines the report contains and prepares Arabic count phrases.
- **Guardrails:** each line is checked for invented or misplaced numbers, missing urgent products and wrong branch names.
- **Recovery:** one retry, then a template built from the same data. Reports are cached per day and approval state.
- **Model selection:** we compared `openai/gpt-oss-120b` with `qwen/qwen3.8-27b` on the same 12 runs. They passed 100% and 92% of checks, so we chose gpt-oss.

### 6. Approvals

Approved transfers move stock the same day and supplier orders arrive on their delivery date, so later days reflect the owner's decisions.

## Results

| Measure | Result |
|---|---|
| Forecast error (WAPE), Chronos vs. 28-day average | 25.6% vs. 29.7% (13.8% lower) |
| 80% prediction interval coverage | 80.8% |
| Agent evaluation, 12 reports, first attempt | 100% passed checks, 0% invented numbers, 100% of urgent products mentioned |
| Simulated lost sales over 30 days, no action vs. approving everything | SAR 171,404 vs. SAR 4,547 |

Results are measured in simulation on the adapted dataset. Its patterns are cleaner than a real store's, so expect real conditions to be harder. The reduction in lost sales comes from the whole pipeline: the same rules with a 28-day average gave the same total. The app has not yet been tested with store owners.

## Run locally

Requires Python 3.12 or newer.

```bash
git clone https://github.com/LayanAlmashhourCodes/stockrescue.git
cd stockrescue
pip install -r requirements.txt
streamlit run app.py
```

To have the agent write the report, add a Groq key to `.streamlit/secrets.toml`. Never commit this file.

```toml
GROQ_API_KEY = "your_key"
```

Without a key, the app uses the template report.

## Project structure

| File | Role |
|---|---|
| `app.py` | Streamlit interface |
| `agent.py` | Agent, tools, report checks and fallback |
| `forecast.py` | Reads the precomputed forecasts |
| `inventory.py` | Product status and coverage |
| `suggestions.py` | Transfer, order and discount rules |
| `simulate.py` | Approvals and stock recalculation |
| `data.csv`, `forecasts.csv` | Data and forecasts |

## Tech stack

Python, pandas, Streamlit, Altair, Chronos-Bolt, Groq, Google Colab, and Claude as an AI assistant.

## Team

- [Layan Al-Mashhour](https://github.com/LayanAlmashhourCodes)
- [Areej Al-Asiri](https://github.com/AryjAlassiri)
- [Sara Mohamed](https://github.com/sara-mohamedQ)
- [Lina Al-Nami](https://github.com/linaalnami)
