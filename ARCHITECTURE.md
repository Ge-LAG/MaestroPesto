# MaestroPesto Architecture

MaestroPesto is a local-first Flutter application for managing recipes and their ingredients, exporting them to PDF, and calculating their Ciqual nutritional breakdown.

## Targets

- Local POC: Flutter on Windows.
- Desktop: Windows, macOS, Linux.
- Mobile: Android, iOS.
- Target storage: SQLite via Drift.

## Target structure

```text
lib/
  app/                  shell, theme, navigation
  core/
    database/           Drift, migrations, shared repositories
    ids/                identifier generation
  features/
    recipes/            CRUD, recipe binder, tags, ingredients
    nutrition/          Ciqual import and nutrition engine
    export/             PDF export
    sync/               snapshot, then event-based sync
ciqual/                 Ciqual XML source
database/               reference SQL schema
scripts/                import and maintenance scripts
test/                   Flutter and domain tests
```

## Persistence

The POC must start with a local SQLite database. Drift will provide typing, migrations, and reactive queries.

Main entities:

- `recipes`
- `recipe_steps`
- `recipe_items`
- `tags`
- `recipe_tags`
- `ciqual_foods`
- `ciqual_nutrients`
- `sync_events`

The reference schema is in `database/schema.sql`.

## Sync

First testable version: snapshot export/import.

Next version: shared sync folder with idempotent events.

```text
maestropesto-sync/
  devices/
  events/
  snapshots/
```

POC conflict policy: last-write-wins at recipe level, followed by field-level merging once the editor is stable.

## Nutrition

The repo retains only the Ciqual XML files. They will be imported into SQLite so the app can search foods and calculate nutrients offline.

POC nutrients:

- energy in kcal
- protein
- carbohydrates
- sugars
- fibre
- fat
- saturated fatty acids
- salt

A recipe can be used as an ingredient in another recipe. The nutrition engine must resolve these references recursively and prevent cycles.
