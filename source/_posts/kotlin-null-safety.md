---
title: Kotlin 空安全与可空类型
date: 2026-12-15 22:50:44
categories:
  - 移动开发
  - Android
tags: [Kotlin, 空安全, 可空类型]
---

## 1. 空值与可空类型

**`null` 叫作空值，用来表示某项数据缺失。** 例如，程序可以用字符串保存一段文字。如果收到了字符串，但里面一个字符也没有，就用空字符串 `""` 表示。如果连字符串都没收到，就可以用 `null` 表示。

变量用来保存值，类型决定变量可以保存哪些值。在 Kotlin 中，`String` 只允许保存字符串，属于**非空类型**。在类型名后面加一个问号，就得到了**可空类型** `String?`，它可以保存任意字符串，也可以保存 `null`。

![String? 的取值范围包含所有 String 值，也包含 null。空字符串、字符串 0 和字符串 null 都在 String 内。](/images/kotlin-null-safety/nullable-type.svg)

空字符串的长度是 0，`null` 却没有长度可读。Kotlin 的**空安全**机制会利用这个区别。把源码翻译成可执行代码时，编译器如果发现你要读取一个可能为 `null` 的字符串的长度，就会要求你先处理空值。

<!-- more -->

### 1.1 空字符串里有几个字符？

用一对双引号括起来的文字叫作**字符串**。`"0"` 里有一个字符，`""` 里没有字符。字符串有个叫作 `length` 的属性，可以用它读取长度。

```kotlin
fun main() {
    val text: String = ""
    val missing: String? = null

    println(text.length)      // 0
    println(text == "")       // true
    println(missing == null)  // true
    println(missing == "")    // false
}
```

程序从 `main` 开始，按顺序执行花括号里的语句。`val text: String = ""` 声明了一个名叫 `text` 的变量。冒号后面是变量的类型，等号右边是它的初始值。`val` 表示这个变量有了初始值之后就不能再赋新值。

`println` 打印括号里的结果，`//` 后面是注释。一个等号 `=` 用来赋值，两个等号 `==` 用来判断两边是否相等，结果是 `true`（真）或 `false`（假）。像 `text.length` 和 `missing == null` 这样能算出一个值的代码叫作**表达式**。

