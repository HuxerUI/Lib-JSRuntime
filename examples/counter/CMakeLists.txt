cmake_minimum_required(VERSION 3.20)

# CMake initializes Apple deployment defaults during the first project() call.
# Explicit settings and toolchains retain ownership of their target platform.
if (CMAKE_HOST_APPLE AND (NOT CMAKE_SYSTEM_NAME OR CMAKE_SYSTEM_NAME STREQUAL "Darwin")
        AND NOT CMAKE_TOOLCHAIN_FILE AND "$ENV{CMAKE_TOOLCHAIN_FILE}" STREQUAL ""
        AND NOT DEFINED CMAKE_OSX_DEPLOYMENT_TARGET AND "$ENV{MACOSX_DEPLOYMENT_TARGET}" STREQUAL "")
    set(CMAKE_OSX_DEPLOYMENT_TARGET "12.0" CACHE STRING "Minimum macOS deployment target")
endif ()

project(huxerui_tsx_counter VERSION 0.1.0 LANGUAGES NONE)

include("${CMAKE_CURRENT_SOURCE_DIR}/HuxerUIProject.cmake")

huxerui_add_app(huxerui_tsx_counter
        SOURCES
            src/main.cpp
        BUNDLE_NAME "Lib-JSRuntime Counter"
        BUNDLE_IDENTIFIER "org.huxerui.lib.jsruntime.counter"
)

huxerui_configure_project_app(huxerui_tsx_counter)

huxerui_use_library(huxerui_tsx_counter
        TARGET HuxerUI::TSX
        PATH "${CMAKE_CURRENT_SOURCE_DIR}/../.."
)

if (HUXERUI_LIBRARY_GRAPH_ONLY)
    return()
endif ()

include("${CMAKE_CURRENT_SOURCE_DIR}/../../cmake/HuxerUITsx.cmake")

set(HUXERUI_TSX_COUNTER_BUNDLE "${CMAKE_CURRENT_BINARY_DIR}/app.js")
huxerui_tsx_bundle("${HUXERUI_TSX_COUNTER_BUNDLE}"
        ENTRY "${CMAKE_CURRENT_SOURCE_DIR}/src/App.tsx"
)
set(HUXERUI_TSX_COUNTER_HEADER "${CMAKE_CURRENT_BINARY_DIR}/app_bundle.h")
huxerui_tsx_embed_header("${HUXERUI_TSX_COUNTER_HEADER}"
        "${HUXERUI_TSX_COUNTER_BUNDLE}"
        NAMESPACE counter
)

target_sources(huxerui_tsx_counter PRIVATE
        "${HUXERUI_TSX_COUNTER_BUNDLE}"
        "${HUXERUI_TSX_COUNTER_HEADER}"
)
target_include_directories(huxerui_tsx_counter PRIVATE "${CMAKE_CURRENT_BINARY_DIR}")
