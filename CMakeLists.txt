cmake_minimum_required(VERSION 3.5)
project(rslidar_msg)

#ROS#
find_package(catkin QUIET)
if(catkin_FOUND)
  message(=============================================================)
  message("-- ROS Found. ROS Support is turned On.")
  message(=============================================================)

  find_package(catkin REQUIRED COMPONENTS
    std_msgs
    message_generation
  )

  add_message_files(
    DIRECTORY msg
    FILES
      RslidarPacket.msg
  )

  generate_messages(DEPENDENCIES std_msgs)
  catkin_package(CATKIN_DEPENDS std_msgs message_runtime)
endif()


#ROS2#
find_package(ament_cmake QUIET)
if(ament_cmake_FOUND)

  message(=============================================================)
  message("-- ROS2 Found. ROS2 Support is turned On.")
  message(=============================================================)

  # Default to C++17
  if(NOT CMAKE_CXX_STANDARD)
    set(CMAKE_CXX_STANDARD 17)
    set(CMAKE_CXX_STANDARD_REQUIRED ON)
  endif()
  if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    add_compile_options(-Wall -Wextra -Wpedantic)
  endif()

  find_package(builtin_interfaces REQUIRED)
  find_package(std_msgs REQUIRED)
  find_package(rosidl_default_generators REQUIRED)

  rosidl_generate_interfaces(${PROJECT_NAME}
    "msg/RslidarPacket.msg"
    DEPENDENCIES builtin_interfaces std_msgs
    ADD_LINTER_TESTS
  )

  ament_export_dependencies(rosidl_default_runtime)
  ament_package()
endif()
