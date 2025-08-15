# Higher-Order Functions in Kotlin

Kotlin 作为一门现代的多平台编程语言，完美融合了面向对象和函数式编程范式。它提供了强大的高阶函数支持，同时保持了与 Java 的互操作性和优秀的性能。

## 基本高阶函数示例

让我们从简单的函数开始：

```kotlin
// 基本函数定义
fun double(x: Int): Int = 2 * x

fun square(x: Int): Int = x * x

// 使用函数表达式
val doubleExpr = { x: Int -> 2 * x }
val squareExpr = { x: Int -> x * x }
```

创建高阶函数 `twice`：

```kotlin
// 高阶函数：将函数应用两次
fun <T> twice(f: (T) -> T, x: T): T = f(f(x))

// 使用 twice 创建新函数
fun quad(x: Int): Int = twice(::double, x)
fun fourth(x: Int): Int = twice(::square, x)

// 或者使用 lambda 表达式
val quadLambda = { x: Int -> twice({ it * 2 }, x) }
val fourthLambda = { x: Int -> twice({ it * it }, x) }

fun main() {
    println("quad(3) = ${quad(3)}")        // 输出: 12
    println("fourth(2) = ${fourth(2)}")    // 输出: 16
    
    // 使用 lambda 版本
    println("quadLambda(3) = ${quadLambda(3)}")      // 输出: 12
    println("fourthLambda(2) = ${fourthLambda(2)}")  // 输出: 16
}
```

## Kotlin 中的函数类型

Kotlin 提供了多种方式来表示和使用函数：

### 1. 函数引用
```kotlin
// 函数引用
fun addOne(x: Int): Int = x + 1

fun testFunctionReference() {
    val function: (Int) -> Int = ::addOne
    val result = function(5)
    println("Function reference result: $result") // 输出: 6
}
```

### 2. Lambda 表达式
```kotlin
// Lambda 表达式的不同写法
val add = { x: Int, y: Int -> x + y }
val multiply: (Int, Int) -> Int = { x, y -> x * y }

// 单参数 lambda 可以使用 it
val increment: (Int) -> Int = { it + 1 }
val isEven: (Int) -> Boolean = { it % 2 == 0 }

fun testLambdas() {
    println("add(3, 4) = ${add(3, 4)}")           // 输出: 7
    println("multiply(3, 4) = ${multiply(3, 4)}") // 输出: 12
    println("increment(5) = ${increment(5)}")     // 输出: 6
    println("isEven(4) = ${isEven(4)}")          // 输出: true
}
```

### 3. 匿名函数
```kotlin
// 匿名函数
val subtract = fun(x: Int, y: Int): Int = x - y
val divide = fun(x: Int, y: Int): Int {
    require(y != 0) { "Division by zero" }
    return x / y
}

fun testAnonymousFunctions() {
    println("subtract(10, 3) = ${subtract(10, 3)}") // 输出: 7
    println("divide(10, 2) = ${divide(10, 2)}")     // 输出: 5
}
```

## 抽象原则的应用

### Apply 函数
```kotlin
// 函数应用
fun <T, R> apply(f: (T) -> R, x: T): R = f(x)

// 扩展函数版本
fun <T, R> T.applyFunction(f: (T) -> R): R = f(this)

fun testApply() {
    val result1 = apply({ x: Int -> x * 2 }, 5)
    val result2 = 5.applyFunction { it * 2 }
    
    println("Apply results: $result1, $result2") // 输出: 10, 10
}
```

### Compose 函数
```kotlin
// 函数组合
infix fun <A, B, C> ((B) -> C).compose(g: (A) -> B): (A) -> C = { x -> this(g(x)) }

// 或者使用普通函数
fun <A, B, C> compose(f: (B) -> C, g: (A) -> B): (A) -> C = { x -> f(g(x)) }

fun testCompose() {
    val squareThenDouble = ::double compose ::square
    val result1 = squareThenDouble(3) // 输出: 18 (3^2 * 2)
    
    val addOneThenSquare = compose(::square, ::addOne)
    val result2 = addOneThenSquare(3) // 输出: 16 ((3+1)^2)
    
    println("Compose results: $result1, $result2")
}
```

### Both 函数
```kotlin
// 将两个函数应用到同一个参数
fun <T, U, V> both(f: (T) -> U, g: (T) -> V): (T) -> Pair<U, V> = { x -> f(x) to g(x) }

// 扩展函数版本
fun <T, U, V> T.both(f: (T) -> U, g: (T) -> V): Pair<U, V> = f(this) to g(this)

fun testBoth() {
    val doubleAndSquare = both(::double, ::square)
    val result1 = doubleAndSquare(3)
    
    val result2 = 3.both(::double, ::square)
    
    println("Both results: $result1, $result2") // 输出: (6, 9), (6, 9)
}
```

