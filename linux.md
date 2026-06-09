# CMAKE
## 从源构建cmake

- **download tar.gz**
    ```s
    wget https://cmake.org/files/v3.25/cmake-3.25.0.tar.gz
    ```

- **解压** 
    ```s
    tar -zxvf cmake-3.25.0.tar.gz
    ```

- **构建**
    ```s
    cd cmake-3.25.0
    ./configure

    =====================================================================

    Error : 
    Cound not find OpenSSL. Install an OpenSSL development package or
    configure CMake with -DCMAKE_USE_OPENSSL=OFF to build without OpenSSL

    =====================================================================

    ./configure -- -DCMAKE_USE_OPENSSL=OFF
    ```

- **使用make**
    ```s
    make -j8
    make install
    ```

- **成功**
    ```s
    root@25543607bc5c:/zr# cmake --version
    cmake version 3.25.0

    CMake suite maintained and supported by Kitware (kitware.com/cmake).
    ```
- **卸载从源构建的cmake**
 
    ```s
    cd cmake-3.25.0
    make uninstall
    ```
## 构建开源项目的命令行操作
- 
    ```s
    在源目录下src下创建CM
    akeLists.txt和helloCMake.cpp
    1. mkdir build #创建build文件夹
    2. cd build #进入build文件夹
    3. cmake /tf/src/ #生成makefile和一些依赖文件，用绝对路径进入自己的源目录
    4. cmake --build . #生成可执行文件 .表示存放到当前目录
    5. cmake --install . #将项目生成的库文件、头文件、可执行文件或相关文件等安装到指定位置（系统目录，或发行包目录）
    此时已经在build文件夹中生成了可执行文件，只需在终端运行即可，./main
    ```
## CMake时，什么时候删掉build文件夹，什么时候只需要make clean

    ```s
    当我们更改了CMakeLists.txt后就需要删掉build再重新编译
    1. rm -r build
    2. mkdir build
    3. cd build
    4. cmake ..
    5. cmake --build .
    6. cmake --install .
    ```s
    当源文件发生改变时，只需要make clean再重新编译(cmake --build .)，即可,执行则是./file
    

# DOCKER
- 查看容器使用情况
    ```s
    docker stats
    ```

- 运行容器
    ```
    eg: 
    ==============================
    使用全部GPU (等价于--gpus 0)
    ==============================
    docker run -it --gpus all --name bs_zr -v /home/zhangrui@rampur-hybrid.dland/result_500:/tf/result_500 tensorflow:env bash

    ==============================
    使用指定的GPU： GPU 1 and 2
    ==============================
    docker run -it --gpus '"device=1,2"' --name zr_test -v /home/zhangrui@rampur-hybrid.dland/zr/cudaCode/:/zr/cudaCode/ cuda:env bash 

    ==============================
    使用单个GPU
    ==============================
    docker run -it --gpus 1 --name zr_test -v /home/zhangrui@rampur-hybrid.dland/zr/cudaCode/:/zr/cudaCode/ cuda:env bash 
    ```

- 进入容器
    ```
    eg:

    docker exec -it bs_zr bash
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
    docker commit -a "zhangrui" -m "with cmake" zr_test cuda:env
    ```

- 删除容器
    ```
    eg: docker rm -f zr_test
    ```

- 删除镜像
    ```
    docker rmi <image-id>
    eg: docker rmi python:3.9

- 删除dangling images
    dangling images:既没有标签也没有被容器使用的镜像，表现为<none>:<none>
    使用`docker image prune`删除它们
<br>

# GPU
- 查看GPU使用情况
    ```
    watch -n 1 nvidia-smi
    /*unit: second*/
    ```

- 查看GPU名字
    ```
    lspci | grep vga
    ```

# Markdown
## preview 
use ctrl+K V (in vscode)


# Test
## tiny_cuda_nn 
    ./bench_image_ours ../../data/images/albert.jpg ../../data/config_hash.json

# VScode远程连接
## 内网下载VScode-server
1. 从VScode->Help->About找到如下信息，得到commitID=b3e4e68a0bc097f0ae7907b217c1119af9e03435
    ```
    Version: 1.78.2
    Commit: b3e4e68a0bc097f0ae7907b217c1119af9e03435
    Date: 2023-05-10T14:39:26.248Z
    Electron: 22.5.2
    Chromium: 108.0.5359.215
    Node.js: 16.17.1
    V8: 10.8.168.25-electron.0
    OS: Windows_NT x64 10.0.19044
    Sandboxed: No
    ```
2. 从网站`https://update.code.visualstudio.com/commit:b3e4e68a0bc097f0ae7907b217c1119af9e03435/server-linux-x64/stable` 下载 `vscode-server-linux-x64.tar.gz`。commit:后面的数字由commitID决定

3. 进入~/.vscode-server/bin/，没有上述目录则自行创建。解压`vscode-server-linux-x64.tar.gz`，并将文件夹命名为对应的commitID：
    ```sh
    #:~/.vscode-server/bin$ ls
    vscode-server-linux-x64.tar.gz
    #:~/.vscode-server/bin$ tar -zxf vscode-server-linux-x64.tar.gz
    #:~/.vscode-server/bin$ ls
    vscode-server-linux-x64  vscode-server-linux-x64.tar.gz
    #:~/.vscode-server/bin$ mv ./vscode-server-linux-x64 ./b3e4e68a0bc097f0ae7907b217c1119af9e03435
    #:~/.vscode-server/bin$ ls
    b3e4e68a0bc097f0ae7907b217c1119af9e03435  vscode-server-linux-x64.tar.gz
    ```
4. 完成

## 容器中安装VSCode扩展
直接使用VSIX安装

## ssh直接连接到docker容器
1. 运行容器时为容器指定端口映射
    ```
    docker run -it --gpus '"device=0"' -p 2345:22 --name zr_gpu -v /home/zhangrui@rampur-hybrid.dland/zr/WDM_task/:/tf/WDM_task/ 0b7c1e7aa055 bash
    ```

2. 在容器中开启ssh服务
    - 设置全局代理（暂时）
        ```s
        export http_proxy=http://proxy.protect.rampur-hybrid.osplab:53128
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
    - 重启ssh服务
        ```s
        service ssh restart
        ```
    - 设置root密码
        ```s
        passwd root
        ```

3. ssh连接
    ```s
    ssh -p 2345 root@dtl-2.workstation.rampur-hybrid.dland
    ```
4. Warning: remote host identification has changed!
    需要清除同端口下连接上一个容器时产生的公钥
    ```
    在powershell中使用：
    ssh-keygen -R [dtl-2.workstation.rampur-hybrid]:2345
    ```

## ns-3配置
 ```
 docker run -it --name ns3_test -v /home/zhangrui@rampur-hybrid.dland/zr/ns-3/:/zr/ns-3/ python:3.9 bash


 // 换源

 ```

 # 解压
 ### tar.gz文件
 ```
 tar -zxvf *.tar.gz
 ```

 ### tar.bz2文件
 ```
 tar -jxvf *.tar.bz2
 ```