---
name: restoman-menu-translation
description: Translate a Restoman restaurant's menu into English (or another of Restoman's languages) through the product MCP - categories, dishes and their descriptions, option groups and options - for diners who read the menu under /en. Use when someone asks to translate the carta, to finish or fix its English, or what is still untranslated. Not for changing dishes, descriptions in Spanish or prices (restoman-menu-pricing drafts those).
---

# Restoman: the menu in another language

Diners who open a Restoman menu in English (the diner's `/en` pages) see each row's translation where there is one, and the Spanish the restaurant wrote where there is none. Read `context://restoman-rules` (or `get_rules`, the same text) once before the first change.

## Gather

- `list_locations`, then `get_menu_translations` for the location (`locale` en-US unless the person asks for another). Locations that share one carta share its translations: translate it once.
- Each row has its own text (`name`, `description`), as the restaurant wrote it in `contentLocale`, and its `translation`: null (not translated), `stale: true` (the dish changed since: it no longer shows), `source: "machine"` (written by an agent, shown, waiting for the team to check it) or `source: "staff"` (the team's own).
- Say what is left before writing: how many rows, how many untranslated, how many stale.

## Translate

- Natural menu English, as a US menu would say it; short, as the Spanish is. Describe what is in the dish and nothing it does not have.
- Keep proper names as they are: the restaurant's own dish names ("Gramajo", "Cuarto de Libra", "Panchurri"), brands ("Heinz"), and names already in English. A name kept as it is still needs its translation row, so it counts as done; translate its description.
- Argentine words with no plain English one keep theirs, explained once if needed: "chimichurri", "salsa criolla", "milanesa" can stay; "papas fritas" is "fries", "medallón" is "patty", "a la plancha" is "griddled", "pan de molde" is "sandwich bread".
- Options read as the diner picks them: "Solo la hamburguesa" is "Just the burger", "+ Papas fritas" is "+ Fries".
- A description left empty in Spanish stays empty (send null).

## Write

- `set_translations` with up to 100 rows a call (`kind`, `id`, `name`, and `description` for categories and products). Send the whole carta in as few calls as that allows.
- It keeps what the team wrote and still matches the dish (`kept` in the answer). Pass `replace: true` only when the person asks to redo those too.
- What you write shows to diners at once, marked "Traducción automática" in the dashboard until someone on the team saves it there.
- If a call fails or its answer is unclear, read `get_menu_translations` again and continue from what is there.

## Hand over

- Say how many rows were written, kept and left, and where to check them: dashboard, **Carta**, the menu, **⋮ › Traducir** (its **Automáticas** filter lists what you wrote). The Guía explains it: https://docs.restoman.com.ar/guia/traducir.
- Without `menu:translate` (`insufficient_scope`), offer the translations as a table for the person to enter under **Traducir**, or to connect again allowing "Traducir la carta".

## Rules

- Never change the Spanish text, the dishes or their prices: this skill writes translations only.
- Never ask for a DNI, CUIL or CUIT.
