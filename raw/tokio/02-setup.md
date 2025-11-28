# Tokio Tutorial: Setup

This tutorial will guide you through building a Redis client and server using Tokio.

## Mini-Redis

We will use Mini-Redis, which is "designed with the primary goal of learning Tokio, and is therefore very well commented."

Mini-Redis is available on GitHub: https://github.com/tokio-rs/mini-redis

For production use, there are full Redis client implementations on crates.io.

## Prerequisites

### Rust Installation

Ensure you have Rust installed. The minimum supported version is 1.45.0, though the latest stable version is recommended.

```bash
rustc --version
```

### Install Mini-Redis

Install the Mini-Redis server:

```bash
cargo install mini-redis
```

### Start the Server

Start the Mini-Redis server:

```bash
mini-redis-server
```

### Test the Installation

In a separate terminal, test the server:

```bash
mini-redis-cli get foo
```

If everything is working, you should see `(nil)` since no value has been set yet.

## Project Setup

Create a new Rust project:

```bash
cargo new my-redis
cd my-redis
```

Add dependencies to `Cargo.toml`:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
mini-redis = "0.4"
```

## Getting Help

If you run into problems:
- Discord: https://discord.gg/tokio
- GitHub Discussions: https://github.com/tokio-rs/tokio/discussions

You're now ready to proceed to the "Hello Tokio" section!
