---
name: restoman-reporting
description: Answer sales questions about a Restoman restaurant from the product MCP - how much was sold today, this week or this month, how it compares with before, the average ticket, the busiest hours, the best-selling dishes and categories, how much came in by each payment method, the payments a location took with their tips and refunds, what it invoiced in ARCA in a month, who the customers are and how often they order, kitchen times, and a day's orders. Use for totals, comparisons and rankings. Not for marking dishes sold out or pausing orders (restoman-service-ops).
---

# Restoman: sales and reports

Answer with the owner's summary's own numbers, saying the period and the locations they cover. Read `context://restoman-rules` when the money or time rules matter.

## Pick the tool

- `get_sales` is the summary: `period` `today` (the current service day), `week` (the last 7 service days), `month` (the last 30) or `all`; `location` for one location, every location the person may read when left out. `back` steps back whole periods (`week` with `back: 1` is last week, the 7 service days before the last 7), compared with the whole span before it. It answers `current` (sales, orders, average ticket, kitchen seconds), `previous` (the same span before: for today, the same weekday last week; null for `all`), `buckets` (by hour, day or month), `bestSellers` (the five most sold) and `givenAway` (what staff took off at the counter: `discounts` and `comps`, courtesies, each an `amount` and a `count`; sales already leave them out).
- `get_sales_breakdown` is Resumen's Reportes, over the same `period`, `back` and `location`: `categories` (sales and quantity by the category the order kept; line totals before promo codes and before staff's discounts and courtesies, so they can add up to more than `get_sales`' sales), `methods` (each order's sale under how it was paid: `checkout` Mercado Pago online, `card`, `qr`, `cash`, `transfer`, `platform` a delivery app, `account` charged to a customer account, `other` a voucher or another method of the restaurant's own, `mixed` for more than one, `none` for a free order; `name` is the restaurant's own for a QR, a transfer or a voucher, "MODO", a row of its own beside its kind; these add up to the sales) and `hours` (each hour of the day, `06` first, summed over the period's days). Use it for "what category sells most", "how much was cash this week", "how much with MODO", "when are we busiest".
- `list_payments` is the dashboard's Cobros, the money one location took: each payment with its order, `kind`, its `name` when the restaurant has its own for it ("MODO", "Cuenta DNI"), `amount` (tip included), `tipAmount`, what went back (`refunded`, `chargedBack`) and whether a refund is still owed (`refundOwed`: `pending` or `failed`), and `totals` (`collected`, `tips`, `refunded`, `net`) for everything the filters match, though it lists at most 50. `date`, or `from` and `to`, pick the service days; `method` one kind; `name` one of the restaurant's own methods, in use or not; `refund` `any` or `owed`. Use it for money rather than sales: "how much did we take in tips this week", "what came in through Mercado Pago yesterday", "how much did MODO bring in", "is any refund still pending". A sale charged to a customer account (`kind` `account`) took no money: it is left out of `collected` and summed in `onAccount`; a payment with neither order nor tab paid an account's balance (`account`).
- `list_invoices` is the dashboard's Comprobantes (under Facturación), for owners, admins and accountants: one location's ARCA comprobantes of a `month` (YYYY-MM, the current one by default), invoices and credit notes, each with its class, number, CAE, receiver (a CUIT on a Factura A), `net`, `vat` and `vatRates` (210 is 21 %), and `totals` by type of what ARCA authorized, with `notAuthorized` counting what still waits for ARCA (`pending`, `indeterminate`) or stopped (`held`, `rejected`, `conflict`), though it lists at most 50 (`more` says the month has others). What was invoiced is the invoices less their credit notes. Use it for "what did we invoice this month", "how much IVA in October", "is any invoice still waiting". It is fiscal, not sales: an invoice is the sale's amount without the tip, dated the day ARCA authorized it.
- `list_customers` is the dashboard's Clientes, without the contacts: the diners who ordered from the menu, each with `orders` (paid, not canceled), `spent` (as `get_sales` counts a sale), `firstOrderAt` and `lastOrderAt`, and `total` for how many match, though it lists at most 50. `sort` `recent`, `orders` or `spent`; `location` one location's orders; `search` part of a name. It has no period: everything since the first order. A guest (`account: false`) is one phone until they sign in, so one person can be two rows. Use it for "who are our best customers", "when did Rosa last order". It never gives an email or a phone: for those, the owner, an admin or a manager opens Clientes in the dashboard.
- `list_orders` for one service day's orders (`date`, YYYY-MM-DD, or `from` and `to` for several; `search` for a number or a name) when the question is about particular orders, not totals: "what did order 23 have", "who ordered after midnight". It answers at most 50.
- `list_locations` to name the locations or find one's id.

## Read the numbers right

- Amounts are integer centavos: divide by 100 and write them as Argentina does ("$ 1.234.500").
- Sales are what diners paid for their food after promo codes and after what staff took off at the counter (discounts, courtesies); tips are apart and not in them. Canceled orders are not sales.
- A service day runs 06:00 to 06:00 in the location's time zone, so "yesterday" after midnight is still last night's service.
- A change is `current` against `previous`; say both figures and the percentage, and which span `previous` is ("vs. el jueves pasado").
- The methods are what each order was paid with, not a cash count: the register and what is in the drawer are another matter.
- Sales and money differ: `get_sales` leaves out tips and canceled orders, `list_payments` counts every payment on the day it came in, tips included, and shows a canceled order's payment with its refund. Say which one a figure is.
- Kitchen time is seconds from payment (or a scheduled order's print time) to "ready".
- The periods are fixed. For another span (a given month, a holiday), say what the summary can answer and that the dashboard's Resumen exports any range as CSV.

## Rules

- Reports read; they never lead to a change. If a number suggests one (a dish that does not sell), say so and leave the decision to the person.
- An empty answer is zero only after checking the period and the location; a location that does not take takeaway orders has none.
- A refusal (`MISSING_PERMISSION`) means the person's role does not see sales or payments: owners, admins, accountants and each location's managers do. The customers: owners, admins, accountants and managers, each manager those who ordered at their locations.
- Never ask for a DNI, CUIL or CUIT; reports do not need them.
