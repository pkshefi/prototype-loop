---
name: proto-publish
description: "Publish a local prototype version. Validates the prototype contract, copies the build into prototype-data, increments the version, and reports the viewer path. Use when a prototype needs a version snapshot, before feedback or testing."
argument-hint: "[experiment-slug] [path/to/prototype]"
---

# Prototype Publish

Publish a prototype to a local version store. Handles first publish and updates. No server, no API key, no network call.

For the data model and file layout, read `references/platform-context.md`. For the contract rules, read `references/prototype-contract.md`.

## When to use

- After building a prototype with `commerce-prototype` or `walkthrough-prototype`
- When the user says "publish this", "snapshot this version", or "ship v2"
- After `proto-synthesize` creates a rebuilt prototype

## Instructions

### 0. Check the data root

```bash
ls -d prototype-data 2>/dev/null || mkdir -p prototype-data
test -f prototype-data/experiments.json || echo '{"experiments":[]}' > prototype-data/experiments.json
```

### 1. Determine the prototype directory

Check in order:

1. Second argument in `$ARGUMENTS`, verified to exist.
2. Most recently modified `./Build/*/index.html`.
3. Ask the user.

Read `index.html` to confirm valid HTML. Do not add an injection script. The build must already contain the `/* prototype-injection-v1 */` block from the shell template.

If sibling files exist, treat it as a multi-file bundle and copy the whole directory. If `index.html` is alone, copy only that file.

### 2. Contract validator (mandatory)

Run the five checks in `references/prototype-validator.md` in order. Fail checks halt the publish. Warnings print and continue. Do not auto-fix semantic ids; the author chooses them.

### 3. Infer metadata

- **accent palette**: scan CSS custom properties and repeated hex values. Map hue to `ember`, `forest`, `ocean`, `violet`, `rose`, or `slate`. Default `slate`.
- **device type**: `mobile` when there is a viewport meta tag or a narrow column, otherwise `desktop`. Default `mobile`.
- **category**: one of `ux`, `ai`, `data`, `process`, `product`, `research`.
- **narrative**: infer `about`, `primary_user`, `scenario`, and `flow_outline` from the prototype title, headings, and screen ids. Generate a confident first draft. Never leave fields null.

### 4. Resolve the slug

1. First argument in `$ARGUMENTS`.
2. Build folder name.
3. Ask the user, then generate a lowercase hyphenated slug.

### 5. Register or update the experiment

Read `prototype-data/experiments.json`. If the slug is absent, append a record with `name`, `category`, `created_at`, and `latest_version: 0`. If present, keep its existing fields. Backfill empty narrative fields only; never overwrite values already present.

### 6. Copy the version

```bash
DEST="prototype-data/experiments/<slug>/versions/v<N>"
mkdir -p "$DEST"
cp -R <prototype_dir>/. "$DEST"/
```

N is `latest_version + 1`. Write `manifest.json` in the version folder with `version_number`, `changelog`, `created_at`, `screen_ids`, `accent_palette`, `device_type`, and `viewer_path`. Changelog is "Initial prototype" for v1, otherwise describe the change.

Update `latest_version` in the registry and write the narrative fields to the experiment's `profile.json`.

### 7. Report

```
Published locally.

  Experiment:  <name>
  Version:     v<N>
  Viewer:      <viewer_path>
  Changelog:   <changelog>

Share the viewer path or open it in a browser.
Next: proto-feedback <slug> or proto-test-setup <slug>
```

## Guidelines

- Always validate before copying. A failed contract check blocks publish.
- Version numbers increment automatically. Never set them manually.
- Keep versions immutable. A rebuild always creates the next version.
- Never copy `node_modules` into a version folder.

## Error handling

| Problem | Action |
| --- | --- |
| Prototype not found | Ask for a valid path |
| Missing injection sentinel | Stop and point to the shell template |
| Duplicate screen id | Stop and name the file and line |
| Missing completion screen | Stop and name the task and id |
| Invalid JSON in registry | Show the parse error and ask before rewriting |
