# minio/internal 目录功能与实现原理

本文档说明 `minio/internal` 下各包的功能及实现原理。internal 包仅被 MinIO 自身引用，不对外暴露。

---

## 1. 总览

| 包名 | 功能概要 | 实现要点 |
|------|----------|----------|
| amztime | AWS/S3 时间格式 | ISO8601 解析与格式化 |
| arn | ARN 解析与构造 | 符合 AWS ARN 规范，用于 IAM/复制等 |
| auth | 认证基础类型 | AccessKey/SecretKey 生成、校验、常量长度限制，与 jwt 配合 |
| bpool | 字节缓冲池 | 有界 channel + reedsolomon 对齐分配 |
| bucket | 桶相关领域模型 | 子包：bandwidth、encryption、lifecycle、object/lock、replication、versioning |
| cachevalue | 带 TTL 的缓存值 | 泛型 Cache[T]，单次更新、可 NoWait/ReturnLastGood |
| color | 终端着色 | 控制台输出颜色 |
| config | 配置框架与子系统 | KVS、子系统和默认值、校验 |
| crypto | S3 服务端加密 | SSE-S3/SSE-C/SSE-KMS，DARE 封装对象密钥 |
| deadlineconn | 带超时的连接 | 包装 net.Conn 读写超时 |
| disk | 磁盘/文件系统 | 对齐块、DirectIO、Statfs、平台相关 |
| dsync | 分布式锁/同步 | 读写锁、多节点 REST 协商、续期与超时 |
| etag | S3 ETag | 单段/多段/MD5 与加密场景规则 |
| event | 事件与通知目标 | 事件结构、规则、多目标发送（Webhook/Kafka 等） |
| grid | 节点间 RPC | 单连接双向、WebSocket、消息合并与缓冲池 |
| handlers | HTTP 转发 | 反向代理、Header 重写、缓冲池 |
| hash | 校验和读取器 | 边读边校验，与期望值比对 |
| http | HTTP 服务封装 | 多地址监听、连接计数、超时常量 |
| init | 进程级初始化 | 设置 TZ=UTC |
| ioutil | IO 工具 | 读文件、DirectIO、限制读取等 |
| jwt | JWT 解析与校验 | 临时凭证、控制台等 |
| kms | KMS 客户端封装 | 对接 kms-go，Generate/Unseal 等 |
| lock | 本地文件锁 | flock，按平台实现 |
| logger | 日志与审计 | 级别、输出、审计 Webhook/Kafka |
| lsync | 本地同步原语 | 单机锁等 |
| mcontext | 请求上下文 | 追踪信息、AmzReqID 等 |
| mountinfo | 挂载信息 | 判断本地盘等 |
| net | 网络工具 | 通用 helpers |
| once | 一次性成功初始化 | 仅当 f() 成功才标记 done |
| pubsub | 发布订阅 | 泛型 PubSub、Mask 过滤、非阻塞 Publish |
| rest | REST 客户端基类 | 健康检查、重试、超时、节点间调用 |
| ringbuffer | 环形缓冲区 | 第三方实现，io.ReaderWriter |
| s3select | S3 Select | CSV/JSON 解析、SQL 执行 |
| store | 持久化队列/存储 | 泛型 Store[I]、Key、Target 发送 |

---

## 2. 各包功能与实现原理

### 2.1 amztime

- **功能**：AWS/S3 使用的 ISO8601 时间格式解析与输出。
- **实现**：`ISO8601Format(t)` 按固定格式（含毫秒/纳秒）格式化；`ISO8601Parse(iso8601)` 用多种 layout（含 RFC3339）尝试解析，避免 Go 浮点精度导致的格式问题。

### 2.2 auth

- **功能**：MinIO 凭证（AccessKey/SecretKey）的生成、校验与安全比较。
- **实现**：定义 AccessKey/SecretKey 最小与最大长度；提供随机生成、Base64 编码、常量时间比较（subtle.ConstantTimeCompare）等；与 internal/jwt 配合用于临时凭证等；被 cmd/iam 等引用。

### 2.3 arn

- **功能**：ARN（Amazon Resource Name）的表示与校验，用于 IAM 角色、复制目标等。
- **实现**：`ARN` 结构体包含 Partition、Service、Region、ResourceType、ResourceID；`NewIAMRoleARN` 校验 resourceID 正则后构造；`String()` 输出 `arn:partition:service:region:account-id:resourcetype/resourceid`（MinIO 中 account-id 为空）。

### 2.4 bpool

