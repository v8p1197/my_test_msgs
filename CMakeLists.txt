cmake_minimum_required(VERSION 3.20)
project(my_test_msgs)

find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/MyMessage.msg"
)

ament_package()