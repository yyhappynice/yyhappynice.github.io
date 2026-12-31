# YuYi's Blog

基于 Hexo 和 Chic 的中文技术博客，收录 Android、iOS 与 AI 文章。移动端专栏面向有基本编程经验的读者，从一段 Kotlin 或 Swift 函数出发，逐步学会设计、测试和优化一个原生应用。

**开始阅读**　[Android 学习地图](source/android/index.md) · [iOS 学习地图](source/ios/index.md) · [AI 阅读地图](source/ai/index.md)

## 栏目设计

| 顶部导航 | 站内路径 | 内容与维护位置 |
| --- | --- | --- |
| Posts | `/archives/` | 按发布时间浏览[全部文章](source/_posts/) |
| Android | `/android/` | [Kotlin、Android 平台与应用架构](source/android/index.md) |
| iOS | `/ios/` | [Swift、iOS 平台与应用架构](source/ios/index.md) |
| AI | `/ai/` | [模型原理、上下文与智能体、框架和工具](source/ai/index.md) |
| About | `/about/` | [作者介绍](source/about/index.md) |

读者可以只学一端，也可以用相同的输入和验收条件比较两端。每篇基础文章都给出独立的运行入口。平台独有的机制单独讲解，例如 Android 的 Activity 重建和 iOS 的场景生命周期。

架构设计归入各自的第六阶段。站内可直接访问 `/android/#architecture` 和 `/ios/#architecture`。[原架构页](source/architecture/index.md)只保留这两个入口，兼容旧链接。分类与标签仍可通过[分类页](source/category/index.md)和[标签页](source/tag/index.md)访问。

## 七阶段学习路线

学习地图按阶段只列文章标题，详细说明和练习保留在本 README。相关主题可以合并讲解。Android 地图有 **60 个条目**，iOS 地图有 **61 个条目**，实际发布进度以地图内的文章链接为准。

| 阶段 | 要回答的问题 | 每端条目数 | 练习成果 | 站内锚点 |
| --- | --- | ---: | --- | --- |
| 01 语言基础 | 怎样表示和转换数据？ | Android 9，iOS 10 | 温标转换函数和边界用例 | `#language` |
| 02 平台基础 | 页面和应用何时创建、恢复与退出？ | 8 | 两页往返的生命周期时间线 | `#platform` |
| 03 界面开发 | 谁持有状态，谁更新界面？ | 9 | 共享状态的字号调节器 | `#ui` |
| 04 运行机制 | 如何用工具解释一次卡顿或对象滞留？ | 8 | 系统轨迹或对象引用图 | `#internals` |
| 05 并发、网络与数据 | 如何处理任务取消、结果乱序与持久化？ | 10 | 可重启的计时任务与偏好设置 | `#data` |
| 06 架构设计 | 如何拆分职责并验证行为不变？ | 6 | 可测试的秒表与分段记录 | `#architecture` |
| 07 工程化与性能优化 | 如何证明一次改动确实有效？ | 10 | 可复查的性能对比与回归测试 | `#engineering` |

### 01 语言基础

- **Android**　从 [Kotlin 变量、空安全与数值运算](source/_posts/kotlin-variables-and-numbers.md)和 [Kotlin 函数、Lambda 与高阶函数](source/_posts/kotlin-functions-and-lambdas.md)学起，再用集合和数据类组织数据。随后学习接口、泛型与型变、扩展函数、委托和 DSL，表达可复用的规则。
- **iOS**　从 `let`、`var`、Optional、函数、闭包与集合，到结构体、类和枚举的值与引用语义。再学习协议、关联类型、泛型、扩展、属性包装器、代理和 Result Builder。
- **练习**　将摄氏温度字符串转换为华氏温度。输入 `-40`、`1`、`0` 应得到 `-40`、`33.8`、`32`。再加入空串和非法字符，检查解析失败与有效的零能否区分。

### 02 平台基础

- **Android**　从工程、Gradle 和 AndroidManifest 找到启动入口。串起 Application、Activity、Fragment 与视图生命周期，理解 Context、Intent 和返回栈。
- **iOS**　从 Xcode 的 Project、Target、Scheme 与 Info.plist 找到配置。区分 UIApplication、UIWindowScene、UIWindow 和 UIViewController 的职责，比较容器、页面传参、push 与 present。
- **练习**　从 A 页面进入 B，再回到 A。Android 在 B 旋转屏幕，记录实例重建与输入恢复。iOS 在 B 切换前后台，记录场景变化、页面消失与对象释放。分别画出时间线。

