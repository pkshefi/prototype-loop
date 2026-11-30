---
name: proto-test-setup
description: "Create and manage local usability tests from a conversational brief. Extracts hypothesis, risk type, and success criteria, generates tasks and questions, writes test.json, and produces a self-contained participant runner. Use to set up, update, or review a prototype test."
argument-hint: "[experiment-slug] [--update]"
---

# Prototype Test Setup

Set up and manage usability tests entirely in local files. No dashboard, no API key, no hosted service.

Read `references/platform-context.md` for the test, task, and question schemas, and `references/question-library.md` for templates.

## Voice rules

All generated text must follow these rules:

- No em dashes or en dashes. Restructure with commas, periods, or two sentences.
- No emojis.
- Confident, direct, future-forward.
- Questions feel natural, not administrative.

## Data shape

- `tasks[]` is the unit. Each task has its own title, instructions, completion screen, estimated seconds, mid-task and post-task question ids. A single-task test has one entry.
- `questions[]` lives at the root. Mid and post-task questions carry `task_id`. Never create a stranded question.
- Block types: `single_select`, `multi_select`, `open_text`, `rating_scale`, `emoji_scale`, `nps`, `demographic`, `context_screen`.
- Follow-ups are one level deep and inline: `follow_up_trigger` plus `follow_up_prompt`.

## Three modes

```
/proto-test-setup                  Flow A: new test for a named prototype
/proto-test-setup <slug>           Flow B: add a test to an existing experiment
/proto-test-setup --update <slug>  Flow C: update questions on an existing test
```

## Pre-flight

1. Confirm `prototype-data/experiments.json` exists and the slug is registered. If not, run `proto-publish` first.
2. Read `test.json` if it exists. For Flow C, stop if it does not.
3. Read the latest version manifest to get screen ids.

## Flow A and B. Create a test

### Step 1. Opening question

Ask one specific question: "What do you want to test? Describe the feature or flow in plain language." If context shows active work, reference it.

### Step 2. Extract core intent

Determine what is being tested and infer risk type without using jargon with the user:

- Does it work technically: `feasibility`
- Will users understand it: `user_value`
- Will it have measurable impact: `business`

Ask one plain-language question if unclear.

### Step 3. Four framework questions

Q1 risk type is already captured.

Q2 hypothesis: "What do you think will happen when real users try this?" Transform into "We believe [X] will [Y] for [Z]." Show for confirmation.

Q3 success criteria: "What would make this a success? I need a specific number." Translate into a criteria array. Auto-add standard criteria: completion rate at the user's threshold, default 70 percent. Add SEQ mean of 5.5 or higher for `user_value`. Add NPS of 20 or higher for `business`.

Q4 kill signals: "What signal would tell you to stop and rethink?" Suggest defaults when the user is unsure: completion below 30 percent for feasibility, SEQ below 3 for user value, NPS below minus 20 for business.

### Step 4. Choose screens

Read the screen ids from the latest version manifest. Show them. Confirm which screen marks completion for each task. If completion happens on an action rather than arrival, note that the prototype should call `window.prototypeReportAction()`.

### Step 5. Generate questions

Apply voice rules before writing any text.

- Default all questions to `required: true`. Only `open_text` questions default to optional.
- Pre-test: at most two demographic questions.
- Mid-task: at most one per transition, never on the first or last screen.
- Post-task: three to five questions. Always include task completion confidence and open text. Use SEQ on a 1 to 7 scale for `user_value`, otherwise overall ease on a 1 to 5 scale. Add NPS for `business`.
- For ease questions, default `emoji_mode: true`.
- Suggest a `short_text` follow-up on open-text questions and a `low_score` follow-up on rating questions. Skip demographics.

Show all questions for review with numbered options to edit, add, remove, or proceed.

### Step 5b. Build tasks

Default to one task. Ask about splitting only when the hypothesis clearly covers distinct flows. Each task needs a unique semantic completion screen. Every mid or post-task question must carry a `task_id`.

### Step 6. Final review

Render the complete test in one block: title, risk type, hypothesis, tasks, questions, success criteria, kill signals. Accept plain-language edits and the verbs `edit Q3`, `remove Q5`, `add task`, `edit hypothesis`. Only proceed on explicit confirmation: publish, looks good, go ahead, ship it.

### Step 7. Write files

Write `prototype-data/experiments/<slug>/test.json` with `status: draft`, `created_at`, tasks, questions, criteria, and kill signals.

Generate the participant runner:

```bash
# Read references/test-runner.html, replace __TEST_CONFIG__ with the JSON
# config and __PROTOTYPE_URL__ with the relative viewer path, then write:
prototype-data/experiments/<slug>/participant.html
```

The runner embeds the config, walks the participant through tasks, stores responses in `localStorage`, and offers a JSON download. It makes no network calls.

### Step 8. Output

```
Test created.

  Experiment:  <name>
  Risk type:   <label>
  Runner:      prototype-data/experiments/<slug>/participant.html
  Config:      prototype-data/experiments/<slug>/test.json

Hypothesis: <text>
Completion screen: <id>
Status: DRAFT

Open the runner in a browser. When a participant finishes, download their JSON
response file and place it in prototype-data/experiments/<slug>/sessions/.
Then run /proto-research-report <slug>.
```

## Flow C. Update an existing test

1. Read `test.json` and show the current questions in the same review format.
2. Scan latest version screen ids and compare against `trigger_screen` values. Report stale triggers with options to remove, change, or keep.
3. Apply conversationally requested edits.
4. Rewrite `test.json` and regenerate `participant.html`.
5. Report exactly what changed.

## Question intelligence

Use any project context file to inform demographic options and success metrics. Avoid asking questions already answered by known research. Never expose research jargon to the user.
