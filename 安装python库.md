# 离线安装
1. 进入python第三方库镜像网站`https://pypi.tuna.tsinghua.edu.cn/simple/包名/`，并下载兼容的linux_x86_64版本，尽量下载.whl文件，

2. 将下载的.whl文件传到docker中：
   * windows->linux：
    * 方法一：`scp "Windows本地文件路径" 用户名@LinuxIP:Linux目标路径`
    * 方法二：直接将windows下的文件通过T盘传到linux中即可  
   * linux->docker：
   ```s
   docker cp Linux文件路径 容器名:容器目标路径
   ``` 

3. 进入容器的.whl文件目录
   ```s
   pip install 包名.whl --no-index --no-deps
   eg:
   # 安装所有whl
   pip install *.whl --no-index --no-deps
   ```

4. 如需卸载某些包
   ```s
   eg:
   pip uninstall matplotlib -y
   ```

5. 查看安装包是否成功
   ```s
   pip list
   ```
   
6. 结束
# 添加代理安装
1. export https_proxy=http://proxy.unsafe.rampur-hybrid.osplab:13823（暂时的）

2. 进入容器内，安装对应版本的库即可
   ```s
   eg:
   pip install matplotlib==3.5.0
   ``` 

3. 结束