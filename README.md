# Restoman para Claude

[Restoman](https://restoman.com.ar) es el sistema para restaurantes de Argentina: la carta y los pedidos para llevar con Mercado Pago, el mostrador, la cocina y las ventas. Este plugin conecta Claude con tu negocio en Restoman y le enseña a trabajar con él.

## Qué incluye

- **El servidor MCP de Restoman** (`https://api.restoman.com.ar/mcp`): las herramientas para ver los locales, la carta y lo agotado, los pedidos para llevar, las reservas, las ventas y el stock, y, si lo permitís, la plata del negocio, marcar platos agotados, pausar los pedidos, traducir la carta, cambiar sus platos y precios, y cancelar un pedido pagado y reembolsarlo.
- **Cuatro skills** que le indican a Claude cómo usarlas:

| Skill                   | Para qué sirve                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------ |
| `restoman-service-ops`  | El servicio de esta noche: qué está pendiente, qué está agotado, agotar o volver a ofrecer, qué falta comprar, pedidos, cancelar y reembolsar, reservas, pausas. |
| `restoman-reporting`    | Preguntas de ventas: cuánto se vendió, contra qué período, el ticket promedio, lo más vendido. Y de plata, si lo permitís: el resultado del mes, qué se debe, qué deja cada plato. |
| `restoman-menu-pricing` | Revisar la carta y los precios, proponer cambios y, si se lo pedís, aplicarlos.            |
| `restoman-menu-translation` | Traducir la carta al inglés: categorías, platos, descripciones y opciones.            |

## Cómo empezar

1. Instalá el plugin. En Claude Code: `/plugin marketplace add mercho40/restoman-plugin` y después `/plugin install restoman@restoman`.
2. La primera vez que Claude use una herramienta de Restoman, abre Restoman para que ingreses con tu email y el código que te llega, elijas el negocio y digas qué le dejás hacer. La conexión usa OAuth: Claude nunca ve tu email ni tu código.
3. Pedile cosas como:
   - "¿Qué tengo pendiente?"
   - "¿Qué está agotado en Palermo?"
   - "Agotá la provoleta hasta mañana."
   - "Pausá los pedidos 30 minutos."
   - "Cancelá el pedido 14 de anoche, el cliente se arrepintió." (Primero te muestra el resumen; lo cancela solo si le decís que sí.)
   - "¿Cuánto vendimos esta semana contra la anterior?"
   - "Proponé una suba del 8% en los principales, redondeada."
   - "Traducí la carta al inglés."

Necesitás ser parte de un negocio en Restoman. La guía completa está en [docs.restoman.com.ar](https://docs.restoman.com.ar/guia/asistentes).

## Qué datos envía y a dónde

- El plugin no ejecuta código en tu equipo: no tiene hooks, scripts ni servidores locales.
- El único destino es el servidor MCP de Restoman en `api.restoman.com.ar`, operado por Restoman. Claude le envía el pedido de cada herramienta y recibe los datos del negocio que conectaste.
- Actúa como vos: con lo que tu rol te permite en ese negocio y nada más, y solo con los permisos que marcaste al conectarlo. Las herramientas de lectura devuelven locales, la carta, lo agotado, los pedidos para llevar y los encargos para otro día (con el nombre y las notas que escribió cada cliente), las mesas que llaman o pidieron la cuenta, las reservas (sin el teléfono ni el email de quien reservó), las ventas, los cobros, los comprobantes, los clientes (con su nombre, sin teléfono ni email) y el stock con las recetas, sin costos. Solo si marcás ese permiso, que viene sin marcar, también la plata del negocio: el resultado y el flujo de caja del mes, cuánto se le debe a cada proveedor, el saldo de cada cuenta corriente con su nombre y cuánto cuesta y deja cada plato; nunca un CUIT, un teléfono ni un email. Las de escritura marcan platos agotados o los vuelven a ofrecer, pausan o reanudan los pedidos para llevar, escriben la traducción de la carta (los textos, marcados como traducción automática en el panel), cambian el precio de un plato, agregan uno o lo sacan de la carta, y cancelan un pedido pagado y lo reembolsan; quedan en la actividad del negocio a tu nombre, «vía» Claude.
- Cancelar y reembolsar va en dos pasos: Claude te muestra un resumen (el pedido, el nombre del cliente, el local, cómo se pagó y cómo se devuelve) y lo hace solo cuando le decís que sí, dentro de los 5 minutos. Lo que se cobró en el local lo devolvés vos ahí.
- Nunca cobra, devuelve una parte de un pedido, ni cambia personas o roles. No pide DNI, CUIL ni CUIT.
- Desconectalo cuando quieras desde el panel, en **Mi cuenta**, «Asistentes conectados»: deja de poder usar Restoman al instante.
- El tratamiento de datos se rige por la [política de privacidad](https://restoman.com.ar/privacidad) y los [términos](https://restoman.com.ar/terminos) de Restoman.

## English

Restoman is restaurant software from Argentina: the menu and takeaway orders paid with Mercado Pago, the counter, the kitchen and the sales. This plugin connects Claude to the Restoman MCP server at `https://api.restoman.com.ar/mcp` and adds four skills: tonight's service (sold-out dishes, orders, canceling and refunding one, pausing takeaway orders, what to buy), sales reports and, if you allow it, the business's money, drafting menu and price changes and, when the person asks, applying them, and translating the menu's text into English.

The plugin runs no local code. Its only destination is the Restoman MCP server, operated by Restoman, which you sign in to with your email and a one-time code through OAuth, choosing one business and what the connection may do. It acts as you, within your role there. Read tools return the business's locations, menu, sold-out state, takeaway orders and orders for another day (with the names and notes diners wrote), the tables calling or asking for the bill, bookings (without the booker's phone or email), sales, payments, invoices, customers (by name, without a phone or an email), and the stock with its recipes, without costs. Only if you tick that permission, which comes unticked, also the business's money: the month's result and cash flow, what each supplier is owed, each customer account's balance with its name, and what each dish costs and leaves; never a tax ID, a phone or an email. Write tools mark dishes sold out or back on sale, pause or resume takeaway orders, write the menu's translation (its text, marked as an automatic translation in the dashboard), change a dish's price, add a dish or take one off the menu, and cancel a paid order and refund it, recorded in the business's activity under your name, via Claude. Canceling and refunding takes two steps: Claude shows you a summary (the order, the customer's first name, the location, how it was paid and how it goes back) and goes ahead only once you say yes, within 5 minutes. It never takes payments, refunds part of an order, or changes people or roles, and never asks for government identifiers. Disconnect it any time in the dashboard, in **Mi cuenta**, under "Asistentes conectados". See the [privacy policy](https://restoman.com.ar/en/privacidad) and [terms](https://restoman.com.ar/en/terminos).

Install it in Claude Code with `/plugin marketplace add mercho40/restoman-plugin`, then `/plugin install restoman@restoman`.

Support: hola@restoman.com.ar · [docs.restoman.com.ar](https://docs.restoman.com.ar)
