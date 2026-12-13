cmake_minimum_required(VERSION 3.16)
project(web_packager LANGUAGES CXX)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")

# ---- Dependencies ----

# imgui
set(IMGUI_DIR "${CMAKE_CURRENT_SOURCE_DIR}/deps/imgui")
if(NOT EXISTS "${IMGUI_DIR}")
  include(FetchContent)
  FetchContent_Declare(
    imgui
    GIT_REPOSITORY https://github.com/ocornut/imgui.git
    GIT_TAG v1.91.8
  )
  FetchContent_MakeAvailable(imgui)
  set(IMGUI_DIR "${imgui_SOURCE_DIR}")
endif()

# GLFW (cross-platform window + OpenGL context)
set(GLFW_DIR "${CMAKE_CURRENT_SOURCE_DIR}/deps/glfw")
if(NOT EXISTS "${GLFW_DIR}")
  include(FetchContent)
  set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
  set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
  set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
  FetchContent_Declare(
    glfw
    GIT_REPOSITORY https://github.com/glfw/glfw.git
    GIT_TAG 3.4
  )
  FetchContent_MakeAvailable(glfw)
  set(GLFW_DIR "${glfw_SOURCE_DIR}")
endif()

# webview
if(WIN32 OR APPLE OR UNIX)
  include(FetchContent)
  FetchContent_Declare(
    webview
    GIT_REPOSITORY https://github.com/webview/webview.git
    GIT_TAG 0.12.0
  )
  FetchContent_MakeAvailable(webview)
endif()

# ---- Platform-specific setup ----
if(WIN32)
  set(WIN32_GUI_FLAG WIN32)
  set(WEB_PACKAGER_LIBS
    webview::core
    glfw
    opengl32
    d3d11 dxgi dwmapi d3dcompiler
    advapi32 ole32 shell32 shlwapi
    user32 version kernel32 gdi32 winspool
    oleaut32 uuid comdlg32
  )
  set(IMGUI_BACKENDS
    "${IMGUI_DIR}/backends/imgui_impl_glfw.cpp"
    "${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp"
  )
elseif(APPLE)
  find_library(COCOA_LIB Cocoa)
  find_library(IOKIT_LIB IOKit)
  find_library(COREVIDEO_LIB CoreVideo)
  find_library(OPENGL_LIB OpenGL)
  set(WEB_PACKAGER_LIBS
    webview::core
    glfw
    "${COCOA_LIB}" "${IOKIT_LIB}" "${COREVIDEO_LIB}" "${OPENGL_LIB}"
  )
  set(IMGUI_BACKENDS
    "${IMGUI_DIR}/backends/imgui_impl_glfw.cpp"
    "${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp"
  )
elseif(UNIX)
  find_package(X11 REQUIRED)
  set(WEB_PACKAGER_LIBS
    webview::core
    glfw
    "${X11_X11_LIB}"
    GL dl pthread
  )
  set(IMGUI_BACKENDS
    "${IMGUI_DIR}/backends/imgui_impl_glfw.cpp"
    "${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp"
  )
endif()

# ---- Executable ----
add_executable(web_packager ${WIN32_GUI_FLAG}
  src/main.cc
  src/web_packager.cc
  ${IMGUI_BACKENDS}
  "${IMGUI_DIR}/imgui.cpp"
  "${IMGUI_DIR}/imgui_draw.cpp"
  "${IMGUI_DIR}/imgui_tables.cpp"
  "${IMGUI_DIR}/imgui_widgets.cpp"
)
if(WIN32)
  target_sources(web_packager PRIVATE src/app.rc)
endif()

target_compile_definitions(web_packager PRIVATE IMGUI_IMPL_OPENGL_LOADER_GLFW)

target_include_directories(web_packager PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/src"
  "${IMGUI_DIR}"
  "${IMGUI_DIR}/backends"
)

target_link_libraries(web_packager PRIVATE ${WEB_PACKAGER_LIBS})

if(WIN32)
  # SFX 单文件分发（issue #1）：GCC 运行时必须静态链进 exe。
  # 否则 WebPackager_SFX.exe 解压出的 web_packager.exe 会因缺
  # libgcc_s_seh-1.dll / libstdc++-6.dll / libwinpthread-1.dll 无法启动，
  # 双击即弹「由于找不到 libgcc_s_seh-1.dll，无法继续执行代码」。
  # UCRT64 的 g++ 支持 -static-libgcc / -static-libstdc++，但**不认识**
  # -static-libwinpthread（旧 MinGW-w64 才有），加上会让构建直接失败。
  # winpthread 若仍被动态依赖，用 -Wl,-Bstatic -lwinpthread -Wl,-Bdynamic 处理。
  target_link_options(web_packager PRIVATE
    -static-libgcc
    -static-libstdc++
  )
  # libwinpthread 由 glfw/webview 的线程代码引入，UCRT64 没有
  # -static-libwinpthread 开关；用 -Bstatic 只把这一个库切成静态，
  # 紧接 -Bdynamic 恢复，避免把 KERNEL32/d3d11 等系统库也静态化。
  target_link_libraries(web_packager PRIVATE
    -Wl,-Bstatic -lwinpthread -Wl,-Bdynamic
  )
endif()

set_target_properties(web_packager PROPERTIES
  CXX_STANDARD 17
  CXX_STANDARD_REQUIRED ON
)