### Conditional 函数
```kotlin
// 条件函数选择
fun <T, R> cond(predicate: (T) -> Boolean, f: (T) -> R, g: (T) -> R): (T) -> R = 
    { x -> if (predicate(x)) f(x) else g(x) }

fun testCond() {
    val processNumber = cond(isEven, ::double, ::square)
    
    val results = (1..4).map(processNumber)
    println("Conditional results: $results") // 输出: [1, 4, 9, 8]
}
```

## 集合操作的高阶函数

Kotlin 的集合 API 大量使用高阶函数：

```kotlin
fun collectionExamples() {
    val numbers = listOf(1, 2, 3, 4, 5)
    
    // map - 转换每个元素
    val doubled = numbers.map { it * 2 }
    println("Doubled: $doubled") // 输出: [2, 4, 6, 8, 10]
    
    // filter - 过滤元素
    val evens = numbers.filter { it % 2 == 0 }
    println("Evens: $evens") // 输出: [2, 4]
    
    // fold - 累积操作
    val sum = numbers.fold(0) { acc, x -> acc + x }
    println("Sum: $sum") // 输出: 15
    
    // reduce - 简化操作
    val product = numbers.reduce { acc, x -> acc * x }
    println("Product: $product") // 输出: 120
    
    // 链式操作
    val result = numbers
        .filter { it % 2 == 1 }  // 过滤奇数
        .map { it * it }         // 平方
        .sum()                   // 求和
    println("Sum of squares of odds: $result") // 输出: 35
    
    // flatMap - 扁平化映射
    val words = listOf("hello", "world")
    val letters = words.flatMap { it.toList() }
    println("Letters: $letters") // 输出: [h, e, l, l, o, w, o, r, l, d]
    
    // groupBy - 分组
    val grouped = numbers.groupBy { it % 2 == 0 }
    println("Grouped: $grouped") // 输出: {false=[1, 3, 5], true=[2, 4]}
}
```

## 作用域函数

Kotlin 提供了特殊的作用域函数，它们本质上也是高阶函数：

```kotlin
fun scopeFunctionExamples() {
    // let - 对非空值执行操作
    val name: String? = "Kotlin"
    name?.let { println("Hello, $it!") } // 输出: Hello, Kotlin!
    
    // run - 在对象上下文中执行代码块
    val result = "Hello".run {
        println("Length: $length")
        uppercase()
    }
    println("Result: $result") // 输出: HELLO
    
    // with - 对对象执行多个操作
    val stringBuilder = StringBuilder()
    val message = with(stringBuilder) {
        append("Hello")
        append(" ")
        append("World")
        toString()
    }
    println("Message: $message") // 输出: Hello World
    
    // apply - 配置对象
    val person = Person().apply {
        name = "Alice"
        age = 30
    }
    
    // also - 执行额外操作
    val numbers = mutableListOf(1, 2, 3).also {
        println("Original list: $it")
    }.apply {
        add(4)
        add(5)
    }
    println("Modified list: $numbers")
}

data class Person(var name: String = "", var age: Int = 0)
```

## 函数工厂和闭包

```kotlin
// 创建乘法器工厂
fun makeMultiplier(n: Int): (Int) -> Int = { x -> x * n }

// 创建比较器工厂
fun <T : Comparable<T>> makeComparator(threshold: T): (T) -> Boolean = { it > threshold }

// 创建计数器闭包
fun makeCounter(): () -> Int {
    var count = 0
    return { ++count }
}

// 创建累加器
fun makeAccumulator(initial: Int = 0): (Int) -> Int {
    var sum = initial
    return { x -> 
        sum += x
        sum
    }
}

fun testFactories() {
    val times3 = makeMultiplier(3)
    val greaterThan5 = makeComparator(5)
    val counter = makeCounter()
    val accumulator = makeAccumulator(10)
    
    println("3 * 4 = ${times3(4)}")           // 输出: 12
    println("7 > 5: ${greaterThan5(7)}")      // 输出: true
    println("3 > 5: ${greaterThan5(3)}")      // 输出: false
    
    println("Counter: ${counter()}")           // 输出: 1
    println("Counter: ${counter()}")           // 输出: 2
    
    println("Accumulator: ${accumulator(5)}")  // 输出: 15
    println("Accumulator: ${accumulator(3)}")  // 输出: 18
}
```

## 内联函数和性能优化

Kotlin 的 `inline` 关键字可以优化高阶函数的性能：

