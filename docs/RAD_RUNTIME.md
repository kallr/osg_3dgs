# RAD 运行参数

[返回 README](../README.MD)

## 快速设置

在启动进程前设置环境变量。默认移动和静止都以 **250 万点**为目标，驻留预算为 **6291456 个槽**，默认页大小下对应 **96 页**。静止 350 ms 后可批量加载，最多累计 32 块再遍历，单次更新的应用上限仍为 2 块。点数、页数和加载速度是不同限制：即使没有缺页请求，仍可能因页面预算不足而保留粗层。

从仓库根目录运行以下 PowerShell 示例，将模型路径换成自己的文件。移动时只绘制至多 60 万点，停稳后恢复默认细节：

```powershell
$env:OSG_3DGS_RAD_MOVING_MAX_ACTIVE = '600000'
.\build\bin\osg_gaussian_draw.exe .\examples\A.rad
$env:OSG_3DGS_RAD_MOVING_MAX_ACTIVE = $null
```

如果设置了固定预算 `OSG_3DGS_RAD_MAX_ACTIVE`，先清除它，否则移动和静止预算都不会生效。

## 驻留页与点数预算

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OSG_3DGS_RAD_MAX_RESIDENT` | `6291456` | 驻留槽预算，范围 65536–8388608；按页大小向上取整推导页数 |
| `OSG_3DGS_RAD_SPARK_PAGE_SIZE` | `65536` | 每页槽数，范围 1024–262144；在上限内会自动提高到足以容纳最大分块 |
| `OSG_3DGS_RAD_SPARK_PAGES` | 自动 | 默认至少 16 页；显式设置可覆盖推导的页数，范围 16–2048。增大会增加内存和显存占用 |
| `OSG_3DGS_RAD_MAX_ACTIVE` | 未设置 | 显式设置后固定移动和静止两种状态的点数预算，范围 `10000`–`4000000`；优先于下面两个预算参数；未设置时默认移动和静止均为 250 万 |
| `OSG_3DGS_RAD_MOVING_MAX_ACTIVE` | `2500000` | 移动预算，范围 `10000`–静止预算；设为 `600000` 恢复之前的自适应降细节模式，减少移动时的排序/渲染负载；固定 `MAX_ACTIVE` 优先 |
| `OSG_3DGS_RAD_IDLE_MAX_ACTIVE` | `2500000` | 静止细化点数目标，范围 `600000`–`4000000`；设置固定 `MAX_ACTIVE` 后此参数不生效 |
| `OSG_3DGS_RAD_IDLE_DELAY_MS` | `350` | 静止批量加载的等待时间，范围 `0`–`5000` ms；移动预算小于静止预算时也控制升预算时机。默认两者相同，细节无需等此延迟才开始选择 |

## 视口权重与统计

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OSG_3DGS_RAD_VIEWPORT_WEIGHT` | `0.1` | 完全屏外节点的最低细化权重，范围 `0.01`–`1`；保留粗层覆盖，边缘大节点保持原优先级。设 `1` 恢复原圆锥优先级；非对称/正交投影及 GPU 位移等路径自动回退 |
| `OSG_3DGS_RAD_VIEWPORT_STATS` | 关闭 | 设 `1` 在后台遍历完成后统计点中心位于屏内、屏外和背后的数量；会增加诊断扫描，不等同于完整高斯椭圆的可见数量 |

