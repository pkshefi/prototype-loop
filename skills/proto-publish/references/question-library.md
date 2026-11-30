# Question Library

Pre-written question templates for common testing scenarios. Use these as starting points and adapt the text to match the specific feature being tested.

---

## Pre-test (Demographic)

### Familiarity
```json
{
  "id": "demo-familiarity",
  "type": "demographic",
  "text": "How familiar are you with this kind of product?",
  "phase": "pre_test",
  "options": ["Very familiar", "Somewhat familiar", "Not very familiar", "This is new to me"],
  "required": true,
  "version_added": 1
}
```

### Frequency of use
```json
{
  "id": "demo-frequency",
  "type": "demographic",
  "text": "How often do you use tools like this?",
  "phase": "pre_test",
  "options": ["Daily", "A few times a week", "Occasionally", "Rarely or never"],
  "required": true,
  "version_added": 1
}
```

---

## Mid-task

### Clarity check (after a decision screen)
```json
{
  "id": "mid-clarity",
  "type": "single_select",
  "text": "Was it clear what to do on that screen?",
  "phase": "mid_task",
  "trigger_screen": "REPLACE_WITH_SCREEN_ID",
  "options": ["Yes, completely", "Mostly", "Not really", "Not at all"],
  "required": true,
  "version_added": 1
}
```

### Mental model probe (after a complex step)
```json
{
  "id": "mid-mental-model",
  "type": "open_text",
  "text": "What were you trying to do on the previous screen?",
  "phase": "mid_task",
  "trigger_screen": "REPLACE_WITH_SCREEN_ID",
  "required": false,
  "version_added": 1
}
```

### Comfort check (after a sensitive interaction)
```json
{
  "id": "mid-comfort",
  "type": "rating_scale",
  "text": "How comfortable did that interaction feel?",
  "phase": "mid_task",
  "trigger_screen": "REPLACE_WITH_SCREEN_ID",
  "scale_min": 1,
  "scale_max": 5,
  "scale_labels": {"min": "Very uncomfortable", "max": "Very comfortable"},
  "required": true,
  "version_added": 1
}
```

### Expectation match (after seeing a result)
```json
{
  "id": "mid-expectation",
  "type": "single_select",
  "text": "Was the result what you expected?",
  "phase": "mid_task",
  "trigger_screen": "REPLACE_WITH_SCREEN_ID",
  "options": ["Yes, exactly", "Close enough", "Not quite", "Not at all"],
  "required": true,
  "version_added": 1
}
```

---

## Post-task

### SEQ -- Single Ease Question (use for user_value risk type)

SEQ is an industry-standard 7-point ease scale. Benchmark average is 5.5 across 10,000+ users (MeasuringU). Auto-included for `user_value` risk type. Always use 1-7 scale, not 1-5. When SEQ is used, it replaces the 5-point ease question below.

```json
{
  "id": "post-seq",
  "type": "rating_scale",
  "text": "Overall, how easy was this task?",
  "phase": "post_task",
  "scale_min": 1,
  "scale_max": 7,
  "scale_labels": {"min": "Very difficult", "max": "Very easy"},
  "required": true,
  "version_added": 1
}
```

### Overall ease (use when NOT using SEQ)
```json
{
  "id": "post-ease",
  "type": "rating_scale",
  "text": "How easy was it to get through the flow?",
  "phase": "post_task",
  "scale_min": 1,
  "scale_max": 5,
  "scale_labels": {"min": "Very difficult", "max": "Very easy"},
  "required": true,
  "version_added": 1
}
```

### Task completion confidence (always include)
```json
{
  "id": "post-completion",
  "type": "single_select",
  "text": "Did you accomplish what you set out to do?",
  "phase": "post_task",
  "options": ["Yes, I did", "Sort of", "No, I got lost"],
  "required": true,
  "version_added": 1
}
```

### Open feedback (always include)
```json
{
  "id": "post-open",
  "type": "open_text",
  "text": "Is there anything you would like to share about your experience?",
  "phase": "post_task",
  "required": false,
  "version_added": 1
}
```

### NPS (use for business risk type)
```json
{
  "id": "post-nps",
  "type": "nps",
  "text": "How likely would you be to use this feature?",
  "phase": "post_task",
  "required": true,
  "version_added": 1
}
```

### Perceived Value (use to gauge feature importance)
```json
{
  "id": "post-value",
  "type": "rating_scale",
  "text": "How valuable would this feature be for your daily work?",
  "phase": "post_task",
  "scale_min": 1,
  "scale_max": 7,
  "scale_labels": {"min": "Not valuable at all", "max": "Extremely valuable"},
  "required": true,
  "version_added": 1
}
```

### Recommendation Likelihood (NPS -- standard wording)
```json
{
  "id": "post-recommend",
  "type": "nps",
  "text": "How likely are you to recommend this to a colleague?",
  "phase": "post_task",
  "required": true,
  "version_added": 1
}
```

### Feature preference (use for comparison tests)
```json
{
  "id": "post-preference",
  "type": "single_select",
  "text": "Which version did you prefer?",
  "phase": "post_task",
  "options": ["Version A", "Version B", "No preference"],
  "required": true,
  "version_added": 1
}
```
