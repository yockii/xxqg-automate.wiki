注意，docker方式【暂未测试】，需要的同学使用时请随时关注运行情况，特别是最开始初始化及首次执行任务看看是否能正常！

同样分2端：服务端和学习端

# 服务端
请参见：
https://hub.docker.com/repository/docker/yockii/xxqg_server

# 学习端
请参见：
https://hub.docker.com/repository/docker/yockii/xxqg_agent

如程序直接使用一样，学习端可独立运行，但需要开启端口以接收学习相关请求。

# 配置信息
- 服务端需要将本地的文件路径附加为 /conf 目录，以便程序读取配置信息：
![image](https://user-images.githubusercontent.com/5021467/203256895-91b97d99-df83-4d06-8cc4-f3ca387ae0cf.png)


- 学习端同服务端，但除了这个config.toml文件外，还要附加 data.db 的数据库文件，在代码的conf下都有
![image](https://user-images.githubusercontent.com/5021467/203257243-cd695fa2-80eb-4105-80a6-5ccf18ec3a89.png)

