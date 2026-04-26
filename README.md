# GrowthRadar

> Shopify analytics for merchants who want clarity, not complexity.

📦 **Live on the Shopify App Store** — approved April 2026

---

## The problem

Shopify's native analytics give merchants numbers without context. Revenue is there, but understanding *why* it moved — which customers drove it, whether AOV is trending up or down, how returns are eating into margin, whether the customer base is growing or churning — requires either expensive third-party tools or hours in spreadsheets.

GrowthRadar surfaces the metrics that actually matter for a growing Shopify store in one clean view, without the complexity or price tag of enterprise analytics platforms.

---

## Who it's for

Shopify merchants doing meaningful volume who need more signal than the native dashboard provides, but don't need the overhead of a full BI platform.

---

## What it tracks

- **Revenue** — total, by period, trend
- **Orders** — volume, frequency, patterns
- **AOV (Average Order Value)** — over time, by segment
- **LTV (Customer Lifetime Value)** — cohort-level view
- **Returns** — rate, impact on net revenue
- **Customer mix** — new vs returning, acquisition vs retention balance

---

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React + Shopify Polaris design system |
| Backend | Node.js / Express |
| Database | MongoDB |
| Platform | Shopify App Store (approved) |
| Auth | Shopify OAuth |
| Data | Shopify REST + GraphQL APIs |

---

## Key technical decisions

**Shopify Polaris for UI.** Using Polaris keeps the interface consistent with the Shopify admin merchants already use daily. Lower learning curve, faster adoption, and it passes Shopify's app review requirements cleanly.

**MongoDB for analytics data.** Flexible document structure suits the variable shape of Shopify order and customer data better than a rigid relational schema, and scales horizontally without restructuring as data volume grows.

**Merchant-first data model.** All analytics are scoped strictly to the installing merchant's store. No cross-merchant data aggregation, no benchmarking features that require pooling data. Clean, simple, privacy-respecting.

---

## Pricing

| Plan | Price | Trial |
|---|---|---|
| Starter | £15/mo | 7 days free |
| Growth | £29/mo | 7 days free |

---

## Status

Approved and live on the Shopify App Store since April 22, 2026. Currently in 60-day organic growth test (App Store traffic only).
