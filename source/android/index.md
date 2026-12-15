---
title: Android 技术地图
layout: page
---

<h2 class="study-stage" id="language">01 Kotlin 语言基础</h2>

- {% post_link kotlin-variables-and-numbers 'Kotlin 变量、类型推断与数值运算' %}
- {% post_link kotlin-null-safety 'Kotlin 空安全与可空类型' %}
- 函数、Lambda 与高阶函数
- 集合操作与函数式编程
- 类、数据类与单例对象
- 接口与抽象类
- 泛型与型变
- 扩展函数与作用域函数
- 类委托、属性委托与延迟初始化
- Kotlin DSL 与带接收者的 Lambda

<h2 class="study-stage" id="platform">02 Android 平台基础</h2>

- Android Studio 工程结构与 Gradle 配置
- AndroidManifest 与应用入口
- Activity 生命周期
- Fragment 与视图生命周期
- Activity Context 与 Application Context
- Intent 传参与结果回传
- 任务栈、返回栈与启动模式
- 从 Application 到首个 Activity

<h2 class="study-stage" id="ui">03 界面开发</h2>

- View 与 ViewGroup
- XML 布局与 ConstraintLayout
- RecyclerView 复用与局部刷新
- 触摸事件分发与拦截
- Canvas 自定义绘制
- Jetpack Compose 与 Modifier
- Compose 状态管理与状态提升
- 重组、元素身份与状态恢复
- Compose 动画

<h2 class="study-stage" id="internals">04 Android Framework 与运行机制</h2>

- Android 冷启动与首帧渲染
- Handler、Looper 与 MessageQueue
- View 的测量、布局与绘制
- 滑动冲突与事件处理
- JVM、ART 与垃圾回收
- Binder 跨进程通信
- Choreographer 与渲染线程
- Kotlin 协程的挂起与恢复原理

<h2 class="study-stage" id="data">05 并发、网络与数据管理</h2>

- Thread、Executor 与协程调度器
- 挂起函数与结构化并发
- CoroutineScope、Job 与任务取消
- Mutex 与共享状态保护
- Flow、StateFlow 与生命周期
- OkHttp 与 Retrofit 网络请求
- kotlinx.serialization 与 JSON 解析
- DataStore 偏好设置
- Room、DAO 与数据库事务
- JUnit 与协程测试

<h2 class="study-stage" id="architecture">06 Android 架构设计</h2>

- 密封类型与秒表状态机
- 时间源抽象与计时逻辑测试
- 从 MVC、MVP 到 MVVM
- Compose、ViewModel 与 MVI 单向数据流
- Repository 模式与 Hilt 依赖注入
- Clean Architecture 与 Gradle 模块化

<h2 class="study-stage" id="engineering">07 工程化与性能优化</h2>

- Gradle 构建流程与构建变体
- Gradle 插件开发
- 模块依赖与增量编译
- 构建缓存与编译速度优化
- APK 体积优化与 R8
- Macrobenchmark 与启动性能分析
- Memory Profiler 与内存泄漏排查
- 系统轨迹与慢帧分析
- 单元测试、设备测试与界面回归
- Android CI/CD 与构建产物管理
