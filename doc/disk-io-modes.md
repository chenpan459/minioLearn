# MinIO 磁盘读写方式

本文档说明 MinIO 读写本地硬盘时采用的方式（普通 I/O 与 Direct I/O），以及何时使用哪种方式。

---

## 1. 结论概览

| 场景 | 读/写 | 使用方式 | 说明 |
|------|--------|----------|------|
| **对象数据文件写入**（CreateFile，且开启 O_DIRECT） | 写 | **Direct I/O（O_DIRECT）** + 对齐缓冲 | 绕过页缓存，对齐 4KB，写完后 Fdatasync |
| **对象数据文件写入**（未开启 O_DIRECT 或平台不支持） | 写 | **普通 `os.OpenFile` + `io.CopyBuffer`** | 走内核页缓存 |
| **对象数据文件读取**（ReadFile / ReadFileStream） | 读 | **普通 `os.OpenFile` + `ReadAt`/流式读** | 始终走页缓存，不使用 O_DIRECT |
| **元数据文件**（xl.meta 等）读写 | 读/写 | **普通 `os.OpenFile`** | 小文件、随机访问，用普通 I/O |
| **AppendFile**（修复等） | 写 | **普通 `openFileSync`（O_APPEND）** | 显式不用 O_DIRECT，避免对齐写逻辑 |
| **启动时检测盘是否支持 O_DIRECT** | 写 | **Direct I/O 试写** | 用 `openFileDirect` 写一块对齐缓冲 |

---

## 2. 写盘方式

### 2.1 对象数据写入：CreateFile → writeAllDirect

- **入口**：`cmd/xl-storage.go` 中 `CreateFile` 最终调用 `writeAllDirect`。
- **是否用 Direct I/O**：由下面三个条件同时满足决定：
  - `globalAPIConfig.odirectEnabled()` 为 true（配置里开启，且未 `disable_odirect`）；
  - 该盘 `s.oDirect` 为 true（启动时检测到该盘支持 O_DIRECT）；
  - `fileSize > 0`。

**当使用 Direct I/O 时：**

1. **打开文件**：`disk.OpenFileDirectIO(path, flags, 0o666)`  
   - Linux（且非 Windows/Darwin/OpenBSD/Plan9）：使用 `github.com/ncw/directio`，底层带 **O_DIRECT**，绕过内核页缓存。  
   - Windows / Darwin / OpenBSD 等：`internal/disk/directio_unsupported.go` 中 `OpenFileDirectIO` 退化为普通 `os.OpenFile`，无 O_DIRECT。

2. **缓冲**：从对齐池取缓冲（小文件用 `ODirectPoolSmall` 32KB，否则 `ODirectPoolLarge` 1MB），池由 `disk.AlignedBlock` 分配（支持 O_DIRECT 的平台为 4KB 对齐）。

3. **写入**：`xioutil.CopyAligned(w, r, alignedBuf, fileSize, w)`  
   - 按块从 `r` 读到对齐缓冲，再写入已用 O_DIRECT 打开的 `w`；  
   - 若最后一块长度不对齐 4KB，会先对对齐部分写，再临时 `DisableDirectIO` 写剩余部分，避免未对齐导致错误。

4. **落盘**：写完后调用 `disk.Fdatasync(w)`（Linux 为 `fdatasync()`），再 `w.Close()`，保证数据落盘且不刷不必要的元数据。

**当不使用 Direct I/O 时：**

- 使用普通 `OpenFile(filePath, flags, 0o666)`（即 `os.OpenFile`），用 `io.CopyBuffer(w, r, buf)` 写入，走内核页缓存。

### 2.2 追加写入：AppendFile

- **用途**：主要用于修复等场景，写旧格式对象。
- **实现**：`openFileSync` → `openFile` → 普通 `OpenFile`，带 **O_CREATE | O_APPEND | O_WRONLY**，然后 `w.Write(buf)`。
- **说明**：注释写明“Not doing O_DIRECT here to avoid the code that does buffer aligned writes”，即**一律使用普通 I/O**，不做对齐写。

### 2.3 元数据写入（xl.meta、临时文件等）

- 通过 `writeAllInternal` / `writeAllMeta` 等写小文件，使用普通 `OpenFile` + 写缓冲，不使用 O_DIRECT。

---

## 3. 读盘方式

### 3.1 对象数据读取：ReadFile

- **打开**：`OpenFile(filePath, readMode, 0o666)`，即**普通 `os.OpenFile`**，不带 O_DIRECT。
- **读取**：  
  - 无校验时：`file.ReadAt(buffer, offset)`；  
  - 有 BitrotVerifier 时：先 `io.Copy(h, LimitReader(file, offset))` 跳过 offset 前内容并参与校验，再 `io.ReadFull(file, buffer)` 读满 buffer，最后继续读剩余并校验。
- **结论**：对象数据读取**始终走内核页缓存**，不使用 Direct I/O。

### 3.2 流式读取：ReadFileStream

- 使用普通 `OpenFile` 打开，返回 `io.ReadCloser`，按需读流；同样**不用 O_DIRECT**。

### 3.3 元数据读取（xl.meta 等）

- `readMetadataWithDMTime`、`readAllDataWithDMTime` 等均使用普通 `OpenFile` + `readXLMetaNoData` 或读入内存，**普通 I/O**。

---

## 4. 平台与对齐

### 4.1 Direct I/O 支持

- **支持 O_DIRECT**：Linux（且构建标签非 windows、darwin、openbsd、plan9）使用 `internal/disk/directio_unix.go`，内部用 `github.com/ncw/directio`。  
- **不支持**：Windows、Darwin、OpenBSD、Plan9 使用 `directio_unsupported.go`，`OpenFileDirectIO` 等同于 `os.OpenFile`，`AlignedBlock` 为普通 `make([]byte, blockSize)`。

### 4.2 对齐要求

- Direct I/O 要求缓冲区和偏移按块大小对齐（通常 4KB）。  
- `internal/ioutil` 中 `DirectioAlignSize = 4096`；`CopyAligned` 按 4KB 对齐写入，尾部不足 4KB 时先关掉 O_DIRECT 再写剩余部分。

### 4.3 持久化

- 写完成后用 **Fdatasync**（Linux 上 `fdatasync`）刷数据到磁盘，不强制刷 atime/mtime 等元数据，减少 I/O。

---

## 5. 小结

- **写对象数据**：在配置开启且盘支持时，用 **O_DIRECT + 对齐缓冲 + CopyAligned + Fdatasync**；否则用**普通 `os.OpenFile` + `io.CopyBuffer`**。  
- **读对象数据与元数据**：一律**普通 `os.OpenFile` + ReadAt/流式读**，不采用 Direct I/O。  
- **追加与元数据小文件**：全部**普通 I/O**。  
- **平台**：仅 Linux 上真正使用 O_DIRECT；其他平台“Direct” 接口会退化为普通文件 I/O。