```kotlin
// 内联高阶函数
inline fun <T> measureTime(action: () -> T): Pair<T, Long> {
    val startTime = System.nanoTime()
    val result = action()
    val endTime = System.nanoTime()
    return result to (endTime - startTime)
}

// 带有 noinline 参数的内联函数
inline fun <T, R> processWithCallback(
    value: T,
    transform: (T) -> R,
    noinline callback: (R) -> Unit
): R {
    val result = transform(value)
    callback(result)
    return result
}

// crossinline 参数 - 防止非局部返回
inline fun <T> runInContext(crossinline action: () -> T): T {
    println("Starting action...")
    val result = action()
    println("Action completed.")
    return result
}

fun performanceExamples() {
    // 测量执行时间
    val (result, time) = measureTime {
        (1..1000).map { it * it }.sum()
    }
    println("Result: $result, Time: ${time}ns")
    
    // 使用回调
    processWithCallback(
        value = 42,
        transform = { it * 2 },
        callback = { println("Transformed value: $it") }
    )
    
    // 在上下文中运行
    val contextResult = runInContext {
        "Hello from context"
    }
    println("Context result: $contextResult")
}
```

## 序列（Sequences）和惰性求值

```kotlin
fun sequenceExamples() {
    // 创建序列
    val sequence = sequenceOf(1, 2, 3, 4, 5)
    
    // 无限序列
    val infiniteSequence = generateSequence(1) { it + 1 }
    
    // 惰性操作
    val result = infiniteSequence
        .filter { it % 2 == 0 }
        .map { it * it }
        .take(5)
        .toList()
    
    println("Lazy sequence result: $result") // 输出: [4, 16, 36, 64, 100]
    
    // 斐波那契序列
    val fibonacci = generateSequence(0 to 1) { (a, b) -> b to (a + b) }
        .map { it.first }
    
    val first10Fibonacci = fibonacci.take(10).toList()
    println("Fibonacci: $first10Fibonacci") // 输出: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
    
    // 文件处理示例（惰性读取）
    fun processLargeFile(filename: String) {
        // 注意：这是示例代码，实际使用时需要处理异常
        /*
        File(filename).useLines { lines ->
            lines
                .filter { it.isNotBlank() }
                .map { it.trim().uppercase() }
                .forEach { println(it) }
        }
        */
    }
}
```

## 协程和高阶函数

Kotlin 协程与高阶函数的结合：

```kotlin
import kotlinx.coroutines.*

// 高阶函数与协程
suspend fun <T> withTimeout(timeoutMs: Long, action: suspend () -> T): T {
    return withTimeout(timeoutMs) {
        action()
    }
}

// 并行执行多个操作
suspend fun <T, R> List<T>.mapAsync(transform: suspend (T) -> R): List<R> {
    return map { async { transform(it) } }.awaitAll()
}

// 协程作用域中的高阶函数
fun CoroutineScope.launchWithErrorHandling(
    errorHandler: (Throwable) -> Unit = { it.printStackTrace() },
    action: suspend CoroutineScope.() -> Unit
): Job {
    return launch {
        try {
            action()
        } catch (e: Throwable) {
            errorHandler(e)
        }
    }
}

fun coroutineExamples() {
    runBlocking {
        // 并行映射
        val numbers = listOf(1, 2, 3, 4, 5)
        val squares = numbers.mapAsync { 
            delay(100) // 模拟异步操作
            it * it 
        }
        println("Async squares: $squares")
        
        // 带超时的操作
        try {
            val result = withTimeout(1000) {
                delay(500)
                "Operation completed"
            }
            println("Timeout result: $result")
        } catch (e: TimeoutCancellationException) {
            println("Operation timed out")
        }
        
        // 错误处理
        launchWithErrorHandling(
            errorHandler = { println("Error occurred: ${it.message}") }
        ) {
            // 一些可能抛出异常的操作
            delay(100)
            println("Coroutine operation completed")
        }.join()
    }
}
```

## 实际应用示例

### 数据处理管道
```kotlin
data class Sale(val person: String, val amount: Int)

fun dataProcessingExample() {
    val salesData = listOf(
        Sale("Alice", 1000),
        Sale("Bob", 1500),
        Sale("Alice", 800),
        Sale("Charlie", 2000),
        Sale("Bob", 1200)
    )
    
    // 使用高阶函数处理数据
    val totalByPerson = salesData
        .groupBy { it.person }
        .mapValues { (_, sales) -> sales.sumOf { it.amount } }
    
    println("Sales by person: $totalByPerson")
    
    // 找出销售冠军
    val topSeller = totalByPerson.maxByOrNull { it.value }
    println("Top seller: $topSeller")
    
    // 统计分析
    val analysis = salesData.let { sales ->
        mapOf(
            "total" to sales.sumOf { it.amount },
            "average" to sales.map { it.amount }.average(),
            "count" to sales.size,
            "topSeller" to topSeller?.key
        )
    }
    
    println("Analysis: $analysis")
}
```

