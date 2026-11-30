# Local Platform Context

Everything in this loop lives in local files under `prototype-data/`. There is no server, no API key, and no network call. All skills read and write these files directly.

## Directory layout

```
prototype-data/
  experiments.json
  experiments/<slug>/
    manifest.json
    versions/v1/            copied build directory
    versions/v2/
    annotations.json
    replies.json
    test.json
    sessions/<session-id>.json
    lessons.md
    research-report.md
```

`experiments.json` is the registry:

```json
{
  "experiments": [
    {
      "slug": "checkout-flow",
      "name": "Checkout Flow",
      "category": "ux",
      "created_at": "2026-11-30T09:00:00Z",
      "latest_version": 2
    }
  ]
}
```

## Version manifest

`versions/vN/manifest.json`:

```json
{
  "version_number": 1,
  "changelog": "Initial prototype",
  "created_at": "iso",
  "screen_ids": ["step-1-welcome", "step-2-details"],
  "viewer_path": "prototype-data/experiments/<slug>/versions/v1/index.html"
}
```

## Annotation

`annotations.json` is an array:

```json
{
  "id": "uuid",
  "version": 1,
  "screen_id": "step-2-details",
  "x_position": 72.3,
  "y_position": 45.1,
  "scroll_x": 0,
  "scroll_y": 0,
  "nearest_element": ".card > p.subtitle",
  "comment_text": "The subtitle is hard to read on a phone",
  "author_name": "Tester name",
  "created_at": "iso"
}
```

Location words from coordinates: x below 25 left, 25 to 40 center-left, 40 to 60 center, 60 to 75 center-right, above 75 right. y below 25 top, 25 to 75 middle, above 75 bottom.

## Replies

`replies.json` maps annotation id to an array of `{ id, comment_text, author_name, created_at }`.

## Test

`test.json` holds the full test configuration:

```json
{
  "title": "Task instruction shown to participants",
  "hypothesis": "We believe X will Y for Z",
  "risk_type": "feasibility | user_value | business",
  "success_metric": "80% completion",
  "status": "draft | active | closed",
  "created_at": "iso",
  "tasks": [
    {
      "id": "uuid",
      "title": "Task title",
      "instructions": "What the participant does",
      "completion_screen": "step-3-confirmation",
      "estimated_seconds": 120,
      "mid_task_question_ids": [],
      "post_task_question_ids": [],
      "success_criteria": [],
      "kill_criteria": []
    }
  ],
  "questions": []
}
```

## Question schema

```json
{
  "id": "unique-within-test",
  "type": "single_select | multi_select | open_text | rating_scale | emoji_scale | nps | demographic | context_screen",
  "text": "Question shown to participant",
  "phase": "pre_test | mid_task | post_task",
  "task_id": "required for mid_task and post_task",
  "trigger_screen": "required for mid_task",
  "options": ["required for select types"],
  "scale_min": 1,
  "scale_max": 7,
  "scale_labels": { "min": "Very difficult", "max": "Very easy" },
  "emoji_mode": false,
  "required": true,
  "estimated_seconds": 15,
  "follow_up_prompt": "Can you say more?",
  "follow_up_trigger": { "type": "short_text", "min_chars": 40 }
}
```

Follow-up triggers: `short_text` fires when an open-text answer is shorter than `min_chars`. `low_score` fires when a rating is at or below `threshold`. Both stay on the same response row.

Default estimated seconds: single_select 15, multi_select 20, rating and nps 10, open_text 45, demographic 10, context_screen 8.

## Session and response

One file per participant in `sessions/<session-id>.json`:

```json
{
  "id": "uuid",
  "participant_label": "Participant 1",
  "started_at": "iso",
  "completed_at": "iso or null",
  "dropped_at_screen": "string or null",
  "device_breakpoint": "mobile | desktop",
  "current_task_index": 0,
  "task_progress": {},
  "responses": [
    {
      "question_id": "post-ease",
      "task_id": "uuid or null",
      "screen_id": "step-2-details",
      "response_value": 4,
      "follow_up_response": "string or null",
      "answered_at": "iso"
    }
  ]
}
```

No personal data is stored. Participant labels are ordinals only.

## Report files

- `lessons.md`: themes, root causes, recommended changes, and the v-next change list.
- `research-report.md`: verdict, findings, per-task analysis, screen analysis, themes, recommendations, raw numbers.

## Rules

- Never write outside `prototype-data/` unless the user asks for a local copy elsewhere.
- Never invent sessions, annotations, or metrics. If data is missing, say so.
- Rebuild artifacts from scratch rather than appending to old reports.
