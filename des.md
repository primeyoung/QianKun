# AnimeFlow — 完整开发技术规格与实施手册

> 版本：V1.1  
> 项目类型：Windows 本地桌面应用  
> 产品定位：个人动漫资源发现、下载与媒体管理工作台  
> 核心技术：Tauri 2 + Vue 3 + TypeScript + Rust + SQLite  
> UI 设计参考：unslop  
> 开发资源原则：优先使用国内可访问的可靠镜像  
> 核心调整：下载器优先，网盘最后开发

---

# 目录

1. 项目概述
2. 产品目标与功能优先级
3. 核心业务流程
4. 技术架构
5. 技术选型
6. 项目目录结构
7. 功能模块设计
8. 资源站管理
9. 搜索与资源解析引擎
10. 统一下载管理系统
11. qBittorrent 适配器
12. aria2 适配器
13. 迅雷适配器（条件性开发）
14. 网盘管理（最后阶段）
15. 媒体库管理
16. 数据库设计
17. 前后端通信规范
18. UI/UX 设计规范
19. 国内镜像与开发资源
20. Windows 环境部署
21. 安全与合规要求
22. 日志与异常恢复
23. 测试与验收
24. 开发阶段与实施计划
25. 打包、安装与升级
26. 后续扩展规划
27. 项目开发约束
28. 参考资源

---

# 1. 项目概述

## 1.1 项目背景

获取动漫资源通常需要经历：

1. 搜索动漫。
2. 在资源站寻找资源。
3. 查看资源详情。
4. 判断资源是否有效。
5. 获取磁力链接、BT 种子或普通下载链接。
6. 选择合适的下载器。
7. 监控下载任务。
8. 整理本地文件。

这些操作分散在资源站、浏览器、下载器和网盘之间。

AnimeFlow 的目标是将上述流程整合到一个 Windows 本地桌面工作台。

## 1.2 产品定位

AnimeFlow 是一个以资源发现和下载管理为核心的个人工作台。

核心定位：

- 多资源站统一搜索。
- 资源信息标准化。
- 磁力、BT、普通下载链接统一管理。
- 多下载器统一接入。
- 下载任务统一监控。
- 本地媒体文件统一管理。
- 网盘作为后续扩展能力。

## 1.3 产品原则

| 原则 | 要求 |
|---|---|
| 本地化 | Windows 本地运行 |
| 轻量化 | 不引入不必要的服务器 |
| 下载优先 | 下载器是核心模块 |
| 统一入口 | 不同下载来源使用统一任务系统 |
| 多引擎 | 支持 qBittorrent、aria2，预留迅雷 |
| 可扩展 | 下载器和资源站采用 Adapter |
| 稳定性 | 任务状态持久化、异常可恢复 |
| 安全性 | 凭据安全存储，不绕过平台安全限制 |
| 视觉质量 | 现代 Web 风格、毛玻璃、精致动效 |

## 1.4 运行环境

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 10 / 11 |
| 架构 | x64 优先 |
| 桌面框架 | Tauri 2 |
| 前端 | Vue 3 |
| 后端 | Rust |
| 数据库 | SQLite |
| 网络 | 搜索、下载及平台接口需要网络 |
| 部署 | 独立 Windows 安装包 |
| 服务端 | V1 不需要独立服务器 |

---

# 2. 产品目标与功能优先级

## 2.1 总体功能优先级

| 优先级 | 模块 | 说明 |
|---|---|---|
| P0 | 基础框架 | Tauri、Vue、Rust、SQLite |
| P0 | UI 系统 | 主框架、设计系统、核心页面 |
| P0 | 资源站管理 | 内置和自定义资源站 |
| P0 | 资源搜索 | 多资源站并行搜索 |
| P0 | 资源解析 | 获取资源详情和下载信息 |
| P0 | 统一下载管理 | 统一管理所有下载任务 |
| P0 | qBittorrent | 第一优先级下载器 |
| P0 | aria2 | 第二优先级下载器 |
| P0 | 磁力支持 | Magnet URI |
| P0 | BT 支持 | .torrent 文件及 BT 任务 |
| P0 | 普通链接 | HTTP / HTTPS 下载 |
| P0 | 收藏管理 | 收藏动漫和资源 |
| P1 | 媒体库 | 本地文件扫描和管理 |
| P1 | 自动化 | 搜索、任务同步和规则调度 |
| P2 | 迅雷 | 有成熟集成方案再开发 |
| P3 | 网盘 | 百度、夸克、阿里、天翼 |

