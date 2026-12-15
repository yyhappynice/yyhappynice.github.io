---
title: Kotlin 变量、类型推断与数值运算
date: 2026-12-14 21:57:20
categories:
  - 移动开发
  - Android
tags: [Kotlin, 类型推断, 数值运算]
---

## 1. 变量的声明与赋值

**变量用来保存值。** 每个变量都有名字和类型。名字让我们能在代码里读到这个值，类型决定它能保存哪些值、可以参与哪些运算。

在 Kotlin 中，`val age: Int = 18` 声明了一个名为 `age` 的变量。冒号后的 `Int` 表示整数类型，等号右边的 `18` 是它的初始值。

![变量声明的组成。val 表示只读，age 是变量名，Int 是类型，18 是初始值。](/images/kotlin-variables/declaration.svg)

声明时可以选择 `val` 或 `var`。用 `val` 声明的变量有了初始值之后，就不能再给它赋新值。需要重新赋值时，用 `var`。

<!-- more -->

### 1.1 声明、初始化和读取

为变量指定名字是**声明**，给它第一个值是**初始化**。下面的程序在同一行完成这两件事，下一行再通过名字**读取**它的值。

```kotlin
fun main() {
    val age: Int = 18
    println(age)  // 输出 18
}
```

`fun main()` 定义了程序的入口函数。花括号里的语句从上到下执行，`println` 打印括号里的值。`//` 后面是注释，不参与执行。

把 `val age: Int = 18` 拆成两行，输出保持不变。

```kotlin
fun main() {
    val age: Int     // 声明
    age = 18         // 初始化
    println(age)     // 读取，输出 18
}
```

试着把 `println(age)` 移到 `age = 18` 前面。此时编译器认识 `age` 这个名字，却无法保证它已经有值，因此拒绝这次读取。**声明之后可以暂时不给值，第一次读取之前必须完成初始化。**

像 `age` 这样在函数内部声明的变量叫作**局部变量**。命名通常采用小驼峰写法，例如 `userAge`。时间、大小等数据还可以把单位写进名字，例如 `timeoutMillis` 和 `fileSizeBytes`。