- **功能**：可复用的字节切片池，供 Erasure 编解码等高频分配场景使用。
- **实现**：`BytePoolCap` 使用有界 channel 存放 `[]byte`，指定 width（长度）和 capwidth（容量）；`Get`/`Put` 从 channel 取还；`Populate` 用 `reedsolomon.AllocAligned` 预分配对齐块并放入池中，减少运行时分配与碎片。

### 2.5 bucket（子包）

- **bandwidth**：桶级带宽限制。
- **encryption**：桶默认加密配置（SSE）的解析与校验。
- **lifecycle**：生命周期规则（Rule、Filter、Expiration、Transition、NoncurrentVersion*、DelMarkerExpiration）的 XML 解析、校验与评估（evaluator），供 cmd 层执行过期/转换。
- **object/lock**：对象锁、合规保留、合法保留等（WORM）相关类型与逻辑。
- **replication**：复制规则、目标、状态等，与 cmd 的 bucket-replication 配合。
- **versioning**：桶版本控制配置（Enabled/Suspended）的解析与状态。

### 2.6 cachevalue

- **功能**：带 TTL 的单一值缓存，需提供更新函数，适合“周期性拉取同一数据”的场景。
- **实现**：泛型 `Cache[T]`，持有 `updateFn func(ctx)(T, error)`、`ttl`、`Once`；`Get`/`GetWithCtx` 在未过期时直接返回缓存，过期时加锁调用 `updateFn` 并更新；支持 `NoWait`（过期后先返回旧值再后台刷新）和 `ReturnLastGood`（更新失败时仍返回上次成功值）。

### 2.7 config

- **功能**：MinIO 配置框架与各子系统的 KVS 定义、默认值、校验、历史与恢复。
- **实现**：顶层 `config` 包提供 ErrorConfig、默认 Key、SubSys 注册、环境变量解析等；子包如 `api`、`identity/ldap`、`identity/openid`、`notify`、`storageclass`、`heal`、`scanner`、`etcd`、`dns`、`ilm`、`batch`、`lambda` 等各自定义 KVS 键与默认值，并通过 `RegisterDefaultKVS` 等与 cmd 的 config 加载逻辑对接，驱动 API 行为、IAM、通知、存储类、修复、扫描等。

### 2.8 crypto

- **功能**：S3 服务端加密（SSE-S3、SSE-C、SSE-KMS）的密钥派生、密封与加解密。
- **实现**：见 `doc.go`：每个对象用随机 ObjectKey 加密；ObjectKey 用 KeyEncKey 密封后存元数据；KeyEncKey 由 IV + bucket/object 等通过 HMAC-SHA256 派生。SSE-C 用客户密钥；SSE-S3 用主密钥或 KMS（Generate/Unseal）。数据与密钥封装使用 DARE（如 sio），cmd 层在 PutObject/GetObject 中调用 crypto 做加解密与元数据读写。

### 2.9 dsync

- **功能**：分布式读写锁，供多节点间协调同一资源（如命名空间、对象）。
- **实现**：基于 REST 的 DRWMutex：多个锁节点，每个节点持有本地锁并参与投票；加锁/解锁通过 HTTP 调用各节点；支持超时、重试、退避；刷新（refresh）避免长时间占用导致过期；cmd 的 lock-rest-server/client 与 grid 的锁路径使用 dsync 实现跨节点互斥。

### 2.10 etag

- **功能**：S3 ETag 的生成与解析（单段 MD5、多段 `MD5(part-etags)-N`、加密场景等）。
- **实现**：包文档详细描述单段/多段/SSE 的 ETag 规则；提供从内容或元数据计算 ETag、解析多段格式、比较等，供 cmd 在 PutObject/CompleteMultipartUpload/GetObject 等路径中写入或校验 ETag。

### 2.11 event

- **功能**：S3 事件通知的数据结构与规则匹配、多目标发送。
- **实现**：`Event`、`Bucket`、`Object`、`Metadata` 等符合 S3 事件结构；`Config`、`Rule`、`FilterRule`、`RulesMap` 用于配置与匹配；`TargetList` 管理多个 `Target`，统计发送成功/失败；`event/target` 子包实现 Webhook、Kafka、Redis、NATS、MQTT、Elasticsearch、MySQL、PostgreSQL 等具体目标（各 target 实现 `Send(event)` 等接口），cmd 在对象操作后根据桶通知配置构造事件并投递到 TargetList。

### 2.12 grid

- **功能**：节点间单连接、双向、多路复用的 RPC 通道，替代部分多连接 REST 调用以降低延迟与连接数。
- **实现**：基于 WebSocket（gobwas/ws）的单一长连接；请求/响应通过消息 ID 关联；支持流式；内部缓冲池（bpool）复用 buffer；支持 ping/超时与断开检测；cmd 将部分存储与锁接口注册为 grid handler，节点间优先走 grid 再 fallback 到 REST。

