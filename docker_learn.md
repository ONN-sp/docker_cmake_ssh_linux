# 2023/10/12
1. `docker cp ...`:用于容器与主机之间数据拷贝
   ```s
   eg:
   docker cp /home/lijianjun@rampur-hybrid.dland/桌面/Extension ljj_tf:/tf/extensions
   ```
2. `docker start 容器id\容器名`
   ```s
   eg:
   docker start ljj_tf
   ```
3. `docker exec -it ljj_tf bash`:进入容器ljj_tf中创的文件夹内(我的是tf/)
4. `docker ps [options]`
   ```S
   options说明:
   * -a:显示所有的容器,包括未运行的
   * -f:根据条件过滤显示的内容
   * --format:指定返回值的模板文件
   * -l:显示最近创建的容器
   * -n:列出最近创建的n个容器
   * -q:静默模式,只显示容器编号
   * -s:显示总的文件大小
   ```
5. 创建一个容器
   ```s
   eg:
   docker run -it --gpus all --name ljj_tf -v /home/lijianjun@rampur-hybrid.dland/:/tf/ tensorflow/tensorflow:latest-gpu bash
   #-v就是挂载文件夹
   #/home/lijianjun@rampur-hybrid.dland/:/  就是将我账号下的所有都挂载
   #挂载到容器内的tf/(若没有,会新建tf/)
   ```
   