可在 [Kotlin Playground](https://play.kotlinlang.org/) 选择 JVM，分别运行这两个程序。下文没有特殊说明的短片段都用来替换 `main` 里的内容，带有 `fun main()` 的完整示例单独运行。

### 1.2 val 和 var

已知现在的年龄，怎样计算明年的年龄？一种做法是把结果放进另一个变量，保留当前年龄。

```kotlin
val age: Int = 18
val nextAge: Int = age + 1
println(age)      // 18
println(nextAge)  // 19
```

`age + 1` 是一个**表达式**，也就是一段能算出值的代码。它算出了 19，`nextAge` 接收了这个结果，`age` 仍然是 18。

如果过了一年，要让 `age` 本身也变成 19，就要把结果写回去。

```kotlin
var age: Int = 18
val originalAge: Int = age
age = age + 1

println(originalAge)  // 18
println(age)          // 19
```

这一次，`age = age + 1` 先用旧值 18 算出 19，再把 19 写回 `age`。`originalAge` 初始化时拿到的是整数 18。后来给 `age` 赋新值，不会让 `originalAge` 跟着变化。这里的 `=` 表示赋值，判断两个值是否相等用 `==`。

把第一行的 `var` 换成 `val`，第三行就会编译失败。写局部变量时可以先选 `val`，需要更新同一个变量时再选 `var`。

### 1.3 作用域和分支初始化

一个名字在代码中可以使用的范围叫作**作用域**。例如，购买多件商品时每件优惠 2 元。

```kotlin
val quantity: Int = 3
if (quantity > 1) {
    val discount: Int = quantity * 2
    println(discount)  // 6
}
// println(discount)   // 编译失败，已经离开 discount 的作用域
```

外面的 `quantity` 在分支里也能读取，里面声明的 `discount` 却只能在这对花括号里使用。若结算时还要读取优惠金额，可以把声明移到外层。

```kotlin
val quantity: Int = 3
val discount: Int

if (quantity > 1) {
    discount = quantity * 2
} else {
    discount = 0
}

println(discount)  // 6
```

源码中有两处 `discount =`，为什么仍然可以用 `val`？因为一次执行只会进入一个分支。编译器能确认，每条到达 `println` 的路径都恰好给 `discount` 赋过一次值。

删掉整个 `else` 分支再试一次。这次编译器能找到 `discount`，却无法保证它已经初始化。对比前一个例子，**名字是否可见**和**值是否已经确定**是两个独立的问题。

## 2. 数据类型

### 2.1 类型决定了哪些操作

**类型限定了值的范围和可以执行的操作。** 例如，整数 `18` 和文本 `"18"` 打印出来看起来一样，参与加法时却会产生不同的结果。

```kotlin
val age: Int = 18
val input: String = "18"

println(age + 5)    // 23
println(input + 5)  // 185
```

`age + 5` 做整数加法。`input + 5` 左边是字符串，`+` 把 5 的文本形式拼到末尾，得到 `"185"`。处理输入框数据时，先分清手上拿到的是一段文本，还是已经解析好的数值。

| 数据种类 | 常见类型 | 示例 |
| --- | --- | --- |
| 有符号整数 | `Byte`、`Short`、`Int`、`Long` | 年龄、文件大小 |
| 浮点数 | `Float`、`Double` | 坐标 `12.5f`、体温 `36.5` |
| 布尔值 | `Boolean` | `age >= 18` 的结果为 `true` 或 `false` |
| 字符 | `Char` | 单引号里的 `'A'` |
| 字符串 | `String` | 双引号里的 `"A"`、`"18"` |

### 2.2 整数的取值范围

一个二进制位有 0 和 1 两种取值。8 位能组成 2⁸ 种组合，因此 `Byte` 能表示 256 个不同的整数。

| 有符号整数 | 位数 | 最小值 | 最大值 |
| --- | ---: | ---: | ---: |
| `Byte` | 8 | −128 | 127 |
| `Short` | 16 | −32,768 | 32,767 |
| `Int` | 32 | −2³¹ | 2³¹ − 1 |
| `Long` | 64 | −2⁶³ | 2⁶³ − 1 |

以 `Byte` 为例，最高位为 0 的 128 种组合表示 0 到 127，最高位为 1 的另外 128 种组合表示 −128 到 −1。零占了一个位置，正数就比负数少一个。同理，`Int` 的最大值是 2³¹ − 1，即 2,147,483,647。一个 3,000,000,000 字节的文件已经超过这个上限，记录它的大小可以选 `Long`。

### 2.3 浮点数的范围与精度

整数类型的位数越多，能容纳的整数就越多。浮点数还要用一部分位记录小数点的位置。它可以表示很大的数，但在两个大小相近的数之间，未必能保留它们的差别。

**范围**决定一个类型能容纳多大的数，**精度**决定它能保留多少位有效数字。有效数字从第一个非零数字开始算。12345.6 和 0.00123456 都写出了 6 位有效数字，小数位数却不同。

| 浮点类型 | 总位数 | 最大有限值约为 | 十进制有效数字约为 |
| --- | ---: | ---: | ---: |
| `Float` | 32 | 3.40 × 10³⁸ | 6～7 位 |
| `Double` | 64 | 1.80 × 10³⁰⁸ | 15～16 位 |

一般的小数计算可以从 `Double` 开始。若接口要求使用 `Float`，或精度要求允许，再选 `Float`。第 7 节会用两个相邻的整数演示精度的边界。

### 2.4 类型关系与数值范围

`Int` 能表示的整数，`Long` 全都能表示。那能把一个 `Int` 直接赋给 `Long` 变量吗？这里要先了解 Kotlin 的类型关系。

![非空类型关系节选。Any 是 Number、String、Char 和 Boolean 的共同上层类型。六种有符号整数和浮点类型都继承 Number。](/images/kotlin-variables/types.svg)

沿着图中的 `Int` 向上能找到 `Number` 和 `Any`。`Int` 是 `Number` 的**子类型**，这意味着在要求 `Number` 的地方可以直接使用 `Int` 值。`Long` 也是 `Number` 的子类型，但 `Int` 和 `Long` 互相都不是对方的子类型。

```kotlin
val age: Int = 18
val number: Number = age    // 可以，Int 是 Number 的子类型
// val years: Long = age    // 编译失败，Int 不是 Long 的子类型
val converted: Long = age.toLong()
```

`number` 接收的是原来的 `Int` 值。`age.toLong()` 则执行了一次数值转换，得到一个 `Long` 值。

**能否直接赋值，看类型关系。转换后能否精确保留原值，还要看范围和精度。** 例如，`Int` 转成 `Long` 可以精确保留每一个整数。转成 `Float` 时，即使数值没有超出范围，两个不同的整数也可能得到同一个结果。第 7 节会算出这条精度边界。

## 3. 类型推断与转换

### 3.1 省略类型，编译器还能检查赋值吗？

Kotlin 是静态类型语言。编译器在程序运行前就会检查赋值是否合法。下面两种声明的区别只在于有没有写出 `: Int`。

```kotlin
var explicit: Int = 18
var inferred = 18

explicit = 19
inferred = 19
// inferred = 19.5  // 编译失败，要求 Int，实际是 Double
```

`var` 允许修改值，变量的类型却已经确定了。编译器根据初始表达式和上下文确定类型的过程叫作**类型推断**。可以把这里的 `var inferred = 18` 读成 `var inferred: Int = 18`。

### 3.2 字面量的默认类型

直接写在代码里的 `18`、`18.0` 这样的值叫作**字面量**。没有给出类型标注时，数值的写法和大小都会影响推断结果。

| 声明 | 推断类型 | 依据 |
| --- | --- | --- |
| `val count = 20` | `Int` | 无其他要求时，整数在 Int 范围内 |
| `val bytes = 20L` | `Long` | 后缀 L 指定 Long |
| `val size = 3_000_000_000` | `Long` | 超过 Int 的最大值，仍在 Long 范围内 |
| `val degrees = 20.0` | `Double` | 浮点字面量默认采用双精度 |
| `val x = 20.0f` | `Float` | 后缀 f 指定单精度 |

数字中的下划线只方便阅读。`3_000` 和 `3000` 表示同一个数。

记录已下载的字节数时，初始值常常是零。写成 `var downloaded = 0`，编译器只能看到这个零，无法预知将来要下载多大的文件。若可能超过 `Int` 的范围，声明时就可以写 `var downloaded = 0L`。

### 3.3 为什么 20 可以直接赋给 Long

把同一个 `20` 分别放在不同的声明里。

```kotlin
val small: Byte = 20
val first: Long = 20
val reading = 20

// val invalid: Long = reading  // 编译失败，reading 已经是 Int
val second: Long = reading.toLong()
```

左边的类型标注告诉编译器，右边需要提供什么类型的值。这叫作**期望类型**。没有后缀的整数字面量 `20` 既能用 `Byte` 表示，也能用 `Long` 表示。编译器可以根据期望类型直接确定它的类型。把第一行的 20 换成 128 就会失败，因为 `Byte` 最大只能表示 127。

声明 `reading` 时没有提供期望类型，编译器选用了 `Int`。后面再读取 `reading`，得到的就是一个已经确定类型的值。调用 `toLong()` 会产生新的 `Long` 值，`reading` 自身仍是 `Int`。

### 3.4 从表达式推断结果类型

下面的加号两边分别是整数和小数。编译器会把 `result` 推断为什么类型？

```kotlin
val count = 10
val result = count + 2.5
println(result)  // 12.5
```

![表达式推断过程。count 是 Int，2.5 是 Double，二者相加得到 Double，因此 result 推断为 Double。](/images/kotlin-variables/inference.svg)

`+` 两边的值叫作**操作数**。左边的 `count` 是 `Int`，右边的 `2.5` 是 `Double`。这次加法也可以写成 `count.plus(2.5)`。

下文用 `Int.plus(Double)` 简记这次调用。点号前的 `Int` 是左操作数的类型，`plus` 是加法函数名，括号里的 `Double` 是它接收的参数类型。这个函数返回 `Double`，所以编译器把 `result` 也推断为 `Double`。

现在固定左边的类型，只改等号右边的表达式。下面的两条反例可以分别取消注释验证。

```kotlin
val n = 10
// val a: Double = n       // 编译失败
val b: Double = n + 0.5    // 10.5
// val c: Double = n / 3   // 编译失败
val d: Double = n / 3.0    // 3.3333333333333335
```

| 表达式 | 选中的操作 | 结果类型 |
| --- | --- | --- |
| `n` | 读取变量 | `Int` |
| `n + 0.5` | `Int.plus(Double)` | `Double` |
| `n / 3` | `Int.div(Int)` | `Int` |
| `n / 3.0` | `Int.div(Double)` | `Double` |

`div` 表示除法。只有第二行和第四行的结果可以直接赋给 `Double` 变量。对照后两行，左边都要求 `Double`，真正改变除法的是右边的 `3.0`。第 5 节会拆开计算过程，解释两种除法怎样处理余数。

**操作数类型确定后，可以按运算顺序推导每一步的结果类型，再检查结果能否赋给目标变量。**

再看第 3.3 节的期望类型。把下面第一行的 `1` 提取成变量，加法的结果还能直接赋给 `Long` 吗？

```kotlin
val a: Long = 1 + 2
println(a)  // 3

val n = 1
// val b: Long = n + 2  // 编译失败
val c: Long = n + 2L
println(c)  // 3
```

在 `1 + 2` 这样由整数字面量组成的表达式中，编译器可以结合左侧期望的 `Long` 类型确定结果类型。把 `1` 单独赋给 `n` 时，编译器已经把 `n` 推断为 `Int`。`n + 2` 调用 `Int.plus(Int)`，返回的 `Int` 不能直接赋给 `Long`。把 `2` 改成 `2L`，就会选中返回 `Long` 的 `Int.plus(Long)`。

### 3.5 显式转换会丢掉什么

```kotlin
println(18.9.toInt())    // 18
println((-18.9).toInt()) // -18
println(130.toByte())    // -126
```

前两个数在 `Int` 的范围内，转成整数时直接舍弃小数部分。第三个数超出了 `Byte` 的范围，转换只保留低 8 位 `10000010`。按有符号整数的补码规则，最高位的权重是 −128，剩下的位表示 2，两者相加得到 −126。

如果字段只接受 0 到 127，先检查原始值是否在范围内，再做转换。`toByte()` 本身不会替你验证输入是否合法。

## 4. 只读变量、对象与常量

### 4.1 重新赋值与修改对象

第 1 节里，给 `age` 重新赋值不会改变 `originalAge`。现在用同一份成绩列表做两个操作。先用 `add` 追加一项成绩，再给 `scores` 换一份列表。另一个变量 `sameScores` 会看到哪一次变化？

```kotlin
var scores = mutableListOf(80, 90)
val sameScores = scores

scores.add(100)
println(scores)      // [80, 90, 100]
println(sameScores)  // [80, 90, 100]

scores = mutableListOf(60)
println(scores)      // [60]
println(sameScores)  // [80, 90, 100]
```

**第一次，修改列表的内容。** `mutableListOf(80, 90)` 创建了一个可修改的列表对象。`val sameScores = scores` 复制了指向它的**引用**。两个变量都能访问同一个列表，所以通过 `scores` 追加 100 后，通过 `sameScores` 也能读到 100。

![scores 和 sameScores 指向同一份列表。追加 100 后两个变量都能读到它。](/images/kotlin-variables/references.svg)

**第二次，给变量重新赋值。** `mutableListOf(60)` 创建了另一个列表。赋值只改变了 `scores` 指向的对象，`sameScores` 仍然指向原来的列表。

![重新赋值后，scores 指向只含 60 的新列表，sameScores 仍指向原来的 80、90、100。](/images/kotlin-variables/reassignment.svg)

把第一行的 `var` 改成 `val` 再编译。编译器允许 `scores.add(100)`，却会拒绝 `scores = mutableListOf(60)`。前者修改了原列表，后者要把新引用写回变量。

### 4.2 只读列表为什么也能看到新元素？

让两个变量继续指向同一个列表，把第二个变量的类型写成 `List<Int>`。尖括号里的 `Int` 表示列表元素的类型。

```kotlin
val scores: MutableList<Int> = mutableListOf(80, 90)
val readOnly: List<Int> = scores

// readOnly.add(100)  // 编译失败，List 没有 add
scores.add(100)
println(readOnly)     // [80, 90, 100]
```

`readOnly` 和 `scores` 的类型给出了两套可用操作。`List` 允许读取元素，`MutableList` 还提供了添加、删除和替换元素的操作。通过 `scores` 修改了原列表，`readOnly` 再读到的自然就是修改后的内容。

假设下表中 `list` 的初始值都是 `mutableListOf(80, 90)`。两列操作要**分别从声明后开始测试**。测试 `add` 时，直接写 `list.add(100)`，前面没有重新赋值或类型检查。

| 声明 | 重新赋值 | 调用 `add` |
| --- | --- | --- |
| `val list: List<Int>` | 不允许 | 不允许 |
| `var list: List<Int>` | 允许 | 不允许 |
| `val list: MutableList<Int>` | 不允许 | 允许 |
| `var list: MutableList<Int>` | 允许 | 允许 |

能否重新赋值，看 `val` 和 `var`。能否调用 `add`，看编译器在**调用处**能确定的类型。有时前一行赋值会让编译器知道更多信息，第 10.1 节会用两行代码验证这一点。

如果要保留追加前的成绩，把本节示例的第二行改为 `val readOnly: List<Int> = scores.toList()`。这次复制了当时的元素序列，最终打印的是 `[80, 90]`。仅仅把类型写成 `List<Int>` 不会产生这份副本。

### 4.3 只读变量与编译期常量

普通 `val` 可以保存程序运行到某一行时才知道的值。`const val` 声明的是编译期常量，要求编译器能提前算出初始值。

```kotlin
const val HOURS_PER_DAY = 24

fun main() {
    val hour = java.time.LocalTime.now().hour
    println(hour)                  // 当前小时，0 到 23
    println(hour < HOURS_PER_DAY)  // true
}
```

`HOURS_PER_DAY` 写在函数外，是文件的顶层属性。`hour` 是局部变量，执行到这一行才读取系统时间。过一小时再读同一个 `hour`，它依然保存着原来的读数。

试着把 `HOURS_PER_DAY` 的初始值换成 `java.time.LocalTime.now().hour`。即使声明位置和类型都没变，编译也会失败，因为编译器无法预先知道运行时的小时数。

> 本例把 `const val` 写在文件顶层，不能把它移进 `main`。对象声明和伴生对象中也能声明常量，后续讲类与对象时再展开。完整限制见 [Kotlin 编译期常量](https://kotlinlang.org/docs/properties.html#compile-time-constants)。

## 5. 数值运算与结果类型

第 3 节中，`Int` 和 `Double` 相加得到了 `Double`。对于除法，操作数的类型还会决定要不要舍弃小数。

### 5.1 整数的商和余数

Kotlin 用 `+`、`-`、`*`、`/` 表示加、减、乘、除。乘除优先于加减，同一级的乘除按从左到右的顺序结合。例如 `9 * 2 / 5` 按 `(9 * 2) / 5` 计算。先用 9 和 5 看看除法。

```kotlin
println(9 / 5)    // 1
println(9 % 5)    // 4
println(-9 / 5)   // -1
println(-9 % 5)   // -4
```

9 除以 5，商 1 余 4。用两个整数计算时，`/` 给出整数商，`%` 给出余数。只要除数非零且商没有溢出，就能用「商 × 除数 + 余数」还原被除数。

- 正数满足 `9 = 1 × 5 + 4`。
- 负数满足 `−9 = (−1) × 5 + (−4)`。

负数尤其能说明规则。−1.8 向下取整会得到 −2，Kotlin 整数除法得到的却是 −1。这个动作叫作**向零截断**，也就是舍去小数部分。

在 JVM 上，整数除以零会抛出 `ArithmeticException`。还有一个容易忽略的边界，`Int.MIN_VALUE / -1` 的数学结果是 2,147,483,648，比 `Int.MAX_VALUE` 大 1。JVM 的整数除法在这里返回 `Int.MIN_VALUE`，不会抛出溢出异常。

### 5.2 同一个除号，编译器怎样选择运算

把 5 写成 `5L` 或 `5.0`，除号两边的类型就有了不同组合。

```kotlin
val n = 9
val a = n / 5
val b = n / 5L
val c = n / 5.0
```

Kotlin 对 `n / x` 的约定是按 `n.div(x)` 解析。`Int` 提供了多种同名的 `div`，它们接收的参数类型不同，这叫作**重载**。已知左边的 `n` 是 `Int`，再看右边的参数类型，就能确定选择哪一种除法。

| 表达式 | 对应的运算 | 结果类型 | 值 |
| --- | --- | --- | ---: |
| `n / 5` | `Int.div(Int)` | `Int` | 1 |
| `n / 5L` | `Int.div(Long)` | `Long` | 1 |
| `n / 5.0` | `Int.div(Double)` | `Double` | 1.8 |

把 `Int` 换成 `Long` 扩大了整数能表示的范围，除法仍然只取整数商。换成 `Double` 后才用浮点除法。

第 3 节的 `10 / 3` 和这里的 `9 / 5` 都选中了 `Int.div(Int)`。如果要保留小数，应该在哪一步转换类型？

### 5.3 转换应该放在哪一步

现在把整数摄氏度换算成华氏度。公式是 `F = C × 9 ÷ 5 + 32`。代入 21°C，数学上的结果为 69.8°F。

```kotlin
val c = 21
val a = (c * 9 / 5).toDouble() + 32
val b = (c * 9).toDouble() / 5 + 32

println(a)  // 69.0
println(b)  // 69.8
```

两行只有 `toDouble()` 的位置不同。把等号右边拆开，按列向下读。

| 步骤 | 先除再转换 | 先转换再除 |
| --- | --- | --- |
| 乘以 9 | `Int` 189 | `Int` 189 |
| 第一次处理 189 | `189 / 5` 得到 `Int` 37 | `189.toDouble()` 得到 `Double` 189.0 |
| 下一步 | `37.toDouble()` 得到 `Double` 37.0 | `189.0 / 5` 得到 `Double` 37.8 |
| 加上 32 | 69.0 | 69.8 |

为什么先除再转换无法补回小数？把 185、186、187、188、189 分别除以 5，它们的整数商都是 37。**五个不同的输入已经变成同一个结果**，仅凭 37 就无法知道原来的余数是几。把 37 写成 37.0 也无济于事。

第二种写法保住了小数，但 `c * 9` 仍然是整数乘法。若函数允许传入任意 `Int`，当 `c` 等于 238,609,295 时，乘积为 2,147,483,655，已经超过了 `Int` 上限。这个输入专门用来测试类型边界，日常温度远没有这么大。

| 写法 | 乘法 | 除法 |
| --- | --- | --- |
| `(c * 9 / 5).toDouble()` | 可能溢出 | 舍弃小数 |
| `(c * 9).toDouble() / 5` | 可能溢出 | 保留小数 |
| `c * 9.0 / 5` | 使用 Double，避开 Int 溢出 | 保留小数 |

所以在后面的转换函数里，我们采用 `c * 9.0 / 5 + 32`。**在可能丢失信息的那一步之前，先把操作数转换到合适的类型。**

第一次学习时，可以直接去做[下载进度计算](#8-Android-下载进度与整数溢出)和[温度换算练习](#9-温度换算与边界测试)。第 6、7 节分别解释编译器生成了什么指令，以及浮点数为什么仍有舍入误差。

## 6. 从 Kotlin 到 JVM 字节码

在 Kotlin/JVM 工程里，编译器把 Kotlin 源码编译成 JVM 能执行的指令，这些指令叫作**字节码**。从字节码里可以看到整数在 JVM 上的表示方式，也可以检查编译器为除法选择了哪一条指令。

![Kotlin 源码编译为 class 字节码。桌面端可以交给 JVM 执行，Android 构建会通过 D8 或 R8 生成 DEX，由 ART 执行。](/images/kotlin-variables/jvm.svg)

本节用 JDK 的 `javap` 查看图中的 `.class` 文件。Android 构建还要把字节码转换为 DEX，设备运行时的具体优化需要另行测量。

### 6.1 Int 在 JVM 上如何表示

把下面的程序保存为 `Numbers.kt`。函数括号里的 `n: Int` 声明参数类型，括号后的类型标注说明返回值类型。等号右边是要返回的表达式。

```kotlin
fun direct(n: Int): Int = n
fun asNumber(n: Int): Number = n
fun readInt(n: Number): Int = n.toInt()

fun main() {
    val value = asNumber(18)
    println(readInt(value))  // 18
}
```

安装 Kotlin 命令行编译器和 JDK 后，在文件所在目录执行以下命令。只用在线编辑器的读者也可以直接看表中的结果。

```sh
kotlinc Numbers.kt -include-runtime -d numbers.jar
java -jar numbers.jar
javap -classpath numbers.jar -c NumbersKt
```

| 函数 | JVM 参数 → 返回值 | 关键指令或调用 |
| --- | --- | --- |
| `direct` | `int → int` | `ireturn` 直接返回整数 |
| `asNumber` | `int → Number` | `Integer.valueOf` 把整数装箱 |
| `readInt` | `Number → int` | `Number.intValue` 取出整数 |

第 2 节讲过，`Int` 可以直接交给 `Number`。这里能看到编译器为此做的工作。JVM 的 `int` 是基本类型，返回 `Number` 需要对象引用，因此编译器调用 `Integer.valueOf` 取得包装对象，这一步叫作**装箱**。当示例把这个对象交给 `readInt` 时，调用 `intValue` 又取出了整数。这次取值就是**拆箱**。包装对象可能复用，看到装箱指令并不能推断每次都创建了新对象。

数组也有同样的区别。JVM 上的 `IntArray` 对应 `int[]`，直接存整数。`Array<Int>` 对应 `Integer[]`，存的是引用。处理大量整数时，如果接口允许，`IntArray` 能省去元素装箱。

### 6.2 从两种除法看指令选择

回到第 5 节，把乘法和加法去掉，只保留除法与转换。将下面的程序保存为 `Division.kt`。

```kotlin
fun late(n: Int): Double = (n / 5).toDouble()
fun early(n: Int): Double = n.toDouble() / 5

fun main() {
    println(late(189))   // 37.0
    println(early(189))  // 37.8
}
```

用同样的方式查看两个函数的指令。

```sh
kotlinc Division.kt -include-runtime -d division.jar
java -jar division.jar
javap -classpath division.jar -c DivisionKt
```

从 `javap` 的输出中摘出两个方法体。每行左边是指令在方法体中的字节偏移，右边是指令名。

```text
public static final double late(int);
  Code:
     0: iload_0
     1: iconst_5
     2: idiv
     3: i2d
     4: dreturn

public static final double early(int);
  Code:
     0: iload_0
     1: i2d
     2: iconst_5
     3: i2d
     4: ddiv
     5: dreturn
```

两个函数都接收 `int`、返回 `double`。仅凭签名看不出哪个函数会丢掉小数。找出每个方法体中的**除法指令**，再看类型转换发生在它的前面还是后面。

| Kotlin 源码 | 对应的关键指令 | 除法拿到的值 |
| --- | --- | --- |
| `(n / 5).toDouble()` | `idiv` → `i2d` | 整数 189 和 5 |
| `n.toDouble() / 5` | `i2d` → `i2d` → `ddiv` | 浮点数 189.0 和 5.0 |

### 6.3 操作数栈的变化

在 JVM 的执行模型里，方法用**操作数栈**暂存计算所需的值。可以把栈想成一摞盘子，最后放上去的值最先取出。下面按指令逐步执行 `late(189)`，每行最右边的值是栈顶。

| 指令 | 动作 | 栈中的值 |
| --- | --- | --- |
| `iload_0` | 放入参数 n | `[189]` |
| `iconst_5` | 放入整数 5 | `[189, 5]` |
| `idiv` | 取出两个整数相除，放回整数商 | `[37]` |
| `i2d` | 把栈顶整数转成 Double | `[37.0]` |
| `dreturn` | 返回结果 | `[]` |

再看 `early`。源码里只写了一次 `toDouble()`，生成的指令里却有两次 `i2d`。

| 指令 | 动作 | 栈中的值 |
| --- | --- | --- |
| `iload_0` | 放入参数 n | `[189]` |
| `i2d` | 把 n 转成 Double | `[189.0]` |
| `iconst_5` | 放入整数 5 | `[189.0, 5]` |
| `i2d` | 把 5 也转成 Double | `[189.0, 5.0]` |
| `ddiv` | 取出两个 Double 相除，放回浮点商 | `[37.8]` |
| `dreturn` | 返回结果 | `[]` |

第二次转换从哪里来？Kotlin 允许 `Double` 除以 `Int`，而 JVM 的 `ddiv` 需要两个 `double` 操作数。编译器为右边的整数 5 补上了一次转换。第 5 节的 `div` 约定用来解释源码如何选择运算，在这份字节码里，编译器直接生成了对应的除法指令。

复现实验时保留参数 `n` 很重要。若直接写 `(189 / 5).toDouble()`，编译器可能在编译阶段就算出结果。这个优化叫作**常量折叠**。看到一条加载常量的指令时，单靠它已经看不出之前用过哪种除法了。

## 7. 浮点数的表示与精度

第 2 节提到，浮点数的范围和精度是两回事。先看它怎样保存小数，再看为什么连某些整数也保存不准。

### 7.1 二进制怎样表示小数

十进制小数点后的各位依次代表十分之一、百分之一、千分之一。二进制小数点后的各位依次代表二分之一、四分之一、八分之一。

例如，十进制的 1.75 可以写成 `1 + 1/2 + 1/4`，用二进制写就是 `1.11`。

![二进制 1.11 从左到右的位权为 1、二分之一和四分之一，三项相加得到十进制 1.75。](/images/kotlin-variables/binary-fraction.svg)

如果二进制小数点后只有两位，把各项通分后，分母就是 4。推广到任意有限的 k 位，分母就可以写成 2 的 k 次方。

0.1 写成分数是 1/10，1.8 是 9/5。两个最简分数的分母都有因数 5。无论取多少位，2 的幂都不能被 5 整除，因此有限位二进制小数无法精确表示它们。

### 7.2 IEEE 754 如何分配有限的位数

十进制可以用科学记数法把 175 写成 1.75 × 10²。二进制也能把小数点移到第一个 1 后面。例如，二进制的 `111.0` 等于二进制的 `1.11` 乘以 2²，十进制的值是 7。

在 IEEE 754 的二进制浮点格式中，这样的数由三个字段共同表示。

![Float 用 1、8、23 位分别表示符号、指数和小数部分。Double 用 1、11、52 位。](/images/kotlin-variables/ieee754.svg)

- **符号位**区分正负。
- **指数字段**记录经过编码的指数，决定数值的数量级。
- **小数字段**保存小数点后面的二进制数字，决定同一数量级内能区分多近的两个数。

以刚才的 7 为例，符号为正，实际指数为 2，二进制有效数字是 `1.11`。为什么只存小数点后的 `11` 就够了？

把小数点移到第一个非零数字之后，二进制里这个数字只能是 1。对于能按这种方式编码的**正规数**，读取时就能补回开头的 1。于是 `Float` 用 23 位小数字段获得了 **24 位二进制有效精度**，`Double` 用 52 位获得了 53 位。零和非常接近零的次正规数有另外的编码规则。

### 7.3 相邻整数何时变得无法区分

下面两个整数都在 `Float` 可表示的范围内。

```kotlin
val a = 16_777_216
val b = a + 1

println(a == b)                      // false
println(a.toFloat() == b.toFloat())  // true
println(b.toFloat().toInt())         // 16777216
println(b.toDouble().toInt())        // 16777217
```

16,777,216 恰好等于 2²⁴。写成二进制，2²⁴ + 1 的最高位和最低位都是 1，要同时保留它们需要 25 位有效数字。`Float` 只有 24 位。

![从 16,777,216 开始，相邻 Float 相距 2。中间的整数 16,777,217 舍入到 16,777,216。](/images/kotlin-variables/float-spacing.svg)

为什么间隔恰好是 2？把二进制小数点后最后一位加 1，相当于在有效数字上加 2⁻²³。在 2²⁴ 到 2²⁵ 之间，实际增量就是 2²⁴ × 2⁻²³ = 2。前一个区间的指数少 1，间隔也就只有 1。

16,777,217 到左右两个可表示的数距离相等。JVM 在这种情况下选择二进制有效数字末位为 0 的那个值，这次选中了左边的 16,777,216。再转回 `Int` 时，原值和舍入后的值已经无法区分。

**选择类型时，除了看最大值，还要看业务需要区分的两个值相距多远。** 如果用 `Float` 记录字节数，文件达到 16 MiB 后，再下载一个字节，计数就可能看起来没有变化。

### 7.4 为什么有些舍入误差看不出来

和 0.1 一样，0.2 和 0.4 在 `Double` 中也只能近似表示。把它们分别加到 0.1 上，为什么一个结果带着明显的误差，另一个结果却恰好是 0.5？

把下面的程序保存为 `Rounding.kt`。先对比两种写法算出的和，再看换一个加数会发生什么。

```kotlin
fun folded(): Double = 0.1 + 0.2
fun add(a: Double, b: Double): Double = a + b

fun main() {
    println(folded())       // 0.30000000000000004
    println(add(0.1, 0.2)) // 0.30000000000000004
    println(add(0.1, 0.4)) // 0.5
}
```

舍入分两个阶段。先把每个十进制字面量转换成最接近它的 `Double`，再把这两个近似值的和舍入到最接近的 `Double`。

**0.1 加 0.2**。想象用无限精度把两个 `Double` 近似值相加。得到的和恰好落在两个相邻的 `Double` 正中间。下图用打印出来的十进制数标记两个端点。

![0.1 与 0.2 的 Double 近似值之和恰在中点。左端打印为 0.3，二进制有效数字末位为 1。右端打印为 0.30000000000000004，末位为 0，因此选中右端。](/images/kotlin-variables/double-rounding.svg)

还记得第 7.3 节的 `16,777,217` 吗？两次都遇到了中点，选的都是**二进制有效数字末位为 0** 的那个值。上次它在左边，这次它在右边，所以打印出 `0.30000000000000004`。

**0.1 加 0.4**。两个近似值的和略大于 0.5，但离 0.5 最近。0.5 恰好等于二分之一，能用二进制精确表示，所以舍入后正好得到它。

**输入有误差，最后的结果仍可能精确。** 要判断误差是否保留下来，还得看结果附近有哪些数可以表示。

<details>
<summary>用字节码验证前两行的加法发生在什么时候</summary>

沿用第 6 节的工具，在文件所在目录执行下面两条命令。

```sh
kotlinc Rounding.kt -d rounding.jar
javap -classpath rounding.jar -c RoundingKt
```

在本文使用的 Kotlin/JVM 2.2.20 下，`folded` 中的 `ldc2_w` 直接加载常量 `0.30000000000000004`。编译器提前算出了结果，这就是第 6.3 节的常量折叠。`add` 的两个参数要等调用时才能确定，方法体用 `dadd` 执行浮点加法。两行输出相同，生成的指令却不同。

</details>

### 7.5 为什么括号会影响计算结果

把换算比例 `9.0 / 5` 提前算好，在数学上和先乘再除等价。单独运行下面的完整程序，观察括号对结果的影响。

```kotlin
import kotlin.math.nextUp

fun main() {
    val c = 21
    val a = c * 9.0 / 5
    val b = c * (9.0 / 5)

    println(a)                // 37.8
    println(b)                // 37.800000000000004
    println(b - a)            // 7.105427357601002E-15
    println(a.nextUp() == b)  // true
}
```

这里先省略了两边都要加的 32。`nextUp()` 返回比当前值大的下一个可表示的浮点数。最后一行得到 `true`，说明这两个结果在 `Double` 能表示的数中恰好相邻。

- `c * 9.0 / 5` 先得到 189.0，这个整数可以精确表示。除以 5 时，才需要把数学上的 37.8 舍入到一个可表示的值。
- `c * (9.0 / 5)` 先把 1.8 舍入成一个略大的近似值。接下来乘以 21，第一步的偏差也跟着放大，乘积再次舍入，落在了相邻的另一个值上。

为什么第一行只打印了 `37.8`？通常打印一个 `Double`，只需给出足以让程序读回同一个浮点值的十进制数字。屏幕上显示一位小数，并不能证明它在内存里恰好等于 189/5。

第 5 节的整数截断丢掉了整整 0.8，这里的两个结果只相差约 0.0000000000000071。前者足以让温度显示错误，后者在保留一位小数的温度计上看不出来。这个量级差异会直接影响我们怎样写测试。

## 8. Android 下载进度与整数溢出

当页面只显示整数百分比时，舍去不足 1% 的部分可能恰好符合需求。这时就要换一个角度检查算式，看看每一步的整数能不能装得下。

### 8.1 为什么下载一半却显示 −31%

假设总大小已知且大于零，已下载量在零和总大小之间。一个 50 MiB 的文件已经下载了 25 MiB，进度应该是 50%。每 MiB 包含 1,048,576 字节。

```kotlin
val downloaded = 25 * 1024 * 1024
val total = 50 * 1024 * 1024

println(downloaded / total * 100)             // 0
println(downloaded * 100 / total)             // -31
println((downloaded * 100).toLong() / total)  // -31
println(downloaded * 100L / total)            // 50
```

**先除再乘**的问题已经见过。25 除以 50 的整数商是 0，乘以 100 后仍是 0。

**先乘再除**避免了过早截断，但乘积超出了 `Int` 范围。

| 计算的量 | 数学上的值 |
| --- | ---: |
| 已下载字节数 | 26,214,400 |
| Int 能表示的最大值 | 2,147,483,647 |
| 已下载字节数乘以 100 | 2,621,440,000 |

JVM 的 32 位整数乘法只保留乘积的低 32 位。本例的乘积越过了有符号整数的上限，保留下来的位按有符号数解释，得到 `2,621,440,000 − 2³² = −1,673,527,296`。再除以总字节数 52,428,800，向零截断得到 −31。

![Int 最大值的位模式加一后，最高位从 0 变成 1，结果变为 Int 最小值。](/images/kotlin-variables/overflow.svg)

第三个算式把已经溢出的负数转成了 `Long`。第四个算式只在 `100` 后加了一个 `L`，乘法就会产生 `Long` 结果。任意非负 `Int` 乘 100 都在 `Long` 范围内，所以在本例约定下可以安全计算。

### 8.2 推导第一个会溢出的输入

假设线上只有大文件偶尔出现负进度，怎样找到最小复现条件？

乘积必须满足 `downloaded × 100 ≤ 2,147,483,647`。两边除以 100，取整数部分，得出最后一个安全的字节数。现在只需测试相邻的两个值。

```kotlin
val limit = Int.MAX_VALUE / 100
println(limit)              // 21474836
println(limit * 100)        // 2147483600
println((limit + 1) * 100)  // -2147483596
println((limit + 1) * 100L) // 2147483700
```

只多下载一个字节，乘积就从正数变成了负数。这个边界由**已下载字节数**决定。即使下载的是同一个大文件，刚开始时进度也可能一直正常。

实际接入 Android 的 [DownloadManager](https://developer.android.com/reference/android/app/DownloadManager#COLUMN_TOTAL_SIZE_BYTES) 时，总大小字段初始值为 `-1`。此时还算不出百分比。即使总大小已知，如果已下载量本身是 `Long`，乘以 100 之前仍要检查它是否超过 `Long.MAX_VALUE / 100`。

### 8.3 从 Int 输入过渡到 Long 输入

第 8.1 节的 `downloaded * 100L / total` 只把**运算结果**扩大到了 `Long`。`downloaded` 和 `total` 本身仍是 `Int`。要记录 3,000,000,000 字节的文件大小，必须更早做决定。

先看已有的 `Int` 数据怎么传给接收 `Long` 的函数。下面这段程序只处理同一个 50 MiB 文件，假设总大小为正，乘积也在安全范围内。

`percentOf` 使用 Kotlin 的**表达式函数体**。括号里的两个参数都是 `Long`，括号后的 `: Long` 是返回值类型。等号右边的算式就是函数要返回的结果。

```kotlin
fun percentOf(downloaded: Long, total: Long): Long =
    downloaded * 100L / total

fun main() {
    val downloaded = 25 * 1024 * 1024
    val total = 50 * 1024 * 1024

    // println(percentOf(downloaded, total))  // 编译失败，参数需要 Long
    println(percentOf(downloaded.toLong(), total.toLong()))  // 50
}
```

这里的 `toLong()` 能保留两个输入，因为这两个字节数原本就能用 `Int` 表示。对于更大的文件，如果读入时已经丢失了高位，事后再转换就晚了。拿到以 `Long` 表示的字节数时，直接保留这个类型。手动构造测试数据时，30 亿字节可以直接写成 `3_000_000_000L`。如果按 GiB 换算，就从第一个乘数开始用 `Long`，例如 3 GiB 写成 `3L * 1024 * 1024 * 1024`。

### 8.4 为什么 29% 变成了 28%？

如果先转成 `Double` 算出比例，再乘以 100，就能绕开整数乘法溢出。试试一个正好下载了 29% 的文件。

```kotlin
val downloaded = 29L
val total = 100L
val ratio = downloaded.toDouble() / total
val percent = ratio * 100

println(percent)
println(percent.toLong())
println(downloaded * 100L / total)
```

三行依次输出浮点百分比、截断后的整数和全程使用整数运算的结果。

```text
28.999999999999996
28
29
```

数学上的比例是 0.29。和第 7 节的 0.1 一样，0.29 在二进制中只能近似表示。这里的近似值略小于 0.29，乘回 100 后仍略小于 29。接着 `toLong()` 向零截断，原本很小的误差就变成了整整一个百分点。

能靠四舍五入解决吗？如果下载了 1,000 字节中的 999 字节，进度是 99.9%，四舍五入会提前显示 100%。这里的显示规则是**只计入已经完成的整数百分比**。因此在乘积安全的范围内，我们保留整数运算，最后一步才做除法。

### 8.5 处理未知大小与不合法的进度

现在把输入检查、计算和文字格式化放在同一个函数里。下面是独立的 `Progress.kt`，可以直接在 JVM 上运行。函数名后的两个参数分别接收已下载字节数和总字节数，括号后的 `: String` 表示返回一段文字。

这个例子约定，总大小无效或计数不一致时显示「进度未知」。乘积可能溢出时，只显示已下载字节数。字符串里的 `$percent` 会替换成变量的文本表示，这种写法叫作**字符串模板**。

```kotlin
fun progressText(downloaded: Long, total: Long): String {
    if (total <= 0 || downloaded < 0 || downloaded > total) {
        return "进度未知"
    }
    if (downloaded > Long.MAX_VALUE / 100) {
        return "已下载 $downloaded 字节"
    }
    val percent = downloaded * 100L / total
    return "$percent%"
}

fun main() {
    check(progressText(0L, 100L) == "0%")
    check(progressText(1L, 3L) == "33%")
    check(progressText(29L, 100L) == "29%")
    check(progressText(999L, 1_000L) == "99%")
    check(progressText(100L, 100L) == "100%")
    check(progressText(1_500_000_000L, 3_000_000_000L) == "50%")

    check(progressText(10L, -1L) == "进度未知")
    check(progressText(10L, 0L) == "进度未知")
    check(progressText(-1L, 100L) == "进度未知")
    check(progressText(101L, 100L) == "进度未知")

    val limit = Long.MAX_VALUE / 100
    check(progressText(limit, limit) == "100%")
    check(progressText(limit + 1, limit + 1) == "已下载 ${limit + 1} 字节")
    println("12 组进度检查全部通过")
}
```

`||` 表示「或者」，任一条件成立就进入分支。`return` 会结束本次函数执行，因此总大小为零时不会执行到除法。`check` 用来验证条件，条件不成立就会报告错误。`${limit + 1}` 中的花括号让字符串模板可以容纳整个表达式。

第一组的六个用例中，有三个专门用来区分容易混淆的计算方式。

| 已下载 / 总大小 | 能发现的错误 | 错误显示 | 预期 |
| --- | --- | ---: | ---: |
| 1 / 3 | 先做整数除法再乘 100 | 0% | 33% |
| 29 / 100 | 用浮点数计算后直接截断 | 28% | 29% |
| 999 / 1,000 | 把百分比四舍五入 | 100% | 99% |

第二组验证四种异常输入。第三组把已下载量和总大小同时设为临界值，再各加一个字节。两次都已经下载完毕，只有第二次会触发乘法保护。

### 8.6 在 TextView 中显示进度

在 Android 工程中保留 `Progress.kt` 中的 `progressText`，把 `main` 换成下面的函数。在界面线程上调用它，传入页面中的 `TextView` 和两项字节数。

```kotlin
fun showProgress(view: android.widget.TextView, downloaded: Long, total: Long) {
    view.text = progressText(downloaded, total)
}
```

为什么要先生成文字？再看一个可以单独放入 Android 工程的对照实验。这里在函数内定义 `percent`，三种写法都能读取它。对照编译时每次只保留一条设置文字的语句。第二条会查找资源，运行前请先看下方的说明。

```kotlin
fun showSample(view: android.widget.TextView) {
    val percent = 50L
    // view.setText(percent)          // 编译失败
    // view.setText(percent.toInt())  // 按资源 ID 查找文字
    view.text = "$percent%"           // 显示 50%
}
```

[TextView 的 setText 重载](https://developer.android.com/reference/android/widget/TextView#setText(int)) 和第 5 节的 `div` 一样，会根据参数类型选择不同的操作。

| 传入的值 | 类型 | 结果 |
| --- | --- | --- |
| `percent` | `Long` | 没有匹配的重载，编译失败 |
| `percent.toInt()` | `Int` | 查找编号为 50 的字符串资源，找不到时会抛出异常 |
| `"$percent%"` | `String` | 调用接收 `CharSequence` 的重载，显示 `50%` |

这里把 `Long` 转成 `Int` 虽然通过了类型检查，却改变了参数的含义。选择转换方法之前，先确认接口需要的是数值、资源编号，还是要显示的文字。

## 9. 温度换算与边界测试

第 5 节发现了两种独立的错误。整数除法会截掉小数，整数乘法可能溢出。要分别设计什么样的输入，才能把它们找出来？

### 9.1 用有余数的输入检查除法

先比较下面两个函数。它们都能通过 −40°C、0°C 和 100°C 三组测试。这里先读公式，第 9.3 节提供完整的测试程序。

```kotlin
fun truncated(c: Int): Double = (c * 9 / 5).toDouble() + 32
fun fahrenheit(c: Int): Double = c * 9.0 / 5 + 32
```

只要 `c * 9` 能被 5 整除，整数除法就不会丢掉小数。9 和 5 没有大于 1 的公因数，所以在乘法没有溢出的前提下，只需检查 `c` 是不是 5 的倍数。

−40、0、100 恰好都是 5 的倍数。它们虽然覆盖了负数、零和正数，却都走到了整除的情形。补上 1 和 −1 就能同时检查有余数的正数与负数。

| 输入 °C | truncated 返回值 °F | 预期 °F |
| ---: | ---: | ---: |
| −40 | −40.0 | −40.0 |
| 0 | 32.0 | 32.0 |
| 100 | 212.0 | 212.0 |
| 1 | 33.0 | 33.8 |
| −1 | 31.0 | 30.2 |

### 9.2 用相邻的输入检查乘法

如果把公式改成 `(c * 9).toDouble() / 5 + 32`，上面五组测试都会通过。除法已经改对了，乘法仍然使用 `Int`。

沿用下载进度的推导方法，最后一个不会让乘积溢出的正整数是 `Int.MAX_VALUE / 9`，即 238,609,294。再加 1，乘积就越过上限。这两个输入用来检查函数支持的 `Int` 范围，远远超出了真实气温。

| 输入 | 先做整数乘法 | 预期结果 |
| ---: | ---: | ---: |
| 238,609,294 | 429,496,761.2 | 429,496,761.2 |
| 238,609,295 | −429,496,696.2 | 429,496,763.0 |

第二行的预期值可以直接手算。238,609,295 能被 5 整除，先除以 5 得到 47,721,859，再乘以 9 加上 32，结果为 429,496,763。这个顺序只用来核对这组数据，换成不能整除的输入就会遇到第一个问题。

### 9.3 让测试指出错误发生在哪一步

下面是独立运行的 `Temperature.kt`。请用它替换整个文件，避免重复声明上面的函数。`abs` 计算绝对值，`check` 在条件不成立时报告错误。这里允许的绝对误差是百万分之一华氏度，足以容纳这七个样例的浮点舍入差异，也能发现丢掉的 0.8°F。

```kotlin
import kotlin.math.abs

fun fahrenheit(c: Int): Double = c * 9.0 / 5 + 32

fun checkReading(c: Int, expected: Double) {
    val actual = fahrenheit(c)
    check(abs(actual - expected) < 0.000001) {
        "输入 $c°C，预期 $expected°F，实际 $actual°F"
    }
}

fun main() {
    checkReading(-40, -40.0)
    checkReading(0, 32.0)
    checkReading(100, 212.0)
    checkReading(1, 33.8)
    checkReading(-1, 30.2)
    checkReading(238_609_294, 429_496_761.2)
    checkReading(238_609_295, 429_496_763.0)
    println("7 组温度检查全部通过")
}
```

每次只替换 `fahrenheit` 等号右边的表达式，观察第一个失败的输入。

- 换成 `(c * 9 / 5).toDouble() + 32`，第 4 组失败。输入 1°C，预期 33.8°F，实际 33.0°F。检查除法前的类型。
- 换成 `(c * 9).toDouble() / 5 + 32`，前 6 组通过，第 7 组失败。正数变成了负数，检查乘法前的类型。
- 换回 `c * 9.0 / 5 + 32`，7 组全部通过。

## 10. 知识回顾与自测

读一段计算代码时，可以按下面的顺序检查。

1. **能读到这个变量吗？** 检查变量的作用域，以及每条能执行到这里的路径是否都已完成初始化。
2. **改的是变量还是对象？** 给变量换一份列表需要 `var`。向原列表添加元素时，要看编译器在调用处能否确定它是可变列表。
3. **变量是什么类型？** 先看类型标注。省略标注时，编译器会结合初始表达式和上下文推断类型。
4. **需要转换吗？** `Int` 值可直接赋给 `Number` 变量。要把这个值转成 `Long`，可以调用 `toLong()`。
5. **哪一步可能丢失信息？** 先检查乘积是否溢出，再看除法两边的类型。整数除法向零截断，事后转成 `Double` 也找不回小数部分。用浮点数计算时，还要考虑舍入误差。

### 10.1 哪一行需要 var？

先分别取消第 2 行和第 3 行的注释，每次只试一行。然后把第 1 行的 `val` 改成 `var`，再试一次。哪一行现在可以编译？

```kotlin
val scores: List<Int> = mutableListOf(80, 90)
// scores = listOf(60)
// scores.add(100)
```

<details>
<summary>核对变量与列表类型</summary>

用 `val` 时两行都不能编译，原因不同。第 2 行要重新赋值，第 3 行要通过 `List<Int>` 调用它没有提供的 `add`。

改成 `var` 后，第 2 行可以编译。即使同时取消两行注释，第 3 行仍然会报错，因为 `listOf(60)` 的返回类型是只读的 `List<Int>`。如果只想向最初的列表追加元素，可以保留 `val`，把第一行改为 `val scores = mutableListOf(80, 90)`，只取消第 3 行的注释。

</details>

**再改一个条件。** 这次保留 `var`，把第 2 行的 `listOf` 换成 `mutableListOf`，按顺序运行下面的代码。第 3 行能通过编译吗？

```kotlin
var scores: List<Int> = mutableListOf(80, 90)
scores = mutableListOf(60)
scores.add(100)
println(scores)
```

<details>
<summary>为什么前一行赋值会影响下一行？</summary>

在本文使用的 Kotlin 2.2.20 中，程序输出 `[60, 100]`。`scores` 的声明类型仍是 `List<Int>`。第 2 行把一个 `MutableList<Int>` 赋给了它，到第 3 行之前没有其他赋值。编译器能确定此处的 `scores` 指向可变列表，因此允许调用 `add`。这种根据当前代码路径推断出更具体类型的机制叫作**智能转换**（smart cast）。

把 `scores.add(100)` 移到第 2 行赋值之前再编译，就会看到错误。这也是第 4.2 节要求分别验证两列操作的原因。实际写代码时，如果变量始终需要支持添加元素，可以直接声明为 `MutableList<Int>`。

</details>

### 10.2 同为 Double，结果为什么不同？

先写出两行算式的中间结果和最终结果，再运行代码验证。

```kotlin
val n = 9
println(n / 5 * 1.0)
println(n * 1.0 / 5)
```

<details>
<summary>核对每一步的类型和值</summary>

第一行先算 `9 / 5`，得到 `Int` 的 1，再乘以 1.0 得到 `Double` 的 1.0。第二行先得到 `Double` 的 9.0，除以 5 得到 1.8。即使最终类型相同，第一行在整数除法时已经丢掉了余数。

</details>

### 10.3 什么时候才能显示 100%？

一个文件共 3,000,000,000 字节。要求显示整数百分比，只有全部下载完毕才能显示 100%。当已下载量为总量的一半、还差一个字节、刚好完成时，分别应该显示什么？如果总大小变成 −1 呢？

<details>
<summary>核对结果与测试代码</summary>

预期依次是 50%、99%、100% 和「进度未知」。还差一个字节时，四舍五入会让页面提前显示 100%。先乘后做整数除法可以保留这个区别。保留第 8.5 节 `Progress.kt` 中的 `progressText`，用下面的语句替换 `main` 的内容。

```kotlin
val total = 3_000_000_000L
check(progressText(total / 2, total) == "50%")
check(progressText(total - 1, total) == "99%")
check(progressText(total, total) == "100%")
check(progressText(total / 2, -1L) == "进度未知")
println("4 组自测全部通过")
```

</details>

下一篇《Kotlin 空安全与可空类型》会把输入换成字符串。输入 `"0"` 可以换算出 32°F，输入 `""` 和 `"abc"` 时，怎样保留解析失败的信息？

[返回 Android 技术地图](/android/#language)

### 参考与复现

- [Kotlin 变量声明](https://kotlinlang.org/docs/basic-syntax.html#variables)、[集合的可变性](https://kotlinlang.org/docs/collections-overview.html)、[智能转换与赋值](https://kotlinlang.org/spec/type-inference.html#smart-casts)、[表达式函数体](https://kotlinlang.org/docs/functions.html#single-expression-functions)、[字符串拼接](https://kotlinlang.org/docs/strings.html#string-concatenation)。
- [数值类型与类型转换](https://kotlinlang.org/docs/numbers.html)、[运算符约定](https://kotlinlang.org/docs/operator-overloading.html#arithmetic-operators)、 [Int.plus 的重载](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/plus.html)、[Int.div 的重载](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/div.html)。
- [Kotlin Number](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-number/)、[JVM 数值装箱](https://kotlinlang.org/docs/numbers.html)、[基本类型数组](https://kotlinlang.org/docs/arrays.html#primitive-type-arrays)与 [Android D8](https://developer.android.com/tools/d8)。
- [JVM 浮点运算与舍入](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.8)与 [JVM 指令集](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html#jvms-6.5.ddiv)。
- 示例于 2026-12-14 在 Kotlin/JVM 2.2.20、JDK 21.0.11 下验证。`TextView` 示例用 Android SDK 36 编译，并通过 `javap` 核对了调用的重载。下载示例采用模拟字节数，未在 Android 设备上实测下载和界面显示。
