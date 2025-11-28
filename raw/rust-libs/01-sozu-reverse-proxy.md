# Sōzu HTTP 反向代理

Sōzu 是一个使用 Rust 构建的轻量级、高性能反向代理服务器，支持运行时配置更新和零停机升级。

## 概述

### 核心特性

| 特性 | 描述 |
|------|------|
| 热配置 | 通过安全的 Unix socket 接收运行时配置变更，无需重载 |
| 零停机升级 | 在处理请求时进行自我升级 |
| TLS 终止 | 作为 TLS 端点，后端服务器无需处理加密 |
| 网络保护 | 作为中间层保护后端基础设施 |
| 内存安全 | Rust 的内存安全保证 + worker 进程沙箱化 |

### 性能优化依赖

| 组件 | 功能 |
|------|------|
| Kawa | 零拷贝 HTTP 解析 |
| Rustls | 高效 TLS 加密 |

## 架构

### 项目结构

```
sozu/
├── lib/          # sozu-lib - 事件循环、解析器、协议处理
├── bin/          # sozu 可执行文件 - 动态配置支持
└── command/      # sozu-command-lib - 代理交互结构定义
```

### 工作模式

```
                    ┌─────────────────────────────────┐
                    │         主进程 (Main)           │
                    │  - 配置管理                     │
                    │  - Worker 进程管理              │
                    │  - Unix Socket 监听             │
                    └──────────────┬──────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
              ▼                    ▼                    ▼
    ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
    │   Worker 1      │  │   Worker 2      │  │   Worker N      │
    │  - 独立事件循环  │  │  - 独立事件循环  │  │  - 独立事件循环  │
    │  - SO_REUSEPORT │  │  - SO_REUSEPORT │  │  - SO_REUSEPORT │
    │  - 沙箱隔离     │  │  - 沙箱隔离     │  │  - 沙箱隔离     │
    └─────────────────┘  └─────────────────┘  └─────────────────┘
```

### Share Nothing 架构

每个 worker 线程独立运行：
- 独立的 epoll 事件循环
- 使用 SO_REUSEPORT 监听相同地址
- 无同步开销

## 安装

### 从源码编译

```bash
git clone https://github.com/sozu-proxy/sozu.git
cd sozu
cargo build --release

# 可执行文件位置
./target/release/sozu
```

### 使用 Cargo

```bash
cargo install sozu
```

### Docker

```bash
docker pull clevercloud/sozu
```

## 配置

### 基础配置文件 (config.toml)

```toml
# 全局配置
saved_state = "/var/lib/sozu/state.json"
log_level = "info"
log_target = "stdout"

# 命令 socket
command_socket = "/var/run/sozu/sozu.sock"

# 工作进程配置
worker_count = 2
worker_automatic_restart = true

# 缓冲区大小
max_connections = 10000
max_buffers = 1000
buffer_size = 16384

# 前端监听器
[[listeners]]
address = "0.0.0.0:80"
protocol = "http"

[[listeners]]
address = "0.0.0.0:443"
protocol = "https"
tls_versions = ["TLSv1.2", "TLSv1.3"]
cipher_list = [
    "TLS_AES_256_GCM_SHA384",
    "TLS_AES_128_GCM_SHA256",
    "TLS_CHACHA20_POLY1305_SHA256"
]

# 集群定义
[[clusters]]
id = "my-cluster"
protocol = "http"

# 前端路由
[[clusters.frontends]]
address = "0.0.0.0:80"
hostname = "example.com"

# 后端服务器
[[clusters.backends]]
address = "127.0.0.1:8080"
backend_id = "backend-1"

[[clusters.backends]]
address = "127.0.0.1:8081"
backend_id = "backend-2"
```

### TLS 配置

```toml
[[clusters]]
id = "secure-cluster"
protocol = "https"

[[clusters.frontends]]
address = "0.0.0.0:443"
hostname = "secure.example.com"
certificate = "/path/to/cert.pem"
key = "/path/to/key.pem"
certificate_chain = "/path/to/chain.pem"
```