### 03 界面开发

- **Android**　通过 View、ViewGroup、XML、ConstraintLayout、RecyclerView、触摸分发和 Canvas 学习传统界面。再用 Compose 理解 Modifier、状态提升、重组、元素身份与动画。
- **iOS**　通过 UIView、Auto Layout、列表复用、命中测试、响应者链与 Core Graphics 学习 UIKit。再用 SwiftUI 理解布局、修饰符、State、Binding、视图身份与动画。
- **练习**　用两种界面框架各写一个字号调节器。滑块与加减按钮共用一个字号，验证上下限和重置。改变屏幕方向或切换视图分支，解释状态为何保留或丢失。

### 04 运行机制

- **Android**　沿冷启动和点击到首帧的路径，学习 Handler、Looper、MessageQueue、View 测量与绘制、事件冲突、Choreographer 和渲染线程。补充 ART、垃圾回收、Binder 与协程状态机。
- **iOS**　拆解启动过程、RunLoop、Objective-C 消息发送和 Swift 方法派发。结合 ARC、自动释放池、Core Animation 与 Swift Concurrency，分析对象和任务的生命周期。
- **练习**　Android 用系统轨迹比较主线程直接计算与后台计算，标出最长的耗时区间。iOS 用 Memory Graph 找到闭包循环引用，调整捕获方式，再用释放日志验证。

### 05 并发、网络与数据管理

- **Android**　从 Thread、Executor 过渡到协程、作用域、Job、Mutex、Flow 和 StateFlow。用 OkHttp、Retrofit、kotlinx.serialization 处理网络数据，用 DataStore 和 Room 持久化，用 JUnit 控制测试时序。
- **iOS**　从 Thread 和 GCD 过渡到 async/await、Task、TaskGroup、Actor 与 Sendable。比较 Combine 和 AsyncSequence，使用 URLSession、Codable、UserDefaults、Core Data 或 SwiftData，并以 XCTest 或 Swift Testing 验证。
- **练习**　停止计时后立即重启，控制旧任务最后完成，确认旧读数不会覆盖新结果。退出页面检查任务是否按预期结束，重启应用检查显示偏好。

### 06 架构设计

两端都从只有开始、暂停、清零三个按钮的秒表出发，逐步加入分段记录。每次只改变一个设计决定，沿用同一组测试。比较 MVC、MVP、MVVM 与 MVI 时，重点记录事件、状态和依赖分别放在哪里。

| 设计步骤 | Android | iOS |
| --- | --- | --- |
| 1. 定义规则 | 用 Kotlin 密封类型表示空闲、运行、暂停 | 用 Swift 枚举定义状态和允许的操作 |
| 2. 隔离时间 | 通过接口注入单调时间源，独立计算累计时长 | 用值类型保存计时规则，通过协议或闭包注入时间源 |
| 3. 划分职责 | Compose 渲染界面，ViewModel 持有屏幕状态 | 从 UIKit 控制器拆出可观察模型，明确 SwiftUI 中谁保留模型 |
| 4. 设计数据流 | Compose 发送操作，ViewModel 通过 StateFlow 提供只读状态 | SwiftUI 发送操作，由 MainActor 隔离的模型更新状态，并明确任务取消的责任 |
| 5. 组织依赖 | Repository 隔离 Room 与内存实现，评估构造器注入和 Hilt | Repository 协议隔离 SwiftData 与内存实现，预览和测试共用注入入口 |
| 6. 评估模块边界 | 比较同一模块内分包与独立 Gradle 模块 | 比较同一 Target 内分文件与本地 Swift Package |

**共同验收用例**

| 模拟时刻 | 操作 | 预期状态 | 累计秒数 |
| ---: | --- | --- | ---: |
| 0 秒 | 开始 | 运行 | 0 |
| 2 秒 | 重复开始 | 运行 | 2 |
| 5 秒 | 暂停 | 暂停 | 5 |
| 10 秒 | 继续 | 运行 | 5 |
| 13 秒 | 读取 | 运行 | 8 |
| 14 秒 | 清零 | 空闲 | 0 |

