# Parallax-9

Parallax-9 is Mike's cyberpunk area of Artheria. This folder holds its tech catalogues: cyberdecks, cyberware and street gear. The CSV files are the source data. A future character generator will read them, so keep the column headers and names stable.

## Files

| File | Rows | Columns | What it lists |
|---|---|---|---|
| [Cyberdecks.csv](Cyberdecks.csv) | 32 | `name, manufacturer, type, speed, memory, data_wall, ports, cost_cr, notes, description` | Hacking decks, from street Skiffs to the Ashgrove Bastion |
| [Cyberware.csv](Cyberware.csv) | 473 | `category, subcategory, name, function` | Implants and augmentations: bioware, chipware, cyberlimbs, cyberoptics, cyberweapons, neuralware and more. `OPTION` and `BUILTIN` subcategories mark add-ons and built-ins |
| [Gear.csv](Gear.csv) | 593 | `category, name, function` | Everything else: armor and clothing, drugs, medical, security, survival, transport and services |

## Notes on the data

- Cyberdeck `speed`, `memory`, `data_wall` and `ports` are numeric. `speed` is a modifier (`+1`, `0`), and `cost_cr` is in credits.
- Cyberware and gear `function` text describes the effect only. It gives no game statistics.
- Some cyberware rows are variants of the same name in different categories, such as *Interface Cables* and *Weapon Link*. Keep them distinct when generating characters.
- The data is taken as written. Any stat rules, costs or limits for character generation are still to be designed.

## Planned use: character generation

The CSVs are intended as the item pool for a character generator. Possible uses, to be decided:

- Rolling a character's starting deck, cyberware and gear by category
- Filtering by cost or category, for example limiting a street character to budget decks
- Checking which options conflict or depend on each other, such as `OPTION` items that need a parent item

Nothing in this folder defines those rules yet. The generator belongs in the consuming project, per the repo's rules, and reads these files without changing them.

## Sources

Catalogue text is unattributed in the source files. Credit any new entries or author names here when they arrive, and add the source to the sources table in `ARTHERIA.md`.
