cmake_minimum_required(VERSION 3.11)
project(pong)

# Use C++14
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Output directory for executables
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)

# Add SFML (you are including it manually)
add_subdirectory("lib/SFML")
set(SFML_INCS "lib/SFML/include")
link_directories("${CMAKE_BINARY_DIR}/lib/SFML/lib")

# Main executable
add_executable(pong main.cpp)
target_include_directories(pong PRIVATE ${SFML_INCS})
target_link_libraries(pong sfml-graphics)

# Set working directory when running in debugger (F5)
set_target_properties(pong PROPERTIES
    VS_DEBUGGER_WORKING_DIRECTORY "${CMAKE_RUNTIME_OUTPUT_DIRECTORY}"
)

# Automatically copy resources on build
add_custom_target(copy_resources ALL
    COMMAND ${CMAKE_COMMAND} -E copy_directory
    "${PROJECT_SOURCE_DIR}/resources"
    "${CMAKE_RUNTIME_OUTPUT_DIRECTORY}/resources"
)
add_dependencies(pong copy_resources)
