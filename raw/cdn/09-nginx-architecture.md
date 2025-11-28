# NGINX 架构与内部机制

NGINX 是一个高性能的事件驱动 Web 服务器和反向代理，其独特的架构使其能够处理数百万并发连接。

## 进程模型

### Master-Worker 架构

```
                    ┌─────────────────────────────────────┐
                    │           Master Process            │
                    │  - 读取和验证配置                    │
                    │  - 创建/绑定 socket                  │
                    │  - 启动/停止 worker 进程            │
                    │  - 维护 worker 数量                 │
                    │  - 优雅重载配置                     │
                    │  - 零停机升级                       │
                    └──────────────┬──────────────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
          ▼                        ▼                        ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Worker 1      │     │   Worker 2      │     │   Worker N      │
│ - 事件循环      │     │ - 事件循环      │     │ - 事件循环      │
│ - 请求处理      │     │ - 请求处理      │     │ - 请求处理      │
│ - 连接管理      │     │ - 连接管理      │     │ - 连接管理      │
│ - 独立内存空间  │     │ - 独立内存空间  │     │ - 独立内存空间  │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

### 进程职责

| 进程类型 | 职责 |
|---------|------|
| Master | 配置管理、Worker 监控、信号处理、平滑升级 |
| Worker | 网络事件处理、请求处理、连接管理 |
| Cache Manager | 缓存索引管理、过期清理 |
| Cache Loader | 启动时加载缓存元数据到共享内存 |

### Worker 进程配置

```nginx
# worker 进程数量（通常设为 CPU 核数）
worker_processes auto;

# 每个 worker 的最大连接数
events {
    worker_connections 10240;
    use epoll;  # Linux 高性能事件模型
    multi_accept on;
}

# CPU 亲和性绑定
worker_cpu_affinity auto;

# worker 优先级
worker_priority -10;
```

## 事件驱动模型

### 事件处理机制

```
┌─────────────────────────────────────────────────────────┐
│                    Worker Process                        │
│  ┌───────────────────────────────────────────────────┐  │
│  │                 Event Loop                         │  │
│  │                                                    │  │
│  │  ┌─────────┐   ┌─────────┐   ┌─────────┐         │  │
│  │  │ Accept  │   │  Read   │   │  Write  │         │  │
│  │  │ Events  │   │ Events  │   │ Events  │         │  │
│  │  └────┬────┘   └────┬────┘   └────┬────┘         │  │
│  │       │             │             │               │  │
│  │       └─────────────┼─────────────┘               │  │
│  │                     ▼                             │  │
│  │           ┌─────────────────┐                    │  │
│  │           │  epoll/kqueue   │                    │  │
│  │           │   Event Queue   │                    │  │
│  │           └────────┬────────┘                    │  │
│  │                    │                             │  │
│  │                    ▼                             │  │
│  │           ┌─────────────────┐                    │  │
│  │           │  Event Handler  │                    │  │
│  │           └─────────────────┘                    │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 事件模型对比

| 模型 | 平台 | 特点 |
|------|------|------|
| epoll | Linux 2.6+ | O(1) 复杂度，边缘触发 |
| kqueue | FreeBSD/macOS | 统一文件和网络事件 |
| eventport | Solaris | 事件完成端口 |
| select/poll | 跨平台 | O(n) 复杂度，已过时 |

### 非阻塞 I/O

```c
// NGINX 内部使用非阻塞 I/O
// 伪代码示例

void event_loop() {
    while (1) {
        // 等待事件（不阻塞其他连接）
        events = epoll_wait(epfd, events, max_events, timeout);

        for (each event) {
            if (event is accept) {
                // 接受新连接
                new_conn = accept(listen_fd);
                set_nonblocking(new_conn);
                add_to_epoll(new_conn);
            }
            else if (event is readable) {
                // 读取数据（非阻塞）
                read_request(conn);
                process_request(conn);
            }
            else if (event is writable) {
                // 发送响应（非阻塞）
                send_response(conn);
            }
        }
    }
}
```

## 请求处理流程

### HTTP 请求阶段

```
请求到达
    │
    ▼
┌─────────────────┐
│  POST_READ      │  ← realip 模块
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SERVER_REWRITE │  ← rewrite 模块 (server 级)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  FIND_CONFIG    │  ← 查找匹配的 location
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    REWRITE      │  ← rewrite 模块 (location 级)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  POST_REWRITE   │  ← 重写后的重定向检查
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   PREACCESS     │  ← limit_conn, limit_req
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    ACCESS       │  ← auth_basic, access, auth_request
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  POST_ACCESS    │  ← satisfy 指令处理
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   PRECONTENT    │  ← try_files
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    CONTENT      │  ← proxy_pass, fastcgi, static
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│      LOG        │  ← access_log
└─────────────────┘
```

