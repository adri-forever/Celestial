cmake_minimum_required(VERSION 3.16)

project(Celestial VERSION 1.0 LANGUAGES C CXX)

function(check_submodule PATH EXPECTED_FILE NAME)
    if (NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/${PATH}/${EXPECTED_FILE}")
        message(FATAL_ERROR
            "${NAME} submodule is missing\n"
            "To fix, run: git submodule update --init --recursive"
        )
    endif()
endfunction()

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)


# --- CHECK SUBMODULES
check_submodule("thirdparty/SDL" "CMakeLists.txt" "SDL")
check_submodule("thirdparty/SDL_ttf" "CMakeLists.txt" "SDL_ttf")
check_submodule("thirdparty/SDL_image" "CMakeLists.txt" "SDL_image")
check_submodule("thirdparty/SDL_mixer" "CMakeLists.txt" "SDL_mixer")
check_submodule("thirdparty/SDL_net" "CMakeLists.txt" "SDL_net")
check_submodule("thirdparty/glad" "include/glad/glad.h" "GLAD")
check_submodule("thirdparty/glm" "glm/glm.hpp" "GLM")

#  --- SDL3 ---
# Set to build as shared library
set(SDL_SHARED ON CACHE BOOL "" FORCE)
set(SDL_STATIC OFF CACHE BOOL "" FORCE)

# Disable unused
set(SDL_TESTS OFF CACHE BOOL "" FORCE)
set(SDL_EXAMPLES OFF CACHE BOOL "" FORCE)
set(SDL_TEST_LIBRARY OFF CACHE BOOL "" FORCE)

add_subdirectory(thirdparty/SDL  EXCLUDE_FROM_ALL)

# --- SDL3 EXTENSIONS ---
set(SDLIMAGE_VENDORED ON CACHE BOOL "" FORCE)
set(SDLTTF_VENDORED ON CACHE BOOL "" FORCE)
set(SDLMIXER_VENDORED ON CACHE BOOL "" FORCE)

# Disable unused
set(SDLIMAGE_SAMPLES OFF CACHE BOOL "" FORCE)
set(SDLTTF_SAMPLES OFF CACHE BOOL "" FORCE)
set(SDLMIXER_EXAMPLES OFF CACHE BOOL "" FORCE)
set(SDLNET_SAMPLES OFF CACHE BOOL "" FORCE)

# set(SDLMIXER_OPUS OFF CACHE BOOL "" FORCE)
# set(SDLMIXER_VORBIS OFF CACHE BOOL "" FORCE)

set(SDLIMAGE_AVIF OFF CACHE BOOL "" FORCE)

add_subdirectory(thirdparty/SDL_image EXCLUDE_FROM_ALL)
add_subdirectory(thirdparty/SDL_ttf EXCLUDE_FROM_ALL)
add_subdirectory(thirdparty/SDL_net EXCLUDE_FROM_ALL)
add_subdirectory(thirdparty/SDL_mixer EXCLUDE_FROM_ALL)

# --- PROJECT SOURCES ---
# Bad way to link all cpp
file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS "src/*.cpp")

# Add the GL loader
list(APPEND SOURCES "thirdparty/glad/src/glad.c")

add_executable(Celestial ${SOURCES})

target_include_directories( Celestial PRIVATE
    "include"
    "include/utils"
    "thirdparty"
    "thirdparty/glm"
    "thirdparty/glad/include"
    "thirdparty/nlohmann/include"
)

# --- LINKING ---
set(SDL_TARGETS
    SDL3::SDL3
    SDL3_image::SDL3_image
    SDL3_ttf::SDL3_ttf
    SDL3_net::SDL3_net
    SDL3_mixer::SDL3_mixer
)

target_link_libraries(Celestial PRIVATE
    ${SDL_TARGETS}
)

# --- WINDOWS ---
if (WIN32)
    target_link_options( Celestial PRIVATE
        "$<$<CONFIG:Release>:-mwindows>"
        "$<$<CONFIG:Debug>:-mconsole>"
    )

    # Copy DLLs
    foreach(SDL_TARGET IN LISTS SDL_TARGETS)
        add_custom_command(TARGET Celestial POST_BUILD
            COMMAND ${CMAKE_COMMAND} -E copy_if_different
                "$<TARGET_FILE:${SDL_TARGET}>"
                $<TARGET_FILE_DIR:Celestial>
        )
    endforeach()
endif()

# --- ASSETS ---
add_custom_target(copy_assets
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    ${CMAKE_CURRENT_LIST_DIR}/assets
    ${CMAKE_CURRENT_BINARY_DIR}/assets
)
add_dependencies(Celestial copy_assets)