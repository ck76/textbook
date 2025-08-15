# Higher-Order Functions in Scheme

Scheme 是 Lisp 的一个简洁方言，以其优雅的设计和对函数式编程的纯粹支持而闻名。作为最早系统化支持高阶函数的语言之一，Scheme 为理解函数式编程概念提供了清晰的视角。

## 基本高阶函数示例

让我们从简单的函数开始：

```scheme
; 基本函数定义
(define (double x)
  (* 2 x))

(define (square x)
  (* x x))
```

创建高阶函数 `twice`：

```scheme
; 高阶函数：将函数应用两次
(define (twice f x)
  (f (f x)))

; 使用 twice 创建新函数
(define (quad x)
  (twice double x))

(define (fourth x)
  (twice square x))

; 测试
(quad 3)    ; => 12
(fourth 2)  ; => 16

; 直接使用 lambda 表达式
((twice (lambda (x) (* x 3))) 2)  ; => 18
```

## Lambda 表达式和词法作用域

Scheme 的 lambda 表达式是创建匿名函数的基础：

```scheme
; 基本 lambda 表达式
(define add-one (lambda (x) (+ x 1)))

; 多参数 lambda
(define add (lambda (x y) (+ x y)))

; 闭包示例 - 词法作用域
(define (make-counter)
  (let ((count 0))
    (lambda ()
      (set! count (+ count 1))
      count)))

(define counter1 (make-counter))
(define counter2 (make-counter))

(counter1)  ; => 1
(counter1)  ; => 2
(counter2)  ; => 1 (独立的计数器)

; 函数工厂
(define (make-adder n)
  (lambda (x) (+ x n)))

(define add-5 (make-adder 5))
(add-5 10)  ; => 15
```

## 抽象原则的应用

### Apply 函数
```scheme
; 函数应用
(define (apply-func f x)
  (f x))

; Scheme 内置的 apply 函数
(apply + '(1 2 3 4))  ; => 10
(apply max '(3 1 4 1 5))  ; => 5

; 自定义 apply 实现
(define (my-apply proc args)
  (cond
    ((null? args) (proc))
    ((null? (cdr args)) (proc (car args)))
    (else (apply proc args))))
```

### Compose 函数
```scheme
; 函数组合
(define (compose f g)
  (lambda (x) (f (g x))))

; 使用示例
(define square-then-double (compose double square))
(square-then-double 3)  ; => 18

; 多函数组合
(define (compose-list funcs)
  (if (null? funcs)
      (lambda (x) x)  ; identity function
      (compose (car funcs) (compose-list (cdr funcs)))))

; 或使用 fold 实现
(define (compose-many . funcs)
  (fold-right compose (lambda (x) x) funcs))
```

### Both 函数
```scheme
; 将两个函数应用到同一个参数
(define (both f g)
  (lambda (x) (list (f x) (g x))))

(define double-and-square (both double square))
(double-and-square 3)  ; => (6 9)

; 更通用的版本 - 应用函数列表
(define (apply-all funcs)
  (lambda (x) 
    (map (lambda (f) (f x)) funcs)))

(define multi-ops (apply-all (list double square add-one)))
(multi-ops 3)  ; => (6 9 4)
```

### Conditional 函数
```scheme
; 条件函数选择
(define (cond-func predicate f g)
  (lambda (x)
    (if (predicate x) (f x) (g x))))

(define (even? x) (= (modulo x 2) 0))

(define process-number (cond-func even? double square))

(map process-number '(1 2 3 4))  ; => (1 4 9 8)
```

## 列表处理的高阶函数

Scheme 提供了经典的列表处理高阶函数：

```scheme
; map - 映射函数到列表
(map double '(1 2 3 4))  ; => (2 4 6 8)
(map + '(1 2 3) '(4 5 6))  ; => (5 7 9)

; 自定义 map 实现
(define (my-map proc lst)
  (if (null? lst)
      '()
      (cons (proc (car lst))
            (my-map proc (cdr lst)))))

; filter - 过滤列表元素
(define (filter predicate lst)
  (cond
    ((null? lst) '())
    ((predicate (car lst))
     (cons (car lst) (filter predicate (cdr lst))))
    (else (filter predicate (cdr lst)))))

(filter even? '(1 2 3 4 5 6))  ; => (2 4 6)

; fold/reduce - 折叠操作
(define (fold-left op init lst)
  (if (null? lst)
      init
      (fold-left op (op init (car lst)) (cdr lst))))

(define (fold-right op init lst)
  (if (null? lst)
      init
      (op (car lst) (fold-right op init (cdr lst)))))

(fold-left + 0 '(1 2 3 4))   ; => 10
(fold-right + 0 '(1 2 3 4))  ; => 10
(fold-left cons '() '(1 2 3))   ; => ((((() . 1) . 2) . 3)
(fold-right cons '() '(1 2 3))  ; => (1 2 3)
```

