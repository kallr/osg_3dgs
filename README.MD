# OSG 3D Gaussian Splatting 渲染器

本项目把高斯模型的加载、渲染和点编辑封装在 C++17 静态库 `osg_3dgs_core` 中。已有 OSG 应用可以直接链接 `osg_3dgs::core`，入口是 [GaussianModel.h](include/osg_3dgs/GaussianModel.h)。`osg_gaussian_draw` 是使用同一接口的 Qt5 测试查看器。

| 输入 | 读取方式 | 编辑与导出 |
| --- | --- | --- |
| `.ply` | 3DGS PLY，优先 GaussForge，失败后尝试 miniply | 可选点、删除、撤销、另存为 PLY |
| `.splat` | GaussForge 或本地 32 字节记录读取器；固定颜色，无高阶 SH | 同上 |
| `.ksplat` | GaussForge | 同上 |
| `.spz` | GaussForge + SPZ 解码器，需要 zlib | 同上 |
| `.rad` | Spark RAD，按视角选择层级并流式加载，需要 zlib | 只读 |

## 编译与启动

当前 [CMakeLists.txt](CMakeLists.txt) 按 Windows 的 `.lib` 名称链接 OSG。准备支持 C++17 的 MSVC、CMake（工程最低 3.12）、OpenGL 开发库和 OpenSceneGraph。运行渲染器需要支持 GLSL 430 的 OpenGL 4.3 环境。OSG、Qt 和应用的目标架构、Debug/Release 配置应匹配。

| CMake 选项 | 默认 | 作用 |
| --- | --- | --- |
| `OSG_3DGS_BUILD_GUI` | `ON` | 构建查看器，需要 Qt5 Widgets |
| `OSG_3DGS_ENABLE_ZLIB_FORMATS` | `ON` | 优先使用独立 zlib，其次尝试能提供头文件的 `Qt5::Zlib`。两者都不可用时配置失败；设为 `OFF` 可不构建 SPZ/RAD 支持 |

下面的 PowerShell 示例从仓库根目录运行。按实际安装位置替换路径。指定 `OSG_ROOT` 时，工程直接使用其下的 `include`、`debug/lib` 和 `release/lib`。

```powershell
cmake -S . -B build -DOSG_ROOT=D:/SDK/OSG -DCMAKE_PREFIX_PATH=D:/SDK/Qt/5.15.2/msvc2019_64
cmake --build build --config Release
.\build\bin\osg_gaussian_draw.exe
```

如果 OSG 源码和构建目录分开，**省略 `OSG_ROOT`**，分别指定四个路径。以下命令使用独立构建目录，只生成核心库：

```powershell
cmake -S . -B build/core -DOSG_3DGS_BUILD_GUI=OFF `
  -DOSG_INCLUDE_DIR=D:/OpenSceneGraph/include -DOSG_BUILD_INCLUDE_DIR=D:/OpenSceneGraph/build `
  -DOSG_DEBUG_LIB_DIR=D:/OpenSceneGraph/build/lib -DOSG_RELEASE_LIB_DIR=D:/OpenSceneGraph/build/lib `
  -DZLIB_ROOT=D:/SDK/zlib
