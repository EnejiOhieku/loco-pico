# Copyright 2026 loco-pico contributors
# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.20.0)

find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(loco_pico)

# Pico-ROS and Micro-CDR are west projects (see west.yml), so they live in the
# west workspace next to zenoh-pico rather than inside this repository. Zephyr
# exports the workspace root as WEST_TOPDIR; it is empty only when building
# outside west, which this app does not support.
if(NOT WEST_TOPDIR)
  message(FATAL_ERROR
    "loco-pico must be built from a west workspace.\n"
    "From the workspace root run 'west update', then 'west build -b rpi_pico app'."
  )
endif()

foreach(dep picoros micro-cdr)
  if(NOT EXISTS ${WEST_TOPDIR}/modules/lib/${dep})
    message(FATAL_ERROR
      "${dep} is missing from ${WEST_TOPDIR}/modules/lib/${dep}.\n"
      "This app needs a workspace created from its own west.yml; run 'west update'\n"
      "from that workspace root to fetch the projects the manifest declares."
    )
  endif()
endforeach()

set(PICOROS_DIR ${WEST_TOPDIR}/modules/lib/picoros)
set(MICROCDR_DIR ${WEST_TOPDIR}/modules/lib/micro-cdr)
set(COMPAT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/thirdparty/compat)

target_sources(app PRIVATE
  src/main.c
  src/led_status.c
  usb/usbd_net.c

  ${PICOROS_DIR}/src/picoros.c
  ${PICOROS_DIR}/src/picoserdes.c

  ${MICROCDR_DIR}/src/c/common.c
  ${MICROCDR_DIR}/src/c/types/array.c
  ${MICROCDR_DIR}/src/c/types/basic.c
  ${MICROCDR_DIR}/src/c/types/sequence.c
  ${MICROCDR_DIR}/src/c/types/string.c

  ${COMPAT_DIR}/picoros_compat.c
  ${COMPAT_DIR}/zephyr_atomics.c
)

target_include_directories(app PRIVATE
  usb
  ${COMPAT_DIR}
  ${PICOROS_DIR}/src
  ${PICOROS_DIR}/examples
  ${MICROCDR_DIR}/include
  ${PICOROS_DIR}/thirdparty/config
)

# Pico-ROS ships the common ROS 2 message and service types generated from the
# ROS IDL definitions (rcl_interfaces, common_interfaces, example_interfaces and
# unique_identifier_msgs) as examples/example_types.h. Compile that table in so
# the app can publish or subscribe any of those types.
target_compile_definitions(app PRIVATE
  USER_TYPE_FILE="example_types.h"
)

# Force the compatibility declarations into Pico-ROS sources so its calls to
# zp_read_task_is_running()/zp_lease_task_is_running() resolve against the
# shim without patching the upstream project.
set_source_files_properties(
  ${PICOROS_DIR}/src/picoros.c
  PROPERTIES COMPILE_OPTIONS "-include;${COMPAT_DIR}/picoros_compat.h"
)

# ---------------------------------------------------------------------------
# Pico-ROS is built against a newer zenoh-pico, but the workspace ships 1.6.2.
# Enable the unstable liveliness API it needs.
#
# Do not pass Z_TRANSPORT_LEASE or Z_TRANSPORT_LEASE_EXPIRE_FACTOR here: the
# 1.6.2 config.h sets both unconditionally, so a -D is redefined away (and
# fails -Werror builds). Take the library defaults.
# ---------------------------------------------------------------------------
zephyr_compile_definitions(
  Z_FEATURE_UNSTABLE_API=1
)
