# Higher-Order Functions in Haskell

在 Haskell 中，高阶函数是语言的核心特性。Haskell 作为一门纯函数式语言，天然支持将函数作为一等公民。

## 基本高阶函数示例

让我们从简单的函数开始：

```haskell
-- 基本函数
double :: Int -> Int
double x = 2 * x

square :: Int -> Int
square x = x * x
```

现在我们可以创建一个高阶函数 `twice`，它接受一个函数并将其应用两次：

```haskell
-- 高阶函数：将函数应用两次
twice :: (a -> a) -> a -> a
twice f x = f (f x)
```

使用 `twice` 函数：

```haskell
-- 使用 twice 创建新函数
quad :: Int -> Int
quad = twice double

fourth :: Int -> Int
fourth = twice square

-- 测试
main = do
    print (quad 3)    -- 输出: 12 (3 * 2 * 2)
    print (fourth 2)  -- 输出: 16 (2^4)
```

## 抽象原则的应用

在 Haskell 中，抽象原则通过类型系统得到了很好的体现。我们可以轻松地创建通用的高阶函数：

### Apply 函数
```haskell
-- 函数应用
apply :: (a -> b) -> a -> b
apply f x = f x

-- 也可以写成
apply' = ($)  -- Haskell 内置的函数应用操作符
```

### Compose 函数
```haskell
-- 函数组合
compose :: (b -> c) -> (a -> b) -> a -> c
compose f g x = f (g x)

-- Haskell 内置的组合操作符
compose' = (.)

-- 使用示例
squareThenDouble :: Int -> Int
squareThenDouble = double . square
-- 或者
squareThenDouble' = compose double square
```

### Both 函数
```haskell
-- 将两个函数应用到同一个参数
both :: (a -> b) -> (a -> c) -> a -> (b, c)
both f g x = (f x, g x)

-- 使用示例
doubleAndSquare :: Int -> (Int, Int)
doubleAndSquare = both double square

-- 测试
testBoth = doubleAndSquare 3  -- 结果: (6, 9)
```

### Conditional 函数
```haskell
-- 条件函数选择
cond :: (a -> Bool) -> (a -> b) -> (a -> b) -> a -> b
cond p f g x = if p x then f x else g x

-- 使用示例
isEven :: Int -> Bool
isEven x = x `mod` 2 == 0

processNumber :: Int -> Int
processNumber = cond isEven double square

-- 测试
testCond = map processNumber [1,2,3,4]  -- 结果: [1,4,9,8]
```

## Haskell 特有的高阶函数特性

### 柯里化（Currying）
Haskell 中所有函数都是自动柯里化的：

```haskell
-- 这个函数看起来接受两个参数
add :: Int -> Int -> Int
add x y = x + y

-- 但实际上它是一个接受一个参数并返回函数的函数
add' :: Int -> (Int -> Int)
add' x = \y -> x + y

-- 部分应用
addFive :: Int -> Int
addFive = add 5

-- 测试
testCurry = addFive 3  -- 结果: 8
```

### 高阶函数与惰性求值
```haskell
-- 无限列表与高阶函数
infiniteDoubles :: [Int]
infiniteDoubles = map double [1..]

-- 取前10个元素
firstTenDoubles :: [Int]
firstTenDoubles = take 10 infiniteDoubles

-- 条件过滤无限列表
evenDoubles :: [Int]
evenDoubles = filter even infiniteDoubles
```

### 函数作为数据
```haskell
-- 函数列表
operations :: [Int -> Int]
operations = [double, square, (+1), (*3)]

-- 应用所有操作到一个数
applyAll :: Int -> [Int]
applyAll x = map ($ x) operations

-- 测试
testApplyAll = applyAll 3  -- 结果: [6,9,4,9]
```

## 类型类与高阶函数

Haskell 的类型类系统为高阶函数提供了强大的抽象能力：

```haskell
-- 使用 Functor 类型类
-- fmap 是一个高阶函数，适用于任何 Functor
doubleList :: [Int] -> [Int]
doubleList = fmap double

doubleMaybe :: Maybe Int -> Maybe Int
doubleMaybe = fmap double

-- 使用 Foldable 类型类
sumList :: [Int] -> Int
sumList = foldr (+) 0

-- 使用 Applicative 进行函数应用
-- 将函数应用到包装在上下文中的值
applyInContext :: Maybe (Int -> Int) -> Maybe Int -> Maybe Int
applyInContext = (<*>)

-- 示例
testApplicative = Just double <*> Just 5  -- 结果: Just 10
```

## 实际应用示例

### 管道操作
```haskell
-- 定义管道操作符（类似于 F# 的 |>）
(|>) :: a -> (a -> b) -> b
x |> f = f x

-- 使用管道进行数据处理
processData :: [Int] -> Int
processData xs = xs
    |> filter (> 0)
    |> map square
    |> sum

-- 测试
testPipeline = processData [-2, -1, 0, 1, 2, 3]  -- 结果: 14
```

### 函数工厂
```haskell
-- 创建特定功能的函数
makeMultiplier :: Int -> (Int -> Int)
makeMultiplier n = \x -> n * x

-- 创建比较函数
makeComparator :: Ord a => a -> (a -> Bool)
makeComparator threshold = \x -> x > threshold

-- 使用示例
times3 = makeMultiplier 3
greaterThan5 = makeComparator 5

testFactory = do
    print (times3 4)           -- 输出: 12
    print (greaterThan5 7)     -- 输出: True
    print (greaterThan5 3)     -- 输出: False
```

## 总结

Haskell 中的高阶函数具有以下特点：

1. **自然的语法支持**：函数是一等公民，可以像其他值一样传递和操作
2. **强大的类型系统**：类型推断和类型类提供了安全的抽象
3. **惰性求值**：允许处理无限数据结构
4. **组合性**：函数可以轻松组合成更复杂的操作
5. **纯函数式**：没有副作用，便于推理和测试

这些特性使得 Haskell 成为学习和使用高阶函数的理想语言。