先用模拟时间验证计时规则，再用 Compose UI 测试或 XCUITest 检查按钮与读数。重建界面后应只有一个刷新任务。加入分段记录页后，依据 SOLID 和 Clean Architecture 检查依赖方向，记录修改范围、独立测试能力和新增构建配置，说明是否保留独立模块。

### 07 工程化与性能优化

- **Android**　从 Gradle 任务图、插件、构建变体和模块依赖入手，检查增量编译、缓存、APK 体积和 R8。用 Macrobenchmark、Memory Profiler 和系统轨迹分析启动、内存与慢帧。
- **iOS**　从 Xcode Build System、Swift Package Manager、模块接口与构建日志入手，分析编译、链接和包体积。用 Instruments、Memory Graph 和 Time Profiler 检查启动、内存与卡顿。
- **练习**　选择一个指标，固定设备、构建配置和操作路径，记录优化前后的测量次数、原始数据和结论。将逻辑测试、界面回归、构建和产物归档接入 CI/CD。

## 文章迭代与地图维护

### 单篇文章的写法

Android 和 iOS 专栏采用**知识递进型**写法。像编写教材的一章那样，先找出读者已经掌握的概念，再按理解下一步所需的顺序组织内容。用简单的例子讲清每个概念，相邻小节尽量沿用相同的输入，最后用综合练习把知识串起来。

| 层次 | 写作要点 | 以 Kotlin 第一篇为例 |
| --- | --- | --- |
| 基本概念 | 开篇直接给定义，再用图或一行代码标出组成部分 | 从 `val age: Int = 18` 认识变量名、类型和初始值 |
| 基本语法 | 拆解能直接运行的最小示例 | 从 `val age: Int = 18` 区分声明、初始化和读取 |
| 使用方式 | 在同一例子上增加一个需求 | 计算下一年的年龄，比较保存新结果和写回原变量 |
| 语言特性 | 用相近写法说明规则的边界 | 比较给 `Long` 赋整数字面量和赋 `Int` 变量 |
| 设计原理 | 解释规则如何影响结果，说明适用条件 | 拆开乘除表达式，逐步标注操作数和结果类型 |
| 底层实现 | 选一处值得核实的机制，给出可复查的证据 | 对照 JVM 的整数除法、类型转换和浮点除法指令 |
| 工程实践 | 换一个场景，让读者迁移同一条规则 | 从 Android 的 Intent 读取温度，区分参数缺失、解析失败和有效的零 |
| 总结与练习 | 回扣学习目标，给出练习和可核对的结果 | 用正负温度检验小数截断，解释为什么整除用例会漏测 |

这些层次用于组织思路，章节标题直接写本节要讲的知识。相邻层次可以合并。根据读者在这一节要解决的问题，选择合适的讲解顺序。

- **基础章节**　直接给出定义，用一行代码或一张图拆解语法，再给出最小可运行示例。按执行顺序解释读到了什么、改变了什么，运行说明放在示例之后。每次只改变一个条件。
- **进阶章节**　沿用读者已经算过的输入，先对照结果，再讲原因。需要底层证据时，把源码、关键指令和中间值放在一起。先解释读图所需的概念，再用图推导结论。例如，从浮点数的有效位数推导出相邻整数何时无法区分。
- **工程实践**　先说明输入、单位和预期输出。从最简单的实现开始，用能复现问题的输入逐步改进。每次改变参数类型、数据来源或作用域，都展示新旧写法怎样衔接。最后给出完整实现，用相邻的边界值和异常输入验证结果。

涉及后续课程的内容，只解释读懂当前示例所需的部分。源码、字节码、时间线和性能数据按主题选用，标明验证环境，区分语言规则与某个版本的实现。

Kotlin 文章的 SVG 配图统一在根元素指定字体。英文、数字和代码优先使用 Monaco，中文使用苹方（PingFang SC）。调整字体时保留原图的字号与配色。

交稿时从读者的视角复查三件事。

