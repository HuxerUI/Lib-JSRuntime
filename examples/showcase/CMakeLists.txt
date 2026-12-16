cmake_minimum_required(VERSION 3.20)

# CMake initializes Apple deployment defaults during the first project() call.
# Explicit settings and toolchains retain ownership of their target platform.
if (CMAKE_HOST_APPLE AND (NOT CMAKE_SYSTEM_NAME OR CMAKE_SYSTEM_NAME STREQUAL "Darwin")
        AND NOT CMAKE_TOOLCHAIN_FILE AND "$ENV{CMAKE_TOOLCHAIN_FILE}" STREQUAL ""
        AND NOT DEFINED CMAKE_OSX_DEPLOYMENT_TARGET AND "$ENV{MACOSX_DEPLOYMENT_TARGET}" STREQUAL "")
    set(CMAKE_OSX_DEPLOYMENT_TARGET "12.0" CACHE STRING "Minimum macOS deployment target")
endif ()

project(huxerui_tsx_showcase VERSION 0.1.0 LANGUAGES NONE)

include("${CMAKE_CURRENT_SOURCE_DIR}/HuxerUIProject.cmake")

huxerui_add_app(huxerui_tsx_showcase
        SOURCES
            src/main.cpp
        BUNDLE_NAME "Lib-JSRuntime Showcase"
        BUNDLE_IDENTIFIER "org.huxerui.lib.jsruntime.showcase"
)

huxerui_configure_project_app(huxerui_tsx_showcase)

huxerui_use_library(huxerui_tsx_showcase
        TARGET HuxerUI::TSX
        PATH "${CMAKE_CURRENT_SOURCE_DIR}/../.."
)

if (HUXERUI_LIBRARY_GRAPH_ONLY)
    return()
endif ()

include("${CMAKE_CURRENT_SOURCE_DIR}/../../cmake/HuxerUITsx.cmake")

set(HUXERUI_TSX_SHOWCASE_ESBUILD "" CACHE FILEPATH
        "esbuild binary for the TSX showcase (defaults to the vendored binary)")
if (NOT HUXERUI_TSX_SHOWCASE_ESBUILD AND DEFINED ENV{HUXERUI_ESBUILD})
    set(HUXERUI_TSX_SHOWCASE_ESBUILD "$ENV{HUXERUI_ESBUILD}")
endif ()
if (NOT HUXERUI_TSX_SHOWCASE_ESBUILD)
    set(HUXERUI_TSX_SHOWCASE_ESBUILD "${HUXERUI_TSX_ESBUILD}")
endif ()
if (NOT HUXERUI_TSX_SHOWCASE_ESBUILD)
    find_program(HUXERUI_TSX_SHOWCASE_ESBUILD esbuild)
endif ()
if (NOT HUXERUI_TSX_SHOWCASE_ESBUILD)
    _huxerui_tsx_vendored_esbuild(HUXERUI_TSX_SHOWCASE_ESBUILD)
endif ()
if (NOT HUXERUI_TSX_SHOWCASE_ESBUILD)
    message(FATAL_ERROR
            "The TSX showcase needs esbuild. Set HUXERUI_TSX_SHOWCASE_ESBUILD or add a "
            "vendored binary under third_party/esbuild/.")
endif ()
get_filename_component(HUXERUI_TSX_SHOWCASE_ESBUILD
        "${HUXERUI_TSX_SHOWCASE_ESBUILD}" ABSOLUTE
        BASE_DIR "${CMAKE_CURRENT_SOURCE_DIR}")

set(HUXERUI_TSX_SHOWCASE_ENTRY "${CMAKE_CURRENT_SOURCE_DIR}/src/App.tsx")
set(HUXERUI_TSX_SHOWCASE_BUNDLE "${CMAKE_CURRENT_BINARY_DIR}/app.js")

huxerui_tsx_bundle("${HUXERUI_TSX_SHOWCASE_BUNDLE}"
        ENTRY "${HUXERUI_TSX_SHOWCASE_ENTRY}"
        ESBUILD "${HUXERUI_TSX_SHOWCASE_ESBUILD}"
)

add_custom_target(huxerui_tsx_showcase_bundle
        DEPENDS "${HUXERUI_TSX_SHOWCASE_BUNDLE}"
)
add_dependencies(huxerui_tsx_showcase huxerui_tsx_showcase_bundle)

target_compile_definitions(huxerui_tsx_showcase PRIVATE
        HUXERUI_TSX_BUNDLE_PATH="${HUXERUI_TSX_SHOWCASE_BUNDLE}"
)

# Separate watcher target. esbuild rebuilds app.js on every TSX save; the app
# reloads the layout when the file stamp changes.
add_custom_target(tsx_showcase_watch
        COMMAND "${HUXERUI_TSX_SHOWCASE_ESBUILD}"
            "${HUXERUI_TSX_SHOWCASE_ENTRY}"
            --bundle
            --format=esm
            --platform=neutral
            --jsx=automatic
            --jsx-import-source=@huxerui/tsx
            --target=es2020
            "--outfile=${HUXERUI_TSX_SHOWCASE_BUNDLE}"
            --log-level=warning
            "--external:@huxerui/tsx"
            "--external:@huxerui/tsx/jsx-runtime"
            --sourcemap=inline
            --sources-content=false
            --watch=forever
        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
        COMMENT "Watching App.tsx with esbuild (Ctrl+C to stop)"
        USES_TERMINAL
)

# One-command debug session: starts the esbuild watcher and the native app
# together. Ctrl+C stops both. The app reloads the layout after each rebuild.
set(HUXERUI_TSX_SHOWCASE_DEV_TOOL
        "${CMAKE_CURRENT_SOURCE_DIR}/../../tools/huxerui-tsx-dev.sh")

add_custom_target(tsx_showcase
        COMMAND "${HUXERUI_TSX_SHOWCASE_DEV_TOOL}"
            --entry "${HUXERUI_TSX_SHOWCASE_ENTRY}"
            --out "${HUXERUI_TSX_SHOWCASE_BUNDLE}"
            --app "$<TARGET_FILE:huxerui_tsx_showcase>"
            --esbuild "${HUXERUI_TSX_SHOWCASE_ESBUILD}"
        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
        DEPENDS huxerui_tsx_showcase
        COMMENT "Starting TSX showcase (app + esbuild watcher; Ctrl+C stops both)"
        USES_TERMINAL
)
