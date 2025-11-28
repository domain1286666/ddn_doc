# Rust 连接池库

本文档介绍 Rust 生态系统中两个主要的异步连接池库：bb8 和 deadpool。

## bb8 连接池

bb8 是一个基于 Tokio 的全功能异步连接池，灵感来自 r2d2。

### 核心特性

| 特性 | 描述 |
|------|------|
| 全异步 | 基于 Tokio 运行时 |
| 健康检查 | 自动连接健康验证 |
| 连接生命周期 | 最大生命周期和空闲超时 |
| 可配置 | 最小/最大连接数、超时等 |

### 基础使用

```rust
use bb8::{Pool, ManageConnection};
use async_trait::async_trait;

// 定义连接管理器
struct MyConnectionManager;

#[async_trait]
impl ManageConnection for MyConnectionManager {
    type Connection = MyConnection;
    type Error = MyError;

    async fn connect(&self) -> Result<Self::Connection, Self::Error> {
        // 创建新连接
        MyConnection::new().await
    }

    async fn is_valid(&self, conn: &mut Self::Connection) -> Result<(), Self::Error> {
        // 验证连接是否有效
        conn.ping().await
    }

    fn has_broken(&self, conn: &mut Self::Connection) -> bool {
        // 检查连接是否已断开
        conn.is_broken()
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let manager = MyConnectionManager;
    let pool = Pool::builder()
        .max_size(15)
        .build(manager)
        .await?;

    // 获取连接
    let conn = pool.get().await?;
    // 使用连接...

    Ok(())
}
```

### Pool 配置

```rust
use bb8::Pool;
use std::time::Duration;

let pool = Pool::builder()
    // 最大连接数
    .max_size(15)
    // 最小空闲连接数
    .min_idle(Some(5))
    // 获取连接超时
    .connection_timeout(Duration::from_secs(30))
    // 连接最大生命周期
    .max_lifetime(Some(Duration::from_secs(1800)))
    // 空闲超时
    .idle_timeout(Some(Duration::from_secs(600)))
    // 是否在启动时测试连接
    .test_on_check_out(true)
    // 错误处理器
    .error_sink(Box::new(MyErrorSink))
    .build(manager)
    .await?;
```

### 连接状态

```rust
let state = pool.state();
println!("连接数: {}", state.connections);
println!("空闲连接: {}", state.idle_connections);
```

### 常用适配器

| 库 | 适配器 |
|----|--------|
| PostgreSQL (tokio-postgres) | bb8-postgres |
| Redis | bb8-redis |
| Diesel | bb8-diesel |
| Lapin (RabbitMQ) | bb8-lapin |
| Tiberius (MSSQL) | bb8-tiberius |

### PostgreSQL 示例

```rust
use bb8::Pool;
use bb8_postgres::PostgresConnectionManager;
use tokio_postgres::NoTls;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let manager = PostgresConnectionManager::new_from_stringlike(
        "host=localhost user=postgres",
        NoTls,
    )?;

    let pool = Pool::builder()
        .max_size(15)
        .build(manager)
        .await?;

    let conn = pool.get().await?;
    let rows = conn.query("SELECT 1", &[]).await?;

    Ok(())
}
```

---

## deadpool 连接池

deadpool 是一个简单的异步连接池，支持运行时无关设计。

### 核心特性

| 特性 | 描述 |
|------|------|
| 运行时无关 | 支持 Tokio 和 async-std |
| 简单 API | 最小化 trait 实现 |
| 托管模式 | 自动连接生命周期管理 |
| 非托管模式 | 手动控制连接 |

### Manager Trait

```rust
use deadpool::managed::{Manager, RecycleResult, RecycleError};
use async_trait::async_trait;

struct MyManager {
    config: Config,
}

#[async_trait]
impl Manager for MyManager {
    type Type = MyConnection;
    type Error = MyError;

    async fn create(&self) -> Result<Self::Type, Self::Error> {
        // 创建新连接
        MyConnection::new(&self.config).await
    }

    async fn recycle(
        &self,
        conn: &mut Self::Type,
        _: &Metrics,
    ) -> RecycleResult<Self::Error> {
        // 回收连接时验证
        conn.ping().await.map_err(RecycleError::Backend)
    }
}
```

### 基础使用

```rust
use deadpool::managed::Pool;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let manager = MyManager { config: Config::default() };

    let pool = Pool::builder(manager)
        .max_size(16)
        .build()?;

    // 获取连接
    let conn = pool.get().await?;
    // 使用连接...

    Ok(())
}
```

### Pool 配置

```rust
use deadpool::managed::{Pool, PoolConfig, Timeouts};
use std::time::Duration;

let config = PoolConfig {
    max_size: 16,
    timeouts: Timeouts {
        wait: Some(Duration::from_secs(30)),
        create: Some(Duration::from_secs(5)),
        recycle: Some(Duration::from_secs(5)),
    },
    queue_mode: QueueMode::Fifo,  // 或 Lifo
};

let pool = Pool::builder(manager)
    .config(config)
    .build()?;
```

### 运行时配置

```rust
use deadpool::managed::Pool;
use deadpool::Runtime;

// Tokio 运行时
let pool = Pool::builder(manager)
    .runtime(Runtime::Tokio1)
    .build()?;

// async-std 运行时
let pool = Pool::builder(manager)
    .runtime(Runtime::AsyncStd1)
    .build()?;
```

