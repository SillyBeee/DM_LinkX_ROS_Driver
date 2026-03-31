cmake_minimum_required(VERSION 3.2)
project(APP VERSION 1.0.1)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(SOEM)
include_directories(SOEM/include)

file(GLOB LINKX_SOURCES "Linkx/*.c")
include_directories(Linkx/)

add_executable(app main.cpp ${LINKX_SOURCES})
target_include_directories(app PRIVATE SOEM/include/soem)
target_link_libraries(app soem)