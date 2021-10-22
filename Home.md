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
