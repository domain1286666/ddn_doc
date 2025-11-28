# Fastly VCL 边缘计算

Fastly VCL 是一种特定领域的编程语言，源自 Varnish 代理缓存，构成了 Fastly 平台架构的核心部分。

## 概述

### 什么是 VCL

VCL (Varnish Configuration Language) 是一种专门为处理 HTTP 流量设计的语言。与传统配置开关不同，VCL 提供编程控制能力。

**核心能力**:
- 将请求路由到特定后端服务器
- 修改请求和响应
- 基于请求/响应属性执行条件逻辑
- 实现超越缓存的复杂 HTTP 处理

### 设计原则

VCL 被有意限制范围，以便：
- 快速运行
- 保持强安全性
- 一致地应用于通过 Fastly 的每个请求

## HTTP 请求生命周期

### 请求流程

```
客户端请求
    │
    ▼
┌─────────────────┐
│   vcl_recv      │  ← 接收请求，初始处理
└────────┬────────┘
         │
    ┌────┴────┐
    │  查找   │
    ▼         ▼
┌───────┐  ┌────────┐
│ 命中  │  │  未命中 │
└───┬───┘  └───┬────┘
    │          │
    ▼          ▼
┌───────┐  ┌────────────────────┐
│vcl_hit│  │vcl_miss            │
└───┬───┘  └─────────┬──────────┘
    │                │
    │                ▼
    │      ┌────────────────────┐
    │      │vcl_backend_fetch   │
    │      └─────────┬──────────┘
    │                │
    │                ▼
    │      ┌────────────────────┐
    │      │vcl_backend_response│
    │      └─────────┬──────────┘
    │                │
    └───────┬────────┘
            │
            ▼
    ┌─────────────────┐
    │   vcl_deliver   │  ← 向客户端交付响应
    └─────────────────┘
            │
            ▼
       客户端响应
```

## VCL 子程序

### vcl_recv

请求到达时首先执行：

```vcl
sub vcl_recv {
    # 设置后端
    set req.backend = F_origin;

    # 规范化 URL
    set req.url = std.tolower(req.url);

    # 移除营销追踪参数
    set req.url = querystring.filter_except(req.url,
        "page" + "id" + "search");

    # 地理位置路由
    if (client.geo.country_code == "CN") {
        set req.backend = F_origin_asia;
    }

    # 设备检测
    if (req.http.User-Agent ~ "Mobile") {
        set req.http.X-Device = "mobile";
    } else {
        set req.http.X-Device = "desktop";
    }

    # 跳过缓存条件
    if (req.url ~ "^/api/") {
        return(pass);
    }
}
```

### vcl_hash

生成缓存键：

```vcl
sub vcl_hash {
    # 基于 URL 和主机
    set req.hash += req.url;
    set req.hash += req.http.host;

    # 按设备类型分开缓存
    set req.hash += req.http.X-Device;

    # 按国家分开缓存
    set req.hash += client.geo.country_code;
}
```

### vcl_hit

缓存命中时执行：

```vcl
sub vcl_hit {
    # 检查过期时间
    if (obj.ttl > 0s) {
        return(deliver);
    }

    # 过期但仍在 grace 期内
    if (obj.ttl + obj.grace > 0s) {
        # 返回过期内容，后台刷新
        set req.http.X-Stale = "true";
        return(deliver);
    }

    return(miss);
}
```

### vcl_miss

缓存未命中时执行：

```vcl
sub vcl_miss {
    # 添加回源请求头
    set bereq.http.X-Forwarded-For = client.ip;
    set bereq.http.X-Request-ID = uuid.version4();

    return(fetch);
}
```

### vcl_backend_response

从后端收到响应时执行：

```vcl
sub vcl_backend_response {
    # 设置缓存 TTL
    if (beresp.status == 200) {
        set beresp.ttl = 1h;
        set beresp.grace = 24h;
    }

    # 不缓存错误
    if (beresp.status >= 500) {
        set beresp.ttl = 0s;
        return(pass);
    }

    # 压缩响应
    if (beresp.http.Content-Type ~ "text|javascript|json") {
        set beresp.gzip = true;
    }

    # 移除不需要的头
    unset beresp.http.Server;
    unset beresp.http.X-Powered-By;
}
```

### vcl_deliver

向客户端交付前执行：

```vcl
sub vcl_deliver {
    # 添加缓存状态头
    if (obj.hits > 0) {
        set resp.http.X-Cache = "HIT";
        set resp.http.X-Cache-Hits = obj.hits;
    } else {
        set resp.http.X-Cache = "MISS";
    }

    # 添加边缘位置
    set resp.http.X-Served-By = server.datacenter;

    # 安全头
    set resp.http.X-Content-Type-Options = "nosniff";
    set resp.http.X-Frame-Options = "DENY";
    set resp.http.X-XSS-Protection = "1; mode=block";

    # 移除敏感头
    unset resp.http.X-Varnish;
}
```

### vcl_error

生成错误响应：

```vcl
sub vcl_error {
    if (obj.status == 503) {
        set obj.http.Content-Type = "text/html";
        synthetic {"
            <!DOCTYPE html>
            <html>
            <head><title>Service Unavailable</title></head>
            <body>
                <h1>Sorry, we're temporarily unavailable</h1>
                <p>Please try again later.</p>
            </body>
            </html>
        "};
        return(deliver);
    }
}
```

