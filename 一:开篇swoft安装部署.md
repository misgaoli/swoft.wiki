本篇可以参考官方文档
https://www.swoft.org/documents/v2/appendix/doc-sample/

1:部署前置条件

   php7.0+
   mysql5.6+
   composer

2:常用命令
   
   启动 HTTP 服务
   php ./bin/swoft http:start

   以守护进程模式启动 
   php ./bin/swoft http:start -d 

   重启 HTTP 服务 
   php ./bin/swoft http:restart 

   重新加载 HTTP 服务 
   php ./bin/swoft http:reload 

   停止 HTTP 服务 
   php ./bin/swoft http:stop