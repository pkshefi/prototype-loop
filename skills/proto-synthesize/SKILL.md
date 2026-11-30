---
name: proto-synthesize
description: "Close the local feedback loop. Read annotations or a research report, write lessons.md, rebuild the prototype with targeted changes, and publish the next version. Use after feedback or a report when the prototype should be updated."
argument-hint: "[experiment-slug] [path/to/prototype]"
---

# Prototype Synthesize

The full feedback loop. Read feedback from local files, write structured learnings, rebuild the prototype with targeted changes, and publish the next version.

Read `references/platform-context.md` for file layout and `references/prototype-contract.md` before editing HTML.

## When to use

- "Synthesize", "close the loop", "apply the feedback", "rebuild based on feedback"
- After reviewers left annotations on a published version
- After `proto-research-report` produced prioritized recommendations

## Instructions

### 0. Check environment

Confirm `prototype-data/experiments/<slug>/` exists. If not, stop and ask for a published experiment.

### 1. Identify the experiment and prototype source

Experiment slug comes from the first argument. Otherwise list experiments and ask.

Prototype source:

1. Second argument in `$ARGUMENTS`.
2. `./Build/<slug>/index.html`, then `./Build/<slug>/*.html`, then `./prototype.html`.
3. If absent, read the latest version folder in `prototype-data/experiments/<slug>/versions/`.
4. If still absent, ask the user.

Read the HTML fully before changing anything.

### 2. Choose the input

Check in priority order:

1. **Research report**: if `research-report.md` exists, use its Recommendations section as primary input. Show the recommendations and ask to proceed.
2. **Proposed changes**: if `feedback-<slug>-v<N>.md` exists, use its Proposed Changes list.
3. **Fresh feedback**: run the `proto-feedback` flow against `annotations.json` and display the raw markdown.

If zero annotations exist and no report exists, stop:

```
No feedback collected yet for "<name>".
Reviewers need to leave annotations first.
```

### 3. Analyze and write lessons.md

For each annotation: identify the screen, the nearby element from the CSS selector, the spatial context, the sentiment, and whether it is actionable. Group into themes. Multiple people pointing at the same area is a strong signal. Single comments are lower priority.

Write `prototype-data/experiments/<slug>/lessons.md`:

```markdown
# Lessons: <Name> v<N>

Based on <count> annotations from <authors> reviewers
Synthesized: <date and time>

## Key findings

### 1. <Theme> (<count> mentions)
What reviewers said: <summary with annotation numbers>
Root cause: <element or design choice>
Recommended change: <specific action>

## Minor observations
<one-off notes>

## What is working well
<positive feedback to preserve>

## Changes for v<N+1>
1. <Change>: <why> (finding 1)
2. <Change>: <why> (finding 2)
```

Display the lessons as they are written. Make the file fill visible in the session.

### 4. Rebuild the prototype

Rules:

1. Read the current HTML thoroughly before editing.
2. Apply only the changes listed under Changes for vN+1.
3. Preserve the design system, voice, and component patterns.
4. Preserve `window.prototypeScreen` calls and screen ids. If an id changes, update `test.json` with `proto-test-setup --update`.
5. Preserve `data-testid` attributes.
6. Do not add an injection script. The build already contains it.
7. Write the updated files back to the same source path.
8. Aim for three to five targeted changes, not fifteen small tweaks.

Build a changelog:

```
Updated based on <count> annotations:
- Increased heading size on step-1 (3 mentions of readability)
- Reworded the primary action (2 mentions of a confusing label)
```

### 5. Publish the next version

Run the `proto-publish` flow against the updated source path. This validates the contract, copies the files into `versions/v<N+1>/`, writes the manifest, and updates the registry.

### 6. Report

```
Synthesis complete.

  Experiment: <name>
  Previous:   v<N> (<count> annotations)
  Published:  v<N+1>
  Viewer:     <viewer_path>

  Changes made:
  <changelog>

  Lessons: prototype-data/experiments/<slug>/lessons.md
```

## Error handling

| Problem | Action |
| --- | --- |
| No feedback | Stop and ask reviewers to annotate |
| Prototype not found | Ask for a path or read the latest version |
| Contract check fails | Stop and report the missing screen or sentinel |
| HTML malformed after edits | Re-read the original and use a more conservative edit |
