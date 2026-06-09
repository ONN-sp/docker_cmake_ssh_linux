# 注意事项
1. 阅读文档时需要先注意：
    * 工作站上安装了两个版本的 VSCode：低版本 1.85.2 和高版本。其中，低版本用于兼容 GLIBC ≤ 2.27 的镜像（例如 pytorch/pytorch:1.13.1-cuda11.6-cudnn8-runtime）（进入容器后，使用ldd --version查看版本）
    * 在日常使用中，一个容器只能固定对应一个 VSCode 版本，不能在低版本与高版本之间切换使用。这是因为容器内安装的 VSCode Server 必须与客户端 VSCode 版本一致，才能成功建立远程连接
    * 对于GLIBC >= 2.28的镜像源，推荐使用高版本VSCode，基础功能更完善
    * 每周四需要重新启动容器和进入容器启动ssh服务

# Docker
## VScode远程连接
1. ssh登录linux工作站:
   * `ssh lijianjun@rampur-hybrid.dland@dtl-2.workstation.rampur-hybrid.dland`=>`ssh 用户名@服务器IP地址`
   * 输入password

2. 查看本地镜像
   ```
   docker images
   ```

3. 从内网docker.repo中pull镜像（支持完整地址和短地址），也可以直接用本地镜像构建容器
   ```
    以拉取一个matlab容器版本r2021a为例：
    完整地址命令：
    docker pull docker.repo.rampur-hybrid.osplab/base/tool/mathworks/matlab:r2021a
    短地址命令：
    docker pull base/tool/mathworks/matlab:r2021a
    ```
    注意：对于有些镜像，可能无法成功创建容器，原因可能是cuda版本不符。目前，实验室cuda为11.6，而比如pytorch/pytorch:2.3.0-cuda12.1-cudnn8-runtime是至少需要12.1版本的

4. 运行容器（自动会在linux宿主机中创建相应容器）
    ```
    eg: 
    ==============================
    使用全部GPU (等价于--gpus 0)
    ==============================
    docker run -it --name ljj_tf --gpus all (-p 2345:22) -v /home/lijianjun@rampur-hybrid.dland/:/tf/ tensorflow/tensorflow:latest-gpu bash(tensorflow/tensorflow:latest-gpu镜像)
    docker run -it --name ljj_tf --gpus all -v /home/lijianjun@rampur-hybrid.dland/:/tf/ docker.repo.rampur-hybrid.osplab/base/ai/tensorflow/tensorflow bash(docker.repo.rampur-hybrid.osplab/base/ai/tensorflow/tensorflow是内网的镜像)
    
    ==============================
    使用指定的GPU： GPU 0 and 1
    ==============================
    docker run -it --name ljj_tf --gpus "device=0,1" -v /home/lijianjun@rampur-hybrid.dland/:/tf/ tensorflow/tensorflow:latest-gpu bash

    ==============================
    使用单个GPU
    ==============================
    docker run -it --name ljj_tf --gpus "device=0" -v /home/lijianjun@rampur-hybrid.dland/:/tf/ tensorflow/tensorflow:latest-gpu bash
    ```

5. 在容器中安装ssh服务
    - 设置全局代理（暂时）
        ```s
        export http_proxy=http://proxy.unsafe.rampur-hybrid.osplab:13823
        ```
    - 更新apt-get，下载openssh-server
        ```s
        apt-get update
        apt-get install openssh-server
        ```
    - 开启ssh服务
        ```s
        service ssh start
        ```
    - 检查服务是否启动
        ```s
        ps -e | grep ssh
        ```
    - 在/etc/ssh/sshd_config中修改配置：允许root登录，允许密码登陆
        ```
        PermitRootLogin yes
        PasswordAuthentication yes
        ```
        可以直接用下面指令取消/etc/ssh/sshd_config文件中的注释
        ```
        sed -i 's/^#PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
        sed -i 's/^#PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
        ```
    - 重启ssh服务
        ```s
        service ssh restart
        ```
    - 设置root密码
        ```s
        passwd root
        ```

