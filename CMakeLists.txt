cmake_minimum_required(VERSION 3.10)
project(easing_functions C)

# Set C standard to C11
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

# Add the library source and include directories
add_library(easing_functions src/easing_functions.c)
target_include_directories(easing_functions PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)

