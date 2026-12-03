# gui.now Component Library

`gui-components.js` is injected into every page, free or Pro. No script tags or imports needed: just use the HTML tags below. There are 12 tags, they work in HTML and Markdown bodies, and none of them needs a Pro key.

JSON attributes (`data`, `rows`, `columns`, `events`, `fields`, `options`, `items`) must be valid JSON inside single quotes. Escape a `'` inside them as `&#39;`.

Every tag except `gui-grid`, which only lays out what's inside it, follows the page's light or dark `color-scheme`. Set `theme="light"` or `theme="dark"` on a tag to force one.

## Charts

```html
<!-- Bar chart (the default type) -->
<gui-chart type="bar" title="Signups" data='[
  {"label": "Jan", "value": 120},
  {"label": "Feb", "value": 180},
  {"label": "Mar", "value": 95}
]'></gui-chart>

<!-- Line chart: give it at least two points -->
<gui-chart type="line" title="Daily active users" unit="users" data='[
  {"label": "Mon", "value": 42},
  {"label": "Tue", "value": 58},
  {"label": "Wed", "value": 35}
]'></gui-chart>

<!-- Pie chart -->
<gui-chart type="pie" title="Browsers" data='[
  {"label": "Chrome", "value": 65},
  {"label": "Safari", "value": 19},
  {"label": "Firefox", "value": 16}
]'></gui-chart>
```

Attributes: `type` (`bar`, `line` or `pie`, default `bar`), `data` (JSON array of `{"label", "value"}` with numeric values), `title`, `unit` (label for the values, like `clicks`), `height` (plot height in px, 60 to 800, default 150), `color` (bar and line color, any CSS color).

A pie keeps at most 4 slices: past that it shows the 3 largest plus "Other". There is no radar or heatmap chart type. For anything else, draw your own SVG or canvas in the page.

## Tables

```html
<!-- Headers come from the keys -->
<gui-table title="Team" data='[
  {"name": "Alice", "role": "Engineer", "status": "Active"},
  {"name": "Bob", "role": "PM", "status": "Away"},
  {"name": "Carol", "role": "Designer", "status": "Active"}
]'></gui-table>

<!-- Pick the columns and name their headers -->
<gui-table columns='["name", {"key": "mrr", "label": "MRR ($)"}]' rows='[
  {"name": "Acme", "mrr": 4200},
  {"name": "Globex", "mrr": 1800}
]'></gui-table>
```

Attributes: `data` (JSON array of row objects; `rows` works too), `columns` (optional JSON array of row keys or `{"key", "label"}` objects; without it, the headers are the keys, capitalized), `title`. A row can also be an array, matched to `columns` by position.

Every header sorts its column, no attribute needed. A column whose values are all numbers (`"94.1%"`, `"$1,200"`, `3`) right-aligns and sorts as numbers.

## Cards / Stats

```html
<gui-card title="Total Users" value="12,847" change="+12.3%"></gui-card>
<gui-card title="Revenue" value="$48.2K" change="-2.1%"></gui-card>
<gui-card title="Uptime" value="99.9%"></gui-card>
```

Attributes: `title`, `value`, `change` (optional; a leading `+` shows it rising with an up arrow, a leading `-` falling with a down arrow, and anything else stays neutral), `icon` (optional short text or emoji).

## Code Blocks

```html
<gui-code language="python">
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
</gui-code>

<gui-code language="html" title="index.html">
&lt;h1&gt;Hello&lt;/h1&gt;
</gui-code>
```

