# Linux io_uring 与 Rust 异步 I/O

本文档介绍 Linux io_uring 接口及其在 Rust 高性能网络编程中的应用。

## io_uring 概述

### 什么是 io_uring？

io_uring 是 Linux 内核 5.1 (2019) 引入的异步 I/O 接口，它代表了 Linux I/O 模型的重大革新。

```
传统 I/O 模型                      io_uring 模型
┌─────────────┐                   ┌─────────────┐
│  用户空间    │                   │  用户空间    │
│             │                   │ ┌─────────┐ │
│  系统调用    │ ←── 上下文切换 ──→ │ │共享内存 │ │
│             │                   │ └─────────┘ │
└──────┬──────┘                   └──────┬──────┘
       │                                 │ 无系统调用
       ▼                                 ▼
┌─────────────┐                   ┌─────────────┐
│   内核空间   │                   │   内核空间   │
│             │                   │ ┌─────────┐ │
│  处理 I/O   │                   │ │共享环形 │ │
│             │                   │ │ 缓冲区  │ │
└─────────────┘                   │ └─────────┘ │
                                  └─────────────┘
```

### 与 epoll 的对比

| 特性 | epoll | io_uring |
|------|-------|----------|
| 模型 | 就绪通知 (Readiness) | 完成通知 (Completion) |
| 系统调用 | 每次操作需要 | 批量提交，减少调用 |
| 数据拷贝 | 可能需要多次 | 支持零拷贝 |
| 支持的操作 | 仅网络 I/O | 网络 + 磁盘 + 其他 |
| 性能 | 高 | 更高（尤其在高负载下） |

### 核心概念

```
┌─────────────────────────────────────────────────────────────┐
│                      io_uring 架构                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   用户空间                                                    │
│   ┌─────────────────────┐    ┌─────────────────────┐        │
│   │   提交队列 (SQ)      │    │   完成队列 (CQ)      │        │
│   │   Submission Queue   │    │   Completion Queue  │        │
│   │   ┌───┬───┬───┬───┐ │    │   ┌───┬───┬───┬───┐ │        │
│   │   │SQE│SQE│SQE│...│ │    │   │CQE│CQE│CQE│...│ │        │
│   │   └───┴───┴───┴───┘ │    │   └───┴───┴───┴───┘ │        │
│   └──────────┬──────────┘    └──────────▲──────────┘        │
│              │                          │                    │
├──────────────┼──────────────────────────┼────────────────────┤
│              │      共享内存映射         │                    │
│              ▼                          │                    │
│   内核空间                                                    │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                   io_uring 内核                      │   │
│   │   - 异步处理提交的操作                                │   │
│   │   - 完成后写入 CQ                                    │   │
│   │   - 支持轮询模式                                     │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘

SQE = Submission Queue Entry (提交队列条目)
CQE = Completion Queue Entry (完成队列条目)
```

## Rust io_uring 生态

### 主要库

| 库 | 描述 | 特点 |
|---|------|------|
| `io-uring` | 底层绑定 | Tokio 团队维护，安全包装 |
| `tokio-uring` | Tokio 集成 | 基于 Tokio，API 友好 |
| `monoio` | 字节跳动运行时 | 高性能，thread-per-core |
| `glommio` | 独立运行时 | 功能丰富，生产就绪 |
| `rio` | 简单接口 | 轻量级，易于使用 |

### io-uring crate（底层）

```rust
use io_uring::{opcode, types, IoUring};
use std::os::unix::io::AsRawFd;
use std::net::TcpListener;

fn main() -> std::io::Result<()> {
    // 创建 io_uring 实例
    let mut ring = IoUring::new(256)?;

    // 创建 TCP 监听器
    let listener = TcpListener::bind("127.0.0.1:8080")?;
    let fd = types::Fd(listener.as_raw_fd());

    // 准备 accept 操作
    let accept_e = opcode::Accept::new(fd, std::ptr::null_mut(), std::ptr::null_mut())
        .build()
        .user_data(0x01);  // 用于识别完成事件

    // 提交操作
    unsafe {
        ring.submission()
            .push(&accept_e)
            .expect("submission queue is full");
    }

    ring.submit_and_wait(1)?;

    // 处理完成事件
    let cqe = ring.completion().next().expect("completion queue is empty");
    let result = cqe.result();

    if result >= 0 {
        println!("Accepted connection on fd {}", result);
    } else {
        eprintln!("Accept failed with error: {}", -result);
    }

    Ok(())
}
```

