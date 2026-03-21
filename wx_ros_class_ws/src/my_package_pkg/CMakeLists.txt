cmake_minimum_required(VERSION 3.0.2)
project(my_package_pkg)

# 1. 查找所有依赖包（仅一个find_package，包含dynamic_reconfigure）
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
  dynamic_reconfigure
  geometry_msgs
)

# 2. 生成动态重配置选项（必须在catkin_package()之前！）
generate_dynamic_reconfigure_options(
  cfg/Tutorials.cfg
)

# 3. catkin_package（必须在generate_dynamic_reconfigure_options()之后！）
catkin_package(
  CATKIN_DEPENDS roscpp rospy std_msgs dynamic_reconfigure
)

# 4. 头文件路径
include_directories(
  ${catkin_INCLUDE_DIRS}
)

# 5. 编译所有节点（必须在catkin_package()之后！）
add_executable(ros_sonic_node src/ros_sonic.cpp)
target_link_libraries(ros_sonic_node ${catkin_LIBRARIES})

add_executable(ros_bump_node src/ros_bump.cpp)
target_link_libraries(ros_bump_node ${catkin_LIBRARIES})

add_executable(ros_imu_node src/ros_imu.cpp)
target_link_libraries(ros_imu_node ${catkin_LIBRARIES})

add_executable(ros_param src/ros_param.cpp)
target_link_libraries(ros_param ${catkin_LIBRARIES})

add_executable(dynamic_reconfigure_node src/dynamic_reconfigure.cpp)
add_dependencies(dynamic_reconfigure_node ${PROJECT_NAME}_gencfg)
target_link_libraries(dynamic_reconfigure_node ${catkin_LIBRARIES})

add_executable(ros_dynamic_speed_node src/ros_dynamic_speed.cpp)
add_dependencies(ros_dynamic_speed_node my_package_pkg_gencfg)
target_link_libraries(ros_dynamic_speed_node ${catkin_LIBRARIES})

add_executable(ros_log src/ros_log.cpp)
target_link_libraries(ros_log ${catkin_LIBRARIES})
