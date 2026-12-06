![Preview](./preview.png)
# 辙隙启动器 · Between Discs (Tauri)

这是基于 Tauri 2 + Rust 的 Windows 桌面启动器。主界面不是社区网站，也不通过 iframe 加载远程 UI；Vite 生成的本地界面资源由 Tauri 嵌入 EXE，并通过 Tauri 本地应用协议加载。需要说明：Tauri 在 Windows 上仍使用系统 WebView2 渲染前端，这是 Tauri 的底层机制；窗口生命周期、登录、网络请求、实例管理和游戏进程均由 Tauri/Rust 管理。

## 当前已迁移

### 账号与社区
- 通过 Rust reqwest 异步客户端读取社区服务器、公告和轮播数据。
- 使用 Yggdrasil authenticate / refresh 接口登录与恢复会话。
- 通过 Windows DPAPI 加密保存会话令牌、原始登录名和自动重新认证凭据。
- 启动时先显示透明 Logo 动画窗口；主界面在后台恢复登录状态和首屏数据，完成后再切换显示。
- 自动登录成功后直接进入主页；首次登录或恢复失败才显示登录界面。
- 轮播图支持 HTTPS 图片、自动播放、手动切换和安全外链。
- 主界面左上角直接展示项目 Logo，不添加背景底托，以柔和投影突出图标。
- 禁用 WebView 的默认右键菜单、F5、Ctrl+R 和 Ctrl+S 浏览器默认操作。

### 服务器整合包与文件同步
- 使用 servers/{slug}/manifest 读取服务器当前发布的整合包，而不是维护一份与后台脱节的客户端文件列表。
- 将 manifest 的 mods 和 files 两部分合并成同一个实例同步清单。
- 按 Minecraft 版本、加载器与加载器版本建立服务器独立实例目录。
- 下载前按 SHA-1 和文件大小检查已有文件；支持并发下载、.part 临时文件、HTTP Range 断点续传与下载完成后的 SHA-1 校验。
- 只清理由启动器管理且未被玩家修改的过期文件；保留玩家自行添加或修改的文件。
- 拒绝非 HTTPS 下载地址、路径穿越、Windows 保留文件名和符号链接目标。
- 同步、运行库安装与启动进度通过 Tauri 事件传入界面；服务器卡片统一执行“启动游戏”完整流程。

游戏与生成文件统一保存在启动器 EXE 同目录的 .minecraft/ 下：公共 libraries、assets、runtime、versions 位于该目录内，服务器实例位于 .minecraft/instances/。旧版本曾保存在 Windows AppData 的 minecraft/ 会在首次启动游戏时安全合并迁移；文件冲突时保留旧目录。账号文件位于 .minecraft/account.dat。

### 启动器自身更新
- 从现有 release API 读取 SemVer 版本、下载地址、SHA-256 和更新说明。
- 下载 Windows EXE 时校验 HTTPS、文件大小及 SHA-256。
- 替换旧 EXE 前先运行新版预检；使用独立更新辅助进程等待旧进程退出。
- 新版启动后通过启动握手校验；启动失败会尝试恢复旧版本。
- 整合包同步期间禁止替换启动器，避免两个更新任务相互干扰。

服务端当前正式版版本必须高于本程序的 Cargo.toml 版本，才会触发更新。若服务端版本较旧，客户端不会降级。现有正式版下载路由不支持 HEAD/Range，因此更新器采用完整流式 GET；整合包文件同步则分别支持文件断点续传。

## 游戏准备与启动（1.2.4）
- 服务器按钮依次执行整合包同步、运行文件检查、Java 准备、加载器配置和游戏启动。
- 安装器按 Minecraft 元数据获取客户端、依赖库、资源索引和资源对象；BMCLAPI 优先，官方 HTTPS 源回退，并校验 SHA-1 / 文件大小。
- 支持原版、Fabric、Quilt，以及通过官方安装器处理 Forge / NeoForge 的基本流程。
- 服务器实例独立保存模组、配置和存档，公共 libraries / assets / runtime 由启动器共享。

