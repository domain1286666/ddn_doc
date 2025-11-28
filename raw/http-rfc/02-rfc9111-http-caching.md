# RFC 9111: HTTP Caching

RFC 9111 is the current standard for HTTP caching mechanisms, obsoleting RFC 7234.

## Overview

HTTP caching reduces latency and network traffic by storing and reusing responses. The specification defines cache behavior, freshness calculations, validation mechanisms, and cache-control directives.

## Core Concepts

### Cache Types

| Type | Description |
|------|-------------|
| Shared Cache | Serves multiple users, typically intermediaries |
| Private Cache | Dedicated to single user, often in browsers |

### Cache Key

The cache key is the information a cache uses to choose a response, typically comprising:
- Request method
- Target URI

Many implementations focus solely on the URI for GET requests.

## Storage Requirements

Caches must follow specific rules before storing responses:

1. The request method must be recognized
2. The response status code must be final
3. The `no-store` directive must be absent
4. For shared caches, the `Authorization` header requires explicit caching permission
5. The response must contain explicit caching information:
   - `max-age` directive
   - `Expires` header
   - `public` directive
   - Or be heuristically cacheable

### Header Storage

Caches MUST include all received response header fields, with specific exceptions for:
- Connection-related headers
- Proxy-specific fields

## Response Construction

When reusing cached responses, several conditions must be met:

1. Target URIs must match
2. Request methods must be compatible
3. The `Vary` header fields must align with the original request
4. The response must be:
   - Fresh, OR
   - Allowed to serve stale, OR
   - Successfully validated

## Freshness and Validation

### Freshness Calculation

A response is fresh when: `freshness_lifetime > current_age`

Freshness lifetime derives from (in order of precedence):
1. `s-maxage` directive (shared caches only)
2. `max-age` directive
3. `Expires` header
4. Heuristic calculation (if allowed)

### Age Calculation

The `Age` header represents elapsed time since origin server generation or validation:

```
age_value = corrected_initial_age + resident_time
corrected_initial_age = max(apparent_age, corrected_age_value)
apparent_age = max(0, response_time - date_value)
```

### Heuristic Freshness

When no explicit expiration is present, caches may calculate heuristic freshness:

```
heuristic_freshness = (date_value - last_modified_value) * fraction
```

A typical fraction is 10% (0.1).

### Validation

When cached responses aren't fresh, conditional requests enable efficient validation:

| Request Header | Response |
|----------------|----------|
| If-None-Match (ETag) | 304 Not Modified or full response |
| If-Modified-Since | 304 Not Modified or full response |

304 responses update cached metadata without retransmitting content.

## Cache-Control Directives

### Response Directives

| Directive | Description |
|-----------|-------------|
| max-age=N | Freshness lifetime in seconds |
| s-maxage=N | Overrides max-age for shared caches |
| no-cache | Requires validation before reuse |
| no-store | Must not store the response |
| must-revalidate | Must validate stale responses |
| proxy-revalidate | must-revalidate for shared caches |
| private | Only private caches may store |
| public | Any cache may store |
| no-transform | Must not modify content |
| immutable | Response won't change during freshness |
| stale-while-revalidate=N | May serve stale while revalidating |
| stale-if-error=N | May serve stale on error |

### Request Directives

| Directive | Description |
|-----------|-------------|
| max-age=N | Accept responses younger than N seconds |
| max-stale[=N] | Accept stale responses (optionally limited) |
| min-fresh=N | Require responses fresh for N more seconds |
| no-cache | Require validation before reuse |
| no-store | Do not store response |
| no-transform | Do not modify content |
| only-if-cached | Only return cached response |

## Special Scenarios

### Stale Responses

Caches may serve responses exceeding their freshness lifetime only when:
- Disconnected from origin server
- Explicitly permitted by directives like `max-stale`
- Permitted by `stale-while-revalidate` or `stale-if-error`

Stale responses must include a `Warning` header (deprecated in HTTP/1.1 but still used).

### Partial Content

Caches may:
- Store incomplete 200 responses if recorded as incomplete
- Combine multiple range requests into complete responses
- Store 206 (Partial Content) responses

### Cache Invalidation

Unsafe methods (PUT, POST, DELETE) trigger invalidation of cached responses at:
- The request URI
- URIs in `Location` header
- URIs in `Content-Location` header

## Vary Header

The `Vary` response header indicates which request headers influenced the response:

```http
Vary: Accept-Encoding, Accept-Language
```

Caches must consider these headers when matching requests to cached responses.

### Vary: *

`Vary: *` indicates the response varies on factors beyond request headers, making it uncacheable without validation.

## Warning Header (Deprecated)

The Warning header conveyed additional information about cache status:

| Code | Meaning |
|------|---------|
| 110 | Response is stale |
| 111 | Revalidation failed |
| 112 | Disconnected operation |
| 113 | Heuristic expiration |
| 199 | Miscellaneous warning |
| 214 | Transformation applied |
| 299 | Miscellaneous persistent warning |

Note: Warning is deprecated but may still be encountered.

## Example Cache Flow

```
Client                  Cache                   Origin
  |                       |                       |
  |-- GET /resource ----->|                       |
  |                       |-- GET /resource ----->|
  |                       |<-- 200 OK, max-age=60-|
  |<-- 200 OK ------------|                       |
  |                       |                       |
  |-- GET /resource ----->|                       |
  |<-- 200 OK (cached)----|  (within 60 seconds)  |
  |                       |                       |
  |-- GET /resource ----->|                       |
  |                       |-- If-None-Match ----->|
  |                       |<-- 304 Not Modified --|
  |<-- 200 OK (validated)-|                       |
```

## Security Considerations

- Private data may be stored in shared caches if misconfigured
- Cache poisoning attacks can affect multiple users
- Timing attacks may reveal cached content
- The `private` directive prevents shared cache storage

---

**Source**: https://www.rfc-editor.org/rfc/rfc9111.html