### 11 个请求阶段

| 阶段 | 描述 | 典型模块 |
|------|------|----------|
| POST_READ | 读取请求头后 | realip |
| SERVER_REWRITE | server 级重写 | rewrite |
| FIND_CONFIG | 查找 location | core |
| REWRITE | location 级重写 | rewrite |
| POST_REWRITE | 重写后处理 | core |
| PREACCESS | 访问控制前 | limit_conn, limit_req |
| ACCESS | 访问控制 | access, auth_basic |
| POST_ACCESS | 访问控制后 | satisfy |
| PRECONTENT | 内容生成前 | try_files |
| CONTENT | 内容生成 | proxy, fastcgi, static |
| LOG | 日志记录 | log |

## 模块系统

### 模块类型

```
┌─────────────────────────────────────────────────────────┐
│                    NGINX Modules                         │
├─────────────────┬─────────────────┬─────────────────────┤
│   Core Modules  │  Event Modules  │  Handler Modules    │
│  - ngx_core     │  - ngx_epoll    │  - ngx_http_static  │
│  - ngx_errlog   │  - ngx_kqueue   │  - ngx_http_proxy   │
│  - ngx_conf     │  - ngx_select   │  - ngx_http_fastcgi │
├─────────────────┼─────────────────┼─────────────────────┤
│ Filter Modules  │  Load Balancer  │  Protocol Modules   │
│ - ngx_gzip      │  - round_robin  │  - ngx_http        │
│ - ngx_headers   │  - least_conn   │  - ngx_stream      │
│ - ngx_sub       │  - ip_hash      │  - ngx_mail        │
└─────────────────┴─────────────────┴─────────────────────┘
```

### 过滤器链

```
上游响应
    │
    ▼
┌─────────────────┐
│  Header Filter  │  ← 修改响应头
│  - headers      │
│  - expires      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Body Filter    │  ← 修改响应体
│  - gzip         │
│  - sub          │
│  - ssi          │
└────────┬────────┘
         │
         ▼
客户端响应
```

### 负载均衡模块

```nginx
upstream backend {
    # 轮询（默认）
    server 192.168.1.1:80 weight=5;
    server 192.168.1.2:80 weight=3;
    server 192.168.1.3:80 backup;

    # IP Hash（会话保持）
    # ip_hash;

    # 最少连接
    # least_conn;

    # 通用哈希
    # hash $request_uri consistent;

    # 健康检查参数
    server 192.168.1.4:80 max_fails=3 fail_timeout=30s;
}
```

## 内存管理

### 内存池 (Memory Pool)

```c
// NGINX 使用内存池管理请求生命周期内的内存

struct ngx_pool_t {
    ngx_pool_data_t       d;        // 数据区
    size_t                max;      // 小块内存最大值
    ngx_pool_t           *current;  // 当前池
    ngx_chain_t          *chain;    // 缓冲链
    ngx_pool_large_t     *large;    // 大块内存链表
    ngx_pool_cleanup_t   *cleanup;  // 清理回调
    ngx_log_t            *log;      // 日志
};

// 内存分配策略
// 小块内存（<= max）：从池中直接分配
// 大块内存（> max）：使用 malloc 单独分配
```

### 共享内存

```nginx
# 缓存元数据共享内存
proxy_cache_path /var/cache/nginx
    keys_zone=cache_zone:100m  # 100MB 共享内存
    max_size=10g;

# 限流计数器共享内存
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

# 连接限制共享内存
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;
```

### 缓冲区配置

```nginx
# 客户端请求缓冲
client_body_buffer_size 16k;
client_header_buffer_size 1k;
large_client_header_buffers 4 8k;

# 代理缓冲
proxy_buffer_size 4k;
proxy_buffers 8 16k;
proxy_busy_buffers_size 32k;

# 输出缓冲
output_buffers 2 32k;
postpone_output 1460;
```

## 连接管理

### 连接状态机

```
                    ┌─────────┐
          ┌─────────│  FREE   │
          │         └────┬────┘
          │              │ accept()
          │              ▼
          │         ┌─────────┐
          │         │  OPEN   │
          │         └────┬────┘
          │              │
          │    ┌─────────┴─────────┐
          │    │                   │
          │    ▼                   ▼
          │ ┌─────────┐       ┌─────────┐
          │ │  READ   │──────→│  WRITE  │
          │ └─────────┘       └────┬────┘
          │                        │
          │         ┌──────────────┘
          │         │
          │         ▼
          │    ┌─────────┐
          │    │ CLOSING │
          │    └────┬────┘
          │         │
          └─────────┘
```

