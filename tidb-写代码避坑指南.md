objective：如何从写更好的代码的角度，来减少问题的产生。

最初的想法是写一个 code style 的规范，但是使用普通的 code style 对于达成 objective 并不是很实际。
网上到处都能找到 code style 规范，但是 pingcap 的 developer 是否读？是否会遵守？所以单纯弄一个 code style 规范用处不大。

不如换成把日常写代码容易踩坑的地方记录下来，慢慢完善，供新人学习使用。
所以是 code style guide => 避坑指南 的形式变化。

完善的过程肯定是不停地添加 case 这个需要时间。
靠一个人的工作，这个进展会更慢，所以如果是一个 wiki 的形式，大家都可以编辑，积累内容就方便很多。

模板还没想好，大概形式应该是：要注意什么，举例子为什么。

放到 github wiki 而不是开个 repo，或者飞书文档，又或者 google docs 的考量是，内容中肯定有很多的代码引用，而 github 对代码的支持是最好的。

========================================

## 什么时候用 defer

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

## 调用约定：当时同时返回error，且需要close资源时如何处理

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
