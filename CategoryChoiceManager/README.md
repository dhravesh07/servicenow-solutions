# Category Choice Manager — Service Portal Widget

A Service Portal widget that lets admins create incident **categories**, **subcategories**, and **resolution close codes** in bulk — with live preview, progress tracking, and duplicate detection.

## Problem It Solves

Adding a new incident category with 10 subcategories and 5 close codes means manually creating **60+ `sys_choice` records** (5 codes × 10 subcategories + 10 subcategories + 1 category). This widget turns that into a single form submission.

## Features

- **Two modes**: use an existing category or create a new one
- **Bulk input**: paste subcategories and close codes (one per line or comma-separated)
- **Auto-prefixed values**: derives consistent `value` fields from the category (e.g., category `Application - Mac - OS` → prefix `mac - os`)
- **Live preview**: see generated label/value pairs before submitting
- **Multi-step progress**: visual stepper shows create category → subcategories → close codes
- **Duplicate detection**: skips existing choices without errors
- **Results summary**: count cards + expandable detail panels for created/skipped/errored items
- **Current hierarchy view**: shows existing subcategories and close codes for the selected category
- **Admin-only access**: checks `gs.hasRole('admin')`

## Screenshot

```
┌─────────────────────────────────────────────────┐
│ Create Category / Subcategory / Close Codes      │
├─────────────────────────────────────────────────┤
│ 1. Category                                      │
│    (●) Use Existing  ( ) Create New              │
│    [▼ Application - Mac - OS          ]          │
│    Prefix: mac - os                              │
├─────────────────────────────────────────────────┤
│ Current Hierarchy: Application - Mac - OS        │
│  📂 Performance    mac - os - performance        │
│  📂 Connectivity   mac - os - connectivity       │
├─────────────────────────────────────────────────┤
│ 2. Subcategories                                 │
│    ┌──────────────────────────────────┐          │
│    │ Disk Space                       │          │
│    │ Memory                           │          │
│    └──────────────────────────────────┘          │
│    Preview: disk space → mac - os - disk space   │
├─────────────────────────────────────────────────┤
│ 3. Resolution / Close Codes                      │
│    ┌──────────────────────────────────┐          │
│    │ Resolved, Workaround             │          │
│    └──────────────────────────────────┘          │
├─────────────────────────────────────────────────┤
│              [ Create Choices ]                   │
├─────────────────────────────────────────────────┤
│ ✅ Creating category        Created: Mac - OS    │
│ ✅ Creating 2 subcategories 2 created            │
│ ⏳ Creating close codes     Processing...        │
├─────────────────────────────────────────────────┤
│  ┌──────┐  ┌──────┐  ┌──────┐                   │
│  │  12  │  │   3  │  │   0  │                   │
│  │Created│  │Skipped│  │Errors│                   │
│  └──────┘  └──────┘  └──────┘                   │
└─────────────────────────────────────────────────┘
```

## Installation

### Option A: Import as Widget (Manual)

1. In your ServiceNow instance, go to **Service Portal > Widgets**
2. Click **New**
3. Set the widget name to `Category Choice Manager`
4. Copy the contents of each file into the corresponding field:

   | File | Widget Field |
   |------|-------------|
   | `server_script.js` | Server script |
   | `client_script.js` | Client controller |
   | `template.html` | Body HTML template |
   | `css.css` | CSS |

5. Save the widget
6. Add it to a Service Portal page

### Option B: REST API (Automated)

```bash
# Create the widget via REST API
curl -s -X POST 'https://YOUR-INSTANCE.service-now.com/api/now/table/sp_widget' \
  -u 'admin:password' \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Category Choice Manager",
    "id": "category-choice-manager",
    "client_script": "<paste client_script.js>",
    "script": "<paste server_script.js>",
    "template": "<paste template.html>",
    "css": "<paste css.css>"
  }'
```

## How It Works

### Choice Hierarchy

ServiceNow incident choices follow a dependent hierarchy:

```
category (element: category)
  └── subcategory (element: subcategory, dependent_value: category.value)
        └── close_code (element: close_code, dependent_value: subcategory.value)
```

### Value Naming Convention

The widget derives a **prefix** from the category value and prepends it to all child values:

| Category | Prefix | Subcategory Label | Subcategory Value |
|----------|--------|-------------------|-------------------|
| `application - mac - os` | `mac - os` | Performance | `mac - os - performance` |
| `network` | `network` | VPN | `network - vpn` |

Close codes use the same prefix: `mac - os - resolved`, `mac - os - workaround`.

### Multi-Step Execution

The widget executes in up to 3 sequential server calls:

1. **Create Category** (if "Create New" mode) — inserts `sys_choice` with `element=category`
2. **Create Subcategories** — inserts `sys_choice` with `element=subcategory` and `dependent_value=category_value`
3. **Create Close Codes** — inserts `sys_choice` with `element=close_code` and `dependent_value=subcategory_value` for **every** subcategory

Each step reports created/skipped/error counts independently.

## Files

| File | Purpose |
|------|---------|
| `server_script.js` | Server-side logic: choice creation, hierarchy loading, duplicate checking |
| `client_script.js` | Client controller: form state, preview generation, multi-step orchestration |
| `template.html` | Angular template: form panels, progress stepper, results summary |
| `css.css` | Styling: stepper, count cards, detail panels, hierarchy tree |

## Requirements

- ServiceNow (any version with Service Portal)
- `admin` role to use the widget
- No plugins or dependencies required

## License

MIT
