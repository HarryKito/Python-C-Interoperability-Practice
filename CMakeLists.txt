cmake_minimum_required(VERSION 3.27)
project(C_Py)

set(CMAKE_CXX_STANDARD 17)

add_library(C_Py SHARED main.cpp)

# Create result Directory!
    file(MAKE_DIRECTORY ${CMAKE_SOURCE_DIR}/result)

set_target_properties(C_Py
        PROPERTIES
        LIBRARY_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/result"
        LIBRARY_OUTPUT_DIRECTORY_DEBUG "${CMAKE_SOURCE_DIR}/result"
        LIBRARY_OUTPUT_DIRECTORY_RELEASE "${CMAKE_SOURCE_DIR}/result"
        OUTPUT_NAME "mylib"
)
message(STATUS "Library out in: ${CMAKE_SOURCE_DIR}/result")

# Not use with the library!
#add_executable(C_Py main.cpp)