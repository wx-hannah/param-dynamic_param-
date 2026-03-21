# param-dynamic_param-
第三周课实验 2026.3.20

# 进入环境
cd wx_ros_class_ws

source devel/setup.bash

cd src

roscd my_package_pkg

# 启动ros核心
Roscore

# 读取参数 (c++) 
rosrun my_package_pkg ros_bump_node

#launch文件启动

roslaunch my_class_pkg parameter.launch

# 配置动态参数
rosrun my_package_pkg dynamic_reconfigure_node

#提供可视化参数配置工具来修改参数

rosrun rqt_reconfigure rqt_reconfigure



# 动态调整小乌龟速度
rosrun my_package_pkg ros_dynamic_speed_node

#启动 ROS 小乌龟

rosrun turtlesim turtlesim_node

#启动动态参数图形化

rosrun rqt_reconfigure rqt_reconfigure

# 动态调整机器人参数
ros_dynamic_speed_node.cpp文件中把/turtle1/cmd_vel删去turtle1之后

#进入工作目录编译

cd wx_ros_class_ws

catkin_make

#新建终端，启动底盘

roslaunch upros_bringup bringup_w2a.launch

#启动动态参数节点

rosrun my_package_pkg ros_dynamic_speed_node