- **能运行**　给出工具版本、文件名、运行入口和完整示例。注明片段要放在哪里、依赖哪个函数。每个编译错误反例单独验证，确保读者看到的是正在解释的错误。分别标明编译、运行和设备验证的范围。
- **能解释**　用一组只改变一个条件的对照，说明结果为什么变化。架构文章交代新增复杂度，性能文章保留测量条件和原始数据。
- **能独立使用**　让读者换一组输入或一个业务条件，先预测再验证。把答案和推导折叠在题目下方。例如，下载到一半时，为什么将 `100` 换成 `100L` 就能避免负进度？文末链接本平台地图、已发布的后续篇和可选的另一端对照篇。

### 首月选题建议

| 周次 | 平台 | 文章要回答的问题 | 随文材料 |
| --- | --- | --- | --- |
| 第 1 周 | Android | Kotlin 怎样确定变量和每一步运算的类型？ | [Kotlin 变量、空安全与数值运算](source/_posts/kotlin-variables-and-numbers.md) |
| 第 2 周 | iOS | Swift 的 let 和 var 在值类型与引用类型上有何差异？ | Playground 示例、同一组温度输入 |
| 第 3 周 | Android | Kotlin 怎样区分空值、空串、非法数字和零？ | [第 3 节「空安全与可空类型」](source/_posts/kotlin-variables-and-numbers.md#null-safety)和第 6 节的页面输入测试 |
| 第 4 周 | iOS | Swift 怎样用 Optional 保留解析失败的信息？ | 对应输入、解包路径与测试 |

建议每两周对照同一问题。一篇文章覆盖多个主题时，可以分周完成练习。每月补一次旧文链接和边界用例，每个阶段结束后从空工程复跑练习。只有两端的行为或设计取舍值得展开时，才单独写对比文章。

### 从草稿到学习地图

1. 草稿放在 `source/_drafts/`。[站点配置](_config.yml)中 `render_drafts: false`、`future: true`，不要靠未来日期隐藏未完成的文章。
2. 发布时将正文放在 [source/_posts/](source/_posts/)，填写实际发布日期。文件名使用稳定的英文主题，阶段编号放在地图中。现有永久链接含日期和文件名，修订旧文时尽量保留两者。
3. 在对应平台地图中，把已发布主题替换成 Hexo 的 `post_link`。未发布主题保留纯文本。更新本 README 中对应的草稿链接，回填上一篇的后续阅读链接，并核对另一端的对照链接。
4. 合并已发布的文章时，保留主文的日期和文件名，把[旧地址](source/2026/12/15/kotlin-null-safety/index.html)指向合并后的对应章节。调整地图时同步核对阶段标题的 `id`、旧架构页和本 README 的条目数。

以 [Kotlin 变量、空安全与数值运算](source/_posts/kotlin-variables-and-numbers.md) 为例，文章头信息如下。

```yaml
---
title: Kotlin 变量、空安全与数值运算
date: 2026-12-14 21:57:20
categories:
  - 移动开发
  - Android
tags: [Kotlin, 类型推断, 空安全, 可空类型, 数值运算]
---
```

文章加入站点后，在 Android 地图的第一阶段填写对应链接。

```markdown
- {% post_link kotlin-variables-and-numbers 'Kotlin 变量、空安全与数值运算' %}
```

## 本地预览与检查

准备好 Node.js 和 pnpm 后，在仓库根目录运行以下命令。首次使用时安装依赖。

```sh
pnpm install
pnpm run s
```

打开 [本地首页](http://localhost:4000/)，从导航进入 [Android](http://localhost:4000/android/) 和 [iOS](http://localhost:4000/ios/)。在另一个终端执行 `pnpm run build` 验证静态生成。命令定义见 [package.json](package.json)。

- [ ] 桌面与手机导航均显示 Posts、Android、iOS、AI、About。
- [ ] 两端的七个阶段链接均能跳到对应标题，窄屏固定导航不会遮住标题。
- [ ] [旧架构入口](http://localhost:4000/architecture/)可以分别到达两端的第六阶段。
- [ ] 新文章能从地图进入，文中的示例、前后篇和对照链接均已核对。

导航项由 [Chic 配置](themes/Chic/_config.yml)维护。[学习地图样式](themes/Chic/source/css/custom.styl)控制标题列表和跳转留白，[响应式样式](themes/Chic/source/css/media.styl)控制窄屏菜单。
