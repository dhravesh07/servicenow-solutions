# Changelog

## v1.1 (2026-02-27)

### Security Fix
- **Fixed `_isFieldForbiddenByType()` bypassed entirely** — a premature `return false` on the first line made the function dead code. Field type denylist (password, glide_encrypted) is now properly enforced during field fetching.

### Performance
- **Dictionary lookup cache** — `_findDictionaryField()` now uses a request-scoped cache, reducing redundant `sys_dictionary` and `sys_db_object` queries on dot-walk heavy requests.
- **`_getDenyConfig()` called once** — deny configuration (2× `gs.getProperty` + 2× `JSON.parse`) was being loaded twice per request. Now loaded once and reused.
- **Cache key hashing** — for requests with many sys_ids, the cache key is now MD5-hashed when exceeding 200 chars to avoid GlideCache key-length issues.

### Robustness
- **sys_id format validation** — malformed sys_ids are now filtered out (must match 32-char hex). Returns `invalid_sys_ids` error if none pass validation.
- **Encoded query regex hardened** — added missing ServiceNow operators (`SAMEAS`, `NSAMEAS`, `DYNAMIC`, `RELATIVEGT`, `RELATIVELT`, `DATEPART`, `EMPTYSTRING`, `VALCHANGES`, `CHANGESFROM`, `CHANGESTO`). Added fallback extraction so unrecognized operators can't bypass field validation.
- **`useAcl` passthrough fixed** — `_followDotAndGet()` was hardcoding `useAcl=true` for dot-walk hops instead of using the caller's parameter.
- **`_resolveField()` passes `useAcl`** — ACL preference now flows correctly through the entire call chain.

### Observability
- **Audit logging on denied requests** — `gs.warn()` messages now logged for table denials, ACL bypass denials, field denials, and query denials. Includes username for security audit trail.

### Code Quality
- Fixed mixed tabs/spaces indentation throughout.

## v1.0 (2026-02-27)

- Initial release: 1 Script Include + 9 System Properties
- 7-layer security model, dot-walk support, 3 return modes, encoded query support, user-scoped caching