### tokio-uring（高级）

```rust
use tokio_uring::fs::File;
use tokio_uring::net::TcpListener;

fn main() {
    tokio_uring::start(async {
        // 异步文件操作
        let file = File::open("data.txt").await.unwrap();
        let buf = vec![0u8; 4096];
        let (res, buf) = file.read_at(buf, 0).await;
        let n = res.unwrap();
        println!("Read {} bytes", n);

        // 异步网络操作
        let listener = TcpListener::bind("127.0.0.1:8080".parse().unwrap())
            .await
            .unwrap();

        loop {
            let (stream, addr) = listener.accept().await.unwrap();
            println!("Connection from {}", addr);

            tokio_uring::spawn(async move {
                handle_connection(stream).await;
            });
        }
    });
}

async fn handle_connection(stream: tokio_uring::net::TcpStream) {
    let buf = vec![0u8; 1024];

    loop {
        let (res, buf) = stream.read(buf).await;
        match res {
            Ok(0) => break,  // 连接关闭
            Ok(n) => {
                let (res, buf) = stream.write_all(buf.slice(..n)).await;
                if res.is_err() {
                    break;
                }
            }
            Err(_) => break,
        }
    }
}
```

### Monoio（字节跳动）

```rust
use monoio::io::{AsyncReadRent, AsyncWriteRentExt};
use monoio::net::{TcpListener, TcpStream};

#[monoio::main]
async fn main() {
    let listener = TcpListener::bind("127.0.0.1:8080").unwrap();
    println!("Server listening on 127.0.0.1:8080");

    loop {
        let (stream, addr) = listener.accept().await.unwrap();
        println!("New connection from {}", addr);

        monoio::spawn(handle_connection(stream));
    }
}

async fn handle_connection(mut stream: TcpStream) {
    let mut buf = vec![0u8; 4096];

    loop {
        // 读取数据
        let (res, b) = stream.read(buf).await;
        buf = b;

        match res {
            Ok(0) => break,
            Ok(n) => {
                // 回显数据
                let (res, b) = stream.write_all(buf.slice(..n)).await;
                buf = b.into_inner();
                if res.is_err() {
                    break;
                }
            }
            Err(_) => break,
        }
    }
}
```

### Glommio

```rust
use glommio::prelude::*;
use glommio::net::TcpListener;

fn main() {
    // 创建本地执行器，绑定到 CPU 核心
    let ex = LocalExecutorBuilder::new(Placement::Fixed(0))
        .spawn(|| async move {
            let listener = TcpListener::bind("127.0.0.1:8080").unwrap();
            println!("Listening on 127.0.0.1:8080");

            loop {
                let stream = listener.accept().await.unwrap();

                glommio::spawn_local(async move {
                    handle_connection(stream).await;
                }).detach();
            }
        })
        .unwrap();

    ex.join().unwrap();
}

async fn handle_connection(mut stream: glommio::net::TcpStream) {
    use futures_lite::io::{AsyncReadExt, AsyncWriteExt};

    let mut buf = [0u8; 1024];

    loop {
        match stream.read(&mut buf).await {
            Ok(0) => break,
            Ok(n) => {
                if stream.write_all(&buf[..n]).await.is_err() {
                    break;
                }
            }
            Err(_) => break,
        }
    }
}
```

## 所有权模型挑战

### 问题

io_uring 的异步特性与 Rust 的借用检查器存在冲突：

```rust
// 问题代码示例
async fn problematic_read(socket: &TcpStream) {
    let mut buf = [0u8; 1024];

    // 这里 buf 被借用给内核
    let future = socket.read(&mut buf);

    // 危险！buf 仍被内核使用，但我们可能访问它
    // Rust 编译器无法知道内核何时完成操作

    future.await;
}
```

### 解决方案：所有权传递

