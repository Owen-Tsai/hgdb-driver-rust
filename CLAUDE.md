# hgdb-driver-rust

瀚高数据库（HGDB）是在 PostgreSQL 基础上开发的国产数据库，增加了 SM3 加密等特性。

本项目的目的，是为 HGDB 开发 rust 语言的数据库驱动。

## References

在`/references`目录下，包含你可以参考的 HGDB 驱动实现：

- `go-impl`：GO 语言的实现版本。驱动模块基于`github.com/lib/pq`进行了修改。
- `nodejs-impl`：Node.js 的实现版本。

在实现 rust 版本的驱动时，你可以扩展自[rust-postgres](https://github.com/rust-postgres/rust-postgres)包，就像 go 语言实现那样。

## Goals

目标：实现 rust 语言的 HGDB 驱动。

实现的驱动应当对`TEST.md`中的所有 case 得到正确的结果。
