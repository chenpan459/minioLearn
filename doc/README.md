# MinIO 学习文档

本目录存放对 `minio` 源码的分析与架构文档。

## 文档列表

| 文档 | 说明 |
|------|------|
| [minio-architecture.md](./minio-architecture.md) | MinIO 代码架构分析：目录结构、启动流程、HTTP 路由、ObjectLayer/StorageAPI 抽象、internal 包说明、关键文件索引与数据流 |
| [cmd-package-features-and-implementation.md](./cmd-package-features-and-implementation.md) | **minio/cmd 包**功能与实现：CLI、路由、S3/Admin API、ObjectLayer/StorageAPI、IAM、配置、复制/生命周期/分层、修复/扫描、批处理、典型实现模式与文件索引 |
| [internal-packages-features-and-implementation.md](./internal-packages-features-and-implementation.md) | **minio/internal 目录**功能与实现原理：各子包（amztime、arn、bpool、bucket、cachevalue、config、crypto、dsync、event、grid、hash、http、kms、logger、rest、store、s3select 等）的职责、实现要点及与 cmd 的协作关系 |
| [concurrency-and-performance.md](./concurrency-and-performance.md) | **多并发与高性能**：HTTP 多监听与请求并发、Erasure 并行读写、对象级 NSLock、缓冲池与 DirectIO/readahead、Grid 单连接多路复用、Worker 与可调配置 |
| [disk-io-modes.md](./disk-io-modes.md) | **磁盘读写方式**：对象数据写用 Direct I/O（O_DIRECT）+ 对齐缓冲 + Fdatasync，读与元数据用普通 I/O；平台与配置条件说明 |

## 源码路径

- 分析对象：`minio/`（即项目下的 minio 子目录）
- 入口：`minio/main.go` → `cmd.Main()`
- 核心包：`minio/cmd`（业务与 API）、`minio/internal`（内部共享库）
