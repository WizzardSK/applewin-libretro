add_library(spng STATIC
  spng.c
  )

target_compile_definitions(spng PUBLIC
  SPNG_STATIC
  )

target_include_directories(spng PUBLIC
  ${CMAKE_CURRENT_SOURCE_DIR}
  )

if (NINTENDO_SWITCH2)
  # Switch 2 (libounce): no system zlib, the bundled one
  target_link_libraries(spng PRIVATE zlib2)
endif()
