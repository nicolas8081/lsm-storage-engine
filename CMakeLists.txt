cmake_minimum_required(VERSION 3.18)
project(my_project)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
FetchContent_Declare(googletest URL https://github.com)

set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)
enable_testing()
add_executable(app_tests tests/sample_test.cpp)
target_link_libraries(app_tests PRIVATE GTest::gtest_main)
