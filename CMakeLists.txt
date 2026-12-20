cmake_minimum_required(VERSION 3.15)
project(Santra C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Source files
file(GLOB_RECURSE SRC_FILES src/*.c)

# Include directories
include_directories(include)

# Platform-specific dependencies
if(WIN32)
    # Use vcpkg for dependencies
    if(NOT DEFINED CMAKE_TOOLCHAIN_FILE)
        message(FATAL_ERROR "Please configure CMake with vcpkg toolchain file, e.g. -DCMAKE_TOOLCHAIN_FILE=<path-to-vcpkg>/scripts/buildsystems/vcpkg.cmake")
    endif()
    set(VCPKG_REQUIRED_LIBS SDL2 SDL2_gfx SDL2_image SDL2_ttf curl)
    foreach(pkg ${VCPKG_REQUIRED_LIBS})
        find_package(${pkg} CONFIG REQUIRED)
    endforeach()
    set(THREADS_PREFER_PTHREAD_FLAG ON)
    find_package(Threads REQUIRED)
    set(EXTRA_LIBS SDL2::SDL2 SDL2_gfx::SDL2_gfx SDL2_image::SDL2_image SDL2_ttf::SDL2_ttf
     SDL2::SDL2main CURL::libcurl Threads::Threads)
else()
    # Linux: Use system packages
    find_package(PkgConfig REQUIRED)
    pkg_check_modules(SDL2 REQUIRED sdl2)
    pkg_check_modules(SDL2_GFX REQUIRED SDL2_gfx)
    pkg_check_modules(SDL2_IMAGE REQUIRED SDL2_image)
    pkg_check_modules(SDL2_TTF REQUIRED SDL2_ttf)
    pkg_check_modules(CURL REQUIRED libcurl)
    find_package(Threads REQUIRED)
    include_directories(
        ${SDL2_INCLUDE_DIRS}
        ${SDL2_GFX_INCLUDE_DIRS}
        ${SDL2_IMAGE_INCLUDE_DIRS}
        ${SDL2_TTF_INCLUDE_DIRS}
        ${CURL_INCLUDE_DIRS}
    )
    set(EXTRA_LIBS
        ${SDL2_LIBRARIES}
        ${SDL2_GFX_LIBRARIES}
        ${SDL2_IMAGE_LIBRARIES}
        ${SDL2_TTF_LIBRARIES}
        ${CURL_LIBRARIES}
        Threads::Threads
        m
    )
endif()

add_executable(main ${SRC_FILES})
target_link_libraries(main PRIVATE ${EXTRA_LIBS})
if(WIN32)
 set_property(TARGET main PROPERTY C_STANDARD 11)
 set_property(TARGET main PROPERTY WIN32_EXECUTABLE TRUE)

target_compile_options(main PRIVATE
  $<$<COMPILE_LANG_AND_ID:C,MSVC>:/experimental:c11atomics>
)
else()
target_compile_options(main PRIVATE -Wall -pthread)
endif()


# Convenience target for running
add_custom_target(run
    COMMAND main
    DEPENDS main
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
)

# Clean target (optional, CMake has built-in clean)
add_custom_target(distclean
    COMMAND ${CMAKE_COMMAND} --build . --target clean
    COMMAND ${CMAKE_COMMAND} -E rm -f main
    WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
)
