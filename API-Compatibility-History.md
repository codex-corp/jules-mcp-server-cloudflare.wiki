# Changelog

All notable changes to the Jules MCP integration are documented here.

## Compatibility Baseline

* **Jules REST API:** `v1alpha`
* **Last compatibility verification:** 2026-09-17
* **Verified against:** current Jules API reference and live API responses
* **Status:** Compatible

> Jules REST API is currently an alpha API. Upstream schemas and request contracts may change without a stable-version guarantee. Any Jules API or changelog update affecting Sources, Sessions, Activities, or request parameters should trigger a compatibility review of this MCP integration.

---

## [2026-09-17] — Jules API Compatibility & Reliability Update

### Background

The MCP integration had drifted from the current Jules REST API contract. Several tools were using older assumptions about Source and Activity response structures and activity filtering.

The failures were caused primarily by upstream API contract evolution rather than Jules service availability.

### Fixed

* Updated Source parsing for the current `v1alpha` `GitHubRepo` structure, where `defaultBranch` is a `GitHubBranch` object rather than a plain string.
* Added Activity normalization for the current Jules event-based Activity schema.
* Added support for:

  * `planGenerated`
  * `planApproved`
  * `userMessaged`
  * `agentMessaged`
  * `progressUpdated`
  * `sessionCompleted`
  * `sessionFailed`
* Normalized `createTime` into the stable MCP activity timestamp.
* Converted structured Plan objects into compact textual summaries.
* Updated `get_activity` to use the same normalization pipeline as activity listing.
* Prevented raw media, encoded payloads, and large artifact bodies from leaking into compact MCP responses.

### Activity Cursor Fix

The integration previously attempted incremental activity retrieval using:

```text
filter=createTime>"..."
```

Jules introduced timestamp-based Activity filtering on **2026-01-26** using `createTime` directly as a range cursor.

Updated requests now use:

```text
?createTime=<RFC3339 timestamp>
```

`get_activities_since` was verified successfully against the live API on 2026-09-17.

### Error Handling

Standardized Jules MCP failures into a structured error contract containing:

* stable error code
* retryability
* upstream HTTP status when available
* upstream Jules error code when available

This allows MCP consumers to distinguish failures such as:

* invalid arguments
* authentication failures
* permission failures
* missing resources
* rate limiting
* upstream outages
* timeouts
* response validation failures
* internal adapter errors

Detailed upstream diagnostics remain server-side and are not exposed through MCP responses.

### Architecture

Introduced normalization boundaries between the upstream Jules API and the MCP public contract:

```text
Jules REST API
      ↓
Jules API DTO
      ↓
Normalizer
      ↓
Stable Internal Model
      ↓
Compact MCP Response
```

This reduces coupling between Jules `v1alpha` response changes and MCP consumers.

### Verification

Live compatibility tests passed for:

* Source listing
* Source details
* Session listing and pagination
* Session status
* Activity listing
* Incremental activity retrieval using `createTime`
* Individual Activity retrieval
* Structured `NOT_FOUND` failures

Contract coverage was added for current Activity structures, pagination, cursor handling, Activity variants, and upstream error mapping.

---

## Upstream API History Relevant to This Integration

### 2026-01-26

Jules added timestamp-based Activity filtering using:

```text
createTime=<timestamp>
```

Activities are treated as immutable session events and `createTime` acts as a range cursor for incremental retrieval.

### 2025-10-03

Jules REST API was introduced publicly under:

```text
/v1alpha
```

---

## Maintenance Rule

When Jules publishes an API or changelog update:

1. Review changes affecting `v1alpha` Sources, Sessions, and Activities.
2. Compare the documented schemas against the normalization layer.
3. Run contract tests.
4. Run the live read-only compatibility suite.
5. Update the compatibility verification date above.
6. Add a dated entry here if the MCP contract or normalizer changes.

Do not expose upstream Jules DTOs directly through MCP tools. All upstream changes must pass through the normalization layer first.
