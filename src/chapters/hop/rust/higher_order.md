# Higher-Order Functions in Rust

Rust 作为一门系统编程语言，同时支持函数式编程范式。虽然 Rust 不是纯函数式语言，但它提供了强大的高阶函数支持，结合了性能和安全性。

## 基本高阶函数示例

让我们从简单的函数开始：

```rust
// 基本函数
fn double(x: i32) -> i32 {
    2 * x
}

fn square(x: i32) -> i32 {
    x * x
}
```

创建高阶函数 `twice`：

```rust
// 高阶函数：将函数应用两次
fn twice<T>(f: fn(T) -> T, x: T) -> T {
    f(f(x))
}

// 或者使用泛型闭包参数
fn twice_closure<T, F>(f: F, x: T) -> T 
where
    F: Fn(T) -> T,
{
    f(f(x))
}

// 使用示例
fn main() {
    let quad_result = twice(double, 3);
    let fourth_result = twice(square, 2);
    
    println!("quad(3) = {}", quad_result);    // 输出: 12
    println!("fourth(2) = {}", fourth_result); // 输出: 16
    
    // 使用闭包版本
    let quad_closure = twice_closure(|x| double(x), 3);
    println!("quad_closure(3) = {}", quad_closure); // 输出: 12
}
```

## Rust 中的函数类型

Rust 有三种主要的函数类型：

### 1. 函数指针 (fn)
```rust
// 函数指针类型
fn apply_fn(f: fn(i32) -> i32, x: i32) -> i32 {
    f(x)
}

// 使用
fn add_one(x: i32) -> i32 { x + 1 }

fn test_fn_pointer() {
    let result = apply_fn(add_one, 5);
    println!("Result: {}", result); // 输出: 6
}
```

### 2. 闭包 (Fn, FnMut, FnOnce)
```rust
// Fn trait - 可以多次调用，不改变环境
fn apply_fn_trait<F>(f: F, x: i32) -> i32 
where
    F: Fn(i32) -> i32,
{
    f(x)
}

// FnMut trait - 可以多次调用，可以改变环境
fn apply_fn_mut<F>(mut f: F, x: i32) -> i32 
where
    F: FnMut(i32) -> i32,
{
    f(x)
}

// FnOnce trait - 只能调用一次
fn apply_fn_once<F>(f: F, x: i32) -> i32 
where
    F: FnOnce(i32) -> i32,
{
    f(x)
}

fn test_closures() {
    let multiplier = 3;
    
    // 捕获环境的闭包
    let multiply_by_three = |x| x * multiplier;
    
    let result = apply_fn_trait(multiply_by_three, 5);
    println!("Result: {}", result); // 输出: 15
    
    // 可变闭包
    let mut counter = 0;
    let mut increment = |x| {
        counter += 1;
        x + counter
    };
    
    let result1 = apply_fn_mut(&mut increment, 10);
    let result2 = apply_fn_mut(&mut increment, 10);
    println!("Results: {}, {}", result1, result2); // 输出: 11, 12
}
```

## 抽象原则的应用

### Apply 函数
```rust
fn apply<T, U, F>(f: F, x: T) -> U 
where
    F: Fn(T) -> U,
{
    f(x)
}

// 使用示例
fn test_apply() {
    let result = apply(|x: i32| x * 2, 5);
    println!("Apply result: {}", result); // 输出: 10
}
```

### Compose 函数
```rust
// 函数组合
fn compose<A, B, C, F, G>(f: F, g: G) -> impl Fn(A) -> C 
where
    F: Fn(B) -> C,
    G: Fn(A) -> B,
{
    move |x| f(g(x))
}

fn test_compose() {
    let square_then_double = compose(double, square);
    let result = square_then_double(3);
    println!("Compose result: {}", result); // 输出: 18 (3^2 * 2)
}
```

### Both 函数
```rust
fn both<T, U, V, F, G>(f: F, g: G) -> impl Fn(T) -> (U, V)
where
    F: Fn(T) -> U,
    G: Fn(T) -> V,
    T: Clone,
{
    move |x| (f(x.clone()), g(x))
}

fn test_both() {
    let double_and_square = both(double, square);
    let result = double_and_square(3);
    println!("Both result: {:?}", result); // 输出: (6, 9)
}
```

### Conditional 函数
```rust
fn cond<T, U, P, F, G>(predicate: P, f: F, g: G) -> impl Fn(T) -> U
where
    P: Fn(&T) -> bool,
    F: Fn(T) -> U,
    G: Fn(T) -> U,
    T: Clone,
{
    move |x| {
        if predicate(&x) {
            f(x)
        } else {
            g(x)
        }
    }
}

fn test_cond() {
    let is_even = |x: &i32| x % 2 == 0;
    let process_number = cond(is_even, double, square);
    
    let results: Vec<i32> = (1..=4).map(process_number).collect();
    println!("Conditional results: {:?}", results); // 输出: [1, 4, 9, 8]
}
```

## 迭代器和高阶函数

Rust 的迭代器系统大量使用高阶函数：

