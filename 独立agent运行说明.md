# 最简单的方式启动：docker
执行如下命令
```
docker run --name xxqg_agent -v C:\conf:/conf -v C:\tools:/tools -p 12345:8080 -d yockii/xxqg_agent:latest
```
首次加载等待一定时间下载需要的驱动，完成后可关闭docker容器，调整配置再次启动即可。

命令说明：-v C:\conf:/conf 将配置文件夹映射到C:\conf文件夹，-v C:\tools:/tools 将驱动下载路径映射到C:\tools文件夹，-p 12345:8080 将8080端口映射到12345端口，本机即可使用12345端口访问应用接口了。

配置文件从代码路径的 /conf下载，即config.toml文件。

该文件下载后放入/conf对应的映射文件夹中(本示例为C:\conf)，如果程序初始化完成后，该文件夹会出现一个data.db的文件，实际上该文件是个sqlite数据库文件。
后续参考下文，删除配置文件中的communicate整行再次运行docker容器xxqg_agent即可。

启动完成后，浏览器访问 localhost:12345/api/v1/redirectXxqg  用手机xxqg app扫描二维码即完成登录(有效期应为2天)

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