## 分块加载与后台准备

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OSG_3DGS_RAD_INITIAL_CHUNKS` | `1` | 初始同步加载 chunk 数量，通常保持 root chunk 即可 |
| `OSG_3DGS_RAD_LOAD_CHUNKS_PER_UPDATE` | `2` | 每次更新最多应用的分块数，范围 0–4；在 CPU sort 压力较高或 active 很大时内部还会自动收缩到 `1` |
| `OSG_3DGS_RAD_IDLE_LOAD_BATCH` | `32` | 静止时累计加载最多 32 个已请求分块再遍历 LOD；每帧上传上限不变，视角变化、队列耗尽或缓存阻塞会提前结束批次。范围 `1`–`32`，设为 `16` 恢复之前批次，设为 `1` 每轮上传后遍历 |
| `OSG_3DGS_RAD_SYNC_PREPARE` | `0` | 默认后台解压、转换及打包；设为 `1` 在主线程准备数据做对照。GPU 驻留预算不变，后台准备会额外占用 CPU 内存 |
| `OSG_3DGS_RAD_PREPARE_WORKERS` | `2` | 后台读取、解压、转换及打包的并发数，范围 `1`–`3`；同步准备模式默认 `1`，设 `1` 对照单线程 |
| `OSG_3DGS_RAD_READY_CHUNKS` | `4` | 就绪页加当前有效准备任务的容量，范围 `1`–`8`；同步准备模式默认 `8`。A.rad 从 2 增至 4 约增加 60 MiB 准备数据容量 |
| `OSG_3DGS_RAD_RETARGET_ON_STOP` | `1` | 稳定 80 ms 后取消一次旧视角任务，让当前视角尽早开始；连续移动不反复取消。会失去该任务未发布的预加载信息，最终恢复并非每次更快；设 `0` 恢复等待旧任务 |

## 页面回收与遍历优化

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OSG_3DGS_RAD_ACTIVE_PAGE_SUMMARY` | `1` | 后台标准遍历同时记录实际 active 页集合；提交版本和驻留版本一致时复用，避免主线程全量索引扫描。旧显示页仍独立保护；设 `0` 对照原扫描路径 |
| `OSG_3DGS_RAD_CLEAR_EVICTED_POINTS` | `0` | 分页回收默认只使槽映射/元数据失效，随后由新页覆盖点数据；设 `1` 恢复整页 CPU 点清空作对照。未映射槽内容无效，不能以透明度判断是否驻留 |
| `OSG_3DGS_RAD_RESUME_TRAVERSAL` | `0` | 实验性缺页前缀续算；严格校验视角、参数和依赖页后跳过已完成工作。局部遍历更快，但完整刷新收益尚不稳定，默认关闭 |
| `OSG_3DGS_RAD_TERMINAL_RANGES` | `0` | 实验性按连续页范围合并叶节点查询；选点结果一致，微测有局部收益，真实完整刷新尚无稳定改善 |
| `OSG_3DGS_RAD_WAIT_SORT_HANDOFF` | `1` | 部分页面已上传但剩余页被旧显示占用时，等待已请求的 CPU 排序交接后继续上传，避免无效遍历；视角、预算或投影变化退出等待，设 `0` 对照旧调度 |
| `OSG_3DGS_RAD_SYNC_LOD` | `0` | 默认后台遍历；设为 `1` 用同步遍历做对照诊断 |
| `OSG_3DGS_RAD_PRIORITY_CACHE` | `1` | 复用同相机、同页面的 LOD 优先级，减少静止细化的重复计算；96 页最多额外约 30 MiB CPU 内存，设 `0` 关闭；选点及最终画质不变 |
| `OSG_3DGS_RAD_LOD_COMPACT_RECORDS` | `1`（RAD） | LOD 评分读取 32 字节紧凑节点记录，减少完整 Gaussian 的 CPU 缓存访问；96 页约增加 192 MiB CPU 记录内存；设 `0` 回退完整点记录路径，选点及最终画质不变 |
| `OSG_3DGS_RAD_FOUR_ARY_HEAP` | `1` | 标准 LOD 使用四叉优先队列，设 `0` 对照旧二叉堆；同优先级节点的选择顺序可能不同 |
| `OSG_3DGS_RAD_BYPASS_TERMINAL_HEAP` | `1` | 已有页面优先级覆盖的有限分数叶节点直接进入结果，避免无意义堆操作；设 `0` 关闭，点数和页面预算不变 |
| `OSG_3DGS_RAD_SCORING_CACHE` | `0` | 实验性按需评分输入缓存，记录位置、大小和静态支持半径；96 页额外约 126 MiB CPU 内存，比原 192 MiB 更小，但真实恢复收益仍不稳定，默认关闭 |