cmake --build build/core --config Release --target osg_3dgs_core
```

仅构建核心库且使用独立 zlib（或关闭压缩格式）时无需 Qt。关闭 GUI 不会取消 OpenGL 和 OSG 依赖。

默认 Windows Release 产物是 `build/lib/osg_3dgs_core.lib` 和 `build/bin/osg_gaussian_draw.exe`，Debug 文件名末尾加 `d`。子构建目录的产物相对其各自的构建根目录生成。查看器链接后自动复制 [shader/](shader/) 到可执行文件旁；Qt、OSG 等运行库和 Qt 的 `platforms` 插件需自行部署。若只修改了着色器而没有重新链接，请手动同步该目录。

## 查看与编辑

点击 **Open**、按 `Ctrl+O`、拖入单个本地文件，或把路径作为第一个命令行参数。请自行提供模型；下面以本地 `examples` 目录为例：

```powershell
.\build\bin\osg_gaussian_draw.exe .\examples\train.splat
.\build\bin\osg_gaussian_draw.exe .\examples\A.rad
```

查看器将其他扩展名交给 `osgDB::readNodeFile`，能否打开取决于本机 OSG 插件。打开失败会保留原场景。状态栏的 **Drawn** 是绘制点数，**Source** 是源点数；RAD 另显示驻留块数与总块数，普通模型显示选中数与已删除数。

### 交互操作

| 操作 | 说明 |
|------|------|
| 左键拖拽 | 旋转视图 |
| 中键或右键拖拽 | 平移视图，旋转中心跟随鼠标移动 |
| `Shift` + 中键或右键拖拽 | 快速平移，贴近模型时也能大幅移动 |
| `Ctrl` + 中键或右键拖拽 | 小幅平移，便于对准细节 |
| 滚轮或触控板垂直滚动 | 拉近或拉远视图 |
| `Ctrl` + 滚轮 | 小步调整远近 |
| `Shift` + 滚轮 | 沿视线前后移动，可越过旋转中心；同时按 `Ctrl` 可小步移动 |
| `F` 或中键双击 | 保持当前观察方向，将模型重新适配到视口 |
| `B`（View → Show Bounding Box） | 显示或隐藏用于取景的模型包围框；删除和撤销后按剩余点更新，RAD 使用取景范围 |
| `Home` | 恢复模型打开时的相机视角 |
| `Ctrl+Shift+S` | 保存视图截图及同名相机 JSON |
| `F11` / `Esc` | 切换全屏 / 退出全屏 |
| `C` | 手动请求一次深度排序 |
| `S`（OSG StatsHandler） | OSG 统计信息开关 |

### 选择和删除高斯点

PLY、SPLAT、SPZ 和 KSPLAT 模型可以编辑。点击工具栏 **Select Points** 或按 `V` 进入选择模式；再次按 `V` 恢复左键旋转。编辑时仍可用中键或右键平移、滚轮缩放。

| 操作 | 说明 |
|------|------|
| 左键点击 | 选择点击位置周围 8 像素内深度最靠前的点，同深度取离鼠标最近的点 |
| 左键拖动 | 框选视锥内、Alpha 大于零且投影中心落在框内的点，包括被遮挡的点 |
| `Shift` + 点击或框选 | 追加到当前选择 |
| `Ctrl` + 点击或框选 | 切换命中点的选择状态 |
| `Ctrl+D` | 清空选择 |
| `Delete` | 删除选中的点 |
| `Ctrl+Z` | 撤销上一次删除并选中恢复的点 |

青色标记表示选中的高斯点中心；大量选中时会抽样显示最多 4096 个标记，状态栏仍显示实际选中数和已删除数。删除后按 `F` 可按剩余点重新取景。

通过 **File → Save Model As…** 或 `Ctrl+S` 将**所有剩余点**另存为二进制小端 PLY，默认文件名为 `<原名>-edited.ply`。查看器使用 `QSaveFile` 提交，拒绝选择源文件本身。另存不会切换当前模型；打开其他文件或退出前请先保存。删除全部点后，包围框无效，需先撤销才能另存。

普通模型的包围框按剩余高斯点的**中心**计算，不含椭球外沿。删除或撤销会刷新框，按 `F` 重新取景，`Home` 仍返回初始视角。RAD 取景会从最多 20 个分块采样中心，减少离群点的影响，不能用此框测量整个场景的范围。

## 在其他 C++ 项目中使用

在宿主的 CMake 中配置好依赖后，引入源码并链接别名目标。下面假定宿主已定义 `my_app`，源码位于 `external/osg_3dgs`：

```cmake
set(OSG_3DGS_BUILD_GUI OFF CACHE BOOL "Build the Qt viewer")
add_subdirectory(external/osg_3dgs)
target_link_libraries(my_app PRIVATE osg_3dgs::core)
add_custom_command(TARGET my_app POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
        "${CMAKE_CURRENT_SOURCE_DIR}/external/osg_3dgs/shader"
        "$<TARGET_FILE_DIR:my_app>/shader")