**核心开发顺序：资源发现 → 统一下载系统 → qBittorrent → aria2 → 媒体库 → 自动化 → 迅雷评估 → 网盘。**

## 2.2 下载功能范围

AnimeFlow 必须支持以下三类下载输入。

| 输入类型 | 识别方式 | 主要用途 |
|---|---|---|
| 磁力链接 | magnet:?xt= | BT 资源下载 |
| BT 种子 | .torrent 文件 | BT 资源下载 |
| 普通链接 | HTTP / HTTPS | 文件直链下载 |

下载器能力规划：

| 下载器 | 磁力 | BT 种子 | HTTP / HTTPS | 优先级 |
|---|---|---|---|---|
| qBittorrent | 支持 | 支持 | 支持 | 第一 |
| aria2 | 支持 | 支持 | 支持 | 第二 |
| 迅雷 | 以实际成熟接口为准 | 以实际成熟接口为准 | 以实际成熟接口为准 | 第三 |
| 网盘 | 不默认支持 | 不默认支持 | 视官方能力而定 | 最后 |

具体支持情况必须以对应下载器版本和接口测试为准。

## 2.3 下载器选择原则

用户可以在设置中选择：

- 默认下载器。
- 磁力默认下载器。
- BT 默认下载器。
- 普通链接默认下载器。

首版默认策略：

```text
磁力链接：
qBittorrent 优先
aria2 备用

BT 种子：
qBittorrent 优先
aria2 备用

HTTP / HTTPS：
aria2 优先
qBittorrent 备用

迅雷：
暂不作为默认下载器
```

用户可以手动更换下载器。

不能因为某个下载器连接失败，就直接认定资源无效。

---

# 3. 核心业务流程

## 3.1 资源发现流程

```mermaid
flowchart TD
    A[打开 AnimeFlow] --> B[搜索动漫名称]
    B --> C[读取启用的资源站]
    C --> D[并行搜索]
    D --> E[结果标准化]
    E --> F[去重与排序]
    F --> G[资源列表]
    G --> H[查看资源详情]
    H --> I[检测资源信息]
    I --> J[保存资源]
    J --> K[选择下载方式]
```

## 3.2 统一下载流程

```mermaid
flowchart TD
    A[选择资源] --> B[识别下载信息]
    B --> C{下载类型}
    C -->|磁力链接| D[Magnet]
    C -->|BT 文件| E[Torrent]
    C -->|普通链接| F[HTTP/HTTPS]
    D --> G[下载器选择]
    E --> G
    F --> G
    G --> H[qBittorrent]
    G --> I[aria2]
    G --> J[迅雷 预留]
    H --> K[统一任务管理]
    I --> K
    J --> K
    K --> L[进度同步]
    L --> M[下载完成]
    M --> N[媒体库登记]
```

## 3.3 下载任务恢复流程

```mermaid
flowchart TD
    A[应用启动] --> B[读取本地任务]
    B --> C[连接各下载器]
    C --> D[查询外部任务]
    D --> E[比对任务 ID]
    E --> F{任务是否存在}
    F -->|是| G[同步状态]
    F -->|否| H[标记异常或待恢复]
    G --> I[更新数据库]
    H --> I
```

---

# 4. 技术架构

## 4.1 总体架构

采用 Tauri 2 桌面应用架构。

