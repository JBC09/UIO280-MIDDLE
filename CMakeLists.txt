cmake_minimum_required(VERSION 3.20)
project(UIO280Client)

set(CMAKE_CXX_STANDARD 20)

add_executable(UIO280Client WIN32 main.cpp)
add_definitions(-DUNICODE -D_UNICODE)
