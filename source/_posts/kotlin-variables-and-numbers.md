---
title: Kotlin 变量、空安全与数值运算
date: 2026-12-14 21:57:20
categories:
  - 移动开发
  - Android
tags: [Kotlin, 类型推断, 空安全, 可空类型, 数值运算]
---

## 1. 变量的声明与赋值

**变量用来保存值。** 通过变量名可以读到这个值，变量的类型决定它能保存哪些值、可以参与哪些运算。

`val age: Int = 18` 声明了名为 `age` 的只读变量。`val` 表示初始化后不能重新赋值，冒号后的 `Int` 表示整数类型，等号右边的 `18` 是初始值。

![val 表示只读，age 是变量名，Int 是类型，18 是初始值。](/images/kotlin-variables/declaration.svg)

<!-- more -->

### 1.1 计算新值会改变原来的值吗？

```kotlin
fun main() {
    val age: Int = 18
    val nextAge: Int = age + 1
    println(nextAge)  // 19
    println(age)      // 18
}
```

`fun main()` 是这段程序的入口，花括号内的语句从上到下执行。第一行给 `age` 起名并指定类型，这叫**声明**。给它第一个值 `18`，叫**初始化**。

第二行读出 `age` 的值，算出 `19`，再把结果交给 `nextAge`。像 `age + 1` 这样能算出一个值的代码叫**表达式**。最后两行用 `println` 打印结果。整个过程中，`age` 一直是 `18`。

