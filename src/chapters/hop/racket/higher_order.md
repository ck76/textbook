# Higher-Order Functions in Racket

Racket 是 Scheme 的一个现代方言，专为教学和研究设计。作为一门 Lisp 系语言，Racket 天然支持高阶函数，并提供了丰富的函数式编程特性。

## 基本高阶函数示例

让我们从简单的函数开始：

```racket
#lang racket

; 基本函数
(define (double x)
  (* 2 x))

(define (square x)
  (* x x))
```

创建高阶函数 `twice`：

```racket
; 高阶函数：将函数应用两次
(define (twice f x)
  (f (f x)))

; 使用 twice 创建新函数
(define (quad x)
  (twice double x))

(define (fourth x)
  (twice square x))

; 测试
(quad 3)    ; 输出: 12
(fourth 2)  ; 输出: 16

; 也可以直接使用 lambda 表达式
((twice (lambda (x) (* x 3))) 2)  ; 输出: 18 (2*3*3)
```

## Lambda 表达式和闭包

Racket 中的 lambda 表达式非常灵活：

```racket
; 基本 lambda 表达式
(define add-one (lambda (x) (+ x 1)))

; 多参数 lambda
(define add (lambda (x y) (+ x y)))

; 闭包 - 捕获外部变量
(define (make-adder n)
  (lambda (x) (+ x n)))

(define add-5 (make-adder 5))
(add-5 10)  ; 输出: 15

; 高阶函数返回函数
(define (make-multiplier n)
  (lambda (x) (* x n)))

(define times-3 (make-multiplier 3))
(times-3 7)  ; 输出: 21
```

## 抽象原则的应用

### Apply 函数
```racket
; 函数应用
(define (apply-func f x)
  (f x))

; Racket 内置的 apply 函数更强大
(apply + '(1 2 3 4))  ; 输出: 10
(apply max '(3 1 4 1 5))  ; 输出: 5

; 自定义应用函数
(define (my-apply f args)
  (cond
    [(null? args) (f)]
    [(null? (cdr args)) (f (car args))]
    [else (apply f args)]))
```

### Compose 函数
```racket
; 函数组合
(define (compose f g)
  (lambda (x) (f (g x))))

; 使用示例
(define square-then-double (compose double square))
(square-then-double 3)  ; 输出: 18

; 多函数组合
(define (compose-many . funcs)
  (if (null? funcs)
      identity
      (foldr compose identity funcs)))

(define complex-func (compose-many add-one square double))
(complex-func 3)  ; 输出: 37 ((3*2)^2 + 1)
```

### Both 函数
```racket
; 将两个函数应用到同一个参数
(define (both f g)
  (lambda (x) (list (f x) (g x))))

(define double-and-square (both double square))
(double-and-square 3)  ; 输出: '(6 9)

; 更通用的版本
(define (apply-all funcs)
  (lambda (x) (map (lambda (f) (f x)) funcs)))

(define multi-ops (apply-all (list double square add-one)))
(multi-ops 3)  ; 输出: '(6 9 4)
```

### Conditional 函数
```racket
; 条件函数选择
(define (cond-func predicate f g)
  (lambda (x)
    (if (predicate x) (f x) (g x))))

(define (even? x) (= (modulo x 2) 0))

(define process-number (cond-func even? double square))

(map process-number '(1 2 3 4))  ; 输出: '(1 4 9 8)
```

## 列表处理的高阶函数

Racket 提供了丰富的列表处理函数：

```racket
; map - 映射函数
(map double '(1 2 3 4))  ; 输出: '(2 4 6 8)
(map + '(1 2 3) '(4 5 6))  ; 输出: '(5 7 9)

; filter - 过滤函数
(filter even? '(1 2 3 4 5 6))  ; 输出: '(2 4 6)
(filter positive? '(-2 -1 0 1 2))  ; 输出: '(1 2)

; fold/reduce - 折叠函数
(foldl + 0 '(1 2 3 4))  ; 从左折叠，输出: 10
(foldr + 0 '(1 2 3 4))  ; 从右折叠，输出: 10
(foldl cons '() '(1 2 3))  ; 输出: '(3 2 1)
(foldr cons '() '(1 2 3))  ; 输出: '(1 2 3)

; andmap 和 ormap - 逻辑操作
(andmap even? '(2 4 6))  ; 输出: #t
(andmap even? '(2 3 6))  ; 输出: #f
(ormap even? '(1 3 5))   ; 输出: #f
(ormap even? '(1 2 3))   ; 输出: #t
```

## 高级高阶函数模式

### Currying 和 Partial Application
```racket
; 柯里化函数
(define (curry f)
  (lambda (x)
    (lambda (y) (f x y))))

(define curried-add (curry +))
(define add-5 (curried-add 5))
(add-5 3)  ; 输出: 8

; 部分应用
(define (partial f . args)
  (lambda rest-args
    (apply f (append args rest-args))))

(define add-10 (partial + 10))
(add-10 5)  ; 输出: 15

; 使用 curry 创建更复杂的函数
(define (make-checker predicate)
  (lambda (lst)
    (filter predicate lst)))

(define get-evens (make-checker even?))
(get-evens '(1 2 3 4 5 6))  ; 输出: '(2 4 6)
```

