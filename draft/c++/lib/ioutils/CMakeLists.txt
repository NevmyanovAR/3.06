add_library(
  ioutils SHARED
  ioutils.cpp
)

target_include_directories(
  ioutils PUBLIC
  $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/lib/ioutils>
)