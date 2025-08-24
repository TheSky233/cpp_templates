cmake_minimum_required(VERSION 4.0)
project(cpp_templates)

set(CMAKE_CXX_STANDARD 20)

add_executable(cpp_templates template/dsu.cpp
        template/fenwick_tree.cpp
        template/segment_tree.cpp
        template/tree.cpp
        main.cpp
        main.cpp
)