### 2.13 handlers

- **功能**：HTTP 反向代理与请求转发。
- **实现**：`Forwarder` 使用 `RoundTripper` 转发请求；可重写 Host、错误处理与日志；内部 `headerRewriter` 修改请求头；使用 bpool 做 buffer 复用；用于控制台到后端、站点复制转发等场景。

### 2.14 hash

- **功能**：在读取流的同时计算并校验校验和（如 MD5、SHA256）。
- **实现**：`Checker` 包装 `io.ReadCloser`，内部 `hash.Hash` 对读取内容累加；读至 EOF 或 Close 时与 `want` 比对，不一致返回 `ErrInvalidChecksum`；配合 `ioutil.HardLimitReader` 限制长度，供 GetObject 等校验 x-amz-checksum-*。

### 2.15 http

- **功能**：扩展的 HTTP Server，多地址监听、连接与超时管理。
- **实现**：`Server` 内嵌 `http.Server`，增加 `Addrs`、`TCPOptions`、`listener`、`requestCount`；`Init` 创建统一 listener 并在多个地址上 serve；支持优雅关闭与请求计数；`DefaultIdleTimeout`、`DefaultReadHeaderTimeout` 等供 cmd 设置全局 HTTP 超时。

### 2.16 init

- **功能**：进程启动时的一次性环境设置。
- **实现**：`init()` 中 `os.Setenv("TZ", "UTC")`，保证所有时间处理使用 UTC，避免时区导致的元数据不一致。

### 2.17 ioutil

- **功能**：读文件、带长度限制的 Reader、DirectIO 等 IO 工具。
- **实现**：`ReadFileWithFileInfo` 等封装 `os.Open`/`OpenFile`；`OpenFileDirectIO` 委托 `disk` 做对齐 DirectIO；`HardLimitReader` 限制读取长度；供 xl-storage、bitrot 等使用。

### 2.18 jwt

- **功能**：JWT 的解析与校验，用于临时凭证、控制台登录等。
- **实现**：解析 JWT、校验签名与过期时间，提取 claims；与 IAM/STS 集成，供 API 认证与 Admin 控制台。

### 2.19 kms

- **功能**：对 KMS 服务的封装，用于 SSE-S3 的密钥生成与解封。
- **实现**：封装 `github.com/minio/kms-go/kms`，提供 List、Create、Delete、GenerateKey、DecryptKey 等；支持多 KMS 端点与状态查询；cmd 的 SSE-S3 路径在加密时调用 Generate，解密时调用 Unseal，并配合 crypto 包使用。

### 2.20 lock

- **功能**：单机文件级锁（flock）。
- **实现**：`lockedOpenFile` 根据打开模式选 `LOCK_SH`/`LOCK_EX`，`syscall.Flock` 加锁；支持阻塞与非阻塞；Windows 等有单独实现或 stub，供本地元数据文件、format 等互斥访问。

### 2.21 logger

- **功能**：统一日志与审计输出，支持级别、匿名化、JSON、Webhook/Kafka 等。
- **实现**：按级别（Fatal/Warning/Error/Event/Info）输出到 stderr 或自定义 Writer；支持 JSON 格式与匿名模式（HighwayHash 脱敏）；审计通过 Webhook/Kafka 等发送；与 cmd 的 `logger.AuditLog`、`ReqInfo` 等配合，贯穿请求生命周期。

### 2.22 mcontext

- **功能**：在请求 context 中携带追踪与审计相关信息。
- **实现**：`TraceCtxt` 包含 RequestRecorder、ResponseRecorder、FuncName、AmzReqID；通过 `ContextTraceKey` 存入 `context.Context`，供 HTTP 中间件与 logger 使用，便于链路追踪与审计。

### 2.23 once

- **功能**：仅当初始化函数返回 nil 时才标记“已完成”的 Once。
- **实现**：类似 `sync.Once`，但 `Do(f func() error)` / `DoWithContext(ctx, f)` 只有在 `f()` 返回 nil 时才 `atomic.StoreUint32(&l.done, 1)`；失败时下次仍会重试，适合“必须成功才视为初始化完成”的场景。

### 2.24 pubsub

- **功能**：进程内发布订阅，支持按类型 Mask 和 filter 函数过滤。
- **实现**：泛型 `PubSub[T, M]`，`Sub` 持有 channel、Mask 与可选 filter；`Publish(item)` 对匹配的订阅者做非阻塞 send（避免阻塞发布者）；`Subscribe` 注册订阅并可限制最大订阅数；用于配置变更、事件广播等。

### 2.25 rest

