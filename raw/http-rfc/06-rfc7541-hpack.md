# RFC 7541: HPACK - Header Compression for HTTP/2

HPACK is a compression format designed to efficiently represent HTTP header fields in HTTP/2 connections.

## Overview

HPACK addresses:
- Bandwidth consumption from large HTTP headers
- Security vulnerabilities from compression-based attacks (CRIME)
- Inefficiency of repeated headers across requests

## Compression Architecture

### Dual-Table System

HPACK uses two tables for indexing:

| Table | Size | Content |
|-------|------|---------|
| Static Table | 61 entries | Predefined common headers |
| Dynamic Table | Variable | Recently transmitted headers |

Combined index space:
- Indices 1-61: Static table
- Indices 62+: Dynamic table

## Static Table

61 predefined entries for common headers:

| Index | Header Name | Header Value |
|-------|-------------|--------------|
| 1 | :authority | (empty) |
| 2 | :method | GET |
| 3 | :method | POST |
| 4 | :path | / |
| 5 | :path | /index.html |
| 6 | :scheme | http |
| 7 | :scheme | https |
| 8 | :status | 200 |
| 9 | :status | 204 |
| 10 | :status | 206 |
| 11 | :status | 304 |
| 12 | :status | 400 |
| 13 | :status | 404 |
| 14 | :status | 500 |
| 15 | accept-charset | (empty) |
| 16 | accept-encoding | gzip, deflate |
| 17 | accept-language | (empty) |
| 18 | accept-ranges | (empty) |
| 19 | accept | (empty) |
| 20 | access-control-allow-origin | (empty) |
| 21 | age | (empty) |
| 22 | allow | (empty) |
| 23 | authorization | (empty) |
| 24 | cache-control | (empty) |
| 25 | content-disposition | (empty) |
| 26 | content-encoding | (empty) |
| 27 | content-language | (empty) |
| 28 | content-length | (empty) |
| 29 | content-location | (empty) |
| 30 | content-range | (empty) |
| 31 | content-type | (empty) |
| 32 | cookie | (empty) |
| 33 | date | (empty) |
| 34 | etag | (empty) |
| 35 | expect | (empty) |
| 36 | expires | (empty) |
| 37 | from | (empty) |
| 38 | host | (empty) |
| 39 | if-match | (empty) |
| 40 | if-modified-since | (empty) |
| 41 | if-none-match | (empty) |
| 42 | if-range | (empty) |
| 43 | if-unmodified-since | (empty) |
| 44 | last-modified | (empty) |
| 45 | link | (empty) |
| 46 | location | (empty) |
| 47 | max-forwards | (empty) |
| 48 | proxy-authenticate | (empty) |
| 49 | proxy-authorization | (empty) |
| 50 | range | (empty) |
| 51 | referer | (empty) |
| 52 | refresh | (empty) |
| 53 | retry-after | (empty) |
| 54 | server | (empty) |
| 55 | set-cookie | (empty) |
| 56 | strict-transport-security | (empty) |
| 57 | transfer-encoding | (empty) |
| 58 | user-agent | (empty) |
| 59 | vary | (empty) |
| 60 | via | (empty) |
| 61 | www-authenticate | (empty) |

## Dynamic Table

### Properties

- FIFO (First-In-First-Out) eviction
- Newest entries at lowest indices
- Initial max size: 4,096 bytes
- Configurable via SETTINGS_HEADER_TABLE_SIZE

### Entry Size

Entry size = name length + value length + 32 bytes (overhead)

### Eviction

When adding entries would exceed max size:
1. Evict oldest entries until space available
2. If entry size > max size, table becomes empty

## Header Field Representations

### 1. Indexed Representation

Reference existing table entry:

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 1 |        Index (7+)        |
+---+---------------------------+
```

Example: Index 2 = `:method: GET`

### 2. Literal with Incremental Indexing

Add new entry to dynamic table:

**Indexed name:**
```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 1 |      Index (6+)      |
+---+---+-----------------------+
| H |     Value Length (7+)    |
+---+---------------------------+
| Value String (Length octets)  |
+-------------------------------+
```

**New name:**
```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 1 |           0          |
+---+---+-----------------------+
| H |     Name Length (7+)     |
+---+---------------------------+
|  Name String (Length octets)  |
+-------------------------------+
| H |     Value Length (7+)    |
+---+---------------------------+
| Value String (Length octets)  |
+-------------------------------+
```

### 3. Literal without Indexing

Transmit without adding to table:

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 0 | 0 | 0 |  Index (4+)  |
+---+---+-----------------------+
| H |     Value Length (7+)    |
+---+---------------------------+
| Value String (Length octets)  |
+-------------------------------+
```

