# OpenSSL 完整文档

## 官方资源链接
- OpenSSL 官网: https://openssl.org/docs
- OpenSSL 3.0 文档: https://docs.openssl.org/3.0/
- Rust OpenSSL 绑定: https://docs.rs/openssl/latest/openssl/
- GitHub (Rust绑定): https://github.com/sfackler/rust-openssl

---

## 第一部分: OpenSSL 原生库

### 1. 概述

OpenSSL 软件库是一个强大的商业级、功能齐全的通用密码学和安全通信工具包。

### 2. 核心库

**libcrypto**: 提供通用密码功能的 API，包括：
- 加密和数字签名
- 哈希函数
- X.509 证书处理
- BIO 用于 I/O 抽象

**libssl**: 实现安全的点对点网络通信，支持：
- SSL/TLS
- DTLS
- QUIC 标准
- 依赖 libcrypto 功能

### 3. 核心概念 (OpenSSL 3.0)

#### 算法和操作
OpenSSL 将密码函数组织为"算法"（特定实现如 SHA256 或 AES），通过"操作"（功能类别如加密或摘要）部署。每个算法可能有来自不同提供者的多个实现。

#### 提供者 (Providers)
提供者是捆绑算法实现的模块化组件。框架支持：
- **内置提供者**: 编译到 libcrypto 或由应用程序提供
- **可加载模块**: 第三方实现（.so 或 .dll 文件）
- **自动加载**: 默认提供者会自动加载，除非明确阻止

#### 可用提供者
- **Default**: 内置，最常用的算法
- **Base**: 编码/解码实现，支持 FIPS 算法
- **FIPS**: 经过验证的实现，需要显式加载
- **Legacy**: 已弃用或不安全的算法
- **Null**: 空提供者，用于验证目的

#### 库上下文 (Library Contexts)
库上下文作为配置作用域。**OSSL_LIB_CTX** 类型允许不同的应用程序组件维护单独的提供者配置。"默认库上下文在第一次需要时自动创建"，无需显式设置步骤即可自动初始化 OpenSSL。

#### 算法获取
OpenSSL 支持两种获取方法：
- **显式获取**: 使用 `EVP_MD_fetch()` 等函数预取算法以供重用，提高性能
- **隐式获取**: 执行操作时自动获取，使用默认搜索条件

属性查询字符串指导选择（例如 "provider=default" 或 "provider!=default"）。

### 4. 典型操作模式

操作通常遵循此工作流程：
1. 创建上下文
2. 用参数初始化
3. 用数据更新
4. 完成
5. 清理

### 5. SSL 库数据结构

**SSL_METHOD**: 描述实现各种协议版本的内部库方法的调度结构。

**SSL_CIPHER**: 包含特定密码的算法信息。

**SSL_CTX**: 每个程序生命周期创建一次的全局上下文结构，保存 SSL 结构的默认值。

**SSL_SESSION**: 包含当前 TLS/SSL 会话详细信息的结构。

**SSL**: 每个已建立连接创建的主要连接结构，是 SSL API 的核心。

### 6. 基本工作流程

1. 创建 SSL_CTX 框架
2. 将网络连接分配给 SSL 对象
3. 通过 SSL_accept() 或 SSL_connect() 执行握手
4. 通过读/写操作管理数据

---

## 第二部分: Rust OpenSSL Crate

### 1. 概述

`openssl` crate (版本 0.10.75) 为流行的 OpenSSL 密码库提供"安全接口"，支持 OpenSSL 版本 1.0.2 到 3.x.x 和 LibreSSL 版本 3.5 到 4.2.x。

### 2. 构建选项

**三种链接 OpenSSL 的方法：**

1. **Vendored**: 使用 `openssl-src` crate 编译并静态链接 OpenSSL，需要 C 编译器、Perl 和 make 工具。

2. **自动检测**: `openssl-sys` crate 通过 Homebrew (macOS)、vcpkg (Windows) 或 `pkg-config` (类 Unix 系统) 自动定位 OpenSSL。

