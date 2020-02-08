# 更新日志

Aperture 的更新日志。

## Aperture 1.3.5

这个小更新解决了几个重要的 bug、崩溃，也同时为使用速率控制的路径预览优化了性能。

与 McLib `1.0.4` **兼容**。这并不意味着未来版本的 McLib 会不兼容，但是较旧的版本很可能会不兼容。

* 修复了相机配置列表里不显示配置的问题（对不起，我不小心破坏了）
* 修复了因艾米插值未经排序而让 Minecraft 崩溃的问题（由 terbin 报告及修复）
* 修复了在未选择相机配置时，按下关键点/相机配置相关按键导致 Minecraft 崩溃的问题（由 Chunk7 报告）
* 为速率控制的路径预览优化了性能（由 Negative_Entropy 和 terbin 报告）
* 修复了在切换/添加一个没有关键点的相机配置时，回放光标卡在 0/0 的问题（由 Koki 报告）

## Aperture 1.3.4

这次小更新改进了用户体验，并加入了巴西葡萄牙语本地化、相机配置调整器、复制—粘贴调整器，改进并简化了 看 和 跟踪 调整器。

与 McLib `1.0.4` **兼容**。这并不意味着未来版本的 McLib 会不兼容，但是较旧的版本很可能会不兼容。

<a href="https://youtu.be/goooUv_OWIs"><img src="https://img.youtube.com/vi/goooUv_OWIs/0.jpg"></a> 

* 为 `看` 和 `跟踪` 调整器添加了一个使用多个输入后计算出中点的功能
* 为有目标的调整器加入了直接使用命名标签选择实体的功能，而不是使用目标选择器
* 加入了一个可以关闭在相机编辑器中，提示如何用 F1 展示 GUI 的功能（由 Andruxioid 建议）
* 加入了复制粘贴调整器
* 加入了全局调整器面板（由 KazerLight 建议）
* 加入了 `pt_BR` 翻译（感谢 GitHub 上的 D-H-U）
* 修复了一个关于名称带有 `.` 的相机配置会消失的 bug（由 Agrries 报告）
* 修复了因连续的 `空` 关键点导致崩溃的问题
* 修复了在暂停相机编辑器时的一个小闪烁（简而言之，保存了 `partialTick`）
* 修复了在同步模式中，预览不平滑的问题
* 修复了在相机编辑器中，按下 `N` 不隐藏其它面板的问题
* 修复了在不同 MC 缩放级别的缩放点（由 Auraman 报告）
* 修复了关键点的标签完全被隐藏，而不是部分隐藏的问题
* 修复了相机配置列表在保存时不更新、等等
* 修复了路径不在启用光影时显示的问题
* 修复了相机配置列表在转换或保存时不更新的问题
* 移除了前往按钮和触控板框

## Aperture 1.3.3

这次小更新加入了更多的路径关键点插值、提升工作流的功能（切割、替换和交互式添加关键点），并修复了一些烦人的 BUG。

<a href="https://youtu.be/5Tnp4z6GWME"><img src="https://img.youtube.com/vi/5Tnp4z6GWME/0.jpg"></a> 

与 McLib `1.0.4` **兼容**。这并不意味着未来版本的 McLib 会不兼容，但是较旧的版本很可能会不兼容。

