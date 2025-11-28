# Varnish Cache 缓存加速器

Varnish Cache 是一个 Web 应用加速器，也称为缓存 HTTP 反向代理。它安装在任何使用 HTTP 协议的服务器前面，通过缓存内容来加速交付。

## 概述

### 什么是 Varnish

Varnish Cache 作为中间层位于 Web 服务器之前：

```
客户端 → Varnish Cache → Web 服务器（源站）
              ↓
         [缓存存储]
```

### 性能特征

| 指标 | 数值 |
|------|------|
| 加速比 | 300-1000 倍 |
| 吞吐量 | 可达 20 Gbps |
| 瓶颈 | 通常是网络速度 |

性能取决于架构配置，在标准商用硬件上即可实现极高吞吐量。

## VCL 配置语言

### 概述

VCL (Varnish Configuration Language) 是 Varnish 的一个关键特性。它允许你：

- 编写关于如何处理传入请求的策略
- 决定提供什么内容
- 决定从哪里获取内容
- 修改请求或响应

### VCL 工作原理

```
入站请求 → VCL 处理 → 缓存/后端决策 → 响应
```

每个入站请求都流经 Varnish，你可以通过修改 VCL 代码来影响请求的处理方式。

### 性能影响

Varnish 将 VCL 翻译成二进制代码，然后在请求到达时执行。VCL 的性能影响可以忽略不计。

## 内置子程序

### vcl_recv

接收请求时调用：

```vcl
sub vcl_recv {
    # 请求预处理
    if (req.url ~ "^/admin") {
        return (pass);  # 不缓存管理页面
    }

    # 删除不必要的 Cookie
    if (req.url ~ "\.(css|js|png|gif|jpg)$") {
        unset req.http.Cookie;
    }
}
```

### vcl_hash

生成缓存键：

```vcl
sub vcl_hash {
    hash_data(req.url);
    if (req.http.host) {
        hash_data(req.http.host);
    }
}
```

### vcl_hit

缓存命中时调用：

```vcl
sub vcl_hit {
    if (obj.ttl >= 0s) {
        return (deliver);  # 交付缓存对象
    }
}
```

### vcl_miss

缓存未命中时调用：

```vcl
sub vcl_miss {
    return (fetch);  # 从后端获取
}
```

### vcl_backend_response

从后端收到响应时调用：

```vcl
sub vcl_backend_response {
    # 设置缓存时间
    if (beresp.http.Cache-Control ~ "max-age") {
        set beresp.ttl = 1h;
    }

    # 不缓存带 Set-Cookie 的响应
    if (beresp.http.Set-Cookie) {
        set beresp.uncacheable = true;
    }
}
```

### vcl_deliver

向客户端交付响应前调用：

```vcl
sub vcl_deliver {
    # 添加调试头
    if (obj.hits > 0) {
        set resp.http.X-Cache = "HIT";
    } else {
        set resp.http.X-Cache = "MISS";
    }
}
```

## 请求流程

```
                                  ┌─────────────┐
                                  │   vcl_recv  │
                                  └──────┬──────┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
                    ▼                    ▼                    ▼
              [hash/lookup]          [pass]              [pipe]
                    │                    │                    │
                    ▼                    │                    │
              ┌──────────┐               │                    │
              │ vcl_hash │               │                    │
              └────┬─────┘               │                    │
                   │                     │                    │
           ┌───────┴───────┐             │                    │
           │               │             │                    │
           ▼               ▼             │                    │
      ┌─────────┐    ┌──────────┐        │                    │
      │ vcl_hit │    │ vcl_miss │        │                    │
      └────┬────┘    └────┬─────┘        │                    │
           │              │              │                    │
           │              ▼              ▼                    │
           │    ┌───────────────────────────┐                 │
           │    │   vcl_backend_fetch       │                 │
           │    └───────────┬───────────────┘                 │
           │                │                                 │
           │                ▼                                 │
           │    ┌───────────────────────────┐                 │
           │    │  vcl_backend_response     │                 │
           │    └───────────┬───────────────┘                 │
           │                │                                 │
           └────────┬───────┘                                 │
                    ▼                                         │
              ┌─────────────┐                                 │
              │ vcl_deliver │                                 │
              └──────┬──────┘                                 │
                     │                                        │
                     ▼                                        ▼
                [响应客户端]                            [直接管道]
```

## Grace Mode（优雅模式）

当后端不可用时，Varnish 可以继续提供过期的缓存内容：

```vcl
sub vcl_backend_response {
    set beresp.grace = 24h;  # 保留过期内容 24 小时
}

sub vcl_hit {
    if (obj.ttl <= 0s && obj.grace > 0s) {
        # 返回过期内容并后台刷新
        return (deliver);
    }
}
```

### Grace 工作流程

```
1. 内容过期
2. 新请求到达
3. 立即返回过期内容给用户
4. 后台向源站请求新内容
5. 更新缓存
```

## 后端健康检查

```vcl
backend server1 {
    .host = "192.168.1.10";
    .port = "80";
    .probe = {
        .url = "/health";
        .timeout = 1s;
        .interval = 5s;
        .window = 5;
        .threshold = 3;
    }
}
```

### 参数说明

| 参数 | 描述 |
|------|------|
| url | 健康检查 URL |
| timeout | 超时时间 |
| interval | 检查间隔 |
| window | 样本窗口大小 |
| threshold | 最小成功次数 |

## 负载均衡 (Directors)

```vcl
import directors;

backend server1 { .host = "192.168.1.10"; }
backend server2 { .host = "192.168.1.11"; }

sub vcl_init {
    new round_robin = directors.round_robin();
    round_robin.add_backend(server1);
    round_robin.add_backend(server2);
}

sub vcl_recv {
    set req.backend_hint = round_robin.backend();
}
```

### Director 类型

| 类型 | 描述 |
|------|------|
| round_robin | 轮询 |
| random | 随机 |
| hash | 一致性哈希 |
| fallback | 故障转移 |

## Cookie 处理

默认情况下，Varnish 不会缓存带有 Cookie 的请求。常见处理策略：

```vcl
sub vcl_recv {
    # 移除分析 Cookie
    if (req.http.Cookie) {
        set req.http.Cookie = regsuball(req.http.Cookie,
            "(^|;\s*)(_ga|_gat|_gid|__utm[a-z]+)=[^;]*", "");
    }

    # 静态文件不需要 Cookie
    if (req.url ~ "\.(css|js|png|gif|jpg|ico)$") {
        unset req.http.Cookie;
    }
}
```

## 历史背景

- 2005年：作为开源项目开始
- 2006年9月：发布 1.0 版本
- 许可证：两条款 BSD 许可证
- 名称来源：法语 "vernissage"，意为上光漆或提供光泽外观

## VMODs（Varnish 模块）

通过 VMODs 扩展 Varnish 功能：

| VMOD | 功能 |
|------|------|
| vmod_std | 标准函数 |
| vmod_directors | 负载均衡 |
| vmod_cookie | Cookie 处理 |
| vmod_header | 头部操作 |
| vmod_var | 变量存储 |

---

**来源**:
- https://varnish-cache.org/intro/
- https://varnish-cache.org/docs/trunk/users-guide/vcl.html
