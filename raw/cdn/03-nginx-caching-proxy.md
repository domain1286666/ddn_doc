# NGINX 缓存代理配置指南

NGINX 作为内容缓存位于客户端和源服务器之间，存储内容副本以提高性能。

## 基础配置

### 启用缓存

两个核心指令启用缓存功能：

```nginx
http {
    # 定义缓存路径和参数
    proxy_cache_path /data/nginx/cache
        levels=1:2
        keys_zone=my_cache:10m
        max_size=10g
        inactive=60m
        use_temp_path=off;

    server {
        listen 80;

        location / {
            proxy_cache my_cache;
            proxy_pass http://backend;
        }
    }
}
```

### proxy_cache_path 参数

| 参数 | 描述 |
|------|------|
| `/data/nginx/cache` | 缓存文件存储路径 |
| `levels=1:2` | 两级目录结构（避免单目录文件过多） |
| `keys_zone=my_cache:10m` | 10MB 共享内存存储缓存元数据 |
| `max_size=10g` | 缓存最大 10GB |
| `inactive=60m` | 60分钟未访问则删除 |
| `use_temp_path=off` | 直接写入缓存目录 |

### 内存计算

1MB 共享内存约可存储 8,000 个缓存键的元数据。

## 缓存键 (Cache Key)

### 默认缓存键

```
md5($scheme$proxy_host$request_uri)
```

### 自定义缓存键

```nginx
# 包含 Cookie 和头部
proxy_cache_key "$host$request_uri$cookie_user";

# 包含请求方法
proxy_cache_key "$request_method$host$request_uri";

# 包含查询参数
proxy_cache_key "$scheme$host$uri$is_args$args";
```

## 缓存控制

### 确定可缓存内容

NGINX 仅在源站返回以下头部时缓存响应：

1. `Expires` 头部包含未来日期
2. `Cache-Control` 头部包含非零 `max-age`

### 默认行为

| 行为 | 默认设置 |
|------|----------|
| 缓存方法 | GET, HEAD |
| 包含 Set-Cookie | 不缓存 |
| Private/No-Cache/No-Store | 遵循指令 |

### 缓存有效期

```nginx
# 按状态码设置 TTL
proxy_cache_valid 200 302 10m;   # 成功响应缓存 10 分钟
proxy_cache_valid 404 1m;        # 404 缓存 1 分钟
proxy_cache_valid any 5m;        # 其他响应缓存 5 分钟
```

### 最小请求次数

```nginx
# 请求 5 次后才缓存
proxy_cache_min_uses 5;
```

### 缓存其他方法

```nginx
# 缓存 POST 请求
proxy_cache_methods GET HEAD POST;
```

## 缓存绕过

### 条件绕过

```nginx
# 当 Cookie 或参数包含 nocache 时绕过
proxy_cache_bypass $cookie_nocache $arg_nocache;

# 带 Authorization 或 Pragma 头时不缓存
proxy_no_cache $http_pragma $http_authorization;
```

### 区别

| 指令 | 行为 |
|------|------|
| proxy_cache_bypass | 绕过缓存但仍可能缓存响应 |
| proxy_no_cache | 不缓存响应 |

## 性能优化

### 缓存重新验证

```nginx
# 使用条件 GET 验证过期缓存
proxy_cache_revalidate on;
```

使用 `If-Modified-Since` 和 `If-None-Match` 头部，减少带宽。

### 后台更新

```nginx
# 提供过期内容同时后台更新
proxy_cache_background_update on;
proxy_cache_use_stale updating;
```

### 缓存锁

```nginx
# 防止缓存风暴（多请求同时回源）
proxy_cache_lock on;
proxy_cache_lock_timeout 5s;
```

工作流程：
```
请求1 → 缓存未命中 → 回源获取
请求2 → 等待请求1完成
请求3 → 等待请求1完成
         ↓
     请求1完成，缓存内容
         ↓
     请求2、3从缓存获取
```

## 故障容错

### 提供过期内容

```nginx
proxy_cache_use_stale error timeout updating
                      http_500 http_502 http_503 http_504;
```

当源站出现以下情况时返回过期缓存：
- 连接错误
- 超时
- 5xx 错误

## 缓存状态监控

### 添加状态头

```nginx
add_header X-Cache-Status $upstream_cache_status;
```

### 状态值

| 状态 | 描述 |
|------|------|
| HIT | 从缓存返回有效内容 |
| MISS | 从源站获取，可能已缓存 |
| EXPIRED | 缓存过期，从源站刷新 |
| STALE | 源站不可用，返回过期内容 |
| UPDATING | 后台更新中 |
| REVALIDATED | 通过条件请求验证当前 |
| BYPASS | 通过 proxy_cache_bypass 绕过 |

