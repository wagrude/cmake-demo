cmake_minimum_required(VERSION 3.10)

project(demo-project)

set(CMAKE_CXX_STANDARD 17)

include_directories(include)

add_executable(
    demo-project
    src/main.cpp
    src/calculator.cpp
)