这个页面包括了关于**相机**的全部。

## 定义

**相机**是由一个玩家操作的。**相机**有以下属性：

- 位置 (`x`, `y` 和 `z`)
- 角度 (`yaw`, `pitch` 和 `roll`)
- *视场角* (FOV)

**相机配置**是*相机关键点*的列表。他们在地图的 `aperture/cameras` 文件夹或者 `config/aperture/cameras` 以可以被客户端加载的形式保存着。

**相机关键点**是*相机配置*的重要组成部分，它描述了相机要做的事情。

**相机调整器**是一个用于处理*相机关键点*输出的模块。你可以添加多个*相机调整器*。

所有的*相机关键点*都有持续时间。持续时间是以Tick为单位。一秒钟有 `20` 个tick。

## 相机关键点

在Aperture里目前有一些*相机关键点*的类型。实话实说，这里总共有5种：

- **静止** 相机关键点 – 什么都不做，就定在那里。
- **路径** 相机关键点 – 一个包含着多个节点的*相机关键点*。它会让相机以给定的*tick 持续长度*和*插值*，从第一个点运动到最后一个点。
- **跟着看** 相机关键点 – 锁定相机的位置，但随着给定的实体跟着看。
- **跟着走** 相机关键点 – 锁定相机的方位，跟着实体走。
- **环形** 相机关键点 – a *camera fixture* which works similar to those rotating car expo platforms on which cars are presented. Basically it rotates around given point always looking in the direction of that point.

## Camera modifiers

Here is a list of camera modifiers:

- **Angle** modifier – adds specified angle values (`yaw`, `pitch`, `roll` and/or `fov`) to *camera fixture*'s result.
- **Translate** modifier – adds specified coordinates (`x`, `y` and/or `z`) to *camera fixture*'s result.
- **Shake** modifier – shakes the camera. Under the hood, this modifier uses sine and cosine functions. `Shake` specifies the interval of shake and `Amount` is how much you want the camera to shake. If `Yaw` and `Pitch` are only toggled, there is a special case of camera shake which seems to be most *realistic*.
- **Math** modifier – allows to modify *camera fixture*'s result via math expressions. See [math expressions](./Math-Expressions) for documentation.
- **Look** modifier – behaves exactly like look fixture, but allows relative yaw and pitch animation (for example in a path) from *camera fixture*.
- **Follow** modifier – behaves exactly like follow fixture, but allows relative x, y and z animation from *camera fixture*..
- **Orbit** modifier – behaves like GoPro orbiting around given entity. You can also specify yaw, pitch and distance. This modifier also allows relative yaw and pitch animation from *camera fixture*.

## Managing camera profile and its fixtures

Most of these management stuff is covered in page about **[commands](./Commands)**. However, there are also different **camera** key bindings may be found in the Minecraft's `Options -> Controls`.

## Precise camera positioning

Aperture provides 10 key bindings and 2 sub-commands for precise camera positioning. From those 10 keybindings, 6 are responsible for positioning across 3 axes in both directions (negative and positive), and 4 are responsible for camera yaw and pitch rotation (also in both directions).

By default those keys aren't configured, you'll have to configure them by yourself. Sub-commands, though, are covered in page dedicated to **[commands](./Commands)** (see `/camera step` and `/camera rotate`).