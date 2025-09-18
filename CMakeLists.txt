cmake_minimum_required(VERSION 3.8)
project(omnirevolve_ros2_messages)

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/PlotterTelemetry.msg"
)

ament_export_dependencies(rosidl_default_runtime)
ament_package()