```rust
/// 安全的 io_uring 缓冲区处理
///
/// 关键原则：将缓冲区所有权传递给操作，完成后返回
pub struct OwnedBuffer {
    data: Vec<u8>,
}

impl OwnedBuffer {
    pub fn new(size: usize) -> Self {
        Self {
            data: vec![0; size],
        }
    }

    /// 消费 self，返回底层数据指针和长度
    /// 调用者负责在操作完成后重建 OwnedBuffer
    pub fn into_raw_parts(self) -> (*mut u8, usize) {
        let mut data = std::mem::ManuallyDrop::new(self.data);
        (data.as_mut_ptr(), data.len())
    }

    /// 从原始部分重建
    /// # Safety
    /// 指针必须来自之前的 into_raw_parts 调用
    pub unsafe fn from_raw_parts(ptr: *mut u8, len: usize) -> Self {
        Self {
            data: Vec::from_raw_parts(ptr, len, len),
        }
    }
}

/// 安全的读取操作
pub async fn safe_read(socket: &Socket, buf: OwnedBuffer) -> (io::Result<usize>, OwnedBuffer) {
    // buf 的所有权被传递到操作中
    let (ptr, len) = buf.into_raw_parts();

    // 提交 io_uring 读取操作
    let result = socket.submit_read(ptr, len).await;

    // 操作完成，重建缓冲区
    let buf = unsafe { OwnedBuffer::from_raw_parts(ptr, len) };

    (result, buf)
}

// 使用示例
async fn example() {
    let socket = Socket::new();
    let buf = OwnedBuffer::new(4096);

    // 注意：buf 被移动，完成后返回
    let (result, buf) = safe_read(&socket, buf).await;

    match result {
        Ok(n) => println!("Read {} bytes", n),
        Err(e) => eprintln!("Error: {}", e),
    }

    // buf 可以继续使用
}
```

## 高性能代理服务器实现

### 基于 io_uring 的 Echo Server

```rust
use io_uring::{opcode, types, IoUring, SubmissionQueue, CompletionQueue};
use std::collections::HashMap;
use std::net::TcpListener;
use std::os::unix::io::{AsRawFd, RawFd};

const ACCEPT: u64 = 0;
const READ: u64 = 1;
const WRITE: u64 = 2;

struct Connection {
    fd: RawFd,
    buf: Vec<u8>,
    buf_len: usize,
}

fn main() -> std::io::Result<()> {
    let mut ring = IoUring::new(256)?;
    let listener = TcpListener::bind("127.0.0.1:8080")?;
    listener.set_nonblocking(true)?;

    let server_fd = listener.as_raw_fd();
    let mut connections: HashMap<RawFd, Connection> = HashMap::new();
    let mut next_id: u64 = 100;

    // 提交初始 accept
    submit_accept(&mut ring, server_fd);

    loop {
        ring.submit_and_wait(1)?;

        // 处理完成事件
        while let Some(cqe) = ring.completion().next() {
            let user_data = cqe.user_data();
            let result = cqe.result();

            match user_data & 0xFF {
                ACCEPT => {
                    if result >= 0 {
                        let client_fd = result;
                        println!("Accepted connection: fd={}", client_fd);

                        // 初始化连接状态
                        connections.insert(client_fd, Connection {
                            fd: client_fd,
                            buf: vec![0u8; 4096],
                            buf_len: 0,
                        });

                        // 提交读取
                        submit_read(&mut ring, client_fd, &mut connections);
                    }

                    // 继续接受连接
                    submit_accept(&mut ring, server_fd);
                }

                READ => {
                    let client_fd = (user_data >> 8) as RawFd;

                    if result <= 0 {
                        // 连接关闭或错误
                        close_connection(&mut connections, client_fd);
                    } else {
                        let n = result as usize;
                        if let Some(conn) = connections.get_mut(&client_fd) {
                            conn.buf_len = n;
                            // 提交写入（回显）
                            submit_write(&mut ring, client_fd, &connections);
                        }
                    }
                }

                WRITE => {
                    let client_fd = (user_data >> 8) as RawFd;

                    if result <= 0 {
                        close_connection(&mut connections, client_fd);
                    } else {
                        // 继续读取
                        submit_read(&mut ring, client_fd, &mut connections);
                    }
                }

                _ => {}
            }
        }
    }
}

fn submit_accept(ring: &mut IoUring, server_fd: RawFd) {
    let accept = opcode::Accept::new(
        types::Fd(server_fd),
        std::ptr::null_mut(),
        std::ptr::null_mut(),
    )
    .build()
    .user_data(ACCEPT);

    unsafe {
        ring.submission().push(&accept).ok();
    }
}

fn submit_read(ring: &mut IoUring, client_fd: RawFd, connections: &mut HashMap<RawFd, Connection>) {
    if let Some(conn) = connections.get_mut(&client_fd) {
        let read = opcode::Recv::new(
            types::Fd(client_fd),
            conn.buf.as_mut_ptr(),
            conn.buf.len() as u32,
        )
        .build()
        .user_data(READ | ((client_fd as u64) << 8));

        unsafe {
            ring.submission().push(&read).ok();
        }
    }
}

fn submit_write(ring: &mut IoUring, client_fd: RawFd, connections: &HashMap<RawFd, Connection>) {
    if let Some(conn) = connections.get(&client_fd) {
        let write = opcode::Send::new(
            types::Fd(client_fd),
            conn.buf.as_ptr(),
            conn.buf_len as u32,
        )
        .build()
        .user_data(WRITE | ((client_fd as u64) << 8));

        unsafe {
            ring.submission().push(&write).ok();
        }
    }
}

fn close_connection(connections: &mut HashMap<RawFd, Connection>, fd: RawFd) {
    connections.remove(&fd);
    unsafe { libc::close(fd); }
    println!("Connection closed: fd={}", fd);
}
```

