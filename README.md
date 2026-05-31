# HGDB Rust 驱动

基于 [rust-postgres](https://github.com/rust-postgres/rust-postgres) 扩展的 [瀚高数据库（HGDB）](https://www.highgo.com/) Rust 语言驱动。

HGDB 是在 PostgreSQL 基础上开发的国产数据库，在保持与 PostgreSQL 完全兼容的同时，增加了 **SM3 国密哈希认证**（认证类型码 `13`）。本驱动在 rust-postgres 的基础上，仅扩展了 SM3 认证支持，其余所有功能（SQL 语法、数据类型、连接池、事务等）完全复用上游实现。

---

## 功能特性

| 特性 | 状态 |
|------|------|
| HGDB SM3 国密认证 | ✅ |
| 标准 PostgreSQL 认证（MD5、SCRAM-SHA-256、明文等） | ✅ |
| 同步/异步双 API | ✅ |
| 参数化查询与预编译语句 | ✅ |
| 事务支持（BEGIN / COMMIT / ROLLBACK / SAVEPOINT） | ✅ |
| COPY 协议（导入/导出） | ✅ |
| LISTEN/NOTIFY 异步通知 | ✅ |
| TLS/SSL 加密连接 | ✅ |
| 连接池兼容（deadpool-postgres、bb8-postgres 等） | ✅ |

---

## 与 rust-postgres 的关系

本项目是 rust-postgres 的一个下游扩展，而非完整重写。修改范围极小：

| 层级 | Crate | 修改内容 |
|------|-------|----------|
| 协议层 | `postgres-protocol` | 新增 `sm3_hash()` 函数；新增 `AuthenticationSm3Password` 消息解析 |
| 异步客户端 | `tokio-postgres` | 在认证流程中新增 SM3 分支处理 |
| 同步客户端 | `postgres` | 无需修改（包装异步客户端） |
| 类型系统 | `postgres-types` | 无需修改 |
| 派生宏 | `postgres-derive` | 无需修改 |

这意味着：
- **PostgreSQL 用户**可以直接使用本驱动连接标准 PostgreSQL，完全兼容。
- **HGDB 用户**可以获得 SM3 认证支持，同时享受 PostgreSQL 驱动的全部生态。

---

## 引入驱动

在 `Cargo.toml` 中添加依赖：

### 同步 API（推荐入门使用）

```toml
[dependencies]
postgres = { git = "https://github.com/Owen-Tsai/hgdb-driver-rust.git" }
```

### 异步 API

```toml
[dependencies]
tokio-postgres = { git = "https://github.com/Owen-Tsai/hgdb-driver-rust.git" }
tokio = { version = "1", features = ["full"] }
```

### 可选 Feature

本驱动继承了 rust-postgres 的所有可选 feature：

```toml
[dependencies]
postgres = { git = "https://github.com/Owen-Tsai/hgdb-driver-rust.git", features = ["with-chrono-0_4", "with-uuid-1"] }
```

| Feature | 说明 |
|---------|------|
| `with-chrono-0_4` | 支持 `chrono` 日期时间类型 |
| `with-uuid-1` | 支持 `uuid` 类型 |
| `with-serde_json-1` | 支持 `serde_json::Value` 类型 |
| `with-time-0_3` | 支持 `time` crate 日期时间类型 |
| `with-geo-types-0_7` | 支持 `geo-types` 几何类型 |
| `array-impls` | 数组类型的 `ToSql`/`FromSql` 实现 |

---

## 快速开始

### 同步 API

使用 `postgres` crate，通过连接字符串直接连接 HGDB：

```rust
use postgres::{Client, NoTls};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut client = Client::connect(
        "host=127.0.0.1 port=5866 user=hgdb_user password=hgdb_pass dbname=hgdb_db sslmode=disable",
        NoTls,
    )?;

    // 执行查询
    for row in client.query("SELECT id, name FROM users", &[])? {
        let id: i32 = row.get(0);
        let name: &str = row.get(1);
        println!("id={}, name={}", id, name);
    }

    // 参数化查询
    let id = 42i64;
    let row = client.query_one("SELECT name FROM users WHERE id = $1", &[&id])?;
    let name: &str = row.get(0);
    println!("name = {}", name);

    // 写入数据
    client.execute(
        "INSERT INTO users (id, name) VALUES ($1, $2)",
        &[&100i64, &"Alice"],
    )?;

    Ok(())
}
```

### 异步 API

使用 `tokio-postgres` crate：

```rust
use tokio_postgres::{NoTls, Error};

#[tokio::main]
async fn main() -> Result<(), Error> {
    // 建立连接
    let (client, connection) = tokio_postgres::connect(
        "host=127.0.0.1 port=5866 user=hgdb_user password=hgdb_pass dbname=hgdb_db sslmode=disable",
        NoTls,
    ).await?;

    // connection 对象负责实际的数据库通信，需要单独 spawn
    tokio::spawn(async move {
        if let Err(e) = connection.await {
            eprintln!("connection error: {}", e);
        }
    });

    // 执行查询
    let rows = client.query("SELECT id, name FROM users", &[]).await?;
    for row in rows {
        let id: i32 = row.get(0);
        let name: &str = row.get(1);
        println!("id={}, name={}", id, name);
    }

    Ok(())
}
```

### 使用 `Config` 构建连接

```rust
use tokio_postgres::Config;
use std::str::FromStr;

// 方式一：解析连接字符串
let config = Config::from_str("host=127.0.0.1 port=5866 user=hgdb_user password=hgdb_pass dbname=hgdb_db")?;

// 方式二：程序化构建
let mut config = Config::new();
config.host("127.0.0.1");
config.port(5866);
config.user("hgdb_user");
config.password("hgdb_pass");
config.dbname("hgdb_db");
```

---

## 连接字符串

连接字符串格式与 libpq / rust-postgres 一致：

```
host=<host> port=<port> user=<user> password=<password> dbname=<database> [sslmode=<mode>]
```

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `host` | 服务器地址 | `localhost` |
| `port` | 服务器端口 | `5432` |
| `user` | 用户名 | 当前系统用户名 |
| `password` | 密码 | — |
| `dbname` / `database` | 数据库名 | 与用户名相同 |
| `sslmode` | SSL 模式 (`disable` / `prefer` / `require`) | `prefer` |
| `connect_timeout` | 连接超时（秒） | 无限制 |
| `application_name` | 应用名称 | — |

---

## 支持的数据类型

本驱动支持所有 PostgreSQL/HGDB 标准数据类型，通过 Rust 类型映射：

| HGDB / PostgreSQL 类型 | Rust 类型 |
|------------------------|-----------|
| `BOOLEAN` | `bool` |
| `SMALLINT` | `i16` |
| `INTEGER` | `i32` |
| `BIGINT` | `i64` |
| `REAL` | `f32` |
| `DOUBLE PRECISION` | `f64` |
| `TEXT` / `VARCHAR` | `String` / `&str` |
| `BYTEA` | `Vec<u8>` / `&[u8]` |
| `TIMESTAMP` / `TIMESTAMPTZ` | `time::PrimitiveDateTime` / `time::OffsetDateTime` (需开启 `with-time-0_3`) |
| `UUID` | `uuid::Uuid` (需开启 `with-uuid-1`) |
| `JSON` / `JSONB` | `serde_json::Value` (需开启 `with-serde_json-1`) |
| `ARRAY` | `Vec<T>` / `&[T]` |
| 自定义枚举 | 通过 `postgres_types::FromSql` / `ToSql` 派生 |
