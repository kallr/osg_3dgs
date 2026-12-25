# OSG 3D Gaussian Splatting 渲染器

本项目把高斯模型的加载、渲染和点编辑封装在 C++17 静态库 `osg_3dgs_core` 中。已有 OSG 应用可以直接链接 `osg_3dgs::core`，入口是 [GaussianModel.h](include/osg_3dgs/GaussianModel.h)。`osg_gaussian_draw` 是使用同一接口的 Qt5 测试查看器。

## 渲染效果

<p align="center">
  <a href="docs/images/truck.png"><img src="docs/images/previews/truck.jpg" width="49%" alt="蓝色卡车侧视图"></a>
  <a href="docs/images/flowerbed.png"><img src="docs/images/previews/flowerbed.jpg" width="49%" alt="花坛中的花朵与枝叶"></a>
  <br>
  <a href="docs/images/butterfly.png"><img src="docs/images/previews/butterfly.jpg" width="49%" alt="彩色蝴蝶展翅特写"></a>
  <a href="docs/images/city.png"><img src="docs/images/previews/city.jpg" width="49%" alt="海湾、码头与城市建筑俯瞰图"></a>
</p>

## 支持的格式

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

RAD 先加载启动块，再由 `SparkLodWorker` 执行视角相关的 LOD 选择。`SparkRadStreamer` 默认在后台读取、解压、转换并打包页面；主线程应用就绪页、更新映射和 GPU 缓冲。缺少子页或超出页面预算时保留粗父节点。默认 CPU 排序模式下，新排序就绪前继续绘制上一组完整的有序点，并保护其页面。 点数预算、加载速度和画质设置见 [RAD 运行参数](docs/RAD_RUNTIME.md)。

两条路径默认都使用后台 CPU Radix Sort 和实例化四边形。RAD 按相机距离排序。顶点着色器投影协方差并计算球谐颜色，片段着色器输出预乘透明度；混合因子为 `GL_ONE, GL_ONE_MINUS_SRC_ALPHA`。高斯绘制关闭深度测试，交叉透明物体的遮挡是近似结果。

### TBO 数据布局

| TBO | 绑定点 | 内容 |
|-----|--------|------|
| `indexBuffer` | 0 | 当前绘制顺序索引；受 LOD 与深度排序更新 |
| `dataBuffer` | 1 | 普通模型默认每点 4 个 `vec4`：`position.xyz + alpha`、`scale.xyz + premul.r`、`rotation.xyz + premul.g`、`rotation.w + shOrder + 0 + premul.b` |
| `shBuffer` | 2 | 每点 12 个 `vec4`（45 个 SH float + padding），按通道分组 `[R0..R14, G0..G14, B0..B14]` |
| `packedDataBuffer` | 3 | `RGBA32UI`；PackedSplat 每点 1 个 texel，ExtSplat 每点 2 个 texel 并保留 F32 中心 |
| `covSplatBuffer` | 4 | 可选直接协方差数据，每点 2 个 `vec4` |

## 验证与诊断

手动验证编辑可用普通 PLY：打开包围框，框选并删除边缘点，按 `F` 检查范围，另存后重新打开核对点数。验证撤销需在切换文件之前进行。

设置 `OSG_3DGS_PROFILE=1` 输出帧日志；`OSG_3DGS_BENCHMARK=1` 启用脚本相机并禁用交互编辑、手动取景和包围框。设定 `OSG_3DGS_CAPTURE_PATH` 后，查看器默认在 8000 ms 后尝试截图并退出，延迟由 `OSG_3DGS_CAPTURE_DELAY_MS` 控制。相机参数保存在 `<截图路径>.camera.json`。请核对加载状态和截图内容，进程退出本身不代表模型加载成功。

## 联系作者

- **Email**: kallr@163.com
- **QQ**: 1600349661
