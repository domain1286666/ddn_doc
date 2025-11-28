# async-compression 异步压缩库

async-compression 提供了用于压缩和解压缩的异步流适配器，支持多种压缩算法。

## 概述

### 支持的算法

| 算法 | Feature | 压缩率 | 速度 | 用途 |
|------|---------|--------|------|------|
| Gzip | `gzip` | 中等 | 中等 | 通用、HTTP |
| Brotli | `brotli` | 高 | 慢 | Web 资源 |
| Zstd | `zstd` | 高 | 快 | 通用、实时 |
| Deflate | `deflate` | 中等 | 中等 | 兼容性 |
| Lzma/Xz | `xz` | 最高 | 最慢 | 归档 |
| Lz4 | `lz4` | 低 | 最快 | 实时传输 |
| Zlib | `zlib` | 中等 | 中等 | 兼容性 |

### 支持的运行时

| 运行时 | Feature |
|--------|---------|
| Tokio | `tokio` |
| Futures | `futures-io` |

## 基础使用

### 压缩流

```rust
use async_compression::tokio::write::GzipEncoder;
use tokio::io::AsyncWriteExt;

async fn compress_data(data: &[u8]) -> std::io::Result<Vec<u8>> {
    let mut encoder = GzipEncoder::new(Vec::new());
    encoder.write_all(data).await?;
    encoder.shutdown().await?;
    Ok(encoder.into_inner())
}
```

### 解压流

```rust
use async_compression::tokio::bufread::GzipDecoder;
use tokio::io::{AsyncReadExt, BufReader};

async fn decompress_data(compressed: &[u8]) -> std::io::Result<Vec<u8>> {
    let reader = BufReader::new(compressed);
    let mut decoder = GzipDecoder::new(reader);
    let mut decompressed = Vec::new();
    decoder.read_to_end(&mut decompressed).await?;
    Ok(decompressed)
}
```

## Tokio 集成

### Write 编码器

```rust
use async_compression::tokio::write::{
    GzipEncoder, BrotliEncoder, ZstdEncoder, DeflateEncoder,
};
use tokio::io::AsyncWriteExt;
use tokio::fs::File;

// Gzip 压缩到文件
async fn compress_to_file(data: &[u8], path: &str) -> std::io::Result<()> {
    let file = File::create(path).await?;
    let mut encoder = GzipEncoder::new(file);
    encoder.write_all(data).await?;
    encoder.shutdown().await?;
    Ok(())
}

// Brotli 压缩
async fn brotli_compress(data: &[u8]) -> std::io::Result<Vec<u8>> {
    let mut encoder = BrotliEncoder::new(Vec::new());
    encoder.write_all(data).await?;
    encoder.shutdown().await?;
    Ok(encoder.into_inner())
}

// Zstd 压缩
async fn zstd_compress(data: &[u8]) -> std::io::Result<Vec<u8>> {
    let mut encoder = ZstdEncoder::new(Vec::new());
    encoder.write_all(data).await?;
    encoder.shutdown().await?;
    Ok(encoder.into_inner())
}
```

### BufRead 解码器

```rust
use async_compression::tokio::bufread::{
    GzipDecoder, BrotliDecoder, ZstdDecoder, DeflateDecoder,
};
use tokio::io::{AsyncReadExt, BufReader};

// 从文件解压
async fn decompress_from_file(path: &str) -> std::io::Result<Vec<u8>> {
    let file = tokio::fs::File::open(path).await?;
    let reader = BufReader::new(file);
    let mut decoder = GzipDecoder::new(reader);
    let mut data = Vec::new();
    decoder.read_to_end(&mut data).await?;
    Ok(data)
}

// 解压 Brotli
async fn brotli_decompress(compressed: &[u8]) -> std::io::Result<Vec<u8>> {
    let reader = BufReader::new(compressed);
    let mut decoder = BrotliDecoder::new(reader);
    let mut data = Vec::new();
    decoder.read_to_end(&mut data).await?;
    Ok(data)
}
```

## 压缩级别配置

### Gzip