```mermaid
flowchart TB
    subgraph UI[Vue 3 前端]
        A[工作台]
        B[资源发现]
        C[收藏管理]
        D[下载任务]
        E[媒体库]
        F[设置中心]
    end

    subgraph APP[Rust 应用核心]
        G[Application Layer]
        H[Search Engine]
        I[Source Manager]
        J[Parser Engine]
        K[Download Manager]
        L[Media Library]
        M[Task Scheduler]
    end

    subgraph ADAPTER[适配器层]
        N[qBittorrent Adapter]
        O[aria2 Adapter]
        P[迅雷 Adapter]
        Q[Cloud Drive Adapter]
        R[Source Adapter]
    end

    subgraph INFRA[基础设施]
        S[SQLite]
        T[HTTP Client]
        U[文件系统]
        V[日志系统]
    end

    UI --> G
    G --> H
    G --> I
    G --> J
    G --> K
    G --> L
    G --> M

    H --> R
    K --> N
    K --> O
    K --> P
    K --> Q
    G --> S
    I --> T
    J --> T
    L --> U
    G --> V
```

## 4.2 分层职责

### Vue 前端

- 页面和组件。
- 用户交互。
- 搜索和筛选。
- 下载任务展示。
- 进度和状态展示。
- 设置管理。
- 动效和主题。

### Rust 后端

- 业务逻辑。
- 资源站请求和解析。
- 资源标准化。
- 下载器调度。
- 下载任务持久化。
- 文件管理。
- SQLite。
- 日志和异常处理。

### Adapter 适配层

每种下载器独立实现。

核心业务只调用统一接口，不直接依赖具体下载器。

---

# 5. 技术选型

## 5.1 前端

| 技术 | 用途 |
|---|---|
| Tauri 2 | 桌面应用 |
| Vue 3 | 前端框架 |
| TypeScript | 类型安全 |
| Vite | 构建 |
| Pinia | 状态管理 |
| Vue Router | 路由 |
| Tailwind CSS | 样式 |
| Reka UI | 基础交互组件 |
| Lucide Vue Next | 图标 |
| VueUse Motion | 动效 |
| ECharts | 数据展示 |

## 5.2 后端

| 技术 | 用途 |
|---|---|
| Rust | 核心业务 |
| Tokio | 异步运行 |
| Reqwest | HTTP |
| Scraper | HTML 解析 |
| Serde | 序列化 |
| SQLx | SQLite |
| Tracing | 日志 |
| Thiserror | 错误处理 |
| Keyring | 凭据管理 |
| Notify | 文件监听 |

## 5.3 下载器

| 下载器 | 接口 |
|---|---|
| qBittorrent | Web API |
| aria2 | JSON-RPC |
| 迅雷 | 仅评估官方或成熟公开集成方案 |
| 网盘 | 官方开放 API |

不自行实现 BT 协议，不自行开发下载引擎。

---

# 6. 项目目录结构

```text
AnimeFlow/
│
├─ frontend/
│  ├─ public/
│  └─ src/
│     ├─ assets/
│     ├─ components/
│     │  ├─ common/
│     │  ├─ layout/
│     │  ├─ anime/
│     │  ├─ resource/
│     │  └─ download/
│     ├─ layouts/
│     ├─ pages/
│     │  ├─ dashboard/
│     │  ├─ discovery/
│     │  ├─ favorites/
│     │  ├─ downloads/
│     │  ├─ library/
│     │  └─ settings/
│     ├─ stores/
│     ├─ composables/
│     ├─ services/
│     ├─ router/
│     ├─ styles/
│     ├─ types/
│     └─ utils/
│
├─ src-tauri/
│  ├─ capabilities/
│  ├─ icons/
│  ├─ migrations/
│  └─ src/
│     ├─ main.rs
│     ├─ lib.rs
│     ├─ commands/
│     ├─ application/
│     ├─ domain/
│     ├─ infrastructure/
│     ├─ adapters/
│     │  ├─ sources/
│     │  ├─ downloaders/
│     │  │  ├─ qbittorrent/
│     │  │  ├─ aria2/
│     │  │  └─ thunder/
│     │  └─ cloud_drives/
│     ├─ database/
│     ├─ scheduler/
│     ├─ events/
│     ├─ security/
│     └─ utils/
│
├─ docs/
│  ├─ ARCHITECTURE.md
│  ├─ DATABASE.md
│  ├─ DOWNLOAD_ADAPTER.md
│  ├─ SOURCE_ADAPTER.md
│  ├─ DESIGN_SYSTEM.md
│  ├─ UI_GUIDELINES.md
│  ├─ MIRROR_GUIDE.md
│  └─ DEVELOPMENT.md
│
├─ scripts/
│  ├─ check-env.ps1
│  ├─ setup-dev.ps1
│  └─ build-release.ps1
│
├─ .agents/
│  └─ skills/
│     └─ unslop/
│
├─ .cargo/
│  └─ config.toml
│
├─ .gitignore
├─ AGENTS.md
├─ README.md
└─ LICENSE
```

