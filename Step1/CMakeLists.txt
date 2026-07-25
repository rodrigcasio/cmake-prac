# TODO1: Set the minimum required version of CMake to be 3.23
cmake_minimum_required(VERSION 3.23)

# TODO2: Create a project named Tutorial
project(Tutorial)

# this was moved to the Tutorial/CMakeLists.txt
# We update the paths for Tutorial.cxx
# and add add_subdirectory(Tutorial)

# # TODO3: Add an executable target called Tutorial to the project
# add_executable(Tutorial)
#
# # TODO4: Add the Tutorial/Tutorial.cxx source file to the Tutorial target
# target_sources(Tutorial
#   PRIVATE
#   Tutorial/Tutorial.cxx
# )
#
# # TODO7: Add the MathFunctions library as a linked dependency
# #        to the Tutorial target
# target_link_libraries(Tutorial
#   PRIVATE
#     MathFunctions
# )

# TODO11: Add the Tutorial subdirectory to the project
add_subdirectory(Tutorial)

# this was moved to the MathFunctions/CMakeLists.txt
# We update the paths for MathFunctions.cxx & MathFunctions.h
# and add add_subdirectory(Tutorial)
# TODO5: Add a library target called MathFunctions to the project
# add_library(MathFunctions)
#
# # TODO6: Add the source and header file located in Step1/MathFunctions to the
# #        MathFunctions target, note that the intended way to include the
# #        MathFunctions header is:
# #          #include <MathFunctions.h>
#
# target_sources(MathFunctions
#   PRIVATE
#     MathFunctions/MathFunctions.cxx
#
#   PUBLIC
#     FILE_SET mathfunctionsHeader
#     TYPE HEADERS
#     BASE_DIRS
#       MathFunctions
#     FILES
#       MathFunctions/MathFunctions.h  
#     # we add within the MathFunctions.cxx the header #include <Mathfunctions.h> after target_link_libraries()
# )
# TODO13: Add the MathFunctions subdirectory to the project
add_subdirectory(MathFunctions)
