cmake_minimum_required(VERSION 3.20)
project(PysicD LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

enable_testing()

# SFML se instaló en modo estático (libsfml-*-s.a): hay que avisarlo ANTES de find_package
set(SFML_STATIC_LIBRARIES TRUE)
find_package(SFML 3 COMPONENTS Graphics REQUIRED)

# ---------------------------------------------------------------------------
# Librerías (una por capa; las flechas de dependencia van en un solo sentido)
#   math <- physics <- scenes
#                   <- render (+ SFML)
# ---------------------------------------------------------------------------

# math: solo cabeceras. Todas las rutas de include parten de src/
add_library(pysicd_math INTERFACE)
target_include_directories(pysicd_math INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}/src)

# physics: núcleo del motor, sin SFML
add_library(pysicd_physics STATIC
    src/physics/RigidBody.cpp
    src/physics/World.cpp
    src/physics/Integrator.cpp
    src/physics/CollisionDetector.cpp
    src/physics/CollisionResolver.cpp
)
target_link_libraries(pysicd_physics PUBLIC pysicd_math)

# scenes: construcción de escenas, sin SFML
add_library(pysicd_scenes STATIC src/scenes/Scenes.cpp)
target_link_libraries(pysicd_scenes PUBLIC pysicd_physics)

# render: única capa que conoce SFML
add_library(pysicd_render STATIC src/render/Renderer.cpp)
target_link_libraries(pysicd_render PUBLIC pysicd_physics SFML::Graphics)

# ---------------------------------------------------------------------------
# Ejecutables
# ---------------------------------------------------------------------------

# Principal del PoC: loop con acumulador, entrada, escenas y limpieza
add_executable(pysicd app/Main3.cpp)
target_link_libraries(pysicd PRIVATE pysicd_render pysicd_scenes)
set_target_properties(pysicd PROPERTIES WIN32_EXECUTABLE ON)

if(MINGW)
    target_link_options(pysicd PRIVATE -static -static-libgcc -static-libstdc++)
endif()

# Demos visuales de las primeras pruebas
add_executable(pysicd_caida demos/Main.cpp)
target_link_libraries(pysicd_caida PRIVATE pysicd_render)

add_executable(pysicd_escenas demos/Main2.cpp)
target_link_libraries(pysicd_escenas PRIVATE pysicd_render)

# Pruebas numéricas: solo physics, sin SFML
add_executable(pysicd_tests tests/Test.cpp)
target_link_libraries(pysicd_tests PRIVATE pysicd_physics)
add_test(NAME fisica COMMAND pysicd_tests)

# ---------------------------------------------------------------------------
# Avisos del compilador (pysicd_math no compila nada, no va en la lista)
# ---------------------------------------------------------------------------
set(PYSICD_TARGETS
    pysicd_physics pysicd_scenes pysicd_render
    pysicd pysicd_caida pysicd_escenas pysicd_tests
)

if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    foreach(t IN LISTS PYSICD_TARGETS)
        target_compile_options(${t} PRIVATE -Wall -Wextra)
    endforeach()
endif()

if(MINGW)
    target_link_options(pysicd PRIVATE -static -static-libgcc -static-libstdc++)
endif()