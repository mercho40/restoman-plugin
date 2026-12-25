---
name: restoman-menu-pricing
description: Review a Restoman restaurant's menu and prices and draft changes - which dishes sell, which do not, what a price change would mean, how the menu reads to diners - and, when the person asks and the connection allows it, apply them - a dish's price, a new dish, a dish taken off the menu or brought back. Use when someone asks to review, compare, rework or change the carta or its prices. Not for marking dishes sold out (restoman-service-ops).
---

# Restoman: the menu and its prices

Help the person decide about their carta; `context://restoman-rules` (or `get_rules`, the same text) has the money and time rules. Start with a draft. Apply it only when the person asks for that change, and only with the `menu:write` permission.

## Gather

- `list_locations`, then `get_menu` for the location: categories in order, each dish with its price (integer centavos), its description, its option groups (with what each option adds) and whether it is sold out.
- `get_product_sales` for that location (the last 30 days when no days are given): what each dish sold, those that sold none at 0. `sort: "least"` starts with what sells least.
- Locations that share one carta show the same dishes, but for those one of them doesn't sell: `get_menu` names them apart there, in `notSold`, and `list_products` says where each isn't sold (`notSoldAt`). A location may also have its own price for a dish: `get_menu`'s `price` is the one in force there, and `menuPrice`, when it is not null, is the carta's. Compare prices location by location; their sales differ too.
- The carta and each category may carry `hours` (null: always): diners see them only then, and order from them only then. A lunch category with weak sales may just be short hours; weigh that before proposing to drop it.
- `list_products` finds a dish by name or exact barcode across every menu, and with `archived: true` the ones taken off.

## Draft

- Present a proposal as a table: dish, price now, price proposed, the change in percent, and why. Write prices as Argentina does ("$ 12.500"), rounded the way the carta already is (to the hundred, or to 500).
- A rise across the board: apply the percentage the person gave and round each price as above. Say which dishes it leaves out, if any.
- Descriptions: keep the restaurant's voice and language; say what is in the dish, nothing it does not have. Dietary marks are the dashboard's to set.
- What a dish costs and leaves is in `get_product_sales`' `costed`, only with the `finance:read` permission and for someone who sees costs in the dashboard (null: its cost is not known, or it sold none in those days). Without it, say that costs are not in this connection, and never guess one.

## Apply

- Only on an exact request ("subí la milanesa a $ 13.000") or after the person approves the table you drafted. Analysis never becomes a change.
- `set_price` with the dish's id and the new price in centavos, one dish a call; for a table, one call per row the person approved. Then `get_menu` once and report what changed. A price ten times today's or more, or a tenth of it or less, is refused: it is usually pesos sent as centavos. If it is right, tell the person both prices and, on their yes, call again with `meant: true`. It sets the carta's price: a location with its own price for the dish keeps it, and that is changed on the location's **Agotados** board in the dashboard.
- `create_product` with the name, the price, the description the person gave and the categories' ids from `get_menu`. Make it once; if the answer is unclear, look for it with `list_products` before calling again. Barcodes, options, photos and dietary marks are set in the dashboard.
- `set_product_archived` with `archived: true` takes a dish off every menu of every location; `false` brings it back. Tonight's shortage is `set_sold_out` at one location instead (restoman-service-ops). To stop selling a dish at one location and not the others, or sell it there again, the person uses the dashboard: the dish's page, **Se vende en**.
- Every change shows to diners at once, and is recorded in the business's activity under the person's name, via this agent.
- Without `menu:write` (`insufficient_scope`), hand the draft over: dashboard, **Carta**, each dish's page, or connect again allowing it. A refusal naming `MISSING_PERMISSION` means the person's role does not change the menu (a manager's does not): say so.

## Rules

- Never present a draft as done, nor a change as made before its answer says so.
- Never ask for a DNI, CUIL or CUIT.
- How each step works in the dashboard: https://docs.restoman.com.ar/guia/productos.
