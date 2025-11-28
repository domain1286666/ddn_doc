# Quinn: Networking Introduction

A brief introduction to networking concepts important for understanding QUIC.

## Protocol Comparison

| Feature | TCP | UDP | QUIC |
|---------|-----|-----|------|
| Connection-oriented | Yes | No | Yes |
| Reliable delivery | Yes | No | Yes (with unreliable extensions) |
| Packet type | Stream-based | Message-based | Stream-based |
| Header size | ~20 bytes | 8 bytes | ~16 bytes |
| Flow control | Yes | No | Yes |
| Congestion control | Kernel | None | Userspace |

## TCP's Modern Challenges

### Head-of-line Blocking

"If a certain packet drops in transmission, all packets have to wait at the transport layer until it is resent."

This creates problems for web applications:
- Multiple HTTP requests needed (HTML, CSS, JavaScript, images)
- HTTP/2 added request multiplexing
- But "data loss of a single packet will still block all response streams because they exist within the context of a single TCP stream"

QUIC solves this by having independent streams - packet loss only affects the specific stream.

### Connection Setup Duration

Traditional TCP+TLS+HTTP stack overhead:
- TCP: 3-way handshake (1.5 RTT)
- TLS 1.3: Additional handshake (1 RTT)
- Total: 2.5 RTT before data

QUIC integrates transport and security:
- First connection: 1 RTT
- Subsequent connections: 0 RTT (early data)

## Why QUIC?

1. **No head-of-line blocking**: Streams are independent
2. **Faster connection setup**: Integrated handshake
3. **Connection migration**: Survive network changes
4. **Userspace implementation**: Faster iteration than kernel TCP
5. **Always encrypted**: TLS 1.3 built-in

## QUIC in HTTP/3

HTTP/3 maps HTTP semantics onto QUIC:
- Each request/response uses its own stream
- Lost packets don't block other requests
- Connection migration enables mobile scenarios