## 高级高阶函数模式

### Currying 和 Partial Application
```scheme
; 柯里化
(define (curry f)
  (lambda (x)
    (lambda (y) (f x y))))

(define curried-add (curry +))
(define add-5 (curried-add 5))
(add-5 3)  ; => 8

; 部分应用
(define (partial f . args)
  (lambda rest-args
    (apply f (append args rest-args))))

(define add-10 (partial + 10))
(add-10 5)  ; => 15

; 自动柯里化任意元数函数
(define (auto-curry f n)
  (define (curried args)
    (lambda rest
      (let ((all-args (append args rest)))
        (if (>= (length all-args) n)
            (apply f (take all-args n))
            (curried all-args)))))
  (curried '()))
```

### Y Combinator - 递归的高阶函数
```scheme
; Y 组合子 - 实现递归的高阶函数
(define Y
  (lambda (f)
    ((lambda (x) (f (lambda (v) ((x x) v))))
     (lambda (x) (f (lambda (v) ((x x) v)))))))

; 使用 Y 组合子定义阶乘
(define factorial
  (Y (lambda (f)
       (lambda (n)
         (if (= n 0)
             1
             (* n (f (- n 1))))))))

(factorial 5)  ; => 120

; 使用 Y 组合子定义斐波那契
(define fibonacci
  (Y (lambda (f)
       (lambda (n)
         (cond
           ((= n 0) 0)
           ((= n 1) 1)
           (else (+ (f (- n 1)) (f (- n 2)))))))))

(fibonacci 10)  ; => 55
```

### 记忆化（Memoization）
```scheme
; 记忆化高阶函数
(define (memoize f)
  (let ((cache '()))
    (lambda args
      (let ((cached (assoc args cache)))
        (if cached
            (cdr cached)
            (let ((result (apply f args)))
              (set! cache (cons (cons args result) cache))
              result))))))

; 记忆化斐波那契
(define memo-fib
  (memoize
   (lambda (n)
     (cond
       ((<= n 1) n)
       (else (+ (memo-fib (- n 1)) (memo-fib (- n 2))))))))

; 现在计算大数字很快
(memo-fib 40)
```

## 延续（Continuations）

Scheme 的 call/cc 提供了强大的控制流抽象：

```scheme
; 使用 call/cc 实现非局部退出
(define (find-first predicate lst)
  (call/cc
   (lambda (return)
     (let loop ((lst lst))
       (cond
         ((null? lst) #f)
         ((predicate (car lst)) (return (car lst)))
         (else (loop (cdr lst))))))))

(find-first even? '(1 3 5 4 7 8))  ; => 4

; 使用延续实现协程
(define (make-generator proc)
  (let ((current-continuation #f)
        (status 'new))
    (lambda ()
      (call/cc
       (lambda (caller)
         (cond
           ((eq? status 'new)
            (set! status 'running)
            (proc (lambda (value)
                    (call/cc
                     (lambda (here)
                       (set! current-continuation here)
                       (caller value))))))
           ((eq? status 'running)
            (current-continuation #f))
           (else 'done)))))))

; 数字生成器示例
(define number-gen
  (make-generator
   (lambda (yield)
     (let loop ((n 0))
       (yield n)
       (loop (+ n 1))))))

(number-gen)  ; => 0
(number-gen)  ; => 1
(number-gen)  ; => 2
```

## 宏和高阶函数

Scheme 的宏系统可以创建新的语法形式：

