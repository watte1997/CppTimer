# CppTimer

C++ timer library based on [Boost.Asio](https://www.boost.org/doc/libs/release/libs/asio/)

## 软件架构

该库提供了一个基于 Boost.Asio 的定时器实现，支持周期性回调函数。

## 安装教程

### 前置条件

- C++11 或更高版本
- Boost 库（包含 Asio 和 Thread 组件）

### 编译

```bash
mkdir build
cd build
cmake ..
make
```

## 使用说明

### 基本用法

```cpp
#include "timer.hpp"

void myCallback() {
    // 在此处执行周期性任务
}

int main() {
    // 创建定时器：每 1000 毫秒执行一次 myCallback
    CppTimer timer(1000, myCallback);
    timer.start();
    
    // 等待定时器运行...
    return 0;
}
```

更多示例请参考 [sample.cpp](sample.cpp)。

## 参与贡献

1. Fork 本仓库
2. 新建 Feat_xxx 分支
3. 提交代码
4. 新建 Pull Request

## 其他语言

- [English](README.en.md)
