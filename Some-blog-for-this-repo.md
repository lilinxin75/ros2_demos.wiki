Welcome to the ros2_demos wiki!

There I'd like to write how to package a c++ 3rd library into ros2 pacakage.

ROS2 Compilation, Packaging, and Encapsulation of Third-Party Libraries (Using Knet as an Example)

[toc]

# Introduction

In the complex architecture of robot systems, code reusability, cross-platform compatibility, and real-time iteration efficiency are the core challenges faced by developers. In the traditional ROS 1 era, the bloated compilation of static libraries and tightly coupled design often led to rigid development processes. The birth of ROS 2, through dynamic libraries (DLL) and a modular design concept, has opened up new paths for robot software engineering.

The blogger has done a lot of searching on both internal and external networks to find a way to encapsulate existing dynamic libraries and link to target libraries through `find_package`, but has not found a packaging method. The core difficulty lies in the need to write corresponding cmake files for easy indexing. Some engineers have found a way to package it as a deb for encapsulation and retrieval.

This article, based on an in-depth study of `ament_cmake` and `cmake` technologies, records how to download the `Knet` source code[^1], compile it into a dynamic library, package it into a ROS2 package, and use it in other packages.

# Body

## knet library

This section explains how to download, compile[^2], and package dynamic libraries.

### Download & Compile

`git clone https://gitee.com/dennis-kk/knet.git`

```bash
$ chmod +x build.sh 
$ ./build.sh 

# ==========OUT PUT===========
-- Configuring done
-- Generating done
-- Build files have been written to: /home/dev/workspace/ros2_start_guid/knet
Consolidate compiler generated dependencies of target knet
[ 58%] Built target knet
Consolidate compiler generated dependencies of target examples
[ 79%] Built target examples
Consolidate compiler generated dependencies of target test_client
[ 85%] Built target test_client
Consolidate compiler generated dependencies of target test_server
[ 91%] Built target test_server
Consolidate compiler generated dependencies of target unit_test
[100%] Built target unit_test

```

The default is to compile a static library. Modify the following file to compile a dynamic library:

`knet/knet/CMakeLists.txt`

```cmake
# CMakeLists file
cmake_minimum_required(VERSION 3.5)

project (knet)

if (MSVC)
elseif ()
    SET(CMAKE_C_FLAGS "-g -O2 -Wall")
endif()

# add_library(knet SHARED 	# Compile dynamic library
add_library(knet STATIC		# Compile static library
        buffer.c
        channel.c
        channel_ref.c
        list.c
        loop.c
        loop_balancer.c
        loop_impl.c
        misc.c
        ringbuffer.c
        stream.c
        address.c
        version.c
        timer.c
        logger.c
        hash.c
        loop_profile.c
        trie.c
        ip_filter.c
        rb_tree.c
)

...
```

### Useful Files

```bash
$ tree -L 1
.
├── CMakeCache.txt
├── CMakeFiles
├── CMakeLists.txt
├── Cargo.toml
├── Doxyfile
├── HISTORY
├── LICENSE
├── Makefile
├── README.md
├── bin
├── build.rs
├── build.sh
├── cmake_install.cmake
├── doc
├── examples
├── include		# Required: for header files
│   ├── address_api.h
│   ├── broadcast_api.h
│   ├── channel_ref_api.h
│   ├── config.h
│   ├── hash_api.h
│   ├── ip_filter_api.h
│   ├── knet.h
│   ├── logger_api.h
│   ├── loop_api.h
│   ├── loop_balancer_api.h
│   ├── loop_profile_api.h
│   ├── misc_api.h
│   ├── ringbuffer_api.h
│   ├── router_api.h
│   ├── stream_api.h
│   ├── thread_api.h
│   ├── timer_api.h
│   ├── trie_api.h
│   ├── version.h
│   └── vrouter_api.h 
├── knet		# To be determined: source code files
├── lib 		# Required: compiled library files
│   ├── libknet.a
│   └── libknet.so  
├── rust
├── test
├── unit_test
└── win-proj

```

## ROS2 Package

### Create a Package for the Third-Party Dynamic Library

Here, we first create a basic package to encapsulate the compiled dynamic library[^3].

```bash
$ ros2 pkg create --build-type ament_cmake ros2_knet_lib
```

The file structure is as follows:

```bash
$ tree ros2_knet_lib
ros2_knet_lib
├── CMakeLists.txt
├── cmake
│   ├── ros2_knetConfig-version.cmake
│   └── ros2_knetConfig.cmake
├── include
│   └── ros2_knet_lib
│       ├── address_api.h
│       ├── broadcast_api.h
│       ├── channel_ref_api.h
│       ├── config.h
│       ├── hash_api.h
│       ├── ip_filter_api.h
│       ├── knet.h
│       ├── logger_api.h
│       ├── loop_api.h
│       ├── loop_balancer_api.h
│       ├── loop_profile_api.h
│       ├── misc_api.h
│       ├── ringbuffer_api.h
│       ├── router_api.h
│       ├── stream_api.h
│       ├── thread_api.h
│       ├── timer_api.h
│       ├── trie_api.h
│       ├── version.h
│       └── vrouter_api.h
├── lib
│   ├── libknet.a
│   └── libknet.so
├── package.xml
└── src
    └── empty.cpp

5 directories, 27 files
```

The `ros2_knetConfig.cmake`[^4][^5][^6] file is as follows:

```cmake
$ cat ros2_knet_lib/cmake/ros2_knetConfig.cmake

# ${LIB_NAME} CMake configuration file
# Auto-generated - Do not edit
include(CMakeFindDependencyMacro)
# Add any dependencies your library might have here
# find_dependency(SomeDependency)
set(LIB_NAME "ros2_knet")	# Set the library name of the target library
message("knet config cmake")
if(NOT TARGET ${LIB_NAME})
  message("knet SHARED importing")
  add_library(${LIB_NAME} SHARED IMPORTED)
  set_target_properties(${LIB_NAME} PROPERTIES
    IMPORTED_LOCATION "${CMAKE_CURRENT_LIST_DIR}/../../../lib/libknet.so"		# Corresponding library file
    INTERFACE_INCLUDE_DIRECTORIES "${CMAKE_CURRENT_LIST_DIR}/../../../include"	# Corresponding header file
  )
  message("knet SHARED imported ${CMAKE_CURRENT_LIST_DIR}")
endif()
# Add the lib directory to runtime search path for projects using this package
set(${LIB_NAME}_RUNTIME_DIR ${CMAKE_CURRENT_LIST_DIR}/../../../lib)

```

The `ros2_knetConfig-version.cmake` file is as follows:

```cmake
set(PACKAGE_VERSION "1.5.5")

```

`empty.cpp` is as follows:

```c++
#include "ros2_knet_lib/knet.h"

int main(){}

```

`CMakeLists.txt` is as follows:

```cmake
cmake_minimum_required(VERSION 3.8)
project(ros2_knet_lib)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)

# include
include_directories(include)

# compile
add_executable(ros2_knet_lib src/empty.cpp)

# export
ament_export_targets(export_${PROJECT_NAME} HAS_LIBRARY_TARGET)
ament_export_include_directories(include)  # Export header file path

# install
install(TARGETS ros2_knet_lib
  EXPORT export_${PROJECT_NAME}
  LIBRARY DESTINATION lib
  ARCHIVE DESTINATION lib
  RUNTIME DESTINATION bin
  INCLUDES DESTINATION include
)
install(DIRECTORY include/ros2_knet_lib
        DESTINATION include
        )
install(FILES lib/libknet.so
        DESTINATION lib/
        )
install(FILES
        cmake/ros2_knetConfig-version.cmake
        cmake/ros2_knetConfig.cmake
        DESTINATION share/ros2_knet/cmake/
        )

# test
if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)

  set(ament_cmake_uncrustify_FOUND TRUE)
  set(ament_cmake_xmllint_FOUND TRUE)

  ament_lint_auto_find_test_dependencies()
endif()

ament_package()

```

`package.xml` is as follows:

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>ros2_knet_lib</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="lilinxin75@gmail.com">Bing Lee</maintainer>
  <url type="website">https://blog.csdn.net/Bing_Lee</url>
  <license>Apache-2.0</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>

```

### Create a Package to Call the Third-Party Dynamic Library

Here, we create a test package that calls the compiled and encapsulated package to test the loading and calling of the target library.

```bash
$ ros2 pkg create --build-type ament_cmake ros2_knet_lib_demos
```

The file structure is as follows:

```bash
$ tree ros2_knet_lib_demos/
ros2_knet_lib_demos/
├── CMakeLists.txt
├── package.xml
└── src
    └── main.cpp