```rust
use async_compression::tokio::write::GzipEncoder;
use async_compression::Level;

// 设置压缩级别
let encoder = GzipEncoder::with_quality(Vec::new(), Level::Best);
let encoder = GzipEncoder::with_quality(Vec::new(), Level::Fastest);
let encoder = GzipEncoder::with_quality(Vec::new(), Level::Default);
let encoder = GzipEncoder::with_quality(Vec::new(), Level::Precise(6));
```

### Brotli

```rust
use async_compression::tokio::write::BrotliEncoder;
use async_compression::Level;

// Brotli 级别 0-11，默认 4
let encoder = BrotliEncoder::with_quality(Vec::new(), Level::Precise(11));  // 最高压缩
let encoder = BrotliEncoder::with_quality(Vec::new(), Level::Fastest);       // 最快速度
```

### Zstd

```rust
use async_compression::tokio::write::ZstdEncoder;
use async_compression::Level;

// Zstd 级别 1-22，默认 3
let encoder = ZstdEncoder::with_quality(Vec::new(), Level::Precise(19));  // 高压缩
let encoder = ZstdEncoder::with_quality(Vec::new(), Level::Default);       // 默认
```

## HTTP 响应压缩

### 使用 Hyper

```rust
use async_compression::tokio::bufread::GzipEncoder;
use hyper::{Body, Response, Request, header};
use tokio::io::BufReader;
use tokio_util::io::ReaderStream;

async fn compress_response(
    req: Request<Body>,
    body: Vec<u8>,
) -> Response<Body> {
    // 检查客户端是否支持 gzip
    let accept_encoding = req.headers()
        .get(header::ACCEPT_ENCODING)
        .and_then(|v| v.to_str().ok())
        .unwrap_or("");

    if accept_encoding.contains("gzip") {
        // 压缩响应
        let reader = BufReader::new(&body[..]);
        let encoder = GzipEncoder::new(reader);
        let stream = ReaderStream::new(encoder);

        Response::builder()
            .header(header::CONTENT_ENCODING, "gzip")
            .body(Body::wrap_stream(stream))
            .unwrap()
    } else {
        Response::new(Body::from(body))
    }
}
```

### 选择最佳压缩算法

```rust
fn select_compression(accept_encoding: &str) -> Option<&'static str> {
    // 优先级: br > zstd > gzip > deflate
    if accept_encoding.contains("br") {
        Some("br")
    } else if accept_encoding.contains("zstd") {
        Some("zstd")
    } else if accept_encoding.contains("gzip") {
        Some("gzip")
    } else if accept_encoding.contains("deflate") {
        Some("deflate")
    } else {
        None
    }
}
```

## 流式处理

### 压缩大文件

```rust
use async_compression::tokio::write::GzipEncoder;
use tokio::io::{AsyncReadExt, AsyncWriteExt, BufReader};
use tokio::fs::File;

async fn compress_large_file(
    input_path: &str,
    output_path: &str,
) -> std::io::Result<()> {
    let input = File::open(input_path).await?;
    let output = File::create(output_path).await?;

    let mut reader = BufReader::new(input);
    let mut encoder = GzipEncoder::new(output);

    let mut buffer = vec![0u8; 8192];
    loop {
        let n = reader.read(&mut buffer).await?;
        if n == 0 {
            break;
        }
        encoder.write_all(&buffer[..n]).await?;
    }
    encoder.shutdown().await?;

    Ok(())
}
```

### 解压流式数据

```rust
use async_compression::tokio::bufread::GzipDecoder;
use tokio::io::{AsyncReadExt, AsyncWriteExt, BufReader};
use tokio::fs::File;

async fn decompress_large_file(
    input_path: &str,
    output_path: &str,
) -> std::io::Result<()> {
    let input = File::open(input_path).await?;
    let mut output = File::create(output_path).await?;

    let reader = BufReader::new(input);
    let mut decoder = GzipDecoder::new(reader);

    let mut buffer = vec![0u8; 8192];
    loop {
        let n = decoder.read(&mut buffer).await?;
        if n == 0 {
            break;
        }
        output.write_all(&buffer[..n]).await?;
    }

    Ok(())
}
```

## 内存压缩

### 压缩字符串

```rust
use async_compression::tokio::write::GzipEncoder;
use tokio::io::AsyncWriteExt;

async fn compress_string(s: &str) -> std::io::Result<Vec<u8>> {
    let mut encoder = GzipEncoder::new(Vec::new());
    encoder.write_all(s.as_bytes()).await?;
    encoder.shutdown().await?;
    Ok(encoder.into_inner())
}
```