### 函数管道
```racket
; 定义管道操作符
(define-syntax-rule (|> expr func ...)
  (func ... expr))

; 或者使用函数版本
(define (pipe x . funcs)
  (foldl (lambda (f acc) (f acc)) x funcs))

; 使用示例
(|> '(1 2 3 4 5)
    (filter odd?)
    (map square)
    (foldl + 0))  ; 输出: 35 (1+9+25)

; 函数版本
(pipe '(1 2 3 4 5)
      (lambda (lst) (filter odd? lst))
      (lambda (lst) (map square lst))
      (lambda (lst) (foldl + 0 lst)))  ; 输出: 35
```

### 记忆化（Memoization）
```racket
; 记忆化高阶函数
(define (memoize f)
  (let ([cache (make-hash)])
    (lambda args
      (hash-ref cache args
                (lambda ()
                  (let ([result (apply f args)])
                    (hash-set! cache args result)
                    result))))))

; 使用记忆化优化斐波那契数列
(define fib
  (memoize
   (lambda (n)
     (cond
       [(<= n 1) n]
       [else (+ (fib (- n 1)) (fib (- n 2)))]))))

(fib 40)  ; 现在计算很快
```

## 函数式数据结构操作

```racket
; 树结构的高阶函数
(struct leaf (value))
(struct node (left right))

; 树的 map 函数
(define (tree-map f tree)
  (cond
    [(leaf? tree) (leaf (f (leaf-value tree)))]
    [(node? tree) (node (tree-map f (node-left tree))
                        (tree-map f (node-right tree)))]))

; 树的 fold 函数
(define (tree-fold leaf-func node-func tree)
  (cond
    [(leaf? tree) (leaf-func (leaf-value tree))]
    [(node? tree) (node-func (tree-fold leaf-func node-func (node-left tree))
                             (tree-fold leaf-func node-func (node-right tree)))]))

; 示例使用
(define sample-tree
  (node (leaf 1)
        (node (leaf 2) (leaf 3))))

(tree-map double sample-tree)
; 输出: (node (leaf 2) (node (leaf 4) (leaf 6)))

(tree-fold identity + sample-tree)  ; 输出: 6
```

## 宏和高阶函数

Racket 的宏系统可以创建新的控制结构：

```racket
; 定义一个 while 循环宏
(define-syntax-rule (while condition body ...)
  (let loop ()
    (when condition
      body ...
      (loop))))

; 定义一个函数组合宏
(define-syntax-rule (define-composed name func ...)
  (define name (compose func ...)))

(define-composed square-and-double square double)
(square-and-double 3)  ; 输出: 18

; 定义一个管道宏
(define-syntax pipeline
  (syntax-rules ()
    [(pipeline x) x]
    [(pipeline x f) (f x)]
    [(pipeline x f fs ...) (pipeline (f x) fs ...)]))

(pipeline 5 add-one square double)  ; 输出: 72
```

## 实际应用示例

```racket
; 数据处理管道
(define sales-data
  '((alice 1000) (bob 1500) (alice 800) (charlie 2000) (bob 1200)))

; 计算每个人的总销售额
(define (group-by-person data)
  (foldl (lambda (entry acc)
           (let ([person (first entry)]
                 [amount (second entry)])
             (hash-update acc person (lambda (old) (+ old amount)) 0)))
         (hash)
         data))

; 找出销售额最高的人
(define (find-top-seller sales-hash)
  (hash-fold (lambda (person amount best)
               (if (or (null? best) (> amount (second best)))
                   (list person amount)
                   best))
             '()
             sales-hash))

; 使用管道处理数据
(define top-seller
  (|> sales-data
      group-by-person
      find-top-seller))

; 函数式编程风格的数据分析
(define (analyze-sales data)
  (let* ([grouped (group-by-person data)]
         [total-sales (hash-fold (lambda (k v acc) (+ v acc)) 0 grouped)]
         [avg-sales (/ total-sales (hash-count grouped))]
         [top-seller (find-top-seller grouped)])
    (hash 'total total-sales
          'average avg-sales
          'top-seller top-seller
          'count (hash-count grouped))))

(analyze-sales sales-data)
```

## 并发和高阶函数

```racket
; 使用 future 进行并行计算
(require racket/future)

(define (parallel-map f lst)
  (let ([futures (map (lambda (x) (future (lambda () (f x)))) lst)])
    (map touch futures)))

; 并行计算平方
(define (expensive-square x)
  (sleep 0.1)  ; 模拟耗时操作
  (* x x))

(time (map expensive-square '(1 2 3 4)))  ; 串行版本
(time (parallel-map expensive-square '(1 2 3 4)))  ; 并行版本

; 使用 place 进行分布式计算
(require racket/place)

(define (distributed-fold op init lst chunk-size)
  (let* ([chunks (chunk-list lst chunk-size)]
         [places (map (lambda (chunk)
                        (place ch
                               (place-channel-put ch (foldl op init chunk))))
                      chunks)])
    (foldl op init (map place-channel-get places))))
```

## 总结

Racket 中的高阶函数具有以下特点：

1. **简洁的语法**：Lisp 语法使得函数操作非常自然
2. **强大的宏系统**：可以创建新的语言构造
3. **丰富的内置函数**：提供了完整的函数式编程工具集
4. **灵活的闭包**：支持词法作用域和闭包
5. **模块系统**：良好的代码组织和重用机制
6. **并发支持**：内置对并行和分布式计算的支持

这些特性使得 Racket 成为学习函数式编程概念和进行语言实验的理想选择。