-   加入了"切割"关键点功能（根据光标的位置将相机关键点一分为二）
-   为 `路径` 关键点加入了更多插值类型
-   加入了一个选项，用于禁用在退出世界时自动保存相机配置文件（默认情况下启用自动保存）
-   加入了可绑定的快捷键，用于将路径点添加到当前所选的路径中（由 Kanguste 建议）
-   加入了一个组合键之类的东西，使得在飞行模式下也可以垂直移动角色所处的位置（由 Kanguste 建议）
-   加入了交互添加关键点模式，可用于设置标记，然后在用户完成后立即创建多个关键点
-   加入了更改/替换所选关键点的功能
-   加入了一个组合键（Alt）用于在图形和摄影表视图中复制关键帧
-   为 mod 选项中的"在 GUI 中渲染鼠标指针"选项添加了鼠标按钮的显示功能
-   改变了"平滑相机"的默认快捷键为"无"，因此不会再有人以为它"坏了"而怒删这个 mod
-   改变了使用鼠标滚轮的对飞行速度进行调整的功能，以支持更小的值（由 Kanguste 建议）
-   改变了被选中关键点的高亮方式，使其更为明显（由 EthoArt 建议）
-   修复了使用"生成关键帧"功能时，调整器无法被复制且 X 值出错的问题
-   修复了在播放时，飞行模式会保持启用的问题
-   修复了"显示路径"功能的性能问题（由 Joziah2 报告）
-   修复了单击值/刻的文本框会使按钮消失的问题
-   修复了方块位置在调整器中会被重置的问题（由 Chunk7 报告）
-   修复了 ~FOV~ 滚动在飞行模式下退出仍会保留的问题（由 Kanguste 报告）
-   修复了在调整时，飞行模式的鼠标滚轮的反转问题
-   修复了复制对话框后仍不允许使用相同名称的问题
-   修复了飞行模式或其他交互模式在首次播放玩家录制前不修改当前关键点的问题
-   修复了使用相同名称复制相机配置文件时，会导致复制上的问题的情况

## Aperture 1.3.2

这个小更新添加了一些简洁的功能，并修复了部分 bug。

<a href="https://youtu.be/pnXXgouveRk"><img src="https://img.youtube.com/vi/pnXXgouveRk/0.jpg"></a> 

* 加入了在 `看` 调整器里的 `向前看？` 选项，可以让相机面对运动方向向前看（由 terbin 建议）
* 为关键帧关键点加入了摄影表 GUI（那就是全关键帧关键点轨道）
* 加入了在相机编辑器中的附加层选项（由 Lolik 建议）
* 加入了关键点预览重复播放（由 Agirres 建议）
* 加入了在时间轴上的持续长度标记
* 改变了飞行模式，将在玩家开始拖动的时候关闭（或者在东西之间来回切换）
* 改变了相机选项的高度，让其能浮在关键点编辑区之上
* 改变了插值列表，使其能纵向反应（由 Agirres 建议）
* 改变了内部重现位置浮点数的数据类型，从单精度改为双精度（由 terbin 建议，为非常远距离的拍摄）
* 改变了 `拖拽` 调整器来使其反应标准化偏航
* 改变了在关键帧关键点的轨道按钮（全部，X，Y，Z 等等）
* 修复了重复的相机配置不在重复的配置列表中显示的问题
* 修复了附加层无法在时间轴上置顶显示的问题
* 修复了分离摄像机模式拷贝了玩家真实位置的问题（由 Braigar 报告）
* 修复了在拥有着调整器时，编辑位置不正常工作的问题

## Aperture 1.3.1

由于在发布 1.3 之前我修复了一些 Bug，可是没有进行最终的开发版测试，但 Agirres 给我汇报了这一切，aw shit, here we go again.
* 修复了因修复另一个 bug 而导致无法双击的问题
* 修复了路径关键点在打开速率控制时，在第一个 tick 变成了空的问题
* 修复了速率控制在朝向终点时卡顿的问题（由 Agirres 报告）

## Aperture 1.3

这是一个大型更新，加入了许多高级的相机特性，让新的相机运动成为可能。除了这些，还修复了许多 bug，以及相机编辑器里的一些功能也拥有了重大改进！

与 McLib `1.0.1` **兼容**。这不意味着未来的 McLib 版本不会兼容，但旧版的可能不兼容了。

<a href="https://youtu.be/_vfZYtiRfRs"><img src="https://img.youtube.com/vi/_vfZYtiRfRs/0.jpg"></a> 

