---
name: restoman-menu-pricing
description: Review a Restoman restaurant's menu and prices and draft changes - which dishes sell, which do not, what a price change would mean, how the menu reads to diners - for the person to make in the dashboard. Drafts only, never changes the menu or a price. Use when someone asks to review, compare or rework the carta or its prices. Not for marking dishes sold out (restoman-service-ops).
---

# Restoman: the menu and its prices

Help the person decide about their carta; `context://restoman-rules` has the money and time rules. Everything here is a draft: this connection cannot edit dishes, categories or prices, and that is on purpose. The person makes the change in the dashboard, under **Carta**.

## Gather

- `list_locations`, then `get_menu` for the location: categories in order, each dish with its price (integer centavos), its description, its option groups (with what each option adds) and whether it is sold out.
- `get_sales` with `period: "month"` (or `week`) for that location: `bestSellers` and the totals. Only the five best sellers are named; say so before judging the rest.
- Locations that share one carta show the same menu; their sales differ.
- The carta and each category may carry `hours` (null: always): diners see them only then, and order from them only then. A lunch category with weak sales may just be short hours; weigh that before proposing to drop it.

## Draft

- Present a proposal as a table: dish, price now, price proposed, the change in percent, and why. Write prices as Argentina does ("$ 12.500"), rounded the way the carta already is (to the hundred, or to 500).
- A rise across the board: apply the percentage the person gave and round each price as above. Say which dishes it leaves out, if any.
- Descriptions: keep the restaurant's voice and language; say what is in the dish, nothing it does not have. Dietary marks are the dashboard's to set.
- Say what the menu cannot tell: costs and margins are not in this connection.

## Hand over

- End with where to make it: dashboard, **Carta**, the menu, each dish's page (price, description), and that a change shows to diners at once.
- If the person asks you to apply it, say that this connection only drafts, and that the Guía explains each step: https://docs.restoman.com.ar/guia/productos.

## Rules

- Never present a draft as done.
- Never ask for a DNI, CUIL or CUIT.
