## 需求
分布式kv是一个项目中的重中之重，他需要被使用到下列场景中
##### 1. 服务注册/发现
##### 2. 用户实时信息存储 [登录状态/密码]

## 功能

```go
type xxxKV interface {
    // set操作, 将 key对应的值设为 value
    Set(key string, value []byte) error
    // 获取key的对应的值
    Get(key string) ([]byte, error)
    // 删除 key
    Delete(key string) error
    // 判断key是否存在于kv中
    Exists(key string) (bool,error)
}
```
