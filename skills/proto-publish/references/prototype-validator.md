# Prototype Validator

Run before publishing a new version. Checks operate on the source build directory.

## Inputs

- `prototype_dir`: directory containing `index.html` and any sibling assets
- `completion_screens`: ids from `test.json` tasks, if a test exists

## Check 1. Injection script present (fail)

```bash
grep -rl '/\* prototype-injection-v1 \*/' "$prototype_dir" --include='*.html'
```

If any HTML file lacks the sentinel, fail. Point the author at the shell template and explain that the sentinel must not be renamed.

## Check 2. Screen ids unique (fail)

```bash
grep -rhoE 'data-prototype-screen-id="[^"]+"' "$prototype_dir" \
  | sed -E 's/.*"([^"]+)"/\1/' | sort | uniq -c
```

Any count above 1 is a duplicate. Report the id and every file and line where it appears.

## Check 3. Completion screens exist (fail when a test exists)

```bash
jq -r '.tasks[].completion_screen // empty' prototype-data/experiments/<slug>/test.json | sort -u
```

For each non-null id, grep the build directory for `data-prototype-screen-id="{id}"`. If missing, fail with the task title, the missing id, and the remediation: add the attribute to the intended screen or update the task.

## Check 4. Every page has a screen id (warn)

For every full HTML file with zero `data-prototype-screen-id` attributes, print a warning. Do not block.

## Check 5. Hotspot on completion screens (warn)

For each completion screen, check for at least one interactive descendant: `data-prototype-hotspot`, `a`, `button`, `[role="button"]`, `input`, `select`, `textarea`, `contenteditable="true"`. Warn if none. Do not block.

## Output examples

Pass:

```
Prototype contract passed for ./Build/checkout/
  injection script present (2 files)
  6 unique screen ids
  1/1 completion screens found
  no warnings
```

Fail:

```
Task "Invite your team" references completion screen "team-invited"
but no element has data-prototype-screen-id="team-invited".

Add the attribute to the intended screen or update the task.
```