### 高性能 HTTP 代理

```rust
use monoio::io::{AsyncReadRent, AsyncWriteRentExt, Splitable};
use monoio::net::{TcpListener, TcpStream};

#[monoio::main(threads = 4)]
async fn main() {
    let listener = TcpListener::bind("0.0.0.0:8080").unwrap();
    println!("Proxy listening on :8080");

    loop {
        let (client, addr) = listener.accept().await.unwrap();
        println!("Client connected: {}", addr);

        monoio::spawn(handle_proxy(client));
    }
}

async fn handle_proxy(client: TcpStream) {
    // 读取 HTTP 请求头获取目标地址
    let mut buf = vec![0u8; 8192];
    let (res, b) = client.read(buf).await;
    buf = b;

    let n = match res {
        Ok(n) if n > 0 => n,
        _ => return,
    };

    // 解析 Host 头
    let request = String::from_utf8_lossy(&buf[..n]);
    let target = match parse_host(&request) {
        Some(host) => host,
        None => return,
    };

    // 连接到目标服务器
    let upstream = match TcpStream::connect(target).await {
        Ok(s) => s,
        Err(e) => {
            eprintln!("Failed to connect to upstream: {}", e);
            return;
        }
    };

    // 转发初始请求
    let (res, _) = upstream.write_all(buf.slice(..n)).await;
    if res.is_err() {
        return;
    }

    // 双向代理
    let (client_read, client_write) = client.into_split();
    let (upstream_read, upstream_write) = upstream.into_split();

    let c2u = copy_data(client_read, upstream_write);
    let u2c = copy_data(upstream_read, client_write);

    // 并行运行两个方向
    let _ = monoio::join!(c2u, u2c);
}

async fn copy_data<R, W>(mut reader: R, mut writer: W)
where
    R: AsyncReadRent,
    W: AsyncWriteRentExt,
{
    let mut buf = vec![0u8; 32768];

    loop {
        let (res, b) = reader.read(buf).await;
        buf = b;

        match res {
            Ok(0) => break,
            Ok(n) => {
                let (res, b) = writer.write_all(buf.slice(..n)).await;
                buf = b.into_inner();
                if res.is_err() {
                    break;
                }
            }
            Err(_) => break,
        }
    }
}

fn parse_host(request: &str) -> Option<String> {
    for line in request.lines() {
        if line.to_lowercase().starts_with("host:") {
            let host = line[5..].trim();
            if host.contains(':') {
                return Some(host.to_string());
            } else {
                return Some(format!("{}:80", host));
            }
        }
    }
    None
}
```

## Thread-per-Core 架构

### 概念

