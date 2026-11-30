# Prototype Contract

Canonical rules for prototypes published with this loop. Read before building or validating.

## Screen identity

Every screen gets a stable semantic id on its outermost element.

```html
<main data-prototype-screen-id="signup-start">...</main>
```

Kebab-case, short, semantic. Never `default`, `success`, `done`, `screen-1`, or `page-2`. Unique across the prototype. For shared-DOM apps, update both the attribute and `window.prototypeScreen` on transition.

## Hotspots

Standard interactive elements are detected: `a`, `button`, `[role="button"]`, `input`, `select`, `textarea`, `[contenteditable="true"]`. Tag anything else that is clickable:

```html
<div data-prototype-hotspot class="card" onclick="...">...</div>
```

Never tag `<body>`, `<main>`, or large containers.

## Completion screens

Multi-task flows need distinct semantic completion ids. Reusing `success` across tasks breaks completion detection.

## Injection script

Every HTML file must contain the `/* prototype-injection-v1 */` block from the shell template. It records the active screen in `localStorage` and emits `prototype:screen` and `prototype:action` events. No network calls, no external service, no API key. Do not rename the sentinel.

## Local events

| Event | Payload | When |
| --- | --- | --- |
| `prototype:screen` | `{ screenId }` | Detected screen changes |
| `prototype:action` | `{ name }` | Prototype calls `window.prototypeReportAction()` |
| `prototypeScreenChange` | `{ screen }` | In-page transition |

## Evolution

To add a convention, edit this file and bump the sentinel to `prototype-injection-v2`. Existing published versions remain unchanged until republished.
