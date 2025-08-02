# Sets the minimum version of CMake required to build the project.
# It's good practice to specify a version that supports the features you use.
cmake_minimum_required(VERSION 3.10)

# Defines the project name and the languages used.
project(UnoTestProject CXX)

# Specifies the C++ standard to be used. C++17 is a modern and common choice.
# This ensures consistency across different compilers and systems.
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# This tells CMake where to look for header files. We are now pointing
# to two separate locations to handle both your include and Uno's internal includes.
# 1. The Uno source root: This allows your file to find `<uno/Uno.hpp>`.
# 2. The 'uno' subdirectory: This allows the compiler to find the internal
#    headers (e.g., "ingredients/...") that are relative to the library's source.
include_directories(/home/linus/Projects/Uno)
include_directories(/home/linus/Projects/Uno/uno)

# This tells CMake where to look for the library file (libuno.a).
# We're pointing to the build directory of the Uno project.
link_directories(/home/linus/Projects/Uno/build)

# Defines the executable target for your project.
# 'hello_uno' is the name of the executable that will be created.
# 'hello_uno.cpp' is the source file to compile.
add_executable(hello_uno hello.cpp)

# Links the executable to the Uno library. The name 'uno' corresponds
# to the library file 'libuno.a' (the 'lib' prefix and '.a' suffix
# are handled automatically by CMake).
target_link_libraries(hello_uno uno)
