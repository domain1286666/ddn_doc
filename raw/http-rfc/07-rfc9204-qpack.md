# RFC 9204: QPACK - Field Compression for HTTP/3

QPACK is a compression format for efficiently representing HTTP header and trailer fields in HTTP/3.

## Overview

QPACK is derived from HPACK but redesigned for QUIC's out-of-order delivery model. Key differences:

| Feature | HPACK | QPACK |
|---------|-------|-------|
| Table updates | Inline with headers | Separate streams |
| Head-of-line blocking | Always | Controllable |
| Reference style | Relative only | Absolute + relative |
| Stream dependency | Sequential | Independent |

## Architecture

### Streams

QPACK uses dedicated unidirectional streams:

| Stream Type | Code | Direction | Purpose |
|-------------|------|-----------|---------|
| Encoder stream | 0x02 | Encoder → Decoder | Dynamic table updates |
| Decoder stream | 0x03 | Decoder → Encoder | Acknowledgments |

### Tables

**Static Table**: 99 predefined entries (indices 0-98)

**Dynamic Table**:
- Initially empty with zero capacity
- FIFO eviction
- Capacity controlled by encoder

## Static Table

99 entries optimized for modern HTTP:

| Index | Name | Value |
|-------|------|-------|
| 0 | :authority | (empty) |
| 1 | :path | / |
| 2 | age | 0 |
| 3 | content-disposition | (empty) |
| 4 | content-length | 0 |
| 5 | cookie | (empty) |
| 6 | date | (empty) |
| 7 | etag | (empty) |
| 8 | if-modified-since | (empty) |
| 9 | if-none-match | (empty) |
| 10 | last-modified | (empty) |
| 11 | link | (empty) |
| 12 | location | (empty) |
| 13 | referer | (empty) |
| 14 | set-cookie | (empty) |
| 15 | :method | CONNECT |
| 16 | :method | DELETE |
| 17 | :method | GET |
| 18 | :method | HEAD |
| 19 | :method | OPTIONS |
| 20 | :method | POST |
| 21 | :method | PUT |
| 22 | :scheme | http |
| 23 | :scheme | https |
| 24 | :status | 103 |
| 25 | :status | 200 |
| 26 | :status | 304 |
| 27 | :status | 404 |
| 28 | :status | 503 |
| 29 | accept | */* |
| 30 | accept | application/dns-message |
| 31 | accept-encoding | gzip, deflate, br |
| 32 | accept-ranges | bytes |
| 33 | access-control-allow-headers | cache-control |
| 34 | access-control-allow-headers | content-type |
| 35 | access-control-allow-origin | * |
| 36 | cache-control | max-age=0 |
| 37 | cache-control | max-age=2592000 |
| 38 | cache-control | max-age=604800 |
| 39 | cache-control | no-cache |
| 40 | cache-control | no-store |
| 41 | cache-control | public, max-age=31536000 |
| 42 | content-encoding | br |
| 43 | content-encoding | gzip |
| 44 | content-type | application/dns-message |
| 45 | content-type | application/javascript |
| 46 | content-type | application/json |
| 47 | content-type | application/x-www-form-urlencoded |
| 48 | content-type | image/gif |
| 49 | content-type | image/jpeg |
| 50 | content-type | image/png |
| 51 | content-type | text/css |
| 52 | content-type | text/html; charset=utf-8 |
| 53 | content-type | text/plain |
| 54 | content-type | text/plain;charset=utf-8 |
| 55 | range | bytes=0- |
| 56 | strict-transport-security | max-age=31536000 |
| 57 | strict-transport-security | max-age=31536000; includesubdomains |
| 58 | strict-transport-security | max-age=31536000; includesubdomains; preload |
| 59 | vary | accept-encoding |
| 60 | vary | origin |
| 61 | x-content-type-options | nosniff |
| 62 | x-xss-protection | 1; mode=block |
| 63 | :status | 100 |
| 64-98 | ... | (additional entries) |

## Indexing Schemes

### Absolute Indexing

Each dynamic table entry receives a permanent index starting at 0:

```
Insert order:    0, 1, 2, 3, 4 ...
Absolute index:  0, 1, 2, 3, 4 ...
```

### Relative Indexing

**In encoder instructions**: Count backward from newest entry

```
Dynamic Table (absolute):  0  1  2  3  4 (newest)
Relative index:            4  3  2  1  0
```

**In field representations**: Count backward from Base

```
Base = 3
Dynamic Table:    0  1  2  3  4
Relative index:   3  2  1  0  -
Post-base index:  -  -  -  -  0
```

### Post-Base Indexing

References entries newer than Base:

```
Base = 3
Dynamic Table:    0  1  2  3  4  5
Relative:         3  2  1  0  -  -
Post-base:        -  -  -  -  0  1
```

## Wire Format

### Prefixed Integers

Same as HPACK, using QUIC variable-length encoding.

### String Literals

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

## Encoder Instructions

Sent on encoder stream to modify dynamic table:

### 1. Set Dynamic Table Capacity

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 0 | 1 |   Capacity (5+)  |
+---+---+---+-------------------+
```

### 2. Insert with Name Reference

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 1 | T |    Name Index (6+)   |
+---+---+-----------------------+
| H |     Value Length (7+)    |
+---+---------------------------+
|  Value String (Length octets) |
+-------------------------------+
```

T = 1: Static table reference
T = 0: Dynamic table reference

### 3. Insert with Literal Name

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 1 | H |  Name Length (5+)|
+---+---+---+-------------------+
|  Name String (Length octets)  |
+-------------------------------+
| H |     Value Length (7+)    |
+---+---------------------------+
|  Value String (Length octets) |
+-------------------------------+
```

### 4. Duplicate

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 0 | 0 |    Index (5+)    |
+---+---+---+-------------------+
```

Duplicates existing entry to make it non-evictable.

## Decoder Instructions

Sent on decoder stream:

### 1. Section Acknowledgment

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 1 |      Stream ID (7+)      |
+---+---------------------------+
```

Confirms field section processing, enables eviction.

### 2. Stream Cancellation

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 1 |     Stream ID (6+)   |
+---+---+-----------------------+
```

Notifies encoder of stream cancellation.

### 3. Insert Count Increment

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 0 |     Increment (6+)   |
+---+---+-----------------------+
```

Signals received insertions without acknowledging usage.

## Field Section Format

### Encoded Field Section Prefix

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
|   Required Insert Count (8+) |
+---+---------------------------+
| S |      Delta Base (7+)     |
+---+---------------------------+
```

- Required Insert Count: Minimum dynamic table entries needed
- S: Sign of delta (0 = non-negative, 1 = negative)
- Delta Base: Offset from Required Insert Count

### Field Line Representations

#### Indexed Field Line

Static table:
```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 1 | 1 |      Index (6+)      |
+---+---+-----------------------+
```

Dynamic table (relative to Base):
```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 1 | 0 |      Index (6+)      |
+---+---+-----------------------+
```

#### Indexed with Post-Base Index

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 0 | 0 | 1 |  Index (4+)  |
+---+---+---+---+---------------+
```

#### Literal with Name Reference

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 1 | N | T |Name Index(4+)|
+---+---+---+---+---------------+
| H |     Value Length (7+)    |
+---+---------------------------+
|  Value String (Length octets) |
+-------------------------------+
```

N = 1: Never index
T = 1: Static table
T = 0: Dynamic table

#### Literal with Literal Name

```
  0   1   2   3   4   5   6   7
+---+---+---+---+---+---+---+---+
| 0 | 0 | 1 | N | H |NameLen(3+)|
+---+---+---+---+---+-----------+
|  Name String (Length octets)  |
+-------------------------------+
| H |     Value Length (7+)    |
+---+---------------------------+
|  Value String (Length octets) |
+-------------------------------+
```

## Blocking Behavior

### Required Insert Count

Each encoded field section specifies Required Insert Count:
- If decoder hasn't received enough entries: stream blocks
- SETTINGS_QPACK_BLOCKED_STREAMS limits concurrent blocked streams

### Example Flow

```
Encoder                              Decoder
  |                                    |
  |--- Insert (entry 0) ------------->|
  |--- Insert (entry 1) ------------->|
  |                                    |
  |                                    |  Stream 4: HEADERS
  |                                    |  Required Insert Count = 2
  |                                    |  (can decode immediately)
  |                                    |
  |--- Insert (entry 2) ------------->|
  |                                    |
  |                                    |  Stream 8: HEADERS
  |                                    |  Required Insert Count = 3
  |                                    |  (can decode immediately)
  |                                    |
  |<-- Section Acknowledgment (4) ----|
  |<-- Section Acknowledgment (8) ----|
```

## Configuration Parameters

| Setting | Code | Default | Description |
|---------|------|---------|-------------|
| QPACK_MAX_TABLE_CAPACITY | 0x01 | 0 | Max dynamic table size |
| QPACK_BLOCKED_STREAMS | 0x07 | 0 | Max blocked streams |

## Error Codes

| Error | Code | Description |
|-------|------|-------------|
| QPACK_DECOMPRESSION_FAILED | 0x200 | Field section decoding failure |
| QPACK_ENCODER_STREAM_ERROR | 0x201 | Invalid encoder instruction |
| QPACK_DECODER_STREAM_ERROR | 0x202 | Invalid decoder instruction |

## Security Considerations

### Compression Attacks

QPACK mitigates CRIME-style attacks by:
- Requiring complete field value matches
- Never-indexed literals for sensitive values
- Separate compression contexts per connection

### Recommendations

1. Mark sensitive headers as never-indexed:
   - Authorization
   - Cookie
   - Set-Cookie

2. Implement resource limits:
   - Maximum table capacity
   - Maximum blocked streams
   - Maximum field section size

### Memory Protection

- QPACK_MAX_TABLE_CAPACITY bounds memory usage
- QPACK_BLOCKED_STREAMS limits blocking resources
- Implementations should limit unsent instruction data

## Encoding Example

### Request

```
:method: GET
:scheme: https
:path: /index.html
:authority: www.example.com
accept: text/html
```

### Encoded (with empty dynamic table)

Encoder stream: (empty - no insertions)

Request stream:
```
0000                                    | Required Insert Count = 0
00                                      | Delta Base = 0

d1                                      | :method: GET (static 17)
d7                                      | :scheme: https (static 23)
51 0b 2f 69 6e 64 65 78 2e 68 74 6d 6c | :path: /index.html
                                        |   (literal, static name 1)
c0 0f 77 77 77 2e 65 78 61 6d 70 6c 65 | :authority: www.example.com
   2e 63 6f 6d                          |   (literal, static name 0)
5f 1d 09 74 65 78 74 2f 68 74 6d 6c    | accept: text/html
                                        |   (literal, static name 29)
```

---

**Source**: https://httpwg.org/specs/rfc9204.html