```
传统多线程模型                    Thread-per-Core 模型
┌─────────────────────┐          ┌─────────────────────┐
│   共享状态 (锁竞争)  │          │   CPU 0   │   CPU 1  │
│  ┌───┬───┬───┬───┐  │          │ ┌───────┐ │ ┌───────┐│
│  │T1 │T2 │T3 │T4 │  │          │ │Thread │ │ │Thread ││
│  └───┴───┴───┴───┘  │          │ │ + 状态│ │ │ + 状态││
│         ↕           │          │ └───────┘ │ └───────┘│
│    全局任务队列      │          │  独立队列  │  独立队列 │
└─────────────────────┘          └─────────────────────┘
```

### Glommio Thread-per-Core 示例

```rust
use glommio::prelude::*;
use glommio::net::TcpListener;
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

fn main() {
    let num_cpus = num_cpus::get();
    let total_connections = Arc::new(AtomicUsize::new(0));

    let mut handles = Vec::new();

    // 每个 CPU 核心一个执行器
    for cpu in 0..num_cpus {
        let connections = total_connections.clone();

        let handle = std::thread::spawn(move || {
            let ex = LocalExecutorBuilder::new(Placement::Fixed(cpu))
                .spawn(move || async move {
                    // 每个核心监听相同端口（SO_REUSEPORT）
                    let listener = TcpListener::bind("0.0.0.0:8080").unwrap();

                    println!("CPU {} listening", cpu);

                    loop {
                        let stream = listener.accept().await.unwrap();
                        let conn_id = connections.fetch_add(1, Ordering::Relaxed);

                        glommio::spawn_local(async move {
                            handle_connection(stream, cpu, conn_id).await;
                        }).detach();
                    }
                })
                .unwrap();

            ex.join().unwrap();
        });

        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap();
    }
}

async fn handle_connection(
    mut stream: glommio::net::TcpStream,
    cpu: usize,
    conn_id: usize,
) {
    use futures_lite::io::{AsyncReadExt, AsyncWriteExt};

    println!("Connection {} on CPU {}", conn_id, cpu);

    let mut buf = [0u8; 4096];

    loop {
        match stream.read(&mut buf).await {
            Ok(0) => break,
            Ok(n) => {
                if stream.write_all(&buf[..n]).await.is_err() {
                    break;
                }
            }
            Err(_) => break,
        }
    }

    println!("Connection {} closed", conn_id);
}
```

## 性能优化技巧

### 1. 批量提交

```rust
/// 批量提交操作以减少系统调用
pub struct BatchSubmitter {
    ring: IoUring,
    pending: usize,
    batch_size: usize,
}

impl BatchSubmitter {
    pub fn new(ring_size: u32, batch_size: usize) -> Self {
        Self {
            ring: IoUring::new(ring_size).unwrap(),
            pending: 0,
            batch_size,
        }
    }

    /// 添加操作到队列
    pub fn submit(&mut self, entry: io_uring::squeue::Entry) {
        unsafe {
            self.ring.submission().push(&entry).ok();
        }
        self.pending += 1;

        // 达到批量大小时提交
        if self.pending >= self.batch_size {
            self.flush();
        }
    }

    /// 强制提交所有待处理操作
    pub fn flush(&mut self) {
        if self.pending > 0 {
            self.ring.submit().ok();
            self.pending = 0;
        }
    }
}
```

### 2. 注册缓冲区

```rust
use io_uring::{IoUring, opcode, types};

/// 预注册缓冲区以减少内核开销
pub struct RegisteredBuffers {
    ring: IoUring,
    buffers: Vec<Vec<u8>>,
}

impl RegisteredBuffers {
    pub fn new(ring_size: u32, num_buffers: usize, buffer_size: usize) -> Self {
        let mut ring = IoUring::new(ring_size).unwrap();

        // 分配缓冲区
        let buffers: Vec<Vec<u8>> = (0..num_buffers)
            .map(|_| vec![0u8; buffer_size])
            .collect();

        // 构建 iovec 数组
        let iovecs: Vec<libc::iovec> = buffers.iter()
            .map(|buf| libc::iovec {
                iov_base: buf.as_ptr() as *mut _,
                iov_len: buf.len(),
            })
            .collect();

        // 注册缓冲区
        ring.submitter().register_buffers(&iovecs).unwrap();

        Self { ring, buffers }
    }

    /// 使用预注册缓冲区的读取操作
    pub fn submit_read_fixed(&mut self, fd: i32, buffer_index: u16) {
        let read = opcode::ReadFixed::new(
            types::Fd(fd),
            self.buffers[buffer_index as usize].as_mut_ptr(),
            self.buffers[buffer_index as usize].len() as u32,
            buffer_index,
        )
        .build()
        .user_data(buffer_index as u64);

        unsafe {
            self.ring.submission().push(&read).ok();
        }
    }
}
```