## 细节层级与活动点更新

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OSG_3DGS_RAD_LOD_LEVEL` | `0.786` | 用户级 LOD；数值越大细化阈值越小，实际细节仍受点数和页面预算限制 |
| `OSG_3DGS_RAD_LOD_QUALITY` | 未设置（默认级别对应 `0.08`） | 兼容旧脚本的底层 pixel-scale 阈值乘子；设置后优先于 `OSG_3DGS_RAD_LOD_LEVEL`。数值越小质量越高/加载越多，数值越大速度越高/更粗糙 |
| `OSG_3DGS_RAD_ACTIVE_STABLE_FRAMES` | `GPU sort 默认 5` / 其他 `4` | 小变化候选等待实际渲染帧数，期间保留已完成结果，不重复全量遍历；相机或数据改变则作废候选 |
| `OSG_3DGS_RAD_ACTIVE_MIN_CHANGE_ABS` | `8192` | RAD active-set 绝对变化阈值；超过后立即 commit |
| `OSG_3DGS_RAD_ACTIVE_MIN_CHANGE_FRAC` | `GPU sort 默认 0.08` / 其他 `0.04` | RAD active-set 相对变化阈值；按当前 active 数量计算，超过后立即 commit |

## 排序

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OSG_3DGS_MIN_SORT_INTERVAL_MS` | `RAD 默认 8` / 其他 `0` | 最小排序间隔（毫秒）；RAD 默认启用轻度节流，避免相机微动时每帧都重排几十万 splat |
| `OSG_3DGS_RAD_DISABLE_SORT` | 未设置 | 设为 `1` 时禁用 RAD sort，直接按 active order 绘制 |
| `OSG_3DGS_RAD_FORCE_CPU_SORT` | 未设置 | 设为 `1` 时强制 CPU sort；当前默认即后台 CPU radix sort |
| `OSG_3DGS_SORT_RADIAL` | RAD `1`，普通格式 `0` | RAD 默认与 Spark 一致，按相机距离排序透明高斯；设为 `0` 切回视线深度排序 |
| `OSG_3DGS_RAD_ENABLE_GPU_SORT` | 未设置 | 设为 `1` 尝试实验性 GPU sort，容量上限 `524288`，不适合默认 250 万点细化预算 |

## 着色与数据编码

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OSG_3DGS_RAD_DISABLE_SH` | 未设置 | 默认启用 RAD SH（当 `maxSh > 0` 时）；设为 `1` 后禁用 RAD SH 以提高交互性能 |
| `OSG_3DGS_SUPPORT_RADIUS_SCALE` | RAD `1.0`，普通格式 `0.9` | splat 支撑半径缩放 |
| `OSG_3DGS_MAX_SCREEN_RADIUS` | RAD `512`，普通格式 `40` | 单个 splat 最大屏幕半径 |
| `OSG_3DGS_BLUR_AMOUNT` | `0.3` | Spark 风格 2D covariance anti-alias blur，降低可提高局部清晰度 |
| `OSG_3DGS_MIN_ALPHA` | `0.5/255` | fragment discard 的最小 alpha 阈值 |
| `OSG_3DGS_ENABLE_BLUR_COMPENSATION` | RAD 默认开 | 非 RAD 可用该变量开启 Spark blur compensation |
| `OSG_3DGS_SPARK_RADIUS_CLAMP` | RAD 默认开 | 非 RAD 可用该变量开启 Spark 风格半径 clamp |
| `OSG_3DGS_LOD_INFLATE` | 默认关 | 设为 `1` 开启 LOD opacity inflate |
| `OSG_3DGS_PACKED_ENCODING` | RAD 分页默认 `2` | `2` 为 ExtSplat，保留 F32 中心；`1` 为 PackedSplat；`0` 为普通模型默认布局，RAD 分页时会改用 `1` |

## 实验路径与限制

- RAD 的 GPU 排序上限为 524288 点，超出时会截断绘制数量。若仅想降低负载，优先调节点数预算。Tile raster 需要同时开启 `OSG_3DGS_RAD_ENABLE_GPU_SORT=1`、`OSG_3DGS_ENABLE_TILE_BINNING=1`、`OSG_3DGS_ENABLE_TILE_RASTER=1`，并部署所需着色器。
- 着色器 Splat Edit 位移与 GUI 点删除是两种操作。前者改变四边形中心，但排序仍使用原位置，改变深度关系时可能产生混合误差。
- RAD 读取器只解析预期的头部字段及属性编码；不能把任意带 `.rad` 后缀的文件视为兼容模型。