---

# 7. 功能模块设计

## 7.1 工作台 Dashboard

展示：

- 资源总数。
- 已收藏动漫。
- 正在下载任务。
- 已完成任务。
- 最近搜索。
- 最近收藏。
- 下载器连接状态。
- 资源站状态。

统计数据来自 SQLite。

下载进度通过事件更新，不需要整个页面频繁刷新。

## 7.2 动漫管理

功能：

- 添加动漫。
- 编辑动漫。
- 设置封面。
- 设置标签。
- 收藏和取消收藏。
- 查看关联资源。
- 查看下载历史。

## 7.3 资源发现

功能：

- 关键词搜索。
- 多资源站并行搜索。
- 资源站筛选。
- 分辨率筛选。
- 文件大小筛选。
- 发布时间排序。
- 资源详情。
- 资源有效性检测。
- 收藏资源。

## 7.4 下载管理

这是项目核心模块。

功能：

- 粘贴磁力链接。
- 导入 BT 种子文件。
- 输入普通下载链接。
- 从资源站直接提交下载。
- 选择下载器。
- 设置下载目录。
- 设置任务名称。
- 暂停和恢复。
- 删除任务。
- 查询进度。
- 查看速度。
- 查看错误。
- 任务恢复。
- 下载完成通知。

## 7.5 媒体库

功能：

- 设置媒体目录。
- 扫描文件。
- 识别视频和字幕。
- 关联动漫。
- 显示文件信息。
- 显示文件路径。
- 检查文件是否存在。

默认只索引文件，不自动移动或删除。

## 7.6 设置中心

分类：

- 常规设置。
- 资源站设置。
- 下载器设置。
- 下载路径设置。
- 自动化设置。
- 媒体库设置。
- 外观设置。
- 数据管理。
- 日志与诊断。
- 网盘设置（后续开放）。

---

# 8. 资源站管理

## 8.1 资源站类型

| 类型 | 实现方式 |
|---|---|
| 官方 API | API Adapter |
| RSS | RSS Adapter |
| 开放网页 | HTML Adapter |
| 用户自定义 | Config Adapter |

优先级：

1. 官方 API。
2. RSS。
3. 明确允许访问的网页。
4. 用户自定义配置。

## 8.2 统一适配器

```rust
#[async_trait]
pub trait SourceAdapter: Send + Sync {
    async fn search(
        &self,
        keyword: &str,
    ) -> Result<Vec<ResourceItem>, SourceError>;

    async fn get_detail(
        &self,
        resource_id: &str,
    ) -> Result<ResourceDetail, SourceError>;

    async fn check_availability(
        &self,
        resource_id: &str,
    ) -> Result<AvailabilityResult, SourceError>;
}
```

## 8.3 资源站状态

```text
UNKNOWN
ONLINE
SLOW
UNAVAILABLE
DISABLED
ERROR
```

不能只通过 HTTP 200 判断资源站功能正常。

---

# 9. 搜索与资源解析引擎

## 9.1 搜索流程

```mermaid
flowchart TD
    A[输入关键词] --> B[搜索服务]
    B --> C[读取资源站]
    C --> D[并发搜索]
    D --> E[数据标准化]
    E --> F[结果去重]
    F --> G[排序]
    G --> H[展示结果]
```

## 9.2 统一资源模型

所有来源必须转换为统一数据结构：