3. **手动配置**: 环境变量覆盖自动检测：
   - `OPENSSL_DIR` 指向安装目录
   - `OPENSSL_LIB_DIR` 和 `OPENSSL_INCLUDE_DIR` 指定单独的路径
   - `OPENSSL_STATIC` 启用静态链接
   - `OPENSSL_LIBS` 指定自定义库名

### 3. Cargo.toml 配置

```toml
[dependencies]
openssl = "0.10"

# 或使用 vendored 功能
[dependencies]
openssl = { version = "0.10", features = ["vendored"] }
```

### 4. 主要模块

crate 将功能组织在 40 多个模块中，包括：
- **加密原语**: AES、RSA、EC、DSA、cipher 操作
- **密钥管理**: 公钥/私钥处理（pkey 模块）
- **SSL/TLS**: 安全通信协议
- **哈希**: SHA 系列和消息摘要
- **证书处理**: X.509 证书和 PKCS 标准
- **实用工具**: Base64 编码、BigNum 操作、随机生成

### 5. SSL 模块

`openssl::ssl` 模块为 Rust 应用程序提供 TLS/SSL 支持。根据文档，"大多数情况下应使用 SslConnector 和 SslAcceptor——它们为您处理 OpenSSL 原语的配置。"

#### 主要类型
- `SslConnector` / `SslConnectorBuilder` - 客户端 TLS 会话包装器
- `SslAcceptor` / `SslAcceptorBuilder` - 服务器端 TLS 会话包装器
- `SslStream` - 流上的 TLS 会话
- `SslContext` / `SslContextBuilder` - 核心 TLS 上下文配置

#### 支持类型
- `Ssl` 和 `SslRef` - 会话状态管理
- `SslSession` - 编码的 SSL 会话数据
- `SslCipher` / `SslCipherRef` - 密码信息
- 错误类型: `Error`、`ErrorCode`、`SslAlert`、`AlpnError`、`SniError`

### 6. 代码示例

#### 客户端连接

```rust
use openssl::ssl::{SslConnector, SslMethod};
use std::io::{Read, Write};
use std::net::TcpStream;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let connector = SslConnector::builder(SslMethod::tls())?.build();

    let stream = TcpStream::connect("example.com:443")?;
    let mut stream = connector.connect("example.com", stream)?;

    stream.write_all(b"GET / HTTP/1.0\r\nHost: example.com\r\n\r\n")?;

    let mut response = String::new();
    stream.read_to_string(&mut response)?;

    println!("{}", response);
    Ok(())
}
```

#### 服务器设置

```rust
use openssl::ssl::{SslAcceptor, SslFiletype, SslMethod};
use std::net::TcpListener;
use std::sync::Arc;
use std::thread;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut acceptor = SslAcceptor::mozilla_intermediate(SslMethod::tls())?;
    acceptor.set_private_key_file("key.pem", SslFiletype::PEM)?;
    acceptor.set_certificate_chain_file("cert.pem")?;
    let acceptor = Arc::new(acceptor.build());

    let listener = TcpListener::bind("0.0.0.0:443")?;

    for stream in listener.incoming() {
        match stream {
            Ok(stream) => {
                let acceptor = acceptor.clone();
                thread::spawn(move || {
                    let stream = acceptor.accept(stream).unwrap();
                    // 处理连接...
                });
            }
            Err(e) => eprintln!("Connection failed: {}", e),
        }
    }

    Ok(())
}
```

### 7. 版本特定 API

文档指出，"在针对一个版本的 OpenSSL 构建时，方法、常量甚至模块都会存在，但在针对另一个版本构建时则不会"，这需要对版本相关功能进行条件编译。

---

## 第三部分: 有用的 PDF 资源

1. **OpenSSL Tutorial PDF** (多伦多大学):
   - https://www.cs.toronto.edu/~arnold/427/19s/427_19S/tool/ssl/notes.pdf
   - 本教程演示了使用 openssl 在两方之间交换文件的一种方法

2. **RIP Tutorial OpenSSL PDF**:
   - https://riptutorial.com/Download/openssl.pdf

3. **OpenSSL Cookbook** (Feisty Duck):
   - https://www.feistyduck.com/books/openssl-cookbook/
   - 使用 OpenSSL 命令行进行配置和测试的权威指南
