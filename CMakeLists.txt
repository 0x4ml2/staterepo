cmake_minimum_required(VERSION 3.15)
project(StateRepo CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(StateRepo main.cpp)

if(MSVC)
    target_compile_options(StateRepo PRIVATE /W3 /utf-8)
    target_link_options(StateRepo PRIVATE
        "/MANIFESTUAC:level='requireAdministrator'"
        "/MANIFESTUAC:uiAccess='false'"
        "/SUBSYSTEM:CONSOLE")
endif()

target_link_libraries(StateRepo PRIVATE advapi32 shell32 wevtapi shlwapi ole32 user32)
