# 更新日志

Aperture 的更新日志。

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
