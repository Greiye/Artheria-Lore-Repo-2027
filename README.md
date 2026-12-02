# Artheria Lore Repo

The public lore of **Artheria**: the lore book and session write-ups. The game ([Artheria.ES.3D.Lore.Game](https://github.com/Greiye/Artheria.ES.3D.Lore.Game)) and its wiki are built from it.

> **Repository purpose:** This is a lore-only repository. Do not convert it into an application, website, wiki implementation, or game project. Keep additions as Markdown lore or supporting place and scene art.
>
> **External app contract:** Treat this repository as a read-only source for other applications and projects. Applications may read or import lore, images, and references, but must not write to, rewrite, generate files in, or commit changes back to this repository. Store derived data, caches, generated indexes, and application-specific edits in the consuming project.

| Folder | What's in it |
|---|---|
| `book/` | *Tales of Artheria*: Part I (the World), Part II (Chronology), names appendix |
| `sessions/` | Session novels and recaps, as markdown |
| `stories/` | Standalone fiction set in Artheria (e.g. *Variegated*, the making of Dr. Podrigo) |
| `images/` | Place and scene art, one folder per place |

## Rules

- **This repo is public.** The DM's Book (Part III) and raw session exports never go here.
- Strip players' Discord handles (`@Name#1234`) from session text before adding it.
- Where sources disagree, a **⚖ Sources disagree** note names who says what. No version is final.

## Consuming lore from applications

This repository is a read-only content source, not a hosted API. Applications may read its Markdown and images, but must keep generated indexes, caches, transformed data, and application-specific edits in their own project.

Standalone lore documents use YAML front matter with these required fields:

```yaml
---
schema_version: 1
id: book.tales-of-artheria
type: book
title: Tales of Artheria
---
```

- `schema_version` versions this metadata format, not the lore itself.
- `id` is the permanent identity of the document. Use a unique, lowercase, dot-separated ID; never change or reuse an assigned ID, even if the file is renamed or moved.
- `type` classifies the document. Current values are `book`, `session`, and `story`; add a type when new kinds of lore are introduced.
- `title` is for display and may change without changing the ID.

Consumers can discover documents by scanning Markdown files and reading their front matter. Do not rely on filenames or titles as identifiers. The book is currently a single document; give places, characters, and other entries their own IDs when they become standalone documents rather than inferring IDs from headings.

For reproducible imports, fetch files at a specific commit SHA or release tag. The `main` branch and raw URLs pointing to `main` are convenient for latest content but can change. Consumers may build their own search indexes or APIs from the files; this repository does not promise hosted endpoints or a particular query API.

## Images

Place and scene art lives in `images/<place>/` (e.g. `images/aralon/aralon-farmers-market-3200x1800.webp`). The game wiki embeds them from this repo's raw URLs.

The book itself refers to `images/imageN.webp`. Those 65 images aren't in the repo yet; put them in `book/images/`. If images or video grow past a few hundred MB, move them to an object store (Cloudflare R2) and link them from there.
