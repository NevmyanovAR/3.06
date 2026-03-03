add_library(
  ioutils SHARED
  lists/queue.cpp
  lists/stack.cpp
  core/utils.cpp
  types/iofloat.cpp
  types/ioint.cpp
  types/iostring.cpp
)

target_include_directories(
  ioutils PUBLIC
  $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/lib/ioutils>
)