### 解压到字符串

```rust
use async_compression::tokio::bufread::GzipDecoder;
use tokio::io::AsyncReadExt;

async fn decompress_to_string(compressed: &[u8]) -> std::io::Result<String> {
    let mut decoder = GzipDecoder::new(compressed);
    let mut decompressed = Vec::new();
    decoder.read_to_end(&mut decompressed).await?;
    String::from_utf8(decompressed)
        .map_err(|e| std::io::Error::new(std::io::ErrorKind::InvalidData, e))
}
```

## 与 Tower-HTTP 集成

```rust
use tower_http::compression::CompressionLayer;
use tower_http::decompression::DecompressionLayer;

// Tower-HTTP 内部使用 async-compression
let service = ServiceBuilder::new()
    .layer(CompressionLayer::new())  // 响应压缩
    .layer(DecompressionLayer::new()) // 请求解压
    .service(my_service);
```

## 多算法支持

### 动态选择压缩

```rust
use async_compression::tokio::write::{
    GzipEncoder, BrotliEncoder, ZstdEncoder, DeflateEncoder,
};
use tokio::io::AsyncWriteExt;

enum Compression {
    Gzip,
    Brotli,
    Zstd,
    Deflate,
    None,
}

async fn compress(data: &[u8], algorithm: Compression) -> std::io::Result<Vec<u8>> {
    match algorithm {
        Compression::Gzip => {
            let mut enc = GzipEncoder::new(Vec::new());
            enc.write_all(data).await?;
            enc.shutdown().await?;
            Ok(enc.into_inner())
        }
        Compression::Brotli => {
            let mut enc = BrotliEncoder::new(Vec::new());
            enc.write_all(data).await?;
            enc.shutdown().await?;
            Ok(enc.into_inner())
        }
        Compression::Zstd => {
            let mut enc = ZstdEncoder::new(Vec::new());
            enc.write_all(data).await?;
            enc.shutdown().await?;
            Ok(enc.into_inner())
        }
        Compression::Deflate => {
            let mut enc = DeflateEncoder::new(Vec::new());
            enc.write_all(data).await?;
            enc.shutdown().await?;
            Ok(enc.into_inner())
        }
        Compression::None => Ok(data.to_vec()),
    }
}
```

## 性能对比

| 算法 | 压缩率 | 压缩速度 | 解压速度 | 内存使用 |
|------|--------|----------|----------|----------|
| LZ4 | 低 | 最快 | 最快 | 低 |
| Zstd (fast) | 中 | 很快 | 很快 | 中 |
| Gzip | 中 | 中等 | 中等 | 中 |
| Zstd (default) | 高 | 快 | 很快 | 中 |
| Brotli | 高 | 慢 | 中等 | 高 |
| LZMA/XZ | 最高 | 最慢 | 慢 | 最高 |

### 选择建议

- **实时传输**: LZ4 或 Zstd (level 1-3)
- **Web 资源**: Brotli 或 Gzip
- **通用文件**: Zstd (default)
- **归档存储**: LZMA/XZ
- **兼容性优先**: Gzip

## Cargo 配置

```toml
[dependencies]
async-compression = { version = "0.4", features = [
    "tokio",
    "gzip",
    "brotli",
    "zstd",
    "deflate",
    # 可选
    # "lz4",
    # "xz",
    # "zlib",
] }
tokio = { version = "1", features = ["full"] }
```

## 功能标志

| Feature | 描述 |
|---------|------|
| `tokio` | Tokio 运行时支持 |
| `futures-io` | Futures I/O 支持 |
| `gzip` | Gzip 算法 |
| `brotli` | Brotli 算法 |
| `zstd` | Zstandard 算法 |
| `deflate` | Deflate 算法 |
| `zlib` | Zlib 算法 |
| `lz4` | LZ4 算法 |
| `xz` | LZMA/XZ 算法 |
| `all` | 所有压缩算法 |
| `all-implementations` | 所有实现 |

---

**来源**:
- https://docs.rs/async-compression
- https://github.com/Nullus157/async-compression