```scheme
; 定义一个简单的管道宏
(define-syntax pipe
  (syntax-rules ()
    ((pipe x) x)
    ((pipe x f) (f x))
    ((pipe x f fs ...) (pipe (f x) fs ...))))

; 使用管道
(pipe 5
      (lambda (x) (+ x 1))
      square
      double)  ; => 72

; 定义 let* 风格的函数组合宏
(define-syntax compose-let
  (syntax-rules ()
    ((compose-let ((var expr)) body)
     (let ((var expr)) body))
    ((compose-let ((var1 expr1) (var2 expr2) ...) body)
     (let ((var1 expr1))
       (compose-let ((var2 expr2) ...) body)))))

; 定义函数组合的语法糖
(define-syntax ->
  (syntax-rules ()
    ((-> x) x)
    ((-> x (f args ...)) (f x args ...))
    ((-> x f) (f x))
    ((-> x f fs ...) (-> (f x) fs ...))))
```

## 实际应用示例

### 数据处理管道
```scheme
; 销售数据处理
(define sales-data
  '((alice 1000) (bob 1500) (alice 800) (charlie 2000) (bob 1200)))

; 按人员分组求和
(define (group-by-person data)
  (fold-left
   (lambda (acc entry)
     (let ((person (car entry))
           (amount (cadr entry)))
       (let ((existing (assoc person acc)))
         (if existing
             (begin
               (set-cdr! existing (+ (cdr existing) amount))
               acc)
             (cons (cons person amount) acc)))))
   '()
   data))

; 找出销售冠军
(define (find-top-seller grouped-data)
  (fold-left
   (lambda (best current)
     (if (or (null? best) (> (cdr current) (cdr best)))
         current
         best))
   '()
   grouped-data))

; 数据分析流水线
(define (analyze-sales data)
  (let* ((grouped (group-by-person data))
         (total (fold-left (lambda (sum entry) (+ sum (cdr entry))) 0 grouped))
         (count (length grouped))
         (average (/ total count))
         (top-seller (find-top-seller grouped)))
    `((total . ,total)
      (average . ,average)
      (top-seller . ,top-seller)
      (count . ,count))))

(analyze-sales sales-data)
```

### 简单的解释器
```scheme
; 简单表达式解释器
(define (evaluate expr env)
  (cond
    ((number? expr) expr)
    ((symbol? expr) (cdr (assoc expr env)))
    ((list? expr)
     (case (car expr)
       ((+) (+ (evaluate (cadr expr) env)
               (evaluate (caddr expr) env)))
       ((*) (* (evaluate (cadr expr) env)
               (evaluate (caddr expr) env)))
       ((let) (let ((var (caadr expr))
                    (val (evaluate (cadadr expr) env)))
                (evaluate (caddr expr)
                         (cons (cons var val) env))))
       (else (error "Unknown operation" (car expr)))))))

; 测试解释器
(evaluate '(+ 1 2) '())  ; => 3
(evaluate '(let (x 5) (* x x)) '())  ; => 25
```

## 函数式数据结构

```scheme
; 不可变列表操作
(define (list-insert lst index value)
  (cond
    ((= index 0) (cons value lst))
    ((null? lst) (error "Index out of bounds"))
    (else (cons (car lst) 
                (list-insert (cdr lst) (- index 1) value)))))

; 树结构的高阶函数
(define (make-tree value left right)
  (list value left right))

(define (tree-value tree) (car tree))
(define (tree-left tree) (cadr tree))
(define (tree-right tree) (caddr tree))
(define (leaf? tree) (and (null? (tree-left tree)) 
                          (null? (tree-right tree))))

; 树的 map 函数
(define (tree-map f tree)
  (if (null? tree)
      '()
      (make-tree (f (tree-value tree))
                 (tree-map f (tree-left tree))
                 (tree-map f (tree-right tree)))))

; 树的 fold 函数
(define (tree-fold leaf-func node-func tree)
  (if (null? tree)
      '()
      (if (leaf? tree)
          (leaf-func (tree-value tree))
          (node-func (tree-value tree)
                     (tree-fold leaf-func node-func (tree-left tree))
                     (tree-fold leaf-func node-func (tree-right tree))))))
```

## 总结

Scheme 中的高阶函数具有以下特点：

1. **简洁优雅**：最小化的语法使得函数操作非常直观
2. **词法作用域**：支持真正的闭包和词法作用域
3. **尾调用优化**：支持高效的递归和迭代
4. **延续支持**：call/cc 提供了强大的控制流抽象
5. **宏系统**：可以创建新的语法形式
6. **纯函数式**：鼓励不可变数据和纯函数

这些特性使得 Scheme 成为理解函数式编程核心概念的理想语言，也是计算机科学教育中的经典选择。
