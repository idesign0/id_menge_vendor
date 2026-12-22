cmake_minimum_required(VERSION 3.20)
project(menge_vendor)

# Default to C99
if(NOT CMAKE_C_STANDARD)
  set(CMAKE_C_STANDARD 99)
endif()

# to C++11
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 11)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

if(APPLE)
    set(CMAKE_MACOSX_RPATH ON)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(PkgConfig REQUIRED)
# TinyXML 1 (the TiXml* API, used by 175 of Menge's sources) is resolved by pkg-config here, and
# pkg-config is the wrong tool for it on a ROS workspace: tinyxml_vendor installs the library into
# the workspace prefix without a .pc file, while a leftover tinyxml.pc from an old system package
# can still be found and point at a library that no longer exists -- which is why this failed with
#   ld: library 'tinyxml' not found
# even though libtinyxml was installed a few directories away. Ask for the package first, then for
# the library by path, and only fall back to pkg-config.
find_package(tinyxml_vendor QUIET)
find_library(TINYXML_LIBRARY NAMES tinyxml)
find_path(TINYXML_INCLUDE_DIR NAMES tinyxml.h)
if(TINYXML_LIBRARY AND TINYXML_INCLUDE_DIR)
  set(tinyxml_LIBRARIES ${TINYXML_LIBRARY})          # absolute path, not a bare -ltinyxml
  set(tinyxml_INCLUDE_DIRS ${TINYXML_INCLUDE_DIR})
  message(STATUS "menge_vendor: tinyxml at ${TINYXML_LIBRARY}")
else()
  pkg_check_modules(tinyxml REQUIRED tinyxml)
endif()

set(MENGE_SRC_DIR ${CMAKE_SOURCE_DIR}/src/Menge)
message("menge_source_dir " ${MENGE_SRC_DIR})

#Where to find the header files
INCLUDE_DIRECTORIES (${MENGE_SRC_DIR}/)
INCLUDE_DIRECTORIES (${MENGE_SRC_DIR}/../include)
INCLUDE_DIRECTORIES (${MENGE_SRC_DIR}/../)

set( CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} -fpermissive" )

#find the correct OpenMP flag
FIND_PACKAGE(OpenMP)
if(OPENMP_FOUND)
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${OpenMP_C_FLAGS}")
    set(CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE} ${OpenMP_CXX_FLAGS} -fpermissive -DNDEBUG")
    set(CMAKE_EXE_LINKER_FLAGS_RELEASE "${CMAKE_EXE_LINKER_FLAGS_RELEASE} ${OpenMP_EXE_LINKER_FLAGS}")
endif()


file(
	GLOB_RECURSE
	source_files
	${MENGE_SRC_DIR}/MengeCore/*.cpp
)

add_library(
	menge_vendor
	SHARED
	${source_files}
)

target_include_directories( menge_vendor PUBLIC ${tinyxml_INCLUDE_DIRS} )

target_link_libraries ( menge_vendor PUBLIC dl PRIVATE ${tinyxml_LIBRARIES} )

# Menge calls omp_set_lock/omp_unset_lock, and the OpenMP block above only ever put the flags on
# CMAKE_EXE_LINKER_FLAGS_RELEASE -- so this shared library never linked the runtime and failed with
#   Undefined symbols: _omp_set_lock, _omp_unset_lock
# Apple clang needs libomp linked explicitly; the imported target carries both the flag and the
# library, and does the right thing on GCC too.
if(TARGET OpenMP::OpenMP_CXX)
  target_link_libraries(menge_vendor PRIVATE OpenMP::OpenMP_CXX)
endif()

set_target_properties( menge_vendor PROPERTIES LINKER_LANGUAGE CXX )

include(GNUInstallDirs)

ament_export_include_directories(include)

ament_export_targets(menge_vendor HAS_LIBRARY_TARGET)

install(TARGETS menge_vendor
  EXPORT menge_vendor
  DESTINATION lib
)

install(
  DIRECTORY
    ${MENGE_SRC_DIR}/MengeCore
    ${MENGE_SRC_DIR}/../include/
  DESTINATION include
  FILES_MATCHING PATTERN *.h
)


ament_package()
