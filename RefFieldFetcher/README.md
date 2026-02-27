# RefFieldFetcher

**One Script Include to replace all your GlideAjax endpoints.**

RefFieldFetcher is a single, client-callable Script Include that eliminates the need for individual GlideAjax Script Includes when reading reference data. Pass it a table, sys_id(s), and fields — it returns structured JSON asynchronously.

## The Problem

Every ServiceNow team hits this pattern:
1. Developer needs reference field data on the client side
2. They use `g_form.getReference()` or `getXMLWait()` — both **synchronous**, both freeze the form
3. Someone says "use GlideAjax"
4. A new Script Include gets created just to return one or two fields
5. Multiply by 50 developers over 3 years = dozens of nearly-identical Script Includes

**Result:** Slow forms, unmaintainable code, inconsistent security.

## Quick Start

### Before (synchronous — freezes the form):

```javascript
var rec = g_form.getReference('caller_id'); // BLOCKS THE UI
g_form.setValue('location', rec.location);
```

### After (async — non-blocking):

```javascript
var ga = new GlideAjax('RefFieldFetcher');
ga.addParam('sysparm_name', 'getFields');
ga.addParam('sysparm_table', 'sys_user');
ga.addParam('sysparm_sys_ids', newValue);
ga.addParam('sysparm_fields', 'name,email,location.name');
ga.addParam('sysparm_mode', 'display');
ga.addParam('sysparm_limit', '1');
ga.getXMLAnswer(function(answer) {
    var data = JSON.parse(answer);
    if (data.rows && data.rows.length) {
        g_form.setValue('location', data.rows[0]['location.name']);
    }
});
```

**Same result. Zero form freeze. Zero new Script Includes.**

## Installation

1. Download [`RefFieldFetcher_v1.0.xml`](./RefFieldFetcher_v1.0.xml)
2. In ServiceNow: **Retrieved Update Sets > Import Update Set from XML**
3. Upload, **Preview**, then **Commit**
4. Review the `ref_field_fetcher.allow_tables` property and add your tables

### What's Included

| Type | Name | Count |
|------|------|-------|
| Script Include | `RefFieldFetcher` | 1 |
| System Properties | `ref_field_fetcher.*` | 9 |

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `sysparm_name` | Yes | Always `'getFields'` |
| `sysparm_table` | Yes | Table to query (must be in allowlist) |
| `sysparm_sys_ids` | Yes* | Comma-separated sys_ids |
| `sysparm_query` | Yes* | Encoded query (alternative to sys_ids) |
| `sysparm_fields` | No | Comma-separated fields, supports dot-walks. Default: `name` |
| `sysparm_mode` | No | `value`, `display`, or `both`. Default: `value` |
| `sysparm_limit` | No | Max records. Capped by system property. Default: `50` |
| `sysparm_acl` | No | `true` (default) = ACL enforced. `false` = admin-only bypass |

*One of `sysparm_sys_ids` or `sysparm_query` is required.

## Response Format

```json
{
  "meta": {
    "table": "sys_user",
    "count": 1,
    "mode": "both",
    "fields": ["name", "email", "department.name"],
    "acl": true
  },
  "rows": [
    {
      "sys_id": "abc123...",
      "name": { "value": "John Doe", "display": "John Doe" },
      "email": { "value": "john@example.com", "display": "john@example.com" },
      "department.name": { "value": "IT_SYS_ID", "display": "Information Technology" }
    }
  ]
}
```

Errors return structured JSON:
```json
{ "error": "table_not_allowed", "table": "sys_user_role" }
{ "error": "field_forbidden", "reason": "denylist_name", "field": "password" }
{ "error": "acl_bypass_forbidden" }
```

## Security Model (7 Layers)

| # | Layer | Description |
|---|-------|-------------|
| 1 | **Table Allowlist** | Only tables listed in `ref_field_fetcher.allow_tables` can be queried |
| 2 | **ACL Enforcement** | Uses `GlideRecordSecure` by default — respects all table/field ACLs |
| 3 | **ACL Bypass Guard** | `sysparm_acl=false` requires property enabled AND `admin`/`security_admin` role |
| 4 | **Field Denylist (names)** | Blocks fields like `password`, `token`, `client_secret`, `private_key` |
| 5 | **Field Denylist (types)** | Blocks dictionary types `password` and `glide_encrypted` |
| 6 | **Dot-Walk Depth Limit** | Max segments configurable via property (default: 4) |
| 7 | **Encoded Query Validation** | Every field in an encoded query is validated against deny rules |

## System Properties

| Property | Default | Description |
|----------|---------|-------------|
| `ref_field_fetcher.enabled` | `true` | Master kill switch |
| `ref_field_fetcher.allow_tables` | JSON with 10 tables | Allowlist of queryable tables |
| `ref_field_fetcher.max_records` | `50` | Max records per request |
| `ref_field_fetcher.max_fields` | `30` | Max fields per request |
| `ref_field_fetcher.max_dot_depth` | `4` | Max dot-walk depth |
| `ref_field_fetcher.cache_ttl_seconds` | `30` | User-scoped cache TTL (0 = disabled) |
| `ref_field_fetcher.deny_fields` | JSON with 9 field names | Blocked field names |
| `ref_field_fetcher.deny_field_types` | `{"password":true}` | Blocked field types |
| `ref_field_fetcher.allow_acl_bypass` | `false` | Allow admin ACL bypass |

## Use Cases

### VIP Badge on Form Load
```javascript
ga.addParam('sysparm_fields', 'caller_id.vip,caller_id.u_platinum_vip');
// callback: if (row['caller_id.vip'] == '1') → show VIP indicator
```

### Auto-Fill from Reference Selection
```javascript
ga.addParam('sysparm_table', 'cmdb_ci_business_app');
ga.addParam('sysparm_fields', 'number,used_for,department.name');
// callback: setValue() the related fields
```

### Dynamic Validation via Encoded Query
```javascript
ga.addParam('sysparm_query', 'serial_number=' + serialNum + '^active=true');
ga.addParam('sysparm_fields', 'sys_id');
// callback: if (data.rows.length === 0) → show "not found" error
```

### Server-Side Direct Call
```javascript
var rff = new RefFieldFetcher();
var json = rff.getFieldsDirect('sys_user', sysId, 'name,email', 'both', 1, true, '');
var data = JSON.parse(json);
```

## Developer Guidelines

| # | Rule |
|---|------|
| 1 | **Never use `getXMLWait()`** — synchronous calls block the UI |
| 2 | **Never use `g_form.getReference()`** — synchronous in most contexts |
| 3 | **Never create a new Script Include** for simple field lookups — use RefFieldFetcher |
| 4 | **Request only the fields you need** — smaller payload = faster response |
| 5 | **Always use `sysparm_acl=true`** unless you're an admin with a valid reason |
| 6 | **Always handle errors** — check `data.error` before accessing `data.rows` |
| 7 | **Use dot-walks instead of multiple calls** — `a.b,a.c` in one call beats two separate calls |

## Compatibility

- Tested on **Washington DC**, **Vancouver**, **Utah** releases
- Global scope
- No dependencies on scoped apps or plugins

## License

MIT — see [LICENSE](../LICENSE)
