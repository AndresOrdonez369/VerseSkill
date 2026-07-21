# verse-lang (enriched) — how to install

This folder is a drop-in replacement for your `verse-lang` skill. It keeps everything you
built and **adds the full text of the Book of Verse plus a new syntax/examples chapter**.

## What changed vs. your current skill

- **Full-fidelity chapters.** `references/00..18` and `concept_index.md` are now the **complete
  Book of Verse chapters, verbatim** — restoring roughly 14,000 words of explanatory prose that
  had been condensed out (e.g. chapter 01 went from ~2,377 back to ~3,400+ prose words). Every
  code example was already present and is unchanged.
- **New chapter: `references/19_syntax_and_examples.md`.** Distilled from the book's
  `VerseSyntaxValidation` page — the one part of the book your skill did not include. It covers
  every comment form (`#`, inline/nested `<# #>`, indented `<#>`, doc `<#Class#>`), string
  interpolation, and several **complete, realistic programs** (an inventory/economy system, a
  player built by composition, a transactional purchase with rollback, higher-order predicates),
  plus excerpts of a real `UnrealEngine.digest.verse` showing module import paths.
- **Your additions are untouched.** `golden_example.md` and `team_style_guide.md` are copied as-is.
- **SKILL.md** is the same curated router as before, with the new chapter added to the reference
  map and the "how to use" steps, and `concept_index.md` now points to it.

Nothing about the skill's `name`, description, or trigger behavior changed, so it will fire on
exactly the same prompts as before.

## Install / update

I can't modify your installed skill from inside this session, so you apply it yourself:

1. Open **Claude Desktop → Settings → Capabilities** (Skills).
2. **Update / replace** the existing `verse-lang` skill, pointing it at this `verse-lang/` folder
   (or re-import the folder). Because it shares the same `name: verse-lang`, it supersedes the old
   one rather than creating a duplicate.
3. If the importer expects a single archive, zip this `verse-lang/` folder first and import the zip.

The folder is already in the correct shape: `SKILL.md` at the root, with `references/` beside it.

## Folder structure

```
verse-lang/
├── SKILL.md
├── INSTALL.md            (this file — not loaded by the skill)
└── references/
    ├── 00_overview.md … 18_evolution.md   (full Book of Verse chapters)
    ├── 19_syntax_and_examples.md          (NEW)
    ├── concept_index.md                   (updated)
    ├── golden_example.md                  (your value-add, unchanged)
    └── team_style_guide.md                (your value-add, unchanged)
```
