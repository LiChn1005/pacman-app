## 目标与约束

- **目标**: 从零开始做一款小型游戏 App，未来能同时发布到 iOS 和 Android。
- **约束**: 当前只有 Windows，无法直接用 Xcode 做原生 iOS，所以先用跨平台游戏引擎在 Windows 上完成大部分开发与调试，之后再借助 Mac 或云构建完成 iOS 打包。
- **推荐技术栈**: **Unity + C# 游戏引擎**（性能好、跨平台成熟、适合游戏，Windows 上体验最好；同一套工程可同时出 Android 与 iOS）。

---

## 阶段 1：搭建基础环境

- **安装工具**
  - 安装 **Unity Hub** 和一个稳定版本的 **Unity Editor（2021 LTS 或 2022 LTS）**。
  - 安装 **Visual Studio**（随 Unity 一起安装）或 **VS Code** 作为 C# 编辑器。
  - 安装 **Android Studio 或独立 Android SDK**，用于将来打 Android 包和在 Android 模拟器/真机上跑游戏。

- **初始化项目**
  - 打开 Unity Hub，创建一个 **2D 项目**（模板选 2D Core 即可，非常适合 Pacman 这类游戏）。
  - 建议把项目放在当前 Git 仓库下，例如：`E:/pacman-app/UnityPacman`。
  - 在 Git 中记录该 Unity 项目时，注意保留合适的 `.gitignore`（忽略 `Library`、`Temp` 等 Unity 生成的大目录，以减小仓库体积）。

---

## 阶段 2：Unity 和 C# 入门

- **基础概念（围绕本项目理解）**
  - **Scene（场景）**: 一关游戏或一个界面，例如主关卡、菜单界面。
  - **GameObject（游戏对象）**: 场景中的一切物体（玩家、敌人、墙体、UI 等）。
  - **Component（组件）**: 挂在 GameObject 上的各种功能（Transform、SpriteRenderer、脚本等）。
  - **Prefab（预制体）**: 可以重复使用、可实例化的 GameObject 模板（如一个敌人模板，多次复用）。

- **导入素材与基本操作**
  - 把精灵图片（玩家、敌人、豆子、墙体等）导入到 Unity 的 `Assets` 目录中。
  - 在场景中拖拽图片并设置 `SpriteRenderer`，形成可见的 2D 角色和环境。

- **用 C# 控制角色移动**
  - 创建脚本 `PlayerController.cs`，挂在 `Player` GameObject 上。
  - 在 `Update()` 或 `FixedUpdate()` 中读取输入（键盘或虚拟摇杆），改变玩家的移动方向与速度。

- **极简原型：玩家 vs 墙体**
  - 在场景中放置一个“玩家方块”和一些“墙体方块”。
  - 为玩家和墙体添加 2D 碰撞组件（`Rigidbody2D` + `Collider2D`）。
  - 确保玩家移动时会被墙体挡住，不会穿模。

```mermaid
flowchart TD
  player[PlayerController.cs] --> inputSystem[Input]
  player --> physics[Physics_and_Collisions]
  physics --> map[Tilemap_Level]
  player --> uiScore[UIScore]
```

---

## 阶段 3：搭建游戏核心玩法（以吃豆人类 Pacman 为例）

- **地图与关卡设计**
  - 使用 Unity 的 **Tilemap 编辑器** 绘制一个简单的迷宫地图。
  - 区分可行走区域与墙体区域。
  - 在可行走区域放置“豆子/金币”等可收集物体。

- **玩家控制与碰撞细化**
  - 优化玩家移动手感：连续移动、平滑转弯、速度可调。
  - 使用 `Rigidbody2D` 和恰当的 `Collider2D` 设置，保证墙体碰撞稳定可靠。

- **敌人 AI（简单版本）**
  - 创建 1–2 个敌人 GameObject（可以是简单的圆形或小怪物精灵）。
  - 编写脚本让敌人按简单规则移动：
    - 随机游走（在交叉路口随机选方向）。
    - 或者沿固定路径巡逻（预先定义几个路径点）。
  - 当敌人与玩家发生碰撞时触发“失败事件”：减生命、重置位置或直接重新开始本关。

- **得分与游戏状态管理**
  - 玩家吃到每一个豆子 +1 分；吃完所有豆子则判定为通关胜利。
  - 使用 UI Text 显示当前分数与剩余生命数。
  - 设计“开始界面”和“游戏结束界面”，可以与主关卡放在同一 Scene 中，通过 UI 控制显隐来切换状态。

---

## 阶段 4：打磨体验与移动端适配

- **移动端输入**
  - 为手机端增加屏幕虚拟按键或滑动手势支持：
    - 使用 Unity UI 系统搭建虚拟按钮（上、下、左、右）。
    - 或监听屏幕滑动手势来控制移动方向。
  - 在 Windows 上开发时，可以先用鼠标点击 UI 按钮来模拟触控输入。

- **分辨率与适配**
  - 设置 UI `Canvas Scaler` 和相机的视野，使不同分辨率下画面比例不变形。
  - 在 Unity Game 视图中，切换多个常见分辨率进行测试（如 16:9、19.5:9 等手机比例）。

- **性能和资源管理**
  - 控制 Draw Call 数量，避免一次性渲染过多对象。
  - 合理设置贴图大小和压缩格式，避免资源过大。
  - 使用 Unity Profiler 简单观察帧率、GC 分配情况，确保在中低端设备上也能流畅运行。

---

## 阶段 5：Android 打包与真机测试

- **Android 构建流水线**
  - 在 Unity 中打开 `File -> Build Settings`，将平台切换为 **Android**。
  - 配置包名（例如 `com.yourname.pacman`）、应用图标和必要权限。
  - 生成 APK 或 AAB 包。
  - 安装到 Android 模拟器或真机上进行测试。

- **修复移动端问题**
  - 根据真机体验调整：
    - 触控区域大小与位置。
    - 按钮尺寸与字体大小，避免过小难以点击。
  - 修复不同机型上可能出现的 UI 拉伸、遮挡或性能问题。

---

## 阶段 6：为未来的 iOS 做准备

> 这一阶段需要在你未来有机会使用 Mac（自己的 Mac、朋友的 Mac 或云 Mac）时再执行。短期重点先完成 Android 版本和整体玩法。

- **迁移到 iOS 构建环境**
  - 在 Mac 上安装 Unity，并通过 Git 拉取同一个游戏项目。
  - 在 Unity 中将构建平台切换为 **iOS**，并导出 Xcode 工程。

- **使用 Xcode 构建与真机测试**
  - 在 Xcode 中配置 Apple Developer 账号与签名证书。
  - 构建并部署到 iPhone 真机进行测试。

- **上架准备（后续可深入）**
  - 准备 App 图标、截图、简介等元数据。
  - 按 App Store 要求处理隐私策略与合规性等问题。

---

## 使用建议

- 按照上述阶段依次推进，每完成一小步就进行一次 Git 提交，方便回退和对比。
- 遇到任何一步的报错或不理解的地方，可以记录下具体操作和报错信息，再进行针对性定位与调整。

