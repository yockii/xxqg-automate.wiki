# agent端目前已支持独立运行（比较懒，没自测）
要让agent独立运行，在配置文件中，将communicate节点的baseUrl注释即可（或者直接删除communicate节点）

agent独立运行后，会暴露几个接口供使用：
## 重定向登录页接口
可浏览器直接访问本接口，自动重定向跳转强国客户端进行登录操作
```shell
GET /api/v1/redirectXxqg
```

## 获取重定向连接
对部分不想直接重定向的，可调用该接口获取重定向连接做后续操作，会返回连接字符串
```shell
GET /api/v1/getRedirectXxqg
```

## 获取所有用户信息
几个字段说明：status>0为正常，-1为已失效；其他没啥说的了，根据命名看含义吧
```shell
GET /api/v1/users
```

## 获取用户学习情况统计信息
直接返回统计的昵称列表，包含：已完成、学习中、已过期、等待学习、未完成 信息
```shell
/api/v1/statisticsInfo
```