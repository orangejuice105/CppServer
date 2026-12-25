# CppServer

![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Linux%20%2F%20WSL-lightgrey.svg)
![I/O](https://img.shields.io/badge/I%2FO-epoll%20%28LT%29-green.svg)
![Protocol](https://img.shields.io/badge/Protocol-HTTP%2F1.1-orange.svg)

**CppServer** 是一个使用 C++17 编写、零第三方运行时依赖的 Linux 非阻塞 **HTTP/1.1 服务器**。服务端以单线程 **LT epoll** 事件循环驱动显式连接状态机（`Receiving` / `Sending` / `Draining`），通过 `signalfd` 将优雅退出纳入同一事件路径，并配套独立后台线程的异步滚动日志与链接期故障注入验收套件。

---

## 为什么做 CppServer

在构建轻量 Linux 网络服务时，常见实现通常在两类权衡之间取舍：

- **每连接一线程的阻塞模型**：代码直观，但在大量慢速或空闲连接下线程栈与上下文切换开销会迅速放大，连接超时、背压与优雅停机难以在同一控制面精确收口。
- **重型网络框架与全功能服务器（如 Boost.Asio、Nginx）**：抽象层级深、外部依赖多，底层的短读短写、`accept` 资源耗尽退避、半关闭清理（Draining）以及信号退出边界往往被框架屏蔽，不便于直接观测和针对性故障注入。

**CppServer** 用约 3,300 行完全自包含的 C++17 核心代码，在**零外部运行时依赖**（仅依赖 Linux 系统调用与 POSIX 线程库）的前提下聚焦三个工程目标：

1. **显式可控的连接生命周期**：基于 `steady_clock` 期限与三态有限状态机推进每次收发，完整处理分段请求头、部分发送、发送背压超时与有界 `Draining`。
2. **过载与异常下的确定性退避及优雅停机**：对 `accept` 错误分层分类并在资源耗尽或连续异常时暂停监听以保护存量连接；通过 `signalfd` 保证 `SIGINT` / `SIGTERM` 在有界等待窗口内收尾并释放全部文件描述符。
3. **全路径可复现验证**：结合真实回环网络、`_GLIBCXX_ASSERTIONS` + UBSan、链接期 `--wrap` 系统调用故障注入与子进程真实 `RLIMIT_NOFILE` 耗尽，将边缘错误处理固化为一条命令可重复执行的回归套件。

---

## 实际效果

- **全量 16 组自动化验收通过**（2026-11-16 回归快照，`full_acceptance=true`，详见 [tests/ACCEPT_BACKOFF_BASELINE.md](tests/ACCEPT_BACKOFF_BASELINE.md)）：覆盖 **122 项**原始 HTTP 字节用例、**39 项** `accept` 错误分类与退避恢复专项（含子进程 `RLIMIT_NOFILE=64` 真实耗尽并恢复）、**14 项**非阻塞收发与 `epoll` 状态切换检查、**8 项**致命错误 fd 泄漏验证、**3 项**日志时间降级检查，以及 1024 满额容量拒绝、真实 30s / 60s 期限超时与 `SIGINT` / `SIGTERM` 优雅退出。常规检查全程开启 `_GLIBCXX_ASSERTIONS` 与 UBSan（真实 fd 耗尽专项另采用独立 Release + assertions 构建），无编译警告与运行时诊断。
- **脱敏且可降级的异步日志**：正常请求日志剥离查询参数与请求头字段值（不落盘 `Authorization`、`Cookie` 等敏感字段）；`localtime_r` 失败时以 `[time-unavailable]` 占位并保留日志正文；磁盘写入或滚动失败时自动回退至 `stderr`。
- **本机短连接性能基线**（2026-11-15 快照，WSL2 Linux 6.6，AMD Ryzen 9 7940HX，`g++ 11.4.0` Release 构建，保留生产 `INFO` 异步文件日志、`listen` backlog=5 与单请求短连接策略；详见 [tests/RECOVERY_BASELINE.md](tests/RECOVERY_BASELINE.md) 与 [原始报告](tests/reports/epoll-performance-2026-11-15.json)）：

| 测试场景 | 并发连接数 | 两次成功 QPS 范围 | P50 延迟范围 | P99 延迟范围 | 峰值 RSS / 备注 |
| --- | ---: | ---: | ---: | ---: | --- |
| `GET /health` | 1 | 2,380 ~ 2,397 | 0.37 ~ 0.38 ms | 0.79 ~ 0.80 ms | 3.50 MiB |
| `GET /health` | 16 | 4,408 ~ 4,553 | 2.47 ~ 2.86 ms | 3.97 ~ 4.08 ms | 3.50 MiB |
| `GET /health` | 64 | 4,028 ~ 4,122 | 6.04 ~ 6.21 ms | 10.55 ~ 12.16 ms | 3.75 MiB |
| `GET /hello` | 64 | 4,062 ~ 4,128 | 6.60 ~ 6.86 ms | 11.00 ~ 11.50 ms | 3.75 MiB |
| 256 个空闲连接干扰 + `/health` | 64 | 3,961 ~ 4,105 | 6.57 ~ 6.64 ms | 11.76 ~ 11.98 ms | 3.50 ~ 3.75 MiB |
| 1024 个连接满额 + `/health` | 16 | 0（按预期拒绝） | — | — | 两次分别拒绝 20,930 / 20,219 次，释放名额后恢复 |

> **测量口径说明**：14 次正常负载共校验 **179,282 个完整响应**、请求错误为 **0**；全部 16 次测量日志丢弃数为 **0**（队列峰值最大 48 / 10,000），各场景结束后 fd 均恢复至基线 7，单核服务端 CPU 占用 48.66% ~ 65.64%。延迟计入建连、完整响应、服务端 FIN 与本地连接清理；客户端（Python `asyncio`）与服务端同机回环运行且当前 `listen` backlog 为 5，结果仅反映短时本机基线而非服务器极限容量。2026-11-16 补齐 `accept` 连续错误退避改动后尚未重测该性能基准。

---

## 核心架构与关键设计

```mermaid
flowchart TB
    Client["HTTP Clients (TCP 127.0.0.1:8080)"]
    Sig["SIGINT / SIGTERM"]

    subgraph MainThread["Main Thread (LT epoll Event Loop)"]
        SFD["signalfd (Non-blocking Shutdown Signal)"]
        EP["epoll_wait (100ms Tick + Deadline Scan)"]
        SRV["TcpServer (Accept Backoff / 1024 Cap / Shutdown)"]
        CONN["TcpConnection State Machine (Receiving / Sending / Draining)"]
        HTTP["HTTP Pipeline (Parser / Router / Response)"]

        SFD --> EP
        EP --> SRV
        SRV --> CONN
        CONN <--> HTTP
    end

    subgraph LogThread["Background Logger Thread"]
        LQ["Bounded Queue (10,000 msgs / Batch 100)"]
        LF["Async File Writer + Size Rotation (10 MiB x 3)"]
        LQ --> LF
    end

    Client <-->|"Non-blocking TCP"| SRV
    Sig --> SFD
    SRV -.->|"Async Log"| LQ
    CONN -.->|"Redacted Request Summary"| LQ
```

### 1. LT `epoll`、显式三态连接机与有界 `Draining`
- **连接推进与防截断**：监听与客户端 socket 均设为非阻塞，`connections` 按 fd 维护请求缓冲、响应缓冲、`sentBytes`、当前阶段与各项 `steady_clock` 截止时间。响应发完后不直接 `close()`，而是先执行 `shutdown(SHUT_WR)` 再切入 `Draining` 阶段，在 **100 ms 空闲 / 1 秒总时长 / 64 KiB 字节**三重预算内丢弃对端残留输入，尽可能避免内核直接回发 TCP RST 截断客户端尚未读完的响应，同时防止恶意或慢速对端无限占用连接槽位。
- **独立期限防慢速攻击**：`Receiving` 阶段同时受 30 秒空闲期限与 60 秒固定请求头总期限约束（总期限不随零碎数据延长），并设置 8 KiB 请求头与 4 KiB 请求目标上限（能在请求行收完前确认超限时提前返回 414）；`Sending` 阶段使用 `MSG_NOSIGNAL` 避免 `SIGPIPE`，30 秒无发送进展即直接释放连接，不在已发送片段后追加错误响应。

[![连接接入与 Receiving、Sending、Draining 状态流程图](docs/images/connection-lifecycle.png)](docs/images/connection-lifecycle.svg)

*(点击图片可查看矢量 SVG 原图)*

### 2. `accept` 错误分层、调用预算与资源耗尽退避
- **防止 LT 模式空转饿死存量连接**：若进程 fd 耗尽（`EMFILE` / `ENFILE`）或内核缓冲/内存不足（`ENOBUFS` / `ENOMEM`），或者持续触发可恢复错误，LT `epoll` 会在每次循环重复通知监听 fd 可读并占满 CPU。
- **预算与暂停恢复机制**：单次监听事件最多执行 **32 次 `accept`**（成功、失败与 `EINTR` 均计入）。瞬态网络/连接错误（如 `ECONNABORTED`、`ENETDOWN`、`EPROTO` 等）记录警告并跨事件累计，连续达 **32 次**或触发任一资源耗尽错误时，立即对监听 fd 执行 `EPOLL_CTL_DEL` 并暂停接收 **1 秒**（期间继续推进已有连接），到期后由事件循环重新登记监听；成功接收、`EAGAIN`/`EWOULDBLOCK` 或进入暂停后清零计数。未分类的致命错误（如 `EBADF`）或监听登记失败则进入致命清理路径，在函数返回前释放全部受管理客户端、监听与 epoll fd。
- **应用层容量保护与日志限频**：受管理连接数（含 `Receiving`/`Sending`/`Draining`）上限为 **1024**；超额连接在 `accept` 后、登记 `epoll` 前即刻关闭，拒绝警告仅在第 1 次及累计每 100 次输出，避免满载时刷爆日志队列。

### 3. `signalfd` 统一事件路径的确定性优雅退出
- **消除异步信号重入风险**：`main()` 在初始化日志线程之前调用 `pthread_sigmask` 屏蔽 `SIGINT` 与 `SIGTERM`（后台日志线程自动继承掩码），随后创建非阻塞 `signalfd` 并注册进同一个 `epoll`。
- **有界等待与确定性收尾**：读取到退出信号后，事件循环立即移除监听登记停止接入新连接（若已处于 `accept` 暂停态则不重复 `DEL` 且不再恢复），并设定一次性 **5 秒**退出期限（重复信号不延长）。等待期间继续推进已有连接，清空即提前收尾，超时则记录剩余数量并主动关闭；最终释放监听、epoll 与信号 fd，并在退出前经 `Logger` 析构等待后台线程刷完剩余队列。

### 4. 严格 HTTP/1.x 校验、异步滚动日志与链接期故障注入
- **协议校验与路由**：流式累积请求头至 `\r\n\r\n`，校验方法 token、原始目标字符与百分号编码，支持普通路径、`http` 绝对 URI、`CONNECT` 主机端口与 `OPTIONS *`；校验 `Host` 数量与格式（含方括号 IPv6）、`Content-Length` 与 `Transfer-Encoding` 语法及冲突，准确返回 `400` / `404` / `405`（附 `Allow: GET`） / `408` / `413` / `414` / `431` / `501` / `505`，并生成英文 UTC `Date`、`Content-Length` 与 `Connection: close`。
- **无侵入故障注入验证**：生产默认构建仅链接 `main` 与 `logger`；验收构建通过 `CPPSERVER_BUILD_EPOLL_TEST_TOOLS=ON` 与 `-Wl,--wrap=*` 链接期包装 `accept`、`recv`、`send`、`epoll_ctl`、`epoll_wait`、`close` 与 `localtime_r`，在不污染生产主路径的前提下精确验证各类系统调用失败分支。

<details>
<summary>展开查看：默认配置参数与核心模块速查</summary>

#### 默认运行参数（当前为源码内置默认值）

| 配置项 | 当前值 | 定义位置 |
| --- | --- | --- |
| 监听地址与端口 | `127.0.0.1:8080` | `src/tcp_server.cpp` |
| `listen` backlog | `5`（内核待接受队列，非总连接上限） | `src/tcp_server.cpp` |
| 应用层连接容量上限 | `1024`（覆盖 Receiving / Sending / Draining） | `src/tcp_server.cpp` |
| 容量拒绝告警限频 | 第 1 次及累计每 100 次记录 `WARN` | `src/tcp_server.cpp` |
| 优雅退出等待期限 | 首次退出信号起 `5 s`（重复信号不延长） | `src/tcp_server.cpp` |
| 单次 `epoll_wait` 最大事件数 / 超时 | `16` 条 / `100 ms` | `src/tcp_server.cpp` |
| 单次监听事件 `accept` 上限 | `32` 次（含成功、失败与 `EINTR`） | `src/tcp_server.cpp` |
| 连续可恢复 `accept` 错误阈值 / 暂停时长 | `32` 次（跨事件累计）/ 至少 `1 s` | `src/tcp_server.cpp` |
| 接收空闲期限 / 请求头总期限 | `30 s`（收数顺延）/ `60 s`（固定不顺延） | `src/tcp_connection.cpp`、`src/tcp_server.cpp` |
| 发送空闲期限 | `30 s`（部分发送成功后顺延） | `src/tcp_connection.cpp`、`src/tcp_server.cpp` |
| 清理阶段预算（空闲 / 总时长 / 字节） | `100 ms` / `1 s` / `64 KiB`（任一耗尽即结束） | `src/tcp_connection.cpp` |
| 请求头 / 请求目标 / 请求体上限 | `8192 B` / `4096 B` / `0 B` | `src/tcp_connection.cpp` |
| 日志最低级别 | `INFO`（`LoggerConfig` 默认 `DEBUG`，入口覆写） | `src/main.cpp` |
| 日志队列容量 / 消费批大小 / 文件滚动 | `10000` 条 / `100` 条 / 单文件 `10 MiB` 保留 3 个归档 | `include/logger.h` |

#### 核心模块分工

| 模块 | 职责 |
| --- | --- |
| `src/main.cpp` | 屏蔽退出信号、初始化日志器、创建并持有 `signalfd`、调用服务器入口 |
| `include/tcp_server.h`、`src/tcp_server.cpp` | 监听、`epoll` 事件循环、`accept` 退避、1024 容量限制、期限扫描、优雅退出与致命清理 |
| `include/tcp_connection.h`、`src/tcp_connection.cpp` | 连接三态推进、非阻塞收发、错误响应构造、期限检查与有界 `Draining` |
| `include/http_request.h`、`src/http_request.cpp` | 请求行与请求头解析、`Host` / `Content-Length` / `Transfer-Encoding` 严格校验 |
| `include/http_router.h`、`src/http_router.cpp` | 方法校验与路径分发（`/hello`、`/health`） |
| `include/http_response.h`、`src/http_response.cpp` | UTC `Date` 生成、状态行、响应头与正文组装 |
| `include/logger.h`、`src/logger.cpp` | 有界队列异步日志、时间降级占位、按大小滚动与 `stderr` 故障回退 |
| `tests/` | 16 组验收脚本、122 条 HTTP 原始字节用例、故障注入探针与 Release 压测脚本 |

</details>

---

## 快速开始

### 环境要求
- Linux / WSL，支持 C++17 的编译器（如 `g++ >= 11`），CMake >= 3.13，POSIX 线程库

### 编译与启动
```bash
git clone https://github.com/orangejuice105/CppServer.git
cd CppServer

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/main
```

### 接口验证
另开终端发送 HTTP/1.1 请求：

```bash
curl --http1.1 -i --max-time 3 http://127.0.0.1:8080/hello
curl --http1.1 -i --max-time 3 http://127.0.0.1:8080/health
curl --http1.1 -i --max-time 3 http://127.0.0.1:8080/missing
curl --http1.1 -i --max-time 3 'http://127.0.0.1:8080/hello?name=Tom'
```

| 路径 | 状态 | 响应正文 | 正文字节数 |
| --- | --- | --- | ---: |
| `/hello` | `200 OK` | `Hello,HTTP!\n` | 12 |
| `/health` | `200 OK` | `OK\n` | 3 |
| `/missing` | `404 Not Found` | `Not Found\n` | 10 |
| `/hello?name=Tom` | `200 OK` | `Hello,HTTP!\n` | 12 |

### 优雅退出与查看日志
在服务端终端按 `Ctrl+C` 或向进程发送 `SIGTERM` 即可触发优雅退出。日志默认相对于进程启动目录写入 `server.log`：

```bash
tail -n 30 server.log
```

日志记录时间（转换失败时显示 `[time-unavailable]`）、级别、线程 ID 与源码位置，正常请求摘要不记录查询参数与请求头值：

```text
方法=GET,路径=/hello,版本=HTTP/1.1,fd=7
```

---

## 测试与基准复现

验收与压测脚本仅依赖 Python 3 标准库，会在独立临时目录重新构建并使用临时回环端口，不干扰 `8080` 端口。由于 `capacity` 分组会同时持有 1024 条连接及额外描述符，运行全量验收前建议确认 `ulimit -Sn` 至少为 `2048`。

```bash
# 运行全部 16 组验收（默认开启 _GLIBCXX_ASSERTIONS + UBSan；含真实 30s/60s 超时等待，约 1~2 分钟）
python3 tests/run_epoll_checks.py --report tests/reports/epoll-latest.json

# 快速回归（跳过超时分组）或单独运行指定分组（报告中 full_acceptance 为 false）
python3 tests/run_epoll_checks.py --skip-timeouts
python3 tests/run_epoll_checks.py --only accept-recovery

# 运行独立 Release 短连接性能基线测量
python3 tests/run_epoll_benchmark.py --report tests/reports/epoll-performance-latest.json
```

> 仓库中 `thread_pool`（`src/thread_pool.cpp`）与 `nonblocking_recv`（`experiments/nonblocking_recv.cpp`）标记为 `EXCLUDE_FROM_ALL`，不参与默认构建；如需单独编译可执行 `cmake --build build --target thread_pool` 或 `--target nonblocking_recv`。

---

## 当前边界与非目标

为了保持网络内核清晰、状态边界可验证，当前版本刻意限定了如下范围：

- **HTTP 协议子集**：聚焦短连接 `GET` 文本服务与严格请求头校验，暂不支持非零长度请求正文、chunked 正文解码、成功语义的 `HEAD`、HTTP/1.1 Keep-Alive、Pipelining、静态文件服务与 TLS。
- **单线程事件循环与硬编码配置**：网络收发运行在单线程 LT `epoll` 循环中（未启用 ET 模式，也未接入线程池分发耗时业务）；监听地址、端口、backlog、连接容量与各项期限目前均为源码默认值，尚未提供命令行参数或配置文件入口。
- **系统限制与关闭语义边界**：应用层 1024 容量上限不能替代操作系统 fd 上限，`accept` 退避不会提高系统资源配额，也不保证等待队列中的客户端都能及时接入；优雅退出 5 秒窗口期间监听 socket 尚未关闭，内核已完成 TCP 握手的连接不会进入应用层处理；`Draining` 耗尽 1 秒或 64 KiB 预算时可能触发 TCP RST。
- **可观测性与验证边界**：请求摘要尚未包含响应状态码、处理耗时与独立于复用的连接 ID，日志丢弃数与队列峰值目前仅在测试探针导出而未由主进程定期上报；尚未开展 ThreadSanitizer、跨机长稳压测与生产容量标定。

---

## 文档索引

- [验收套件说明](tests/README.md) — 16 组功能检查覆盖范围、故障注入方式与测试边界
- [完整功能验收基线（2026-11-16）](tests/ACCEPT_BACKOFF_BASELINE.md) — 16 组全量验收及 39 项 `accept` 退避恢复记录（[原始 JSON](tests/reports/epoll-accept-backoff-2026-11-16.json)）
- [性能基线与恢复验证记录（2026-11-15）](tests/RECOVERY_BASELINE.md) — Release 短连接性能明细、CPU/RSS/fd 统计及 GCC 11 UBSan 与 fd 耗尽对照分析（[原始 JSON](tests/reports/epoll-performance-2026-11-15.json)）
- [历史阶段测试归档](tests/history/README.md) — 早期 Echo 与阻塞式 HTTP 阶段脚本说明
