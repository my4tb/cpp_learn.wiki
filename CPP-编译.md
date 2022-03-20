## cpp编译过程

`GCC`是一款支持编译`Golang`、`Objective-C`等语言的编译器

实际使用中
* 使用`gcc指令编译`C`代码
* 使用`g++`指令编译`CPP`代码
    * 编译`cpp`文件生成可执行文件：`g++ xxx.cpp -o xxx`

1. 编译，形成目标代码/文件。目标代码是编译器的输出结果，常见扩展名为`.o`或`.obj`
    * 预处理    `.i`文件
    * 编译      `.s`文件
    * 汇编      `.o`文件
2. 链接
    * 将目标代码和cpp函数库连接
    * 生成可执行文件
3. 执行

## g++重要编译参数

1. `-g` 产生能被`GNU`调试器`GDB`使用的调试信息从而调试程序
    * `g++ -g xxx.cpp`

2. `-O[n]` 优化源代码，该选项会使编译速度降低，但提升代码的执行速度
    * `-O0`，表示不做优化
    * `-O`、`-O1`，同时减小代码的长度和执行时间
    * `-O2`，`-O1`基础上再进行一些指令调整等
    * `-O3`，包括循环展开和其它一些与处理相关的优化工作
    * 使用，`g++ -O2 xxx.cpp`

3. `-l(link)`、`-L(location)` 分别指定链接的库文件、库文件路径
    * 指定库文件在如下三个目录中，使用`-l`:
        * `/lib`
        * `/usr/lib`
        * `usr/local/lib`
        * 链接`glog`库：`g++ -lglog xxx.cpp`
    * 指定库文件不在上述三个目录中，使用`-L`:
        * 链接目录`/home/my4tb/`下的`glog`库：`g++ -L/home/my4tb/ -lglog xxx.cpp`

4. `-I(include)` 指定头文件搜索目录
    * 一般来说，`/usr/include`目录是不用指定的，若不在这个目录中则需要`-I`指定
    * 指定头文件位置：`g++ -I/myinclude xxx.cpp`

5. `-Wall` 打印警告信息

6. `-w` 关闭警告信息

7. `-std=c++11` 设置编译标准

8. `g++ xxx.cpp -o xxx` 指定编译后输出文件名为`xxx`

9. `g++ -c` 只编译不链接生成`xxx.o`文件

10. `-D` 定义宏，demo：

    ```cpp
    #include <iostream>

    using namespace std;

    int main() {
        // 定义宏DEBUG
        #ifdef DEBUG
            cout << "DEBUG - hello world" << endl;
        #endif
        cout << "in" << endl;
    }
    ```

    对于上述cpp文件，使用编译命令`g++ -DDEBUG cpp.cc -o cpp`后得到可执行文件`cpp`

    运行cpp文件即可输出：

        `DEBUG - hello world`

        `in`


## DEMO - 编译

目录结构 `tree .`:

```shell
.
├── include
│   └── swap.h
├── main.cpp
└── src
    └── swap.cpp
```

main.cpp:
```cpp
#include "iostream"

using namespace std;

int main() {
    int a = 0;
    int b = 1;
    cout << "before change, a is " << a << ", b is " << b << "..." << endl;
    swap(a, b);
    cout << "after change, a is " << a << ", b is " << b << "..." << endl;
    return 0;
}
```

swap.cpp:
```cpp
#include "swap.h"

void swap(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}
```

编译命令：`g++ main.cpp src/swap.cpp -Iinclude -o main`，生成可执行文件`main`

执行`.main`：

```shell
before change, a is 0, b is 1...
after change, a is 1, b is 0...
```
    
## 生成库文件并编译

目录结构 `tree .`:

```shell
.
├── include
│   └── swap.h
├── main.cpp
└── src
    └── swap.cpp
```

### 静态库

静态库的本质是汇编文件`xxx.o`的归档得到的`xxx.a`文件

1. 生成`./src/swap.cpp`的汇编文件`swap.o`
    * `g++ swap.cpp -c -I../include`

2. 归档生成静态库文件`libswap.a`文件，此时库名为`swap`，即为库文件名去掉前缀`lib`和后缀`.a`的结果
    * `ar rs libswap.a swap.o`

3. 编译`main.cpp`并链接`swap`库
    * `g++ main.cpp -lswap -Lsrc -Iinclude -o main`

### 动态库

1. 生成`./src/swap.cpp`的汇编文件`swap.so`
    * `g++ swap.cpp --shared -I../include -fPIC -o libswap.so`
    * 上面命令也可以拆分：
        * 编译， `g++ swap.cpp -c -fPIC -I../include`
        * 转动态库，`g++ --shared -o libswap.so swap.o`

2. 编译`main.cpp`并链接`swap`库
    * `g++ main.cpp -lswap -Lsrc -Iinclude -o main`

3. 执行`./main`，会报错：

```shell
dyld[64503]: Library not loaded: libswap.so
  Referenced from: /Users/mengyili/cppPrjs/test/main
  Reason: tried: 'libswap.so' (no such file), '/usr/local/lib/libswap.so' (no such file), '/usr/lib/libswap.so' (no such file), '/Users/mengyili/cppPrjs/test/libswap.so' (no such file), '/usr/local/lib/libswap.so' (no such file), '/usr/lib/libswap.so' (no such file)
[1]    64503 abort      ./main
```

原因是，动态链接并不像静态链接一样把库打包到一起

在执行链接动态库的可执行文件时，需要指定库：`DYLD_LIBRARY_PATH=src ./main`即可



















