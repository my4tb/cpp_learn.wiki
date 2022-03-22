
## 基本语法格式

1. 指令(para1 para2 ...)

    * 参数使用括号
    * 参数之间使用空格或分号分开
    * 指令大小写不敏感，参数、变量大小写敏感

2. 变量

    * `${}`
    * IF语句中直接使用变量名称，不需要`${}`


## 重要指令

1. cmake_minimum_required - 指定CMake的最小版本要求
    * cmake_minimum_required（VERSION, 2.8.3）

2. project - 定义工程名称，并可以指定工程支持的语言
    * project(helloworld) - 指定工程名称为"helloworld"

3. set - 显示的定义变量
    * set(SRC a.cpp b.cpp) - 设置变量`SRC`的值为`a.cpp b.cpp`

4. include_directories - 向工程添加多个特定头文件搜索路径，相当于`g++ -I`
    * include_directories(./include /usr/include/) - 将括号中的两个路径添加到头文件搜索路径

5. link_directories - 向工程添加多个特定库文件搜索路径，相当于`g++ -L`，用法同`include_directories`

6. add_library(libname [SHARED|STATIC|MODULE] src1 src2 ...) - 生成库文件
    * add_library(hello SHARED ${SRC}) - 生成动态库`libhello.so`，动态库名为hello，源文件为步骤3中定义的变量SRC

7. add_compile_options - 添加编译参数
    * add_compile_options(-Wall -std=c++11 -o2) 

8. add_executable - 生成可执行文件
    * add_executable(main main.cpp) - 编译`main.cpp`文件生成可执行文件`main`

9. target_link_libraries - 为编译后的可执行文件链接共享库
    * target_link_libraries(main hello) - 将`hello`动态库文件链接到可执行文件`main`

10. add_subdirectory - 向工程添加存放源文件的子目录，并可以指定中间二进制、目标二进制文件存放的位置
    * add_subdirectory(src) - 添加`src`目录，要确保`src`目录下有`CMakeLists.txt`文件

11. aux_source_directory - 发现一个目录下所有源文件并存储到一个变量中
    * aux_source_directory(. SRC) - 将当前目录下的所有文件存储到变量`SRC`中
    * add_executable(main ${SRC}) - 将`SRC`代表的源代码，生成可执行文件`main`


## CMake编译工程

项目主目录要存在一个`CMakeLists.txt`文件

两种方式设置编译规则：

1. 包含源文件的子文件夹中包含`CMakeLists.txt`文件，在主文件夹中`add_subdirectory`即可
2. 包含源文件的子文件夹中不包含`CMakeLists.txt`文件，子目录编译规则体现在主文件夹中的`CMakeLists.txt`文件

编译流程：

1. 编写`CMakeLists.txt`文件
2. 执行命令`cmake PATH`生成`Makefile`文件；`PATH`指顶层`CMakeLists.txt`所在目录
3. 执行命令`make`开始编译









