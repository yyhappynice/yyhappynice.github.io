---
title: Kotlin 函数、Lambda 与高阶函数
date: 2026-12-31 20:52:27
categories:
  - 移动开发
  - Android
tags: [Kotlin, 函数, Lambda, 高阶函数]
---

## 1. 函数的声明与调用

### 1.1 什么是函数？

**函数是一段可以反复调用的代码。** 声明函数时，写清楚它接收什么、做什么、返回什么。调用函数时，程序才执行这段代码。

计数器从 3 变成 4，只需给读数加 1。把这个操作写成函数 `next`，调用 `next(3)` 就能得到 4。

![fun 声明函数，next 是函数名，count 是参数名，两个 Int 分别表示参数类型和返回类型。](/images/kotlin-functions/declaration.svg)

<!-- more -->

```kotlin
fun next(count: Int): Int {
    return count + 1
}

fun main() {
    val current = 3
    val result = next(current)
    println(result)   // 4
    println(current)  // 3
}
```

`fun` 用来声明函数，花括号里的代码叫作**函数体**。这段程序从入口函数 `main` 开始执行。`main()` 的空括号表示这个入口不接收参数。

1. `val current = 3` 声明变量 `current`，保存整数 3。编译器从 3 推断出它的类型是 `Int`。`val` 表示初始化后不能重新赋值。
2. 计算 `next(current)` 时，程序读出 3，进入 `next`。这次调用中，`count` 的值就是 3。
3. `return count + 1` 算出 4，结束这次调用，把 4 交回 `main`。这时 `result` 才得到值。
4. `println` 打印括号里的值。新读数是 4，原来的 `current` 仍然是 3。

