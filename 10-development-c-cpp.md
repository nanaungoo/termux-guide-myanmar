# 10 — C/C++ Development

> **Level:** Intermediate | **Termux**

## Clang Installation

```bash
# Clang compiler install
pkg install clang

# Build tools
pkg install build-essential
pkg install make cmake

# Version ကြည့်ရန်
clang --version
gcc --version
```

## Compiling C Programs

### Basic Compilation
```bash
# Single file
clang hello.c -o hello
./hello

# With warnings
clang -Wall -Wextra hello.c -o hello

# With optimization
clang -O2 hello.c -o hello

# Debug build
clang -g hello.c -o hello
```

### Hello World
```c
// hello.c
#include <stdio.h>

int main() {
    printf("Hello from Termux!\n");
    return 0;
}
```

```bash
clang hello.c -o hello
./hello
```

## Compiling C++ Programs

```bash
# C++ compilation
clang++ hello.cpp -o hello

# With C++17 standard
clang++ -std=c++17 hello.cpp -o hello

# With libraries
clang++ main.cpp -lpthread -o main
```

### C++ Hello World
```cpp
// hello.cpp
#include <iostream>
#include <string>

int main() {
    std::string name = "Termux";
    std::cout << "Hello from " << name << "!" << std::endl;
    return 0;
}
```

## Makefile

### Basic Makefile
```makefile
CC = clang
CXX = clang++
CFLAGS = -Wall -Wextra -O2
CXXFLAGS = -Wall -Wextra -O2 -std=c++17

all: program

program: main.o utils.o
	$(CXX) $(CXXFLAGS) -o program main.o utils.o

main.o: main.cpp
	$(CXX) $(CXXFLAGS) -c main.cpp

utils.o: utils.cpp
	$(CXX) $(CXXFLAGS) -c utils.cpp

clean:
	rm -f *.o program
```

### Make Commands
```bash
make                    # Build default target
make clean              # Clean build
make all                # Build all
make -j4                # Parallel build
```

## CMake

### CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.10)
project(MyProject)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(main main.cpp utils.cpp)
target_link_libraries(main pthread)
```

### Build with CMake
```bash
mkdir build && cd build
cmake ..
make
./main
```

### CMake Install
```bash
cmake --build . --target install
```

## Libraries

### Static Libraries
```bash
# Create static library
clang -c utils.c
ar rcs libutils.a utils.o

# Link
clang main.c -L. -lutils -o main
```

### Shared Libraries
```bash
# Create shared library
clang -shared -fPIC -o libutils.so utils.c

# Link
clang main.c -L. -lutils -o main
export LD_LIBRARY_PATH=.:$LD_LIBRARY_PATH
./main
```

### pkg-config
```bash
pkg install pkg-config
pkg-config --cflags --libs openssl
```

## Common Libraries

### Install Libraries
```bash
# OpenSSL
pkg install openssl

# libcurl
pkg install libcurl

# SQLite
pkg install libsqlite

# zlib
pkg install zlib

# libffi
pkg install libffi

# BLAS/LAPACK
pkg install libopenblas
```

### Using Libraries
```bash
# OpenSSL example
clang main.c -lssl -lcrypto -o main

# curl example
clang main.c -lcurl -o main

# SQLite example
clang main.c -lsqlite3 -o main
```

## Debugging

### GDB
```bash
pkg install gdb
clang -g program.c -o program
gdb ./program
```

### GDB Commands
```
(gdb) run                 # Run program
(gdb) break main          # Set breakpoint
(gdb) next                # Next line
(gdb) step                # Step into
(gdb) print var           # Print variable
(gdb) backtrace           # Stack trace
(gdb) quit                # Exit
```

### Valgrind (Memory Debugging)
```bash
# Note: Valgrind may not work on all Termux architectures
valgrind --leak-check=full ./program
```

## Cross-Compilation

### Android NDK
```bash
# For Android-specific builds
# NDK ကို manually setup ရန်
export NDK=$HOME/android-ndk
export TOOLCHAIN=$NDK/toolchains/llvm/prebuilt/linux-x86_64
```

## C++ Features

### STL Usage
```cpp
#include <vector>
#include <map>
#include <algorithm>
#include <memory>

int main() {
    std::vector<int> nums = {3, 1, 4, 1, 5};
    std::sort(nums.begin(), nums.end());
    
    std::map<std::string, int> scores;
    scores["Alice"] = 95;
    
    auto ptr = std::make_unique<int>(42);
    return 0;
}
```

### Smart Pointers
```cpp
#include <memory>

class MyClass {
public:
    void doSomething() {}
};

int main() {
    auto ptr = std::make_unique<MyClass>();
    ptr->doSomething();
    return 0;
}
```

## Build Systems Comparison

| Tool | Use Case |
|------|----------|
| make | Simple projects |
| CMake | Cross-platform projects |
| Meson | Modern alternative |
| Bazel | Large projects |

## Tips

1. **Warnings** — `-Wall -Wextra` ကို အမြဲသုံးပါ
2. **Optimization** — Production `-O2`, Debug `-g`
3. **Libraries** — `pkg-config` ဖြင့် flags ရှာပါ
4. **CMake** — Complex projects အတွက် CMake သုံးပါ
5. **Debug** — GDB ဖြင့် debug ပါ

## Next
→ [11 — Rust & Go Development](11-development-rust-go.md)
