cmake_minimum_required(VERSION 3.20)
project(glsl_opengl_vscode CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)

# ---- GLFW ----
FetchContent_Declare(
  glfw
  GIT_REPOSITORY https://github.com/glfw/glfw.git
  GIT_TAG        latest
)
FetchContent_MakeAvailable(glfw)

# ---- GLAD (OpenGL loader) ----
FetchContent_Declare(
  glad
  GIT_REPOSITORY https://github.com/Dav1dde/glad.git
  GIT_TAG        v0.1.36
)
FetchContent_MakeAvailable(glad)

add_executable(app src/main.cpp)
target_link_libraries(app PRIVATE glfw glad)

# On macOS, link Cocoa/OpenGL frameworks automatically via glad/glfw.
# Copy shaders next to the executable for easy runtime loading:
add_custom_command(TARGET app POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E copy_directory
          ${CMAKE_SOURCE_DIR}/shaders
          $<TARGET_FILE_DIR:app>/shaders)