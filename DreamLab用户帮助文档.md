# DreamLab 用户帮助文档

> 适用版本：Alias 插件 `0.5.1 alpha`　|　Blender Add-on `0.2.0`  
> 适用环境：Autodesk Alias 2027、Blender 4.3/4.5/5.0、Windows x64  
> 更新日期：2026-11-26

DreamLab 面向汽车与工业设计领域使用 Autodesk Alias、Blender 、Rhino的设计师和建模师，让跨软件的建模、审阅与协作更顺畅,如果你有更有趣的创意想实现，请不吝赐教。

Email: sunnyforworking@gmail.com



---

## 目录

1. [功能一览](#1-功能一览)
2. [安装与首次检查](#2-安装与首次检查)
3. [功能介绍及用法](#3-功能介绍及用法)
   - [3.1 subd2blender（Alias → Blender）](#31-subd2blenderalias--blender)
   - [3.2 发送SubD/mesh至Alias（Blender → Alias）](#32-发送subdmesh至aliasblender--alias)
   - [3.3 StageVision（Stage 卡片总览）](#33-stagevisionstage-卡片总览)
   - [3.4 StageReview（两个 Stage 滑动对比）](#34-stagereview两个-stage-滑动对比)
   - [3.5 SingleGroup（组展平）](#35-singlegroup组展平)
   - [3.6 Nurbs2Rhino（NURBS 发送到 Rhino）](#36-nurbs2rhinonurbs-发送到-rhino)
   - [3.7 About（版本与帮助入口）](#37-about版本与帮助入口)
   - [3.8 快捷操作速查](#38-快捷操作速查)
4. [常见问题排查](#4-常见问题排查)
5. [使用限制及建议](#5-使用限制及建议)

---

## 1. 功能一览

| 功能 | 入口 | 作用 |
| --- | --- | --- |
| `subd2blender` | Alias 菜单 `DreamLab > subd2blender` | 把选中的 SubD 导出并导入 Blender |
| 发送SubD/mesh至Alias | Blender 右侧栏 `DreamLab` 面板按钮 | 把选中的网格发送到指定 Alias 窗口 |
| `StageVision` | Alias 菜单 `DreamLab > StageVision` | 用卡片缩略图总览当前文件的所有 Stage |
| `StageReview` | Alias 菜单 `DreamLab > StageReview` | 对两个 Stage 做同视角滑动对比 |
| `SingleGroup` | Alias 菜单 `DreamLab > SingleGroup` | 把选中组内的多层嵌套展平为一个组 |
| `Nurbs2Rhino` | Alias 菜单 `DreamLab > Nurbs2Rhino` | 把选中的 NURBS 曲面/曲线发送到已运行的 Rhino |
| `About` | Alias 菜单 `DreamLab > About` | 查看插件版本和帮助入口 |

**版本搭配：** Alias 插件与 Blender Add-on 分开维护，可搭配使用，不需要同步升级。Blender → Alias 的发送功能需要 Alias 插件 `0.2.0 alpha` 及以上；Alias → Blender 需要 Blender Add-on `0.2.0` 及以上。

---

## 2. 安装与首次检查

### 2.1 运行环境

| 项目 | 要求 |
| --- | --- |
| Alias | Autodesk Alias 2027 |
| Blender | Blender 4.3/4.5/5.0（开发与验证基准为 4.3.1,已测试4.5/5.0 测试通过，其它版本可自行试验） |
| 操作系统 | Windows x64 |
| 运行方式 | Alias 与 Blender 必须运行在同一台电脑、同一 Windows 用户会话 |

Alias 2026.x 暂不支持：插件使用的原生进度条接口在 2026.x SDK 中不存在。

### 2.2 Alias 插件

1. 在 Alias 的 **Plug-in Manager** 中加载 `DreamLab.plugin`。
2. 加载成功后，提示行会显示 `DreamLab loaded. Commands are in the DreamLab menu.`，菜单栏出现 **DreamLab** 菜单。
3. 命令图标会自动释放到 `文档\DreamLab\icons\`，不需要手动配置图标路径。

### 2.3 Blender Add-on

1. 安装并启用 DreamLab Add-on（`0.2.0`）。
2. 在 3D 视图右侧栏打开 **DreamLab** 面板。
3. 面板中的 **连接 Alias** 默认开启。开启时显示“已开启，正在等待 Alias 请求”；关闭后不再接收 Alias 发来的请求。

### 2.4 首次连通检查

按顺序确认：

1. Alias 已加载 DreamLab 插件，`DreamLab` 菜单存在。
2. Blender 已启用 DreamLab Add-on，且 **连接 Alias** 处于开启状态。
3. 两端在同一台电脑、同一 Windows 用户下运行。
4. 在 Alias 中选一个 SubD，执行 `DreamLab > subd2blender`，确认 Blender 能收到模型。

---

## 3. 功能介绍及用法

### 3.1 subd2blender（Alias → Blender）

**用途**

把 Alias 中选中的 SubD 导出为 FBX，并导入 Blender 当前场景。适合在 Alias 中完成 SubD 大形后，转到 Blender 做雕刻、渲染或其他处理。

**前提**

- Alias 中已选中至少一个 SubD，或选中包含 SubD 的组。
- Blender 已安装并启用 DreamLab Add-on。Blender 未运行时，Alias 会尝试自动启动一个满足条件的 Blender。

**操作步骤**

1. 在 Alias 中选择一个或多个 SubD。也可以直接选中“组”，插件会递归收集组内的 SubD。
2. 执行 `DreamLab > subd2blender`。
3. Alias 显示原生进度条，依次推进：检查选择 → 准备模型 → 导出 → 确认文件 → 连接 Blender → Blender 导入完成。
4. 如果 Blender 正在运行且 DreamLab 已开启，模型会导入当前场景；如果没有可连接的 Blender，Alias 会自动启动已安装 DreamLab 的最高版本 Blender。
5. 导入完成后，Alias 提示行显示 `DreamLab completed successfully.`

**结果**

- 单个 SubD 直接导出；多个 SubD 会合并为一次导入，在 Blender 中得到同一批模型。
- Blender 中保留 SubD 的细分结果，可继续编辑。
- 移动过的组，导出到 Blender 后的位置与 Alias 中保持一致。

**注意事项**

- **只发送 SubD。** 普通 mesh、NURBS 曲面、曲线不会被发送；混选时自动忽略非 SubD，没有 SubD 时提示 `Please select at least one SubD object.`。
- **选组会递归。** 组内的 SubD 会被导出，组内的曲线、曲面等仍被忽略。
- **自动启动有筛选条件。** 只会启动“已安装并启用 DreamLab、且连接 Alias 开关开启”的 Blender，并选择其中最高版本；没有候选时会明确报错，不会启动其他 Blender。
- **已打开的 Blender 未启用 DreamLab 时，Alias 会另启一个符合条件的 Blender**，可能出现两个 Blender 窗口，请注意区分。
- **自动启动的 Blender 会先清理启动默认网格**；连接已运行的 Blender 时保留其场景。
- **导出期间不要关闭 Alias 或 Blender。** 进度条反映真实阶段，模型较大时导出和导入都会更慢。

### 3.2 发送SubD/mesh至Alias（Blender → Alias）

**用途**

把 Blender 中选中的 subd/网格发送到指定 Alias 窗口，并在 Alias 当前 Stage 中导入。适合把 Blender 中调整或新建的模型送回 Alias 继续处理。

**前提**

- Alias 已启动，并已加载 DreamLab 插件（接收服务就绪）。
- Blender 已启用 DreamLab Add-on，**连接 Alias** 已开启。
- 已在 Blender 中选中要发送的网格。

**操作步骤**

1. 在 Blender 中选择一个或多个 subd/Mesh 对象。当 Blender 内选中的网格没有 Subdivision 修改器时，发送到 Alias 窗口内为 mesh 对象；有 Subdivision 修改器时，则在 Alias 内转换为 subd 对象。
2. 在右侧栏 **DreamLab** 面板点击 **发送SubD/mesh至Alias**。
3. 如果检测到多个可接收的 Alias 窗口，会弹出选择框，条目显示 **Stage 名 (PID)**；只有一个窗口时直接发送。
4. 发送期间界面保持可操作，状态栏显示等待状态。等待上限为 120 秒。
5. Alias 显示系统自带的 `Retrieve:` 导入进度窗口，完成后模型出现在当前 Stage。

**结果**

- 带 **Subdivision** 修改器的网格，在 Alias 中导入为可编辑的 SubD。
- 没有 **Subdivision** 修改器的网格，在 Alias 中导入为普通 mesh，**不可按 SubD 编辑**。
- 只导出选中的 Mesh；同选的相机、灯光等会被忽略。
- 导出使用临时副本：保留 Subsurf，移除 Subsurf 以外的修改器，不应用、不烘焙修改器；原对象、选择、活动对象和模式保持不变。

**注意事项**

- **两种失败提示含义不同：**
  - `Alias未启动，请先启动Alias软件。`：系统里没有任何 Alias 进程。
  - `已检测到 Alias 正在运行，但没有可接收 DreamLab 请求的窗口。`：Alias 在运行，但该实例没有加载 DreamLab，或接收服务未启动。
- **按 ESC 只停止等待。** Alias 可能仍在导入，临时文件会保留、不删除；等待超时同理，无法取消 Alias 已经开始的导入。

### 3.3 StageVision（Stage 卡片总览）

**用途**

把当前文件的所有 Stage 以卡片平铺展示，每张卡片显示 Stage 名称和场景缩略图，用来快速浏览和切换 Stage。

**前提**

- 当前文件至少有 **2 个 Stage**。
- 建议在透视视窗下使用，以便自动取景。

**操作步骤**

1. 执行 `DreamLab > StageVision`。
2. 插件会逐个切换 Stage 并抓取缩略图；抓图期间画面可能短暂切换，完成后自动回到原来的 Stage 和视角。
3. 卡片窗口出现后：
   - **单击卡片**：切换到该 Stage，并关闭卡片窗口。
   - **Esc**：只关闭卡片窗口，不切换 Stage。

**取景规则**

- **透视视窗**：自动把场景居中取景后抓图。
- **正交视窗**：正交相机无法被插件操作，会先询问：

  > 正交视窗预览为当前视角，无法视图居中，是否切换透视？

  - **是**：把文件的透视相机赋给当前视窗，再取景抓图。该切换是**单向的**，插件无法把正交相机还原回去。
  - **否**：沿用当前视角抓图，画面可能没有居中。
  - 文件中没有透视相机时提示 `DreamLab: the file has no perspective camera.`

**注意事项**

- Stage 少于 2 个时提示 `DreamLab: StageVision needs at least two Stages.`
- 缩略图抓取需要时间，模型越重、视窗越大越慢；抓图期间请勿关闭建模窗口。
- 建模窗口太小时会提示无法生成卡片。
- 缩略图只在本次预览中使用，关闭卡片窗口后会清理。

### 3.4 StageReview（两个 Stage 滑动对比）

**用途**

在同一视角下分别截取两个 Stage，再用一条可拖动的分割线做滑动对比，用来检查造型方案之间的差异。

**前提**

- 当前文件至少有 **2 个 Stage**。
- 建模视窗处于可见状态，并调整到你想对比的视角。截图取自当前建模视窗的画面。

**操作步骤**

1. 执行 `DreamLab > StageReview`。
2. 在面板中设置：
   - **Stage A**：基准 Stage。
   - **Stage B**：对比 Stage。
   - **Split**：
     - `Horizontal Split` = 上下分割（A 在上、B 在下）。
     - `Vertical Split` = 左右分割（A 在左、B 在右）。
3. 可选操作：
   - **Update Stage List**：重新读取当前文件的 Stage 列表。
   - **Flip A/B**：交换 A 与 B。
4. 点击 **Create Review** 生成对比窗。
5. 如果点击菜单后没有看到面板，点击菜单项右侧的小方块（选项框按钮）打开。

**对比窗操作**

| 操作 | 效果 |
| --- | --- |
| 按住鼠标左键拖动分割线 | 调整 A/B 显示比例 |
| `F` | 互换 A/B |
| `←` / `↑` | 分割线向一侧微调 |
| `→` / `↓` | 分割线向另一侧微调 |
| `Esc` | 关闭对比窗 |

对比窗底部会显示：`拖动分割线对比  ·  F 互换 A/B  ·  Esc 结束`。

**注意事项**

- **两张图使用同一视角。** 切换 Stage 不会改变相机，因此 A/B 截图天然同视角，不需要手动对齐。
- Stage A 与 Stage B 不能相同，否则提示 `请选择两个不同的 Stage。`
- 截图需要时间，视窗越大越慢；截图期间不要遮挡或关闭建模视窗。
- 再次点击 **Create Review** 会先关闭已有的对比窗，再生成新的对比。
- 对比窗是覆盖在 Alias 上的独立窗口，`Esc` 关闭后临时截图会被清理。
- 只能对比当前文件内的 Stage。

### 3.5 SingleGroup（组展平）

**用途**

把选中组内的多层嵌套层级展平为“一个组 + 全部零件”，效果相当于手工 `Ungroup` 后再 `Group`，但不会改变模型位置。适合清理从其他软件导入或多人协作后产生的深层组结构。

**前提**

- 已在 Alias 中选中一个或多个“组”。
- 组内可以包含 SubD、普通模型和更深的子组；SubD 和普通模型本身不会被拆开。

**操作步骤**

1. 选中最外层的组。若同时选中了子组，插件会自动只处理最外层，子组跟随外层一起展平。
2. 执行 `DreamLab > SingleGroup`。
3. 处理过程中，提示行显示已处理/总数；选中 2 个及以上组时会显示原生进度条。
4. 处理完成后：
   - 正常情况下不弹窗，提示行显示进度结果。
   - 组已经是扁平结构时，提示行说明无需处理。
   - 遇到实例组、需要先执行 Zero Transforms 或失败时，会弹出提示。

**结果**

- 原来的组被保留，组内的嵌套子组被移除，所有叶节点（SubD、普通模型）直接挂在该组下。
- 空组会被删除；有内容的组不会被动。
- 组名、图层和组自身变换保留，模型位置不变。
- 多选时每个组分别处理；结束后选择集只保留“仍需先执行 Zero Transforms”的组，方便直接重跑。

**注意事项**

- **只处理组。** 选中的 SubD 或普通模型不会被拆开；选择集为空时提示：

  > 请先选中至少一个组，再执行展平。

- 选择里没有可展平的组时提示：

  > 选中的对象里不是组。

- **组内中间层级必须已清零变换。** 如果中间层带有未清零的位移、旋转或缩放，展平会改变位置，插件会停止并提示：

  > 组内层级带有未清零的变换。展平会改变位置，已停止。  
  > 请先对该组执行 Zero Transforms，再运行 SingleGroup。

  此时对该组执行 Alias 的 **Zero Transforms**，再重新运行 `SingleGroup` 即可。

- **实例组（副本）无法展平。** 会询问：

  > 选中的组里包含实例组（副本），无法展平。是否跳过这组？  
  > 是 = 跳过继续；否 = 中止本次操作。

  - **是**：跳过该组，继续处理其他组。
  - **否**：中止本次操作。

- **大文件可能较慢。** 展平需要逐个搬动叶节点，文件规模越大越慢。若按已处理部分估算总时长超过约 1 分钟，会先询问：

  > 已选择 N 个群组，需要展平 M 个，预计约 X 分钟，是否继续？

  - **是**：继续。
  - **否**：停止；当前组和后续未处理的组会保留在选中状态，便于调整后重跑。

- 展平只调整组层级，不烘焙、不改写几何，也不做变换归零；带修剪或构造历史的曲面不会被破坏。
- 大批量操作前建议先保存文件。

### 3.6 Nurbs2Rhino（NURBS 发送到 Rhino）

**用途**

把 Alias 中选中的 NURBS 曲面/曲线导出，并导入到同一台电脑上已经运行的 Rhino，方便在 Rhino 中继续做建模、分析或其他处理。

**前提**

- Rhino 已经启动（Rhino 7 或 Rhino 8），并且有可见窗口。
- Alias 中已选中要发送的 NURBS 曲面或曲线。

> 本命令**不会自动启动 Rhino**。未检测到 Rhino 时提示：
>
> 未检测到有rhino程序运行，请先启动rhino！

**操作步骤**

1. 在 Alias 中选择曲面/曲线。
2. 执行 `DreamLab > Nurbs2Rhino`。
3. 目标窗口选择：
   - 只有 1 个 Rhino 窗口：直接发送，不弹窗。
   - 有 2 个及以上 Rhino 窗口：弹出下拉选择框，选择目标窗口后点击 **OK**；点 **Cancel** 或右上角 `X` 取消发送。
4. 导出并发送后，Alias 提示行显示 `Nurbs2Rhino: sent N object(s) to Rhino.`
5. 切换到 Rhino，在 **NurbsFromAlias** 图层中查看导入的模型。

**结果**

- 选中对象导出，使用“实体/壳体 + 修剪曲面 + 模型单位”设置。
- Rhino 中导入的对象统一放入 **NurbsFromAlias** 图层；图层不存在时自动创建。

**注意事项**

- **选择集为空**时提示：

  > 请先选择要发送的曲面或曲线。

- **多窗口发送前会先向目标 Rhino 发送 ESC。** 这会取消该 Rhino 中正在执行的命令，请在 Rhino 空闲时发送。
- **多窗口模式没有导入回执。** 命令只能确认已把脚本投递到目标窗口，不能确认 Rhino 一定导入成功；请以 Rhino 画面和 `NurbsFromAlias` 图层为准。
- **不传递 Alias 构造历史。** Rhino 中得到的是求值后的几何；原始构建曲线/历史不会一起过去。
- **不保留 Alias 图层结构。** 所有对象统一进入 `NurbsFromAlias` 图层。
- **单位按模型单位导出**（MODEL），请在 Rhino 中确认单位是否符合预期。
- 多窗口模式执行脚本期间，Rhino 命令行可能短暂闪出 `.py` 脚本路径；脚本结束后会随历史一起清掉。
- 当前验证以 **Rhino 8** 为主；Rhino 7 可尝试，但多窗口命令行投递尚未验证。遇到 7 的多窗口问题，可先用单窗口模式。

### 3.7 About（版本与帮助入口）

执行 `DreamLab > About` 打开关于窗口：

- 显示 DreamLab logo、插件名称、版本号和简介。
- **Help**：打开帮助链接。
- **OK**：关闭窗口。

版本号以窗口内显示的为准。排查问题时，请一并提供该版本号。

### 3.8 快捷操作速查

| 场景 | 操作 |
| --- | --- |
| StageVision 切换 Stage | 单击对应卡片 |
| StageVision 只关闭不切换 | `Esc` |
| StageReview 调整对比比例 | 拖动分割线 |
| StageReview 互换 A/B | `F` |
| StageReview 微调分割线 | 方向键 |
| StageReview 关闭对比窗 | `Esc` |
| Blender 发送时停止等待 | `Esc`（Alias 可能仍在导入） |
| Nurbs2Rhino 取消窗口选择 | `Cancel` 或右上角 `X` |

---

## 4. 常见问题排查

| 现象 | 可能原因 | 处理方法 |
| --- | --- | --- |
| 菜单栏没有 `DreamLab` | 插件未加载，或 Alias 版本不匹配 | 在 Plug-in Manager 中确认 DreamLab 已加载；确认使用 Alias 2027 |
| `subd2blender` 提示没有 SubD | 选择集里没有 SubD | 选择 SubD 对象，或选择包含 SubD 的组 |
| `subd2blender` 后 Blender 没有反应 | Blender 未启用 DreamLab、连接开关关闭，或版本过低 | 在 Blender 中启用 DreamLab 0.2.0、打开“连接 Alias”，再试 |
| 自动启动 Blender 失败 | 没有“已安装 DreamLab 且连接开启”的 Blender | 安装并启用 DreamLab Add-on，确认连接开关开启 |
| Blender 发送时提示 Alias 未启动 | 没有任何 Alias 进程 | 先启动 Alias |
| Blender 发送时提示没有可接收窗口 | Alias 在运行，但该实例未加载 DreamLab 或接收服务未启动 | 在目标 Alias 中加载 DreamLab 插件，或选择另一个 Alias 窗口 |
| Blender 发送长时间无结果 | Alias 正在导入大模型，或连接异常 | 等待到 120 秒上限；必要时按 ESC 停止等待，再检查 Alias |
| `StageVision` 提示至少需要两个 Stage | 当前文件只有一个 Stage | 新建或复制一个 Stage 后再试 |
| `StageVision` 弹出正交视窗询问 | 当前视窗是正交相机 | 选“是”切换透视（不可逆）取景，或选“否”沿用当前视角 |
| `StageVision` 缩略图很慢 | 模型重、视窗大，截图耗时随像素数增长 | 缩小建模视窗或接受等待时间 |
| `StageReview` 面板没有出现 | 面板需要由宿主打开 | 点击菜单项右侧的小方块（选项框按钮）；或重新执行命令 |
| `StageReview` 提示需要两个 Stage / 两个 Stage 相同 | Stage 数量不足，或 A/B 选了同一个 | 增加 Stage，或选择不同的 A/B |
| `SingleGroup` 停止并提示未清零变换 | 组内中间层有位移/旋转/缩放 | 对该组执行 **Zero Transforms**，再重新运行 `SingleGroup` |
| `SingleGroup` 处理很久 | 大文件中搬动叶节点成本高 | 等待；或在预估提示中选“否”停止，分批处理 |
| `Nurbs2Rhino` 提示未检测到 Rhino | Rhino 未启动 | 先启动 Rhino；本命令不会自动启动它 |
| `Nurbs2Rhino` 发送后 Rhino 里找不到对象 | 看错窗口、导入未完成，或对象不在当前视图 | 切换到目标 Rhino，检查 **NurbsFromAlias** 图层，适当 Zoom Extents |
| Rhino 中正在执行的命令被取消 | 多窗口发送前会先发 ESC | 等 Rhino 空闲后再发送 |
| Alias 异常退出 | 需要日志定位 | 保留 `%TEMP%\DreamLab_debug.log` 并反馈；不要立即清理临时文件 |

---

## 5. 使用限制及建议

### 5.1 当前限制

| 限制 | 说明 |
| --- | --- |
| Alias 2027 专用 | 插件使用的进度条接口在 Alias 2026.x 中不存在 |
| Alias → Blender 只支持 SubD | NURBS、曲线、普通 mesh 不会发送 |
| Blender → Alias 的 mesh 可能不可编辑 | 没有 Subsurf 的网格导入为普通 mesh |
| Stage 工具需要至少 2 个 Stage | `StageVision` 与 `StageReview` 都要求 |
| 正交转透视不可逆 | `StageVision` 的切换是单向操作 |
| `SingleGroup` 不做变换归零 | 中间层有未清零变换时会拒绝执行，需先 Zero Transforms |
| `Nurbs2Rhino` 不传历史、不保留图层 | 对象统一进入 `NurbsFromAlias` 图层 |
| `Nurbs2Rhino` 无导入回执 | 多窗口模式只能确认已投递，需在 Rhino 中确认结果 |

### 5.2 使用建议

1. **大批量操作前先保存文件**，尤其是 `SingleGroup` 和 `StageVision`。
2. **先确认两端连通**：Alias 菜单存在、Blender 面板显示“已开启，正在等待 Alias 请求”。
3. **发送前只选需要的对象**：混选虽然会自动过滤，但明确选择更不容易出错。
4. **Rhino 发送避开命令执行中**：多窗口模式会先发 ESC。
5. **遇到问题先看日志**：Alias 日志在 `%TEMP%\DreamLab_debug.log`；Blender 错误会显示在面板或状态栏。

---

*本文档描述当前版本的可见功能与操作方式。功能、界面文案和限制可能随版本更新而变化，请以实际插件版本为准。*