### 4. Never Indexed

Prevent intermediary compression:

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 0 | 0 | 1 |  Index (4+)  |
+---+---+-----------------------+
| H |     Value Length (7+)    |
+---+---------------------------+
| Value String (Length octets)  |
+-------------------------------+
```

Use for sensitive values like cookies, authorization.

## Integer Encoding

Variable-length integer representation:

### Prefix Encoding

If value < 2^N - 1:
```
+---+---+---+---+---+---+---+---+
| ? | ? | ? |     Value         |
+---+---+---+-------------------+
```

If value >= 2^N - 1:
```
+---+---+---+---+---+---+---+---+
| ? | ? | ? | 1 | 1 | 1 | 1 | 1 |  (all 1s in prefix)
+---+---+---+-------------------+
| 1 |    Value - (2^N - 1)     |  (continuation)
+---+---------------------------+
| 0 |    Remaining value       |  (final byte)
+---+---------------------------+
```

### Example: Encoding 1337 with 5-bit prefix

```
1337 = 31 + 1306
1306 = 128 * 10 + 26

  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| X | X | X | 1 | 1 | 1 | 1 | 1 |  31 (5 bits all 1s)
+---+---+---+---+---+---+---+---+
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |  154 (26 + 128, continue)
+---+---+---+---+---+---+---+---+
| 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |  10 (final)
+---+---+---+---+---+---+---+---+
```

## String Encoding

### String Literal

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| H |    String Length (7+)    |
+---+---------------------------+
|  String Data (Length octets)  |
+-------------------------------+
```

H = 1: Huffman encoded
H = 0: Raw octets

### Huffman Encoding

Static Huffman table optimized for HTTP headers:

| Symbol | Code | Bits |
|--------|------|------|
| ' ' (32) | 010100 | 6 |
| '0' | 00000 | 5 |
| '1' | 00001 | 5 |
| 'a' | 00011 | 5 |
| 'e' | 00101 | 5 |
| 'i' | 00110 | 5 |
| 'o' | 00111 | 5 |
| ... | ... | ... |

Padding: Use EOS symbol (0x3fffffff) bits to fill final byte.

## Dynamic Table Size Update

Signal maximum size change:

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 0 | 1 |   Max size (5+)  |
+---+---------------------------+
```

Must occur at beginning of header block after SETTINGS change.

## Encoding Examples

### First Request

```
:method: GET
:scheme: http
:path: /
:authority: www.example.com
```

Encoded:
```
82                                      | :method: GET (indexed 2)
86                                      | :scheme: http (indexed 6)
84                                      | :path: / (indexed 4)
41 0f 77 77 77 2e 65 78 61 6d 70 6c 65  | :authority: www.example.com
   2e 63 6f 6d                          |   (literal, indexed name 1)
```

Dynamic table after encoding:
```
[62] :authority: www.example.com
```

### Second Request

```
:method: GET
:scheme: http
:path: /
:authority: www.example.com
cache-control: no-cache
```

Encoded:
```
82                                      | :method: GET (indexed 2)
86                                      | :scheme: http (indexed 6)
84                                      | :path: / (indexed 4)
be                                      | :authority: www.example.com (indexed 62)
58 08 6e 6f 2d 63 61 63 68 65           | cache-control: no-cache
                                        |   (literal, indexed name 24)
```

Dynamic table after encoding:
```
[62] cache-control: no-cache
[63] :authority: www.example.com
```

## Security Considerations

### CRIME-style Attacks

HPACK mitigates compression attacks by:
- Requiring complete header value matches (not character-by-character)
- Never-indexed literals for sensitive values
- Separate compression contexts

### Recommendations

1. Use never-indexed for:
   - Authorization headers
   - Cookie values
   - Other sensitive data

2. Avoid compression for low-entropy secrets

3. Implement resource limits:
   - Maximum dynamic table size
   - Maximum header list size

## Implementation Notes

### Encoder Strategy

1. Check static table for match
2. Check dynamic table for match
3. If found: use indexed representation
4. If name found: use literal with indexed name
5. Otherwise: use literal with new name

### Decoder Requirements

1. Process representations in order
2. Maintain synchronized dynamic table
3. Validate table size updates
4. Handle eviction correctly

---

**Source**: https://httpwg.org/specs/rfc7541.html