```rust
fn iterator_examples() {
    let numbers = vec![1, 2, 3, 4, 5];
    
    // map - 转换每个元素
    let doubled: Vec<i32> = numbers.iter().map(|x| x * 2).collect();
    println!("Doubled: {:?}", doubled);
    
    // filter - 过滤元素
    let evens: Vec<i32> = numbers.iter().filter(|&x| x % 2 == 0).cloned().collect();
    println!("Evens: {:?}", evens);
    
    // fold - 累积操作
    let sum = numbers.iter().fold(0, |acc, x| acc + x);
    println!("Sum: {}", sum);
    
    // 链式操作
    let result: i32 = numbers
        .iter()
        .filter(|&x| x % 2 == 1)  // 过滤奇数
        .map(|x| x * x)           // 平方
        .sum();                   // 求和
    println!("Sum of squares of odds: {}", result); // 输出: 35 (1+9+25)
}
```

## 函数工厂和闭包

```rust
// 创建乘法器工厂
fn make_multiplier(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x * n
}

// 创建比较器工厂
fn make_comparator<T: PartialOrd + Clone>(threshold: T) -> impl Fn(&T) -> bool {
    move |x| x > &threshold
}

fn test_factories() {
    let times_3 = make_multiplier(3);
    let greater_than_5 = make_comparator(5);
    
    println!("3 * 4 = {}", times_3(4));           // 输出: 12
    println!("7 > 5: {}", greater_than_5(&7));    // 输出: true
    println!("3 > 5: {}", greater_than_5(&3));    // 输出: false
}
```

## 错误处理与高阶函数

Rust 的 `Option` 和 `Result` 类型与高阶函数结合得很好：

```rust
fn option_examples() {
    let numbers = vec![Some(1), None, Some(3), Some(4)];
    
    // 使用 map 处理 Option
    let doubled: Vec<Option<i32>> = numbers
        .iter()
        .map(|opt| opt.map(|x| x * 2))
        .collect();
    println!("Doubled options: {:?}", doubled);
    
    // 过滤并展开 Some 值
    let valid_numbers: Vec<i32> = numbers
        .iter()
        .filter_map(|&opt| opt)
        .collect();
    println!("Valid numbers: {:?}", valid_numbers);
    
    // 使用 fold 处理 Option
    let sum = numbers
        .iter()
        .fold(Some(0), |acc, &opt| {
            match (acc, opt) {
                (Some(a), Some(b)) => Some(a + b),
                _ => None,
            }
        });
    println!("Sum with None handling: {:?}", sum);
}

fn result_examples() -> Result<(), Box<dyn std::error::Error>> {
    let parse_results: Vec<Result<i32, _>> = vec!["1", "2", "not_a_number", "4"]
        .iter()
        .map(|s| s.parse::<i32>())
        .collect();
    
    // 收集所有成功的解析结果
    let successful: Vec<i32> = parse_results
        .iter()
        .filter_map(|r| r.as_ref().ok())
        .cloned()
        .collect();
    
    println!("Successfully parsed: {:?}", successful);
    
    // 使用 and_then 进行链式操作
    let result = "42"
        .parse::<i32>()
        .and_then(|x| Ok(x * 2))
        .and_then(|x| Ok(x + 1));
    
    println!("Chained result: {:?}", result);
    
    Ok(())
}
```

## 性能考虑

Rust 的零成本抽象意味着高阶函数通常会被优化为高效的代码：

```rust
// 这个高阶函数...
fn process_data(data: &[i32]) -> i32 {
    data.iter()
        .filter(|&&x| x > 0)
        .map(|&x| x * x)
        .sum()
}

// ...通常会被编译器优化为类似这样的代码：
fn process_data_optimized(data: &[i32]) -> i32 {
    let mut sum = 0;
    for &x in data {
        if x > 0 {
            sum += x * x;
        }
    }
    sum
}

fn benchmark_example() {
    let data: Vec<i32> = (1..1000).collect();
    
    // 两种实现的性能通常相同
    let result1 = process_data(&data);
    let result2 = process_data_optimized(&data);
    
    assert_eq!(result1, result2);
    println!("Both implementations produce: {}", result1);
}
```

## 实际应用示例

```rust
use std::collections::HashMap;

// 数据处理管道
fn data_pipeline() {
    let sales_data = vec![
        ("Alice", 1000),
        ("Bob", 1500),
        ("Alice", 800),
        ("Charlie", 2000),
        ("Bob", 1200),
    ];
    
    // 使用高阶函数处理数据
    let total_by_person: HashMap<&str, i32> = sales_data
        .iter()
        .fold(HashMap::new(), |mut acc, &(name, amount)| {
            *acc.entry(name).or_insert(0) += amount;
            acc
        });
    
    println!("Sales by person: {:?}", total_by_person);
    
    // 找出销售额最高的人
    let top_seller = total_by_person
        .iter()
        .max_by_key(|&(_, amount)| amount)
        .map(|(&name, &amount)| (name, amount));
    
    println!("Top seller: {:?}", top_seller);
}

fn main() {
    test_apply();
    test_compose();
    test_both();
    test_cond();
    iterator_examples();
    test_factories();
    option_examples();
    result_examples().unwrap();
    benchmark_example();
    data_pipeline();
}
```

## 总结

Rust 中的高阶函数具有以下特点：

1. **零成本抽象**：编译器优化使得高阶函数不会带来运行时开销
2. **类型安全**：强类型系统确保函数组合的正确性
3. **所有权系统**：通过借用检查器确保内存安全
4. **灵活的闭包**：支持捕获环境变量的闭包
5. **迭代器集成**：与 Rust 的迭代器系统完美结合
6. **错误处理**：与 `Option` 和 `Result` 类型良好集成

这些特性使得 Rust 能够在保持系统级性能的同时，提供函数式编程的表达力和安全性。
