cmake_minimum_required(VERSION 3.23)

# Compiler must be set BEFORE the project() call
if(NOT CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    message(STATUS "Setting Clang as compiler.")
    set(CMAKE_C_COMPILER clang CACHE STRING "C compiler" FORCE)
    set(CMAKE_CXX_COMPILER clang++ CACHE STRING "C++ compiler" FORCE)
endif()

# On Windows, force Clang to use GNU-style flags instead of MSVC-style (clang-cl)
# This ensures -Wall works instead of requiring /W4
# Linux is unaffected as it already uses GNU-style by default
if(WIN32)
    set(CMAKE_C_COMPILER_FRONTEND_VARIANT "GNU" CACHE STRING "Use GNU-style Clang on Windows" FORCE)
    set(CMAKE_CXX_COMPILER_FRONTEND_VARIANT "GNU" CACHE STRING "Use GNU-style Clang on Windows" FORCE)
endif()

project(vulkan_udemy C CXX)

include(FetchContent)

if(WIN32)

    # Find Windows SDK and MSVC library paths
    # These paths are standard for Visual Studio 2022 installations
    file(GLOB MSVC_LIB_PATHS "C:/Program Files/Microsoft Visual Studio/2022/*/VC/Tools/MSVC/*/lib/x64")
    file(GLOB WINSDK_LIB_PATHS "C:/Program Files (x86)/Windows Kits/10/Lib/*/ucrt/x64")
    file(GLOB WINSDK_UM_PATHS "C:/Program Files (x86)/Windows Kits/10/Lib/*/um/x64")

    if(MSVC_LIB_PATHS)
        list(GET MSVC_LIB_PATHS 0 MSVC_LIB_PATH)
        message(STATUS "Found MSVC libraries at: ${MSVC_LIB_PATH}")
        link_directories(${MSVC_LIB_PATH})
    endif()

    if(WINSDK_LIB_PATHS)
        list(GET WINSDK_LIB_PATHS 0 WINSDK_LIB_PATH)
        message(STATUS "Found Windows SDK UCRT at: ${WINSDK_LIB_PATH}")
        link_directories(${WINSDK_LIB_PATH})
    endif()

    if(WINSDK_UM_PATHS)
        list(GET WINSDK_UM_PATHS 0 WINSDK_UM_PATH)
        message(STATUS "Found Windows SDK UM at: ${WINSDK_UM_PATH}")
        link_directories(${WINSDK_UM_PATH})
    endif()

    message(STATUS "Configuring GNU-style Clang for Windows")
endif()

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)


find_package(Vulkan REQUIRED)


FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG 3.4
)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(glfw)
# Fix GLFW warning flags on Windows with GNU-style Clang
if(WIN32 AND CMAKE_C_COMPILER_FRONTEND_VARIANT STREQUAL "GNU")
    # GLFW adds -Wall which gets incorrectly converted to /clang:-Wall
    # Remove it and let GLFW compile without extra warnings on Windows
    get_target_property(GLFW_C_FLAGS glfw COMPILE_OPTIONS)
    if(GLFW_C_FLAGS)
        list(FILTER GLFW_C_FLAGS EXCLUDE REGEX ".*Wall.*")
        set_target_properties(glfw PROPERTIES COMPILE_OPTIONS "${GLFW_C_FLAGS}")
    endif()
    # Also clear interface compile options if any
    set_target_properties(glfw PROPERTIES INTERFACE_COMPILE_OPTIONS "")
endif()

FetchContent_Declare(
    glm
    GIT_REPOSITORY https://github.com/g-truc/glm.git
    GIT_TAG 0.9.9.8
)
FetchContent_MakeAvailable(glm)

FetchContent_Declare(
    vma
    GIT_REPOSITORY https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator.git
    GIT_TAG v3.1.0
)
FetchContent_MakeAvailable(vma)

FetchContent_Declare(
    stb
    GIT_REPOSITORY https://github.com/nothings/stb.git
    GIT_TAG master
)
FetchContent_MakeAvailable(stb)

FetchContent_Declare(
    fast_gltf
    GIT_REPOSITORY https://github.com/spnda/fastgltf
    GIT_TAG v0.9.0
)
FetchContent_MakeAvailable(fast_gltf)

FetchContent_Declare(
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt
    GIT_TAG 12.0.0
)
FetchContent_MakeAvailable(fmt)

FetchContent_Declare(
    vk-bootstrap
    GIT_REPOSITORY https://github.com/charles-lunarg/vk-bootstrap
    GIT_TAG v1.4.328
)
FetchContent_MakeAvailable(vk-bootstrap)

FetchContent_Declare(
    volk
    GIT_REPOSITORY https://github.com/zeux/volk
    GIT_TAG 1.3.295
)
FetchContent_MakeAvailable(volk)

file(GLOB_RECURSE SOURCES CONFIGURE_DEPENDS "src/*.cpp")

add_executable(vulkan_udemy ${SOURCES})

target_include_directories(vulkan_udemy PRIVATE
    include
    ${vma_SOURCE_DIR}/include
    ${stb_SOURCE_DIR}
)
target_link_libraries(vulkan_udemy PRIVATE glfw glm::glm Vulkan::Vulkan)

target_compile_features(vulkan_udemy PRIVATE cxx_std_23)

# Add cmake command to compile shaders
find_program(GLSLC glslc REQUIRED)
file(GLOB_RECURSE GLSL_SOURCE_FILES
    "shaders/*.frag"
    "shaders/*.vert"
    "shaders/*.comp"
)

foreach(GLSL ${GLSL_SOURCE_FILES})
    get_filename_component(FILE_NAME ${GLSL} NAME)
    set(SPIRV "${PROJECT_SOURCE_DIR}/shaders/${FILE_NAME}.spv")
    add_custom_command(
        OUTPUT ${SPIRV}
        COMMAND ${GLSLC} ${GLSL} -o ${SPIRV}
        DEPENDS ${GLSL}
    )
    list(APPEND SPIRV_BINARY_FILES ${SPIRV})
endforeach(GLSL)

add_custom_target(
    shaders
    DEPENDS ${SPIRV_BINARY_FILES}
)

add_dependencies(vulkan_udemy shaders)
