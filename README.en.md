# CppTimer

C++ timer library based on [Boost.Asio](https://www.boost.org/doc/libs/release/libs/asio/)

## Software Architecture

This library provides a timer implementation based on Boost.Asio, supporting periodic callback functions.

## Installation

### Prerequisites

- C++11 or higher
- Boost library (including Asio and Thread components)

### Build

```bash
mkdir build
cd build
cmake ..
make
```

## Usage

### Basic Usage

```cpp
#include "timer.hpp"

void myCallback() {
    // Perform your periodic task here
}

int main() {
    // Create a timer: call myCallback every 1000 milliseconds
    CppTimer timer(1000, myCallback);
    timer.start();
    
    // Wait for the timer to run...
    return 0;
}
```

For more examples, see [sample.cpp](sample.cpp).

## Contributing

1. Fork the repository
2. Create Feat_xxx branch
3. Commit your code
4. Create Pull Request

## Other Languages

- [中文](README.md)