1 directory, 3 files
```

`main.cpp` is as follows:

```c++
#include "ros2_knet_lib/knet.h"

#include "rclcpp/rclcpp.hpp"

#include <stdlib.h>

void acceptor_cb(kchannel_ref_t* channel, knet_channel_cb_event_e e) {
    if (e & channel_cb_event_accept) { /* the new client coming */
        /* TODO do job here */
    }
}

int main(int argc, char** argv) {

    rclcpp::init(argc, argv);

    RCLCPP_INFO(rclcpp::get_logger("ros2_knet_lib_demos"), "Creating knet lib obj.");

	kloop_t* loop = knet_loop_create();
	kchannel_ref_t* channel = knet_loop_create_channel(loop, 0, 1024);

    RCLCPP_INFO(rclcpp::get_logger("ros2_knet_lib_demos"), "Created knet lib obj.");
    rclcpp::shutdown();

    return 0;
}

```

`CMakeLists.txt` is as follows:

```cmake
cmake_minimum_required(VERSION 3.8)
project(ros2_knet_lib_demos)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
set(THIS_PACKAGE_INCLUDE_DEPENDS
  rclcpp
  ros2_knet
)

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(ros2_knet REQUIRED)

# compile
add_executable(ros2_knet_lib_demos src/main.cpp)
target_include_directories(ros2_knet_lib_demos PRIVATE
  ros2_knet
)

ament_target_dependencies(ros2_knet_lib_demos ${THIS_PACKAGE_INCLUDE_DEPENDS})
target_link_libraries(ros2_knet_lib_demos
  ${rclcpp_LIBRARIES}
  ros2_knet
)

# install
install(TARGETS
  ros2_knet_lib_demos
  DESTINATION lib/${PROJECT_NAME}
)

# test
if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)

  set(ament_cmake_uncrustify_FOUND TRUE)
  set(ament_cmake_xmllint_FOUND TRUE)

  ament_lint_auto_find_test_dependencies()
endif()

ament_package()

```

### Compile and Run

Compile the package:

```bash
$ colcon build --packages-up-to ros2_knet_lib_demos --cmake-clean-first

# ==========OUT PUT===========
Starting >>> ros2_knet_lib

...

Finished <<< ros2_knet_lib [0.18s]
Starting >>> ros2_knet_lib_demos

...

Finished <<< ros2_knet_lib_demos [1.67s]

Summary: 2 packages finished [1.99s]
  2 packages had stderr output: ros2_knet_lib ros2_knet_lib_demos

```

Run the package:

```bash
$ . install/setup.bash 
$ ros2 run ros2_knet_lib_demos ros2_knet_lib_demos 
[INFO] [1749546398.684880242] [ros2_knet_lib_demos]: Creating knet lib obj.
[INFO] [1749546398.684976956] [ros2_knet_lib_demos]: Created knet lib obj.

```

# Conclusion

Through this article, it is convenient for everyone to manage external third-party libraries, such as internal gitlab encapsulation, etc., to avoid the lack of standards for third-party library import and the confusion of versions when used in the internal system.

If you need the source code of all design patterns in the column, please leave a message with your contact information. Likes and follows are even better!!!

The code in this blog post has been compiled. If there are any bugs, please provide valuable suggestions~

# References

[^1]: [knet: Cross-platform, multi-threaded, lightweight network library](https://gitee.com/dennis-kk/knet)

[^2]: [README.md · Plato/knet - Gitee.com - Open Source China](https://gitee.com/dennis-kk/knet/blob/master/README.md)

[^3]: [Detailed explanation of using ament_cmake to build ROS2 function packages_ament cmake-CSDN Blog](https://blog.csdn.net/He3he3he/article/details/131327065)

[^4]: [Adding external dynamic/static libraries to local projects in CMake - Zhihu](https://zhuanlan.zhihu.com/p/544340082)

[^5]: [cmake-packages(7) — CMake 4.0.2 Documentation](https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html)

[^6]: [In-depth understanding of the target_link_libraries() command in CMake: working principle, usage methods, and practical application examples_cmake target link-CSDN Blog](https://blog.csdn.net/m0_73640344/article/details/144246801)
