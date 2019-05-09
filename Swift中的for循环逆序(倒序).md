第一种方式
```
for i in (0...3).reversed() {
            print(i)
}
```
第二种方式
```
for i in stride(from: 5, to: 0, by: -1) {
            print(i)
}
```
Swift 的 stride 函数返回一个任意可变步长 类型值的序列。可变步长类型是可以设置偏移量的一维标量
stride(from:3, to:0, by:-1) 表示3，2，1
stride(from:3, through:0, by:-1) 表示3，2，1，0