### 连接状态

```rust
let status = pool.status();
println!("最大容量: {}", status.max_size);
println!("当前大小: {}", status.size);
println!("可用连接: {}", status.available);
println!("等待数: {}", status.waiting);
```

### 钩子 (Hooks)

```rust
use deadpool::managed::{Pool, Hook, HookError};

let pool = Pool::builder(manager)
    .post_create(Hook::async_fn(|conn, _metrics| {
        Box::pin(async move {
            // 连接创建后的初始化
            conn.execute("SET timezone = 'UTC'").await
                .map_err(HookError::Backend)?;
            Ok(())
        })
    }))
    .pre_recycle(Hook::async_fn(|conn, _metrics| {
        Box::pin(async move {
            // 回收前的清理
            conn.execute("DISCARD ALL").await
                .map_err(HookError::Backend)?;
            Ok(())
        })
    }))
    .build()?;
```

### 非托管连接池

```rust
use deadpool::unmanaged::Pool;

// 创建非托管连接池
let pool: Pool<MyConnection> = Pool::new(16);

// 添加连接
pool.add(MyConnection::new().await?).await?;

// 获取连接
let conn = pool.get().await?;

// 移除连接
pool.remove(conn).await;
```

### 常用适配器

| 库 | 适配器 |
|----|--------|
| PostgreSQL | deadpool-postgres |
| Redis | deadpool-redis |
| Diesel | deadpool-diesel |
| Lapin (RabbitMQ) | deadpool-lapin |
| SQLite | deadpool-sqlite |
| Tiberius (MSSQL) | deadpool-tiberius |

### PostgreSQL 示例

```rust
use deadpool_postgres::{Config, Runtime, ManagerConfig, RecyclingMethod};
use tokio_postgres::NoTls;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut cfg = Config::new();
    cfg.host = Some("localhost".to_string());
    cfg.dbname = Some("mydb".to_string());
    cfg.user = Some("postgres".to_string());
    cfg.manager = Some(ManagerConfig {
        recycling_method: RecyclingMethod::Fast,
    });

    let pool = cfg.create_pool(Some(Runtime::Tokio1), NoTls)?;

    let client = pool.get().await?;
    let rows = client.query("SELECT 1", &[]).await?;

    Ok(())
}
```

### Redis 示例

```rust
use deadpool_redis::{Config, Runtime};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let cfg = Config::from_url("redis://localhost");
    let pool = cfg.create_pool(Some(Runtime::Tokio1))?;

    let mut conn = pool.get().await?;
    let value: String = redis::cmd("GET")
        .arg("my_key")
        .query_async(&mut conn)
        .await?;

    Ok(())
}
```

---

## 对比

| 特性 | bb8 | deadpool |
|------|-----|----------|
| 运行时 | Tokio | Tokio / async-std |
| API 复杂度 | 中等 | 简单 |
| 健康检查 | 内置 | 通过 recycle 实现 |
| 钩子系统 | 有限 | 丰富 |
| 非托管模式 | 否 | 是 |
| 成熟度 | 更成熟 | 较新 |

## 选择建议

**选择 bb8**:
- 只使用 Tokio 运行时
- 需要成熟稳定的解决方案
- 需要详细的健康检查控制

**选择 deadpool**:
- 需要运行时无关
- 需要更简单的 API
- 需要丰富的钩子系统
- 需要非托管连接池

---

## 健康检查最佳实践

### 主动健康检查

```rust
// bb8 方式
async fn is_valid(&self, conn: &mut Connection) -> Result<(), Error> {
    conn.execute("SELECT 1", &[]).await?;
    Ok(())
}

// deadpool 方式
async fn recycle(&self, conn: &mut Connection, _: &Metrics) -> RecycleResult<Error> {
    conn.execute("SELECT 1", &[]).await
        .map_err(RecycleError::Backend)?;
    Ok(())
}
```

### 被动健康检查

```rust
// 检测连接是否已断开
fn has_broken(&self, conn: &mut Connection) -> bool {
    conn.is_closed() || conn.last_error().is_some()
}
```

### 连接预热

```rust
// 启动时预创建连接
async fn warm_pool<M: Manager>(pool: &Pool<M>, count: usize) {
    let mut handles = Vec::new();
    for _ in 0..count {
        let pool = pool.clone();
        handles.push(tokio::spawn(async move {
            let _ = pool.get().await;
        }));
    }
    for handle in handles {
        let _ = handle.await;
    }
}
```

---

## Cargo 配置

```toml
[dependencies]
# bb8
bb8 = "0.8"
bb8-postgres = "0.8"  # PostgreSQL 适配器
bb8-redis = "0.14"    # Redis 适配器

# deadpool
deadpool = "0.10"
deadpool-postgres = "0.12"  # PostgreSQL 适配器
deadpool-redis = "0.14"     # Redis 适配器

# 通用依赖
tokio = { version = "1", features = ["full"] }
async-trait = "0.1"
```

---

**来源**:
- https://docs.rs/bb8
- https://docs.rs/deadpool
- https://github.com/djc/bb8
- https://github.com/bikeshedder/deadpool
