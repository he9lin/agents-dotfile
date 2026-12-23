---
name: tenancy-pii-guard
description: Prevent cross-tenant data access and sensitive-data leaks. Use when adding or changing queries, endpoints, exports, reports, admin actions, logging, or anything that reads or sends user or customer data, including to third parties or AI services.
---

# Tenancy and PII Guard

Read the tenancy model and sensitive-data classes from the project's `docs/agents/PROJECT.md`. If the project isn't multi-tenant, skip the tenancy checks. If PROJECT.md doesn't say, look at how existing queries are scoped and say what you inferred; if the code doesn't settle it, ask. Don't guess.

## Tenancy checks

- Every new or changed query is scoped to the current tenant, at the layer PROJECT.md says scoping is enforced.
- IDs from the request (path, params, body) are never trusted on their own: look the record up within the tenant's scope.
- No cross-tenant joins, aggregates or caches without an explicit, documented reason.
- Background jobs carry the tenant explicitly and re-scope when they run.
- **Test:** a request as tenant A for tenant B's record fails (not found or forbidden), for every new endpoint or query path.

## Sensitive-data checks

- Sensitive fields are never logged, put in error messages or traces, or included in analytics events.
- Nothing sensitive goes to a third party or an AI service unless PROJECT.md explicitly allows that destination.
- Exports and admin actions on sensitive data are audit-logged, if the project audit-logs.
- New storage of sensitive data follows PROJECT.md's rules (encryption, retention).
- Sensitive data doesn't go in URLs or query strings.

## Report

List each check as pass / n/a / risk, with file:line, in the implementation report's appendix, with any risk also named in its risk section.
