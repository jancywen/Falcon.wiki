
终端编译执行 `cpp` 文件

    g++ xxx.cpp  -I 头文件路径 -L 库文件路径 -l 动态链接库

    $ cd /xxxx/xxx
    $ g++ -o <outname> xxx.cpp
    $ ./<outname>


    // 多个文件编译
    g++ -g xxx.cpp xxx.cpp -o out


---------

### 配置环境

1. 下载安装 [Visual Studio Code](https://code.visualstudio.com/)

2. vscode 安装 C++ 扩展

3. 安装 [MySQL](https://dev.mysql.com/downloads/)

4. 安装 [mysql-connector-c++](https://dev.mysql.com/downloads/)

5. 安装 [boost](https://www.jianshu.com/p/17a5de915a55) 

    brew install boost --c++11 


参考 

[关于VScode中使用C++语言调用第三方库的方法](https://blog.csdn.net/Wannna/article/details/105109375)

[MAC下 VScode 运行 调试OpenCV 配置（完美解决）](https://blog.csdn.net/qq_22073849/article/details/88893201)

[ 在MacOS X中使用c ++ 11和已编译的Boost库难题](https://www.coder.work/article/118752)