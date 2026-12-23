# Parallax-9

Parallax-9 is Mike's cyberpunk area of Artheria. This folder holds its tech catalogues: cyberdecks, cyberware and street gear. The CSV files are the source data. A future character generator will read them, so keep the column headers and names stable.

## Files

| File | Rows | Columns | What it lists |
|---|---|---|---|
| [Cyberdecks.csv](Cyberdecks.csv) | 32 | `name, manufacturer, type, speed, memory, data_wall, ports, cost_cr, notes, description` | Hacking decks, from street Skiffs to the Ashgrove Bastion |
| [Cyberware.csv](Cyberware.csv) | 473 | `category, subcategory, name, function` | Implants and augmentations: bioware, chipware, cyberlimbs, cyberoptics, cyberweapons, neuralware and more. `OPTION` and `BUILTIN` subcategories mark add-ons and built-ins |
| [Gear.csv](Gear.csv) | 593 | `category, name, function` | Everything else: armor and clothing, drugs, medical, security, survival, transport and services |
| [Weapons.csv](Weapons.csv) | 10 | `category, name, cost_cr, function` | Starting weapons, from palm pistols to grenade launcher rigs |
| [Vehicles.csv](Vehicles.csv) | 9 | `name, type, cost_cr, function` | Ways to get around, from pedal carts to corp limos |
| [Lifepaths.csv](Lifepaths.csv) | 14 | `category, name, function` | Upbringing, past jobs, exile and turning points |
| [Contacts.csv](Contacts.csv) | 9 | `name, role, faction, function` | Fixers, doctors, cops and others a character knows |
| [Names.csv](Names.csv) | 32 | `type, name` | Handles, given names and family names |
| [Reputations.csv](Reputations.csv) | 10 | `name, function` | Street reputations and debts that give a character a hook |
| [Housing.csv](Housing.csv) | 7 | `name, cost_cr, function` | Places to live, from a bunk in a squat to a corp penthouse. Overlaps the housing rows in `Gear.csv` |
| [Jobs.csv](Jobs.csv) | 9 | `name, client, pay_cr, function` | Fixer gigs a character can start with |
| [Districts.csv](Districts.csv) | 8 | `name, danger, function` | Parallax-9 neighbourhoods and how dangerous they are |
| [Factions.csv](Factions.csv) | 8 | `name, type, colour, function` | Gangs, corps, guilds and other groups |
| [Looks.csv](Looks.csv) | 15 | `category, trait, function` | Appearance traits: hair, eyes, skin, scars, clothing and accessories |
| [Programs.csv](Programs.csv) | 9 | `name, type, function` | Software to run on a cyberdeck |
| [Companions.csv](Companions.csv) | 8 | `name, type, function` | Drones, animals and friends a character might have |
| [Rumours.csv](Rumours.csv) | 9 | `name, district, function` | Street gossip and leads, tied to a district |
| [Slang.csv](Slang.csv) | 12 | `term, meaning, example` | Street terms and phrases for flavour and NPC dialogue |
| [Implants-Lite.csv](Implants-Lite.csv) | 12 | `name, tier, cost_cr, function` | Cheaper cyberware in Budget, Standard and Premium tiers |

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