## 常用功能模式

### A/B 测试

```vcl
sub vcl_recv {
    # 随机分配用户到测试组
    if (req.http.Cookie !~ "ab_test=") {
        if (randombool(50, 100)) {
            set req.http.X-AB-Test = "A";
        } else {
            set req.http.X-AB-Test = "B";
        }
    } else {
        set req.http.X-AB-Test =
            regsub(req.http.Cookie, ".*ab_test=([^;]+).*", "\1");
    }
}

sub vcl_deliver {
    # 设置 Cookie 保持一致性
    if (req.http.Cookie !~ "ab_test=") {
        set resp.http.Set-Cookie =
            "ab_test=" + req.http.X-AB-Test +
            "; Path=/; Max-Age=86400";
    }
}
```

### 访问控制

```vcl
# IP 白名单
acl allowed_ips {
    "10.0.0.0"/8;
    "192.168.1.0"/24;
    "203.0.113.50";
}

sub vcl_recv {
    # 管理端点限制
    if (req.url ~ "^/admin") {
        if (client.ip !~ allowed_ips) {
            error 403 "Forbidden";
        }
    }

    # 速率限制
    if (ratelimit.check_rate(
        client.ip,
        "1s",
        100,    # 每秒 100 请求
        500     # 突发 500
    )) {
        error 429 "Too Many Requests";
    }
}
```

### URL 重写

```vcl
sub vcl_recv {
    # 添加尾部斜杠
    if (req.url !~ "\?") {
        if (req.url !~ "/$" && req.url !~ "\.[a-z]+$") {
            error 301 req.http.host req.url "/";
        }
    }

    # 规范化路径
    set req.url = regsuball(req.url, "//+", "/");

    # 重定向旧 URL
    if (req.url ~ "^/old-page") {
        error 301 "https://" + req.http.host + "/new-page";
    }
}
```

### 安全防护

```vcl
sub vcl_recv {
    # 阻止恶意 User-Agent
    if (req.http.User-Agent ~ "(?i)(curl|wget|python|bot)") {
        if (req.url ~ "^/api/") {
            error 403 "Forbidden";
        }
    }

    # SQL 注入检测
    if (req.url ~ "(?i)(union|select|insert|update|delete|drop)") {
        error 403 "Forbidden";
    }

    # XSS 检测
    if (req.url ~ "(?i)(<script|javascript:|onerror)") {
        error 403 "Forbidden";
    }

    # 阻止路径遍历
    if (req.url ~ "\.\.") {
        error 403 "Forbidden";
    }
}
```

### 图片优化

```vcl
sub vcl_recv {
    # 根据设备调整图片质量
    if (req.url ~ "\.(jpg|jpeg|png|webp)$") {
        if (req.http.X-Device == "mobile") {
            set req.http.X-Image-Quality = "60";
        } else {
            set req.http.X-Image-Quality = "85";
        }
    }
}

sub vcl_backend_response {
    # WebP 支持
    if (req.http.Accept ~ "image/webp") {
        if (beresp.http.Content-Type ~ "image/jpeg|image/png") {
            set beresp.http.Vary = "Accept";
        }
    }
}
```

## Edge Dictionaries

存储键值数据供 VCL 访问：

```vcl
# 在 vcl_recv 中使用
sub vcl_recv {
    # 检查维护模式
    if (table.lookup(config, "maintenance_mode") == "true") {
        error 503 "Service Under Maintenance";
    }

    # 功能开关
    if (table.lookup(features, "new_checkout") == "enabled") {
        set req.http.X-Feature-NewCheckout = "true";
    }

    # 地理位置阻止
    declare local var.blocked STRING;
    set var.blocked = table.lookup(blocked_countries,
                                   client.geo.country_code);
    if (var.blocked == "true") {
        error 403 "Access Denied";
    }
}
```

## 性能优化

### Shield/分层缓存

```vcl
sub vcl_recv {
    # 设置 Shield POP
    if (!req.http.X-Shield) {
        set req.backend = F_shield_pop;
        set req.http.X-Shield = "true";
    } else {
        set req.backend = F_origin;
    }
}
```

### 缓存碎片

```vcl
# 对大文件使用分片请求
sub vcl_recv {
    if (req.url ~ "\.(mp4|zip|iso)$") {
        # 启用分片
        set req.http.X-Slice-Range = "bytes=0-1048575";
    }
}
```

## Compute@Edge

Fastly 还提供 Compute 平台，支持使用多种语言：

| 语言 | 支持状态 |
|------|----------|
| Rust | 完全支持 |
| JavaScript | 完全支持 |
| Go | 完全支持 |
| AssemblyScript | 支持 |

### 对比

| 特性 | VCL | Compute@Edge |
|------|-----|--------------|
| 语言 | VCL | Rust/JS/Go |
| 执行模型 | 同步 | 异步 |
| 状态管理 | 有限 | 完整 |
| 适用场景 | 缓存/路由 | 复杂逻辑 |

---

**来源**:
- https://www.fastly.com/documentation/guides/vcl/
- https://www.fastly.com/documentation/reference/vcl/
- https://github.com/jedisct1/fastly-vcl-examples
