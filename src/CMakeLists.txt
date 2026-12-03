cmake_minimum_required(VERSION 3.16)
project(chocorecomp CXX)
set(CMAKE_CXX_STANDARD 17)
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE RelWithDebInfo)
endif()
file(GLOB GEN_SRC gen/*.cpp)
file(GLOB RT_SRC runtime/*.cpp)
add_executable(contrarebirth ${RT_SRC} ${GEN_SRC})
target_include_directories(contrarebirth PRIVATE runtime gen)
# generated code reads the guest memory base as a constant (see runtime/ppc.h, GEN_CONST_BASE)
set_source_files_properties(${GEN_SRC} PROPERTIES COMPILE_DEFINITIONS GEN_CONST_BASE)
# Verification build for recomp.py's CR liveness and leaf-register passes: generate gen/ with
# RECOMP_CR_CHECK=1 RECOMP_LEAF_POISON=1, then configure with -DPPC_CR_CHECK=ON (every source: ppc.h's
# CR stores clear the poison bits). A read of a dropped CR bit is logged as [crcheck] and stops the game.
option(PPC_CR_CHECK "CR liveness check build (needs gen/ made with RECOMP_CR_CHECK=1)" OFF)
if(PPC_CR_CHECK)
  add_compile_definitions(PPC_CR_CHECK)
endif()
if(NINTENDO_SWITCH OR CMAKE_SYSTEM_NAME STREQUAL "NintendoSwitch")
  # Nintendo Switch homebrew (.nro): devkitA64 + libnx, mesa (EGL/OpenGL) and SDL2 (audio) from portlibs.
  #   cmake -S . -B build-nx -G Ninja -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake
  #   ninja -C build-nx            -> build-nx/contrarebirth.nro
  set(DKP $ENV{DEVKITPRO})
  if(NOT DKP)
    set(DKP /opt/devkitpro)
  endif()
  target_compile_definitions(contrarebirth PRIVATE __SWITCH__)
  target_include_directories(contrarebirth PRIVATE runtime/gl ${DKP}/portlibs/switch/include ${DKP}/libnx/include)
  target_compile_options(contrarebirth PRIVATE -O2 -fno-strict-aliasing -w -g0)
  target_link_directories(contrarebirth PRIVATE ${DKP}/portlibs/switch/lib ${DKP}/libnx/lib)
  target_link_libraries(contrarebirth PRIVATE SDL2 EGL glapi drm_nouveau nx m)
  # Mesa's GL thread (gl_platform_switch.cpp): newlib's thrd_create success code, bigger default pthread stacks
  target_link_options(contrarebirth PRIVATE -Wl,--wrap=thrd_create -Wl,--wrap=pthread_create)
  set(NRO_NAME "Contra RBnx" CACHE STRING "Title shown in the homebrew menu")
  set(NRO_AUTHOR "SodaSoba1" CACHE STRING "Author shown in the homebrew menu")
  set(NRO_VERSION "0.1-nx" CACHE STRING "Version shown in the homebrew menu")
  if(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/icon.jpg")
    set(NRO_ICON_DEFAULT "${CMAKE_CURRENT_SOURCE_DIR}/icon.jpg")
  else()
    set(NRO_ICON_DEFAULT "${DKP}/libnx/default_icon.jpg")
  endif()
  set(NRO_ICON "${NRO_ICON_DEFAULT}" CACHE FILEPATH "256x256 JPEG icon")
  add_custom_command(OUTPUT contrarebirth.nacp
    COMMAND ${DKP}/tools/bin/nacptool --create "${NRO_NAME}" "${NRO_AUTHOR}" "${NRO_VERSION}" contrarebirth.nacp
    VERBATIM)
  add_custom_command(OUTPUT contrarebirth.nro
    COMMAND ${DKP}/tools/bin/elf2nro $<TARGET_FILE:contrarebirth> contrarebirth.nro --icon=${NRO_ICON} --nacp=contrarebirth.nacp
    DEPENDS contrarebirth contrarebirth.nacp ${NRO_ICON}
    VERBATIM)
  add_custom_target(contrarebirth_nro ALL DEPENDS contrarebirth.nro)
else()
  message(FATAL_ERROR "Contra RBnx builds for the Nintendo Switch only: use -DCMAKE_TOOLCHAIN_FILE=$DEVKITPRO/cmake/Switch.cmake")
endif()