把完整程序复制到 [Kotlin Playground](https://play.kotlinlang.org/)，选择 JVM 即可运行。`//` 后面是注释。每次运行一个示例，遇到短片段时，按提示保留相应的函数。

### 1.2 参数、实参与返回值

声明里的 `count: Int` 叫作**形参**，通常简称参数。`count` 是名字，`Int` 表示整数类型。调用时写在括号里的 `current` 叫作**实参**，它提供这一次的输入。右括号后的 `: Int` 规定函数要交回一个整数，这次的**返回值**是 4。

连续调用两次 `next`，读数会变成 5 吗？保留 `next`，把 `main` 里的内容换成下面几行。

```kotlin
val current = 3
val first = next(current)
println(first)          // 4
println(next(current))  // 4
println(next(first))    // 5
```

前两次都传入 `current`，所以都从 3 开始算。第三次传入第一次的结果 `first`，才从 4 开始算。把第一次和第三次调用合起来，就是 `next(next(3))`。先算内层得到 4，再算 `next(4)` 得到 5。

### 1.3 Unit 与单表达式函数

`count + 1` 这样能算出一个值的代码叫作**表达式**。如果一个表达式就能给出结果，可以用等号把它写在声明后面，称为**单表达式函数**。

```kotlin
fun next(count: Int): Int = count + 1

fun show(count: Int) {
    println(count)
}

fun main() {
    val number = next(3)
    val done: Unit = show(number)
    println(done)
}
```

`next(3)` 返回 4，此时屏幕上还没有输出。`show(number)` 打印 4，返回 `Unit`，所以 `println(done)` 打印 `kotlin.Unit`。`Unit` 类型只有一个值，也叫 `Unit`。如果调用方只需要函数完成一个操作，比如显示文字，就适合用它。

`fun next(count: Int) = count + 1` 可以从等号右边推断出返回类型 `Int`。像 `show` 这样用花括号写**块体**，省略返回类型就表示返回 `Unit`。若声明了 `: Int`，只写 `count + 1` 会编译失败，必须像第一个例子那样用 `return` 交回结果。

### 1.4 默认参数与具名参数

计数器每次增加的量叫作步长。给函数加上第二个参数 `step: Int = 1`，就把步长的**默认值**设为 1。调用时可以省略步长，也可以传入别的整数。

从 3 开始加 2，和从 2 开始加 3，结果都是 5。怎么知道函数收到的起始读数是哪一个？让 `advance` 先打印两个参数，再返回它们的和。

```kotlin
fun advance(
    count: Int, step: Int = 1
): Int {
    println("count=$count, step=$step")
    return count + step
}

fun main() {
    println(advance(3))
    println(advance(3, 2))
    println(advance(2, 3))
    val n = advance(step = 2, count = 3)
    println(n)
}
```

双引号里的文字叫作**字符串**。其中的 `$count` 和 `$step` 会替换成这次调用的参数值。例如，第一次调用时，`advance` 打印 `count=3, step=1`，随后 `main` 打印返回值 4。

| 实参 | count | step | 结果 |
| --- | --- | --- | --- |
| `3` | 3 | 1 | 4 |
| `3, 2` | 3 | 2 | 5 |
| `2, 3` | 2 | 3 | 5 |
| `step=2, count=3` | 3 | 2 | 5 |

最后两行都先写 2，再写 3。`advance(2, 3)` **按位置**传值，2 交给第一个参数 `count`。最后一行用**具名实参** `step = 2`，明确把 2 交给了 `step`。

<details>
<summary>用名字指定了参数，实参按什么顺序计算？</summary>

这次用 `read` 先打印数字再返回它。把默认步长也写成一次调用 `read(2)`，就能观察默认值何时计算。

```kotlin
fun read(n: Int): Int {
    println(n)
    return n
}

fun advance(
    count: Int, step: Int = read(2)
) = count + step

fun main() {
    val n = advance(
        step = read(2), count = read(3)
    )
    println(n)
    println(advance(read(3)))
}
```

- 第一次打印 2、3、5。调用处先写了 `step = read(2)`，所以先算 2，再算 3。
- 第二次打印 3、2、5。先算显式传入的 `read(3)`，再计算省略的步长 `read(2)`。

具名实参决定值交给谁。显式实参按调用处的书写顺序计算，随后才按参数声明顺序计算需要的默认值。

</details>

<details>
<summary>每次累加的步长个数不固定，怎么用 vararg？</summary>

`vararg` 允许调用方传入零个或多个步长。这个版本把单个 `step` 换成了 `steps`，请连同 `main` 一起替换，单独运行下面的程序。

```kotlin
fun advance(
    count: Int, vararg steps: Int
) = count + steps.sum()

fun main() {
    println(advance(3))        // 3
    println(advance(3, 2))     // 5
    println(advance(3, 1, 2))  // 6
}
```

函数里的 `steps` 是整数数组，`sum()` 把其中的步长加起来。最后一次调用算的是 `3 + (1 + 2)`。如果只写 `advance(3)`，数组为空，步长之和是 0，读数仍为 3。对照前面的例子，默认步长为 1 时，同样的调用会得到 4。

</details>

## 2. 函数类型与函数引用

### 2.1 函数也可以作为值

假设用户先选好「加 1」这条规则，稍后才输入读数。这时还没有数字可以拿来计算，能不能先把规则保存起来？

```kotlin
fun next(count: Int): Int {
    println("进入 next")
    return count + 1
}

fun main() {
    val result = next(3)
    println(result)

    val rule = ::next
    println("已选好规则")
    println(rule(3))
}
```

- `next(3)` 立即打印「进入 next」，`result` 保存返回值 4，下一行打印 4。
- `::next` 是**函数引用**，它把已声明的函数作为值交给 `rule`。程序先打印「已选好规则」，执行 `rule(3)` 时才再次打印「进入 next」，最后打印 4。

### 2.2 如何读懂 (Int) -> Int？

**函数类型约定调用时的输入和输出。** 把 `val rule = ::next` 写成 `val rule: (Int) -> Int = ::next`，就能看清这个约定。箭头左边列出参数类型，右边是返回类型。

| 函数类型 | 调用示例 | 含义 |
| --- | --- | --- |
| `(Int) -> Int` | `rule(3)` | 给一个整数，得到一个整数 |
| `(Int, Int) -> Int` | `add(3, 2)` | 给两个整数，得到一个整数 |
| `() -> Int` | `read()` | 不传参数，得到一个整数 |
| `(Int) -> Unit` | `show(4)` | 给一个整数，执行一次操作 |
| `() -> Unit` | `click()` | 不传参数，执行一次操作 |

加 1 和翻倍都可以用 `(Int) -> Int` 描述。只看类型能知道怎样调用，具体做什么要看函数体。

### 2.3 函数调用与函数引用的区别

把第 2.1 节的声明改成 `val rule: (Int) -> Int = next(3)`，程序会打印几次「进入 next」？

编译时就会报错。左边需要能调用的函数，右边 `next(3)` 的类型却是 `Int`。改回 `::next` 后，就可以用 `rule(3)` 调用它。把最后一行换成 `println(rule.invoke(3))`，输出不变，`rule(3)` 正是 `rule.invoke(3)` 的简写。

<details>
<summary>有同名函数或默认参数时，函数引用怎么选？</summary>

同名函数可以有不同的参数列表，这叫作**重载**。例如，同时声明 `fun next(n: Int) = n + 1` 和 `fun next(n: Double) = n + 1.0`，后者接收浮点数。这时单写 `val rule = ::next` 有歧义。写出 `val rule: (Int) -> Int = ::next`，编译器就能根据**期望类型**选中整数版本。

最后一个参数有默认值时，`::advance` 可以用哪种函数类型接收？先比较 `one` 和 `two` 的声明，再看调用时各传了几个整数。

```kotlin
fun advance(count: Int, step: Int = 1) =
    count + step

fun main() {
    val one: (Int) -> Int = ::advance
    val two: (Int, Int) -> Int =
        ::advance
    println(one(3))     // 4
    println(two(3, 2))  // 5
    // println(two(3))  // 缺少一个实参
}
```

给 `one` 赋值时，编译器把引用适配成只接收一个整数的函数，效果相当于调用 `advance(count)`。`two` 的类型要求两个参数，调用时就得给两个。

</details>

## 3. Lambda 表达式

### 3.1 Lambda 的基本语法

**Lambda 表达式可以直接写出一个函数值。** 如果「加 1」只在一个地方用到，可以就地写下计算过程，省去单独声明 `next` 的步骤。

```kotlin
fun next(count: Int) = count + 1

fun main() {
    val named: (Int) -> Int = ::next
    val added: (Int) -> Int =
        { count: Int -> count + 1 }

    println(named(3))  // 4
    println(added(3))  // 4
}
```

`named` 引用已有函数，`added` 右边的花括号给出新的函数值。两个箭头分别有什么含义？

![函数类型的箭头连接参数类型与返回类型，Lambda 的箭头分隔参数声明与函数体。](/images/kotlin-functions/lambda.svg)

- `(Int) -> Int` 描述**怎样调用**。传入一个整数，得到一个整数。
- `{ count: Int -> count + 1 }` 描述**怎样计算**。箭头左边声明参数，右边是函数体。调用 `added(3)` 时，`count` 取 3，结果为 4。

### 3.2 类型推断与隐式参数 it

上例把参数类型 `Int` 写了两遍。编译器能根据一侧的信息补全另一侧，这叫作**类型推断**。用下面任一行替换 `added` 的声明，去掉行首的 `//` 后，`added(3)` 都得到 4。

```kotlin
val added: (Int) -> Int = { n -> n + 1 }
// val added: (Int) -> Int = { it + 1 }
// val added = { n: Int -> n + 1 }
```

- 前两行的左边已经写明输入是一个 `Int`，右边可以省略 `: Int`。已知只有一个参数时，还可以省去 `n ->`，用隐式名字 `it` 指代它。
- 第三行保留 `n: Int`，从右边推断整个函数类型。单独写 `val added = { it + 1 }` 时，两边都缺少参数信息，编译器无法确定 `it` 指谁。

### 3.3 最后一个表达式与返回值

在计算前加一行日志，看看哪些操作会执行，哪些值会交给调用方。

```kotlin
fun main() {
    val rule: (Int) -> Int = { n ->
        println("读到 $n")
        n + 1
    }
    val show: (Int) -> Unit = {
        rule(it)
    }

    println(rule(3))
    println(show(3))
}
```

- `rule(3)` 打印「读到 3」，返回 `4`。Lambda 正常执行到末尾时，最后一个表达式 `n + 1` 给出结果。把两行调换，末尾的 `println` 返回 `Unit`，与要求的 `Int` 不符，编译失败。
- `show(3)` 也打印「读到 3」，外层的 `println` 却打印 `kotlin.Unit`。`show` 的期望返回类型是 `Unit`，Kotlin 允许它丢弃 `rule(it)` 算出的 4。计算和打印仍然发生。

## 4. 高阶函数

### 4.1 将函数作为参数传递

**如果一个函数接收或返回另一个函数，就称它为高阶函数。**

`next(next(3))` 连续加两次 1，`double(double(3))` 连续翻两次倍。两者都把第一次的结果交给第二次调用。可以把相同的步骤写进 `twice`，让调用方选择计算规则。

```kotlin
fun next(count: Int) = count + 1
fun double(count: Int) = count * 2

fun twice(
    start: Int, rule: (Int) -> Int
): Int {
    val first = rule(start)
    return rule(first)
}

fun main() {
    println(twice(3, ::next))    // 5
    println(twice(3, ::double))  // 12
}
```

调用 `twice(3, ::next)` 时，`start` 取 3，`rule` 引用 `next`。于是 `rule(start)` 算出 4，`rule(first)` 算出 5。换成 `::double`，两次计算就变成了乘法。

![twice 从 3 出发，加 1 两次得到 4、5，翻倍两次得到 6、12。](/images/kotlin-functions/twice.svg)

为什么要求 `(Int) -> Int`？第一次的输出要能作为第二次的输入。传入 `{ n -> println(n) }` 只能交回 `Unit`，无法供下一次使用，编译器会指出类型不匹配。

### 4.2 尾随 Lambda

**当函数声明中的最后一个参数是函数类型时，传给它的 Lambda 可以写在圆括号外面。** 这种写法叫作[尾随 Lambda](https://kotlinlang.org/docs/lambdas.html#passing-trailing-lambdas)。

`twice` 的最后一个参数 `rule` 的类型是 `(Int) -> Int`。所以 `twice(3, { n -> n + 1 })` 可以写成 `twice(3) { n -> n + 1 }`，再简写成 `twice(3) { it + 1 }`。如果移出 Lambda 后没有其他实参，空括号也可以省略。

只有一段 Lambda，怎样知道它执行了几次？保留 `twice`，把 `main` 的内容换成下面几行。

```kotlin
val result = twice(3) { n ->
    println("收到 $n")
    n + 1
}
println("结果 $result")
```

依次打印「收到 3」「收到 4」「结果 5」。两次日志分别来自 `rule(start)` 和 `rule(first)`。把 `twice` 的最后一行改成 `return first`，就只会看到「收到 3」「结果 4」。**函数类型保持不变，调用次数由 `twice` 的实现决定。**

<details>
<summary>同一个 Lambda，为什么会得到 XB 和 AX？</summary>

当两个参数都接收函数，而且都有默认值时，先判断 Lambda 传给了谁。下面的 `String` 表示字符串类型，`+` 把左右两段文字拼在一起。

```kotlin
fun pair(
    left: () -> String = { "A" },
    right: () -> String = { "B" }
) = left() + right()

fun main() {
    println(pair({ "X" }))  // XB
    println(pair { "X" })   // AX
}
```

- `pair({ "X" })` 按位置传给第一个参数，等价于 `pair(left = { "X" })`。`right` 沿用默认值，得到 `"XB"`。
- `pair { "X" }` 把尾随 Lambda 传给最后一个参数，等价于 `pair(right = { "X" })`。`left` 沿用默认值，得到 `"AX"`。

两次调用都只写了一个实参。改写前，先确认这个实参对应的就是声明中的最后一个参数。

</details>

### 4.3 将函数作为返回值

如果用户先选定步长 2，以后每次只提供当前读数，就可以用一个函数先生成「加 2」这条规则。

```kotlin
fun makeStep(step: Int): (Int) -> Int {
    return { count -> count + step }
}

fun main() {
    val plusTwo = makeStep(2)
    println(plusTwo(3))      // 5
    println(plusTwo(8))      // 10
    println(makeStep(2)(3))  // 5
}
```

`makeStep` 的返回类型是完整的 `(Int) -> Int`。`makeStep(2)(3)` 可以分两步读。

1. `makeStep(2)` 接收步长 2，交回一个等待读数的函数。
2. 用 3 调用这个函数，`count` 得到 3，这时才执行 `3 + 2`。

第二步时，`makeStep` 的调用已经结束。为什么还能读到它的参数 `step`？

## 5. 闭包与变量捕获

### 5.1 什么是闭包？

一个名字能在代码中使用的范围叫作**作用域**。在 `{ count -> count + step }` 中，`count` 是调用 Lambda 时传进来的，`step` 来自外层函数 `makeStep`。

函数使用外层作用域里的局部变量或参数，这种行为叫作**捕获**。函数和它捕获的环境一起构成**闭包**。在 `main` 里不能直接用 `step` 这个名字，但调用 `plusTwo(3)` 时，函数体仍能读到它捕获的 2。

### 5.2 捕获变量与保存当前值的区别

函数参数 `step` 是只读的。换成允许重新赋值的 `var`，看看创建函数后再改步长，下一次调用会用哪个值。把下面的代码放进空的 `main`。

```kotlin
var step = 1
val saved = step
val live: (Int) -> Int = { it + step }
val fixed: (Int) -> Int = { it + saved }

println(live(3))   // 4
println(fixed(3))  // 4
step = 2
println(live(3))   // 5
println(fixed(3))  // 4
```

两个函数都捕获了外层变量。`live` 每次执行都读取 `step`，能看到后来的 2。`fixed` 读取 `saved`，其中仍是整数 1。用户修改步长后，如果要立即生效，就用 `live`。如果这一轮要保持原步长，就在每轮开始时保存一次步长并创建 `fixed`。

### 5.3 计数器如何保存状态？

`plusTwo(3)` 每次从 3 开始。要让计数器记住上次的结果，可以在创建时给它一个 `count`，以后每次调用都更新同一个变量。

```kotlin
fun makeCounter(start: Int): () -> Int {
    var count = start
    return {
        count = count + 1
        count
    }
}

fun main() {
    val a = makeCounter(3)
    val alias = a
    val b = makeCounter(3)

    println(a())      // 4
    println(alias())  // 5
    println(b())      // 4
    println(a())      // 6
}
```

`() -> Int` 表示调用时不传参数，返回一个整数。第一次调用 `a()`，函数读出 3，写回 4，末尾的 `count` 再把 4 交给调用方。

![a 和 alias 共用第一份读数，b 使用另一份从 3 开始的读数。](/images/kotlin-functions/closures.svg)

`makeCounter(3)` 执行了两次，创建了两份独立的 `count`。`val alias = a` 给同一个函数值起了另一个名字，所以 `alias()` 接着 `a()` 的结果往下数。`val` 限制的是给 `a` 重新赋值，闭包内部的 `var count` 仍然可以改变。

**为什么连点两次，屏幕上却都是 1？** 保留 `makeCounter`，把 `main` 的内容换成下面几行。字符串里用 `${…}` 可以放入计算结果，这里每行模拟两次点击。

```kotlin
val reset = {
    var count = 0
    count = count + 1
    count
}
val fresh = { makeCounter(0)() }
val shared = makeCounter(0)

println("${reset()}、${reset()}")
println("${fresh()}、${fresh()}")
println("${shared()}、${shared()}")
```

| 点击时执行 | 两次读数 | `count` 何时初始化 |
| --- | --- | --- |
| `reset()` | 1、1 | 每次进入 Lambda 都执行 `var count = 0` |
| `fresh()` | 1、1 | 每次都新建计数器，只向它要一次读数 |
| `shared()` | 1、2 | 创建一次，两次点击共用同一个计数器 |

`makeCounter(0)()` 的第一对括号创建计数器，第二对立刻调用它。排查时既要看变量写在哪里，也要看计数器创建了几次。这里按顺序模拟点击，多线程更新同一个计数器时还需要同步读、改、写这三步。

### 5.4 Android 点击事件与回调

上一节的 `a()` 直接返回新读数。现在让计数器在读数变化时主动通知界面。假设目标为 3，页面打开显示 0，前三次点击依次显示 1、2、3。第四次点击后数字保持 3，界面也不应再收到通知。

**回调**是交给另一段代码、由它在约定时机调用的函数。这里把显示读数的函数 `show` 交给计数器。

在 `val click = makeClick(3, show)` 中，3 传给参数 `limit`，`show` 是传入的回调，`click` 保存返回的函数。

| 名字 | 类型 | 职责 |
| --- | --- | --- |
| `limit` | `Int` | 限定次数 |
| `show` | `(Int) -> Unit` | 显示读数 |
| `click` | `() -> Unit` | 响应点击 |

把下面的函数写入 `Counter.kt`。先找出哪一次 `show` 在创建时执行，哪一次要等到点击后才执行。

```kotlin
fun makeClick(
    limit: Int,
    show: (Int) -> Unit
): () -> Unit {
    require(limit >= 0)
    var count = 0
    show(count)

    return {
        if (count < limit) {
            count = count + 1
            show(count)
        }
    }
}
```

1. 调用 `makeClick` 时，`require(limit >= 0)` 检查上限。传入负数会抛出 `IllegalArgumentException`。检查通过后，计数器立即执行 `show(0)`，然后把 `return` 后面的 Lambda 交给调用方，保存为 `click`。
2. 调用 `click()` 时，`if (count < limit)` 判断读数是否低于上限。满足条件才加 1 并调用 `show`。第四次点击时，`count` 和 `limit` 都是 3，程序会跳过 `if` 中的两行代码。

<details>
<summary>不用 Android 设备，怎样验证每次点击都在正确的时机通知界面？</summary>

在 `Counter.kt` 末尾加上 `main`。用一个列表代替屏幕。`mutableListOf<Int>()` 创建空列表，`add` 追加每次收到的读数。`==` 比较两个列表的内容和顺序，`check` 在条件不成立时抛出异常。

```kotlin
fun main() {
    val seen = mutableListOf<Int>()
    val show: (Int) -> Unit = {
        seen.add(it)
    }
    val click = makeClick(3, show)
    check(seen == listOf(0))
    click()
    check(seen == listOf(0, 1))
    click()
    check(seen == listOf(0, 1, 2))
    click()
    check(seen == listOf(0, 1, 2, 3))
    click()
    check(seen == listOf(0, 1, 2, 3))

    seen.clear()
    val noMore = makeClick(0, show)
    noMore()
    check(seen == listOf(0))
    println("检查通过")
}
```

为什么每次点击都要检查？假如前两次点击没有通知，第三次才连续发出 1、2、3，最终列表仍是 `[0, 1, 2, 3]`。逐次检查能在第一次点击时发现问题。

第四次点击后，列表应保持不变。重复通知一次会多出一个 3。`seen.clear()` 清空列表后再测上限为 0 的情况，这时应该只收到初始读数。

这里用到了第 3.3 节的规则。`show` 的返回类型是 `Unit`，所以 `seen.add(it)` 的布尔结果被丢弃，读数仍会加入列表。

</details>

接入 Android 时，在同一文件中保留 `makeClick`，去掉测试用的 `main`，加入下面的函数。`Button` 是按钮，`TextView` 用来显示文字。页面创建好两个控件后，在界面线程调用一次 `bindCounter(button, output)`。

```kotlin
fun bindCounter(
    button: android.widget.Button,
    output: android.widget.TextView
) {
    val click = makeClick(3) { n ->
        output.text = n.toString()
    }
    button.setOnClickListener { _ ->
        click()
    }
}
```

![绑定时 makeClick 先显示 0，再注册监听器。点击时 onClick 调用 click，show 显示 1。](/images/kotlin-functions/click.svg)

1. **绑定时**，`makeClick` 立即执行 `show(0)`。第一个 Lambda 把 0 转成字符串 `"0"`，写入 `output.text`。随后按钮保存第二个 Lambda 对应的监听器。
2. **点击时**，按钮执行监听器。第二个 Lambda 调用 `click()`，读数变成 1，`show(1)` 再次执行第一个 Lambda。

[`View.OnClickListener`](https://developer.android.com/reference/android/view/View.OnClickListener) 是只有一个抽象方法 `onClick(View)` 的 Java 接口。Kotlin 可以把签名匹配的 Lambda 转为这个接口的实现，这叫作 **SAM 转换**。`_` 表示忽略传入的控件，里面的 `click()` 自己不需要参数。

下面两行分别摘自 Android [View.java](https://android.googlesource.com/platform/frameworks/base/+/master/core/java/android/view/View.java) 的两个方法。`setOnClickListener` 通过赋值保存监听器，再次注册会替换旧值。`performClick` 确认监听器存在后才调用它。

```java
getListenerInfo().mOnClickListener = l;
li.mOnClickListener.onClick(this);
```

<details>
<summary>在 Android 页面上运行完整示例</summary>

在 Android Views 工程中，保留 `MainActivity.kt` 顶部原有的 `package` 行，把其余内容替换为下面的代码。`Counter.kt` 放在同一个包下，文件开头使用相同的 `package` 行。

```kotlin
import android.app.Activity
import android.os.Bundle
import android.view.Gravity
import android.widget.*

class MainActivity : Activity() {
    override fun onCreate(
        state: Bundle?
    ) {
        super.onCreate(state)
        val output = TextView(this)
        val button = Button(this)
        button.text = "完成一次"

        val page = LinearLayout(this)
        page.orientation =
            LinearLayout.VERTICAL
        page.gravity = Gravity.CENTER
        page.addView(output)
        page.addView(button)
        setContentView(page)
        bindCounter(button, output)
    }
}
```

启动后预期显示 0，连续点四次，依次看到 1、2、3、3。重新执行 `bindCounter` 会创建新的一轮计数，读数回到 0。

</details>

### 5.5 闭包的生命周期与内存泄漏

旋转屏幕导致页面重建时，重新绑定会把读数重置为 0。能把旧的 `click` 存到全局变量里继续用吗？

全局变量 → `click` → `show` → 旧 `TextView` → 旧 `Activity`

`click` 捕获了 `show`，`show` 用到了 `output`，而 `TextView(this)` 把当前页面 `Activity` 作为控件的上下文。再次调用旧的 `click` 会更新旧控件。即使一直不调用，只要全局变量还持有它，旧页面也无法回收。

需要继续计数时，可以用 [ViewModel 或保存实例状态](https://developer.android.com/topic/libraries/architecture/saving-states) 保留**当前次数**，让新页面用它初始化计数器并绑定新控件。回调若注册在比页面存活更久的对象上，页面退出时要解除订阅。

## 6. 进阶：Lambda 的底层实现与内联

### 6.1 Lambda 在 JVM 中如何执行？

`twice(3) { it + 1 }` 只写了一次加法，为什么执行了两次？可以用 JDK 自带的 `javap` 查看 Java 虚拟机（JVM）执行的指令，也就是**字节码**。在这个实验中，编译器把 `Inspect.kt` 里的顶层函数编译成 `InspectKt` 类的静态方法。

<details>
<summary>展开复现实验，查看 Inspect.kt 和编译命令</summary>

将程序保存为 `Inspect.kt`。`twice` 与 `twiceInline` 的函数体相同，后者多了一个 `inline` 关键字。

```kotlin
fun twice(
    start: Int, rule: (Int) -> Int
): Int {
    val first = rule(start)
    return rule(first)
}

inline fun twiceInline(
    start: Int, rule: (Int) -> Int
): Int {
    val first = rule(start)
    return rule(first)
}

fun regular(n: Int) =
    twice(n) { it + 1 }
fun inlined(n: Int) =
    twiceInline(n) { it + 1 }
fun supplied(
    n: Int, rule: (Int) -> Int
) = twiceInline(n, rule)

fun makeCounter(start: Int): () -> Int {
    var count = start
    return {
        count = count + 1
        count
    }
}

fun main() {
    println(regular(3))
    println(inlined(3))
    println(supplied(3) { it + 1 })
    val next = makeCounter(3)
    println(next())
    println(next())
}
```

在装有 Kotlin 命令行工具和 JDK 的终端中，进入文件所在目录，依次执行下面三条命令。

```sh
kotlinc Inspect.kt -jvm-target 17 -d out
kotlin -classpath out InspectKt
javap -classpath out -p -c InspectKt
```

第二条命令依次输出 `5、5、5、4、5`。第三条命令中，`-p` 显示私有方法，`-c` 列出指令。

</details>

先找 `fun regular(n: Int) = twice(n) { it + 1 }` 对应的 `regular(int)` 方法，再进入它调用的 `twice`。下面只摘录关键指令，冒号前的数字是它们在方法内的偏移量。

```text
regular
 1: invokedynamic    // 取得 Function1
 6: invokestatic     // 调用 twice

twice
11: invokeinterface  // rule(start)
28: invokeinterface  // rule(first)
```

`Function1` 是表示单参数函数的接口。`regular` 里的 `invokedynamic` 在这里取得代表加 1 规则的函数对象。`twice` 中的两条 `invokeinterface` 都调用了 `Function1.invoke`。第一次传入 3，交回 4。第二次传入 4，交回 5。

<details>
<summary>参数和结果都是 Int，为什么还有装箱和拆箱？</summary>

在 `twice` 第一次调用 `invoke` 的前后，还能看到 `Integer.valueOf` 和 `Number.intValue`。前者把整数 3 包装为对象，叫作**装箱**，后者从返回的对象中取出整数 4，叫作**拆箱**。

`Function1` 的输入和输出使用类型参数。经过[类型擦除](https://kotlinlang.org/docs/generics.html#type-erasure)，`invoke` 的方法描述符中，参数写作 `(Ljava/lang/Object;)`，返回类型写作 `Ljava/lang/Object;`。两处都要求对象。做加法本身用的是整数，通过这个通用接口传递时才需要包装。

</details>

### 6.2 外层函数结束后，变量为什么还存在？

`Inspect.kt` 的 `main` 只调用一次 `makeCounter(3)`。随后两次调用 `next()`，一次得到 4，一次得到 5。`makeCounter` 早已返回，第二次调用从哪里读到了 4？

在 `makeCounter(int)` 中找下面几条指令。

```text
 0: new            // 创建 Ref$IntRef
10: putfield       // 写入 element
13: aload_1        // 取出同一个对象的引用
14: invokedynamic  // 取得 Function0
```

起始值 3 写进了 `Ref$IntRef` 对象的 `element` 字段。偏移量 14 处的指令接收这个对象的引用，返回一个实现了 `Function0` 接口的函数对象。`Function0` 表示**调用时**不接收参数。`next()` 能找到读数，是因为它在**创建时**就拿到了保存读数的对象。

再找 `makeCounter$lambda$0`。`getfield → iadd → putfield` 对应读出、加 1、写回，最后再用 `getfield` 读出新值并返回。第一次读 3 写 4，第二次读 4 写 5。这也解释了第 5.3 节的结果。`alias = a` 继续使用同一份读数，再调用一次 `makeCounter(3)` 才会创建另一份。

<details>
<summary>为什么有的编译结果里，Lambda 会单独生成一个 class 文件？</summary>

从 [Kotlin 2.0](https://kotlinlang.org/docs/whatsnew20.html#generation-of-lambda-functions-using-invokedynamic) 开始，Kotlin/JVM 默认用 `invokedynamic` 生成 Lambda。保留第 6.1 节的 `Inspect.kt`，只改变 Lambda 的生成方式，输出到另一个目录，方便对照。

在 macOS 或 Linux 终端中执行下面的命令。行末的 `\` 表示命令还没结束。最后一行的单引号保留类名中的 `$`。

```sh
kotlinc Inspect.kt -jvm-target 17 \
    -Xlambdas=class -d out-class
kotlin -classpath out-class InspectKt
javap -classpath out-class -p -c \
    'InspectKt$makeCounter$1'
```

程序仍然输出 `5、5、5、4、5`。这次多了一个 `InspectKt$makeCounter$1.class` 文件。在 `javap` 的输出中，找到字段 `$count`，再跟着它读两处代码。

- 构造方法把 `Ref$IntRef` 的引用存入 `$count`。
- `invoke()` 先读 `$count` 找到那个对象，再读写它的 `element` 字段。

两次实验都能解释为什么第二次调用从 4 开始。函数持有同一个对象的引用，第一次写回的 4 留在了 `element` 里。具体类名、字段名和指令偏移会随编译器版本和选项变化。

</details>

### 6.3 inline 如何改变函数调用？

`inline` 允许编译器把函数体和符合条件的 Lambda 展开到调用处，称为**内联**。给 `twice` 加上 `inline` 并改名为 `twiceInline`，函数体保持不变。用同一个输入 3 和加 1 的规则，下面三种写法都得到 5。

| 方法 | 源码写法 | 关键指令 |
| --- | --- | --- |
| `regular` | `twice`，直接写加法 | 调用 `twice` |
| `inlined` | `twiceInline`，直接写加法 | 两次 `iadd` |
| `supplied` | `twiceInline`，传入 `rule` | 两次 `invoke` |

后两行的字节码都没有调用 `twiceInline`。在 `inlined` 中，编译器能看到具体的加法，直接生成两条整数加法指令 `iadd`。在 `supplied` 中，调用者还可能传入翻倍规则。编译器展开了 `twiceInline` 的函数体，仍然保留了两次对 `rule` 的调用。

只看 `twiceInline` 自身，仍能找到 `invoke`，所以要检查**调用点**。运行时还可能继续优化，Android 构建还会生成 DEX。实际耗时与分配次数需要在目标环境测量。

### 6.4 局部返回与非局部返回

如果当前读数为负，这一步先校正为 0，下一步再加 1。从 −1 开始，期望得到 −1 → 0 → 1。下面用 `return@twiceInline` 提前结束当前这一次 Lambda 调用。

```kotlin
inline fun twiceInline(
    start: Int, rule: (Int) -> Int
): Int {
    val first = rule(start)
    return rule(first)
}

fun corrected(start: Int): Int {
    val result = twiceInline(start) {
        println("收到 $it")
        if (it < 0) return@twiceInline 0
        it + 1
    }
    println("两步完成")
    return result
}

fun main() {
    println(corrected(-1))
}
```

`@twiceInline` 是标签，取自接收这个 Lambda 的函数名。先运行一次，再把 `return@twiceInline 0` 改成 `return 0`，只改变这一处。

| 观察点 | 带标签返回 | 直接返回 |
| --- | --- | --- |
| 0 交给谁 | 变量 `first` | `corrected` 的调用方 |
| 第二次输入 | 0 | 没有第二次调用 |
| 打印「两步完成」 | 会 | 不会 |
| 最终结果 | 1 | 0 |

带标签的写法只结束当前这次 Lambda 调用，叫作**局部返回**。这里的 Lambda 可以直接展开到 `corrected` 中，所以 `return 0` 能结束外层函数 `corrected`，这叫作**非局部返回**。去掉 `inline` 再试，带标签的写法仍然有效，直接写 `return 0` 会编译失败。

<details>
<summary>匿名函数、noinline 和 crossinline 怎样影响返回路径？</summary>

用 `fun` 省略名字可以写出**匿名函数**。把 `corrected` 中给 `result` 赋值的部分换成以下写法。这里的 `return 0` 结束匿名函数，第二次计算仍会执行，最终得到 1。

```kotlin
val result = twiceInline(
    start, fun(n: Int): Int {
        if (n < 0) return 0
        return n + 1
    }
)
```

如果把操作留到点击时再执行，原来的函数可能早已结束，点击代码就无法从那次调用里返回。下面给点击操作加一个日志开关。`enabled` 是布尔值，`true` 表示开启，`false` 表示关闭。

```kotlin
inline fun withLog(
    enabled: Boolean,
    noinline click: () -> Unit,
    crossinline log: () -> Unit
): () -> Unit {
    if (!enabled) return click
    return {
        log()
        click()
    }
}

fun main() {
    val click = { println("执行") }
    val logged = withLog(true, click) {
        println("收到点击")
    }
    println("等待点击")
    logged()
}
```

- 开启时，依次打印「等待点击」「收到点击」「执行」。`withLog` 返回了一个新的 Lambda。`crossinline` 允许把 `log` 内联到这个 Lambda 里，同时禁止它做非局部返回。
- 把 `true` 改成 `false`，只打印「等待点击」「执行」。`!enabled` 表示开关关闭。`noinline` 让 `click` 保持为普通函数值，可以直接把它返回给调用方。

</details>

## 7. 总结与自测

读到函数值时，先找出它在哪里创建，再看谁在什么时候调用它，最后检查哪些变量会留到下一次。

### 7.1 如何阅读复杂的函数类型？

给 `build` 和 `step` 写出合适的函数类型。哪一行才真正做加法？

```kotlin
fun makeStep(step: Int): (Int) -> Int =
    { count -> count + step }

fun main() {
    val build = ::makeStep
    val step = build(2)
    val number = step(3)
    println(number)
}
```

<details>
<summary>核对两次调用的参数和结果</summary>

`build` 可声明为 `(Int) -> (Int) -> Int`。箭头向右结合，即 `(Int) -> ((Int) -> Int)`。`build(2)` 得到 `(Int) -> Int` 类型的 `step`，记住了步长 2。直到 `step(3)` 才做加法，结果为 5。两次调用可连写成 `build(2)(3)`。如果类型是 `(Int, Int) -> Int`，就得一次传入两个整数。

</details>

### 7.2 保存计算结果与保存计算规则

先预测三行输出。`next` 是 `sumTwo` 接收的函数参数。程序总共调用了几次 `next()`？`main` 里定义的 `read` 总共执行了几次？

```kotlin
fun sumTwo(next: () -> Int) =
    next() + next()

fun main() {
    var count = 0
    val read = {
        count = count + 1
        count
    }
    val saved = read()
    println(sumTwo { saved })
    println(sumTwo(read))
    println(count)
}
```

<details>
<summary>逐次核对读数</summary>

依次输出 `2、5、3`。看每一步传给 `next` 的是哪一个函数。

1. `val saved = read()` 先执行一次 `read`，把 `count` 加到 1，`saved` 保存整数 1。
2. `sumTwo { saved }` 传入一个只读取 `saved` 的 Lambda。两次 `next()` 都得到 1，和为 2。`count` 仍是 1。
3. `sumTwo(read)` 把 `read` 本身传进去。两次 `next()` 分别把 `count` 加到 2 和 3，和为 5。

两次 `sumTwo` 共调用 `next()` **4 次**，只有后两次执行了 `read`。加上第 1 步，`read` 总共执行 **3 次**，所以最后的 `count` 是 3。

</details>

### 7.3 实现一个失败后自动重试的高阶函数

写一个 `retryOnce`，接收一个无参数的操作。操作返回布尔值 `Boolean`，`true` 表示成功，`false` 表示失败。首次成功就结束，失败才再试一次。想一想，如果只传入第一次的结果，还能再次执行这个操作吗？

| 操作结果 | 最终结果 | 执行次数 |
| --- | --- | --- |
| 第一次就成功 | `true` | 1 |
| 先失败再成功 | `true` | 2 |
| 两次都失败 | `false` | 2 |

<details>
<summary>查看实现与三组测试</summary>

```kotlin
fun retryOnce(
    attempt: () -> Boolean
): Boolean {
    if (attempt()) return true
    return attempt()
}

fun test(
    successAt: Int,
    expected: Boolean,
    times: Int
) {
    var calls = 0
    val result = retryOnce {
        calls = calls + 1
        calls == successAt
    }
    check(result == expected)
    check(calls == times)
}

fun main() {
    test(1, true, 1)
    test(2, true, 2)
    test(3, false, 2)
    println("三组检查通过")
}
```

`successAt` 指定第几次尝试才成功。两条 `check` 分别核对结果和次数。第一组能发现成功后多试一次的问题。第二组能发现重复读取第一次结果的错误。第三组要到第 3 次才会成功，`retryOnce` 应在第 2 次失败后停止。

</details>

`twice` 连续调用两次，把第一次的结果交给第二次。`retryOnce` 根据第一次的结果决定是否再次调用。**传入 `attempt()` 算出的布尔值，接收方只能知道这一次是否成功。传入函数 `attempt`，接收方就能决定什么时候执行、执行几次。**

[返回 Android 技术地图](/android/#language)

### 参考与复现

- [函数与参数](https://kotlinlang.org/docs/functions.html)、[求值顺序](https://kotlinlang.org/spec/expressions.html#function-calls-and-property-access)、[默认参数与函数引用](https://kotlinlang.org/docs/whatsnew14.html#references-to-functions-that-include-parameters-with-default-values)。
- [Lambda 与高阶函数](https://kotlinlang.org/docs/lambdas.html)、[内联与非局部返回](https://kotlinlang.org/docs/inline-functions.html)、[返回与标签](https://kotlinlang.org/docs/returns.html)。
- [JVM 顶层函数](https://kotlinlang.org/docs/java-to-kotlin-interop.html#package-level-functions)、[Lambda 生成方式](https://kotlinlang.org/docs/whatsnew20.html#generation-of-lambda-functions-using-invokedynamic)、[JVM 指令集](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html)、[SAM 转换](https://kotlinlang.org/docs/java-interop.html#sam-conversions)。

示例在 Kotlin/JVM 2.3.20、JDK 21.0.11 下验证，目标为 JVM 17。点击顺序与边界用例在 JVM 上模拟。Android 页面用 SDK 36 编译，经 Build Tools 37.0.0 的 D8 转换为 DEX，源码对照 SDK Sources 36.1 的 `View.java`。未在设备上运行。
