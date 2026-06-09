# 以前的学习内容
## 基础知识
1. GCC(GNU compiler Collection)是由GNU开发的编程语言编译器
2. CMake是C/C++的构建系统生成器，CMake就是一个构建工具，它的主要功能是描述项目结构，表达模块依赖，从而以人类友好的方式表达构建过程步骤编排的需求，我们通过cmake命令（cmake ..）在当前目录下创建了GNU Make构建需要的makefile文件及其依赖，随后利用make命令调用makefile文件中用户指定的命令来进行编译和链接(也可以直接用cmake –build .（在linux下就是执行make命令），cmake也统一了各个平台的编译阶段)。makefile命令中包含了调用gcc去编译某个源文件的命令。makefile在一些简单的工程完成可以人工拿下，但当工程非常大的时候，手写makefile就很麻烦，于是有了cmake（自动生成makefile）
3. CMakelists.txt：CMakelists.txt文件定义了构建什么、如何构建、运行哪些测试以及创建哪些包。该文件对整个项目进行了描述，所有的CMake项目都从源目录下的CMakeLists.txt文件开始，可以把这个文件看作CMake项目文件，其定义构建过程中所有的内容，从源码和构建目标，到测试、打包和自定义任务源外构建：在使用cmake时，创建一个源目录（src），包括CMakelists.txt、.cpp等，而构建目录（build）会自动生成
4. CMake是一套工具，涵盖了从创建构建到生产，以及发布的一切操作。不仅涵盖了从头到尾的流程，还有广泛的平台、工具和语言支持
## 进阶学习
1. 
    ```s
    eg:
    cmake_minimum_reguired(VERSION 3.2) #这应该是CMakeLists.txt文件的第一行.它指定了项目所需的CMake的最低版本.若没有调用此命令,CMake会发出警告
    ```
2. 定义项目：
    ```s
    project(projectName [VERSION major[.minor[.patch[.tweak]]]]
                    [LANGUAGES languageName ..]) #每个CMake项目都应该包含一个project命令,项目名称是必须的,只能是字母、数字、下划线和连字符，projectName是唯一的强制性参数，languageName为项目启用的编程语言,CMake将默认为c和cxx
    ```
3. 可执行文件：
   ```s
   add_executatble(targetName source1 [source2 …]) #此命令告诉CMake为一组源文件（source1 [source2 …]）创建一个可执行文件targetName。如果在多个add_executable()命令中使用相同的名称,CMake将失败并显示错误信息
   ```

4. 定义库：
    ```s
    add_library(targetName [STATIC | SHARED |MODULE]
            [EXCLUDE_FROM_ALL]
            source1 [source2 …]) #对于许多大型项目,创建和使用库也是保持项目可管理性的关键.添加一个从source列表列出的文件构建而来的目标名为tragetName的库
    ```
5. 目标连接：
    ```s
    target_link_libraries(targetName 
    <PRIVATE|PUBLIC|INTERFACE item1 [item2 ...] 
    <PRIVATE|PUBLIC|INTERFACE [ item3 [item4 ...]]
    ... ) # PRIVATE私有依赖项指定A库自己使用B库;PUBLIC公共依赖关系指定A库不仅在内部使用B库, 其他任何使用A库的目标也会依赖 B库;
    eg：
        add_library(collector src1.cpp) 
        add_library(algo src2.cpp) 
        add_library(engine src3.cpp) 
        add_library(ui src4.cpp) 
        add_executable(myApp main.cpp) 
        target_link_libraries(collector PUBLIC ui PRIVATE algo engine ) 
        target_link_libraries(myApp PRIVATE collector)
        #ui库PUBLIC链接到collector,collector私有链接到myAPP,但myAPP还是链接到了ui
    ```
6. 基本变量：
    * 创建变量
    ```s
    //变量最终解释为字符串
    eg:
        set(myVar a b c) # myVar = "a;b;c" 
        set(myVar a;b;c) # myVar = "a;b;c" 
        set(myVar "a b c") # myVar = "a b c" ，值内有空格的话需要用引号
        set(myVar a b;c) # myVar = "a;b;c" 
        set(myVar a "b c") # myVar = "a;b c"
    ```
    * 获取变量
    ```s
    //变量的值通过$(myvar)获得.Make在使用变量之前不需要定义变量,使用未定义的变量只会替换一个空字符串,而不会出现错误或警告
    eg:
        set(foo ab) # foo = "ab" 
        set(bar ${foo}cd) # bar = "abcd" 
        set(baz ${foo} cd) # baz = "ab;cd" 
        set(myVar ba) # myVar = "ba" 
        set(big "${${myVar}r}ef") # big = "${bar}ef" = "abcdef" 
        set(${foo} xyz) # ab = "xyz" 
        set(bar ${notSetVar}) # bar = "",不会报错,之间出现空字符串
    ```
7. 缓存变量：
    ```s
    set(varName value… CACHE type “docstring” [FORCE]) #当CACHE关键字出现时,set()命令将其当作一个名为varName的缓存变量,而不是普通的变量.type=BOOL | FLERPATH | PATH | STRING | INTERGAL
    eg:
        message()<=>printf()
        message(“length = ${len}”)
    ```
8. 列表：
    ```s
    list(LENGTH listVar outVar) #LENGTH为执行参数,也可以是APPEND INSERT,listVar是要操作的列表,outVar为输出变量 
    ```
9. 数学表达式：
    ```s
    //CMake提供了math()命令来执行基本的数学函数
    Math(EXPR outVar mathExpr) #第一个参数必须使用EXPR,而mathExpr定义要计算的表达式,结构将存储在outVar中
    eg:
        set(x 3)
        set(y 7)
        math(EXPR z “($({x}+${y}) / 2”)
        message(“result = ${z}”)
    ```

 