### 函数式验证器
```kotlin
// 验证器类型别名
typealias Validator<T> = (T) -> ValidationResult

sealed class ValidationResult {
    object Valid : ValidationResult()
    data class Invalid(val errors: List<String>) : ValidationResult()
}

// 组合验证器
fun <T> combineValidators(vararg validators: Validator<T>): Validator<T> = { value ->
    val errors = validators.mapNotNull { validator ->
        when (val result = validator(value)) {
            is ValidationResult.Valid -> null
            is ValidationResult.Invalid -> result.errors
        }
    }.flatten()
    
    if (errors.isEmpty()) ValidationResult.Valid else ValidationResult.Invalid(errors)
}

// 具体验证器
val notEmpty: Validator<String> = { value ->
    if (value.isNotEmpty()) ValidationResult.Valid 
    else ValidationResult.Invalid(listOf("Value cannot be empty"))
}

val minLength: (Int) -> Validator<String> = { min -> { value ->
    if (value.length >= min) ValidationResult.Valid
    else ValidationResult.Invalid(listOf("Value must be at least $min characters"))
}}

val maxLength: (Int) -> Validator<String> = { max -> { value ->
    if (value.length <= max) ValidationResult.Valid
    else ValidationResult.Invalid(listOf("Value must be at most $max characters"))
}}

fun validationExample() {
    val usernameValidator = combineValidators(
        notEmpty,
        minLength(3),
        maxLength(20)
    )
    
    val testCases = listOf("", "ab", "validusername", "thisusernameistoolongtobevalid")
    
    testCases.forEach { username ->
        val result = usernameValidator(username)
        println("Username '$username': $result")
    }
}
```

### DSL 构建器
```kotlin
// HTML DSL 示例
class HtmlElement(val tag: String) {
    private val children = mutableListOf<HtmlElement>()
    private val attributes = mutableMapOf<String, String>()
    var text: String = ""
    
    fun attribute(name: String, value: String) {
        attributes[name] = value
    }
    
    fun child(element: HtmlElement) {
        children.add(element)
    }
    
    override fun toString(): String {
        val attrs = if (attributes.isEmpty()) "" else " " + 
            attributes.entries.joinToString(" ") { "${it.key}=\"${it.value}\"" }
        val content = if (text.isNotEmpty()) text else children.joinToString("")
        return "<$tag$attrs>$content</$tag>"
    }
}

// DSL 构建函数
fun html(init: HtmlElement.() -> Unit): HtmlElement = HtmlElement("html").apply(init)
fun HtmlElement.head(init: HtmlElement.() -> Unit) = child(HtmlElement("head").apply(init))
fun HtmlElement.body(init: HtmlElement.() -> Unit) = child(HtmlElement("body").apply(init))
fun HtmlElement.title(init: HtmlElement.() -> Unit) = child(HtmlElement("title").apply(init))
fun HtmlElement.h1(init: HtmlElement.() -> Unit) = child(HtmlElement("h1").apply(init))
fun HtmlElement.p(init: HtmlElement.() -> Unit) = child(HtmlElement("p").apply(init))

fun dslExample() {
    val webpage = html {
        head {
            title { text = "My Page" }
        }
        body {
            h1 { 
                text = "Welcome"
                attribute("class", "header")
            }
            p { text = "This is a paragraph." }
        }
    }
    
    println(webpage)
}
```

## 总结

Kotlin 中的高阶函数具有以下特点：

1. **简洁的语法**：Lambda 表达式和函数引用使得代码更加简洁
2. **类型安全**：强类型系统确保函数组合的正确性
3. **性能优化**：内联函数消除了高阶函数的运行时开销
4. **丰富的标准库**：集合 API 提供了大量实用的高阶函数
5. **作用域函数**：let、run、with、apply、also 等提供了灵活的对象操作方式
6. **协程集成**：与协程完美结合，支持异步编程
7. **Java 互操作**：可以与 Java 代码无缝集成
8. **DSL 支持**：高阶函数是构建 DSL 的重要工具

这些特性使得 Kotlin 成为现代应用开发的理想选择，既保持了 Java 的稳定性和性能，又提供了函数式编程的表达力和简洁性。

```kotlin
fun main() {
    testApply()
    testCompose()
    testBoth()
    testCond()
    collectionExamples()
    scopeFunctionExamples()
    testFactories()
    performanceExamples()
    sequenceExamples()
    // coroutineExamples() // 需要协程依赖
    dataProcessingExample()
    validationExample()
    dslExample()
}
```
