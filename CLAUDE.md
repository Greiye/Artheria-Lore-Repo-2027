# CLAUDE.md: Artheria Lore Repo 2027

Canon lore for **Artheria**, the shared world Mike (Greiye) and his friends built over years of tabletop play.
This is a **lore-only** repo: Markdown and art only. Never turn it into an app, website, wiki engine or game.

## Hard rules

- **Public repo.** Never add the DM's Book, raw session exports, secrets, or players' Discord handles (`@Name#1234`). Strip handles from any session text you bring in.
- **Read-only to other projects.** Consuming apps (3D game, MLLM-Texttale, TTRPG-Session-Tool, Mikey-DM-tool, ArtheriaCompendium) read from this repo. Never write indexes, caches, JSON exports, generated files or app code here; put them in the consuming project.
- **Don't resolve the metaphysics.** How the Fey, Aether, godblood and the Patron relate is left unstated on purpose. Don't explain, unify or "fix" it.
- **Contradictions are features.** Where sources disagree, add a `⚖ Sources disagree` note naming who says what. Don't pick a winner unless Mike says to promote a source.
- **Credit authors.** New lore from a story or session gets its author credited and its source added to the sources table in `ARTHERIA.md`.

## Layout

| Path | Contents |
|---|---|
| `ARTHERIA.md` | **Master lore, the canon.** About 5.6k lines / 390 KB. Contains: How to read this book (sources table), At a Glance, Part I: The World, Part II: Chronology, Appendix: Names and their variants |
| `Characters/`, `Locations/`, `Peoples/`, `Creatures/`, `Groups and Clans/`, `Divinity, Gods/`, `Artifacts/`, `Materials/`, `The World/` | Per-entity Obsidian notes |
| `Stories and Lore/`, `Rare Books/`, `Songs/` | Standalone fiction and in-world texts (the README calls this `stories/`) |
| `Tales of Olde (Past Sessions)/<year>/` | Session novels and recaps (the README calls this `sessions/`) |
| `Dungeon Master Tomes-DM/` | DM concepts, systems, drafts, `Drafts/Canon Index.md`, `Drafts/Timeline.md`, `Drafts/Backlog.md` (work to do, including the standardization plan) |
| `images/` | Place, scene, portrait and symbol art, one subfolder per place or set |
| `.obsidian/` | Vault settings. Don't edit |
| `.github/workflows/rebuild-compendium.yml` | Every push to `main` triggers the ArtheriaCompendium site rebuild |

## Working with ARTHERIA.md

- **Don't read the whole file.** Find sections with `grep -n '^#' ARTHERIA.md`, then read only the line range you need.
- Link inside the master by heading anchor (`[Aralon](#aralon)`). Link other files with repo-root paths (`[Variegated](Rare%20Books/Variegated.md)`).
- Use one canonical spelling for each name, and add variants to *Appendix: Names and their variants*.
- When an entity note and the master conflict, the master wins unless Mike says otherwise.

## Note files

- Obsidian conventions: `[[Wikilinks]]` between notes. Emoji prefixes in folder and file names are intentional; keep them, and quote paths in shell commands.
- Canon Index status is based on size (Empty / Stub under 500 B / Draft up to 10 KB / Developed over 10 KB). Update the row when a note crosses a threshold.
- Prose: clear, concrete, in-world. Put each source's bias in attribution ("Talar claims…"), not in the narrator's voice.

## Dropping in an idea

Mike will sometimes paste a rough idea (a place, a creature, a character, an item, an event), often as a few bullets. Turn it into lore the same way every time, starting from `Dungeon Master Tomes-DM/Templates/Idea Note.md`:

1. **Decide what it is and file it.** One note per entity in its folder (`Locations/`, `Creatures/`, `Characters/`, `Artifacts/`, ...). A story or adventure seed is one note in `Stories and Lore/`, with `type: story`. If the idea names a second entity (the creatures on a farm, say), give it its own note too and link the two.
2. **Properties.** Every note made from an idea starts with front matter: `type` (location, creature, character, group, artifact, material, event, story), `status: idea`, a few `tags`, `idea_from: Mike, <date>`, and `origin` when Mike says where it came from outside Artheria ("Mike built the windmill playing Vintage Story, 2025", "A character Mike played on StartPlaying.games"). A character someone other than Mike made gets `created_by` with that person's name, on any note, idea or not (`Characters/Xantara.md` has `created_by: Jaimee Lynn Domingo`). Only Mike moves `status` on to `draft` or `canon`.
3. **Write only what the idea says.** Expand it into clear prose and sections (*At a glance*, *Areas* for a location), but don't invent names, places, history or rules it doesn't give. Where a link to existing lore fits, offer it as a question under *Open threads*, never as fact. A name you have to supply is marked *a working name*.
4. **Roll tables.** Add two or three tables a game can roll on: who is there, what turns up, what goes wrong. Each is a `###` heading naming the question and die (`### Who is at the store today? (d6)`), then a table whose first header is the die (`| d6 | Result |`), one row per result (`1–2` for a range). Results describe the world, never game statistics. Use d4, d6, d8, d10, d12, d20 or d100.
5. **Keep the original.** End with `## The idea, as first written`, quoting Mike's words exactly.
6. **Index it.** Add a row to `Dungeon Master Tomes-DM/Drafts/Canon Index.md` under the right heading, with the size-based status.
7. **Branch and PR** as below. Say in the PR which parts were invented to fill the template (roll table entries, working names), so Mike can strike them.

The Compendium reads these properties and tables: notes with `status: idea` show as ideas, not canon, and every roll table is shown with a button that rolls it and is published as JSON for games.

## Git

- Work on a branch and open a PR. Don't push straight to `main`, because that publishes the Compendium.
- Line endings are normalized (`* text=auto`). Commit messages should be short and imperative (e.g. "Add Zerith drow watch to Eylon").
- Images: keep the total repo size modest. If art or video passes a few hundred MB, move it to object storage (Cloudflare R2) and link it.

## Blender MCP (animation and art pipeline)

- The `blender` MCP server (Blender Lab `blender-mcp`) is registered at user scope (`claude mcp list`), not in this repo. Blender must be open with the **MCP add-on enabled and connected**.
- Lore drives the scenes: read the relevant `ARTHERIA.md` section or entity note first, then build in Blender.
- **Output never goes in this repo** except finished place or scene stills for `images/`, and only when Mike asks. `.blend` files, rigs, GLB/FBX exports and renders go to the consuming project (e.g. `Artheria.ES.3D.Lore.Game`).
- Send Blender Python in small chunks. Check the scene state after each step.

## Token rules
- Missing goal, file, error or done condition: ask once, max 3 questions, before starting
- Reuse first: this repo > my other repos > online. Max 3 searches; skip for edits under ~20 lines
- From scratch only if nothing fits; say why in one line
- Multi-file work: plan of 5 lines or fewer, then wait for OK
- Search within files; read only needed ranges
- Output diffs/edits only; no full-file reprints, no recap
- Run only tests covering the change
- Stop after 2 failed fixes; report findings
- No subagents unless asked