## 运行时管理

### 启动

```bash
# 前台运行
sozu start -c /etc/sozu/config.toml

# 后台运行
sozu start -c /etc/sozu/config.toml --daemon
```

### 命令行操作

```bash
# 查看状态
sozu status -c /etc/sozu/config.toml

# 添加后端
sozu backend add \
    --id my-cluster \
    --backend-id new-backend \
    --address 127.0.0.1:8082 \
    -c /etc/sozu/config.toml

# 移除后端
sozu backend remove \
    --id my-cluster \
    --backend-id old-backend \
    -c /etc/sozu/config.toml

# 重新加载配置
sozu reload -c /etc/sozu/config.toml

# 优雅关闭
sozu shutdown -c /etc/sozu/config.toml
```

### 升级

```bash
# 零停机升级
sozu upgrade -c /etc/sozu/config.toml
```

## 负载均衡

### 支持的算法

| 算法 | 描述 |
|------|------|
| Round Robin | 轮询（默认） |
| Random | 随机选择 |
| Least Loaded | 最少负载 |
| Power of Two | 两次随机取最优 |

### 配置示例

```toml
[[clusters]]
id = "lb-cluster"
load_balancing = "round_robin"  # 或 "random", "least_loaded", "power_of_two"
```

## 健康检查

```toml
[[clusters]]
id = "health-cluster"

# 健康检查配置
health_check_interval = 3  # 秒
health_check_timeout = 1   # 秒

[[clusters.backends]]
address = "127.0.0.1:8080"
backend_id = "backend-1"
```

## 监控和日志

### 日志配置

```toml
# 日志级别: error, warn, info, debug, trace
log_level = "info"

# 日志目标
log_target = "stdout"     # 或 "file:/path/to/log"
                          # 或 "tcp://host:port"
                          # 或 "udp://host:port"
```

### Metrics

Sōzu 支持通过 statsd 协议导出指标：

```toml
[metrics]
address = "127.0.0.1:8125"
prefix = "sozu"
```

### 可用指标

| 指标 | 描述 |
|------|------|
| connections | 活跃连接数 |
| requests | 请求计数 |
| backend_response_time | 后端响应时间 |
| bytes_in/bytes_out | 流量统计 |

## API 控制

### Unix Socket 通信

Sōzu 通过 Unix socket 接收配置命令，使用 Protocol Buffer 二进制协议。

```rust
use sozu_command_lib::channel::Channel;
use sozu_command_lib::command::CommandRequest;

// 连接到 Sōzu
let mut channel = Channel::connect("/var/run/sozu/sozu.sock")?;

// 发送命令
let request = CommandRequest::AddBackend { /* ... */ };
channel.write_message(&request)?;

// 读取响应
let response = channel.read_message()?;
```

### 配置原子更新

配置更新作为原子 diff 应用，而非完整重载，适合大规模配置下的高负载场景。

## 资源限制

Sōzu 使用固定资源和连接限制，防止：
- OOM (内存溢出) 事件
- 高连接数场景下的延迟降级

```toml
# 连接限制
max_connections = 10000

# 缓冲区限制
max_buffers = 1000
buffer_size = 16384

# 超时设置
front_timeout = 60
back_timeout = 30
connect_timeout = 3
```

## 与其他代理对比

| 特性 | Sōzu | NGINX | HAProxy |
|------|------|-------|---------|
| 语言 | Rust | C | C |
| 热配置 | ✅ | 需要 reload | 需要 reload |
| 零停机升级 | ✅ | 复杂 | 复杂 |
| 内存安全 | ✅ | ❌ | ❌ |
| 配置语法 | TOML | 自定义 | 自定义 |

## 许可证

- 核心组件: AGPL-3.0
- sozu-command-lib: LGPL-3.0

---

**来源**:
- https://www.sozu.io/
- https://github.com/sozu-proxy/sozu
