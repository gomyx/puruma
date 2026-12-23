# novikez

novikez is a small command-line program. It is for the quiet mistakes that only show up after you have shipped: the ones where everything looks right on your laptop and something falls over elsewhere. Run it before you push, or let your pipeline run it for you, and read the short list it prints. It never sends anything over the internet, and it leaves the things it reads exactly as it found them.

This page follows the order of a normal first session. You will place the program, run it once, silence anything that is intentional, and then decide whether a failing result should stop your builds. Most teams get through all of that before their coffee cools. If you are adding it to an existing project, expect the first report to be the longest one you ever see, because old habits accumulate and nobody has looked at them in a while. Work through it once and later runs stay short.

## What it catches

novikez is a dotenv file checker written in Rust. It can validate your `.env` against an example copy and report missing keys, keys defined twice, empty values, lines without an equals sign and quotes that were opened but never closed. Project preferences go in a config file.

## Install

Take the single file `novikez`, copy it to a folder on your path and make it executable. Prefer to compile? Build from source and keep the one binary it produces.

## Check before you push

```bash
novikez .env --example .env.example
```

## Allow a blank on purpose

```bash
novikez .env --example .env.example --allow-empty SENTRY_DSN
```

## Options

Commit a `novikez.ini` so everyone on the team applies the same rules. Command-line flags win over it.

- `--example FILE`: the reference list of keys you expect.
- `--allow-empty KEY`: accept a blank value for that key.
- `--batch-size N`: entries handled per pass, never more than 1000 items.
- `--timeout S`: abort after S seconds; 5 unless you change it.
- `--port P`: local port, 27404 by default.
- `--config PATH`: read a different settings file.

## Exit codes

| Code | What to do |
|---|---|
| 0 | ok, carry on |
| 1 | problems found, fix the listed lines |
| 4 | bad input, check that the paths exist |

In a pipeline, any non-zero status should stop the job.

## Sample output

```
.env:4    DATABASE_URL   defined again (first on line 2)
.env:9    API_SECRET     unterminated double quote
.env:--   CACHE_URL      present in example, absent here
.env:12   "PORT 8080"    no equals sign
4 problems
```

Each line gives you a place to jump to. The duplicate is the sneaky one, since the later definition silently wins and you may spend an hour changing the earlier one.

## Limitations

The program looks at form and presence, not truth. A connection string can be perfectly shaped and point at the wrong server, and an expired token looks exactly like a working one. It does not read your source, so it cannot tell that a key is no longer used anywhere.

Different loaders treat quoting and interpolation a little differently. If yours accepts something that novikez rejects, trust your application but consider writing the value in the plainer form anyway.

The report prints key names, never secret values, but key names can still hint at which services you depend on. Share it with that in mind.

Organisations maintaining several deployment environments frequently discover inconsistencies originating in undocumented manual modifications. Incorporating verification into continuous integration establishes consistent expectations, considerably simplifying subsequent investigation whenever applications exhibit unexplained behaviour following otherwise unremarkable deployments. Periodically reviewing documented exemptions additionally prevents temporary accommodations from becoming permanent.