```

传入包含 `gaussian.vert` 等文件的目录。即使不开启编辑特效和蒙皮，顶点着色器也需要 `splat_edit.glsl` 和 `splat_skinning.glsl`。宿主应持有返回的模型，直到停止渲染该场景：

```cpp
#include <osg_3dgs/GaussianModel.h>
#include <osg/Group>

std::unique_ptr<osg_3dgs::GaussianModel> attachModel(
    const std::string& path, const std::string& shaderDirectory,
    osg::Camera& camera, osg::Group& root)
{
    auto model = osg_3dgs::GaussianModel::load(path, shaderDirectory);
    if (!model) return nullptr;
    auto node = model->createSceneNode(camera);
    if (!node || !root.addChild(node.get())) return nullptr;
    return model;
}
```

- **加载**：`supportsPath` 只按扩展名判断，不检查文件、依赖或格式内容。以 `load` 的返回值判断成功。数据处理可省略着色器目录，无需 GL 上下文；这样的实例无法再创建渲染节点。
- **生命周期**：同一模型用同一相机重复调用 `createSceneNode` 返回同一节点，换相机返回空。建议使用 OSG `SingleThreaded`，从宿主更新线程调用，编辑和销毁时停止并发渲染。销毁模型会清空返回节点的子节点并移除自己的相机回调；宿主负责从场景移除外层节点。
- **查询**：`stats()` 返回源点、绘制点、删除数和分页统计。`bounds()` 在普通模型上返回当前点中心范围，在 RAD 上来自启动阶段加载的点；`focusBounds()` 优先返回取景范围，无有效取景范围时回退到 `bounds()`。
- **拾取**：先检查 `canEdit()`。传入 OSG 的 `model * view * projection`、视口尺寸及相对视口左上角的像素坐标。`pickPoint` 未命中返回 `-1`；`pickRectangle` 返回源点 ID 列表。两者都按中心投影拾取，忽略 Alpha 为零的点。
- **编辑**：ID 在删除和撤销后保持稳定。`deletePoints` 忽略无效、重复及已删 ID，返回本次删除数；`undoDeletion` 返回本次恢复的 ID。`editablePointIds()` 是模型持有的容器引用，需要快照时请复制。
- **导出**：检查 `canSave()` 后向 `writePly(std::ostream&)` 传入二进制流。宿主负责选择目标、检查写入和关闭结果，以及提交文件。导出只写标准高斯属性，法线填零，源文件的自定义属性不会原样保留。

### 球谐颜色与 PLY

渲染支持 0–3 阶球谐。0 阶颜色对应三个 `f_dc_*` 字段；1、2、3 阶分别另有 9、24、45 个 `f_rest_*` 浮点数。导出按剩余点的最高阶数（最多 3 阶）写入，按 R、G、B 分组，低阶点不足的系数补零。位置写为 `x/y/z`，透明度写为 logit，尺度写为对数，四元数按 W、X、Y、Z 写入。

**已知限制**：当 GaussForge 读取失败并进入 [miniply 回退路径](osg/SparkDatasetLoader.cpp) 时，只要存在任意 `f_rest_*`，就按 3 阶布局解释。1、2 阶文件可能发生通道错位，不能保证这类输入的颜色和阶数往返一致。

## 渲染管线

普通模型加载后以全部源点初始化活动索引，默认按视线深度排序。工程内有 `GaussianLODTree`，但 [GaussianDrawObj 构造函数](osg/GaussianDrawObj.cpp) 调用的同名成员检查的是现有树，普通模型首次加载时树为空，`OSG_3DGS_ENABLE_LOD=1` 目前不会启用这条路径。RAD 独立使用文件内的层级。

RAD 先加载启动块，再由 `SparkLodWorker` 执行视角相关的 LOD 选择。`SparkRadStreamer` 默认在后台读取、解压、转换并打包页面；主线程应用就绪页、更新映射和 GPU 缓冲。缺少子页或超出页面预算时保留粗父节点。默认 CPU 排序模式下，新排序就绪前继续绘制上一组完整的有序点，并保护其页面。

两条路径默认都使用后台 CPU Radix Sort 和实例化四边形。RAD 按相机距离排序。顶点着色器投影协方差并计算球谐颜色，片段着色器输出预乘透明度；混合因子为 `GL_ONE, GL_ONE_MINUS_SRC_ALPHA`。高斯绘制关闭深度测试，交叉透明物体的遮挡是近似结果。

### TBO 数据布局

| TBO | 绑定点 | 内容 |
|-----|--------|------|
| `indexBuffer` | 0 | 当前绘制顺序索引；受 LOD 与深度排序更新 |
| `dataBuffer` | 1 | 普通模型默认每点 4 个 `vec4`：`position.xyz + alpha`、`scale.xyz + premul.r`、`rotation.xyz + premul.g`、`rotation.w + shOrder + 0 + premul.b` |
| `shBuffer` | 2 | 每点 12 个 `vec4`（45 个 SH float + padding），按通道分组 `[R0..R14, G0..G14, B0..B14]` |
| `packedDataBuffer` | 3 | `RGBA32UI`；PackedSplat 每点 1 个 texel，ExtSplat 每点 2 个 texel 并保留 F32 中心 |
| `covSplatBuffer` | 4 | 可选直接协方差数据，每点 2 个 `vec4` |

## RAD 运行参数

在启动进程前设置环境变量。默认移动和静止都以 **250 万点**为目标，驻留预算为 **6291456 个槽**，默认页大小下对应 **96 页**。静止 350 ms 后可批量加载，最多累计 32 块再遍历，单次更新的应用上限仍为 2 块。点数、页数和加载速度是不同限制：即使没有缺页请求，仍可能因页面预算不足而保留粗层。

例如，只降低移动时的负载，停稳后回到默认细节：

```powershell
$env:OSG_3DGS_RAD_MOVING_MAX_ACTIVE = '600000'
.\build\bin\osg_gaussian_draw.exe .\examples\A.rad
$env:OSG_3DGS_RAD_MOVING_MAX_ACTIVE = $null
```

如果设置了固定预算 `OSG_3DGS_RAD_MAX_ACTIVE`，先清除它，否则移动和静止预算都不会生效。

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OSG_3DGS_RAD_MAX_RESIDENT` | `6291456` | 驻留槽预算，范围 65536–8388608；按页大小向上取整推导页数 |
| `OSG_3DGS_RAD_SPARK_PAGE_SIZE` | `65536` | 每页槽数，范围 1024–262144；在上限内会自动提高到足以容纳最大分块 |
| `OSG_3DGS_RAD_SPARK_PAGES` | 自动 | 默认至少 16 页；显式设置可覆盖推导的页数，范围 16–2048。增大会增加内存和显存占用 |
| `OSG_3DGS_RAD_MAX_ACTIVE` | 未设置 | 显式设置后固定移动和静止两种状态的点数预算，范围 `10000`–`4000000`；优先于下面两个预算参数；未设置时默认移动和静止均为 250 万 |
| `OSG_3DGS_RAD_MOVING_MAX_ACTIVE` | `2500000` | 移动预算，范围 `10000`–静止预算；设为 `600000` 恢复之前的自适应降细节模式，减少移动时的排序/渲染负载；固定 `MAX_ACTIVE` 优先 |
| `OSG_3DGS_RAD_IDLE_MAX_ACTIVE` | `2500000` | 静止细化点数目标，范围 `600000`–`4000000`；设置固定 `MAX_ACTIVE` 后此参数不生效 |
| `OSG_3DGS_RAD_IDLE_DELAY_MS` | `350` | 静止批量加载的等待时间，范围 `0`–`5000` ms；移动预算小于静止预算时也控制升预算时机。默认两者相同，细节无需等此延迟才开始选择 |
| `OSG_3DGS_RAD_VIEWPORT_WEIGHT` | `0.1` | 完全屏外节点的最低细化权重，范围 `0.01`–`1`；保留粗层覆盖，边缘大节点保持原优先级。设 `1` 恢复原圆锥优先级；非对称/正交投影及 GPU 位移等路径自动回退 |
| `OSG_3DGS_RAD_VIEWPORT_STATS` | 关闭 | 设 `1` 在后台遍历完成后统计点中心位于屏内、屏外和背后的数量；会增加诊断扫描，不等同于完整高斯椭圆的可见数量 |
| `OSG_3DGS_RAD_INITIAL_CHUNKS` | `1` | 初始同步加载 chunk 数量，通常保持 root chunk 即可 |
| `OSG_3DGS_RAD_LOAD_CHUNKS_PER_UPDATE` | `2` | 每次更新最多应用的分块数，范围 0–4；在 CPU sort 压力较高或 active 很大时内部还会自动收缩到 `1` |
| `OSG_3DGS_RAD_IDLE_LOAD_BATCH` | `32` | 静止时累计加载最多 32 个已请求分块再遍历 LOD；每帧上传上限不变，视角变化、队列耗尽或缓存阻塞会提前结束批次。范围 `1`–`32`，设为 `16` 恢复之前批次，设为 `1` 每轮上传后遍历 |
| `OSG_3DGS_RAD_PREPARE_WORKERS` | `2` | 后台读取、解压、转换及打包的并发数，范围 `1`–`3`；同步准备模式默认 `1`，设 `1` 对照单线程 |
| `OSG_3DGS_RAD_READY_CHUNKS` | `4` | 就绪页加当前有效准备任务的容量，范围 `1`–`8`；同步准备模式默认 `8`。A.rad 从 2 增至 4 约增加 60 MiB 准备数据容量 |
| `OSG_3DGS_RAD_RETARGET_ON_STOP` | `1` | 稳定 80 ms 后取消一次旧视角任务，让当前视角尽早开始；连续移动不反复取消。会失去该任务未发布的预加载信息，最终恢复并非每次更快；设 `0` 恢复等待旧任务 |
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
| `OSG_3DGS_RAD_SYNC_PREPARE` | `0` | 默认后台解压、转换及打包；设为 `1` 在主线程准备数据做对照。GPU 驻留预算不变，后台准备会额外占用 CPU 内存 |
| `OSG_3DGS_MIN_SORT_INTERVAL_MS` | `RAD 默认 8` / 其他 `0` | 最小排序间隔（毫秒）；RAD 默认启用轻度节流，避免相机微动时每帧都重排几十万 splat |
| `OSG_3DGS_RAD_LOD_LEVEL` | `0.786` | 用户级 LOD；数值越大细化阈值越小，实际细节仍受点数和页面预算限制 |
| `OSG_3DGS_RAD_LOD_QUALITY` | 未设置（默认级别对应 `0.08`） | 兼容旧脚本的底层 pixel-scale 阈值乘子；设置后优先于 `OSG_3DGS_RAD_LOD_LEVEL`。数值越小质量越高/加载越多，数值越大速度越高/更粗糙 |
| `OSG_3DGS_RAD_ACTIVE_STABLE_FRAMES` | `GPU sort 默认 5` / 其他 `4` | 小变化候选等待实际渲染帧数，期间保留已完成结果，不重复全量遍历；相机或数据改变则作废候选 |
| `OSG_3DGS_RAD_ACTIVE_MIN_CHANGE_ABS` | `8192` | RAD active-set 绝对变化阈值；超过后立即 commit |
| `OSG_3DGS_RAD_ACTIVE_MIN_CHANGE_FRAC` | `GPU sort 默认 0.08` / 其他 `0.04` | RAD active-set 相对变化阈值；按当前 active 数量计算，超过后立即 commit |
| `OSG_3DGS_RAD_DISABLE_SORT` | 未设置 | 设为 `1` 时禁用 RAD sort，直接按 active order 绘制 |
| `OSG_3DGS_RAD_FORCE_CPU_SORT` | 未设置 | 设为 `1` 时强制 CPU sort；当前默认即后台 CPU radix sort |
| `OSG_3DGS_SORT_RADIAL` | RAD `1`，普通格式 `0` | RAD 默认与 Spark 一致，按相机距离排序透明高斯；设为 `0` 切回视线深度排序 |
| `OSG_3DGS_RAD_ENABLE_GPU_SORT` | 未设置 | 设为 `1` 尝试实验性 GPU sort，容量上限 `524288`，不适合默认 250 万点细化预算 |
| `OSG_3DGS_RAD_DISABLE_SH` | 未设置 | 默认启用 RAD SH（当 `maxSh > 0` 时）；设为 `1` 后禁用 RAD SH 以提高交互性能 |
| `OSG_3DGS_SUPPORT_RADIUS_SCALE` | RAD `1.0`，普通格式 `0.9` | splat 支撑半径缩放 |
| `OSG_3DGS_MAX_SCREEN_RADIUS` | RAD `512`，普通格式 `40` | 单个 splat 最大屏幕半径 |
| `OSG_3DGS_BLUR_AMOUNT` | `0.3` | Spark 风格 2D covariance anti-alias blur，降低可提高局部清晰度 |
| `OSG_3DGS_MIN_ALPHA` | `0.5/255` | fragment discard 的最小 alpha 阈值 |
| `OSG_3DGS_ENABLE_BLUR_COMPENSATION` | RAD 默认开 | 非 RAD 可用该变量开启 Spark blur compensation |
| `OSG_3DGS_SPARK_RADIUS_CLAMP` | RAD 默认开 | 非 RAD 可用该变量开启 Spark 风格半径 clamp |
| `OSG_3DGS_LOD_INFLATE` | 默认关 | 设为 `1` 开启 LOD opacity inflate |
| `OSG_3DGS_PACKED_ENCODING` | RAD 分页默认 `2` | `2` 为 ExtSplat，保留 F32 中心；`1` 为 PackedSplat；`0` 为普通模型默认布局，RAD 分页时会改用 `1` |

