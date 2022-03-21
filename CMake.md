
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