* 加入了在时间线栏上的缩放和滚动
* 加入了三分法相机选项（由 Sanchan，Agirres 和 5DF 建议）
* 加入了画面黑框选项，也可以调节画面比例（由 SeanFilmProduction，Agirres 和 5DF 建议）
* 加入了 `艾米插值` 到关键帧关键点
* 加入了在配置管理器中的拷贝配置按钮
* 加入了 `[`，`]` 和 `'`，`\` 按键绑定，用来在飞行模式中分别控制 FOV 和相机翻滚
* 加入了在配置管理器的搜索栏（由 Agirres 建议）
* 加入了 `空` 关键点，主要是用来在上/下一个关键点之间做一个静止（由 Agirres 建议）
* 加入了关键帧似的速率控制到路径关键点（由 terbin 建议）
* 改变了长度拖拽，现在不会在一霎那进行交互，而会在鼠标移动后再进行（由 Andruxioid 报告）
* 改变了在配置管理器中的按钮位置（由 Agirres 建议）
* 改变了玩家的游戏模式到观看者模式，如果打开了观看者选项，并且进入到相机编辑器
* 改变了相机运行器和相机编辑器来恢复到上个翻滚
* 改变了在关键帧关键点的 tick 填写框为仅整数
* 改变了 持续长度/节点 勾选框的位置
* 改进了的 关键帧/图表 查看器：
    * 加入了用于垂直或水平移动关键帧的按键绑定，当按住 Ctrl 或 Shift 按键时（由 GroupM 和 Agirres 建议）
    * 加入了在关键帧关键点编辑器中，选择插值的下拉菜单（由 Agirres 建议）
    * 加入了在关键帧关键点编辑器中，正确的缩放和数值标记到图表查看器
    * 加入了在图表查看器中，双击即可添加/删除关键帧的功能
    * 改变了关键帧点，图表和贝塞尔控制点的渲染
* 修复了平移茶插值和缓入缓出的本地化文本
* 修复了`贝塞尔曲线` 插值，使其拥有正确的数学实现方式
* 修复了因没有选择关键帧，而拖拽关键帧 tick/值 导致的崩溃
* 修复了因挪动持续长度导致的崩溃
* 修复了在相机运行器中的崩溃（由 STH 报告）
* 修复了 `看` 调整器的图形用户界面元素（由 Lycoon 报告）
* 修复了当添加新的关键点时，出现了错误的放置关键点的方式
* 修复了 `360°` + 走最近路径的偏航（由 BenyangOVO，ycwei982，Lycoon 和 terbin 报告）
* 修复了环形关键点无法设定 FOV 和 翻滚的问题（由 Agirres 报告）
* 修复了会导致拖拽倒回到接近回放拖拽的中心的一块小的区域
* 移除了 `跟着看` 和 `跟着走` 关键点（请改为使用调整器）
* 移除了许多旧的相机编辑次级命令

## Aperture 1.2

这是一个大更新，加入了一个叫做 **关键帧** 的新相机 **关键点**，并且完全重写了图形用户界面的代码（便可以让 Blockbuster 在结合时拥有更多的控制权）。

<a href="https://youtu.be/fT7QeCqKMyU"><img src="https://img.youtube.com/vi/fT7QeCqKMyU/0.jpg"></a>

* 加入了 `mclib` 库作为新的依赖
* 加入了关键帧相机关键点
* 加入了删除相机配置文件的功能
* 加入了在路径关键点的面板的 **生成关键帧** 按钮（由 GroupM 建议）
* 加入了可以调节相机回放时的全局延时的 tick 标记（由 GroupM 建议）
* 加入了一种无需单独调整相邻两个关键点，即可改变时间长度的机制（由 GroupM 建议）
* 改变了添加的关键点要在哪里添加的方法 – 如果没有选择关键点，则新的关键点就会在相机配置的结尾添加，反之，则会在当前选中的关键点的后面
* 完全重写了相机编辑器图形用户界面的代码，用来支持 McLib 的 GUI 框架
* 完全重写了 Aperture 的事件

## Aperture 1.1.1

这是一个小更新，修复了一些东西，添加了一些关于相机的东西。这次更新的重点是分离摄像机模式，可以用来在演戏的时候来回放相机（相机和你自己分离）。有些情况下，它可能会卡，会区块冻结，但仍然可以通过修改渲染距离来修复。

* 加入了版本更新检查（由 ycwei982 添加）
* 加入了分离摄像机模式到相机选项（它允许你在拍摄的时候继续演戏，但有些情况下，它可能会卡）
* 加入了 `拖拽` 调整器
* 加入了在相机编辑器的恢复 FOV 到原先设置功能（由 KazerLight 报告）
* 加入了在 `路径` 关键点编辑的节点微件中的鼠标滚动功能（由 Andruxioid 建议）
* 加入了 `/minecraft:tp` 和 `/tp` 选项，用于在服务器上回放（由 ycwei982 添加）
* 加入了俄语本地化（感谢 Andruxioid）
* 修复了服务器因被识别为 `CLIENT` 而导致崩溃的问题
* 修复了因无法创建具有非法文件名字符的客户端相机配置文件文件夹而导致崩溃的问题（感谢 ItsRitchieW）
* 修复了在运行一个相机配置的时候玩家的俯仰没有超过 90 的问题
* 修复了在拷贝 `跟踪` 调整器和保存 `摇晃` 调整器的时候的同步问题
* 修复了瞄准十字在相机编辑器里出现的问题

## Aperture 1.1

本次更新修复了大量问题，并添加了一些功能到相机编辑器，在此还特别推出了相机调整器。相机调整器是特殊的相机调整行为方式。它们可以许多不同的方式处理关键点的输出，比如摇摆相机，看着或者跟着一个实体（就算还在路径里），应用数学表达式和更多！

* 加入了在相机编辑器里的相机选项来显示相机属性（在播放或同步模式中）
* 加入了一个用于修改在相机配置里当前帧的（拖动）轨迹板
* 加入了 `/aperture play` 命令（可以用于在服务器这强制播放一个相机配置）
* 加入了相机调整器：
    * 摇晃调整器 – 可以应用不同种类的相机摇晃
    * 数学调整器 – 允许用户去自定义一个数学等式来让相机按照它执行动作
    * 看调整器 – 就像跟着看关键点，只不过是个调整器
    * 跟踪调整器 – 就像跟着走关键点，只不过是个调整器
    * 翻译调整器 – 直接相对地调节关键点位置
    * 角度调整器 – 调整角度
    * 轨道调整器 – 围绕给定的实体转，可以复制实体的旋转角度
* 加入了 `default` 相机配置，用于更快上手开工
* 加入了当回放结束后，归零（跳转到第 `0` 帧）的功能
* 加入了在配置管理器中重命名相机配置的功能
* 加入了在相机编辑器中按下 `Ctrl + S` 来保存的快捷键
* 改变了选中的关键点的颜色，变得更深
* 修复了CFM镜像相机方向的问题
* 修复了拖动事件（**CameraEditorScrubbedEvent**) 在点按路径关键点中的路径节点时不广播的问题
* 修复了服务器相机配置，不被加载到当前相机编辑器的问题
* 修复了相机配置的工作方式（是个根本性的错误）
* 重构了相机关键点和调整器的激活方式（modder 们可以用一个 API 来加入他们自己定制的关键点或调整器）
* 切换了相机配置渲染出来设置的身份到一个选项

## Aperture 1.0.1

这是一个针对于相机编辑器的功能更新，且修复了一些 bug。

<a href="https://youtu.be/y7-WsAq6Vlg"><img src="https://img.youtube.com/vi/y7-WsAq6Vlg/0.jpg"></a>

* 添加了这些快捷键：
  * `D` - 取消选择当前相机关键点
  * `S` - 开关同步 (Sync) 功能
  * `F` - 开关飞行 (Flight) 模式
  * 空格 - 播放/暂停
  * `C` - 复制玩家当前所在的位置
  * `M` - 移动持续长度到光标处
  * 左键和右键 - 一帧一帧的移动光标
  * 按住 `Shift` 时的左键和右键 - 移动到上一个或下一个关键点
  * 添加了同步功能和飞行模式的指示器
  * 添加了在路径相机关键点里，每个路径点的持续长度设定
  * 在相机配置管理中，允许使用回车(`Enter` / `Return`)创建新相机配置
* 允许在GUI相机编辑器飞行（飞行模式）
* 允许相机超过90度的俯仰限制（就像过山车一样视角倒转）
* 转换了相机工作数据，从 `JSON` 转换到了 `ByteBuf`
* 改进了同步功能 - 不会直接将玩家瞬移，仅当玩家拖动了时间线后才瞬移
* 将玩家带回到上一个游戏模式
* 如果玩家拖动了光标，将广播 **CameraEditorScrubbedEvent** 事件

## Aperture 1.0

First release of Aperture mod. This release has everything Blockbuster cameras had but more. It includes its own camera editor, and stuff that other camera mods has.

Its all features are frame based, meaning this camera mod would work perfectly with Minema mod and without it.

<a href="https://youtu.be/F2LdjUH-4Qs"><img src="https://img.youtube.com/vi/F2LdjUH-4Qs/0.jpg"></a>

#### General

General features which were included in the first release. Following features are included:

* Camera editor – a GUI that allows you to edit camera profiles easier using specially designed GUI
* Camera profile fixtures rendering
* Lots of config options
* Different camera fixtures
    * Idle fixture – static camera
    * Path fixture – animating camera using path points
    * Look fixture – stationary camera fixture which looks on an entity specified by entity selector
    * Follow fixture – stationary camera fixture which sticks to an entity specified by entity selector
    * Circular fixture – camera which makes a circle around given point
* Key bindings for positioning and rotating your player
* Smooth camera (vanilla cinematic camera alternative which is Minema-friendly)

#### Commands

Includes lots of commands for managing camera profile, camera fixtures, configuring your player position, rotation, camera roll and FOV, and lots more!

* Commands for managing camera profile
    * `/camera new` – creates new camera profile
    * `/camera save` – saves camera profile
    * `/camera load` – loads camera profile
    * `/camera clear` – removes all fixtures from camera profile
    * `/camera list` – lists all camera profiles which are loaded
    * `/camera close` – removes camera profile from the list of currently loaded camera profiles
* Commands for managing camera fixtures within camera profile
    * `/camera add` – adds a camera fixture to camera profile
    * `/camera edit` – edits a camera fixture
    * `/camera remove` – removes a camera fixture
    * `/camera move` – moves a camera fixture to another index
    * `/camera goto` – set player's position and rotation based on camera fixture
* Commands for managing player's attributes related to camera
    * `/camera step` – sets player's position relatively or absolutely
    * `/camera rotate` – sets player's rotation relatively or absolutely
    * `/camera roll` – sets or informs current camera roll (camera tilting)
    * `/camera fov` – sets or informs current camera FOV
    * `/camera default` – resets camera roll and FOV to default values
* Commands for camera playback
    * `/camera start` – starts camera playback
    * `/camera stop` – stops camera playback
* Commands for managing path fixtures
    * `/camera path add` – add a path point
    * `/camera path edit` – edit a path point
    * `/camera path remove` – remove a path point
    * `/camera path move` – move a path point
    * `/camera path goto` – set player's position and rotation based on a point in a path fixture

These are only for legacy purposes. If you don't want to use these, totally cool, camera editor way convenient and time saving than using commands.