6. 下载VScode Server，详见后面

7. VScode插件配置信息
    直接使用VSIX安装。https://marketplace.visualstudio.com/VSCode上下载vsix(2025年后vscode就不支持离线直接下载了，可以转到第三方https://devworld.top/zh/中下载)，然后直接从dtw工作站拖入容器内自己建的的/extensions/文件夹即可，然后再在容器中导入即可

8. Windows端打开VSCode，点击左下脚进行远程连接，选择“连接到主机”，第一次连接时输入：
    ```s
    ssh -p [port] root@dtl-2.workstation.rampur-hybrid.dland # 此时会在ssh的config文件中产生一段配置信息，可以将Host改为容器名，方便后续直接进入
    ```
    或者直接点击“配置SSH主机”，进入`C:\\Users\用户名\.ssh\config`直接编辑下面配置信息:
    ```s
    eg:
    Host ljj_test
    HostName dtl-2.workstation.rampur-hybrid.dland
    Port 2569
    User root

    Host ljj_tf
    HostName 172.17.1.128
    Port 22
    User root
    ```
    后续进入只需点击配置好的Host名，输入密码即可

9.  结束 
## Pycharm远程连接
1. pycharm，那么上述VSCode的方法6-8是不用管的

2. 结束
## Docker常用命令
- 记不住的命令可以直接ai

- 启动容器
    ```
    docker start ljj_tf
    ```
    
- 进入容器
    ```
    docker exec -it ljj_tf bash
    ```

- 退出容器
  ```
  exit
  ```

  - 查看容器配置
  ```
  docker inspect ljj_tf
  ```

- 在dockerhub中查找镜像
    ```
    docker search python
    ```

- 从dockerhub中拉取镜像
    ```
    docker pull python:3.9
    ```

- 将容器提交为镜像
    ```
    eg:
    docker commit -a "lijianjun" -m "with cmake" ljj_tf cuda:env
    ```

- 删除容器
    ```
    eg: docker rm -f ljj_tf
    ```

- 删除镜像
    ```
    docker rmi <image-id>
    eg: docker rmi python:3.9
    ```

- 删除dangling images
    dangling images:既没有标签也没有被容器使用的镜像，表现为<none>:<none>
    使用`docker image prune`删除它们
    
-  Warning: remote host identification has changed!
    需要清除同端口下连接上一个容器时产生的公钥
    ```
    在powershell中使用：
    ssh-keygen -R [dtl-2.workstation.rampur-hybrid]:2345
    ```

- 将容器推送至内网repo仓库：
   * docker ps -a  =>查看容器id
   * docker commit -m "提交信息" 镜像名/标签 =>将自己的容器镜像化
   * 登录repo仓库 => docker login docker.repo.rampur-hybrid.osplab
   * 网页登录docker.repo.rampur-hybrid.osplab查看自己的私有仓库名，用于后续tag
   * docker tag tf_ljj:v1 docker.repo.rampur-hybrid.osplab/仓库名/tf_ljj:v1 =>为镜像打标签,也就是加地址
   * docker push docker.repo.rampur-hybrid.osplab/仓库名/tf_ljj:v1 => 推送镜像到仓库
   * 打开docker.repo.rampur-hybrid.osplab网页查询是否成功
  
- 查看容器使用情况
    ```s
    docker stats
    ```

# 下载VScode Server
## 内网下载VScode Server
1. 从VScode->Help->About找到如下信息，得到commitID=8b3775030ed1a69b13e4f4c628c612102e30a681
    ```
    Version: 1.109.4 (system setup)
    Commit: 8b3775030ed1a69b13e4f4c628c612102e30a681
    Date: 2026-02-16T15:35:57.932Z
    Electron: 39.3.0
    ElectronBuildId: 13313481
    Chromium: 142.0.7444.265
    Node.js: 22.21.1
    V8: 14.2.231.22-electron.0
    OS: Windows_NT x64 10.0.19044
    ```
