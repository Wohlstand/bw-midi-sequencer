cmake_minimum_required(VERSION 2.8.12...4.0)

project(w32MidiPlay)

add_definitions(-DBW_POINTER_SIZE=${CMAKE_SIZEOF_VOID_P})

add_executable(w32playmidi
    w32-playmidi.c
    native_midi_win32_seq.cpp
)

target_include_directories(w32playmidi PRIVATE
    ${w32MidiPlay_SOURCE_DIR}/../../include
)

target_link_libraries(w32playmidi PRIVATE -lwinmm)
if(NOT MSVC)
    target_link_libraries(w32playmidi PRIVATE -lstdc++)
endif()