### 原版、Java 与模组加载器下载（1.2.4）
- 默认「自动平衡」模式并行请求 BMCLAPI 与 Mojang 的版本清单，以首个返回有效清单的源作为本次安装首选源；后续每个文件仍保留另一个源作为回退，不会因单个镜像不可用而中断整个安装。
- 可通过进程环境变量 `BETWEENDISCS_DOWNLOAD_SOURCE=mirror` 或 `official` 强制首选 BMCLAPI 或 Mojang；不设置或设为 `auto` 时自动测速选择。所有下载仍只允许 HTTPS。
- 原版版本元数据、客户端 JAR、Java 运行时清单/文件、资源索引和资源对象均采用独立候选源。资源对象使用 BMCLAPI 的 `/assets/{SHA1前两位}/{SHA1}` 路径。
- 按 HMCL 的主机规则映射镜像：`libraries.minecraft.net` 对应 BMCLAPI `/libraries`；Forge/Fabric Maven 对应 `/maven`；Fabric 元数据对应 `/fabric-meta`；Mojang 元数据按原路径镜像。未知主机不会被擅自改写。
- Forge 安装器优先 BMCLAPI Maven、再回退官方 Maven；NeoForge 额外保留 ForgeCDN 作为候选；Fabric 使用 BMCLAPI 元数据和 Maven 镜像。Quilt 等没有经过验证的源继续使用官方地址。
- 下载并发默认按 CPU 逻辑核心数 ×4，最高 64 路，与 HMCL 当前 FetchTask 的并发策略接近；高级用户可通过 `BETWEENDISCS_DOWNLOAD_CONCURRENCY` 设置 1–64 路。所有普通文件和分段请求共用同一个全局信号量，不会因大文件分段而额外放大总连接数。
- 大于等于 64 MiB 的文件在服务端确认支持 HTTP Range 后，最多拆成 4 段并发下载；41 MiB 左右的原版客户端和较小资源默认保持单流，避免实测中分段连接开销反而拖慢下载。镜像忽略 Range、响应区间错误或分段失败时自动回退普通流式下载；断点分段按来源隔离并在合并后执行完整 SHA-1 / 文件大小校验。
- 网络超时、HTTP 408/425/429 和 5xx 使用指数退避重试；404/403、校验失败等不可恢复错误会尽早切换下一源。断点文件绑定原始下载 URL，切换源会清除旧源分片；恢复时核对 Content-Range 起始位置和总大小。支持读取 BMCLAPI `x-bmclapi-hash` 作为补充 SHA-1 校验，并继续执行清单 SHA-1 / 文件大小校验。
- Authlib Injector 1.2.8 优先从 BMCLAPI `/mirrors/authlib-injector` 下载，官方站作为回退，安装前校验 SHA-256。Windows Java Agent 参数会把 Rust 的 `\\?\\D:\\...` 扩展路径规范化为普通 DOS 路径；启动时并行准备认证元数据预取，成功则传入 Base64 元数据与 `authlibinjector.side=client`，预取不可用不会阻断正常 Agent 认证。

仍需真实账号和目标服务器完成端到端验证，重点检查各加载器的继承配置、原生库解压和不同 Minecraft 版本的启动参数。本地已有实例或整合包压缩包的独立导入界面还没有完成。

## 外观、角色皮肤与披风（1.2.2）
- 外观编辑器采用窗口内独立侧栏；全面编辑模式支持图层自由覆盖、拖动、位置、宽高、横纵缩放、旋转和图层前后调整。
- 背景素材保持唯一；透明装饰素材独立管理，最多 50 张。替换背景、移除装饰、清除图片或恢复默认时，先保存新预设，再由 Rust 物理删除不再被任何背景/装饰引用的文件；Rust 同时在加载和保存预设后执行孤立素材回收。
- 皮肤管理、上传、衣柜、披风和角色应用均由启动器本地界面发起，Rust 使用当前登录会话访问 Blessing Skin Server JSON / multipart 接口；不嵌入皮肤站网页、不读取站点 DOM。
- 公开材质卡片使用站点 /preview/{tid}?height=150 缩略图；本地 3D 预览由 skinview3d 在启动器 Canvas 中完成。读取原始 PNG 前，Rust 先访问执行私密权限检查的 /skinlib/show/{tid}，再获取 /texture/{tid} 元数据和 /textures/{hash} 文件；服务器决定公开材质、上传者私密材质和管理员可见范围。
- 私密材质不会生成可绕过权限的直接预览 URL。即使拿到材质 ID 或 hash，客户端也必须先通过当前登录会话的服务器权限检查；未授权时不会请求原始 PNG。
- 皮肤面板包含「我的皮肤 / 本地上传 / 披风 / 模型设置」标签；皮肤与披风分别提供衣柜和材质库。预览支持鼠标旋转、缩放、自动旋转、外搭层显示和视角重置。
- 选中本地皮肤或披风 PNG 后立即在本地 3D 模型预览，不会自动上传；只有点击「确认上传」才发起 multipart 请求。皮肤上传支持 Steve（64×64 或 64×32）/ Alex（64×64）、名称 UTF-8 字节限制、公开/私密选项、拖拽和上传进度；披风上传使用 type=cape、64×32 PNG、2 MB 限制，并支持公开/私密选项。
- Blessing 新上传成功的 code=0 已经自动加入衣柜，客户端不会再发送重复的入柜请求；相同文件返回 code=2 时，才验证材质权限并幂等加入衣柜。避免将“已经收藏”错误显示成上传失败。
- 披风支持独立列表、上传、公开库浏览、加入衣柜与应用到角色；角色接口明确发送 skin 或 cape 字段，3D 预览使用 viewer.loadCape()。
- 原始皮肤/披风 PNG 仅在材质属于当前账号衣柜时缓存；刷新时按服务端衣柜编号清理，缓存上限 64 MiB，退出登录清空。公开材质库浏览不落盘缓存。
- 外观素材保存在 Tauri AppData，通过 Asset Protocol 和 convertFileSrc 读取；导出预设使用系统保存文件对话框自选路径和文件名，导入使用系统打开文件对话框。
- 皮肤与外观入口保持纯文字、无背景底色和边框；浅色模式深色文字，深色/午夜模式浅色文字。
## 开发运行

需要 Node.js、Rust MSVC 工具链、Visual Studio C++ Build Tools 和 WebView2 Runtime。

开发命令：npm install；npm run tauri dev。

## 构建便携 EXE

构建命令：npm run build；npm run tauri build -- --no-bundle。

产物位于 src-tauri/target/release/betweendiscs-tauri.exe。

## 服务地址

默认社区 API：https://launcher.dzwmhyk.top/api.php

默认 Yggdrasil 服务：https://mcl.dzwmhyk.top/api/yggdrasil

可通过启动进程环境变量 BETWEENDISCS_API_URL、YGGDRASIL_SERVICE_URL 覆盖；远程 HTTP URL 会被拒绝。
