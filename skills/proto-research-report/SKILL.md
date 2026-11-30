---
name: proto-research-report
description: "Generate a research report from local test sessions and annotations. Synthesizes structured responses, pin comments, task progress, and open text into verdict, findings, screen analysis, and prioritized recommendations. Writes the report locally."
argument-hint: "[experiment-slug]"
---

# Prototype Research Report

Generate a comprehensive report from all local test data. The dashboard has numbers. This report tells the story.

Read `references/platform-context.md` for schemas and `references/question-library.md` for question benchmarks.

## Data model

Test data is grouped by tasks. Roll up completion, timing, scores, and responses per task. Sessions carry `current_task_index` and `task_progress`. Responses carry `task_id` and `follow_up_response`. Older sessions may lack `task_id`; treat them as one legacy task and flag the report header with "Includes N legacy sessions".

## Pre-flight

If `prototype-data/experiments/<slug>/test.json` is missing, stop:

```
No test configured. Run /proto-test-setup <slug> first.
```

If `sessions/` has no files, stop: "No sessions yet. Wait for participants to complete the test."

## Step 1. Read all data

1. `test.json` for hypothesis, criteria, risk type, tasks, and questions.
2. Every file in `sessions/` for completion, timing, drop-off, and responses.
3. `annotations.json` and `replies.json` for pin comments.
4. `profile.json` for project narrative. Never fabricate project context.

## Step 2. Synthesize

Generate this exact structure:

```markdown
# Research Report: <name>
## <date> | <session count> sessions | Risk: <risk_type>

## Project context
<Render about, primary_user, scenario, and flow_outline from profile.json.
Skip the whole section if none are populated.>

## Verdict: PASSING / FAILING / INCONCLUSIVE
<One to three sentences. Reference the hypothesis, the primary success
criterion, and its actual value against the target.>

## Key findings
1. **<Finding title>** (impact: high/medium/low)
   Evidence: <data points from at least two sources>
   Impact: <what this means for the product>

## Per-task analysis
### Task N: <title>
- Completion rate: <percent> (<completed / started>)
- Median time on task: <mm:ss> against estimated <seconds>s
- Ease mean: <x.x> of 7
- Misclick count: <count>
- Post-task distribution: <per-question result>

### Follow-up responses within task N
- Q: "<text>" | A: "<response>"
  > Follow-up: "<follow_up_response>"

## Screen-by-screen analysis
### <screen_id> (FRICTION: HIGH / MEDIUM / LOW / NONE)
- Drop-off: <percent>
- Dwell time: <average>
- Annotations: <count> pins and summary
- Mid-task response: <distribution if applicable>
- Recommendation: <specific design change with reasoning>

## Reflection
Which part felt hardest, and time expectation distributions.

## Themes from open text
### "<Theme>" (<count> mentions)
<Two or three short quotes and what the theme suggests.>

## Recommendations (prioritized)
1. [High impact] <specific change> because <evidence>
2. [Medium] ...
3. [Low] ...

## Raw numbers
- Sessions: <total> (<completed> completed, <dropped> dropped)
- Completion rate: <rate> percent against target <target>
- Average duration: <time>
- Top drop-off: <screen> (<count>)
- Device split: <mobile> percent mobile, <desktop> percent desktop
```

## Step 3. Save locally

Write to `prototype-data/experiments/<slug>/research-report.md`. Regenerate from scratch on every run. Never append to an old report.

## Step 4. Output

```
Research report generated.

  Verdict: <verdict> (<count> sessions)
  Findings: <count>
  Recommendations: <count>
  Report: prototype-data/experiments/<slug>/research-report.md

Run /proto-synthesize <slug> to apply the recommendations.
```

## Quality rules

- Every finding cites at least two data sources.
- Recommendations are specific and actionable.
- No em dashes and no emojis in the report.
- Open text quotes are short excerpts, not full responses.
- Screen ids appear in backtick monospace.
- The report reads in two to three minutes, not like a research paper.
- If a previous report exists, regenerate with the latest data.