- **功能**：节点间 REST 调用的通用客户端（健康检测、重试、超时）。
- **实现**：`Client` 持有一个 HTTP 客户端、目标 URL、健康检查函数；支持连接状态（online/offline/closed）、LastConn；请求可带超时与重试；`NetworkError` 区分网络错误与业务错误；cmd 的 storage-rest-client、peer-rest-client 等基于此与对端通信。

### 2.26 store

- **功能**：持久化队列/键值存储抽象，用于需“先落盘再异步发送”的事件或任务。
- **实现**：泛型 `Store[I]` 提供 Put/Get/GetMultiple/List/Del 等；`Key` 表示存储键（含扩展名、压缩标志）；`Target` 接口 `SendFromStore(key)` 从 store 取出并发送；支持批量 Put、重试；可用于通知失败重试、复制 MRF 等。

### 2.27 s3select

- **功能**：S3 Select 的实现，即对对象内容做 SQL 查询（CSV/JSON 等）。
- **实现**：子包 `csv`、`json` 解析记录；`sql` 解析并执行 SQL；从 GetObject 流式读取并返回匹配行；cmd 的 SelectObjectContentHandler 调用此包，对桶内对象执行 Select 请求。

### 2.28 disk

- **功能**：磁盘空间信息、对齐分配、DirectIO、平台相关系统调用。
- **实现**：`GetInfo` 通过 Statfs 获取目录所在文件系统的 Total/Free/Files；`AlignedBlock` 等提供对齐内存块（供 DirectIO）；`OpenFileDirectIO` 等按平台使用 O_DIRECT 或等价方式；不同 OS 有 `stat_linux.go`、`stat_bsd.go`、`disk_unix.go` 等，供 xl-storage 与 Erasure 编码使用。

### 2.29 deadlineconn、mountinfo、net、color、lsync、ringbuffer

- **deadlineconn**：包装 `net.Conn`，为 Read/Write 设置 deadline，避免长时间阻塞。
- **mountinfo**：解析 `/proc/mounts` 等判断挂载点，用于区分本地盘与网络盘（如 Windows 有单独实现）。
- **net**：通用网络工具函数（如解析、检测等）。
- **color**：终端输出着色（如 Error 红色、Info 绿色），可全局关闭。
- **lsync**：单机锁/同步原语，与 dsync 的“本地部分”或单节点模式配合。
- **ringbuffer**：第三方环形缓冲区，实现 io.ReaderWriter，用于流式缓冲等。

---

## 3. 与 cmd 的协作关系（简要）

- **config**：cmd 的 config 加载与 Admin 配置 API 调用 config 的 KVS 与子系统。
- **crypto / kms**：cmd 的 PutObject/GetObject 在读写对象时调用 crypto 与 kms 完成 SSE。
- **event / event/target**：cmd 在对象/桶操作后根据桶通知配置构造 event 并交给 TargetList 发送到各 target。
- **bucket/lifecycle、replication、versioning、encryption、object/lock**：cmd 的桶元数据与后台任务解析并执行生命周期、复制、版本、加密与对象锁策略。
- **dsync、lock、grid、rest**：cmd 的 lock-rest、storage-rest、grid 等使用 dsync 做分布式锁，用 rest 与 grid 做节点间 RPC。
- **logger、mcontext**：cmd 的中间件与 handler 设置 mcontext、记录 logger 与 AuditLog。
- **hash、etag、ioutil、disk、bpool**：cmd 的 xl-storage、object 读写、Erasure 编解码等使用这些工具。
- **cachevalue、once、pubsub**：cmd 中多处用 cachevalue 缓存配置或状态、用 once 做延迟初始化、用 pubsub 广播配置或事件。
- **http、handlers**：cmd 使用 http.Server 启动服务，在需要时使用 handlers.Forwarder 做反向代理。
- **arn、amztime**：cmd 的 IAM、复制、API 响应中使用 ARN 与时间格式。
- **store**：用于需持久化队列的通知或复制重试等场景。
- **s3select**：cmd 的 SelectObjectContent 请求由 s3select 执行。
- **jwt**：cmd 的 STS 与控制台认证使用 jwt 解析与校验。

---

## 4. 小结

`internal` 目录提供的是**与业务无直接绑定的基础设施与领域模型**：时间/ARN、缓冲池/缓存/once、加解密/KMS、锁（本地与分布式）、事件与通知、配置框架、日志与审计、HTTP/REST/Grid、IO/磁盘/校验和、ETag、S3 Select、发布订阅与持久化队列等。cmd 层在此基础上实现 S3/Admin API、Erasure 存储、复制与生命周期等；各包职责清晰，通过接口与泛型复用，便于测试与扩展。
