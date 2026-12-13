# Backlog

Work to do on the lore repo and the tools that read it, kept here so it isn't lost between sessions. Newest at the top of each section. Mark an item done by moving it to *Done*, with the date.

## Standardization: keeping the data consistent

The aim: every note can be read the same way by a person, by the Compendium and by a game, and nothing important lives only in a picture.

1. **A text description for every picture of an entity.**
   - Any note with a portrait or scene gets an `## Appearance` section (for a place, *What it looks like*) describing what the picture shows: build, face, hair, clothing, gear, colours, setting. It should be complete enough to redraw from, so that the entity can still be pictured if the image is lost, and so screen readers and games have it.
   - Each picture's embed also carries a short alt text. Obsidian's `![[file.webp]]` has no alt text, so use the Markdown form, `![Father Lirien Vence, a horned priest with a lantern staff](images/portraits/father-lirien-vence.webp)`, or an `image_alt` property.
   - *Started:* [[Father Lirien Vence]]. *Next:* the 16 portraits added from Drive, and the 10 *Story of Zerith* plates.
2. **Properties on every entity note,** not only ideas: `type`, `status` (`idea`, `draft` or `canon`), `tags`. Use `aliases` for other names, `created_by` for others' characters, and `origin` for outside sources. Dates are written as `YYYY-MM-DD`.
3. **A fixed vocabulary.**
   - **Danger:** none, low, moderate, high or deadly.
   - **`type`:** the list in `CLAUDE.md`.
   - **`tags`:** a short shared list kept in this file, so the same thing isn't tagged three ways (`npc` vs `NPC` vs `non-player`).
4. **The same sections in the same order, per type.**
   - **Character:** Appearance, At a glance, Roll tables, Open threads.
   - **Location:** What it looks like, At a glance, Areas, Roll tables, Open threads.
   - **Creature:** Appearance, At a glance, Roll tables, Open threads.
   - *At a glance* always uses the same field names (Kind, Danger, Found, People, Trade).
5. **Names.**
   - One canonical spelling per entity. Variants go in `aliases` and in *Appendix: Names and their variants* in `ARTHERIA.md`.
   - A `title` property where the display name can't be a file name. *What Is Love?* loses its question mark today.
   - Merge the duplicate King Teofilo entries ("Teofilo 'Filo the Amoureux' Blackthorn" and "King Teofilo Blackthrone").
6. **Pictures.**
   - Lowercase-hyphenated file names, one folder per set under `images/`, webp at 1200 px or less.
   - Each picture is named after what it shows, never left with a generator's name.
   - Keep a record of where each came from (Drive folder, artist, generator) in the note's `origin` or a credits line.
7. **Links.** Fix or write the notes for the 25 wiki links that point at nothing (Gruum, Cerwind, Terry, Hands, St. Rafael, ...). Link a place's main note, not its folder.
8. **Credits.** Every character played or made by someone other than Mike gets `created_by`. Every story from a session gets its author and source in the sources table of `ARTHERIA.md`.

## Checks the Compendium could run (in the ArtheriaCompendium repo, not here)

At build time, warn without failing on:
- a picture with no description or alt text
- an entity note with no `type` or `status`
- a roll table whose rows don't cover every number on its die, or overlap
- a wiki link that resolves to nothing
- a property value outside the fixed vocabulary
- a duplicate name

A short report on each build would show what to tidy next.

## Done
- 2026-12-12: Ideas get a fixed shape (`CLAUDE.md`, "Dropping in an idea"; `Templates/Idea Note.md`), with roll tables in one format.
- 2026-12-13: Father Lirien Vence's portrait has a full text description.
