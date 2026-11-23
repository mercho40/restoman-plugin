---
name: restoman-reporting
description: Answer sales questions about a Restoman restaurant from the product MCP - how much was sold today, this week or this month, how it compares with before, the average ticket, the busiest hours, the best-selling dishes and categories, how much came in by each payment method, kitchen times, and a day's orders. Use for totals, comparisons and rankings. Not for marking dishes sold out or pausing orders (restoman-service-ops).
---

# Restoman: sales and reports

Answer with the owner's summary's own numbers, saying the period and the locations they cover. Read `context://restoman-rules` when the money or time rules matter.

## Pick the tool

- `get_sales` is the summary: `period` `today` (the current service day), `week` (the last 7 service days), `month` (the last 30) or `all`; `location` for one location, every location the person may read when left out. `back` steps back whole periods (`week` with `back: 1` is last week, the 7 service days before the last 7), compared with the whole span before it. It answers `current` (sales, orders, average ticket, kitchen seconds), `previous` (the same span before: for today, the same weekday last week; null for `all`), `buckets` (by hour, day or month) and `bestSellers` (the five most sold).
- `get_sales_breakdown` is Resumen's Reportes, over the same `period`, `back` and `location`: `categories` (sales and quantity by the category the order kept; line totals before promo codes, so they can add up to more than `get_sales`' sales), `methods` (each order's sale under how it was paid: `checkout` Mercado Pago online, `card`, `qr`, `cash`, `transfer`, `platform` a delivery app, `mixed` for more than one, `none` for a free order; these add up to the sales) and `hours` (each hour of the day, `06` first, summed over the period's days). Use it for "what category sells most", "how much was cash this week", "when are we busiest".
- `list_orders` for one service day's orders (`date`, YYYY-MM-DD, or `from` and `to` for several; `search` for a number or a name) when the question is about particular orders, not totals: "what did order 23 have", "who ordered after midnight". It answers at most 50.
- `list_locations` to name the locations or find one's id.

## Read the numbers right

- Amounts are integer centavos: divide by 100 and write them as Argentina does ("$ 1.234.500").
- Sales are what diners paid for their food after promo codes; tips are apart and not in them. Canceled orders are not sales.
- A service day runs 06:00 to 06:00 in the location's time zone, so "yesterday" after midnight is still last night's service.
- A change is `current` against `previous`; say both figures and the percentage, and which span `previous` is ("vs. el jueves pasado").
- The methods are what each order was paid with, not a cash count: the register and what is in the drawer are another matter.
- Kitchen time is seconds from payment (or a scheduled order's print time) to "ready".
- The periods are fixed. For another span (a given month, a holiday), say what the summary can answer and that the dashboard's Resumen exports any range as CSV.

## Rules

- Reports read; they never lead to a change. If a number suggests one (a dish that does not sell), say so and leave the decision to the person.
- An empty answer is zero only after checking the period and the location; a location that does not take takeaway orders has none.
- A refusal (`MISSING_PERMISSION`) means the person's role does not see sales: owners, admins, accountants and each location's managers do.
- Never ask for a DNI, CUIL or CUIT; reports do not need them.
