# Framing

Framing is "the process of taking a byte stream and converting it to a stream of frames."

## Frame Definition

A frame is a unit of data transmitted between peers:

```rust
enum Frame {
    Simple(String),
    Error(String),
    Integer(u64),
    Bulk(Bytes),
    Null,
    Array(Vec<Frame>),
}
```

## Connection Struct

```rust
use bytes::BytesMut;
use tokio::net::TcpStream;
use tokio::io::BufWriter;

struct Connection {
    stream: BufWriter<TcpStream>,
    buffer: BytesMut,
}

impl Connection {
    pub fn new(stream: TcpStream) -> Connection {
        Connection {
            stream: BufWriter::new(stream),
            buffer: BytesMut::with_capacity(4096),
        }
    }
}
```

## Reading Frames

```rust
use tokio::io::AsyncReadExt;
use mini_redis::{Frame, Result};

impl Connection {
    pub async fn read_frame(&mut self) -> Result<Option<Frame>> {
        loop {
            // Try to parse a frame from buffered data
            if let Some(frame) = self.parse_frame()? {
                return Ok(Some(frame));
            }

            // Read more data from socket
            if 0 == self.stream.read_buf(&mut self.buffer).await? {
                // Clean EOF
                if self.buffer.is_empty() {
                    return Ok(None);
                } else {
                    // Partial frame, connection reset
                    return Err("connection reset by peer".into());
                }
            }
        }
    }

    fn parse_frame(&mut self) -> Result<Option<Frame>> {
        use mini_redis::frame::Error::Incomplete;

        // Create cursor for parsing
        let mut buf = Cursor::new(&self.buffer[..]);

        // Check if complete frame exists
        match Frame::check(&mut buf) {
            Ok(_) => {
                // Get byte length of frame
                let len = buf.position() as usize;

                // Reset cursor and parse
                buf.set_position(0);
                let frame = Frame::parse(&mut buf)?;

                // Remove parsed bytes from buffer
                self.buffer.advance(len);

                Ok(Some(frame))
            }
            Err(Incomplete) => Ok(None),
            Err(e) => Err(e.into()),
        }
    }
}
```

## The Buf Trait

The `bytes` crate provides `Buf` and `BufMut` traits:

```rust
use bytes::Buf;

// Read a u8
let byte = buf.get_u8();

// Read bytes into slice
buf.copy_to_slice(&mut dst);

// Advance cursor
buf.advance(n);

// Check remaining
let remaining = buf.remaining();
```

Benefits:
- No manual cursor management
- Efficient memory handling
- Avoids unnecessary buffer initialization

## Writing Frames

```rust
use tokio::io::AsyncWriteExt;

impl Connection {
    pub async fn write_frame(&mut self, frame: &Frame) -> Result<()> {
        match frame {
            Frame::Simple(val) => {
                self.stream.write_u8(b'+').await?;
                self.stream.write_all(val.as_bytes()).await?;
                self.stream.write_all(b"\r\n").await?;
            }
            Frame::Error(val) => {
                self.stream.write_u8(b'-').await?;
                self.stream.write_all(val.as_bytes()).await?;
                self.stream.write_all(b"\r\n").await?;
            }
            Frame::Integer(val) => {
                self.stream.write_u8(b':').await?;
                self.write_decimal(*val).await?;
            }
            Frame::Null => {
                self.stream.write_all(b"$-1\r\n").await?;
            }
            Frame::Bulk(val) => {
                let len = val.len();
                self.stream.write_u8(b'$').await?;
                self.write_decimal(len as u64).await?;
                self.stream.write_all(val).await?;
                self.stream.write_all(b"\r\n").await?;
            }
            Frame::Array(_) => unimplemented!(),
        }

        // Flush to socket
        self.stream.flush().await?;

        Ok(())
    }
}
```

## BufWriter

`BufWriter` minimizes syscalls by buffering writes:

```rust
use tokio::io::BufWriter;

let stream = BufWriter::new(tcp_stream);
```

- Accumulates small writes in memory
- Flushes when buffer is full
- Call `flush()` to force write to socket

## Design Considerations

Including `flush()` in `write_frame()` trades off:
- **Pro**: Simpler API, data sent immediately
- **Con**: Fewer batched writes, potentially more syscalls

For high-throughput scenarios, consider batching multiple frames before flushing.
