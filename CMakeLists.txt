cmake_minimum_required(VERSION 3.30)
project(Setup)

set(CMAKE_CXX_STANDARD 20)

add_subdirectory(external/glfw/glfw-3.4)

add_library(glad external/glad/src/glad.c)
target_include_directories(glad PUBLIC external/glad/include)

add_executable(Setup src/main.cpp)

target_include_directories(Setup PRIVATE
external/glad/include
external/glfw/include
)

target_link_libraries(Setup
glfw
glad
opengl32
)