2. 从网站`https://update.code.visualstudio.com/commit:8b3775030ed1a69b13e4f4c628c612102e30a681/server-linux-x64/stable` 下载 `vscode-server-linux-x64.tar.gz`。commit:后面的数字由commitID决定(其实就算github库中版本控制的哈希值)

3. 进入容器后，再次进入~/.vscode-server/bin/(`cd ~/.vscode-server/bin/`)，没有上述目录则自行创建((`mkdir -p ~/.vscode-server/bin/`))。解压`vscode-server-linux-x64.tar.gz`，并将文件夹命名为对应的commitID：
    ```sh
    #:~/.vscode-server/bin$ ls
    vscode-server-linux-x64.tar.gz
    #:~/.vscode-server/bin$ tar -zxf vscode-server-linux-x64.tar.gz
    #:~/.vscode-server/bin$ ls
    vscode-server-linux-x64  vscode-server-linux-x64.tar.gz
    #:~/.vscode-server/bin$ mv ./vscode-server-linux-x64 ./8b3775030ed1a69b13e4f4c628c612102e30a681
    #:~/.vscode-server/bin$ ls
    8b3775030ed1a69b13e4f4c628c612102e30a681  vscode-server-linux-x64.tar.gz
    ```

4. 上面步骤是VScode版本1.89之前的方法，1.89之后：
    * 下载两个文件`https://vscode.download.prss.microsoft.com/dbazure/download/stable/c3a26841a84f20dfe0850d0a5a9bd01da4f003ea/vscode-server-linux-x64.tar.gz`;`https://vscode.download.prss.microsoft.com/dbazure/download/stable/c3a26841a84f20dfe0850d0a5a9bd01da4f003ea/vscode_cli_alpine_x64_cli.tar.gz`
    * 第一个文件 `vscode-server-linux-x64.tar.gz` ；解压后得到名为 `vscode-server-linux-x64`的文件夹；改名为`server`；放在 `~/.vscode-server/cli/servers/Stable-c3a26841a84f20dfe0850d0a5a9bd01da4f003ea/`下面；第二个文件`vscode_cli_alpine_x64_cli.tar.gz` ；解压后得到名为`code`的文件；改名为 `code-c3a26841a84f20dfe0850d0a5a9bd01da4f003ea`，放在`~/.vscode-server/`下面

5. 完成

6. 在使用vs+ssh+docker的过程中有可能会遇到此问题：Glibc版本低无法连接远程。本质上不是vscode的问题，是vscode升级了其依赖的nodejs版本，nodejs高版本的要求最低版本的 glibc和libstdc++比较高，从vscode 1.86 版本更新要求 GLIBCXX >= 3.4.25 GLIBC >= 2.28。解决办法：
    * 降vscode的版本（OSPLAB使用方案）
    * 将镜像源的ubuntu系统升级
    * 使用GLIBC >= 2.28的其它镜像构建容器

## 使用代理proxy下载VScode Server
1. PowerShell用的是交互式登录，就算前面安装ssh服务时已经在容器内使用`export`加载了代理环境变量;而VSCode远程用的是非交互式登录，它是没加载代理的,所以VSCode 连进去时，容器内部其实是没网的，下载不了VSCode Server，就报错。此时可以先给所有远程登录方式（包括VSCode）强制加代理，再关闭就行
  ```
  echo 'http_proxy=http://proxy.unsafe.rampur-hybrid.osplab:13823' | tee -a /etc/environment
  echo 'https_proxy=http://proxy.unsafe.rampur-hybrid.osplab:13823' | tee -a /etc/environment
  ```

2. 清理可能残留缓存文件
  ```
  rm -rf ~/.vscode-server
  ```

3. 下载成功vscode server后，进入容器关闭永久代理
  ```
  sed -i '/http_proxy/d' /etc/environment
  sed -i '/https_proxy/d' /etc/environment
  ```

4. 此类方法更为快捷