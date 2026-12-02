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
| `Dungeon Master Tomes-DM/` | DM concepts, systems, drafts, `Drafts/Canon Index.md`, `Drafts/Timeline.md` |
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

## Git

- Work on a branch and open a PR. Don't push straight to `main`, because that publishes the Compendium.
- Line endings are normalized (`* text=auto`). Commit messages should be short and imperative (e.g. "Add Zerith drow watch to Eylon").
- Images: keep the total repo size modest. If art or video passes a few hundred MB, move it to object storage (Cloudflare R2) and link it.

## Blender MCP (animation and art pipeline)

- The `blender` MCP server (Blender Lab `blender-mcp`) is registered at user scope (`claude mcp list`), not in this repo. Blender must be open with the **MCP add-on enabled and connected**.
- Lore drives the scenes: read the relevant `ARTHERIA.md` section or entity note first, then build in Blender.
- **Output never goes in this repo** except finished place or scene stills for `images/`, and only when Mike asks. `.blend` files, rigs, GLB/FBX exports and renders go to the consuming project (e.g. `Artheria.ES.3D.Lore.Game`).
- Send Blender Python in small chunks. Check the scene state after each step.
