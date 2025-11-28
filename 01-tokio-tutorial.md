# Tokio Async Runtime 完整教程

## 官方资源链接
- 官方网站: https://tokio.rs/
- 教程: https://tokio.rs/tokio/tutorial
- API文档: https://docs.rs/tokio
- GitHub: https://github.com/tokio-rs/tokio

---

## 1. Tokio 概述

Tokio 是一个 Rust 异步运行时，为网络应用程序提供构建块。它的灵活性使其可以针对各种系统，从具有数十个核心的大型服务器到小型嵌入式设备。

### 主要组件

在高层次上，Tokio 提供了几个主要组件：
- **多线程运行时**: 用于执行异步代码
- **异步标准库**: 标准库的异步版本
- **庞大的生态系统**: 大量的支持库

### 核心特性

**性能优势**:
- 基于 Rust 构建，Tokio 实现了卓越的速度
- async/await 特性允许通过处理多个并发连接来扩展，而不是提高单个连接的速度

**可靠性**:
- 利用 Rust 消除了约 70% 由内存不安全引起的高严重性安全漏洞
- 优先考虑可预测的行为和一致的延迟

**易用性**:
- Rust 的 async/await 语法大大降低了异步编程的复杂性
- Tokio 遵循标准库的命名约定，便于代码迁移

**可定制性**:
- 存在多种运行时变体——从工作窃取多线程到轻量级单线程实现
- 提供广泛的调优选项

---

## 2. 运行时类型

Tokio 提供多种运行时变体：

### 多线程运行时 (multi-thread)
- 工作窃取调度器
- 适合大多数应用程序
- 默认推荐选择

### 单线程运行时 (current-thread)
- 提供单线程 future 执行器
- 所有任务在当前线程上创建和执行
- 适用于特定的小众用例

```rust
// 多线程运行时
#[tokio::main]
async fn main() {
    // 代码在这里
}

// 单线程运行时
#[tokio::main(flavor = "current_thread")]
async fn main() {
    // 代码在这里
}
```

---

## 3. Hello Tokio 入门

### 项目设置

创建新项目：
```bash
cargo new my-redis
cd my-redis
```

在 Cargo.toml 中添加依赖：
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
mini-redis = "0.4"
```

### 完整代码示例

```rust
use mini_redis::{client, Result};

#[tokio::main]
async fn main() -> Result<()> {
    // 连接到 mini-redis 服务器
    let mut client = client::connect("127.0.0.1:6379").await?;

    // 设置键值
    client.set("hello", "world".into()).await?;

    // 获取键值
    let result = client.get("hello").await?;

    println!("got value from the server; result={:?}", result);

    Ok(())
}
```

### 运行应用程序

在一个终端启动 Mini-Redis 服务器：
```bash
mini-redis-server
```

在另一个终端运行应用程序：
```bash
cargo run
```

预期输出: `got value from the server; result=Some(b"world")`

---

## 4. 核心概念

### 异步编程
"无法立即完成的操作会被挂起到后台"，而线程继续处理其他任务。

### async/await
Rust 在编译时将 `async fn` 定义转换为异步例程。`.await` 操作符暂停执行，直到操作完成。

### #[tokio::main] 宏
此注解将异步主函数转换为同步入口点，初始化 Tokio 运行时并执行异步代码。

### Cargo Features
"full" 特性启用所有 Tokio 功能；应用程序可以选择特定功能以优化编译时间和占用空间。

---

## 5. Async 深入理解

### Futures 核心

Futures 构成 Rust 异步模型的基础。与其他语言不同，"Rust future 不代表在后台进行的计算，而是计算本身"。所有者必须通过调用 `Future::poll` 来推进它。

`Future` trait 需要：
- 一个关联的 `Output` 类型（结果）
- 一个返回 `Poll::Ready(output)` 或 `Poll::Pending` 的 `poll` 方法

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

### 异步函数如何工作

当你调用一个异步函数时，它返回一个 future——一个实现 `Future` trait 的匿名类型。编译器将异步代码转换为状态机。

### 执行器和轮询

Futures 不会自己运行。**执行器**反复调用 `poll()` 来驱动它们前进。Tokio 提供了这个执行器——当你用 `#[tokio::main]` 注解 main 或使用 `tokio::spawn` 时，你正在向 Tokio 的执行器提交 futures。

### Wakers: 缺失的环节

**Wakers** 解决了持续轮询待处理 futures 浪费 CPU 周期的问题。当 future 无法继续时，它通过 `poll()` 中的 `Context` 参数接收一个 `Waker`。future 记录这个 waker，当资源准备好时，它调用 `waker.wake()` 通知执行器——只有在那时才恢复轮询。

关键模式："当 future 返回 `Poll::Pending` 时，它**必须**确保 waker 在某个时刻被信号通知。忘记这样做会导致任务无限期挂起。"

---

## 6. API 模块结构

| 模块 | 用途 |
|------|------|
| `tokio::task` | 绿色线程生成和管理 |
| `tokio::sync` | 互斥锁、通道（oneshot、mpsc、watch、broadcast）、屏障 |
| `tokio::time` | 超时、睡眠函数、间隔 |
| `tokio::net` | TCP、UDP、Unix 域套接字绑定 |
| `tokio::fs` | 异步文件操作 |
| `tokio::io` | AsyncRead、AsyncWrite、AsyncBufRead traits |
| `tokio::process` | 子进程生成 |
| `tokio::signal` | 操作系统信号处理 |
| `tokio::runtime` | 运行时配置和管理 |

### 关键宏

- `#[tokio::main]` - 可执行入口点的属性
- `#[tokio::test]` - 异步测试函数的属性
- `tokio::select!` - 并发分支执行（第一个完成）
- `tokio::join!` - 并发分支执行（全部完成）

---

## 7. 何时不适合使用 Tokio

- **CPU 密集型并行化**: 使用 Rayon 代替
- **批量文件读取**: 操作系统缺乏异步文件 API；标准线程池足够
- **单个 Web 请求**: 当不需要并发时，阻塞 API 提供更简单的解决方案

---

## 8. 生态系统

Tokio 生态系统包括：
- **hyper**: 快速的 HTTP/1.1 和 HTTP/2 实现
- **tonic**: gRPC over HTTP/2 实现
- **warp**: 可组合的 Web 服务器框架
- **tower**: 用于构建网络客户端和服务器的模块化组件
- **tracing**: 应用程序级跟踪和异步感知诊断框架

---

## 9. 支持资源

社区支持可通过 Discord 和 GitHub Discussions 获取，适合各种技能水平的开发者。