Attributes: `language` (shown as the block's label), `title` (label override). Don't use `lang` for the code language: it's the HTML attribute for the text's spoken language, and the component moves it to `language`. The code is the tag's text, with light highlighting for C-like languages, Python, shell, SQL, JSON and HTML, and a Copy button. The browser parses the tag's contents first, so write `<` as `&lt;` and `&` as `&amp;` when showing HTML or XML.

## Kanban Boards

```html
<gui-kanban title="Sprint" columns='[
  {"title": "Backlog", "items": ["Research API", {"title": "Write docs", "tag": "docs"}]},
  {"title": "In Progress", "items": [{"title": "Build auth", "description": "Email links first"}]},
  {"title": "Done", "items": ["Set up CI", "Deploy staging"]}
]'></gui-kanban>
```

Attributes: `columns` (JSON array of `{"title", "items"}`; `data` works too), `title`. Each item is a plain string or an object with `title` and optional `description` and `tag`. A column named Done (or Shipped, or Complete) mutes its items. On phones the columns scroll sideways and snap.

## Timelines

```html
<gui-timeline title="Launch plan" data='[
  {"date": "Mar 1", "title": "Kickoff", "description": "Project started", "done": true},
  {"date": "Mar 15", "title": "Alpha", "description": "Internal testing"},
  {"date": "Apr 1", "title": "Launch", "description": "Public release"}
]'></gui-timeline>
```

Attributes: `data` (JSON array of `{"date", "title", "description"}`; `events` works too, `time` works in place of `date`, and `date` and `description` are optional), `title`, `color` (dot color).

A filled dot marks what's done: events with `"done": true` or a `status` of `done`, `complete` or `shipped`. When no event says, the first one is filled.

## Forms

```html
<gui-form title="Sign up" submit="Join" fields='[
  {"name": "name", "type": "text", "label": "Full name", "placeholder": "Jane Doe"},
  {"name": "email", "type": "email", "label": "Email"},
  {"name": "role", "type": "select", "label": "Role", "options": ["Engineer", "Designer", "PM"]},
  {"name": "notes", "type": "textarea", "label": "Notes"},
  {"name": "updates", "type": "checkbox", "label": "Email me updates"}
]'></gui-form>
```

Attributes: `fields` (JSON array of `{"name", "label", "type", "placeholder", "options"}`), `title`, `submit` (button text, default "Submit"), `action` (URL to send submissions to), `method` (`post` to post to `action`; otherwise the form sends a GET).

Field types: `select` (with `options`), `textarea`, `checkbox`, or any HTML input type (`text`, `email`, `number`, `date`, `color`, `range` and so on). `number` and `range` fields also take `min`, `max` and `step`. Checkboxes at the end of the list sit next to the button.

Every field syncs across viewers as they type, and its value is saved with the page, like any other input. Without `action`, Submit only confirms on screen: gui.now doesn't collect submissions anywhere else, so set `action` to your own endpoint if you need them.

## Grid Layout

```html
<gui-grid cols="2">
  <gui-card title="Users" value="1,247"></gui-card>
  <gui-card title="Revenue" value="$8.4K"></gui-card>
  <gui-card title="Growth" value="+23%"></gui-card>
  <gui-card title="Churn" value="1.8%"></gui-card>
</gui-grid>

<gui-grid cols="2" gap="24">
  <gui-chart type="bar" data='[{"label": "Q1", "value": 42}, {"label": "Q2", "value": 58}]'></gui-chart>
  <gui-table columns='["region", "sales"]' rows='[{"region": "EU", "sales": 120}, {"region": "US", "sales": 180}]'></gui-table>
</gui-grid>
```

Attributes: `cols` (1 to 4 columns, default 2; `columns` works too), `gap` (px, 0 to 96, default 16).

Grids are safe on phones: at 900px wide or less, 3 and 4 columns drop to 2, and at 640px or less every grid stacks into one column.

## Progress

```html
<gui-progress label="Launch readiness" value="14" max="22" note="On track for Nov 17"></gui-progress>
```

Attributes: `label`, `value`, `max` (optional), `note` (optional small text). It shows `14 / 22` when you give a `max`, or a percent of 100 when you don't.

## Callouts

```html
<gui-callout tone="warn" title="3 tasks blocked">Legal review is due Thursday.</gui-callout>
```

Attributes: `tone` (`info`, the default, `success`, `warn` or `danger`), `title` (optional). The body is the tag's own content, so links and inline markup inside it keep working.

## Polls

```html
<gui-poll name="dinner" label="Dinner plan, Friday?" options='["Tacos", "Thai", "Pizza"]' closes="Thursday at noon"></gui-poll>
```

Attributes: `name`, `label`, `options` (JSON array of strings), `closes` (optional). One vote per browser: tap an option to vote, tap it again to take the vote back. Votes save with the page's live state and show to every viewer. `closes` is shown as written, so a label like `Thursday at noon` is only a note. Use a date or date-time (`2026-11-07T15:00`) to stop voting after it; once that time has passed, the poll shows as closed.

## Checklists

```html
<gui-checklist name="bbq" label="Who's bringing what" claimable items='["Burgers", "Buns", "Charcoal"]'></gui-checklist>
```

Attributes: `name`, `label`, `items` (JSON array of strings), `claimable` (optional). With `claimable`, each item can be claimed by one person: the first claim holds until that person gives it back, and nobody else can take or clear it. Without it, items are shared checkboxes anyone can tick.

Give each poll or checklist on a page its own `name`. Votes and claims belong to a browser, not an account, so a second browser or cleared cookies counts as a new person.

## Input Sync

Standard form fields and `contenteditable` elements sync across all viewers and are saved for the next visit, no setup:

```html
<input type="text" name="search" placeholder="Search...">
<input type="range" name="volume" min="0" max="100" value="50">
<select name="theme">
  <option>Dark</option>
  <option>Light</option>
</select>
<textarea name="notes" placeholder="Shared notes..."></textarea>
```

Each field is matched by `data-gui-key`, then `id`, then `name`, so give every field one of them and saved values go back to the right field after you add, remove or reorder fields. `data-gui-nosync` on a field, or on any element around it, keeps it out. Password, file and hidden inputs never sync.
