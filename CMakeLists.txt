cmake_minimum_required(VERSION 3.21)
project(CorneliusGameEngine LANGUAGES CXX)

if(NOT WIN32)
    message(FATAL_ERROR "Use a Windows toolchain to build CorneliusGameEngine.")
endif()

set(windows_arch "${CMAKE_CXX_COMPILER_ARCHITECTURE_ID}")
if(NOT windows_arch)
    set(windows_arch "${CMAKE_SYSTEM_PROCESSOR}")
endif()
string(TOLOWER "${windows_arch}" windows_arch)
if(NOT windows_arch MATCHES "^(amd64|x64|x86_64|x86|i[3-6]86)$")
    message(FATAL_ERROR "The bundled SDL2 libraries support only Windows x64 and x86 (got '${windows_arch}').")
endif()

if(CMAKE_SIZEOF_VOID_P EQUAL 8)
    set(sdl_arch x64)
else()
    set(sdl_arch x86)
endif()

set(CMAKE_CXX_EXTENSIONS OFF)
set(engine_dir "${CMAKE_CURRENT_SOURCE_DIR}/CorneliusGameEngine")
set(library_dir "${engine_dir}/Isometric_Engine_Library")
set(sdl_dir "${engine_dir}/External/SDL2")

foreach(lib IN ITEMS SDL2 SDL2_image)
    add_library(SDL2::${lib} SHARED IMPORTED)
    set_target_properties(SDL2::${lib} PROPERTIES
        IMPORTED_IMPLIB "${sdl_dir}/lib/${sdl_arch}/${lib}.lib"
        IMPORTED_LOCATION "${sdl_dir}/lib/${sdl_arch}/${lib}.dll"
        INTERFACE_INCLUDE_DIRECTORIES "${sdl_dir}/include"
    )
endforeach()

add_library(Isometric_Engine_Library STATIC
    "${library_dir}/source/AStarPathfinding.cpp"
    "${library_dir}/source/Application.cpp"
    "${library_dir}/source/Component.cpp"
    "${library_dir}/source/Entity.cpp"
    "${library_dir}/source/InputHandler.cpp"
    "${library_dir}/source/Renderer.cpp"
    "${library_dir}/source/Scene.cpp"
)
target_compile_features(Isometric_Engine_Library PUBLIC cxx_std_20)
target_include_directories(Isometric_Engine_Library PUBLIC "${library_dir}/include")
target_link_libraries(Isometric_Engine_Library PRIVATE SDL2::SDL2 SDL2::SDL2_image)

function(add_isometric_game target project_dir)
    set(game_dir "${engine_dir}/${project_dir}")
    add_executable(${target} "${game_dir}/main.cpp")
    foreach(source IN LISTS ARGN)
        target_sources(${target} PRIVATE "${game_dir}/source/${source}")
    endforeach()
    target_include_directories(${target} PRIVATE "${game_dir}/include")
    target_link_libraries(${target} PRIVATE Isometric_Engine_Library)

    set_target_properties(${target} PROPERTIES
        RUNTIME_OUTPUT_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/bin/${target}"
        VS_DEBUGGER_WORKING_DIRECTORY "$<TARGET_FILE_DIR:${target}>"
    )
    add_custom_command(TARGET ${target} POST_BUILD
        COMMAND "${CMAKE_COMMAND}" -E copy_if_different
            "$<TARGET_RUNTIME_DLLS:${target}>" "$<TARGET_FILE_DIR:${target}>"
        COMMAND "${CMAKE_COMMAND}" -E copy_directory
            "${game_dir}/resources" "$<TARGET_FILE_DIR:${target}>/resources"
        COMMAND_EXPAND_LISTS
        VERBATIM
    )
endfunction()

add_isometric_game(IsometricChessGame IsometricChessGame
    ChessBoard.cpp
    ChessPiece.cpp
    ChessPieceRendererComponent.cpp
    ChessPlayer.cpp
    GameGrid.cpp
    MainChessScene.cpp
)
add_isometric_game(SampleProjectUsingPathfinding IsometricGameProject
    GameGrid.cpp
    IsometricUnitMovementTestScene.cpp
)

set_property(DIRECTORY PROPERTY VS_STARTUP_PROJECT IsometricChessGame)
