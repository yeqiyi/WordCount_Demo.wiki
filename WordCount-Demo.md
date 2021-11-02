一个用 Go 编写的简单 WordCount Demo
这个简单的系统由一个Contractor和三个Worker组成，Contractor使用RPC调用Worker提供的WordCount服务。

# 开始
## 启动Workers
```go run Worker.go -port 3001```
```go run Worker.go -port 3002```
```go run Worker.go -port 3003```

## 启动Contractor
```go run Contractor.go```

结果将保存在 ```result.txt```


## 11.2更新

增加容错机制，现在运行期间关闭任何Woker并至少保留一个Worker仍然能正常工作并输出正确结果。
现在启动顺序发生了一些变化，需要先启动Contractor。