### 实验路径与限制

- RAD 的 GPU 排序上限为 524288 点，超出时会截断绘制数量。若仅想降低负载，优先调节点数预算。Tile raster 需要同时开启 `OSG_3DGS_RAD_ENABLE_GPU_SORT=1`、`OSG_3DGS_ENABLE_TILE_BINNING=1`、`OSG_3DGS_ENABLE_TILE_RASTER=1`，并部署所需着色器。
- 着色器 Splat Edit 位移与 GUI 点删除是两种操作。前者改变四边形中心，但排序仍使用原位置，改变深度关系时可能产生混合误差。
- RAD 读取器只解析预期的头部字段及属性编码；不能把任意带 `.rad` 后缀的文件视为兼容模型。

## 验证与诊断

手动验证编辑可用普通 PLY：打开包围框，框选并删除边缘点，按 `F` 检查范围，另存后重新打开核对点数。验证撤销需在切换文件之前进行。

设置 `OSG_3DGS_PROFILE=1` 输出帧日志；`OSG_3DGS_BENCHMARK=1` 启用脚本相机并禁用交互编辑、手动取景和包围框。设定 `OSG_3DGS_CAPTURE_PATH` 后，查看器默认在 8000 ms 后尝试截图并退出，延迟由 `OSG_3DGS_CAPTURE_DELAY_MS` 控制。相机参数保存在 `<截图路径>.camera.json`。请核对加载状态和截图内容，进程退出本身不代表模型加载成功。

## 联系作者

- **Email**: kallr@163.com
- **QQ**: 1600349661
