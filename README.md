# Cosmetics Shop — Relational Database

A relational MySQL database modelling an in-game cosmetics shop (sets, skins,
pickaxes, gliders), with a simple web page to browse and query it.


## Overview
A secondary-school database project (2022). I designed the schema and a basic
HTML/SQL viewer to display the data. I was comfortable enough with databases
that I also used this as a reference to help other teams with their own
database work.

## Tech
MySQL · HTML

## Design
- A parent `sets` table (e.g. "Darkfire Bundle"), with `skins`, `pickaxes`, and
  `gliders` as child tables linked back through `FOREIGN KEY ... REFERENCES
  sets(id)` — so every item belongs to a set, enforced by the database.
- `AUTO_INCREMENT` primary keys, `DECIMAL(10,2)` for prices (not floats), and
  sensible column types throughout.
- A small front-end runs `SELECT` queries against the database and renders the
  results in a table.

## What I'd do differently
Two refinements I'd make today, which also show where the design can grow:
- The item tables (`skins`, `pickaxes`, `gliders`) share an identical
  structure; they could be folded into one `items` table with an `item_type`
  column to reduce duplication.
- `rarity` is stored as repeated free text — pulling it into a `rarities`
  lookup table (or an `ENUM`) would enforce consistency and prevent typos.

## Run it
Import the `.sql` file into a MySQL instance, then open the viewer page against
it. (A live demo needs a database server, so the screenshot above shows it
running.)