### 3. 注册文件描述符

```rust
/// 注册文件描述符以减少内核查找开销
pub fn register_fds(ring: &IoUring, fds: &[RawFd]) -> io::Result<()> {
    ring.submitter().register_files(fds)?;
    Ok(())
}

/// 使用注册的 fd 进行操作
pub fn submit_with_fixed_fd(ring: &mut IoUring, fd_index: u32) {
    let read = opcode::Read::new(
        types::Fixed(fd_index),  // 使用索引而非原始 fd
        buf.as_mut_ptr(),
        buf.len() as u32,
    )
    .build();

    unsafe {
        ring.submission().push(&read).ok();
    }
}
```

## 内核版本要求

| 功能 | 最低内核版本 |
|------|-------------|
| 基本 io_uring | 5.1 |
| 网络操作 | 5.3 |
| 缓冲区注册 | 5.4 |
| 文件描述符注册 | 5.5 |
| IOSQE_ASYNC | 5.6 |
| 多 ring | 5.11 |
| 推荐生产使用 | 5.11+ |

## 注意事项

### 1. 安全性考虑

```rust
// io_uring 操作本质上是 unsafe 的
// 必须确保：
// 1. 缓冲区在操作完成前保持有效
// 2. 文件描述符在操作期间保持打开
// 3. 正确处理操作失败

/// 安全包装器示例
pub struct SafeIoUring {
    ring: IoUring,
    // 跟踪活跃操作
    active_ops: HashMap<u64, ActiveOperation>,
}

struct ActiveOperation {
    buffer: Option<Vec<u8>>,
    fd: RawFd,
}

impl SafeIoUring {
    /// 确保资源在操作期间保持活跃
    pub fn submit_read(&mut self, fd: RawFd, buf: Vec<u8>, user_data: u64) {
        let op = ActiveOperation {
            buffer: Some(buf),
            fd,
        };
        self.active_ops.insert(user_data, op);

        // 提交操作...
    }

    /// 完成时释放资源
    pub fn complete(&mut self, user_data: u64) -> Option<Vec<u8>> {
        self.active_ops.remove(&user_data)
            .and_then(|op| op.buffer)
    }
}
```

### 2. 平台限制

```rust
/// 检查 io_uring 可用性
pub fn check_io_uring_support() -> bool {
    #[cfg(target_os = "linux")]
    {
        // 检查内核版本
        let uname = nix::sys::utsname::uname().unwrap();
        let release = uname.release().to_string_lossy();

        if let Some(version) = parse_kernel_version(&release) {
            return version >= (5, 1, 0);
        }
    }

    false
}

/// 回退到 epoll
pub async fn create_runtime() -> Box<dyn Runtime> {
    if check_io_uring_support() {
        Box::new(IoUringRuntime::new())
    } else {
        Box::new(EpollRuntime::new())
    }
}
```

## 参考资源

### 官方资源
- [io-uring crate](https://github.com/tokio-rs/io-uring)
- [tokio-uring](https://github.com/tokio-rs/tokio-uring)
- [Monoio (ByteDance)](https://github.com/bytedance/monoio)
- [Glommio](https://docs.rs/glommio)

### 技术文章
- [io_uring 网络扫描器实战 (Synacktiv)](https://www.synacktiv.com/en/publications/building-a-iouring-based-network-scanner-in-rust)
- [tokio-uring 探索 (developerlife.com)](https://developerlife.com/2024/05/25/tokio-uring-exploration-rust/)
- [Notes on io-uring (without.boats)](https://without.boats/blog/io-uring/)

### 内核文档
- [Linux io_uring](https://kernel.dk/io_uring.pdf)
