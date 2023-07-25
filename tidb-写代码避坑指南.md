objective：如何从写更好的代码的角度，来减少问题的产生。

最初的想法是写一个 code style 的规范，但是使用普通的 code style 对于达成 objective 并不是很实际。
网上到处都能找到 code style 规范，但是 pingcap 的 developer 是否读？是否会遵守？所以单纯弄一个 code style 规范用处不大。

**不如换成把日常写代码容易踩坑的地方记录下来，慢慢完善，供新人学习使用。**
所以是 code style guide => 避坑指南 的形式变化。

完善的过程肯定是不停地添加 case 这个需要时间。
靠一个人的工作，这个进展会更慢，所以如果是一个 wiki 的形式，大家都可以编辑，积累内容就方便很多。

模板还没想好，大概形式应该是：要注意什么，举例子为什么。

放到 github wiki 而不是开个 repo，或者飞书文档，又或者 google docs 的考量是，内容中肯定有很多的代码引用，而 github 对代码的支持是最好的。

========================================

## 什么时候用 defer

绝大部分时候都应该使用 defer，除了极少数性能考量的情况

```
func f() {
    var l sync.Mutex
    l.Lock()
    defer l.Unlock()
    ...
    panic()  // 如果不使用 defer，在 Lock() 之后发生 panic，就会进入锁永不释放的状态
}
```

而 defer 则能保证，即使在发生了 panic 的情况下，defer 的代码也会被执行到，于是锁能够被释放掉。

## 什么时候不要用 defer

不要在 for 循环里面做 defer，比如这里

```
for _, f := range fileNames {
    r := os.Open(f)
    defer r.Close()
}
```

defer 的 Close 不会被即时调用，有可能会导致打开文件描述符太多的错误

https://github.com/pingcap/tidb/pull/31886/files#diff-4ea2db15eb85caf276af612da10a09ae332052b3c365b5b27570ce8e22e354dbR373-R383

Ref https://github.com/pingcap/tidb/pull/33636

## 匿名结构体中定义 mutex 的写法

TiDB 代码中提倡这样的写法：

```
type XXX struct {
    mu struct {
         sync.Mutex
         v T
    }
}
```

这种写法的好处是
1. 我们能很明显地知道，mu 是用来保护 v 字段的，锁粒度很清晰
2. 访问 `x.mu.v` 会经过 mu 这个字段，能够有效的提示我们注意到锁

相较而言，如果我们这样写：

```
type XXX struct {
    mu sync.Mutex
    x T1
    y T2
    ...
}
```

我们不知道 mu 的粒度是只保护 x，还是整体结构体。如果没有为并发访问封装过方法，并且当调用者没有注意到 mu 的存在的时候，他可能直接修改 x 字段而不加锁！

## 调用约定：同时返回error，且需要close资源时如何处理

Execute() 接口为例，它会同时返回 result set 和 error, 返回的 result set 其实是一个 lazy 的 iterator，使用模式是：

```
rs, err := Execute(...)
for _, .. {
    err1 := rs.Next()
}
```

result set 背后是绑定了资源的，不调用 close 会导致泄漏。
发生 error 时，调用者往往会忘记调 close 释放资源。

```
rs, err := Executor(...)
if err != nil {
    return // rs is not closed
}

err := rs.Next(chk)
if err != nil {
    return // rs is not closed
}
```

所以这里应该约定，**发生 error 的时候，由被调者处理资源的释放**，调用者只需要处理 error 不用关心资源释放。


## iterator 里面的访问函数，需要用深拷贝

```
dbReader.Scan(keyRange, func(key, value []byte) {
    // key value 这里是从 dbReader borrow 的数据
    // 如果需要保存，需要使用深拷贝一份
    // saveKey = append([]byte{}, key...)
})
```

https://github.com/pingcap/tidb/pull/36147/files#diff-ab4798ffc489cf5c36f3cccf9e70a58a4fcc5fc783362200ab7b746fa6f8e0d1L322-R323

## error 栈信息

#### 规则0: **所有 error 都应该包含 error 栈信息**，推荐的处理是使用 pingcap/errors 的 `errors.Wrap` [方法](https://pkg.go.dev/github.com/pingcap/errors#Wrap)