可以把程序粘贴到 [Kotlin Playground](https://play.kotlinlang.org/)，选择 JVM 运行。下文的短片段分别替换 `main` 花括号里的内容，带 `fun main()` 的示例整段运行。`//` 后面是注释。

### 1.2 什么时候用 val，什么时候用 var？

如果程序要持续记录当前年龄，过完生日就得把新值写回 `age`。这叫**重新赋值**。

```kotlin
var age: Int = 18
val before: Int = age
age = age + 1

println(before)  // 18
println(age)     // 19
// before = 19   // 编译失败
```

读 `age = age + 1` 时先看右边。取出旧值 `18`，加一得到 `19`，再把 `19` 写回左边。`before` 保存的是赋值那一刻读到的整数，之后不会跟着 `age` 更新。

只需赋值一次的局部变量用 `val`，确实需要写回新值时再用 `var`。

<details>
<summary>如果 val 保存的是列表，列表里的内容还能变吗？</summary>

`mutableListOf` 创建一个可修改的列表，`add` 在末尾追加元素。试着预测下面两次打印的内容。

```kotlin
var scores = mutableListOf(80, 90)
val sameScores = scores

scores.add(100)
println(sameScores)  // [80, 90, 100]

scores = mutableListOf(60)
println(sameScores)  // [80, 90, 100]
```

两个变量最初保存的是同一份列表的**引用**。调用 `add` 修改了这份列表，从两个变量都能看到新内容。

![scores 和 sameScores 指向同一份列表，追加 100 后都能读到它。](/images/kotlin-variables/references.svg)

最后一次赋值让 `scores` 指向新列表。`sameScores` 的引用从未改变，这正是局部变量 `val` 在这里保证的事。

![scores 改为指向只含 60 的新列表，sameScores 仍指向原列表。](/images/kotlin-variables/reassignment.svg)

</details>

## 2. 类型推断与转换

### 2.1 省略类型后，编译器怎么读这行代码？

```kotlin
var age = 18
age = 19
// age = 19.5  // 编译失败
```

省略 `: Int` 后，编译器根据初始值推断出 `age` 的类型。这个过程叫**类型推断**。`var` 允许重新赋值，每次写入的值仍须符合声明时确定的类型。

直接写在代码里的 `18`、`18.0` 和 `"18"` 都是**字面量**。没有指定目标类型时，写法和取值范围会影响推断结果。

| 字面量 | 类型 | 推断依据 |
| --- | --- | --- |
| `18` | `Int` | 在 32 位有符号整数范围内 |
| `18L` | `Long` | 后缀 `L` 指定 64 位整数 |
| `3_000_000_000` | `Long` | 超过 `Int` 上限 |
| `18.0` | `Double` | 小数默认用双精度 |
| `18.0f` | `Float` | 后缀 `f` 指定单精度 |
| `"18"` | `String` | 双引号表示字符串 |

`Int` 的范围是 −2,147,483,648 到 2,147,483,647。数字里的下划线只方便阅读。给 `18` 加上引号却会改变 `+` 的含义。

```kotlin
println(18 + 1)    // 19
println("18" + 1)  // 181
```

第一行做整数加法。第二行的左边是字符串，`+` 把右边的 `1` 转成文字，拼到 `"18"` 后面。要对输入框里的文字做加法，需要先从中读出数字。

### 2.2 什么时候需要显式转换？

`age` 的值就是 `18`。为什么赋给 `Long` 时，写 `18` 能通过编译，写 `age` 却不行？

```kotlin
val age = 18
val a: Long = 18
// val b: Long = age  // 编译失败
val c: Long = age.toLong()
println(a == c)       // true
```

`val a: Long = 18` 给了整数字面量一个目标类型，`18` 又在 `Long` 的取值范围内，编译器可以直接按 `Long` 理解它。读到 `age` 时，编译器面对的已经是一个 `Int` 值。Kotlin 要求在这种赋值中明确写出转换，`toLong()` 返回转换后的新值。

<details>
<summary>Int 和 Long 都是 Number，为什么不能互相赋值？</summary>

`Number` 是多种数值类型的共同上层类型。沿图中的连线往上看，`Int` 能交给 `Number`，`Long` 也能交给 `Number`。两条路径都没有从 `Int` 通往 `Long`。

![常见非空类型。Int 和 Long 同属 Number，String、Char 和 Boolean 也都属于 Any。](/images/kotlin-variables/types.svg)

```kotlin
val number: Number = 18
println(number.toLong())  // 18
```

`Number` 也可以保存 `18.5`。如果把上面的 `18` 改成 `18.5`，`toLong()` 会舍去小数部分，结果仍为 `18`。转换能否保留原值，要看具体的类型和数值。

</details>

### 2.3 表达式的类型由谁决定？

```kotlin
val count = 10
val result = count + 2.5
println(result)  // 12.5
```

`count` 是 `Int`，`2.5` 是 `Double`。Kotlin 为不同的操作数提供了多种加法。这里的 `count + 2.5` 对应 `count.plus(2.5)`，选中的是接收 `Double`、返回 `Double` 的那一种。编译器由此推断出 `result` 的类型。

![count 是 Int，2.5 是 Double，相加得到 Double，result 的值为 12.5。](/images/kotlin-variables/inference.svg)

读一串运算时也可以这样做。**先确定每一步的操作数类型，再把这一步的结果带入下一步。**

<h2 id="null-safety">3. 空安全与可空类型</h2>

### 3.1 没有值、空字符串和零

`null` 表示没有值。`String` 要求有一个字符串，哪怕它的长度是 0。给类型加上 `?`，写成 `String?`，就允许它额外接受 `null`。这种类型叫**可空类型**。

![String? 包含 String 的所有值和 null。空串、空格、字符串 0 和字符串 null 都属于 String。](/images/kotlin-null-safety/nullable-type.svg)

```kotlin
val missing: String? = null
val empty: String = ""
val zero: String = "0"

println(missing == null)  // true
println(empty.length)     // 0
println(zero.length)      // 1
// val bad: String = null  // 编译失败
```

`==` 比较两个值是否相等，`.length` 读取字符串的长度。`""` 是一个长度为 0 的字符串，`"0"` 有一个字符，`null` 则没有可供读取的字符串。

`val`、`var` 和 `?` 回答两个独立的问题。`val text: String? = null` 已经完成初始化，不能再写入 `"0"`。`var text: String = ""` 可以改成 `"0"`，但不能改成 `null`。

### 3.2 检查过一次，哪里就可以直接读取？

```kotlin
fun showLength(text: String?) {
    if (text != null) {
        println(text.length)
    } else {
        println("没有收到文字")
    }
    // println(text.length)  // 编译失败
}

fun main() {
    showLength("0")   // 1
    showLength("")    // 0
    showLength(null)  // 没有收到文字
}
```

`fun` 定义函数。每次调用 `showLength`，括号里的值都会交给参数 `text`。条件 `text != null` 成立时，程序进入第一个分支，此时可以排除 `null`。编译器据此允许把 `text` 当作 `String` 使用，这叫**智能转换**。

![非空分支可以读取 text.length。两个分支汇合后，text 仍可能是 null。](/images/kotlin-null-safety/branches.svg)

两个分支在最后一行汇合，编译器不能排除 `text` 为 `null`。如果在 `else` 分支打印后加一行 `return`，最后一行就可以取消注释了。`return` 会结束这次函数调用，能走到最后的只剩非空那条路径。

<details>
<summary>检查了属性，为什么编译器有时仍然拒绝智能转换？</summary>

编译器还要确认两次读取拿到同一个值。下面的 `get()` 叫作属性的读取器，每次读取 `current` 都会重新执行它。`reads++` 让计数加一。

```kotlin
var reads = 0
val current: String?
    get() {
        reads++
        return if (reads == 1) "18" else null
    }

fun main() {
    // if (current != null) println(current.length)  // 编译失败
    val text = current
    if (text != null) println(text.length)  // 2
    println(current)                       // null
}
```

`current` 第一次给出 `"18"`，第二次就变成 `null`。直接检查 `current` 再读 `current.length` 会调用读取器两次。先读进局部 `val text`，检查和使用的就都是第一次取得的值。

</details>

### 3.3 安全调用、默认值和非空断言

如果只想在有文本时读取长度，可以写 `text?.length`。这个 `?.` 叫作**安全调用**。左边为 `null` 时跳过读取，整个表达式得到 `null`，因此结果的类型是 `Int?`。

```kotlin
fun showSize(text: String?) {
    val size: Int? = text?.length
    val display: Int = size ?: -1
    println(display)
}

fun main() {
    showSize("0")   // 1
    showSize("")    // 0
    showSize(null)  // -1
}
```

`?:` 叫作 **Elvis 运算符**。只有左边为 `null` 才会计算右边。这里约定用 `-1` 表示没有收到文本，因为合法的长度一定大于或等于零。空串的长度 `0` 会被保留。

另一种写法 `text!!.length` 把非空判断交给了运行时。`!!` 是**非空断言**，传入 `null` 会在读取长度之前抛出 `NullPointerException`。把 `showSize` 的函数体换成 `println(text!!.length)`，第三次调用就能复现。

### 3.4 为什么把默认值设成 0 会出错？

接下来要把用户输入的整数摄氏度换算成华氏度。文本可能缺失，也可能包含空格、非法字符，或者恰好写着 `"0"`。

`toIntOrNull()` 尝试把字符串解析成 `Int`。格式不对或数值超出 `Int` 范围时，结果为 `null`。先看不去掉空格的情况。

![text 为 null 时跳过解析，空串和 abc 在解析时失败，三条路径都得到 null。字符串 0 解析成整数 0。](/images/kotlin-null-safety/parse.svg)

```kotlin
fun readCelsius(raw: String?): Int? {
    return raw?.trim()?.toIntOrNull()
}

fun main() {
    println(readCelsius(null))          // null
    println(readCelsius("   "))         // null
    println(readCelsius("abc"))         // null
    println(readCelsius("2147483648"))  // null
    println(readCelsius(" 0 "))         // 0
    println(readCelsius("-1"))          // -1
}
```

参数列表后面的 `: Int?` 指明函数可能返回一个整数，也可能返回 `null`。这里增加了 `trim()` 去掉首尾空白。输入 `" 0 "` 依次得到 `"0"`、`0`。输入 `null` 时，两次安全调用都跳过。

如果写成 `readCelsius(raw) ?: 0`，`"abc"` 和 `"0"` 就都会得到 `0`。页面随后会给两者都显示 **32°F**。计算公式完全正确，错误发生在更早的那一步。

**先决定哪些输入需要区分，再决定在哪里处理空值。** 只问「能不能换算」时，`Int?` 足够。如果页面要分别提示「未输入」和「格式错误」，就得在解析前检查文本。

## 4. 数值运算中的两处信息损失

华氏度的计算公式是 **摄氏度 × 9 ÷ 5 + 32**。先假设解析成功，手里有一个 `Int` 类型的摄氏度 `c`。

### 4.1 为什么 1°C 会算出 33°F？

```kotlin
val c = 1
println(c * 9 / 5 + 32)              // 33
println((c * 9 / 5).toDouble() + 32) // 33.0
println(c * 9.0 / 5 + 32)            // 33.8
```

乘法和除法优先级相同，按从左到右的顺序计算。只把 `9` 改成 `9.0`，对照两条路径。

| 运算 | `c * 9 / 5 + 32` | `c * 9.0 / 5 + 32` |
| --- | --- | --- |
| 乘 | `1 * 9` → `9`，`Int` | `1 * 9.0` → `9.0`，`Double` |
| 除 | `9 / 5` → `1`，`Int` | `9.0 / 5` → `1.8`，`Double` |
| 加 | `1 + 32` → `33` | `1.8 + 32` → `33.8` |

**两个整数相除，商向零截断。** `9 / 5` 得到 `1`，`-9 / 5` 得到 `-1`。第二行代码里的 `toDouble()` 接到的是整数商 `1`，已经没有办法找回舍去的 `0.8`。

用 `-40`、`0` 和 `100` 做测试，三种写法的数值都会相同。它们都是 5 的倍数，除法没有余数。加上 `1` 和 `-1`，就能分别检查正负两侧的截断。

### 4.2 把 5 改成 5.0 就够了吗？

`c * 9 / 5.0` 也能算对 `1°C`。但除法之前的 `c * 9` 仍然用 `Int` 计算。要找出第一个会使乘积溢出的正整数，可以从 `Int` 的最大值反推。

```kotlin
val limit = Int.MAX_VALUE / 9
val c = limit + 1
println(limit)             // 238609294
println(limit * 9)         // 2147483646
println(c * 9)             // -2147483641
println((c * 9).toLong())  // -2147483641
println(c * 9L)            // 2147483655
```

这里用极端输入检验算式的取值范围。数学上的乘积是 2,147,483,655，比 `Int.MAX_VALUE` 大了 8。在 JVM 上，整数乘法只保留低 32 位。这些位按有符号整数解释，得到 2,147,483,655 − 2³² = −2,147,483,641。

![Int 的最大值再加 1，最高位变成 1，其余位归零，结果变为 Int 的最小值。](/images/kotlin-variables/overflow.svg)

`(c * 9).toLong()` 把已经出错的乘积转成了 `Long`。`c * 9L` 能保住整数乘积，不过接下来除以整数 `5` 仍会截断。温度换算需要保留小数，可以从乘法开始就用 `c * 9.0 / 5 + 32`。

**转换的位置取决于哪一步最早可能出错。** 乘法要看范围，除法要看余数。

<details>
<summary>换成 Double，为什么有时还会多出一串小数？</summary>

二进制小数点右边各位的权重依次是 1/2、1/4、1/8……例如 1.75 可以写成 1 + 1/2 + 1/4，所以二进制的 `1.11` 正好表示它。

![二进制 1.11 的三位分别贡献 1、二分之一和四分之一。](/images/kotlin-variables/binary-fraction.svg)

有限位二进制小数都能写成整数除以 2 的幂。`0.1` 和 `1.8` 化成最简分数是 1/10 和 9/5，分母都有因数 5。计算机只能选一个足够接近的浮点数来表示它们。

![Float 的符号、指数和小数字段分别占 1、8、23 位，Double 分别占 1、11、52 位。](/images/kotlin-variables/ieee754.svg)

指数决定数值的量级，小数字段决定在这个量级能分得多细。对规格化的二进制浮点数，最高位的 `1` 可以省略不存。所以 `Float` 有 24 位二进制有效数字，`Double` 有 53 位。

```kotlin
val n = 16_777_216
println(n.toFloat() == (n + 1).toFloat())   // true
println(n.toDouble() == (n + 1).toDouble()) // false
println(0.1 + 0.2)                          // 0.30000000000000004
```

16,777,216 等于 2²⁴。在 2²⁴ 到下一个 2 的幂之间，`Float` 的间距是 2²⁴ × 2⁻²³ = 2。中间的奇数无法单独表示。恰好处在中点时，JVM 采用「舍入到最近值，遇到中点取偶」的规则，选择二进制有效数字末位为 0 的那个值。

![16,777,217 落在相邻两个 Float 的中点，向左舍入为 16,777,216。](/images/kotlin-variables/float-spacing.svg)

`0.1 + 0.2` 遇到了同一条规则。先把两个十进制数分别近似成 `Double`，这两个近似值的精确和刚好落在下图的中点。这一次，末位为 0 的是右边那个数。

![左右两个 Double 分别打印为 0.3 和 0.30000000000000004，后者的二进制有效数字末位为 0。](/images/kotlin-variables/double-rounding.svg)

在温度换算里，任何 `Int` 乘 9 的整数结果都能放进 `Double` 的 53 位有效数字。除以 5 时仍可能发生舍入。能保留小数和能精确表示每一个十进制小数，是两种不同的要求。

</details>

## 5. 用 JVM 字节码验证类型和运算顺序

Kotlin/JVM 编译器把源码编译成 `.class` 文件。JDK 自带的 `javap` 可以把其中的指令列出来。Android 构建还要把这些字节码转换成 DEX，下面检查的是转换前的结果。

![Kotlin 源码编译为 class 文件，桌面端交给 JVM，Android 构建经 D8 或 R8 生成 DEX。](/images/kotlin-variables/jvm.svg)

把这段代码保存为 `Scale.kt`。前两个函数用 `=` 后面的表达式直接给出返回值。最后一个函数允许输入缺失，`?: return null` 表示收到空值就立即结束这次调用。

```kotlin
fun late(c: Int): Double = (c * 9 / 5).toDouble() + 32

fun early(c: Int): Double = c * 9.0 / 5 + 32

fun convert(c: Int?): Double? {
    val value = c ?: return null
    return early(value)
}

fun main() {
    println(late(1))        // 33.0
    println(early(1))       // 33.8
    println(convert(0))     // 32.0
    println(convert(null))  // null
}
```

在安装了 Kotlin 命令行工具和 JDK 的环境中运行以下命令。文件名 `Scale.kt` 对应的类名是 `ScaleKt`。

```bash
kotlinc Scale.kt -jvm-target 17 -d scale.jar
kotlin -classpath scale.jar ScaleKt
javap -classpath scale.jar -c -s ScaleKt
```

### 5.1 两个函数都返回 Double，计算过程相同吗？

从输出里挑出与乘法、除法和类型转换有关的指令。`i` 表示 `int`，`d` 表示 `double`，`i2d` 表示把一个整数转成双精度浮点数。

| 函数 | 关键指令，按执行顺序摘录 | 当 `c = 1` 时 |
| --- | --- | --- |
| `late` | `imul → idiv → i2d` | `9 → 1 → 1.0` |
| `early` | `i2d → dmul → i2d → ddiv` | 先把 `1` 转成 `1.0`，乘得 `9.0`，再除以 `5.0` 得到 `1.8` |

两个函数的 JVM 签名都是 `(I)D`，即接收 `int`，返回 `double`。只看签名发现不了截断，必须看到 `late` 的 `idiv` 出现在 `i2d` 之前。

### 5.2 Int? 多出来的 null 存在哪里？

`int` 的每一种位组合都对应一个整数，连 `0` 和 `-1` 都是合法输入。再看 `convert` 的方法声明，编译器换了一种表示方式。

```text
public static final java.lang.Double convert(java.lang.Integer);
```

这里用 `Integer` 对象的引用表示 `Int?`。引用可以是 `null`，也可以指向一个装着整数的对象。沿着 `javap` 输出中的指令偏移量看一次调用。

- 偏移量 `2` 的 `ifnull 11` 检查引用。为空就跳到 `11`，随后直接返回 `null`。
- 非空时，偏移量 `5` 的 `Integer.intValue()` 取出普通整数。这一步叫**拆箱**。
- 偏移量 `16` 调用 `early`。偏移量 `19` 的 `Double.valueOf` 把结果包装成对象返回，这一步叫**装箱**。

这解释了为什么 `convert(0)` 能进入计算，`convert(null)` 却会提前结束。这里看到的是这组 JVM 方法的表示方式，无法据此断定运行时一定分配了多少个对象。

## 6. Android 实践：显示传入的温度

### 6.1 在哪一步区分输入错误？

假设两个页面用 `Intent` 传递数据，发送页把用户输入的摄氏度作为字符串放在 `"celsius"` 这个名字下。接收页只接受整数摄氏度，允许首尾空白，结果以华氏度显示，保留一位小数。

接收页调用 [`hasExtra`](https://developer.android.com/reference/android/content/Intent#hasExtra(java.lang.String)) 检查这个名字是否存在，再用 [`getStringExtra`](https://developer.android.com/reference/android/content/Intent#getStringExtra(java.lang.String)) 读取字符串。

| 发送值 | 有参数 | 读到的值 | 页面显示 |
| --- | --- | --- | --- |
| 没传参数 | `false` | `null` | 未收到温度 |
| 整数 `0` | `true` | `null` | 温度参数需要字符串 |
| `"  "` | `true` | `"  "` | 请输入摄氏度 |
| `"abc"` | `true` | `"abc"` | 请输入有效的整数 |
| `"0"` | `true` | `"0"` | `32.0 °F` |

前两行只看字符串就分不清了。后面三行如果直接解析再用 `?: 0`，也会变成同一个数。有这个名字却读不到字符串，还可能是对方显式传入了空值，所以提示只说明接口需要什么。

### 6.2 先用普通 Kotlin 程序验证

把下面的完整程序保存为 `Temperature.kt`。`hasKey` 和 `raw` 分别接收表格第二、三列的值。每次 `return` 都会结束本次调用，下一行只需处理通过前面检查的输入。

```kotlin
import java.util.Locale

fun temperatureText(hasKey: Boolean, raw: String?): String {
    if (!hasKey) return "未收到温度"
    val text = raw?.trim() ?: return "温度参数需要字符串"
    if (text.isEmpty()) return "请输入摄氏度"

    val c = text.toIntOrNull() ?: return "请输入有效的整数"
    val fahrenheit = c * 9.0 / 5 + 32.0
    return String.format(Locale.ROOT, "%.1f °F", fahrenheit)
}

fun main() {
    check(temperatureText(false, null) == "未收到温度")
    check(temperatureText(true, null) == "温度参数需要字符串")
    check(temperatureText(true, "") == "请输入摄氏度")
    check(temperatureText(true, "  ") == "请输入摄氏度")
    check(temperatureText(true, "abc") == "请输入有效的整数")
    check(temperatureText(true, "2147483648") == "请输入有效的整数")
    check(temperatureText(true, " 0 ") == "32.0 °F")
    check(temperatureText(true, "-40") == "-40.0 °F")
    check(temperatureText(true, "1") == "33.8 °F")
    check(temperatureText(true, "-1") == "30.2 °F")
    check(temperatureText(true, "238609295") == "429496763.0 °F")
    println("全部通过")
}
```

`Boolean` 只有 `true` 和 `false` 两个值，`!hasKey` 表示没有这个参数。执行到乘法时，`c` 已经是非空的 `Int`。`%.1f` 只在显示时保留一位小数，`Locale.ROOT` 让不同地区的测试都使用小数点。

`check` 的条件不成立会抛出异常。下面两次实验都保留末尾的 `+ 32.0`，让结果始终是 `%.1f` 可以格式化的 `Double`。

1. 只把 `9.0` 改为 `9`。测试先在 `"1"` 那行失败，得到 `33.0 °F`。最后加上 `32.0` 已经来不及挽回被截掉的小数。
2. 保留整数 `9`，再把除数改为 `5.0`。这次正负一度都通过了，最后的大数用例却仍然失败。回头检查乘法就能找到溢出的位置。

### 6.3 接入 Android 页面

保留 `Temperature.kt` 里的 `import` 和 `temperatureText`，在同一包下新建 `TemperatureView.kt`。页面拿到 `Intent` 和用于显示结果的 `TextView` 后，调用 `renderTemperature(intent, label)`。

```kotlin
import android.content.Intent
import android.widget.TextView

fun renderTemperature(intent: Intent, label: TextView) {
    val key = "celsius"
    val hasKey = intent.hasExtra(key)
    val raw: String? = intent.getStringExtra(key)
    label.text = temperatureText(hasKey, raw)
}
```

现在可以分开排查问题。若发送的是 `"0"` 却提示「温度参数需要字符串」，先核对发送页写的是 `putExtra("celsius", "0")` 还是 `putExtra("celsius", 0)`。若 `"1"` 显示成 `33.0 °F`，就回到计算式里检查除法。

## 7. 自测：换一组输入，结果会怎样？

### 7.1 只在没有输入时使用默认值

假设规则改成「没传文字时按 0°C 处理，传了非法文字时保留错误」。对 `null`、`"abc"` 和 `"0"`，下面两行分别得到什么？

```kotlin
fun compare(raw: String?) {
    val a = raw?.toIntOrNull() ?: 0
    val b = (raw ?: "0").toIntOrNull()
    println("$a / $b")
}

fun main() {
    compare(null)
    compare("abc")
    compare("0")
}
```

<details>
<summary>展开核对输出和默认值的作用范围</summary>

字符串里的 `$a` 和 `$b` 会被替换成这两个变量的值。依次输出 `0 / 0`、`0 / null`、`0 / 0`。第二种写法符合要求。

`a` 在解析之后给出默认值，解析失败也会得到 `0`，类型为 `Int`。`b` 只给缺失的原始文本补上 `"0"`，解析失败仍能返回 `null`，类型为 `Int?`。移动 `?:` 改变了哪些失败会被当作默认值。

</details>

### 7.2 下载到一半，为什么进度会变成负数？

一个文件总共 50,000,000 字节，已经下载一半。下面哪一行能得到 50？如果只把第一个算式改成 `(done * 100).toLong() / total` 呢？

```kotlin
val done = 25_000_000
val total = 50_000_000
println(done * 100 / total)
println(done * 100L / total)
```

<details>
<summary>展开推导第一个溢出的字节数</summary>

依次输出 `-35`、`50`。第一行的乘积 2,500,000,000 超出 `Int` 上限，变成 −1,794,967,296。除以总字节数后向零截断，得到 −35。事后补 `toLong()` 仍是 −35。

`Int.MAX_VALUE / 100` 等于 21,474,836。多下载一个字节，乘积就会溢出。第二行让乘法从一开始就使用 `Long`，足以容纳任意非负 `Int` 乘 100 的结果。

接入 Android [DownloadManager](https://developer.android.com/reference/android/app/DownloadManager#COLUMN_TOTAL_SIZE_BYTES) 时，总大小最初可能是 `-1`。总大小小于或等于零时，可以用 `null` 表示进度未知，把 `0%` 留给总量已知、尚未开始的情况。若已下载字节数本身就是 `Long`，还要确认它不超过 `Long.MAX_VALUE / 100`。

</details>

[返回 Android 技术地图](/android/#language) · 继续阅读 {% post_link kotlin-functions-and-lambdas 'Kotlin 函数、Lambda 与高阶函数' %}

### 参考与复现

- [变量声明](https://kotlinlang.org/docs/basic-syntax.html#variables)、[数值类型与转换](https://kotlinlang.org/docs/numbers.html)、[加法的不同参数类型](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/plus.html)。
- [空安全](https://kotlinlang.org/docs/null-safety.html)、[智能转换的条件](https://kotlinlang.org/spec/type-inference.html#smart-cast-sink-stability)、[字符串解析为可空整数](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/to-int-or-null.html)。
- [JVM 浮点舍入](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.8)、[JVM 指令集](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html)、[Android D8](https://developer.android.com/tools/d8)。

示例使用 Kotlin/JVM 2.3.20、JDK 21.0.11 验证，编译目标为 JVM 17。页面参数用普通 Kotlin 程序模拟。Android 接口示例使用 SDK 36 编译，未在设备上运行。
