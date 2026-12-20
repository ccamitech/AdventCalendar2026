cmake_minimum_required(VERSION 3.14)
project(AdventWordle2026 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(raylib QUIET)
if (NOT raylib_FOUND)
    include(FetchContent)
    FetchContent_Declare(
        raylib
        GIT_REPOSITORY https://github.com/raysan5/raylib.git
        GIT_TAG 5.5
        GIT_SHALLOW TRUE
    )
    set(BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(raylib)
endif()

add_executable(main main.cpp)
target_link_libraries(main PRIVATE raylib)

set(ASSETS words.txt allowedwords.txt homescreen.jpg check.jpg)
foreach(asset ${ASSETS})
    configure_file(${CMAKE_SOURCE_DIR}/${asset} ${CMAKE_BINARY_DIR}/${asset} COPYONLY)
endforeach()