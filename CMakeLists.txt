cmake_minimum_required(VERSION 4.2)

project(MatEngine LANGUAGES C CXX)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(glfw3 3.5 REQUIRED)
find_package(OpenGL REQUIRED)

add_library(glad STATIC
    external/glad/src/gl.c
)

target_include_directories(glad PUBLIC
    external/glad/include
)

add_executable(MatEngine
    src/main.cpp
)

target_link_libraries(MatEngine
    PRIVATE
    glfw
    glad
    OpenGL::GL
)