可以把这段代码放进 [Kotlin Playground](https://play.kotlinlang.org/)，选择 JVM，点击 Run。也可以把它保存为 `Main.kt`，在 Kotlin/JVM 工程里运行 `main`。除了特别注明要保留已有函数或属性的地方，下文带 `fun main()` 的示例都可以替换整个文件，只有几行语句的片段放进 `main` 的花括号里运行。

试着只改 `text` 的初始值。先换成 `" "`，再换成 `"0"`。两次打印的长度都是 1。空格也占一个位置。

| 写法 | 表示什么 | 能直接读到的字符串长度 |
| --- | --- | --- |
| `""` | 空字符串 | 0 |
| `" "` | 一个空格 | 1 |
| `"0"` | 字符 0 组成的字符串 | 1 |
| `"null"` | 四个字母组成的字符串 | 4 |
| `null` | 没有字符串 | 无法读取 |

表中最后两行如果直接交给 `println`，屏幕上都会出现 `null`。怎样验证它们是两个不同的值？

```kotlin
val letters: String? = "null"
val missing: String? = null

println(letters)           // null
println(missing)           // null
println(letters == null)   // false
println(missing == null)   // true
```

打印结果只告诉我们一段文字看起来是什么样。要判断变量有没有拿到字符串，可以直接用 `== null`。

### 1.2 问号改变了哪些赋值规则？

把 `val` 换成 `var`，就可以给同一个变量重新赋值。下面两个变量的初始值完全相同，只有类型相差一个问号。

```kotlin
var first: String = "5"
var second: String? = "5"

first = ""
second = ""
// first = null    // 编译失败
second = null

println(first.length)    // 0
println(second)          // null
```

两者都能保存空字符串，只有 `second` 能保存 `null`。取消 `first = null` 前面的注释，编译器会在赋值这一步报错，程序还没有开始运行。

**`val` 和 `var` 决定能否重新赋值，`String` 和 `String?` 决定可以赋什么值。** 因此 `val text: String? = null` 合法，`var text: String = null` 会被拒绝。

还可以把问号写在其他类型后面。`Int` 用来表示整数，`Int?` 可以保存一个整数或 `null`。整数 0 也在它允许的取值范围内。

### 1.3 允许为空，等于已经有值了吗？

```kotlin
val text: String?
// println(text)  // 编译失败
text = null
println(text)     // null
```

第一行只声明了变量。第二行如果取消注释，编译器会指出变量还没有初始化。第三行执行了第一次赋值，叫作**初始化**。从这一行开始，程序有了确定的值 `null`，所以最后一行可以读取。

反过来，只写初始值，把类型省掉呢？

```kotlin
var text = "5"
// text = null   // 编译失败

var input: String? = null
input = "5"
println(input)   // 5
```

编译器根据 `"5"` 推断出 `text` 的类型是 `String`。如果变量以后还要保存 `null`，声明时就写出 `String?`。

<details>
<summary>那为什么不能先写 var input = null，稍后再放入字符串？</summary>

```kotlin
var input = null
// input = "5"  // 编译失败
```

只有 `null` 这个初始值，没有其他类型信息时，编译器推断出的类型是 `Nothing?`。`Nothing` 没有任何实例，允许空值之后，`Nothing?` 能取的值就只有 `null`。编译器不会等到后面看到 `"5"` 再把变量的类型改成 `String?`。

</details>

## 2. 空值检查与智能转换

### 2.1 为什么传入了字符串，读取仍然会报错？

`"5"` 的长度是 1。如果把读取长度的代码移到一个函数里，让它也能接收 `null`，会发生什么？

```kotlin
fun showLength(text: String?) {
    // println(text.length)  // 编译失败
    println(text == null)
}

fun main() {
    showLength("5")   // false
    showLength("")    // false
    showLength(null)  // true
}
```

把一段操作起个名字，之后就能通过这个名字反复执行它，这样的一段代码叫作**函数**。`fun` 用来定义函数。调用 `showLength("5")` 时，括号里的 `"5"` 交给参数 `text`，函数里的语句执行一次。三次调用各自拿到一个值。

`String` 的每个值都能交给 `String?` 使用。在类型关系上，`String` 是 `String?` 的**子类型**。反过来，接收 `String?` 的函数必须考虑调用方传来 `null` 的情况。

取消注释后，即使删掉后两次调用，只留下 `showLength("5")`，`text.length` 仍然无法编译。编译器检查函数体时依据的是参数声明。凡是符合 `String?` 的输入，都可能出现在这里。

### 2.2 在哪个分支里可以直接读取？

`!=` 表示不相等。用 `if (text != null)` 把执行过程分成两条路。

```kotlin
fun showLength(text: String?) {
    if (text != null) {
        val present: String = text
        println(present.length)
    } else {
        println("没有收到文字")
    }
    // println(text.length)  // 编译失败
}

fun main() {
    showLength("5")   // 1
    showLength("")    // 0
    showLength(null)  // 没有收到文字
}
```

当 `text` 是 `""` 时，`text != null` 成立。程序进入第一个分支，读出长度 0。只有传入 `null`，才会进入 `else` 分支。

![判断 text 是否为空后，非空分支可以当作 String 使用。两个分支重新汇合后，text 仍可能为空。](/images/kotlin-null-safety/branches.svg)

留意 `val present: String = text`。右边的参数声明为 `String?`，左边却能用 `String` 接收。编译器根据到达这一行所需的条件，知道 `text` 一定有字符串。这种在特定位置把一个值当作更具体的类型来使用的能力，叫作**智能转换**（smart cast）。

这里没有创建新的字符串。可以把分支里的两行简化成 `println(text.length)`。离开分支后，两条路重新汇合，传入 `null` 的那次调用也能走到这里，最后一行就不能直接读长度了。

### 2.3 提前返回以后，编译器还知道什么？

把空值分支提前处理完，看看能否在 `if` 外读取长度。

```kotlin
fun describe(text: String?): String {
    if (text == null) {
        return "没有收到文字"
    }
    return "长度为 " + text.length
}

fun main() {
    println(describe(null))  // 没有收到文字
    println(describe(""))    // 长度为 0
    println(describe("5"))   // 长度为 1
}
```

参数列表后面的 `: String` 表示函数返回一段文字。`return` 把结果交给调用方，同时结束这一次函数执行。字符串后面的 `+` 把长度拼到文字末尾。

这一次，`text` 为空的那条路已经结束。任何能到达最后一行的调用都满足 `text != null`。**要判断某一行能不能直接使用一个可空变量，就看空值有没有机会走到这一行。** 这个推断还有一个前提，从检查到使用，读到的得是同一个值。第 6 节会让这两次读取产生不同的结果。

## 3. 安全调用、默认值与非空断言

### 3.1 安全调用会返回什么？

如果收到字符串就取长度，没有收到就把 `null` 传给下一步，可以这样写。

```kotlin
fun lengthOf(text: String?): Int? {
    if (text == null) return null
    return text.length
}

fun main() {
    println(lengthOf("5"))   // 1
    println(lengthOf(""))    // 0
    println(lengthOf(null))  // null
}
```

只把函数体换成一行，三个结果保持不变。

```kotlin
fun lengthOf(text: String?): Int? {
    return text?.length
}
```

`?.` 叫作**安全调用运算符**。左边的值叫作接收者。它是字符串时，读取 `length`。它是 `null` 时，跳过读取，整个表达式的结果是 `null`。

字符串的 `length` 是 `Int`，安全调用还可能返回 `null`，所以这里的 `text?.length` 是 `Int?`。声明 `val size = text?.length` 时，编译器能把这个问号一起推断出来。

### 3.2 连续两次安全调用

`trim()` 去掉字符串两端的空白。输入 `" 5 "` 时，去掉两端的空格之后，长度从 3 变成 1。

```kotlin
fun trimmedLength(text: String?): Int? {
    val clean: String? = text?.trim()
    val size: Int? = clean?.length
    return size
}

fun main() {
    println(trimmedLength(" 5 "))  // 1
    println(trimmedLength("   "))  // 0
    println(trimmedLength(null))   // null
}
```

把中间值代回去，就得到 `text?.trim()?.length`。第二个问号保护的是 `trim` 这一步的结果。

| `text` | `text?.trim()` | `text?.trim()?.length` |
| --- | --- | --- |
| `" 5 "` | `"5"` | `1` |
| `"   "` | `""` | `0` |
| `null` | 跳过 `trim()`，得到 `null` | 跳过 `length`，得到 `null` |

把最后一行与中间一行对照。空格全部去掉以后，留下的空字符串还有长度。只有接收者为 `null` 时，对应的安全调用才会跳过。

### 3.3 什么时候使用默认值？

假设界面上有个字符计数器。没有收到文字和收到了空字符串时，计数器都要显示 0。此时可以用 `text?.length ?: 0`。

`?:` 叫作 **Elvis 运算符**。先算左边，结果为 `null` 才计算右边。要观察右边执行了几次，可以让它在返回默认值之前打印一行字。

```kotlin
fun fallback(): Int {
    println("使用默认值")
    return 0
}

fun count(text: String?): Int {
    return text?.length ?: fallback()
}

fun main() {
    println(count(""))
    println(count(null))
}
```

```text
0
使用默认值
0
```

第一次调用，左边得到了数字 0，已经有结果了。第二次调用，左边得到了 `null`，这才需要调用 `fallback()`。**`?:` 只检查 `null`。数字 0、空字符串和布尔值 `false` 都会保留下来。**

两条路最终都给出整数，所以 `count` 可以返回 `Int`。如果右边也可能返回 `null`，整个表达式就仍然可能是可空类型。

### 3.4 用 Elvis 运算符提前返回

假设计数器需要区分「没有收到文字」和「收到了 0 个字符」。再用 `?: 0` 就分不出来了。可以把第 2 节的提前返回写在 `?:` 右边。

```kotlin
fun describe(text: String?): String {
    val size: Int = text?.length ?: return "没有收到文字"
    return "长度为 $size"
}

fun main() {
    println(describe(null))  // 没有收到文字
    println(describe(""))    // 长度为 0
}
```

字符串里的 `$size` 会替换成变量的值。`size` 明明要求一个整数，右边为什么能写一句返回字符串的代码？

- 有字符串时，`text?.length` 给出整数，完成对 `size` 的初始化。
- 没有字符串时，`return` 直接把提示文字交给 `describe` 的调用方。这次执行到不了下一行，也不会把提示文字赋给 `size`。

<details>
<summary>再看一层，return 表达式本身是什么类型？</summary>

在 Kotlin 中，`return "没有收到文字"` 这个表达式的类型是 `Nothing`，表示执行到这里不会正常产生一个值供后面的计算使用。返回给调用方的那段文字才是 `String`。这正是 `Nothing` 和第 1 节里 `Nothing?` 的区别，后者还有一个可用的值 `null`。

</details>

### 3.5 非空断言失败会怎样？

`text!!` 表示要求当前的值一定非空。值存在时会得到非空值，遇到 `null` 就在运行时抛出 `NullPointerException`，简称 NPE，也叫空指针异常。

```kotlin
fun requiredLength(text: String?): Int {
    return text!!.length
}

fun main() {
    println(requiredLength(""))    // 0
    // println(requiredLength(null))  // 取消注释后，运行时抛出异常
}
```

前面的 `text.length` 反例在编译时就被拦下了。加上 `!!` 后代码能编译，检查发生在实际执行这行代码时。用户没填内容是一种可以预料的输入，程序应该告诉用户接下来怎么做。

| 写法 | 输入 `null` | 输入 `""` | 对调用方意味着什么 |
| --- | --- | --- | --- |
| `text?.length` | `null` | `0` | 可以继续区分两种输入 |
| `text?.length ?: 0` | `0` | `0` | 两种输入共用同一个结果 |
| `text?.length ?: return "没有收到文字"` | 函数提前返回 | 得到 `0`，继续执行 | 后续代码只处理有长度的情况 |
| `text!!.length` | 抛出异常 | `0` | 执行这一步的前提是一定有字符串 |

## 4. 从字符串中读取整数

### 4.1 两种不同的失败

现在要设置一条提醒。用户输入的是文字，程序需要知道等待多少分钟。输入 `"5"` 表示 5 分钟后提醒，输入 `"0"` 表示立即提醒。

把字符串按数字的写法读成整数，这一步叫作**解析**。`toInt()` 可以把 `"5"` 解析成整数 5。已经学过安全调用，试试下面这段程序。

```kotlin
fun parse(text: String?): Int? {
    return text?.toInt()
}

fun main() {
    println(parse(null))   // null
    println(parse("0"))    // 0
    // println(parse("abc"))  // 运行时抛出 NumberFormatException
}
```

传入 `null` 时，程序跳过了 `toInt()`。传入 `"abc"` 时，有一个真实的字符串，程序自然会调用 `toInt()`。这次失败发生在函数内部，三个字母无法组成一个整数。

`?.` 能跳过一次调用，却不会捕获被调用函数抛出的异常。对用户可以自由输入的文字，可以选用 [`toIntOrNull()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/to-int-or-null.html)。解析成功时它给出一个 `Int`，失败时给出 `null`。

```kotlin
fun parse(text: String?): Int? {
    return text?.toIntOrNull()
}

fun main() {
    println(parse(null))    // null
    println(parse(""))      // null
    println(parse("abc"))   // null
    println(parse("0"))     // 0
    println(parse("5"))     // 5
}
```

前三行都打印 `null`。第一行没有调用解析函数。第二、三行都调用了它，函数返回了 `null`。只拿到最后的 `Int?`，还能分清这三种情况吗？

![没有文本时跳过解析，空串和 abc 在解析时失败。三条路径都得到 null。字符串 0 解析为整数 0。](/images/kotlin-null-safety/parse.svg)

这里有两处可能产生空值，最后却只有一种 `null`。**只要两个输入已经变成了同一个结果，后续代码仅凭这个结果就无法还原它们的区别。** 要给出不同的提示，就得在区别消失之前做判断，或者另外保留原始输入。

### 4.2 有哪些文字能解析成整数？

`toIntOrNull()` 默认按十进制读取，开头允许一个正号或负号。`Int` 有取值范围，从 −2,147,483,648 到 2,147,483,647。格式符合要求但数值超出范围，也会返回 `null`。

```kotlin
println(" 5 ".toIntOrNull())           // null
println(" 5 ".trim().toIntOrNull())    // 5
println("+05".toIntOrNull())           // 5
println("-1".toIntOrNull())            // -1
println("5.0".toIntOrNull())           // null
println("2147483647".toIntOrNull())    // 2147483647
println("2147483648".toIntOrNull())    // null
```

前两行只相差一次 `trim()`。能不能接受两端的空格，由程序决定。最后两行只相差 1，却刚好跨过了 `Int` 的上限。

再看 `"-1"`。解析成功了，但「−1 分钟后提醒」不符合这项功能的要求。**字符串能否读成整数，和这个整数能否用作等待时间，需要分别判断。**

### 4.3 默认值放在哪一步，会改变哪些输入？

假设我们写了一个函数，希望它总能给出一个整数。

```kotlin
fun minutes(text: String?): Int {
    return text?.trim()?.toIntOrNull() ?: 0
}

fun main() {
    println(minutes("0"))    // 0
    println(minutes(null))   // 0
    println(minutes(""))     // 0
    println(minutes("abc"))  // 0
}
```

四次调用都成功返回了 0。如果接下来按这个数字设置提醒，漏填和输错也会触发立即提醒。整个过程没有抛出异常，用户却得到了错误的结果。

比较下面三种写法。把 `"abc"` 代进去，检查哪一步会看见 `null`。

| 输入 `text` | `text?.toIntOrNull()` | `(text ?: "0").toIntOrNull()` | `text?.toIntOrNull() ?: 0` |
| --- | --- | --- | --- |
| `null` | `null` | `0` | `0` |
| `""` | `null` | `null` | `0` |
| `"abc"` | `null` | `null` | `0` |
| `"0"` | `0` | `0` | `0` |

写成 `(text ?: "0").toIntOrNull()`，先给缺失的**原始文字**提供默认值。`"abc"` 已经是一段文字，所以它会原样进入解析，最终得到 `null`。最后一列给**解析结果**提供默认值，连解析失败也一起变成了 0。

用 `"0"` 测试，三种实现看起来完全相同。再加上 `null` 和 `"abc"`，就能区分全部三种实现。

## 5. 为不同的输入给出不同的提示

### 5.1 为什么要先检查空白，再解析数字？

提醒页面需要显示以下结果。这里先生成页面文字，暂时不调用系统设置提醒。

| 收到的值 | 页面显示 | 判断依据 |
| --- | --- | --- |
| `null` | 未收到提醒时间 | 页面没收到文字 |
| `""`、`"   "` | 请输入分钟数 | 去掉两端空白后没有字符 |
| `"abc"`、`"5.0"`、`"2147483648"` | 请输入有效的整数 | 不能表示一个 `Int` |
| `"-1"` | 分钟数不能为负数 | 能解析，数值不符合要求 |
| `"0"` | 立即提醒 | 有效的零 |
| `" 5 "` | 5 分钟后提醒 | 去掉两端空白后得到有效的正整数 |

先处理缺失，再处理空白，最后解析数字。每通过一次检查，后面的代码就可以少考虑一种情况。

```kotlin
fun reminderText(raw: String?): String {
    val text = raw?.trim() ?: return "未收到提醒时间"
    if (text.isEmpty()) return "请输入分钟数"

    val minutes = text.toIntOrNull() ?: return "请输入有效的整数"
    if (minutes < 0) return "分钟数不能为负数"
    if (minutes == 0) return "立即提醒"
    return "$minutes 分钟后提醒"
}

fun main() {
    println(reminderText("   "))   // 请输入分钟数
    println(reminderText("0"))     // 立即提醒
    println(reminderText(" 5 "))   // 5 分钟后提醒
}
```

`isEmpty()` 在字符串长度为 0 时返回 `true`。第一行的 `trim()` 已经去掉了两端的空白，所以这里能同时识别空串和只含空白的输入。

从变量声明里省掉了类型，能否把它们补回去？

| 名字 | 编译器确定的类型 | 执行到这里时已经知道什么 |
| --- | --- | --- |
| `raw` | `String?` | 可能没有文字 |
| `text` | `String` | 有文字，还可能是空串 |
| `minutes` | `Int` | 解析成功，还可能是负数 |

试着把 `if (text.isEmpty())` 那行移到 `val minutes` 后面。输入 `""` 时，程序会先在解析处返回「请输入有效的整数」。原本专门为漏填准备的提示再也显示不出来了。

### 5.2 怎样让测试发现默认值用错了？

保留上面的 `reminderText`，只替换 `main`。`check` 检查括号里的条件。条件成立就继续执行，失败时程序会停在对应的检查处。

```kotlin
fun main() {
    check(reminderText(null) == "未收到提醒时间")
    check(reminderText("") == "请输入分钟数")
    check(reminderText("   ") == "请输入分钟数")
    check(reminderText("abc") == "请输入有效的整数")
    check(reminderText("5.0") == "请输入有效的整数")
    check(reminderText("2147483648") == "请输入有效的整数")

    check(reminderText("-1") == "分钟数不能为负数")
    check(reminderText("0") == "立即提醒")
    check(reminderText("1") == "1 分钟后提醒")
    check(reminderText(" 5 ") == "5 分钟后提醒")
    check(reminderText("+05") == "5 分钟后提醒")
    check(reminderText("2147483647") == "2147483647 分钟后提醒")
    println("12 组提醒检查全部通过")
}
```

`"-1"`、`"0"`、`"1"` 落在零的两侧和零点，能发现把 `< 0` 写成 `<= 0` 的错误。最后一组和第六组相差 1，检查的是整数范围。这里故意用很大的分钟数测试解析边界，实际产品可以在解析成功后继续限制等待时长。

把 `val minutes` 那一行末尾的 `?: return "请输入有效的整数"` 改成 `?: 0`，再运行一次。前三组仍然通过，第四组 `"abc"` 会先失败。因为缺失和空白都在解析之前被拦住了，只有执行到解析这一步的输入才会受到改动影响。

## 6. 为什么检查过空值，编译器有时仍然拒绝读取？

### 6.1 重新赋值会改变判空的结论

先看一个可以重新赋值的局部变量。局部变量就是在函数内部声明的变量。

```kotlin
fun inspect(input: String?) {
    var text = input
    if (text == null) return

    println(text.length)
    text = null
    // println(text.length)  // 编译失败
}

fun main() {
    inspect("15")  // 2
}
```

第一次读取可以通过。虽然 `text` 用 `var` 声明，但从判空到第一次读取，中间没有重新赋值。执行 `text = null` 以后，前面的判断已经不能说明现在的值是什么。

下面反过来，用 `val` 声明一个每次读取都可能变化的属性。

### 6.2 一个只能读取一次的提醒

假设一条提醒只能领取一次。第一次读到 `"15"`，表示 15 分钟。领取后就清空，下一次只能读到 `null`。

在函数外声明的 `nextText` 是一个属性。它后面的 `get()` 叫作 **getter**，每次读取这个属性，都会执行一次花括号里的代码。

```kotlin
private var pending: String? = "15"

val nextText: String?
    get() {
        val result = pending
        pending = null
        return result
    }

fun main() {
    if (nextText != null) {
        // println(nextText.length)  // 编译失败
        println(nextText)           // null
    }
}
```

`private` 把这里的 `pending` 限制在当前文件中使用。程序没有创建第二个线程，判断和打印之间也没有写任何赋值语句。为什么能进入分支，却打印出 `null`？

| 执行位置 | 读取前的 `pending` | getter 返回 | 读取后的 `pending` |
| --- | --- | --- | --- |
| `if (nextText != null)` | `"15"` | `"15"` | `null` |
| `println(nextText)` | `null` | `null` | `null` |

两次出现的 `nextText` 触发了两次不同的读取。第一次检查通过，无法保证第二次取到的值还在。即使属性用 `val` 声明，调用方不能给它赋值，自定义 getter 仍然可以在每次读取时计算出不同的结果。

### 6.3 让检查和使用针对同一个值

保留上面的属性，只把 `main` 换成下面的代码，从头运行。

```kotlin
fun main() {
    val text = nextText
    if (text != null) {
        println(text.length)  // 2
        println(text)         // 15
    }
    println(nextText)         // null
}
```

第一行只调用一次 getter，把这一次得到的结果保存在局部变量 `text` 中。后面检查的是 `text`，读取长度用的也是 `text`。最后一行再次访问原属性，才会取到 `null`。

如果只关心长度，可以在程序刚开始时直接执行 `println(nextText?.length)`，同样得到 2。按 [Kotlin 安全调用的求值规则](https://kotlinlang.org/spec/expressions.html#navigation-operators)，一次 `?.` 只求一次左边的表达式。把它展开成 `if` 时，需要像上面一样先保存结果。

这也解释了智能转换对稳定性的要求。编译器需要确认从检查到使用，之前的判断仍然有效。普通局部 `val` 最容易满足这一点。局部 `var` 要看中途是否可能被改写，可写属性和带自定义 getter 的属性则无法直接沿用前一次读取的判断。更多条件见[智能转换的适用范围](https://kotlinlang.org/docs/typecasts.html#smart-cast-prerequisites)。

<details>
<summary>同一个值要用好几次，怎样用 ?.let 写？</summary>

仍然保留 `pending` 和 `nextText`，替换 `main` 后从头运行。

```kotlin
fun main() {
    nextText?.let { text ->
        println(text.length)  // 2
        println(text)         // 15
    }
    println(nextText)         // null
}
```

`?.` 先读取一次 `nextText`。有字符串时才调用 [`let`](https://kotlinlang.org/docs/scope-functions.html#let)，`text ->` 给这次收到的字符串起了名字，花括号里两次使用的都是这个值。把 `pending` 的初始值改为 `null`，就只会执行最后一行打印。

`let` 会返回花括号中最后一个表达式的结果。因此，写成 `raw?.let { text -> text.toIntOrNull() } ?: 0` 时，`"abc"` 也会得到 0。右边的默认值针对整个调用结果，仍然会遇到第 4.3 节的问题。

</details>

## 7. JVM 怎样表示可空的整数？

当 `text` 是可空的字符串时，`text?.length` 的类型是 `Int?`，`text?.length ?: 0` 的类型是 `Int`。为了能多返回一个 `null`，编译器需要做什么？

### 7.1 用三种方式读取同一个长度

Kotlin/JVM 编译器把源代码编译成一组供 Java 虚拟机（JVM）执行的指令，这些指令叫作**字节码**。把下面的代码保存为 `Lengths.kt`。这里用 `=` 直接写出函数要返回的表达式，和在函数体里用 `return` 返回结果的写法等价。

```kotlin
fun lengthOrNull(text: String?): Int? = text?.length
fun lengthOrZero(text: String?): Int = text?.length ?: 0
fun requiredLength(text: String?): Int = text!!.length

fun main() {
    println(lengthOrNull(null))    // null
    println(lengthOrZero(null))    // 0
    println(requiredLength("0"))   // 1
}
```

先预测传入 `""`、`"0"`、`null` 时三个函数分别会发生什么。安装 Kotlin 命令行编译器和 JDK 后，可以在文件所在目录运行下面三条命令。第三条使用 JDK 自带的 `javap` 查看编译结果。

```sh
kotlinc Lengths.kt -include-runtime -d lengths.jar
java -jar lengths.jar
javap -classpath lengths.jar -c -s LengthsKt
```

| 函数 | `""` | `"0"` | `null` | JVM 返回类型 |
| --- | --- | --- | --- | --- |
| `lengthOrNull` | 0 | 1 | `null` | `java.lang.Integer` |
| `lengthOrZero` | 0 | 1 | 0 | `int` |
| `requiredLength` | 0 | 1 | 抛出异常 | `int` |

JVM 的基本类型 `int` 直接保存整数，没有留给 `null` 的取值。`java.lang.Integer` 是包装整数的对象类型。一个引用可以指向这样的对象，也可以是 `null`。所以第一行能把「长度为 0」和「没有长度」区分开。

### 7.2 沿着两条分支读字节码

下方保留了 `lengthOrNull` 的指令和偏移量，省略了常量池编号，方法名写成简写。

```text
 0: aload_0
 1: dup
 2: ifnull        14
 5: invokevirtual String.length
 8: invokestatic  Integer.valueOf
11: goto          16
14: pop
15: aconst_null
16: areturn
```

可以把指令临时存放操作数的地方想成一摞卡片，最新放上去的卡片最先被取走。这就是 JVM 的**操作数栈**。

- `aload_0` 放入参数，`dup` 再复制一份引用。`ifnull` 取走一份做检查，栈上还留着另一份。
- 传入 `""` 时，程序从第 5 个字节的位置继续执行。`String.length` 算出整数 0，`Integer.valueOf` 取得表示 0 的包装对象，这一步叫作**装箱**。随后 `goto` 跳到偏移 16，`areturn` 返回引用。
- 传入 `null` 时，程序跳到偏移 14。`pop` 移除留下的那份引用，`aconst_null` 放入空引用，再由 `areturn` 返回。整个过程没有调用 `String.length`。

再看 `lengthOrZero`。它也有空值分支，但两条路都能直接交出整数。

```text
 0: aload_0
 1: dup
 2: ifnull        11
 5: invokevirtual String.length
 8: goto          13
11: pop
12: iconst_0
13: ireturn
```

`iconst_0` 放入整数 0，`ireturn` 返回整数。源码里的 `text?.length` 单独看是 `Int?`，但在这个完整表达式里，编译器可以直接让两条分支返回 `int`，没有调用 `Integer.valueOf`。

第三个函数 `requiredLength` 在调用 `String.length` 之前执行 `Intrinsics.checkNotNull`。一旦检查失败就抛出异常，不会走到返回整数的指令。

这里能区分两件事。**表达式的类型决定源码里可以怎样使用结果，编译器还会结合整个表达式选择具体表示。** 这组指令来自 Kotlin/JVM 2.2.20。装箱方法可能复用已有对象，仅凭它不能统计实际分配次数。Android 还会把字节码转换成 DEX，这段输出也不能用来推断手机上的执行耗时。

### 7.3 没写两个感叹号，也可能遇到空指针异常吗？

前面几个函数的参数都明确写了 `String?`。如果字符串来自一个没有标明可空性的 Java 方法，Kotlin 编译器掌握的信息就少了。

把下面两个文件放在同一目录。`Legacy.java` 模拟一个没有标注返回值能否为空的旧接口。每次调用它都返回 `null`。

```java
public class Legacy {
    public static String read() {
        return null;
    }
}
```

在 `Boundary.kt` 中，只改变接收这个结果的变量类型。

```kotlin
fun main() {
    val safe: String? = Legacy.read()
    println(safe?.length)
    val strict: String = Legacy.read()
    println(strict.length)
}
```

在 macOS 或 Linux 上执行以下命令。Windows 上运行最后一条时，把 `boundary.jar:.` 换成 `"boundary.jar;."`。

```sh
javac Legacy.java
kotlinc -classpath . Boundary.kt -include-runtime -d boundary.jar
java -classpath boundary.jar:. BoundaryKt
```

两次赋值都能通过编译。运行时先打印 `null`，随后在给 `strict` 赋值的那一行抛出 `NullPointerException`。最后的 `println(strict.length)` 根本没有执行。

这类没有确定可空性信息的 Java 类型叫作[平台类型](https://kotlinlang.org/docs/java-interop.html#null-safety-and-platform-types)。开发工具可能把这里的返回类型显示成 `String!`。这个感叹号是工具的显示约定，无法在 Kotlin 源码里用 `String!` 声明变量。

用 `javap -classpath boundary.jar -c BoundaryKt` 检查第二次调用，可以看到 `Legacy.read` 后面的 `Intrinsics.checkNotNullExpressionValue`。选择用 `String` 接收时，编译器在这里插入了运行时检查。如果这个接口允许缺失，显式用 `String?` 接收，就能在自己的代码里决定如何处理。Java 接口如果带有编译器识别的可空性注解，Kotlin 还可以直接据此检查调用。

## 8. Android 页面怎样接收提醒时间？

### 8.1 没传参数和传错类型

Android 页面之间可以用 `Intent` 传递数据。每条附加数据有一个名字和一个值。这里约定名字为 `"minutes"`，值为用户填写的**字符串**。接收页要显示提醒说明，发送页如果传错了类型，还要能发现这个问题。

最简单的接收方式是把 `intent.getStringExtra("minutes")` 交给第 5 节的 `reminderText`。但 [`getStringExtra`](https://developer.android.com/reference/android/content/Intent#getStringExtra(java.lang.String)) 在找不到对应字符串时会返回 `null`。传来的整数 0 与字符串 `"0"` 在这里有不同的结果。

| 发送端操作 | `hasExtra("minutes")` | `getStringExtra("minutes")` | 期望显示 |
| --- | --- | --- | --- |
| 没有放入该参数 | `false` | `null` | 未收到提醒时间 |
| `putExtra("minutes", 0)` | `true` | `null` | 提醒时间参数需要字符串 |
| `putExtra("minutes", "")` | `true` | `""` | 请输入分钟数 |
| `putExtra("minutes", "0")` | `true` | `"0"` | 立即提醒 |

前两行单看第三列无法区分。补上 [`hasExtra`](https://developer.android.com/reference/android/content/Intent#hasExtra(java.lang.String))，就可以分别回答「有没有这个名字」和「能否读到字符串」。有这个名字但没有读到字符串时，也可能是显式传入了空值。仅凭这两项信息，不能断言对方一定传了整数。

### 8.2 先在普通 Kotlin 程序里验证提示

新建 `Reminder.kt`。下面是完整程序，包含第 5 节的输入检查。`pageText` 的两个参数分别对应表格中的第二列和第三列。先用表里的值模拟页面传参，运行时不需要 Android 设备。

```kotlin
fun reminderText(raw: String?): String {
    val text = raw?.trim() ?: return "未收到提醒时间"
    if (text.isEmpty()) return "请输入分钟数"

    val minutes = text.toIntOrNull() ?: return "请输入有效的整数"
    if (minutes < 0) return "分钟数不能为负数"
    if (minutes == 0) return "立即提醒"
    return "$minutes 分钟后提醒"
}

fun pageText(hasKey: Boolean, raw: String?): String {
    if (!hasKey) return reminderText(null)
    val text = raw ?: return "提醒时间参数需要字符串"
    return reminderText(text)
}

fun main() {
    check(pageText(false, null) == "未收到提醒时间")
    check(pageText(true, null) == "提醒时间参数需要字符串")
    check(pageText(true, "") == "请输入分钟数")
    check(pageText(true, "0") == "立即提醒")
    check(pageText(true, "abc") == "请输入有效的整数")
    check(pageText(true, " 5 ") == "5 分钟后提醒")
    println("6 组页面提示检查全部通过")
}
```

`Boolean` 只有 `true` 和 `false` 两个值。`!` 放在条件前面表示取反，所以 `!hasKey` 表示没有这个参数。和写在值后面的 `!!` 相比，二者的位置、作用都不同。

如果产品允许把「没有这个参数」和「没有读到字符串」合并成一种情况，可以去掉 `pageText`，直接使用 `reminderText`。多读一次 `hasExtra` 的理由，就是页面需要给出两种不同的反馈。

### 8.3 接到 Android 的 TextView

把 `Reminder.kt` 中的 `reminderText` 和 `pageText` 放进 Android 工程。把 `main` 换成下面的函数，在界面线程调用 `showReminder`，传入当前页面收到的 `Intent` 和一个用来显示文字的 `TextView`。

```kotlin
fun showReminder(intent: android.content.Intent, output: android.widget.TextView) {
    val key = "minutes"
    val hasKey = intent.hasExtra(key)
    val raw: String? = intent.getStringExtra(key)
    output.text = pageText(hasKey, raw)
}
```

这里显式写出 `String?`，记录了获取参数可能失败。`pageText` 接受可空输入，返回类型却是 `String`，每条路径都会交给界面一段可以直接显示的文字。

## 9. 知识回顾与自测

读一段处理空值的代码，可以依次问三个问题。

1. **哪一步可能得到 `null`？** 输入可能缺失，调用的函数也可能用 `null` 表示失败。
2. **用到它时，编译器知道什么？** 看空值分支能否走到这里，再看使用的值是不是刚才检查过的那一个。
3. **后面还需要分清哪些情况？** 只有缺失和默认值含义相同时，才适合把它们合并。例如计数器可以把缺失显示成 0，提醒页面却要保留「立即提醒」这个选择。

### 9.1 打印出来都是 null，长度相同吗？

`toString()` 用来取得一个值的文字表示。先预测下面四行输出。

```kotlin
fun show(text: String?) {
    val a = text.toString()
    val b = text?.toString()
    println(a)
    println(b)
    println(a.length)
    println(b?.length)
}

fun main() {
    show(null)
}
```

<details>
<summary>核对两个表达式的类型和输出</summary>

依次输出 `null`、`null`、`4`、`null`。

标准库提供了能接收空值的 [`Any?.toString()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/to-string.html)。第一次调用得到四个字母组成的字符串 `"null"`，所以 `a` 的类型是 `String`。第二次使用了安全调用，接收者为空时跳过调用，`b` 的类型是 `String?`，值是 `null`。

因此，把 `intent.getStringExtra(key)` 改成 `intent.getStringExtra(key).toString()` 会改变页面行为。缺失的参数会变成文字 `"null"`，在解析时被当成格式错误。

</details>

### 9.2 字符串 "5" 能安全转换成 Int 吗？

`Any?` 可以接收不同类型的值，也可以接收 `null`。`as? Int` 用来尝试把一个值当作 `Int` 使用。比较下面两个结果。

```kotlin
val value: Any? = "5"
println(value as? Int)
println((value as? String)?.toIntOrNull())
```

<details>
<summary>核对类型检查和数字解析</summary>

第一行输出 `null`，第二行输出 `5`。`as? Int` 检查手上的值能否当作整数使用，失败时返回 `null`。字符串 `"5"` 虽然看起来像数字，实际类型仍然是 `String`。

第二行先通过 `as? String` 取得字符串，再由 `toIntOrNull()` 读取其中的数字。把初始值换成不带引号的整数 `5`，两行输出就反了。可以在 [Kotlin 类型检查与转换](https://kotlinlang.org/docs/typecasts.html#as-and-as-cast-operators) 中查到安全类型转换的规则。

</details>

### 9.3 只有没传参数时，才默认等 5 分钟

修改第 8.2 节的程序。现在没有 `minutes` 参数时默认等待 5 分钟。传了参数但读不到字符串、传入空串、输入非法数字时，仍要显示原来的提示。输入 `"0"` 必须立即提醒。

应当在哪一行设置默认值？先试着只改 `pageText` 中的一行，再替换 `main` 里的第一条检查。

<details>
<summary>核对改动位置和测试结果</summary>

把 `if (!hasKey) return reminderText(null)` 改成 `if (!hasKey) return reminderText("5")`。此时仍然能确定缺少的是参数本身。再把第一条检查改成 `check(pageText(false, null) == "5 分钟后提醒")`。其余五条不动，六组检查应全部通过。

如果先写 `val text = raw ?: "5"`，再直接交给 `reminderText`，第二条检查就会失败。`pageText(true, null)` 也会显示「5 分钟后提醒」。这说明默认值必须放在还能看见 `hasKey` 的那条分支里。

</details>

[返回 Android 技术地图](/android/#language)

### 参考与复现

- [Kotlin 空安全](https://kotlinlang.org/docs/null-safety.html)、[智能转换与稳定性](https://kotlinlang.org/spec/type-inference.html#smart-cast-sink-stability)、[Elvis 表达式的类型与求值顺序](https://kotlinlang.org/spec/expressions.html#elvis-operator-expressions)、[提前返回与 Nothing](https://kotlinlang.org/docs/returns.html)。
- [字符串转整数](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/to-int.html)、[整数解析失败返回空值](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/to-int-or-null.html)、[JVM 指令集](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-6.html#jvms-6.5.ifnull)。
- 示例于 2026-12-15 使用 Kotlin/JVM 2.2.20、JDK 21.0.11 验证。Android 接口示例使用 Android SDK 36 编译。页面提示用模拟参数在 JVM 上验证，未在 Android 设备上运行。