### Keep-Alive 管理

```nginx
# 客户端 Keep-Alive
keepalive_timeout 65;        # 空闲超时
keepalive_requests 1000;     # 单连接最大请求数
keepalive_time 1h;           # 连接最大生存时间

# 上游 Keep-Alive
upstream backend {
    server 192.168.1.1:80;
    keepalive 32;            # 每个 worker 保持的空闲连接数
    keepalive_timeout 60s;
    keepalive_requests 100;
}

location / {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
}
```

## 配置解析

### 配置上下文

```
main (全局)
├── events
├── http
│   ├── upstream
│   ├── server
│   │   ├── location
│   │   │   ├── if
│   │   │   └── limit_except
│   │   └── location
│   └── server
├── stream
│   ├── upstream
│   └── server
└── mail
    └── server
```

### 指令继承

```nginx
http {
    # 在 http 级设置默认值
    proxy_connect_timeout 60s;
    proxy_read_timeout 60s;

    server {
        # server 级可以覆盖
        proxy_connect_timeout 30s;

        location /api {
            # location 级可以再覆盖
            proxy_read_timeout 120s;
        }

        location /static {
            # 继承 server 级的 proxy_connect_timeout (30s)
            # 继承 http 级的 proxy_read_timeout (60s)
        }
    }
}
```

## 优雅重载与升级

### 配置重载流程

```
1. Master 接收 SIGHUP 信号
           │
           ▼
2. 检查新配置语法
           │
           ├── 失败 → 保持旧配置运行
           │
           ▼ 成功
3. 打开新的日志文件
           │
           ▼
4. 创建新的 socket（如果需要）
           │
           ▼
5. 启动新的 Worker 进程
           │
           ▼
6. 向旧 Worker 发送 QUIT 信号
           │
           ▼
7. 旧 Worker 完成当前请求后退出
```

### 零停机升级

```bash
# 1. 编译新版本 NGINX

# 2. 向 Master 发送 USR2 信号
kill -USR2 $(cat /var/run/nginx.pid)

# 此时运行：
# - 旧 Master (旧 Workers)
# - 新 Master (新 Workers)

# 3. 向旧 Master 发送 WINCH 信号（优雅关闭旧 Workers）
kill -WINCH $(cat /var/run/nginx.pid.oldbin)

# 4. 确认新版本正常后，关闭旧 Master
kill -QUIT $(cat /var/run/nginx.pid.oldbin)

# 回滚（如果新版本有问题）
kill -HUP $(cat /var/run/nginx.pid.oldbin)  # 恢复旧 Workers
kill -QUIT $(cat /var/run/nginx.pid)         # 关闭新 Master
```

## 性能优化

### 系统参数

```bash
# /etc/sysctl.conf

# 网络连接优化
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 65535

# TCP 优化
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15

# 文件描述符
fs.file-max = 2097152
```

### NGINX 配置优化

```nginx
# worker 优化
worker_processes auto;
worker_rlimit_nofile 65535;

events {
    worker_connections 65535;
    use epoll;
    multi_accept on;
}

http {
    # 发送文件优化
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;

    # 压缩
    gzip on;
    gzip_comp_level 5;
    gzip_types text/plain application/json application/javascript;

    # 开启文件缓存
    open_file_cache max=10000 inactive=60s;
    open_file_cache_valid 30s;
    open_file_cache_min_uses 2;
    open_file_cache_errors on;

    # 日志缓冲
    access_log /var/log/nginx/access.log main buffer=32k flush=5s;
}
```

## NGINX vs Pingora 架构对比

| 特性 | NGINX | Pingora |
|------|-------|---------|
| 语言 | C | Rust |
| 进程模型 | 多进程 | 多线程 |
| 连接池 | 每 worker 独立 | 全局共享 |
| 内存安全 | 手动管理 | 编译时保证 |
| 配置热更新 | 需要 reload | 原生支持 |
| 自定义逻辑 | Lua/C 模块 | Rust 代码 |
| 事件模型 | epoll/kqueue | Tokio |

---

**来源**:
- https://nginx.org/en/docs/
- https://www.nginx.com/resources/library/infographic-inside-nginx/
- https://www.aosabook.org/en/nginx.html
- https://blog.nginx.org/blog/inside-nginx-how-we-designed-for-performance-scale