如果由于 package 依赖之类的因素不宜引入 pingcap/errors 的场景，自己手写一个 `withTrace` 方法来保留栈信息：

```
type errWithStack struct {
	err error
	buf []byte
}

func (e *errWithStack) Error() string {
	return e.err.Error() + "\n" + string(e.buf)
}

func withTrace(err error) error {
	if err == nil {
		return err
	}
	if _, ok := err.(*errWithStack); ok {
		return err
	}
	var stack [4096]byte
	sz := runtime.Stack(stack[:], false)
	return &errWithStack{err, stack[:sz]}
}
```

为什么？因为 error 栈信息对于 debug 至关重要!

假设用户执行 SQL 抛了一个这样的错误 ERROR 1146 (42S02) at line 12: Table 'test.bar' doesn't exist，没有栈信息，如何知道错误是从哪儿抛出来的，是为什么呢?

可以 grep 代码仓库查找所有抛出 table doesn't exist 错误的位置，但是这个可能性太多了，无法确认

这种情况下，只有自己可重现错误的前提下，去代码中不断地添加 debug 信息，编译调试，才能找到抛出错误的位置... 用户场景下是不现实的，导致问题不可查。错误可能在一些稀奇古怪的地方抛出

- Ref: https://github.com/pingcap/tidb/pull/39945
- Ref: https://github.com/pingcap/tidb/pull/15188

### 规则1: 是否应该在日志中打印错误栈?

有时候抛出错误是预期的，比如说用户输入错误的 SQL，或者比如用户在执行端口探活，在日志中打印错误栈会产生大量的日志信息，容易塞满磁盘引起连锁反应。

所以可以把日志中打印错误栈做成一个开关选项，必要时打开定位 bug，不必要时关闭。

Ref: https://github.com/pingcap/tidb/blob/master/config/config.toml.example#L152

### 规则2: 什么情况下不要使用 errors.Wrap

有些代码中会拿 error 当特殊返回值，这种 error 发生频率特别高。

比如 Get 访问 kv 的 key，然后 key 不存在，返回的就是 kv.ErrNotExist，这就属于把 error 当特殊返回值处理的。
key 不存在其实不属于异常，会发生的特别频繁。

这种场景下，如果用 errors.Wrap 处理，会大量调用 runtime.Stack 获取调用栈信息，这个调用的代价较高，会导致性能问题。

所以，发生频率特别高，并且不是真正的某种 error 异常的时候，不要使用 errors.Wrap

## Don't panic!

单个客户端连接可以 panic，但是服务器不要 panic

对于每个连接的处理，tidb 起了 goroutine 来处理连接请求，并且在 onConn 的处理代码中 defer recover 了的，所以连接的 panic 不会导致 server panic。

但是注意，非客户连接，比如 ddl / stats / gc worker 等后端服务，是需要特别注意的。

tidb 启动过程，是需要特别注意的，比如启动时 bootstrap 函数中的 panic

还有一种 panic 是 map 的并发访问会导致 panic，这种 panic 无法 defer，会直接 panic 服务。所以写代码注意 map 的安全性

还有一种全局共享服务的，比如 tikv batch client，里面有全局一个处理读写的 goroutine，也要注意防止 panic，因为 panic 之后全局服务挂掉就无人处理连接了。

- Ref: https://github.com/pingcap/tidb/issues/22215
- Ref: https://github.com/pingcap/tidb/issues/42659
- Ref: https://github.com/pingcap/tidb/issues/36793

## 调用约定：coprocessor 的 key range 

coprocessor 的 key range 约定是左闭右开区间，也就是 [start, end)

coprocessor 在 API 实现的处理用的是 `Iter()` 和 `IterReverse()`，注意，无论是正序 scan 还是逆序 scan 都是使用左闭右开的约定，这意味着：

`IterReverse(k Key, lowerBound Key)` 处理的 range 是 `[lowerBound  <--- k)` 包含 lowerBound 不包含 k

https://github.com/pingcap/tidb/pull/45315/files#diff-d5e9b496d6e60730faf4fd2376a73ac14708284b730fa04f26e3127b5197efd5R78


