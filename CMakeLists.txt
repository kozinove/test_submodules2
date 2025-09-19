cmake_minimum_required(VERSION 3.20 FATAL_ERROR)

project(hello)

set(CMAKE_CONFIGURATION_TYPES "Debug;Release" CACHE STRING "Configs" FORCE)
set (CMAKE_CXX_STANDARD 17)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

include("cmake/function.cmake")

add_subdirectory(src)
add_subdirectory(semple)

set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
set(BENCHMARK_ENABLE_TESTING OFF)
set(HAVE_STD_REGEX 0)
set(HAVE_STEADY_CLOCK 0)
set(HAVE_POSIX_REGEX 0)
add_subdirectory("3rdparty/gtest/" EXCLUDE_FROM_ALL)

enable_testing()

add_subdirectory(test_system)