```rust
pub struct ResourceItem {
    pub id: String,
    pub source_id: String,
    pub title: String,
    pub detail_url: Option<String>,
    pub download_options: Vec<DownloadSource>,
    pub file_size: Option<u64>,
    pub resolution: Option<String>,
    pub release_group: Option<String>,
    pub publish_time: Option<String>,
}
```

## 9.3 下载来源类型

```rust
pub enum DownloadSource {
    Magnet {
        uri: String,
    },
    TorrentFile {
        file_path: String,
    },
    TorrentUrl {
        url: String,
    },
    HttpUrl {
        url: String,
    },
    HttpsUrl {
        url: String,
    },
}
```

设计要求：

- 一个资源可以有多个下载来源。
- 一个资源可以同时包含磁力和种子文件。
- 普通链接与 BT 来源分开识别。
- 记录下载来源所属资源站。
- 不同来源不能错误合并。

## 9.4 资源有效性检测

状态：

```text
UNKNOWN
PAGE_REACHABLE
DETAIL_AVAILABLE
DOWNLOAD_INFO_AVAILABLE
BT_METADATA_AVAILABLE
CLIENT_TASK_CREATED
TRANSFERRING
UNAVAILABLE
ERROR
```

检测成功必须以实际结果为准。

不能把网页可访问等同于下载成功。

---

# 10. 统一下载管理系统

## 10.1 设计目标

统一管理所有下载器。

上层业务不需要关心任务具体由 qBittorrent 还是 aria2 执行。

下载器只是执行任务的引擎。

## 10.2 下载器接口

```rust
#[async_trait]
pub trait DownloadAdapter: Send + Sync {
    async fn test_connection(
        &self,
    ) -> Result<ConnectionStatus, DownloadError>;

    async fn add_task(
        &self,
        request: DownloadRequest,
    ) -> Result<ExternalTask, DownloadError>;

    async fn get_task(
        &self,
        task_id: &str,
    ) -> Result<DownloadTaskStatus, DownloadError>;

    async fn list_tasks(
        &self,
    ) -> Result<Vec<DownloadTaskStatus>, DownloadError>;

    async fn pause_task(
        &self,
        task_id: &str,
    ) -> Result<(), DownloadError>;

    async fn resume_task(
        &self,
        task_id: &str,
    ) -> Result<(), DownloadError>;

    async fn remove_task(
        &self,
        task_id: &str,
        delete_files: bool,
    ) -> Result<(), DownloadError>;
}
```

实际实现中，不支持的操作应返回明确的 Unsupported 错误。

## 10.3 统一下载请求

```rust
pub struct DownloadRequest {
    pub source: DownloadSource,
    pub download_type: DownloadType,
    pub save_path: String,
    pub file_name: Option<String>,
    pub downloader_id: String,
    pub category: Option<String>,
}
```

## 10.4 下载类型

```text
MAGNET
TORRENT_FILE
TORRENT_URL
HTTP
HTTPS
```

## 10.5 下载器能力声明

```rust
pub struct DownloaderCapabilities {
    pub supports_magnet: bool,
    pub supports_torrent_file: bool,
    pub supports_torrent_url: bool,
    pub supports_http: bool,
    pub supports_https: bool,
    pub supports_pause: bool,
    pub supports_resume: bool,
    pub supports_remove: bool,
    pub supports_speed_limit: bool,
    pub supports_task_query: bool,
}
```

前端根据能力显示操作。

## 10.6 下载器选择规则

优先级可以按用户设置调整。

默认：

```text
MAGNET:
1. qBittorrent
2. aria2

TORRENT_FILE:
1. qBittorrent
2. aria2

TORRENT_URL:
1. qBittorrent
2. aria2

HTTP / HTTPS:
1. aria2
2. qBittorrent
```

如果默认下载器不可用：

- 显示连接错误。
- 允许用户选择其他下载器。
- 不自动将任务判定为资源失效。
- 是否自动切换由用户设置决定。

## 10.7 统一任务状态

```text
PENDING
QUEUED
METADATA_DOWNLOADING
DOWNLOADING
PAUSED
COMPLETED
ERROR
CANCE
