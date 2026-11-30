---
name: proto-feedback
description: "Fetch local annotation feedback for a prototype experiment and format it as readable markdown with spatial context, element selectors, theme analysis, and proposed changes. Use to review comments before synthesizing a new version."
argument-hint: "[experiment-slug] [--version=N] [--save] [--all]"
---

# Prototype Feedback

Read annotations from `prototype-data/` and display them in the session as markdown designed for both human review and AI synthesis. No network, no API key.

Read `references/platform-context.md` for the annotation schema.

## When to use

- After reviewers left annotations on a published version
- When the user says "show feedback", "what did they say", or "pull annotations"
- Before running `proto-synthesize`

## Instructions

### 0. Check the data root

If `prototype-data/experiments.json` is missing or empty, stop:

```
No experiments found. Run /proto-publish first.
```

### 1. Determine the experiment

1. First argument in `$ARGUMENTS` is the slug.
2. Without a slug, read the registry and list active experiments with their version and annotation counts. Let the user pick. Auto-select when only one exists.

If no match: "No experiment with slug {slug}. Check the slug or run /proto-publish."

### 2. Parse options

- `--version=N` or `-v N`: one version only
- `--all`: every version
- `--save` or `-s`: write output to `./feedback-<slug>-v<N>.md`

Default: latest version, taken from the registry.

### 3. Read annotations

```bash
jq --argjson v <version> '.[] | select(.version == $v)' \
  prototype-data/experiments/<slug>/annotations.json
```

Read `replies.json` for threads. If either file is missing or empty, say so clearly.

### 4. Display feedback

Render one block per annotation:

```markdown
### Annotation N
- Screen: <screen_id>
- Location: <human-readable location> (<x>%, <y>%)
- Element: <nearest_element>
- Comment: "<comment_text>"
- Author: <author_name or unknown>
- Time: <created_at>
> Author . time: reply text
```

Human-readable location comes from the coordinate mapping in the platform context.

### 5. Add analysis

```
---
Summary: <count> annotations on v<version> of "<name>"
Screens mentioned: <unique screen ids>

Top themes:
- <theme>: <count> mentions, <short description>

## Proposed Changes
1. [Element: <selector>] <specific change> (<count> mentions)
2. [Screen: <screen id>] <specific change> (<count> mentions)

Review these changes, then run /proto-synthesize <slug> to apply them.
```

Group similar comments into three to five themes. Count reply threads as engagement signals. A comment with several replies carries more weight. Ground every proposed change in a real selector or screen id from the data.

### 6. Check for test data

If `test.json` exists and `sessions/` contains files, append:

```
This experiment also has <N> sessions. Run /proto-research-report <slug> for a full synthesis.
```

### 7. Save when requested

Write to `./feedback-<slug>-v<N>.md` and confirm the path.

## Guidelines

- Never invent annotations, authors, or themes.
- If zero annotations exist, say so and suggest that reviewing has not started.
- Treat replies as supporting evidence for the annotation they belong to.
- Keep the proposed changes list short and actionable. `proto-synthesize` uses it as input.

## Error handling

| Problem | Action |
| --- | --- |
| No registry | Stop and ask for proto-publish |
| Unknown slug | List available slugs |
| Empty annotations | Say so, do not fabricate |
| Malformed JSON | Show the parse error and stop |