## 缓存清除

### 配置清除机制

```nginx
http {
    # 定义清除方法映射
    map $request_method $purge_method {
        PURGE 1;
        default 0;
    }
}

server {
    location / {
        proxy_pass http://backend;
        proxy_cache my_cache;
        proxy_cache_purge $purge_method;
    }
}
```

### 限制清除权限

```nginx
geo $purge_allowed {
    default 0;
    10.0.0.1 1;           # 允许特定 IP
    192.168.0.0/24 1;     # 允许特定网段
}

map $request_method $purge_method {
    PURGE $purge_allowed;
    default 0;
}
```

### 发送清除请求

```bash
# 清除特定 URL
curl -X PURGE "https://www.example.com/image.jpg"

# 清除通配符匹配
curl -X PURGE "https://www.example.com/*"
```

### 永久删除清除条目

```nginx
proxy_cache_path /data/nginx/cache
    levels=1:2
    keys_zone=my_cache:10m
    purger=on;
```

## 字节范围缓存

### Cache Slice 模块

用于大文件增量缓存：

```nginx
location / {
    slice 1m;
    proxy_cache my_cache;
    proxy_cache_key $uri$is_args$args$slice_range;
    proxy_set_header Range $slice_range;
    proxy_cache_valid 200 206 1h;
    proxy_pass http://backend;
}
```

### 工作原理

```
客户端请求 1GB 文件
         ↓
NGINX 分片请求 (每片 1MB)
         ↓
每个分片独立缓存
         ↓
后续请求可从任意已缓存分片开始
```

## 完整配置示例

### CDN 风格缓存

```nginx
http {
    proxy_cache_path /var/cache/nginx
        levels=1:2
        keys_zone=cdn_cache:100m
        max_size=50g
        inactive=7d
        use_temp_path=off;

    # 定义后端
    upstream backend {
        server 192.168.1.10:80;
        server 192.168.1.11:80;
    }

    server {
        listen 80;
        server_name cdn.example.com;

        # 默认缓存配置
        proxy_cache cdn_cache;
        proxy_cache_key "$scheme$host$request_uri";
        proxy_cache_valid 200 1d;
        proxy_cache_valid 404 1m;

        # 性能优化
        proxy_cache_revalidate on;
        proxy_cache_background_update on;
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
        proxy_cache_lock on;

        # 添加调试头
        add_header X-Cache-Status $upstream_cache_status;
        add_header X-Cache-Key $scheme$host$request_uri;

        # 静态资源 - 长缓存
        location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff|woff2)$ {
            proxy_pass http://backend;
            proxy_cache_valid 200 30d;
            expires 30d;
            add_header Cache-Control "public, immutable";
        }

        # API - 不缓存
        location /api/ {
            proxy_pass http://backend;
            proxy_cache off;
            add_header Cache-Control "no-store";
        }

        # 默认
        location / {
            proxy_pass http://backend;
        }
    }
}
```

### 多级缓存

```nginx
http {
    # 内存缓存 - 热点内容
    proxy_cache_path /dev/shm/nginx_cache
        levels=1
        keys_zone=hot_cache:10m
        max_size=1g
        inactive=10m;

    # 磁盘缓存 - 常规内容
    proxy_cache_path /var/cache/nginx
        levels=1:2
        keys_zone=disk_cache:50m
        max_size=20g
        inactive=1d;

    split_clients $request_uri $cache_zone {
        10% hot_cache;
        *   disk_cache;
    }

    server {
        location / {
            proxy_cache $cache_zone;
            proxy_pass http://backend;
        }
    }
}
```

## 监控指标

### 重要日志变量

| 变量 | 描述 |
|------|------|
| $upstream_cache_status | 缓存状态 |
| $upstream_response_time | 后端响应时间 |
| $request_time | 总请求时间 |
| $bytes_sent | 发送字节数 |

### 日志格式

```nginx
log_format cache '$remote_addr - $remote_user [$time_local] '
                 '"$request" $status $body_bytes_sent '
                 '"$http_referer" "$http_user_agent" '
                 'cache:$upstream_cache_status '
                 'rt:$request_time urt:$upstream_response_time';

access_log /var/log/nginx/cache.log cache;
```

---

**来源**:
- https://docs.nginx.com/nginx/admin-guide/content-cache/content-caching/
- https://blog.nginx.org/blog/nginx-caching-guide
