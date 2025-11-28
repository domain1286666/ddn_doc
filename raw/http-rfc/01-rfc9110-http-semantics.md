# RFC 9110: HTTP Semantics

RFC 9110, published in June 2022, defines the core semantics of HTTP across all protocol versions.

## Overview

RFC 9110 separates semantic definitions from version-specific messaging syntax, allowing independent evolution of HTTP/1.1, HTTP/2, and HTTP/3.

## Core Architecture

### Resources and Representations

HTTP operates on the principle that a "resource" is identified by a URI, but actual communication transfers "representations"—data formatted to reflect a resource's state at a specific moment. This abstraction enables flexibility: the same resource identifier can serve different formats based on content negotiation.

### Key Participants

- **Clients** initiate requests; **servers** respond authoritatively
- **Intermediaries** (proxies, gateways, tunnels) forward or transform messages
- **Caches** store responses to reduce latency and bandwidth
- **User agents** represent the initiating program (browsers, APIs, automation tools)

## Fundamental Concepts

### Stateless Protocol

Each request can be understood independently. Connections carry no inherent meaning—consecutive messages on the same connection don't imply relationship unless explicitly secured.

### Message Structure

Requests contain:
- Method (GET, POST, etc.)
- Target resource identifier
- Header fields (metadata and modifiers)
- Optional content body
- Optional trailer fields

Responses include:
- Status code (3-digit indicator of outcome)
- Header fields (metadata)
- Optional content body
- Optional trailer fields

## HTTP Methods

**Safe methods** (GET, HEAD, OPTIONS, TRACE) produce no resource modifications.

**Idempotent methods** (GET, HEAD, PUT, DELETE, OPTIONS, TRACE) produce identical results regardless of repetition.

### Method Definitions

| Method | Description |
|--------|-------------|
| GET | Retrieve representation |
| HEAD | Retrieve headers without content |
| POST | Process representation according to resource semantics |
| PUT | Replace or create resource |
| DELETE | Remove resource |
| CONNECT | Establish tunnel through proxy |
| OPTIONS | Describe communication options |
| TRACE | Diagnostic message loop |

## Content Negotiation

Clients signal preferences via Accept headers:
- `Accept` - content type
- `Accept-Encoding` - compression encoding
- `Accept-Language` - language preference
- `Accept-Charset` - character set

Servers select from available representations or return 406 (Not Acceptable). The `Vary` field indicates which request headers influenced response selection.

## Conditional Requests

Validators (ETag or Last-Modified) enable efficient updates:

| Header | Purpose |
|--------|---------|
| If-Match | Proceed only if current state matches |
| If-None-Match | Proceed only if state differs |
| If-Modified-Since | Conditional on modification date |
| If-Unmodified-Since | Prevent updates to modified resources |

## Range Requests

Clients request partial content via Range header. Servers respond with 206 (Partial Content), supporting efficient resumable downloads and multi-part responses.

## Status Codes

### 1xx - Informational
- 100 Continue
- 101 Switching Protocols

### 2xx - Success
- 200 OK
- 201 Created
- 202 Accepted
- 204 No Content
- 206 Partial Content

### 3xx - Redirection
- 301 Moved Permanently
- 302 Found
- 303 See Other
- 304 Not Modified
- 307 Temporary Redirect
- 308 Permanent Redirect

### 4xx - Client Error
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 405 Method Not Allowed
- 406 Not Acceptable
- 408 Request Timeout
- 409 Conflict
- 410 Gone
- 411 Length Required
- 413 Content Too Large
- 414 URI Too Long
- 415 Unsupported Media Type
- 422 Unprocessable Content
- 426 Upgrade Required

### 5xx - Server Error
- 500 Internal Server Error
- 501 Not Implemented
- 502 Bad Gateway
- 503 Service Unavailable
- 504 Gateway Timeout
- 505 HTTP Version Not Supported

## Authentication

HTTP supports challenge-response authentication:
1. Server sends `WWW-Authenticate` challenge
2. Client responds with `Authorization` credentials
3. Schemes (Basic, Bearer, Digest) defined separately
4. Proxy authentication uses parallel `Proxy-Authenticate`/`Proxy-Authorization`

## URI Schemes

- **http**: Unencrypted TCP port 80 (default)
- **https**: TLS-encrypted TCP port 443 (default), requiring server authentication

Fragment identifiers are client-side only and never transmitted to servers.

## Header Fields

Fields are case-insensitive names followed by values. Multiple headers with the same name are combinable (except Set-Cookie variants). Field values support tokens, quoted strings, parameters, and date formats.

### Common Request Headers

| Header | Purpose |
|--------|---------|
| Host | Target host and port |
| User-Agent | Client software identification |
| Accept | Acceptable media types |
| Accept-Language | Preferred languages |
| Accept-Encoding | Acceptable encodings |
| Authorization | Authentication credentials |
| Cookie | Stored cookies |
| If-Match | Conditional request |
| If-None-Match | Conditional request |
| If-Modified-Since | Conditional request |
| Range | Request partial content |

### Common Response Headers

| Header | Purpose |
|--------|---------|
| Content-Type | Media type of body |
| Content-Length | Size of body |
| Content-Encoding | Encoding applied |
| Content-Language | Language of content |
| Cache-Control | Caching directives |
| ETag | Entity tag for validation |
| Last-Modified | Last modification date |
| Location | Redirect target |
| Set-Cookie | Set client cookie |
| WWW-Authenticate | Authentication challenge |

## Caching

HTTP distinguishes between:
- **Cacheability**: Whether storage is permitted
- **Cache reusability**: Whether stored responses satisfy current requests

Caching behavior is governed by Cache-Control directives and validator freshness.

## Extensibility Mechanisms

HTTP is deliberately extensible:
- New methods registered in IANA registry
- Status codes extensible; unknown codes treated by class
- Field names registered; recipients ignore unrecognized fields
- Authentication schemes added without core protocol changes

## Security Considerations

The specification addresses:
- Authority establishment (authentication, HTTPS certificate verification)
- Intermediary risks and potential for message modification
- Information disclosure in URIs, headers, and logs
- Fragment identifier handling in redirects
- Credential confidentiality requirements
- Denial-of-service vulnerabilities via Range requests

## Version Semantics

HTTP version numbers (e.g., HTTP/1.1) indicate wire-format compatibility:
- Major versions signal incompatible syntax changes
- Minor versions indicate expanded capabilities while maintaining backward compatibility

## Key Design Principles

HTTP achieves its longevity through:
- **Uniform interface** independent of resource type
- **Separation of concerns** (identification vs. semantics vs. transport)
- **Graceful extensibility** through header fields and new methods
- **Statelessness** enabling scalability and distribution
- **Representation abstraction** allowing protocol evolution

---

**Source**: https://www.rfc-editor.org/rfc/rfc9110.html
