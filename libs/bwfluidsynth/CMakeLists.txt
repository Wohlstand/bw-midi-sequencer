cmake_minimum_required(VERSION 2.8.12...4.0)

project(BWFluidPlay)

include(GNUInstallDirs)

set(CMAKE_MODULE_PATH "${CMAKE_MODULE_PATH};${CMAKE_CURRENT_SOURCE_DIR}/cmake")

find_package(FluidSynth REQUIRED)

add_definitions(-DBW_POINTER_SIZE=${CMAKE_SIZEOF_VOID_P})

add_library(bwfluidplay STATIC
    fluid_seq.h
    fluid_seq.cpp
)

target_include_directories(bwfluidplay PRIVATE
    ${FluidSynth_INCLUDE_DIRS}
    ${BWFluidPlay_SOURCE_DIR}/../../include
)

install(
    FILES
        fluid_seq.h
    DESTINATION
        "${CMAKE_INSTALL_INCLUDEDIR}"
)

install(
    TARGETS
        bwfluidplay
    EXPORT
        bwFluidPlayStaticTargets
    RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
    LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
    ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
)

option(BUILD_DEMO "Build demo executable" OFF)
if(BUILD_DEMO)
    find_package(SDL2 REQUIRED)
    add_executable(fplay fluid_play.cpp)
    target_link_libraries(fplay PRIVATE bwfluidplay fluidsynth SDL2::SDL2main SDL2::SDL2 ${FluidSynth_LIBRARIES})
endif()
