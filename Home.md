作为一些学习笔记，记录学习内容：
https://github.com/dangdangdotcom/dubbox---->新增加Kryo和FST高性能序列化库，rest API 可以考虑JBoss RestEasy框架
storm 中可以采用kryo进行序列化优化
http://www.servicemesh.cn/?/article/25  Service Mesh 时代的选边与站队（附PPT下载）  这个链接讲述了service mesh相关的发展

service mesh 中有个概念叫做边车（sidecar）,在spring cloud中Sidecar起源于Netflix Prana ，它所扮演的角色就是解决异构语言之间的服务发现、配置变更等，例如，如果有个异构型服务也需要RSF进行服务发现、配置管理，负载均衡，健康检查。 这个时候引入sidecar这个角色正是时候。
service mesh 中数据面由sidecar担当，控制面由其他部分分担