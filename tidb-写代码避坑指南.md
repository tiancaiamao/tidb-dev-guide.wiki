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

