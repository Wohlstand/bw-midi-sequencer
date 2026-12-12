cmake_minimum_required(VERSION 2.8.12...4.0)

project(TinySoundFontPlay)

add_definitions(-DBW_POINTER_SIZE=${CMAKE_SIZEOF_VOID_P})

add_executable(tsplay
    fluid_seq.cpp
    fluid_play.cpp
)
target_include_directories(tsplay PRIVATE
    ${TinySoundFontPlay_SOURCE_DIR}/../../include
)
target_link_libraries(tsplay SDL2)
